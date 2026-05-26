# Evolution de l'architecture FastIA — Support multi-projet

## Synthese des constats par etape

Ce document consolide les observations faites a chaque etape du projet MaintenancePro (M7)
et propose des evolutions concretes pour que la stack FastIA supporte a la fois le NLP
(FastIA) et le tabulaire (MaintenancePro).

---

## Tableau d'ecart consolide

| Dimension | FastIA (NLP) | MaintenancePro (tabulaire) | Reutilisable ? | Detail |
|---|---|---|---|---|
| **Ingestion** | Loaders texte (mbox, JSON, CSV tickets) | CSV numerique, jointure 2 tables | 🟡 Pattern oui | Les loaders `src/sources/` sont specialises texte. Le pattern (loader → validation → pipeline) est generique, mais les implementations sont a reecrire pour le tabulaire. |
| **Preprocessing** | Tokenisation, anonymisation NLP, nettoyage HTML | Nettoyage numerique, imputation, feature engineering | ❌ Non | Deux mondes differents. Le tabulaire necessite `pandas` (imputation, merge, feature engineering) la ou le NLP utilise `spaCy`, `transformers`. |
| **Validation** | Pydantic (schema texte) | Pydantic (schema numerique) | 🟢 Pattern | Le pattern de validation Pydantic est generique. Seuls les schemas changent (champs texte → champs float/int). |
| **Anonymisation** | Regex + NER spaCy (texte libre) | Drop colonnes (structure) | 🔴 Non | L'anonymisation structuree est plus simple et plus fiable. Le module `src/pipeline/anonymize.py` n'est pas adapte au tabulaire. A creer un module generique. |
| **Stockage** | MySQL (table `demandes`) | MySQL (nouvelle table `capteurs`) | 🟢 Oui | Meme SGBD. Ajouter une table dediee avec un schema adapte aux series temporelles. |
| **Versionnement** | DVC (fichiers JSONL) | DVC (fichiers CSV) | 🟢 Oui | DVC est agnostique au format. Configuration a adapter (nouveaux chemins). |
| **Modele** | Transformer Llama 3.2 1B + LoRA (~1.3 Go) | XGBoost (~50 Mo) | 🔴 Framework different | Tailles, frameworks et besoins hardware radicalement differents. |
| **Entrainement** | GPU, heures | CPU, secondes | 🔴 Non | Infrastructure et temps d'entrainement incomparables. |
| **Optimisation HP** | Optuna (lr, batch_size, lora_rank) | Optuna (max_depth, n_estimators, learning_rate) | 🟢 Oui | TPESampler, MedianPruner, `study.optimize()` : API identique. |
| **Tracking** | MLflow (params, metrics, model) | MLflow (params, metrics, model) | 🟢 **Oui** | Fonctionne a l'identique. `log_params`, `log_metrics`, `log_model` sont generiques. |
| **Registry** | MLflow Model Registry (`fastia_llama_lora`) | MLflow Model Registry (`MaintenancePro_BestModel`) | 🟢 **Oui** | API de registry, stages, signatures — tout est reutilisable. |
| **Serving** | GPU/CPU, >100ms par requete | CPU, <1ms par requete | 🟡 Pattern oui | Meme API FastAPI, endpoints differents (`/predict/text` vs `/predict/maintenance`). |
| **Monitoring drift** | PSI sur embeddings/distributions texte | PSI sur features numeriques | 🟡 Concept oui | Le module `src/monitoring/drift.py` utilise `scipy.stats` → directement applicable aux variables numeriques. Adapter les features de reference. |
| **CI/CD** | GitHub Actions (lint, test, benchmark) | GitHub Actions (identiques) | 🟢 **Oui** | Ruff, Pytest, les workflows CI/CD sont independants du type de modele. |
| **Dashboard** | Streamlit (tickets NLP) | Streamlit (maintenance) | 🟡 Pattern oui | Streamlit est generique. Creer un dashboard dedie avec les KPIs maintenance (equipements a risque, historique pannes, taux faux negatifs). |
| **Conteneurisation** | Docker (4 services : db, api, mlflow, dashboard) | Docker (ajout service maintenance) | 🟢 Oui | Docker Compose existant peut etre etendu avec un nouveau service pour le modele de maintenance. |

---

## Ce qui est directement reutilisable (5+)

| # | Element | Justification |
|---|---|---|
| 1 | **MLflow (tracking + registry)** | Les API `log_params`, `log_metrics`, `log_model`, `register_model`, `transition_model_version_stage` sont identiques pour sklearn et HuggingFace. Aucune modification necessaire. |
| 2 | **Optuna** | TPESampler, MedianPruner, `study.optimize()` fonctionnent identiquement. Seuls les espaces de recherche changent. |
| 3 | **DVC** | Le versionnement de donnees est agnostique au format (JSONL, CSV, Parquet). Juste ajouter les nouveaux chemins. |
| 4 | **CI/CD (GitHub Actions)** | Ruff (linting), Pytest (tests), les workflows sont independants du type de modele. |
| 5 | **MySQL** | La base de donnees existante peut heberger une nouvelle table `capteurs` avec un schema adapte. |
| 6 | **Pydantic (pattern de validation)** | Le pattern de validation de schema est generique. Creer de nouveaux schemas pour les donnees tabulaires. |
| 7 | **Docker Compose** | L'infrastructure de conteneurisation est extensible : ajouter un service pour le modele de maintenance. |

