# Ressources — Module 7

## Cadre du module

M7 introduit le ML classique sur donnees tabulaires dans le parcours. On construit un modele de classification binaire pour la maintenance predictive (XGBoost, RandomForest) puis on evalue l'architecture FastIA (construite pour le NLP) pour proposer les evolutions necessaires au support de projets multi-modalite.

---

## ML classique — scikit-learn

### Guides et documentation

- [scikit-learn — User Guide](https://scikit-learn.org/stable/user_guide.html) — guide complet
- [scikit-learn — Getting Started](https://scikit-learn.org/stable/getting_started.html) — prise en main rapide
- [scikit-learn — API Reference](https://scikit-learn.org/stable/modules/classes.html) — reference exhaustive

### Modeles de classification

- [RandomForestClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html)
- [GradientBoostingClassifier](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.GradientBoostingClassifier.html)
- [LogisticRegression](https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html)
- [XGBoost — Documentation](https://xgboost.readthedocs.io/en/stable/) — modele de boosting haute performance
- [XGBoost — Python API](https://xgboost.readthedocs.io/en/stable/python/python_api.html)
- [LightGBM — Documentation](https://lightgbm.readthedocs.io/en/latest/) — alternative a XGBoost (bonus)

### Evaluation et metriques

- [scikit-learn — Model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html) — toutes les metriques
- [scikit-learn — classification_report](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.classification_report.html) — rapport de classification
- [scikit-learn — confusion_matrix](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.confusion_matrix.html)
- [scikit-learn — roc_auc_score, RocCurveDisplay](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_auc_score.html)
- [scikit-learn — cross_val_score](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.cross_val_score.html)

### Pipelines et preprocessing

- [scikit-learn — Pipeline](https://scikit-learn.org/stable/modules/generated/sklearn.pipeline.Pipeline.html)
- [scikit-learn — ColumnTransformer](https://scikit-learn.org/stable/modules/generated/sklearn.compose.ColumnTransformer.html) — preprocessing par type de colonne
- [scikit-learn — OneHotEncoder, OrdinalEncoder, LabelEncoder](https://scikit-learn.org/stable/modules/preprocessing.html#encoding-categorical-features)
- [scikit-learn — StandardScaler, MinMaxScaler](https://scikit-learn.org/stable/modules/preprocessing.html#standardization-or-mean-removal-and-variance-scaling)
- [scikit-learn — SimpleImputer](https://scikit-learn.org/stable/modules/generated/sklearn.impute.SimpleImputer.html) — imputation des valeurs manquantes

### Optimisation des hyperparametres

- [scikit-learn — GridSearchCV](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.GridSearchCV.html)
- [scikit-learn — RandomizedSearchCV](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.RandomizedSearchCV.html)
- [Optuna — scikit-learn integration](https://optuna.readthedocs.io/en/stable/reference/integration.html#sklearn) — deja vu en M6

---

## Gestion du desequilibre de classes

- [imbalanced-learn — Documentation](https://imbalanced-learn.org/stable/) — SMOTE, undersampling, oversampling
- [imbalanced-learn — SMOTE](https://imbalanced-learn.org/stable/references/generated/imblearn.over_sampling.SMOTE.html)
- [scikit-learn — class_weight='balanced'](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestClassifier.html) — ponderation des classes
- [XGBoost — scale_pos_weight](https://xgboost.readthedocs.io/en/stable/parameter.html) — equivalent XGBoost
- [He & Garcia — Learning from Imbalanced Data (2009)](https://ieeexplore.ieee.org/document/5128907) — article de reference

---

## Feature engineering

- [Feature Engineering for Machine Learning (Zheng & Casari)](https://www.oreilly.com/library/view/feature-engineering-for/9781491953235/) — ouvrage de reference
- [Pandas — Documentation](https://pandas.pydata.org/docs/) — manipulation de donnees
- [Pandas — Merging/joining](https://pandas.pydata.org/docs/user_guide/merging.html) — jointure des tables
- [Pandas — Time series](https://pandas.pydata.org/docs/user_guide/timeseries.html) — extraction de features temporelles

---

## Visualisation et EDA

- [Matplotlib — Documentation](https://matplotlib.org/stable/contents.html)
- [Seaborn — Documentation](https://seaborn.pydata.org/) — visualisations statistiques
- [Seaborn — heatmap](https://seaborn.pydata.org/generated/seaborn.heatmap.html) — matrices de correlation et valeurs manquantes
- [Seaborn — boxplot](https://seaborn.pydata.org/generated/seaborn.boxplot.html) — distributions par classe
- [missingno — Visualizing missing data](https://github.com/ResidentMario/missingno) — heatmap des valeurs manquantes

---

## Explicabilite

- [SHAP — Documentation](https://shap.readthedocs.io/en/latest/) — valeurs de Shapley pour l'explicabilite
- [SHAP — TreeExplainer](https://shap.readthedocs.io/en/latest/generated/shap.TreeExplainer.html) — optimise pour les modeles a base d'arbres
- [scikit-learn — feature_importances_](https://scikit-learn.org/stable/auto_examples/ensemble/plot_forest_importances.html) — importance des features (Random Forest, Gradient Boosting)
- [Permutation importance](https://scikit-learn.org/stable/modules/permutation_importance.html) — methode model-agnostic

---

## Ethique et reglementation

- [AI Act — Texte integral (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — reglement (UE) 2024/1689
- [AI Act — Annexe III](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — classification des systemes a haut risque (point 6 : composants de securite des produits)
- [CNIL — Guide IA et RGPD](https://www.cnil.fr/fr/intelligence-artificielle/guide) — recommandations
- [RGPD — Article 22](https://www.cnil.fr/fr/reglement-europeen-protection-donnees/chapitre3/article22) — decisions individuelles automatisees
- [Mitchell et al. — Model Cards (2019)](https://arxiv.org/abs/1810.03993) — documentation des modeles
- [Commission europeenne — Lignes directrices pour une IA digne de confiance](https://digital-strategy.ec.europa.eu/en/library/ethics-guidelines-trustworthy-ai)

---

## Architecture

- [Architecture Decision Records (ADR)](https://adr.github.io/) — format et bonnes pratiques
- [MLflow — scikit-learn integration](https://mlflow.org/docs/latest/models.html#scikit-learn-sklearn) — enregistrement de modeles sklearn
- [MLflow — XGBoost integration](https://mlflow.org/docs/latest/models.html#xgboost-xgboost) — enregistrement de modeles XGBoost
- [Michael Nygard — Documenting Architecture Decisions](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions) — article fondateur
- [Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html) — patterns de decouplage

---

## Outillage existant (rappel)

- [Docker Compose](https://docs.docker.com/compose/) — orchestration
- [MLflow](https://mlflow.org/) — tracking et registre
- [DVC](https://dvc.org/) — versionnement des donnees
- [GitHub Actions](https://docs.github.com/en/actions) — CI/CD
- [FastAPI](https://fastapi.tiangolo.com/) — API
- [Streamlit](https://docs.streamlit.io/) — dashboards
- [PostgreSQL](https://www.postgresql.org/docs/) — base de donnees
- [Pytest](https://docs.pytest.org/) — tests
- [Optuna](https://optuna.readthedocs.io/) — optimisation (vu en M6)

---

## Donnees et artefacts

| Source | Fichier | Description |
|---|---|---|
| Equipements | `data/equipements.csv` | 400 equipements avec site, type, fabricant, criticite, donnees personnelles |
| Mesures capteurs | `data/mesures_capteurs.csv` | ~10 000 releves capteurs avec PanneLabel (0/1) |
| Generateur | `generate_datasets.py` | Script de generation des donnees synthetiques |
| Stack FastIA | M0-M6 | Architecture existante a evaluer (code, docs, docker-compose, CI/CD) |
