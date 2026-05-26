# Brief — Maintenance predictive : ML classique et evolution de l'architecture FastIA

## Contexte du projet

La stack FastIA tourne en production depuis le M5, avec une boucle d'amelioration continue automatisee depuis le M6. L'architecture est solide — mais elle a ete construite pour un seul cas d'usage : la classification de texte sur des tickets de support client, avec des modeles Transformer (Llama 3.2 1B, LoRA).

Le CTO annonce un nouveau contrat :

> *« On a signe avec MaintenancePro, une entreprise de gestion de maintenance industrielle. Ils ont des centaines d'equipements repartis sur 6 sites — compresseurs, pompes, moteurs, turbines, convoyeurs. Chaque equipement est instrumente avec des capteurs : temperature, vibration, pression, consommation electrique, bruit. Ils ont 2 ans d'historique et un label "panne" sur chaque releve.*
>
> *Leur besoin : predire les pannes avant qu'elles arrivent pour planifier la maintenance preventive. Pas de texte, pas de NLP — des donnees tabulaires, des capteurs, du numerique. C'est de la classification binaire classique : Random Forest, XGBoost, ce genre de chose.*
>
> *Ce qui m'interesse, c'est qu'en construisant ce modele vous allez voir exactement ou notre stack tient et ou elle craque. Notre pipeline, notre MLflow, notre monitoring — est-ce que ca marche quand le modele est un XGBoost au lieu d'un Transformer ? Je ne veux pas un audit theorique : construisez le modele, et a chaque etape notez ce qui fonctionne et ce qui doit changer dans notre architecture. A la fin, je veux un modele qui tourne ET un dossier qui me dit comment faire evoluer la stack. »*

Vous allez conduire un **projet complet de ML classique sur donnees tabulaires**. A chaque etape — exploration, preparation, modelisation, evaluation — vous confronterez ce que vous faites avec ce qui existe dans la stack FastIA pour documenter les ecarts et proposer des evolutions.

---

## Objectif principal

