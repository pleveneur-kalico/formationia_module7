# Module 7 — Faire evoluer l'architecture d'une IA

**Duree** : 17 heures (7h presentiel + 4h tele-presentiel + 6h asynchrone)
**Fil rouge** : Construire un modele de ML classique sur donnees tabulaires (maintenance predictive) et, a chaque etape, confronter le travail avec l'architecture FastIA pour proposer son evolution vers le multi-modalite.

---

## Competences evaluees

| Competence | Intitule | Niveau atteint | Brief |
|---|---|---|---|
| **C2** | Identifier les risques ethiques et societaux a prendre en compte dans le cadre de l'exploitation de la solution d'IA pour prevenir les derives eventuelles | **Niveau 3 (consolide)** | B1 |
| **C4** | Choisir un modele IA pour disposer d'une solution adaptee et performante par rapport aux cas d'usage | **Niveau 2** | B1 |
| **C7** | Contribuer a la conception et a l'evaluation de la proposition d'architecture cible | **Niveau 2** | B1 |

---

## Brief

### Brief 1 — Maintenance predictive : ML classique et evolution de l'architecture FastIA

| | |
|---|---|
| **Duree estimee** | 11 heures |
| **Competences evaluees** | C4 — Niveau 2, C7 — Niveau 2, C2 — Niveau 3 (consolidation) |
| **Objectif** | Realiser un cycle complet de ML classique (classification binaire de pannes industrielles) tout en evaluant a chaque etape la capacite de l'architecture FastIA a supporter ce nouveau type de projet |
| **Activites cles** | EDA + reflexion ingestion, preparation + reflexion ethique (anonymisation, Operateur comme feature, datasheet), benchmark 4+ modeles (LogReg/RF/XGBoost/GB) avec 6 metriques + reflexion MLOps (MLflow, monitoring, serving), analyse de risques + qualification AI Act, synthese architecturale (tableau d'ecart 8+ dimensions, 2 ADR, diagramme cible), model card |
| **Livrables** | Notebook complet avec reflexions integrees, analyse de risques, dossier d'evolution architecturale, 2 ADR, model card |
| **Evaluation C4-Nv2** | L'apprenant sait construire, entrainer et selectionner des modeles de ML classique (et non plus seulement comparer des modeles pre-entraines comme en M4). Il conduit un benchmark complet avec metriques adaptees au contexte metier (recall prioritaire pour la securite), optimise les hyperparametres et formule un choix argumente. Progression depuis M4 (comparaison de modeles sur etagere) vers la construction et la selection de modeles entraines |
| **Evaluation C7-Nv2** | L'apprenant sait evaluer une architecture existante face a un nouveau type de projet — pas en theorie mais a travers l'experience concrete de construire un modele different. Les constats architecturaux emergent du travail reel (« j'ai essaye d'enregistrer un XGBoost dans MLflow, voila ce qui a marche et ce qui a coince »). Progression depuis M4 (conception d'une architecture pour un seul type) vers l'evaluation et l'adaptation d'une architecture multi-modalite |
| **Evaluation C2-Nv3** | L'apprenant applique l'analyse ethique a un domaine industriel avec des enjeux differents du NLP : securite des travailleurs, evaluation implicite des operateurs, impact des faux negatifs. La qualification AI Act porte sur un domaine different (securite au travail vs routage de tickets), montrant la transversalite de la competence |

---

## Bilan du module

A la fin du M7 :
- **C4 passe au niveau 2** : progression depuis la comparaison de modeles pre-entraines (M4) vers la construction, l'entrainement et la selection de modeles de ML classique sur donnees tabulaires. L'apprenant maitrise un cycle complet : baseline → benchmark → optimisation → evaluation finale avec metriques adaptees au contexte metier.
- **C7 passe au niveau 2** : progression depuis la conception d'architecture (M4) vers l'evaluation d'une architecture existante face a un nouveau type de projet. Les constats ne sont pas theoriques — ils emergent de la confrontation concrete entre la stack NLP et un projet tabulaire.
- **C2 consolide le niveau 3** : l'apprenant demontre la transversalite de la competence ethique en l'appliquant a un domaine industriel (securite, donnees capteurs, evaluation d'operateurs) et en comparant les enjeux avec le projet NLP.

### Etat global des competences apres M7

| Competence | Niveau | Progression |
|---|---|---|
| C1 | 2/3 | M3 → M4 |
| C2 | **3/3** | M2 → M3 → M4 → M7 (consolide) |
| C3 | 2/3 | M2 → M3 |
| C4 | 2/3 | M4 → M7 |
| C5 | 2/3 | M1 → M6 |
| C6 | **3/3** | M0 → M1 → M5 |
| C7 | 2/3 | M4 → M7 |
| C8 | **3/3** | M4 → M5 → M6 |
| C9 | 2/3 | M5 → M6 |

**3 competences au niveau max (C2, C6, C8), 6 en progression (C1, C3, C4, C5, C7, C9). Le module M8 completera C7 au niveau 3 (architecture d'un nouveau projet complet) et consolidera C4. M9 preparera la certification.**
