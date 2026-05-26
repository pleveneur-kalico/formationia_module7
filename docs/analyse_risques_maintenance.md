# Analyse des risques — MaintenancePro (Maintenance Predictive)

## 1. Qualification AI Act

### Contexte reglementaire

Le reglement europeen sur l'intelligence artificielle (AI Act, Reglement 2024/1689) classe les systemes d'IA en quatre niveaux de risque : inacceptable, haut, limite, minimal.

### Analyse de MaintenancePro

**Fonction du systeme :** Classification binaire predictant la probabilite de panne d'un equipement industriel a partir de donnees capteurs (temperature, vibration, pression, consommation, bruit).

**Analyse de l'Annexe III — Systemes a haut risque :**

| Point de l'Annexe III | Applicable ? | Justification |
|---|---|---|
| Point 1 : Biometrie | ❌ Non | Pas de donnees biometriques |
| Point 2 : Infrastructure critique | ⚠️ Possible | Si equipements critiques (energie, eau), le systeme touche a la securite de l'infrastructure |
| Point 3 : Education | ❌ Non | Pas dans le secteur educatif |
| Point 4 : Emploi/travailleurs | ⚠️ Possible | Si le modele influence les plannings ou evaluations des operateurs |
| Point 5 : Services essentiels | ❌ Non | Pas de scoring credit/assurance |
| Point 6 : Composants de securite | ⚠️ **Potentiellement** | Si l'equipement est un composant de securite d'un produit soumis a evaluation de conformite |
| Point 7 : Justice/democratie | ❌ Non | Pas dans le secteur judiciaire |

**Conclusion :** Le systeme **pourrait etre classe a haut risque** selon deux scenarios :

1. **Scenario securite (Annexe III, point 6)** : Si les equipements surveilles sont des composants de securite au sens de la legislation d'harmonisation de l'Union (ex: equipements sous pression, machines de levage...). Dans ce cas, le systeme est haut risque.
2. **Scenario non-securite** : Si les equipements ne sont pas des composants de securite, le systeme releve du risque **limite** (obligations de transparence uniquement).

**Recommandation :** Par precaution, **traiter le systeme comme haut risque** et respecter les obligations correspondantes (gestion des risques, documentation technique, transparence, controle humain, robustesse).

### Comparaison avec FastIA (M2)

| Aspect | FastIA (NLP, tickets) | MaintenancePro (tabulaire, capteurs) |
|---|---|---|
| **Fonction** | Routage prioritaire de tickets support | Prediction de pannes industrielles |
| **Classification AI Act** | Risque limite (Annexe III non applicable) | Risque potentiellement haut (Annexe III point 6) |
| **Obligations** | Transparence (informer l'utilisateur) | Transparence + gestion des risques + documentation + controle humain |
| **Impact erreur** | Retard de traitement ticket | Risque securite physique, arret de production |
| **Niveau de controle humain requis** | Faible (supervision) | Eleve (validation humaine avant intervention) |

**Conclusion :** MaintenancePro est un cran au-dessus de FastIA en termes de risque reglementaire. La stack FastIA devrait integrer les obligations haut-risque (documentation technique, journalisation des decisions, controle humain) comme un module optionnel activable par projet.

---

## 2. Comparaison des enjeux ethiques

| Dimension | FastIA (NLP, tickets) | MaintenancePro (tabulaire, capteurs) |
|---|---|---|
| **Donnees personnelles** | Contenu des messages clients (noms, emails, description de problemes) | Noms responsables, emails, telephones, initiales operateurs |
| **Anonymisation** | Regex + NER spaCy sur texte libre | Drop direct de colonnes (structure) |
| **Decision automatisee** | Routage prioritaire des tickets (impact modere) | Planification de maintenance (impact eleve si errone) |
| **Impact d'une erreur** | Ticket mal route → delai de traitement | Panne non detectee → risque physique, arret de production, cout financier |
| **Biais potentiel** | Linguistique (langues), culturel (formulation) | Par site geographique (conditions differentes), par type d'equipement (usure variable) |
| **Cadre reglementaire** | RGPD art. 22, AI Act risque limite | RGPD art. 22, AI Act potentiellement haut risque |
| **Explicabilite** | Souhaitable (pourquoi ce ticket est prioritaire ?) | **Essentielle** (pourquoi cette machine est a risque ? obligation securite) |
| **Consentement** | Clients informes de l'usage de leurs donnees | Operateurs doivent etre informes si leurs donnees sont utilisees |

---

## 3. Analyse de biais detaillee

(Voir aussi le notebook pour les resultats chiffres)

### Biais par Site

Les metriques (F1, Recall, Precision) sont calculees pour chaque site industriel. Un ecart de F1 > 5% entre le meilleur et le moins bon site indiquerait un biais.

**Causes possibles de biais par site :**
- Conditions environnementales differentes (temperature exterieure, humidite)
- Qualite des capteurs variable selon le site
- Volume de donnees d'entrainement different

**Attenuation proposee :**
- Collecter davantage de donnees sur les sites sous-representes
- Entrainer des modeles par site si les distributions sont tres differentes
- Reequilibrer les poids des echantillons par site

### Biais par TypeEquipement

De meme, un ecart > 5% entre types d'equipements signalerait un biais.

**Causes possibles :**
- Modes de defaillance differents (un compresseur ne tombe pas en panne comme une turbine)
- Distribution des capteurs differente selon le type
- Volume de donnees variable (certains types moins representes)

**Attenuation proposee :**
- Feature engineering specifique par type d'equipement
- Modeles specialises par type si necessaire
- Collecte ciblee sur les types sous-performants

### Biais operateur

Bien que la variable Operateur ait ete exclue, un biais indirect pourrait persister si les operateurs sont affectes preferentiellement a certains equipements ou sites. Ce point devra etre surveille en production.

---

## 4. Recommandations pour la mise en production

| Obligation | Action concrete |
|---|---|
| **Gestion des risques** | Documenter les risques identifies (FN, FP, biais) et les mesures d'attenuation dans ce document |
| **Documentation technique** | Conserver le notebook, les metriques MLflow, la signature du modele, les resultats SHAP |
| **Transparence** | Informer les utilisateurs finaux que les predictions sont assistees par IA |
| **Controle humain** | Toute prediction de panne doit etre validee par un technicien avant intervention |
| **Robustesse** | Reentrainement periodique (trimestriel), monitoring de drift (PSI) sur les features capteurs |
| **Journalisation** | Logger toutes les predictions, les feedbacks (panne confirmee/infirmee), et les actions prises |

---

*Document produit dans le cadre du Module 7 — Formation IA.*
*Date : Mai 2026*
