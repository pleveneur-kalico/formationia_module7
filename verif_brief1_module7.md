# Vérification — Brief 1 Module 7 : Maintenance prédictive et évolution architecture FastIA

> **Fichier de suivi :** ce qui est demandé → ce qui est fait → comment tester.
> Chaque étape est validée par l'apprenant avant de passer à la suivante.

---

## Étape 0 — Mise en place de l'environnement

### Ce qui est demandé (issu de `brief1_module7.md`)

| # | Demande | Source |
|---|---|---|
| 0.1 | Analyser le projet FastIA (M2) pour connaître les outils utilisés | Brief §Prérequis, Plan étape 0 |
| 0.2 | Préparer l'environnement Python (venv, dépendances) | Brief §Prérequis |
| 0.3 | Créer la structure de dossiers (docs/, reports/) | Plan étape 0 |
| 0.4 | Installer : pandas, numpy, matplotlib, seaborn, missingno, scikit-learn, xgboost, imbalanced-learn, jupyter, ipykernel, mlflow, optuna | Plan étape 0.2 |

### Ce qui a été fait

| # | Action | Statut |
|---|---|---|
| 0.1 | Analyse de `C:\formationia\M2` : lu requirements.txt, pyproject.toml, docker-compose.yml, README.md, api.py, endpoints.py, schema.sql, architecture_cible.md, drift.py, optimize.py, train.py, app.py (dashboard), generate_datasets.py (M7) | ✅ |
| 0.2 | Création AGENTS.md avec synthèse des outils M2 et instructions projet M7 | ✅ |
| 0.3 | Création PLAN_brief1_module7.md avec plan complet | ✅ |
| 0.4 | Création verif_brief1_module7.md (ce fichier) | ✅ |
| 0.5 | Vérification/Création du venv M7 | ✅ (Python 3.14, venv créé dans C:\formationia\M7\venv) |
| 0.6 | Installation des dépendances | ✅ (pandas 2.3.3, numpy 2.4.6, matplotlib 3.10.9, seaborn 0.13.2, scikit-learn 1.8.0, xgboost 3.2.0, imbalanced-learn 0.14.1, mlflow 3.12.0, optuna 4.8.0, jupyter, ipykernel) |
| 0.7 | Création dossiers docs/, docs/adr/, reports/ | ✅ |

### Comment tester

```cmd
:: 1. Vérifier que le venv existe et s'active
cd C:\formationia\M7
venv\Scripts\activate
python --version
:: Doit afficher Python 3.11.x

:: 2. Vérifier les dépendances installées
venv\Scripts\python.exe -c "import pandas; print('pandas', pandas.__version__)"
venv\Scripts\python.exe -c "import numpy; print('numpy', numpy.__version__)"
venv\Scripts\python.exe -c "import matplotlib; print('matplotlib', matplotlib.__version__)"
venv\Scripts\python.exe -c "import seaborn; print('seaborn', seaborn.__version__)"
venv\Scripts\python.exe -c "import sklearn; print('scikit-learn', sklearn.__version__)"
venv\Scripts\python.exe -c "import xgboost; print('xgboost', xgboost.__version__)"
venv\Scripts\python.exe -c "import imblearn; print('imbalanced-learn', imblearn.__version__)"
venv\Scripts\python.exe -c "import mlflow; print('mlflow', mlflow.__version__)"
venv\Scripts\python.exe -c "import optuna; print('optuna', optuna.__version__)"

:: 3. Vérifier les dossiers créés
dir docs
dir docs\adr
dir reports
```

---

## Étape 1 — EDA + Réflexion Ingestion

### Ce qui est demandé

