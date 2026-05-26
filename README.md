# MaintenancePro — Maintenance Prédictive Industrielle (ML Classique)

> **Module 7 — Formation IA**
> Classification binaire de pannes d'équipements industriels avec ML classique
> et évaluation de l'architecture FastIA existante (NLP/Transformer).

---

## 🎯 Objectif

Prédire les pannes d'équipements industriels **avant qu'elles ne surviennent** à partir de données capteurs (température, vibration, pression, consommation, bruit) en utilisant du **machine learning classique** sur données tabulaires.

En parallèle, évaluer la capacité de l'architecture **FastIA** (stack NLP basée sur Llama 3.2 + LoRA) à supporter ce nouveau type de projet, et proposer des évolutions.

---

## 📊 Données

Deux fichiers CSV dans `data/` :

| Fichier | Contenu | Lignes |
|---|---|---|
| `equipements.csv` | 400 équipements industriels (ID, Site, Type, Fabricant, Criticité...) | ~400 |
| `mesures_capteurs.csv` | Relevés capteurs (température, vibration, pression, conso, bruit) + label PanneLabel | ~10 000 |

- **Variable cible :** `PanneLabel` — 0 = normal, 1 = panne (~12% de pannes, dataset déséquilibré)
- **Qualité :** valeurs aberrantes (-999/999, négatives, >130 dB), manquantes, doublons, orphelins, données personnelles

---

## 🏗️ Architecture du projet

```
M7/
├── data/
│   ├── equipements.csv              # Equipements industriels
│   ├── mesures_capteurs.csv         # Relevés capteurs
│   └── generate_datasets.py         # Script de génération des données synthétiques
├── docs/
│   ├── analyse_risques_maintenance.md   # Qualification AI Act, enjeux éthiques
│   ├── evolution_architecture.md        # Tableau d'écart FastIA vs MaintenancePro
│   ├── model_card_maintenance.md        # Model card (Mitchell et al. 2019)
│   └── adr/
│       ├── ADR-001.md                   # Pipelines séparées vs générique
│       └── ADR-002.md                   # Drift paramétrable vs modules dédiés
├── reports/                         # 22 graphiques générés (EDA, benchmark, SHAP...)
├── mlruns/                          # Tracking MLflow
├── notebook_module7.ipynb           # Notebook principal (~120 cellules)
├── AGENTS.md                        # Instructions pour l'assistant IA
├── PLAN_brief1_module7.md           # Plan détaillé par étape
├── verif_brief1_module7.md          # Suivi de réalisation des livrables
├── brief1_module7.md                # Énoncé du brief
└── README.md                        # Ce fichier
```

---

## 🚀 Installation

### Prérequis

- **Python 3.11+**
- **Windows** (cmd, pas PowerShell) ou Linux/Mac
- **Git**

### 1. Cloner le projet

```bash
git clone https://github.com/votre-compte/maintenance-pro-m7.git
cd maintenance-pro-m7
```

### 2. Créer l'environnement virtuel

**Windows (cmd) :**
```cmd
python -m venv venv
venv\Scripts\activate
```

**Linux/Mac :**
```bash
python -m venv venv
source venv/bin/activate
```

### 3. Installer les dépendances

```bash
pip install -r requirements.txt
```

**Contenu du `requirements.txt` :**
```
pandas>=2.0
numpy>=1.24
matplotlib>=3.7
seaborn>=0.12
scikit-learn>=1.3
xgboost>=2.0
imbalanced-learn>=0.11
mlflow>=2.8
optuna>=3.5
shap>=0.44
jupyter>=1.0
ipykernel>=6.0
missingno>=0.5
```

---

## ▶️ Exécution

### Lancer le notebook

```bash
jupyter notebook notebook_module7.ipynb
```

