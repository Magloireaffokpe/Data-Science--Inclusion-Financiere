# Rapport du projet — Prédiction de la possession d'un compte bancaire (Zindi)


## 1. Objectif
Prédire si un individu possède un compte bancaire (`bank_account = 1`) ou non (`bank_account = 0`) dans quatre pays d'Afrique de l'Est (Kenya, Rwanda, Tanzania, Uganda) en utilisant les jeux de données fournis.

## 2. Fichiers fournis
- `Train.csv` : données d'entraînement avec la cible.
- `Test.csv` : données de test (sans cible).
- `SampleSubmission.csv` : format attendu de la soumission.
## 3.Visualisations graphiques

Pour mieux comprendre la structure et les relations entre les variables, plusieurs visualisations ont été effectuées :

- **Histogrammes** : permettent de visualiser la distribution des variables numériques et d’identifier d’éventuelles valeurs aberrantes.
- **Matrice de corrélation** : met en évidence les corrélations positives ou négatives entre les variables, ce qui aide à détecter des redondances ou relations utiles pour la modélisation.
- **Répartition des classes cibles** : utile dans un contexte de classification, cette visualisation permet de détecter les déséquilibres dans les données.

Ces visualisations facilitent l’interprétation des données et la prise de décisions concernant le prétraitement et la sélection des variables.


## 4. Méthodologie
1. **Prétraitement**
   - Conversion de la cible `Yes/No` en `1/0`.
   - Concaténation de `train` et `test` pour encoder (factorize) toutes les variables catégorielles de façon cohérente.
   - Imputation simple (médiane) pour les colonnes numériques (`household_size`, `age_of_respondent`).
   - Factorisation (mapping stable) sur toutes les colonnes catégorielles.
2. **Sélection de features**: toutes les colonnes sauf `uniqueid`, `country`, `year`, `bank_account`.
3. **Split**: 70% train / 30% validation (stratifié sur la cible) comme demandé.
4. **Modélisation**: tentative d'utilisation de **XGBoost** (si installé);
   sinon **RandomForest**.
5. **Évaluation**: Metric principale **MAE** (Mean Absolute Error) sur la validation, avec threshold 0.5 pour transformer probabilités en 0/1.
6. **Retrain** sur l'ensemble du train (train+val) puis prédiction sur `Test.csv`.

## 5. Résultats (résumé obtenu durant l'exécution)
- Validation MAE observée (exécutée dans l'environnement): ~0.116
- Validation Accuracy: ~0.884
- Feature importantes (top): `cellphone_access`, `education_level`, `job_type`, `location_type`, `marital_status`.

## 6. Fichiers produits
- Notebook: `project_pipeline_notebook.ipynb` (contient la pipeline complète, à exécuter telle quelle).
- Fichier de soumission: `submission.csv` (format `uniqueid x country`, `bank_account` 0/1).
- Ce rapport: `project_report.md` (actuel).

## 7. Interprétation rapide
- L'accès au téléphone (`cellphone_access`) et le niveau d'éducation sont des facteurs fortement corrélés à la possession d'un compte.
- Les travailleurs formels ont plus de chances d'avoir un compte que les dépendants ou les personnes recevant des remittances.

## 8. Recommandations / prochaines étapes
1. **Tuning** des hyperparamètres (GridSearch/RandomizedSearch) pour XGBoost.
2. Tester LightGBM / CatBoost (peuvent mieux gérer catégorielles).
3. Générer des features additionnelles (bins d'âge, interactions job×education, indicateur d'urbanisation×éducation).
4. Faire une validation croisée stratifiée pour robustesse.


## 9. Création et sauvegarde du fichier test_prédictions.csv
---
*Fait automatiquement via la pipeline fournie.*
