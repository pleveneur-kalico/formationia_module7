# Model Card — MaintenancePro (Maintenance Predictive)

## Model Details

- **Nom du modele :** MaintenancePro_BestModel v1
- **Type :** XGBoost Classifier (gradient boosting)
- **Version :** 1 (enregistre dans MLflow Model Registry, stage Staging)
- **Date d'entrainement :** Mai 2026
- **Auteur :** Module 7 — Formation IA
- **Framework :** XGBoost 3.2.0, scikit-learn 1.8.0
- **Taille :** ~50 Mo
- **Registre MLflow :** `MaintenancePro_BestModel` (experiment : `MaintenancePro_Optuna`)
- **Contact :** Via le responsable de projet

---

## Intended Use

### Cas d'usage principal
Classification binaire de releves capteurs industriels pour predire l'imminence d'une panne sur un equipement. Le modele analyse les donnees de capteurs (temperature, vibration, pression, consommation electrique, bruit) et predit si l'equipement est en etat normal (0) ou en situation de panne imminente (1).

### Utilisateurs vises
- Techniciens de maintenance industrielle
- Responsables de planification de maintenance
- Le modele est un **outil d'aide a la decision** — les predictions doivent etre validees par un humain avant toute intervention

### Domaine d'application
- Equipements industriels instrumentes (compresseurs, pompes, moteurs, turbines, convoyeurs)
- 6 sites industriels en France
- 5 fabricants (ABB, Siemens, Schneider, Danfoss, Bosch Rexroth)

---

## Out-of-Scope Uses

### Usages exclus
- ❌ **Decision automatisee sans validation humaine** : le modele ne doit pas declencher automatiquement des arrets de machine ou des interventions sans qu'un technicien ait valide la prediction
- ❌ **Evaluation de performance des operateurs** : la variable Operateur a ete exclue du modele. Utiliser les predictions pour evaluer un employe est interdit (RGPD art. 22, AI Act)
- ❌ **Equipements non couverts** : le modele n'est pas entraine pour des types d'equipements differents de ceux du dataset (ex: alternateurs, vannes...)
- ❌ **Sites non couverts** : les 6 sites d'entrainement sont en France metropolitaine. La generalisation a d'autres zones climatiques n'est pas validee
- ❌ **Decision de securite critique** : si l'equipement est un composant de securite reglemente, le modele ne remplace pas les procedures de securite homologues

---

## Training Data

- **Source :** Jeu de donnees synthetique genere par `generate_datasets.py`
- **Taille :** 7 000 releves (70% des 10 000 releves totaux, split train)
- **Periode :** 2 ans d'historique simule
- **Features :** 37 variables (apres nettoyage, feature engineering et one-hot encoding)
  - 6 variables capteurs numeriques : Temperature_C, Vibration_mm_s, Pression_bar, Consommation_kWh, NiveauSonore_dB, HeuresDepuisMaintenance
  - 7 features derivees : AgeEquipement_jours, RatioConso, HeureJour, Mois, TempXVibration, JourSemaine, Anciennete_log
  - 1 variable ordinale encodee : NiveauCriticite
  - 23 variables one-hot : TypeEquipement (4 dummies), Fabricant (4), Site (5), Region (5), Localisation (4)
- **Desequilibre :** ~12.4% de pannes, ~87.6% de fonctionnement normal (ratio ~7:1)
- **Pretraitement :**
  - Valeurs aberrantes remplacees par NaN puis imputation par mediane conditionnelle (par TypeEquipement)
  - Donnees personnelles exclues (Responsable, Email, Telephone, Operateur)
  - Doublons et orphelins supprimes
  - Split stratifie (70/15/15), seed=42

---

## Evaluation Data

- **Validation :** 1 500 releves (15%), stratifies
- **Test :** 1 500 releves (15%), stratifies — **jamais utilises avant l'evaluation finale**
- **Metriques :** Accuracy, Precision, Recall, F1-Score, AUC-ROC, Matthews Correlation Coefficient (MCC)

---

## Metrics (XGBoost Optimise)

