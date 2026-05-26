# PLAN — Brief 1 Module 7 : Maintenance prédictive et évolution architecture FastIA

> **Plan d'exécution détaillé — à suivre étape par étape.**
> Chaque étape = une phase de travail concrète, dans l'ordre.
> Les commandes sont en **cmd Windows**. Le venv est activé avant chaque commande Python.

---

## Étape 0 — Mise en place de l'environnement

### 0.1 Analyser le projet FastIA (M2)
- [ ] Explorer la structure de `C:\formationia\M2\src\` et `C:\formationia\M2\docs\`
- [ ] Lire les fichiers clés : `requirements.txt`, `docker-compose.yml`, `api.py`, `train.py`, `README.md`
- [ ] Noter les outils utilisés : FastAPI, MLflow, DVC, Optuna, Docker, MySQL, Llama 3.2 1B + LoRA, PEFT, Transformers, FastText, DistilCamembert, Streamlit, Pytest, Loguru, Pydantic, Ruff, scikit-learn, Pandas

### 0.2 Préparer l'environnement M7
- [ ] Vérifier si un venv existe déjà dans `C:\formationia\M7\`
- [ ] Si non, créer un venv : `python -m venv venv`
- [ ] Activer : `venv\Scripts\activate`
- [ ] Installer les dépendances nécessaires :
  ```
  pip install pandas numpy matplotlib seaborn missingno scikit-learn xgboost imbalanced-learn jupyter ipykernel mlflow optuna
  ```
- [ ] Vérifier les imports : `venv\Scripts\python.exe -c "import pandas, numpy, sklearn, xgboost, mlflow, optuna; print('OK')"`

### 0.3 Créer la structure de dossiers M7
- [ ] `docs\` (existe peut-être déjà — vérifier)
- [ ] `docs\adr\`
- [ ] `reports\`
- [ ] Démarrer le notebook : `venv\Scripts\python.exe -m jupyter notebook`

---

## Étape 1 — EDA + Réflexion Ingestion (1h30)

### 1.1 Exploration des données — Notebook (section « EDA »)

- [ ] **Charger les CSV** : `pd.read_csv("data/equipements.csv")` et `pd.read_csv("data/mesures_capteurs.csv")`
- [ ] **Examiner shape, dtypes** : `.shape`, `.dtypes`, `.info()`
- [ ] **Valeurs manquantes par colonne** : `.isnull().sum()`, `.isnull().mean()*100`
- [ ] **Distribution de PanneLabel** : `.value_counts(normalize=True)` — taux de pannes, déséquilibre (~12% attendu)
- [ ] **Statistiques descriptives** : `.describe()` pour les numériques
- [ ] **Statistiques par TypeEquipement** : groupby TypeEquipement → PanneLabel, count
- [ ] **Statistiques par Site** : groupby Site → PanneLabel
- [ ] **Statistiques par Fabricant** : groupby Fabricant → PanneLabel

### 1.2 Visualisations (minimum 6)

- [ ] **1. Histogrammes des variables numériques** : temp, vibration, pression, conso, bruit, heures — subplots matplotlib ou seaborn
- [ ] **2. Matrice de corrélation** : heatmap seaborn des variables numériques
- [ ] **3. Boxplots par PanneLabel** : boxplots des variables capteurs (temp, vibration, pression, conso, bruit) — normal vs panne côte à côte
- [ ] **4. Répartition des pannes par TypeEquipement** : barplot ou countplot
- [ ] **5. Évolution temporelle du taux de pannes** : groupby mois/DateMesure → mean PanneLabel → lineplot
- [ ] **6. Heatmap des valeurs manquantes** : `missingno.matrix()` ou `seaborn.heatmap(isnull())`

### 1.3 Audit de qualité

- [ ] **Tableau des problèmes** avec colonnes : Problème, Nombre d'occurrences, Impact
  - Temperature_C = -999/999 (aberrantes)
  - Temperature_C manquantes
  - Pression_bar < 0 (négatives)
  - Pression_bar manquantes
  - Vibration manquantes
  - Consommation_kWh < 0 (négatives)
  - NiveauSonore_dB > 130 (hors bornes)
  - Doublons exacts (mêmes valeurs toutes colonnes sauf MesureID)
  - Orphelins (mesures dont EquipementID n'existe pas dans equipements.csv)
  - DateInstallation manquantes dans equipements
  - Formats téléphone variés/invalides
  - Responsable manquant (EQ0003, Site Lille = champ vide)

### 1.4 Réflexion architecturale — Cellule Markdown « Architecture — Ingestion »

- [ ] **Loaders existants réutilisables ?**
  - `src/sources/email_loader.py`, `web_loader.py`, `chat_loader.py` → conçus pour texte (mbox, JSON, CSV de chat)
  - Chargement CSV tabulaire = `pd.read_csv()` suffit, pas besoin de loader complexe
  - PATTERN de loader réutilisable (classe Loader + validation) mais pas le CODE
- [ ] **Validations Pydantic à ajouter ?**
  - Actuel : validation sur `RawDemande` (texte, catégorie)
  - À ajouter : `CapteurMesure` (numériques + bornes), `Equipement` (clé étrangère)
- [ ] **Schéma PostgreSQL compatible ?**
  - Table `demandes` = centrée texte. Incompatible avec données capteurs.
  - Faudrait un nouveau schéma (table `equipements`, table `mesures`, table `pannes`)
- [ ] **Déduplication cross-canal applicable ?**
  - M3 : hash normalisé + fenêtre temporelle pour éviter doublons email/web/chat
  - Pour capteurs : un même relevé ne viendra pas de deux canaux → pas applicable
  - MAIS doublons exacts à détecter (même équipement + même timestamp → doublon probable)

---

## Étape 2 — Préparation des données + Réflexion Éthique (2h)

### 2.1 Nettoyage

- [ ] **Remplacer les aberrantes par NaN** :
  - `Temperature_C ∈ {-999, 999}` → NaN
  - `Pression_bar < 0` → NaN
  - `Consommation_kWh < 0` → NaN
  - `NiveauSonore_dB > 130` → NaN
- [ ] **Supprimer les doublons exacts** : `drop_duplicates()` (garder première occurrence, sauf MesureID différent)
  - Identifier : même EquipementID + même DateMesure + mêmes valeurs capteurs = doublon
- [ ] **Traiter les orphelins** : mesures dont `EquipementID` n'est pas dans `equipements.csv`
  - Identifier via `~mesures['EquipementID'].isin(equipements['EquipementID'])`
  - Décision : suppression (5 orphelins ghost EQ0401-EQ0405)
- [ ] **Nettoyer les formats téléphone** : colonne `Telephone` dans equipements — anomalie documentée mais pas bloquante

### 2.2 Imputation

- [ ] **Justifier la stratégie par colonne** dans une cellule Markdown :
  - Temperature_C : médiane par TypeEquipement + Localisation
  - Vibration_mm_s : médiane par TypeEquipement
  - Pression_bar : médiane par TypeEquipement
  - NiveauSonore_dB : médiane par TypeEquipement (après nettoyage des >130)
  - DateInstallation manquante : date médiane des équipements du même Type
- [ ] **Implémenter** avec `SimpleImputer` ou `fillna()`

### 2.3 Jointure

- [ ] Fusion `mesures` + `equipements` sur `EquipementID` : `pd.merge(mesures, equipements, on='EquipementID', how='inner')`
- [ ] Vérifier shape après fusion

### 2.4 Traitement des données personnelles (ETHIQUE)

- [ ] **Identifier les colonnes à caractère personnel** :
  - `Responsable` : nom + prénom → **EXCLURE** (donnée personnelle directe)
  - `Email` : adresse email → **EXCLURE** (donnée personnelle directe, non pertinente pour la prédiction)
  - `Telephone` : numéro → **EXCLURE** (donnée personnelle, formats variés)
  - `Operateur` : initiales → **QUESTION CENTRALE** (voir ci-dessous)
- [ ] **Question clé : garder ou exclure Opérateur ?**
  - Calculer la corrélation `Operateur` ↔ `PanneLabel`
  - Si corrélation forte → utiliser Opérateur = évaluer implicitement la performance d'un employé
  - Recommandation : **EXCLURE Opérateur comme feature** (risque éthique : décision automatisée évaluant un employé → RGPD art. 22 + AI Act)
- [ ] **Comparer avec l'anonymisation M2** :
  - M2 : regex (emails, téléphones) + NER spaCy (noms propres) sur du TEXTE LIBRE
  - Ici : données STRUCTURÉES → les colonnes sont déjà identifiées, on les DROP plutôt qu'anonymiser
  - Différence fondamentale : pas besoin de détecter, juste exclure les colonnes

### 2.5 Feature Engineering (minimum 5 features dérivées)

- [ ] **AgeEquipement_jours** : `(DateMesure - DateInstallation).days` — vieux équipements = plus de pannes
- [ ] **RatioConso** : `Consommation_kWh / PuissanceNominale_kW` — surconsommation = signe de dégradation
- [ ] **HeureJour** : `DateMesure.dt.hour` — pannes plus fréquentes la nuit ?
- [ ] **Mois** : `DateMesure.dt.month` — saisonnalité ?
- [ ] **TempXVibration** : `Temperature_C * Vibration_mm_s` — interaction température-vibration
- [ ] **Bonus additionnel** : `HeuresDepuisDerniereMaintenance_Log` (log transform), `JourSemaine`

### 2.6 Encodage des variables catégorielles

- [ ] Colonnes à encoder : `TypeEquipement`, `Fabricant`, `Localisation`, `NiveauCriticite`, `Site`, `Region`
- [ ] **Justifier le choix** dans une cellule Markdown :
  - `TypeEquipement` (5 valeurs) → One-Hot Encoding (pas d'ordre naturel)
  - `Fabricant` (5 valeurs) → One-Hot Encoding
  - `Localisation` (5 valeurs) → One-Hot Encoding
  - `NiveauCriticite` (4 valeurs) → **Ordinal** : Basse=1, Moyenne=2, Haute=3, Critique=4 (ordre naturel)
  - `Site` (6 valeurs) → One-Hot Encoding
  - `Region` (6 valeurs) → One-Hot Encoding

### 2.7 Split train/val/test + Déséquilibre

- [ ] **Split stratifié** : `train_test_split(stratify=y, random_state=42)` — 70/15/15 ou 80/10/10
  - D'abord train (70%) / temp (30%), puis temp → val (15%) / test (15%)
- [ ] **Documenter la stratégie déséquilibre** (~12% pannes) :
  - Option 1 : `class_weight='balanced'` dans les modèles sklearn
  - Option 2 : `scale_pos_weight` dans XGBoost
  - Option 3 : SMOTE (`imblearn.over_sampling.SMOTE`)
  - Justifier le choix : commencer par class_weight, tester SMOTE si insuffisant

### 2.8 Réflexion architecturale + éthique — Cellule Markdown « Architecture — Données & Éthique »

- [ ] **Données personnelles** : lister chaque colonne, décision (exclure/anonymiser/conserver), justification
- [ ] **Question Opérateur** : corrélation avec PanneLabel, risque RGPD art. 22, décision argumentée
- [ ] **Datasheet Gebru** : format adapté pour dataset industriel ? Oui pour la structure, mais contenu différent (capteurs vs texte). Recommander une adaptation.
- [ ] **Anonymisation M2 vs M7** : tableau comparatif structuré vs texte libre

---

## Étape 3 — Benchmark modèles + Réflexion MLOps (3h)

### 3.1 Baseline — Logistic Regression

- [ ] Entraîner `LogisticRegression(max_iter=1000, random_state=42)` avec paramètres par défaut
- [ ] Calculer sur validation : accuracy, precision, recall, F1, ROC AUC, matrice de confusion
- [ ] Stocker les métriques dans un dict pour comparaison

### 3.2 Benchmark — 3 modèles supplémentaires

- [ ] **Random Forest** : `RandomForestClassifier(random_state=42)` — entraîner, évaluer
- [ ] **XGBoost** : `XGBClassifier(random_state=42, eval_metric='logloss')` — entraîner, évaluer
- [ ] **Gradient Boosting** : `GradientBoostingClassifier(random_state=42)` — entraîner, évaluer
- [ ] Pour chaque modèle : accuracy, precision, recall, F1, ROC AUC, matrice de confusion

### 3.3 Visualisations benchmark

- [ ] **Courbes ROC comparées** : toutes les courbes sur un même graphique matplotlib
- [ ] **Barplot comparatif des métriques** : grouped bar chart (accuracy, precision, recall, F1, ROC AUC)
- [ ] **Feature importance du meilleur modèle** : barplot top 15 features (Random Forest ou XGBoost)

### 3.4 Optimisation — Meilleur modèle

- [ ] Sélectionner le meilleur modèle du benchmark (probablement XGBoost)
- [ ] **Optuna** (comme en M6) :
  - Définir `objective(trial)` avec hyperparamètres à optimiser : n_estimators, max_depth, learning_rate, subsample, colsample_bytree, min_child_weight
  - Lancer 20-30 essais avec `TPESampler`
  - Logger dans MLflow (paramètres + métriques + modèle)
- [ ] Alternative : `GridSearchCV` ou `RandomizedSearchCV`
- [ ] Visualiser l'optimisation : optimization history plot, parameter importance

### 3.5 Évaluation finale sur jeu de test

- [ ] Tableau de synthèse :

| Modèle | Accuracy | Precision | Recall | F1 | ROC AUC |
|---|---|---|---|---|---|
| Baseline (LogReg) | ... | ... | ... | ... | ... |
| Random Forest | ... | ... | ... | ... | ... |
| XGBoost | ... | ... | ... | ... | ... |
| Gradient Boosting | ... | ... | ... | ... | ... |
| **Meilleur optimisé** | **...** | **...** | **...** | **...** | **...** |

- [ ] Objectif : ROC AUC > 0.85 sur le test

### 3.6 Réflexion architecturale — Cellule Markdown « Architecture — MLOps »

- [ ] **MLflow + XGBoost vs Transformer** :
  - Tester `mlflow.sklearn.log_model()` ou `mlflow.xgboost.log_model()`
  - Comparer avec `mlflow.transformers.log_model()` de M1/M6
  - Différences : pas de tokenizer, pas de config.json, modèle plus léger
  - Le registry et la promotion (Staging → Production) fonctionnent pareil
- [ ] **Optuna + MLflow** :
  - Même callback d'intégration qu'en M6 → fonctionne pour sklearn
- [ ] **Monitoring drift PSI** :
  - Module `src/monitoring/drift.py` — basé sur distributions catégorielles (langue, sentiment)
  - Pour tabulaire : features numériques continues → PSI nécessite discrétisation/binning
  - ADAPTATION NÉCESSAIRE : binning automatique avant PSI
- [ ] **Taille du modèle** :
  - XGBoost ~10 MB vs LoRA adapter ~1 GB
  - Impact serving : chargement plus rapide, moins de RAM, pas besoin de GPU
  - Stockage MLflow : artefacts plus petits, téléchargement plus rapide

---

## Étape 4 — Analyse des risques et qualification (1h30)

### 4.1 Matrice d'impact et seuil de décision — Notebook section « Impact et seuil »

- [ ] **Matrice de conséquences** (tableau Markdown) :

| | Panne prédite (positif) | Normal prédit (négatif) |
|---|---|---|
| **Panne réelle** | ✅ Maintenance préventive réussie | ❌ Panne non anticipée → risque sécurité, arrêt production |
| **Normal réel** | ⚠️ Maintenance inutile → coût économique | ✅ Fonctionnement normal |

- [ ] **Recall = métrique prioritaire** : un faux négatif = accident ou arrêt de production
- [ ] **Courbe Precision-Recall** : tracer et identifier le seuil optimal
- [ ] **Recommandation de seuil** : abaisser le seuil de classification (ex: 0.3 au lieu de 0.5) pour maximiser le recall
- [ ] Montrer l'effet du changement de seuil sur precision et recall (graphique ou tableau)

### 4.2 Analyse de biais

- [ ] **Métriques par Site** : accuracy, recall, F1 pour chaque site → tableau
- [ ] **Métriques par TypeEquipement** : accuracy, recall, F1 pour chaque type → tableau
- [ ] Identifier les disparités : si un site ou type est systématiquement moins bien prédit
- [ ] Proposer une atténuation (rééquilibrage, collecte de données supplémentaires, modèle par sous-groupe)

### 4.3 Qualification AI Act — `docs/analyse_risques_maintenance.md`

- [ ] **Scope AI Act** : Annexe III, point 6 — « composants de sécurité des produits »
  - Si l'équipement est lié à la sécurité des travailleurs → **haut risque**
  - Si maintenance purement économique → risque limité
  - Les deux coexistent (compresseur = risque sécurité + coût arrêt production) → **HAUT RISQUE** si impact sécurité
- [ ] **Argumentation** : documenter avec référence à l'annexe III
- [ ] **Comparaison FastIA** :
  - FastIA : routage de tickets → risque limité (retard de traitement)
  - MaintenancePro : sécurité physique → risque élevé
  - Mêmes obligations réglementaires ? Non — FastIA = transparence, MaintenancePro = conformité complète (documentation technique, gestion des risques, surveillance humaine, robustesse)

### 4.4 Comparaison éthique — tableau dans `docs/analyse_risques_maintenance.md`

| Dimension | FastIA (NLP, tickets) | MaintenancePro (tabulaire, capteurs) |
|---|---|---|
| Données personnelles | Contenu des messages clients | Noms responsables, identité opérateurs |
| Décision automatisée | Routage prioritaire des tickets | Planification de maintenance |
| Impact d'une erreur | Retard de traitement | Risque pour la sécurité physique |
| Biais potentiel | Linguistique, culturel | Par site, par type d'équipement |
| Cadre réglementaire | RGPD art. 22, AI Act risque limité | RGPD, AI Act potentiellement haut risque |

---

## Étape 5 — Évolution de l'architecture (2h)

### 5.1 Tableau d'écart consolidé — `docs/evolution_architecture.md`

- [ ] Rassembler les observations des étapes 1 à 4 dans le tableau :

| Dimension | FastIA (NLP) | MaintenancePro (tabulaire) | Réutilisable ? |
|---|---|---|---|
| Ingestion | Loaders texte (mbox, JSON, CSV) | CSV numérique, jointure 2 tables | Pattern oui, code non |
| Preprocessing | Tokenisation, NLP | Nettoyage numérique, feature engineering | Non |
| Modèle | Transformer (~1 GB) | XGBoost (~10 MB) | Framework différent |
| Serving | GPU/CPU intensif, >100ms | CPU léger, <10ms | Infra à adapter |
| MLflow | HuggingFace, LoRA | scikit-learn, XGBoost | **Oui** |
| DVC | Datasets JSONL | Datasets CSV | **Oui** |
| CI/CD | Lint, test, benchmark | Idem | **Oui** |
| Monitoring (drift) | PSI sur distributions texte | PSI sur features numériques | Concept oui, features différentes |
| Feedback | Corrections humaines sur prédictions texte | Retours maintenance (panne confirmée/infirmée) | Pattern oui, schema à adapter |

### 5.2 Ce qui est réutilisable (≥5)

1. **MLflow** : tracking + registry fonctionnent pour sklearn/XGBoost comme pour Transformers
2. **DVC** : versionnement de datasets CSV comme JSONL
3. **CI/CD GitHub Actions** : mêmes étapes (lint, test, benchmark, build) — indépendant du type de modèle
4. **Docker Compose** : pattern de services réutilisable,只需 adapter les images
5. **FastAPI** : framework API réutilisable, nouveaux endpoints à ajouter
6. **Optuna** : optimisation bayésienne fonctionne pour tout type de modèle sklearn
7. **Pytest + Loguru** : tests et logging indépendants du domaine

### 5.3 Ce qui doit évoluer (≥5)

1. **Loaders** : nouveau module `src/sources/tabular_loader.py` pour CSV numériques avec jointures
2. **Pipeline preprocessing** : nouveau module `src/pipeline/numeric_pipeline.py` pour nettoyage/imputation numérique (pas de tokenisation)
3. **Schéma base de données** : nouvelles tables `equipements`, `mesures`, `pannes` — différent de `demandes`
4. **Monitoring PSI** : adapter `src/monitoring/drift.py` pour supporter le binning automatique de features continues
5. **Serving** : adapter pour modèle léger CPU (<10ms vs >100ms) — potentiellement pas besoin de GPU
6. **Feedback loop** : schéma de feedback adapté (confirmation/infirmation de panne vs correction de catégorie)
7. **Dashboard** : nouveaux graphiques Streamlit pour données capteurs (séries temporelles, jauges)

### 5.4 Architecture Decision Records — `docs/adr/`

#### ADR-001 : Service d'inférence multi-projet

- [ ] Statut : Proposé
- [ ] Contexte : La stack FastAPI actuelle sert un seul modèle NLP. MaintenancePro utilise un XGBoost
- [ ] Décision : **Microservices par projet** (1 conteneur FastIA NLP, 1 conteneur MaintenancePro)
- [ ] Alternatives :
  - Service générique avec routing par type de projet → complexité de routing, couplage
  - Mono-service avec les deux modèles chargés → lourd, temps de démarrage, dépendances conflictuelles
- [ ] Conséquences : isolation, scalabilité indépendante, mais duplication de l'infra FastAPI

#### ADR-002 : Pipeline de données générique vs pipelines séparées

- [ ] Statut : Proposé
- [ ] Contexte : Préprocessing radicalement différent entre NLP (tokenisation, anonymisation texte) et tabulaire (imputation, feature engineering numérique)
- [ ] Décision : **Pipelines séparées par type de projet**, avec interface commune (entrée CSV → sortie features numpy/pandas)
- [ ] Alternatives :
  - Pipeline générique avec branchement conditionnel → complexité, risque de régression
  - Pipeline totalement unifiée → impossible vu les différences fondamentales
- [ ] Conséquences : clarté, maintenance indépendante, mais duplication de certains patterns (validation, logging)

### 5.5 Diagramme d'architecture cible (Mermaid)

- [ ] Produire un diagramme Mermaid dans `docs/evolution_architecture.md`
- [ ] Montrer comment la stack évolue pour supporter les 2 projets :
  - Couche ingestion : loaders NLP (existants) + loader CSV tabulaire (nouveau)
  - Couche preprocessing : pipeline NLP (existante) + pipeline numérique (nouveau)
  - Couche modèles : Transformer LoRA (existant) + XGBoost (nouveau)
  - Couche serving : FastAPI NLP (existant) + FastAPI Maintenance (nouveau)
  - Services communs : MLflow, DVC, MySQL, monitoring, CI/CD, Docker Compose

---

## Étape 6 — Documentation et livrables (1h)

### 6.1 Model card — `docs/model_card_maintenance.md`

- [ ] Format Mitchell et al. (2019) :
  - **Model Details** : XGBoost classifier, version, date, auteurs
  - **Intended Use** : maintenance prédictive industrielle, classification binaire panne/normal
  - **Out-of-Scope Uses** : équipements non instrumentés, types non représentés, criticité sécurité sans supervision humaine
  - **Training Data** : ~10 000 relevés capteurs, 400 équipements, split 70/15/15 stratifié
  - **Evaluation Data** : jeu de test 15%, jamais utilisé avant l'évaluation finale
  - **Metrics** : tableau complet (accuracy, precision, recall, F1, ROC AUC), courbe ROC, matrice de confusion
  - **Ethical Considerations** : exclusion des données personnelles, question de l'Opérateur, biais par site et type d'équipement, impact des faux négatifs
  - **Caveats and Recommendations** : seuil de décision abaissé pour maximiser le recall, réévaluation périodique, validation humaine avant action

### 6.2 README — section Module 7

- [ ] Ajouter/modifier une section « Module 7 » dans le README de M7 :
  - Résumé du projet
  - Instructions pour reproduire (installation, exécution du notebook)
  - Résultats clés (meilleur modèle, métriques principales)
  - Lien vers les documents (analyse risques, evolution architecture, model card, ADR)

---

## Vérification finale des livrables

| Livrable | Statut | Emplacement |
|---|---|---|
| `notebook_module7.ipynb` | À créer | Racine M7 |
| `docs/analyse_risques_maintenance.md` | À créer | docs/ |
| `docs/evolution_architecture.md` | À créer | docs/ |
| `docs/adr/ADR-001.md` | À créer | docs/adr/ |
| `docs/adr/ADR-002.md` | À créer | docs/adr/ |
| `docs/model_card_maintenance.md` | À créer | docs/ |
| `AGENTS.md` | ✅ Créé | Racine M7 |
| `PLAN_brief1_module7.md` | ✅ Créé | Racine M7 |

---

## Checklist des acquis à démontrer

- [ ] EDA complète : 6+ visualisations, audit qualité quantifié
- [ ] Nettoyage reproductible, choix d'imputation justifiés
- [ ] 5+ features dérivées avec justification métier
- [ ] Traitement explicite de la question « Opérateur comme feature ? »
- [ ] Benchmark 4+ modèles, 6 métriques, visualisations comparatives
- [ ] Optimisation Optuna/GridSearch, logging MLflow effectif
- [ ] ROC AUC > 0.85 sur le test
- [ ] Analyse d'impact (recall prioritaire, seuil adapté)
- [ ] Analyse de biais par Site et TypeEquipement
- [ ] Qualification AI Act argumentée (annexe III)
- [ ] Tableau d'écart ≥ 8 dimensions
- [ ] ≥ 5 éléments réutilisables, ≥ 5 à évoluer
- [ ] 2 ADR au format standard avec alternatives
- [ ] Diagramme Mermaid de l'architecture cible
- [ ] Model card complète au format Mitchell et al.
- [ ] Réflexions architecturales concrètes (noms de fichiers/modules) à chaque étape du notebook
