# Analyse de la Sinistralité Routière en France (2019-2024)

##  Description du projet
Analyse complète des accidents de la route en France sur 6 ans 
à partir des données officielles BAAC (data.gouv.fr).

##  Objectifs du projet
- Identifier les tendances et facteurs de risque
- Modéliser la gravité des accidents (Machine Learning)
- Visualiser les données via un dashboard interactif

##  Outils technique
- **Python** (pandas, scikit-learn, sqlite3)
- **SQL** (SQLite)
- **Power BI** (dashboard interactif)
- **Excel** (TCD, graphiques croisés dynamiques)

##  Structure du projet
- `00_raw/` — Données brutes CSV (data.gouv.fr)
- `01_processed/` - Données nettoyées
- `02_sql/` - Base SQLite + requêtes SQL
- `03_ml/` - Modèle Random Forest (accuracy 58%)
- `04_powerbi/` - Dashboard Power BI
- `05_excel/` - Analyse Excel
- `07_notebooks/` - Jupyter Notebooks

##  Résultats clés
- 328 000 accidents analysés sur 6 ans
- Baisse de 18% en 2020 (COVID-19)
- Variable la plus prédictive : équipement de sécurité
- Paris (75) : département le plus accidentogène

##  Installation
pip install pandas scikit-learn matplotlib seaborn

##  Source des données
https://www.data.gouv.fr/fr/datasets/bases-de-donnees-annuelles-des-accidents-corporels-de-la-circulation-routiere/