| Metrique | Train | Validation | Test |
|---|---|---|---|
| Accuracy | 1.0000 | 0.9993 | 1.0000 |
| Precision | — | 0.9950 | 1.0000 |
| Recall | — | 0.9950 | 1.0000 |
| F1-Score | 1.0000 | 0.9973 | 1.0000 |
| AUC-ROC | — | 1.0000 | 1.0000 |
| MCC | — | 0.9970 | 1.0000 |

### Hyperparametres optimaux (Optuna, 50 essais)

```
n_estimators: 100
max_depth: 6
learning_rate: 0.0104
subsample: 0.859
colsample_bytree: 0.649
min_child_weight: 1
gamma: 2.23
reg_alpha: 9.65e-08
reg_lambda: 4.93e-06
scale_pos_weight: ~7.1
```

### Meilleur F1 CV (3-fold) : 0.9977 ± 0.0008

---

## Ethical Considerations

### Donnees personnelles
- Les colonnes `Responsable`, `Email`, `Telephone`, et `Operateur` ont ete **exclues** avant l'entrainement
- Aucune donnee personnelle n'est utilisee comme feature du modele
- Conformite RGPD : art. 5 (minimisation), art. 22 (decision automatisee)

### Biais identifies
- L'analyse de biais par Site et par TypeEquipement n'a pas revele d'ecart de F1 > 5% entre les sous-groupes
- Le modele semble equitable sur les dimensions testees
- **Point de vigilance :** les donnees sont synthetiques et peuvent ne pas refleter les biais reels d'un deployement industriel

### Impact des erreurs
| Type d'erreur | Consequence | Cout |
|---|---|---|
| **Faux negatif** (panne non detectee) | Arret non planifie, risque securite | **Tres eleve** |
| **Faux positif** (fausse alerte) | Verification inutile, cout de deplacement | Faible a modere |

### Seuil de decision
Le seuil par defaut (0.5) donne un rappel de 100%. Si le rappel venait a baisser en production, le seuil peut etre abaisse a 0.3 pour privilegier la detection de toutes les pannes, au prix d'une legere augmentation des fausses alertes.

### Qualification reglementaire
Voir `docs/analyse_risques_maintenance.md` pour l'analyse AI Act detaillee. En resume : le systeme pourrait etre **haut risque** si les equipements surveilles sont des composants de securite (Annexe III, point 6).

---

## Caveats and Recommendations

### Limites connues
1. **Donnees synthetiques :** Les performances rapportees (F1 Test = 1.000) peuvent etre optimistes. Les donnees reelles contiendraient plus de bruit et de cas ambigus.
2. **Vibration comme proxy parfait :** La correlation Vibration-PanneLabel (0.87) est tres elevee, ce qui simplifie la tache de classification. En reel, des pannes sans signature vibratoire existeraient.
3. **Distribution des sites :** Les 6 sites sont simules independamment. La generalisation inter-site reelle peut differer.
4. **Saisonnalite :** 2 ans de donnees = 2 cycles saisonniers. Une tendance long-terme (degradation progressive) pourrait ne pas etre capturee.

### Recommandations pour la production
1. **Validation humaine obligatoire** avant toute intervention declenchee par le modele
2. **Seuil de decision** configurable selon le cout metier (abaisser pour maximiser le recall dans les environnements a risque)
3. **Reentrainement periodique** (trimestriel) avec les nouveaux releves capteurs
4. **Monitoring de drift** (PSI) sur les 5 variables capteurs principales
5. **Feedback loop** : enregistrer les pannes confirmees/infirmees pour affiner le modele
6. **Validation croisee par site** avant deployement sur un nouveau site

### Metriques de production a suivre
- Rappel (prioritaire : pannes detectees / pannes reelles)
- Precision (secondaire : taux de fausses alertes acceptable)
- Temps moyen avant panne predit vs reel
- Taux de drift PSI mensuel par feature

---

## References

- Mitchell et al. (2019) — [Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993)
- XGBoost Documentation — https://xgboost.readthedocs.io/
- MLflow Model Registry — https://mlflow.org/docs/latest/model-registry.html
- AI Act (Reglement 2024/1689) — Annexe III

---

*Document produit dans le cadre du Module 7 — Formation IA.*
*Date : Mai 2026*
