# Acquis de fin de Module 6 (M6)

Fil rouge : **FastIA** — boucle d'amelioration continue bouclée : feedback humain, augmentation de donnees, optimisation des hyperparametres, reentrainement automatise, shadow mode, promotion avec garde-fous.

---

## Synthese des acquis cumules (M0 → M6)

### M0 — Onboarding et integration d'une IA sur etagere

L'apprenant a pris en main l'environnement de travail (Python, venv, Git) et sait :
- Developper une application web integrant un modele IA existant (FastAPI + Streamlit)
- Selectionner et utiliser un modele pre-entraine depuis HuggingFace
- Versionner son code sur GitHub et rediger un README

### M1 — Fine-tuning et exposition d'un modele

L'apprenant a entraine et deploye son premier modele et sait :
- **Fine-tuner un LLM** (Llama 3.2 1B) avec LoRA/PEFT sur le dataset FastIA (100 exemples, 5 categories)
- Mener un **cycle iteratif** : evaluer → diagnostiquer → corriger → reentrainer, avec tracking MLflow
- **Exposer le modele** via FastAPI (`POST /predict`, `GET /health`) avec validation Pydantic
- **Conteneuriser** l'application (Dockerfile, Docker) et ecrire des tests fonctionnels (Pytest + httpx)
- Integrer **Loguru** pour des logs structures persistants

**Artefacts cles** : modele fine-tune `./model_final`, API conteneurisee, historique MLflow (Run 1, Run 2), tests Pytest

### M2 — Pipeline de donnees et qualite

L'apprenant a industrialise la chaine de donnees et sait :
- Conduire un **audit quantitatif et qualitatif** d'un dataset et rediger une **datasheet Gebru**
- Construire un **pipeline de nettoyage reproductible** (package Python : clean, validate, anonymize, bias) avec CLI
- **Detecter et attenues les biais** (representation, linguistique, reponse, donnees sensibles)
- **Anonymiser** les donnees (regex + NER spaCy) en conformite RGPD
- **Augmenter** le dataset sur les categories sous-representees (paraphrase LLM, gabarits, EDA)
- **Migrer les donnees en SQL** (PostgreSQL) avec un schema anticipant le multi-source
- Produire un **split stratifie** reproductible (seed fixee, 80/20)

**Artefacts cles** : `src/pipeline/`, `src/storage/`, base PostgreSQL, dataset v2, `docs/datasheet.md`, `docs/risques_ethiques.md`

### M3 — Ingestion multi-source et cadrage metier