| # | Demande |
|---|---|
| 1.1 | Charger les deux CSV, examiner shape, dtypes, valeurs manquantes par colonne |
| 1.2 | Distribution de PanneLabel : taux de pannes, déséquilibre de classes |
| 1.3 | Statistiques par TypeEquipement, par Site, par Fabricant |
| 1.4 | 6+ visualisations : histogrammes, matrice de corrélation, boxplots par PanneLabel, répartition pannes par TypeEquipement, évolution temporelle taux de pannes, heatmap valeurs manquantes |
| 1.5 | Audit de qualité : tableau des problèmes avec nombre d'occurrences et impact |
| 1.6 | Cellule Markdown « Architecture — Ingestion » : loaders existants réutilisables ? Validations Pydantic ? Schéma compatible ? Déduplication ? |

### Ce qui a été fait

| # | Action | Statut |
|---|---|---|
| 1.1 | Charger les deux CSV, examiner shape, dtypes, valeurs manquantes | OK |
| 1.2 | Distribution de PanneLabel, desequilibre de classes | OK (~12% pannes, ratio 7:1) |
| 1.3 | Statistiques par TypeEquipement, Site, Fabricant | OK |
| 1.4 | 6+ visualisations (histogrammes, correlation, boxplots, pannes/type, temporel, heatmap) | OK (6 graphs dans reports/) |
| 1.5 | Audit de qualite : tableau problemes avec occurrences et impact | OK (13 problemes quantifies) |
| 1.6 | Cellule Markdown Architecture Ingestion (loaders, Pydantic, schema, dedup) | OK |

### Comment tester

```cmd
:: Ouvrir le notebook
cd C:\formationia\M7
venv\Scripts\activate
venv\Scripts\python.exe -m jupyter notebook
:: Exécuter toutes les cellules de la section EDA
:: Vérifier que les 6+ graphiques s'affichent sans erreur
:: Vérifier que le tableau d'audit qualité contient au moins 5 problèmes quantifiés
```

---

## Étape 2 — Préparation des données + Réflexion Éthique

### Ce qui est demandé

| # | Demande |
|---|---|
| 2.1-2.10 | Toute la preparation : nettoyage, imputation, jointure, 7 features, encodage, split, donnees personnelles, question Operateur, reflexion architecture | OK |

### Comment tester

```cmd
:: Dans le notebook, exécuter la section Préparation
:: Vérifier shape après jointure et nettoyage
:: Vérifier qu'il n'y a plus de NaN (sauf choix délibéré)
:: Vérifier les 5+ features dérivées dans le DataFrame
:: Vérifier le split : tailles train/val/test, stratification conservée
```

---

## Étape 3 — Benchmark modèles + Réflexion MLOps

### Ce qui est demandé

| # | Demande |
|---|---|
| 3.1 | Baseline : Logistic Regression avec hyperparamètres par défaut |
| 3.2 | Benchmark : Random Forest, XGBoost, Gradient Boosting — au minimum |
| 3.3 | 6 métriques par modèle : Accuracy, Precision, Recall, F1, ROC AUC, Matrice de confusion |
| 3.4 | Courbes ROC comparées (tous modèles sur un même graphique) |
| 3.5 | Barplot comparatif des métriques |
| 3.6 | Feature importance du meilleur modèle (barplot top 15) |
| 3.7 | Optimisation : Optuna ou GridSearchCV sur le meilleur modèle |
| 3.8 | Logger dans MLflow : hyperparamètres, métriques, modèle |
| 3.9 | Évaluation finale sur jeu de test (jamais utilisé avant) — tableau de synthèse |
| 3.10 | Cellule Markdown « Architecture — MLOps » : MLflow XGBoost vs Transformer, PSI drift adaptable ?, taille modèle |

### Ce qui a été fait

| # | Action | Statut |
|---|---|---|
| ... | ... | ⬜ |

### Comment tester

```cmd
:: Dans le notebook, exécuter la section Benchmark
:: Vérifier que les 4 modèles sont entraînés et évalués
:: Vérifier courbes ROC et barplot comparatif
:: Vérifier que le modèle final a ROC AUC > 0.85 sur le test
:: Vérifier MLflow : mlflow ui → http://localhost:5000 → le run doit apparaître
```

