# 🏠 Property Price Predictor – MLOps Pipeline

Plateforme intelligente d’estimation des prix immobiliers au Maroc combinant web scraping, machine learning et automatisation via n8n.

## 📋 Vue d'ensemble

Ce projet a pour objectif de construire un pipeline complet de traitement de données immobilières :

- 🔍 **Collecte automatisée** des annonces depuis Mubawab.ma (Web Scraping)
- 🧹 **Nettoyage & préparation** des données hétérogènes  
- 🤖 **Prédiction des prix** grâce à plusieurs modèles ML (Linear Regression, Random Forest, Gradient Boosting, SVR)
- 🔁 **Automatisation MLOps** avec n8n  
- 📊 **Centralisation des résultats** dans Google Sheets

L’approche adoptée vise à reproduire un cas réel de data engineering appliqué au domaine immobilier.

---

## 🚀 Prise en main rapide

### Prérequis

- Python 3.8 ou supérieur  
- Navigateur Chrome/Chromium  
- Accès Google Cloud (API Google Sheets)  
- n8n (facultatif mais recommandé)

### Installation

```bash
# Cloner le projet
git clone https://github.com/mkandr2004/MLOps-Automation-n8n.git
cd MLOps-Automation-n8n

# Créer un environnement virtuel
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

# Installer les dépendances
pip install -r requirements.txt
```

### Configuration

1. **Service Account Google** : Placer `service_account.json` dans le dossier `configs/`
2. **ChromeDriver** : Télécharger et configurer le chemin dans `configs/config.py`
3. **Variables d'environnement** : Créer un fichier `.env` :

```env
# Google Sheets
SHEET_NAME=Scraped Properties
WORKSHEET_NAME=Feuille 1

# n8n (optionnel)
WEBHOOK_URL=http://localhost:5678/webhook/your-webhook-id
MODEL_DIR=./models

# Scraping
CHROMEDRIVER_PATH=C:/webdrivers/chromedriver.exe
BASE_URL=https://www.mubawab.ma/fr/sc/appartements-a-vendre
MAX_ADS=100000

# Service Account
SERVICE_ACCOUNT_PATH=configs/service_account.json
```

## 📁 Structure du projet

```
property-price-predictor/
├── src/                          # Code source principal
│   ├── __init__.py
│   ├── scraper.py               # Web scraping
│   ├── preprocessor.py          # Prétraitement des données
│   ├── models.py                # Chargement et prédictions ML
│   ├── sheets_handler.py        # Intégration Google Sheets
│   └── utils.py                 # Fonctions utilitaires
│
├── models/                       # Modèles ML pré-entraînés
│   ├── modele_Linear_Regression.pkl
│   ├── modele_Random_Forest.pkl
│   ├── modele_Gradient_Boosting.pkl
│   ├── modele_SVR.pkl
│   ├── encoder.pkl              # One-hot encoder
│   ├── scaler.pkl               # StandardScaler
│   └── features_columns.pkl     # Colonnes features
│
├── data/
│   ├── raw/                     # Données brutes
│   └── processed/               # Données nettoyées
│
├── notebooks/                    # Jupyter notebooks
│   ├── 01_exploration.ipynb
│   ├── 02_preprocessing.ipynb
│   └── 03_model_training.ipynb
│
├── configs/
│   ├── config.py                # Configuration centralisée
│   ├── service_account.json     # (À ne pas committer)
│   └── n8n_workflow.json        # Configuration n8n
│
├── docs/                        # Documentation
│   ├── INSTALLATION.md
│   ├── USAGE.md
│   └── API.md
│
├── scripts/
│   ├── scrape.py               # Script de scraping standalone
│   ├── predict.py              # Script de prédiction standalone
│   └── train_models.py         # Script d'entraînement
│
├── requirements.txt             # Dépendances Python
├── .gitignore                   # Fichiers à ignorer
├── .env.example                 # Exemple de configuration
└── LICENSE                      # Licence du projet
```

## 🔄 Pipeline fonctionne

### 1. Scraping des données (Extraction des données)
```bash
python scripts/scrape.py
```

Collecte et Récupération des annonces et envoi vers Google Sheets.

### 2. Prédiction des prix
```bash
python scripts/predict.py
```

Charge les données de Google Sheets, applique le prétraitement et génère les prédictions.