L'apprenant a etendu la pipeline a des sources heterogenes et sait :
- Implementer des **loaders multi-format** (mbox email, JSON web, CSV chat) avec validation Pydantic
- **Corriger un script legacy** (bugs d'encodage, idempotence, timezone)
- Concevoir et appliquer des **migrations Alembic** reversibles pour l'evolution de schema
- Mettre en oeuvre une **deduplication cross-canal** (hash normalise + fenetre temporelle)
- **Cadrer un besoin metier** (detection de langue + sentiment) avec personas, criteres de succes, hypotheses
- Evaluer des **sources de donnees externes** (modeles pre-entraines, APIs) sur criteres operationnels et legaux
- Implementer un **PoC d'enrichissement** (enrich_language ou enrich_sentiment) avec eco-conception

**Artefacts cles** : `src/sources/` (email, web, chat), base PostgreSQL 3 canaux, PoC enrichissement, plan d'evolution, `docs/cadrage_besoin_metier.md`

### M4 — Benchmark, securite et architecture

L'apprenant a concu l'architecture cible et sait :
- Constituer un **jeu d'evaluation annote** et conduire un **benchmark comparatif reproductible** entre modeles candidats
- Executer des **tests adversariaux** (homoglyphes, code-switching, ironie, injection) et rediger un **threat model** (MITRE ATLAS, NIST AI 100-2)
- Produire une **matrice de decision ponderee** et formuler une recommandation argumentee
- Concevoir un **diagramme d'architecture cible** (Mermaid) et implementer un **input sanitizer**
- Rediger une **migration SQL**, specifier l'**API enrichie**, consolider l'**analyse ethique**
- Produire un **plan de mise en oeuvre phase** et une **model card** (Mitchell et al. 2019)

**Artefacts cles** : `docs/architecture_cible.md`, `docs/spec_api_enrichie.md`, `docs/plan_mise_en_oeuvre.md`, `src/security/input_sanitizer.py`, benchmark notebooks, `docs/threat_model.md`

### M5 — Deploiement, CI/CD et monitoring

L'apprenant a deploye la stack en production et sait :
- Deployer une **stack multi-services Docker Compose** (PostgreSQL + API + MLflow + Dashboard) avec healthchecks et volumes
- Implementer des **enrichissements production-ready** (langue, sentiment, routage) avec cache, fallback et idempotence
- Enregistrer et promouvoir des modeles dans le **MLflow Model Registry** avec chargement dynamique
- Initialiser **DVC** et versionner datasets (v1, v2, v3) et artefacts modeles avec retour en arriere
- Creer des **pipelines CI/CD GitHub Actions** (lint, test, benchmark avec seuils, build Docker, deploiement staging)
- Implementer un **collecteur de metriques applicatives**, un **middleware de monitoring** et un endpoint `/metrics`
- Implementer la **detection de derive PSI** (Population Stability Index) avec 3 niveaux d'alerte
- Construire un **dashboard Streamlit** operationnel et definir des **alertes** avec runbook

**Artefacts cles** : `docker-compose.yml`, pipelines CI/CD, configuration DVC, `src/monitoring/`, `src/dashboard/app.py`, `docs/runbook.md`

---

## Acquis specifiques du Module 6

A la fin de M6, l'apprenant sait :

---

## Brief 1 — Boucle de retroaction : feedback humain, augmentation de donnees et reentrainement

- Implementer un **systeme de collecte du feedback humain** (endpoint `POST /feedback`, schema Pydantic, table PostgreSQL via migration Alembic, endpoint stats, export JSONL)
- Appliquer **3 techniques d'augmentation de donnees** (paraphrase LLM, back-translation Helsinki-NLP, donnees synthetiques depuis le feedback) avec controle de qualite (similarite cosinus, coherence)
- Construire un **dataset v4 augmente** (fusion v3 + feedbacks + augmentation, deduplication par hash, split stratifie 80/10/10)
- Conduire une **optimisation des hyperparametres avec Optuna** (20 essais TPE, MedianPruner, 7 hyperparametres explores) avec tracking MLflow et visualisations
- **Reentrainer le modele** avec les hyperparametres optimises (Llama 3.2 1B + LoRA, tracking MLflow complet)
- Realiser un **benchmark comparatif v1 vs v2** (accuracy, F1 macro, F1 par classe, matrice de confusion, latence, RAM) et formuler une **recommandation de promotion** (PROMOTE/HOLD/REJECT avec criteres : delta F1 >= 0.02, pas de regression > 5%)

## Brief 2 — Automatiser le reentrainement continu et deployer le modele ameliore

- Implementer une **pipeline de reentrainement orchestree** en 8 etapes (check_trigger → export → build → optimize → retrain → evaluate → decide → register)
- Definir **4 conditions de declenchement** (feedback >= 50, PSI >= 0.20, schedule hebdomadaire, force) dans un module `triggers.py`
- Integrer le reentrainement dans la **CI/CD** (workflow GitHub Actions avec cron + declenchement manuel, ouverture de PR automatique si promotion)
- Implementer le **shadow mode** (middleware async interceptant `/predict`, inference parallele avec le modele Staging, table `shadow_predictions`, activation conditionnelle)
- Construire un **tableau de bord d'amelioration continue** (4 panneaux : historique reentrainements, feedback, shadow mode, KPIs)
- Definir une **promotion automatisee avec garde-fous** (5 criteres : F1, regression, accord shadow, echantillon, latence) avec script CLI et endpoint admin
- Assurer la **tracabilite complete** : DVC (dataset v4, modele v2) + MLflow (tags enrichis) + PostgreSQL (table `model_promotions`)

---

## Competences transversales acquises

- **Boucle de retroaction** : feedback humain → augmentation → optimisation → reentrainement → evaluation → promotion
- **Optimisation bayesienne** : Optuna (TPE, pruning), integration MLflow, visualisations
- **Shadow deployment** : test en conditions reelles sans impacter les utilisateurs
- **Promotion automatisee** : criteres mesurables, garde-fous, tracabilite
- **Maturite MLOps niveau 2** : pipeline de reentrainement automatisee, monitoring boucle, promotion conditionnelle

---

## Entrees pour M7

- **Stack de production complete** : `docker-compose.yml` (PostgreSQL + API + MLflow + Dashboard), Makefile, enrichissements, routage, monitoring
- **Pipeline CI/CD operationnelle** : CI (lint, test, benchmark, build) + CD (staging, smoke tests) + reentrainement automatise (cron + conditions)
- **Versionnement complet** : DVC (datasets v1-v4, artefacts modeles), MLflow Registry (modeles v1 + v2, classification/langue/sentiment), tags Git
- **Boucle d'amelioration continue** : feedback humain, augmentation de donnees, Optuna, reentrainement, shadow mode, promotion automatisee
- **Monitoring avance** : metriques temps reel, drift PSI, dashboard Streamlit (volumes, distributions, latence, derive, amelioration continue)
- **Documentation operationnelle** : `docs/runbook.md`, `docs/monitoring.md`, `docs/versioning.md`, `docs/ci_cd.md`, `docs/continuous_improvement.md`, `docs/feedback_loop.md`
- Pipeline FastIA complete : ingestion multi-source → nettoyage → sanitize → enrichissement → routage → stockage → prediction → feedback → reentrainement

---

## Competences du referentiel couvertes a ce stade (M0 → M6)

| Competence | Intitule | Modules | Niveau |
|---|---|---|---|
| **C1** | Identifier un jeu de donnees pour les besoins metiers | M2, M3, M4 | 2/3 |
| **C2** | Identifier les risques ethiques et societaux | M2, M3, M4 | **3/3** |
| **C3** | Preparer les donnees (integrite, pertinence) | M2, M3 | 2/3 |
| **C4** | Choisir un modele IA adapte | M4 | 1/3 |
| **C5** | Entrainer le modele de facon automatique et supervisee | M1, M6 | 2/3 |
| **C6** | Implementer le modele d'IA | M0, M1, M5 | **3/3** |
| **C7** | Contribuer a l'architecture cible | M4 | 1/3 |
| **C8** | Mesurer performance et impacts | M4, M5, M6 | **3/3** |
| **C9** | Amelioration continue | M5, M6 | 2/3 |

---

C'est sur ce socle que M7 vient **prendre de la hauteur sur l'architecture** : audit de l'existant, conformite AI Act, contraintes ecologiques et economiques, et proposition d'evolution — amenant **C7** au niveau 2 et consolidant **C2** au niveau 3.
