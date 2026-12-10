# Documentation technique de l'API

API REST développée avec **Flask** qui expose le modèle de prédiction des maladies cardiaques
(pipeline Random Forest entraîné à l'étape 2 et sauvegardé dans `model/model.joblib`).

## 1. Lancement

Depuis le dossier `ProjetML` :

```
pip install -r requirements.txt
python api/app.py
```

L'API démarre sur **http://127.0.0.1:5000**. Le modèle est chargé une seule fois au démarrage.

## 2. Fonctionnement

```
Client (page web, Postman, curl)
        |  POST /predict  (JSON avec les données du patient)
        v
API Flask (api/app.py)
   1. lit le JSON
   2. vérifie les champs (présence, type, valeurs autorisées, bornes)
   3. remplace Cholesterol = 0 / RestingBP = 0 par une valeur manquante
   4. construit un DataFrame d'une ligne avec les colonnes de l'entraînement
   5. appelle le pipeline : imputation -> standardisation / one-hot -> Random Forest
        |
        v
Réponse JSON : classe prédite + probabilité + niveau de risque
```

## 3. Routes

| Méthode | Route | Rôle |
|---|---|---|
| GET | `/health` | vérifier que l'API tourne et que le modèle est chargé |
| POST | `/predict` | prédire le risque pour un patient |
| GET | `/` | page web de l'application (étape 5) |

### 3.1 `GET /health`

Réponse :
```json
{ "status": "ok", "modele": "RandomForestClassifier" }
```

### 3.2 `POST /predict`

**En-tête obligatoire :** `Content-Type: application/json`

#### Format d'entrée

| Champ | Type | Valeurs acceptées | Description |
|---|---|---|---|
| `Age` | nombre | 1 à 120 | âge en années |
| `Sex` | texte | `"M"`, `"F"` | sexe |
| `ChestPainType` | texte | `"TA"`, `"ATA"`, `"NAP"`, `"ASY"` | type de douleur thoracique |
| `RestingBP` | nombre | 0 à 250 (facultatif) | tension au repos en mm Hg. 0 ou absent = non mesurée |
| `Cholesterol` | nombre | 0 à 700 (facultatif) | cholestérol en mg/dl. 0 ou absent = non mesuré |
| `FastingBS` | entier | `0`, `1` | glycémie à jeun > 120 mg/dl |
| `RestingECG` | texte | `"Normal"`, `"ST"`, `"LVH"` | ECG au repos |
| `MaxHR` | nombre | 40 à 250 | fréquence cardiaque maximale |
| `ExerciseAngina` | texte | `"Y"`, `"N"` | angine provoquée par l'effort |
| `Oldpeak` | nombre | -5 à 10 | dépression du segment ST |
| `ST_Slope` | texte | `"Up"`, `"Flat"`, `"Down"` | pente du segment ST |

Exemple (fichier `api/exemple_patient.json`) :
```json
{
  "Age": 54, "Sex": "M", "ChestPainType": "ASY", "RestingBP": 140,
  "Cholesterol": 239, "FastingBS": 0, "RestingECG": "Normal", "MaxHR": 120,
  "ExerciseAngina": "Y", "Oldpeak": 1.5, "ST_Slope": "Flat"
}
```

#### Format de sortie (succès, code HTTP 200)

| Champ | Type | Description |
|---|---|---|
| `prediction` | entier | 1 = maladie cardiaque, 0 = pas de maladie |
| `label` | texte | `"Malade"` ou `"Sain"` |
| `probabilite` | nombre (0 à 1) | probabilité d'être malade donnée par le modèle |
| `niveau_risque` | texte | `"faible"` (< 0,3), `"modéré"` (0,3 à 0,6), `"élevé"` (≥ 0,6) |
| `message` | texte | rappel que le résultat est indicatif |

```json
{
  "prediction": 1,
  "label": "Malade",
  "probabilite": 0.97,
  "niveau_risque": "élevé",
  "message": "Résultat indicatif produit par un modèle de Machine Learning, il ne remplace pas un avis médical."
}
```

La classe prédite utilise le seuil par défaut de 0,5 sur la probabilité.

#### Erreurs

Toutes les erreurs sont renvoyées en JSON.

| Code HTTP | Cas | Exemple de réponse |
|---|---|---|
| 400 | corps vide ou pas du JSON | `{"erreur": "Il faut envoyer des données JSON (Content-Type: application/json)."}` |
| 400 | champ manquant, mauvais type, valeur hors bornes ou non autorisée | voir ci-dessous |
| 404 | route inexistante | `{"erreur": "Route introuvable"}` |
| 405 | mauvaise méthode (ex. GET sur `/predict`) | `{"erreur": "Méthode non autorisée pour cette route"}` |

Exemple d'erreur 400 (toutes les erreurs sont listées en une seule fois) :
```json
{
  "erreur": "Données invalides",
  "details": [
    "Age doit être un nombre (reçu : 'abc')",
    "MaxHR doit être entre 40 et 250 (reçu : 300.0)",
    "Sex doit être une de ces valeurs : ['M', 'F'] (reçu : 'X')",
    "Champ manquant : ST_Slope"
  ]
}
```

## 4. Tests de l'API

### Avec curl (dans PowerShell, écrire `curl.exe` et pas `curl`)

```
curl.exe http://127.0.0.1:5000/health
curl.exe -X POST http://127.0.0.1:5000/predict -H "Content-Type: application/json" -d "@api/exemple_patient.json"
curl.exe -X POST http://127.0.0.1:5000/predict -H "Content-Type: application/json" -d "@api/exemple_patient_sain.json"
```

### Avec Postman

1. Nouvelle requête, méthode **POST**, URL `http://127.0.0.1:5000/predict`
2. Onglet **Body** → **raw** → type **JSON**
3. Coller le contenu de `api/exemple_patient.json` → **Send**

### Résultats des tests effectués

| Test | Résultat attendu | Résultat obtenu |
|---|---|---|
| `GET /health` | 200, status ok | 200, status ok |
| patient à risque (`exemple_patient.json`) | 200, Malade | 200, Malade, probabilité 0,97 |
| patient sain (`exemple_patient_sain.json`) | 200, Sain | 200, Sain, probabilité 0,001 |
| `Cholesterol` = 0 | 200, traité comme non mesuré | 200, Malade, probabilité 0,97 |
| `Cholesterol` absent, `FastingBS` envoyé en texte `"1"` | 200 | 200, Malade, probabilité 0,765 |
| données invalides (texte, hors bornes, champ manquant) | 400 + liste des erreurs | 400 + 4 erreurs listées |
| corps non JSON | 400 | 400 |
| `GET /predict` | 405 | 405 |
| route inconnue | 404 | 404 |