Realiser un cycle complet de machine learning classique sur des donnees structurees (classification binaire de pannes d'equipements industriels) tout en evaluant, a chaque etape, la capacite de l'architecture FastIA existante a supporter ce nouveau type de projet.

---

## Prerequis

- Modules 0 a 6 completes : stack FastIA en production avec boucle d'amelioration continue
- Connaissances Python, Pandas, scikit-learn (bases vues en M0-M1)

---

## Donnees fournies

Deux fichiers CSV fournis dans `data/` :

### 1. Equipements (equipements.csv)

Chaque ligne correspond a un equipement industriel enregistre aupres de MaintenancePro (~400 lignes).

| Colonne | Description |
|---|---|
| `EquipementID` | Identifiant unique (cle primaire) |
| `Site` | Nom du site industriel |
| `Region` | Region administrative |
| `Responsable` | Nom du responsable de site |
| `Email` | Adresse email de contact |
| `Telephone` | Numero de telephone (formats varies, certains invalides) |
| `TypeEquipement` | Compresseur, Pompe, Moteur, Turbine, Convoyeur |
| `Fabricant` | Fabricant de l'equipement |
| `DateInstallation` | Date de mise en service (certaines manquantes) |
| `PuissanceNominale_kW` | Puissance nominale en kilowatts |
| `Localisation` | Emplacement sur le site (Hall_A, Hall_B, Exterieur, Sous-sol, Toiture) |
| `NiveauCriticite` | Critique, Haute, Moyenne, Basse |

### 2. Mesures capteurs (mesures_capteurs.csv)

Chaque ligne correspond a un releve de capteurs sur un equipement (~10 000 lignes).

| Colonne | Description |
|---|---|
| `MesureID` | Identifiant unique du releve |
| `EquipementID` | Identifiant de l'equipement (cle etrangere) |
| `DateMesure` | Horodatage du releve |
| `Temperature_C` | Temperature en degres Celsius (valeurs aberrantes et manquantes) |
| `Vibration_mm_s` | Vibration en mm/s (valeurs manquantes) |
| `Pression_bar` | Pression en bar (valeurs manquantes, certaines negatives) |
| `Consommation_kWh` | Consommation electrique (certaines negatives = erreurs) |
| `NiveauSonore_dB` | Niveau sonore en decibels (certaines hors bornes) |
| `HeuresDepuisMaintenance` | Heures ecoulees depuis la derniere maintenance |
| `Operateur` | Initiales de l'operateur en poste au moment du releve |
| `PanneLabel` | Variable cible : 0 = fonctionnement normal, 1 = panne detectee |

---

## Etapes du projet

Chaque etape comporte un volet **realisation ML** et un volet **reflexion architecturale**. Les deux se nourrissent mutuellement : le travail concret sur les donnees revele les limites de la stack, et la connaissance de la stack oriente les choix de conception.

Le notebook et le dossier d'evolution sont construits en parallele, pas l'un apres l'autre.

### 1. Explorer les donnees — et confronter avec la pipeline FastIA

**Realisation ML** — Notebook `notebook_module7.ipynb`, partie EDA :

- Charger les deux CSV, examiner shape, dtypes, valeurs manquantes par colonne
- Distribution de la variable cible `PanneLabel` : taux de pannes, desequilibre de classes
- Statistiques par `TypeEquipement`, par `Site`, par `Fabricant`
- Au minimum **6 visualisations** :
  - Distributions des variables numeriques (histogrammes)
  - Matrice de correlation
  - Boxplots des variables capteurs par PanneLabel (normal vs panne)
  - Repartition des pannes par TypeEquipement
  - Evolution temporelle du taux de pannes
  - Heatmap des valeurs manquantes
- Audit de qualite : recenser les problemes (aberrantes, manquantes, doublons, orphelins) dans un tableau avec nombre d'occurrences et impact

**Reflexion architecturale** — dans le notebook, cellule markdown « Architecture — Ingestion » :

> En M2-M3 on a construit des loaders pour du texte (mbox, JSON, CSV de tickets). Ici les donnees sont tabulaires avec des types numeriques, des dates, des jointures. Qu'est-ce qui est reutilisable dans `src/sources/` et `src/pipeline/` ? Qu'est-ce qui manque ?

Documenter :
- Les loaders existants (email, web, chat) couvrent-ils l'ingestion CSV tabulaire ? Quelles validations Pydantic faudrait-il ajouter ?
- Le schema PostgreSQL de FastIA (table `demandes`) est-il compatible avec des donnees capteurs ? Faudrait-il un schema separe ?
- Le pattern de deduplication cross-canal (M3) s'applique-t-il a des mesures capteurs ?

### 2. Preparer les donnees — et questionner le traitement ethique

**Realisation ML** :

- **Nettoyage** : Temperature_C = -999/999 → NaN, Pression_bar < 0 → NaN, Consommation_kWh < 0 → NaN, NiveauSonore_dB > 130 → NaN. Supprimer les doublons exacts. Traiter les orphelins (mesures dont l'EquipementID n'existe pas dans equipements.csv)
- **Imputation** : justifier la strategie choisie par colonne (mediane, KNN, suppression)
- **Jointure** : mesures + equipements sur `EquipementID`
- **Feature engineering** — creer au minimum **5 features derivees** :

| Feature | Calcul | Justification |
|---|---|---|
| `AgeEquipement_jours` | DateMesure - DateInstallation | Les vieux equipements tombent plus en panne |
| `RatioConso` | Consommation_kWh / PuissanceNominale_kW | Surconsommation relative = signe de degradation |
| `HeureJour` | Extraction de l'heure de DateMesure | Pannes plus frequentes la nuit ? |
| `Mois` | Extraction du mois | Saisonnalite ? |
| `TempXVibration` | Temperature_C * Vibration_mm_s | Interaction temperature-vibration |

- **Encodage** des variables categorielles (`TypeEquipement`, `Fabricant`, `Localisation`, `NiveauCriticite`) — justifier le choix (one-hot, ordinal, target encoding)
- **Split** train/val/test stratifie avec seed fixe
- **Desequilibre** (~12% de pannes) : documenter la strategie (SMOTE, class_weight, rien) et justifier

**Reflexion architecturale et ethique** — cellule markdown « Architecture — Donnees & Ethique » :

Le dataset contient des **donnees personnelles** : `Responsable`, `Email`, `Telephone`, `Operateur`.

- Identifier chaque colonne a caractere personnel et decider : exclure, anonymiser, ou conserver. Justifier.
- **Question cle** : l'`Operateur` correle-t-il avec `PanneLabel` ? Si oui, utiliser cette feature revient a **evaluer implicitement la performance d'un employe** via un algorithme. Est-ce acceptable ? (croiser avec RGPD art. 22 — decision automatisee — et AI Act)
- Comparer avec FastIA : en M2, on a anonymise les donnees sensibles (regex + NER spaCy). Ces techniques s'appliquent-elles ici ? Qu'est-ce qui est different (donnees structurees vs texte libre) ?
- La **datasheet Gebru** (M2) est-elle un format adapte pour documenter ce dataset industriel ?

### 3. Construire et evaluer les modeles — et tester les outils MLOps

**Realisation ML** :

**Baseline** — Logistic Regression avec hyperparametres par defaut. Ce score est le plancher a battre.

**Benchmark** — entrainer et evaluer au minimum **3 modeles supplementaires** :

| Modele | Bibliotheque | Avantage attendu |
|---|---|---|
| Random Forest | scikit-learn | Robuste, gere les variables mixtes |
| XGBoost | xgboost | Performant sur le tabulaire, gestion native des NaN |
| Gradient Boosting | scikit-learn | Bon compromis biais-variance |

Pour chaque modele, calculer sur le jeu de validation :
- Accuracy, Precision, Recall, F1, ROC AUC, Matrice de confusion

Visualisations :
- Courbes ROC comparees (tous les modeles sur un meme graphique)
- Barplot comparatif des metriques
- Feature importance du meilleur modele (barplot top 15)

**Optimisation** — sur le meilleur modele du benchmark :
- Lancer une recherche d'hyperparametres avec **Optuna** (deja vu en M6) ou GridSearchCV
- Logger dans **MLflow** : hyperparametres, metriques, modele (reutiliser les acquis M6)

**Evaluation finale** sur le jeu de test (jamais utilise avant). Tableau de synthese :

| Modele | Accuracy | Precision | Recall | F1 | ROC AUC |
|---|---|---|---|---|---|
| Baseline (LogReg) | ... | ... | ... | ... | ... |
| Random Forest | ... | ... | ... | ... | ... |
| XGBoost | ... | ... | ... | ... | ... |
| Meilleur optimise | ... | ... | ... | ... | ... |

**Reflexion architecturale** — cellule markdown « Architecture — MLOps » :

Tester concretement et documenter :
- **MLflow** : enregistrer le modele XGBoost dans MLflow. Le logging, le registry et la promotion (`Staging` → `Production`) fonctionnent-ils de la meme facon qu'avec un modele HuggingFace/Transformer ? Quelles sont les differences concretes ?
- **Optuna + MLflow** : la meme integration qu'en M6 fonctionne-t-elle pour un modele scikit-learn ?
- **Monitoring** : le drift PSI (M5) mesure des distributions de features. Sur du tabulaire, les features sont differentes (numeriques continues vs distributions de texte). Le module `src/monitoring/drift.py` est-il reutilisable tel quel ? Quelles adaptations ?
- **Taille du modele** : un XGBoost fait ~10 MB, un adaptateur LoRA ~1 GB. Quelles consequences sur le serving, le stockage, le temps de chargement ?

### 4. Analyser les risques et qualifier le systeme

**Realisation ML** — dans le notebook, section « Impact et seuil de decision » :

Matrice de consequences des erreurs :

| | Panne predite (positif) | Normal predit (negatif) |
|---|---|---|
| **Panne reelle** | Maintenance preventive reussie | **Panne non anticipee → risque securite, arret de production** |
| **Normal reel** | Maintenance inutile → cout economique | Fonctionnement normal |

- Un faux negatif peut entrainer un **accident ou un arret de production** → le **recall est la metrique prioritaire**
- Recommander un seuil de decision adapte : abaisser le seuil de classification pour maximiser le recall. Montrer l'effet sur precision/recall en tracant la courbe precision-recall.

Analyse de biais :
- Calculer les metriques du modele final **par Site** et **par TypeEquipement** : les performances sont-elles homogenes ?
- Si un site ou un type est systematiquement moins bien predit, documenter le biais et proposer une attenuation

**Reflexion architecturale et ethique** — produire `docs/analyse_risques_maintenance.md` :

**Qualification AI Act** :
- La maintenance predictive industrielle est-elle dans le scope de l'AI Act ? Analyser l'annexe III (point 6 : composants de securite)
- Si l'equipement est lie a la securite des travailleurs, le systeme pourrait etre **haut risque**
- Documenter la qualification avec justification
- Comparer avec FastIA (routage de tickets) : meme niveau de risque ? Memes obligations ?

**Comparaison des enjeux ethiques** — tableau croisant les deux projets :

| Dimension | FastIA (NLP, tickets) | MaintenancePro (tabulaire, capteurs) |
|---|---|---|
| Donnees personnelles | Contenu des messages clients | Noms responsables, identite operateurs |
| Decision automatisee | Routage prioritaire des tickets | Planification de maintenance |
| Impact d'une erreur | Retard de traitement | Risque pour la securite physique |
| Biais potentiel | Linguistique, culturel | Par site, par type d'equipement |
| Cadre reglementaire | RGPD art. 22, AI Act risque limite | RGPD, AI Act potentiellement haut risque |

### 5. Proposer l'evolution de l'architecture

Produire `docs/evolution_architecture.md` — synthese des constats faits a chaque etape.

**Tableau d'ecart** consolide — rassembler les observations des etapes 1 a 4 :

| Dimension | FastIA (NLP) | MaintenancePro (tabulaire) | Reutilisable ? |
|---|---|---|---|
| Ingestion | Loaders texte (mbox, JSON, CSV) | CSV numerique, jointure 2 tables | Pattern oui, code non |
| Preprocessing | Tokenisation, NLP | Nettoyage numerique, feature engineering | Non |
| Modele | Transformer (~1 GB) | XGBoost (~10 MB) | Framework different |
| Serving | GPU/CPU intensif, >100ms | CPU leger, <10ms | Infra a adapter |
| MLflow | HuggingFace, LoRA | scikit-learn, XGBoost | **Oui** |
| DVC | Datasets JSONL | Datasets CSV | **Oui** |
| CI/CD | Lint, test, benchmark | Idem | **Oui** |
| Monitoring (drift) | PSI sur distributions texte | PSI sur features numeriques | Concept oui, features differentes |
| Feedback | Corrections humaines sur predictions texte | Retours maintenance (panne confirmee/infirmee) | Pattern oui, schema a adapter |

**Ce qui est directement reutilisable** (au moins 5) et **ce qui doit evoluer** (au moins 5) — avec pour chaque element une justification issue de l'experience des etapes precedentes.

**Architecture Decision Records** — rediger **2 ADR** dans `docs/adr/` :

Chaque ADR suit le format :
```
# ADR-XXX : [Titre]

## Statut
Propose

## Contexte
[Contrainte ou probleme identifie pendant le projet]

## Decision
[Ce qui est decide]

## Alternatives considerees
[2+ alternatives avec avantages/inconvenients]

## Consequences
[Impacts positifs et negatifs]
```

ADR suggeres (l'apprenant en choisit 2) :
- Service d'inference multi-projet (microservices par projet vs service generique avec routing)
- Pipeline de donnees generique vs pipelines separees par type de projet
- Monitoring de drift parametrable par type de features vs modules dedies
- Integration du modele leger dans la stack Docker Compose existante

**Diagramme d'architecture cible** (Mermaid) — montrer comment la stack evoluerait pour supporter les deux projets (FastIA NLP + MaintenancePro tabulaire) dans une meme infrastructure.

### 6. Documenter et livrer

**Model card** (`docs/model_card_maintenance.md`) au format Mitchell et al. (2019) :
- Model Details, Intended Use, Out-of-Scope Uses
- Training Data, Evaluation Data, Metrics (tableau complet)
- Ethical Considerations (biais, donnees personnelles, impact des erreurs)
- Caveats and Recommendations (seuil de decision, conditions de revalidation)

**README** — section « Module 7 » avec resume du projet, instructions pour reproduire, resultats cles.

---

## Livrables

| Livrable | Description |
|---|---|
| `notebook_module7.ipynb` | Notebook complet : EDA, preparation, benchmark, evaluation — avec reflexions architecturales integrees a chaque etape |
| `docs/analyse_risques_maintenance.md` | Qualification AI Act, comparaison ethique FastIA vs MaintenancePro, analyse de biais |
| `docs/evolution_architecture.md` | Tableau d'ecart, reutilisable/a evoluer, diagramme cible |
| `docs/adr/ADR-001.md` | Architecture Decision Record 1 |
| `docs/adr/ADR-002.md` | Architecture Decision Record 2 |
| `docs/model_card_maintenance.md` | Model card du modele retenu |

---

## Charge de travail estimee

11 heures

---

## Ressources

### ML classique

- [scikit-learn — User Guide](https://scikit-learn.org/stable/user_guide.html)
- [scikit-learn — Model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [XGBoost — Documentation](https://xgboost.readthedocs.io/en/stable/)
- [imbalanced-learn (SMOTE)](https://imbalanced-learn.org/stable/)

### Feature engineering et preparation

- [Pandas — Documentation](https://pandas.pydata.org/docs/)
- [scikit-learn — Pipeline, ColumnTransformer](https://scikit-learn.org/stable/modules/compose.html)
- [scikit-learn — Preprocessing](https://scikit-learn.org/stable/modules/preprocessing.html)

### Explicabilite et visualisation

- [SHAP — Documentation](https://shap.readthedocs.io/en/latest/)
- [Seaborn — Documentation](https://seaborn.pydata.org/)
- [Matplotlib — Documentation](https://matplotlib.org/)

### Ethique et reglementation

- [AI Act — Texte integral (EUR-Lex)](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) — annexe III (systemes a haut risque)
- [CNIL — Guide IA et RGPD](https://www.cnil.fr/fr/intelligence-artificielle/guide)
- [Mitchell et al. — Model Cards (2019)](https://arxiv.org/abs/1810.03993)

### Architecture et MLOps

- [Architecture Decision Records](https://adr.github.io/)
- [MLflow — scikit-learn](https://mlflow.org/docs/latest/models.html#scikit-learn-sklearn)
- [Optuna — scikit-learn integration](https://optuna.readthedocs.io/en/stable/reference/integration.html#sklearn)
- [Mermaid — Diagrammes](https://mermaid.js.org/)

---

## Bonus

- Implementer un **pipeline scikit-learn complet** (`Pipeline` + `ColumnTransformer`) serialisable et enregistre dans MLflow
- Ajouter **LightGBM** au benchmark
- Generer des **SHAP plots** (summary plot, force plot) pour expliquer les predictions
- Implementer un **endpoint `/predict/maintenance`** dans l'API FastAPI existante, servant le modele XGBoost
- Produire un **dashboard Streamlit** de suivi de la maintenance predictive (equipements a risque, historique, metriques)
- Estimer l'**empreinte carbone** de l'entrainement XGBoost (CodeCarbon) et comparer avec le fine-tuning Transformer de M1