---

## Ce qui doit evoluer (5+)

| # | Element | Justification | Solution proposee |
|---|---|---|---|
| 1 | **Loaders (`src/sources/`)** | Les loaders existants (email, web, chat) sont specialises texte. Rien pour le CSV tabulaire avec jointures. | Creer `src/sources/csv_loader.py` avec validation Pydantic des colonnes numeriques. |
| 2 | **Pipeline de preprocessing** | `src/pipeline/` est 100% NLP (tokenisation, anonymisation texte). Le tabulaire necessite imputation, feature engineering, encodage. | Creer `src/pipeline/tabular_pipeline.py` avec `sklearn.Pipeline` + `ColumnTransformer`. |
| 3 | **Anonymisation** | `src/pipeline/anonymize.py` utilise regex + NER spaCy, inadapte au structure. | Creer un module generique `src/security/column_sanitizer.py` qui exclut/anonymise des colonnes identifiees. |
| 4 | **Schema base de donnees** | La table `demandes` est concue pour du texte. | Ajouter une table `capteurs` (EquipementID, DateMesure, features numeriques, prediction, feedback). |
| 5 | **Monitoring de drift** | `src/monitoring/drift.py` calcule le PSI sur des distributions de features — le concept est bon mais les features de reference sont hard-codees pour le NLP. | Parametrer `psi_features` et les rendre configurables par projet (texte vs numerique). |
| 6 | **Dashboard** | Le dashboard Streamlit existant affiche des metriques NLP (sentiment, langue, volume tickets). | Creer un dashboard maintenance avec KPIs dedies (equipements a risque, taux de pannes, faux negatifs). |
| 7 | **Serving API** | L'API FastAPI a un seul endpoint `/predict` pour le NLP. | Ajouter `/predict/maintenance` avec un modele XGBoost servi en parallele du modele NLP. |
| 8 | **Gestion des risques** | FastIA n'a pas de module de gestion des risques (risque limite). MaintenancePro potentiellement haut risque. | Ajouter un module `src/security/risk_manager.py` avec journalisation, controle humain, documentation technique. |

---

## Diagramme d'architecture cible

```mermaid
graph TB
    subgraph "Sources"
        S1[Emails / Tickets] --> ING1[Loaders texte]
        S2[Capteurs IoT] --> ING2[Loaders tabulaire]
        S3[Equipements] --> ING2
    end

    subgraph "Pipeline"
        ING1 --> PREP1[Preprocessing NLP]
        ING2 --> PREP2[Preprocessing Tabulaire]
        PREP1 --> VAL1[Pydantic: schema texte]
        PREP2 --> VAL2[Pydantic: schema numerique]
    end

    subgraph "Stockage"
        VAL1 --> DB[(MySQL)]
        VAL2 --> DB
        DB --> DVC[DVC]
    end

    subgraph "Modeles"
        DVC --> M1[Llama 3.2 1B + LoRA]
        DVC --> M2[XGBoost / RandomForest]
        M1 --> OPT1[Optuna NLP]
        M2 --> OPT2[Optuna Tabulaire]
    end

    subgraph "MLOps"
        OPT1 --> MLFLOW[MLflow Tracking + Registry]
        OPT2 --> MLFLOW
    end

    subgraph "Serving"
        MLFLOW --> API[FastAPI<br/>GET /predict/text<br/>GET /predict/maintenance]
        API --> MONIT[Monitoring PSI]
    end

    subgraph "Interface"
        API --> D1[Dashboard Streamlit - Tickets]
        API --> D2[Dashboard Streamlit - Maintenance]
    end

    style ING2 fill:#ff99ff
    style PREP2 fill:#ff99ff
    style VAL2 fill:#ff99ff
    style M2 fill:#ff99ff
    style OPT2 fill:#ff99ff
    style D2 fill:#ff99ff
    style MONIT fill:#ffcc00
```

*En rose : nouveaux composants. En jaune : composant a adapter (monitoring parametrable).*

---

## Feuille de route proposee

| Phase | Actions | Priorite |
|---|---|---|
| **Court terme** (M7+) | Ajouter table `capteurs` dans MySQL, creer endpoint `/predict/maintenance`, enregistrer modele dans MLflow Registry | Haute |
| **Moyen terme** (M8) | Creer `tabular_pipeline.py`, generaliser le monitoring PSI, dashboard maintenance | Moyenne |
| **Long terme** (M9+) | Module `column_sanitizer.py`, `risk_manager.py`, gestion multi-projet generique | Basse |

---

*Document produit dans le cadre du Module 7 — Formation IA.*
*Date : Mai 2026*