---

## Étape 4 — Analyse des risques et qualification

### Ce qui est demandé

| # | Demande |
|---|---|
| 4.1 | Matrice de conséquences des erreurs (faux négatif = risque sécurité) |
| 4.2 | Recall = métrique prioritaire — justifier |
| 4.3 | Recommander un seuil de décision adapté — courbe precision-recall |
| 4.4 | Analyse de biais : métriques par Site et par TypeEquipement |
| 4.5 | Qualification AI Act : annexe III point 6, haut risque ? — dans `docs/analyse_risques_maintenance.md` |
| 4.6 | Tableau comparatif éthique FastIA vs MaintenancePro |

### Ce qui a été fait

| # | Action | Statut |
|---|---|---|
| ... | ... | ⬜ |

### Comment tester

```cmd
:: Vérifier docs/analyse_risques_maintenance.md existe
:: Contenu : qualification AI Act avec référence annexe III, tableau comparatif éthique
:: Dans le notebook : matrice d'impact, courbe precision-recall, analyse biais par Site/Type
```

---

## Étape 5 — Évolution de l'architecture

### Ce qui est demandé

| # | Demande |
|---|---|
| 5.1 | Tableau d'écart consolidé (8+ dimensions) dans `docs/evolution_architecture.md` |
| 5.2 | ≥5 éléments directement réutilisables — avec justification issue de l'expérience |
| 5.3 | ≥5 éléments qui doivent évoluer — avec justification |
| 5.4 | ADR-001 dans `docs/adr/ADR-001.md` — format standard avec alternatives |
| 5.5 | ADR-002 dans `docs/adr/ADR-002.md` — format standard avec alternatives |
| 5.6 | Diagramme Mermaid d'architecture cible supportant les 2 projets |

### Ce qui a été fait

| # | Action | Statut |
|---|---|---|
| ... | ... | ⬜ |

### Comment tester

```cmd
:: Vérifier docs/evolution_architecture.md existe
:: Contient tableau d'écart avec ≥8 dimensions
:: Contient ≥5 réutilisables ET ≥5 à évoluer (avec justifications)
:: Contient diagramme Mermaid
:: Vérifier docs/adr/ADR-001.md et ADR-002.md existent
:: Format : Statut, Contexte, Décision, Alternatives, Conséquences
```

---

## Étape 6 — Documentation et livrables

### Ce qui est demandé

| # | Demande |
|---|---|
| 6.1 | Model card (`docs/model_card_maintenance.md`) au format Mitchell et al. (2019) |
| 6.2 | Model card contient : Model Details, Intended Use, Out-of-Scope Uses, Training Data, Evaluation Data, Metrics, Ethical Considerations, Caveats and Recommendations |
| 6.3 | README — section « Module 7 » avec résumé, instructions, résultats clés |

### Ce qui a été fait

| # | Action | Statut |
|---|---|---|
| ... | ... | ⬜ |

### Comment tester

```cmd
:: Vérifier docs/model_card_maintenance.md existe
:: Vérifier les 8 sections requises
:: Vérifier le README contient la section Module 7
```

---

## Récapitulatif final des livrables

| Livrable | Emplacement | Statut |
|---|---|---|
| `AGENTS.md` | Racine M7 | ✅ |
| `PLAN_brief1_module7.md` | Racine M7 | ✅ |
| `verif_brief1_module7.md` | Racine M7 | ✅ |
| `notebook_module7.ipynb` | Racine M7 | ⬜ |
| `docs/analyse_risques_maintenance.md` | docs/ | ⬜ |
| `docs/evolution_architecture.md` | docs/ | ⬜ |
| `docs/adr/ADR-001.md` | docs/adr/ | ⬜ |
| `docs/adr/ADR-002.md` | docs/adr/ | ⬜ |
| `docs/model_card_maintenance.md` | docs/ | ⬜ |
