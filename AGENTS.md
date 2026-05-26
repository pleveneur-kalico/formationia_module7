# AGENTS.md — Instructions pour le projet Module 7

## Contexte

Ce projet fait partie d'une formation IA (Modules 0 à 7). Le module 7 (M7) consiste à réaliser un projet de **ML classique sur données tabulaires** (maintenance prédictive industrielle) tout en évaluant l'architecture **FastIA** existante (projet M2, stack NLP/Transformer) pour proposer ses évolutions.

## Environnement de travail

- **OS** : Windows — toutes les commandes shell sont en **cmd (Command Prompt)**, PAS PowerShell
- **Python** : 3.11, environnement virtuel `venv/`
- **Activation venv** : `venv\Scripts\activate`
- **Working directory** : `C:\formationia\M7`

## Projet de référence (à analyser)

Le projet FastIA se trouve dans `C:\formationia\M2`. Il contient :

| Élément | Technologie |
|---|---|
| API | FastAPI + Uvicorn |
| Modèle principal | Llama 3.2 1B + LoRA (HuggingFace) |
| Modèles enrichissement | FastText (langue), DistilCamembert (sentiment) |
| Base de données | MySQL 8.0 (SQLAlchemy + PyMySQL) |
| Tracking/Registry | MLflow |
| Versionnement données | DVC |
| CI/CD | GitHub Actions |
| Optimisation HP | Optuna |
| Monitoring | PSI drift detection, Prometheus metrics |
| Dashboard | Streamlit |
| Conteneurisation | Docker + Docker Compose (4 services: db, api, mlflow, dashboard) |
| Tests | Pytest |
| Logging | Loguru |
| Validation | Pydantic |
| Linting | Ruff |
| NLP | spaCy, BeautifulSoup4, NLTK |

### Structure des sources du projet FastIA

```
C:\formationia\M2\src\
├── api/            # FastAPI (main.py, endpoints.py, schemas.py)
├── dashboard/      # Streamlit (app.py)
├── data/           # Augmentation de données (augmentation.py)
├── evaluation/     # Benchmark comparaison modèles (compare.py, run_benchmark.py)
├── monitoring/     # Métriques, drift PSI (drift.py, metrics.py, middleware.py)
├── pipeline/       # Pipeline données (load, clean, anonymize, augment, enrich, validate, route, run)
├── security/       # Sanitizer d'entrée (input_sanitizer.py)
├── sources/        # Loaders ingestion (email_loader, web_loader, chat_loader, dedup, integrate)
├── storage/        # Persistance MySQL (load.py, dump.py, schema.sql, init_db.py)
└── training/       # Optimisation Optuna, réentraînement (optimize.py, retrain.py)
```

## Données du projet M7

Deux fichiers CSV dans `C:\formationia\M7\data\` :

- **equipements.csv** : ~400 équipements industriels (ID, Site, Région, Responsable, Email, Téléphone, Type, Fabricant, DateInstallation, Puissance, Localisation, Criticité)
- **mesures_capteurs.csv** : ~10 000 relevés capteurs (ID, EquipementID, Date, Température, Vibration, Pression, Consommation, Bruit, HeuresDepuisMaintenance, Opérateur, PanneLabel 0/1)

Qualité : valeurs aberrantes, manquantes, doublons, orphelins, formats téléphone variés, données personnelles (Responsable, Email, Téléphone, Opérateur).

## Instructions générales pour l'assistant

1. **Toujours utiliser cmd**, pas PowerShell. Exemple : `dir` pas `ls`, `venv\Scripts\activate` pas `source venv/bin/activate`.
2. **Avant toute tâche**, se référer au fichier `brief1_module7.md` pour les consignes détaillées.
3. **Consulter le projet M2** (`C:\formationia\M2`) pour connaître les outils et l'architecture existante.
4. **Le notebook** `notebook_module7.ipynb` est le livrable principal — toutes les étapes ML y sont consignées avec les réflexions architecturales en cellules Markdown.
5. **Les documents docs/** doivent être créés selon les spécifications du brief.
6. **Respecter scrupuleusement** chaque livrable demandé : ne rien oublier.
7. Pour les commandes Python, toujours préfixer par l'activation du venv : `venv\Scripts\python.exe -m ...` ou `venv\Scripts\pip.exe install ...`.

## Dépendances probables à installer

Le projet M7 nécessitera au minimum :
```
pandas, numpy, matplotlib, seaborn, missingno
scikit-learn, xgboost, imbalanced-learn (SMOTE)
jupyter, ipykernel
mlflow, optuna
shap (bonus)
```

Vérifier aussi si le venv du M2 peut être réutilisé ou s'il faut un nouveau venv M7.