### 3. Orchestration n8n
Configure un workflow n8n qui:
1. Déclenche le scraping à intervalle régulier
2. Envoie les données à Google Sheets via webhook
3. Lance automatiquement les prédictions

## 📊 Modèles disponibles

Le projet inclut 4 modèles de prédiction:

| Modèle | MAE | RMSE | R² |
|--------|-----|------|-----|
| Linear Regression | 0.31 | 0.45 | 0.80 |
| Random Forest | 0.31 | 0.47 | 0.78 |
| Gradient Boosting | 0.31 | 0.51 | 0.74 |
| XGBoost | 0.31 | 0.44 | 0.81 |

## 🔑 Fonctionnalités principales

### Scraping
- ✅ Extraction des caractéristiques clés complète des annonces (prix, surface, pièces, etc.)
- ✅ Détection des extras (ascenseur, climatisation, etc.)
- ✅ Gestion des utilisateurs-agents
- ✅ Envoi via webhook n8n
- ✅ Stockage dans Google Sheets

### Prétraitement
- ✅ Nettoyage des valeurs manquantes
- ✅ Conversion des unités (EUR → DH)
- ✅ Extraction des zones et villes
- ✅ Encodage one-hot des variables catégorielles
- ✅ Standardisation des variables numériques

### Prédiction
- ✅ Prédictions avec 4 modèles
- ✅ Comparaison automatique
- ✅ Export des résultats dans Google Sheets
- ✅ Robustesse aux données incomplètes

## 🛠️ Technologies utilisées

- **Scraping** : Selenium, BeautifulSoup
- **Données** : Pandas, NumPy
- **ML** : Scikit-learn, Joblib
- **Google** : gspread, google-auth
- **Automatisation** : n8n
- **Dev** : Python 3.8+, Git

## 📝 Exemples d'utilisation

### Utilisation basique
```python
from src.scraper import PropertyScraper
from src.preprocessor import DataPreprocessor
from src.models import PricePredictor

# Scraper
scraper = PropertyScraper()
data = scraper.scrape_properties()

# Prétraiter
preprocessor = DataPreprocessor()
clean_data = preprocessor.preprocess(data)

# Prédire
predictor = PricePredictor()
predictions = predictor.predict(clean_data)
```

### Avec Google Sheets
```python
from src.sheets_handler import SheetsHandler

sheets = SheetsHandler()
raw_data = sheets.read_input()
predictions = predict(raw_data)
sheets.write_output(predictions)
```

## 🔐 Bonnes pratiques

⚠️ **Important** : 
- Ne jamais committer `service_account.json`
- Ne pas exposer les webhooks n8n
- Utiliser des variables d'environnement pour les clés sensibles
- Voir `.gitignore` pour les fichiers ignorés

## 📚 Documentation complète

- [Installation détaillée](docs/INSTALLATION.md)
- [Guide d'utilisation](docs/USAGE.md)
- [Référence API](docs/API.md)
- [Configuration n8n](docs/N8N_SETUP.md)

## 🤝 Contribution

Les contributions sont bienvenues! Veuillez:
1. Fork le projet
2. Créer une branche (`git checkout -b feature/amazing-feature`)
3. Committer vos changements (`git commit -m 'Add amazing feature'`)
4. Pusher vers la branche (`git push origin feature/amazing-feature`)
5. Ouvrir une Pull Request

## 📄 Licence

Ce projet est sous licence MIT. Voir [LICENSE](LICENSE) pour plus de détails.

## 👨‍💼 Contexte

Projet réalisé dans le cadre du Projet de Fin d’Études, visant à appliquer une démarche MLOps complète à un cas réel.

Contributeurs :
    **Mohammed KARRAJI**
    **Mohamed BOUKECHOUCH**

## 💬 Support

Pour toute question ou problème:
- Contacter directement (karrajimohamed@gmail.com)
- Vérifier les issues existantes

## 🎯 Roadmap

- [ ] API REST avec FastAPI
- [ ] Interface web (Streamlit/Django)
- [ ] Support de plusieurs sites immobiliers
- [ ] Modèles d'apprentissage profond (Deep Learning)
- [ ] Dashboard analytics
- [ ] Tests unitaires complets

---

**Dernière mise à jour** : Janvier 2026