Puis **Cell → Run All** pour exécuter toutes les cellules (~120 cellules, 5-10 minutes d'exécution).

### Structure du notebook

| Section | Cellules | Contenu |
|---|---|---|
| Étape 1 — EDA | 1-20 | Chargement, stats descriptives, 6 visualisations, audit qualité |
| ⮑ Architecture Ingestion | (Markdown) | Comparaison loaders M2 vs M7, Pydantic, schéma SQL |
| Étape 2 — Préparation | 21-42 | Nettoyage, imputation, feature engineering (7 features), encodage, split |
| ⮑ Données & Éthique | (Markdown) | RGPD, Opérateur, anonymisation M2 vs M7, Datasheet Gebru |
| Étape 3 — Benchmark | 49-73 | 5 modèles (LR, RF, XGBoost, GB, SVM), 6 métriques, MLflow, ROC, matrices |
| ⮑ Architecture MLOps | (Markdown) | MLflow M2 vs M7, monitoring drift, taille modèle |
| Étape 4 — Optuna | 74-96 | 50 essais RF + 50 essais XGBoost, TPESampler, MedianPruner, comparaison |
| ⮑ Architecture Optuna | (Markdown) | Optuna M2 vs M7, axes d'évolution |
| Étape 5 — Évaluation | 97-118 | Test set, MLflow Registry, SHAP summary + waterfall |
| ⮑ Architecture Registry | (Markdown) | Model Registry M2 vs M7, déploiement |
| Analyse risques | 119-125 | Seuil de décision, precision-recall, biais par Site/TypeEquipement |
| Architecture cible | (Markdown) | Diagramme Mermaid cohabitation FastIA + MaintenancePro |

### Visualiser les expériences MLflow

```bash
mlflow ui --backend-store-uri file:./mlruns
```

Puis ouvrir http://localhost:5000

### Expériences enregistrées :
- `MaintenancePro_Benchmark` — 5 modèles comparés
- `MaintenancePro_Optuna` — Optimisation RandomForest + XGBoost

---

## 📈 Résultats clés

### Meilleur modèle : XGBoost (optimisé Optuna)

| Métrique | Train | Validation | Test |
|---|---|---|---|
| Accuracy | 1.000 | 0.999 | **1.000** |
| Precision | — | 0.995 | **1.000** |
| Recall | — | 0.995 | **1.000** |
| F1-Score | 1.000 | 0.997 | **1.000** |
| AUC-ROC | — | 1.000 | **1.000** |
| MCC | — | 0.997 | **1.000** |

### Hyperparamètres optimaux

```
n_estimators: 100, max_depth: 6
learning_rate: 0.0104, subsample: 0.859
colsample_bytree: 0.649, gamma: 2.23
```

### Modèle enregistré dans MLflow Registry

- **Nom :** `MaintenancePro_BestModel` v1
- **Stage :** Staging
- **Taille :** ~50 Mo

---

## 🔬 Comparaison des 5 modèles (validation)

| Modèle | F1 | AUC | MCC |
|---|---|---|---|
| RandomForest (défaut) | 1.000 | 1.000 | 1.000 |
| XGBoost (défaut) | 0.995 | 1.000 | 0.994 |
| **XGBoost (Optuna)** | **0.997** | **1.000** | **0.997** |
| GradientBoosting | 0.992 | 1.000 | 0.991 |
| SVM | 0.964 | 0.995 | 0.960 |
| LogisticRegression | 0.955 | 0.998 | 0.949 |

---

## 🧠 Top 5 features (XGBoost)

| Rang | Feature | Importance |
|---|---|---|
| 1 | Vibration_mm_s | 80.6% |
| 2 | TempXVibration (interaction) | 9.5% |
| 3 | RatioConso (surconsommation) | 6.4% |
| 4 | NiveauSonore_dB | 1.2% |
| 5 | Pression_bar | 1.0% |

---

## 📋 Livrables

| Livrable | Fichier |
|---|---|
| Notebook complet | `notebook_module7.ipynb` |
| Analyse risques + AI Act | `docs/analyse_risques_maintenance.md` |
| Évolution architecture | `docs/evolution_architecture.md` |
| ADR-001 (pipelines) | `docs/adr/ADR-001.md` |
| ADR-002 (monitoring drift) | `docs/adr/ADR-002.md` |
| Model Card | `docs/model_card_maintenance.md` |
| 22 graphiques | `reports/` |
| Tracking MLflow | `mlruns/` |

---

## ⚖️ Considérations éthiques

- **Données personnelles exclues** : Responsable, Email, Téléphone, Opérateur
- **Question Opérateur** : Chi2 non significatif (p=0.055), mais exclu par précaution (RGPD art.22, AI Act)
- **Seuil de décision** : Abaissable pour maximiser le recall au prix de quelques fausses alertes (le coût d'une panne non détectée > coût d'une vérification)
- **Validation humaine obligatoire** avant toute intervention

---

## 🔧 Stack technique

| Composant | Technologie |
|---|---|
| Langage | Python 3.11+ |
| Manipulation données | Pandas, NumPy |
| Visualisation | Matplotlib, Seaborn, Missingno |
| Modèles | scikit-learn, XGBoost |
| Déséquilibre | `class_weight='balanced'`, `scale_pos_weight` |
| Optimisation HP | Optuna (TPESampler, MedianPruner) |
| Tracking/Registry | MLflow |
| Explicabilité | SHAP (TreeExplainer) |
| Notebook | Jupyter |

---

## 📚 Ressources

- [Brief complet](brief1_module7.md)
- [Plan détaillé](PLAN_brief1_module7.md)
- [Suivi de réalisation](verif_brief1_module7.md)
- [Projet de référence FastIA (M2)](../M2)

---

*Projet réalisé dans le cadre du Module 7 — Formation IA.*
*Mai 2026*
