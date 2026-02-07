# Inventaire des datapoints ESRS

## Vue d'ensemble

Cette compétence couvre l'architecture des ~1100 datapoints définis par les ESRS, leur classification, les plans de collecte et le mapping vers les systèmes d'information sources. Un datapoint est une unité d'information élémentaire exigée par les standards, pouvant être de nature narrative, quantitative, monétaire, ou semi-quantitative.

**Textes de référence :**
- ESRS 1 §§86-100 : Exigences minimales de divulgation (MDR)
- ESRS 2 + E1-E5, S1-S4, G1 : Application Requirements (AR) détaillant chaque datapoint
- EFRAG IG-3 : Liste des datapoints ESRS et leur classification
- Annexe B des ESRS : Tables de correspondance datapoints

---

## Classification des datapoints

### Par nature d'information

| Type | Description | Exemples |
|------|-------------|----------|
| **Narratif** | Description qualitative | Politique environnementale, processus de due diligence |
| **Quantitatif** | Donnée chiffrée non monétaire | tCO2e, m3 d'eau, nombre d'accidents, % femmes |
| **Monétaire** | Donnée financière | EUR investis, coût des actions, provisions |
| **Semi-quantitatif** | Combinaison narratif + chiffré | Description + KPI associé |
| **Binaire** | Oui/Non | Existence d'une politique, adhésion à une initiative |
| **Temporel** | Date ou période | Année de base, horizon de la cible, date d'adoption |

### Par caractère obligatoire

| Catégorie | Description |
|-----------|-------------|
| **Obligatoire** (Mandatory) | Requis pour toutes les entreprises assujetties (essentiellement ESRS 2) |
| **Soumis à matérialité** | Requis uniquement si le standard est matériel |
| **Phase-in** | Report possible selon taille et exercice |
| **Volontaire** (may disclose) | Information encouragée mais non obligatoire |
| **Conditionnel** | Requis si une condition est remplie (ex: "si l'entreprise a adopté un prix interne du carbone") |

### Par fréquence de mise à jour

| Fréquence | Datapoints types |
|-----------|-----------------|
| **Annuelle** | Emissions GES, consommation énergie, effectifs, AT, déchets |
| **Ponctuelle puis mise à jour si changement** | Politiques, description du modèle économique, processus de matérialité |
| **Continue** | Incidents, controverses, résultats de remédiation |

---

## Architecture détaillée par standard

### ESRS 2 - Informations générales (~120 datapoints)

#### GOV - Gouvernance (~47 datapoints)

**GOV-1 : Rôle des organes d'administration** (~15 DP)
- Composition de l'organe (nombre, indépendants, représentants salariés)
- Compétences et expertise en durabilité
- Rôle dans la supervision des IRO matériels
- Fréquence de traitement des sujets durabilité
- Interaction avec les parties prenantes sur les enjeux de durabilité

**GOV-2 : Information des organes et enjeux traités** (~8 DP)
- Processus d'information sur les enjeux de durabilité
- Liste des enjeux matériels traités durant l'exercice
- Nature des décisions prises

**GOV-3 : Systèmes d'incitation** (~10 DP)
- Existence de rémunération liée à la durabilité
- Pourcentage de rémunération variable liée
- Indicateurs de durabilité utilisés
- Niveaux hiérarchiques concernés

**GOV-4 : Déclaration de diligence raisonnable** (~6 DP)
- Mapping sur les 6 étapes OCDE
- Champ d'application (propre + chaîne de valeur)

**GOV-5 : Gestion des risques et contrôle interne** (~8 DP)
- Intégration durabilité dans le dispositif de gestion des risques
- Processus de contrôle interne sur le reporting durabilité

#### SBM - Stratégie et modèle économique (~42 DP)

**SBM-1** (~20 DP) : Secteurs, produits/services, marchés, chaîne de valeur, effectifs par géographie, CA par activité
**SBM-2** (~10 DP) : Parties prenantes clés, modes d'engagement, résultats
**SBM-3** (~12 DP) : IRO matériels, interaction avec le modèle économique, résilience de la stratégie

#### IRO - Impacts, risques et opportunités (~20 DP)

**IRO-1** (~15 DP) : Méthodologie de double matérialité, périmètre, seuils, parties prenantes consultées
**IRO-2** (~5 DP) : Liste des DR couvertes, justification des exclusions

#### MDR - Exigences minimales de divulgation (~variable, par item)

Chaque politique, action, cible et métrique déclarée doit respecter les MDR :
- **MDR-P** (politiques) : ~8 DP par politique
- **MDR-A** (actions) : ~10 DP par action
- **MDR-T** (cibles) : ~8 DP par cible
- **MDR-M** (métriques) : ~5 DP par métrique

### ESRS E1 - Changement climatique (~90 datapoints)

| DR | Datapoints clés | Type |
|----|-----------------|------|
| E1-1 Plan de transition | Objectifs GES (cibles absolues et intensité), trajectoire de décarbonation, CapEx/OpEx prévus, hypothèses, dépendance aux crédits carbone | Narratif + Quantitatif + Monétaire |
| E1-5 Consommation énergie | Consommation totale (MWh), par source (fossile/renouvelable/nucléaire), mix énergétique (%), intensité (MWh/unité), part du renouvelable | Quantitatif |
| E1-6 Emissions GES | Scope 1 brut (tCO2e), Scope 2 location-based, Scope 2 market-based, Scope 3 par catégorie (15 catégories GHG Protocol), total, intensité (tCO2e/unité ou /EUR CA) | Quantitatif |
| E1-7 Absorptions et crédits | Absorptions par type, crédits achetés/retirés, certification | Quantitatif |
| E1-8 Tarification carbone | Prix interne (EUR/tCO2e), périmètre, utilisation dans les décisions d'investissement | Quantitatif + Narratif |
| E1-9 Effets financiers | Risques physiques (aigus/chroniques), risques de transition (réglementaire, marché, techno, réputation), opportunités, quantification (EUR) | Monétaire + Narratif |

### ESRS S1 - Effectifs propres (~100 datapoints)

| DR | Datapoints clés | Type |
|----|-----------------|------|
| S1-6 Caractéristiques salariés | Effectif total par genre, pays, type de contrat (CDI/CDD), temps plein/partiel, turnover, embauches | Quantitatif |
| S1-7 Travailleurs non-salariés | Nombre par type (intérimaires, indépendants), activités principales | Quantitatif |
| S1-8 Conventions collectives | % salariés couverts, par pays, conditions des non-couverts | Quantitatif |
| S1-9 Diversité | Répartition H/F par catégorie professionnelle, tranche d'âge, handicap | Quantitatif |
| S1-13 Formation | Heures de formation par salarié par genre/catégorie, % salariés formés, compétences développées | Quantitatif |
| S1-14 Santé-sécurité | Taux de fréquence, taux de gravité, décès, maladies professionnelles, couverture système SST | Quantitatif |
| S1-16 Rémunération | Ecart H/F (%), ratio PDG/médiane, salaire adéquat | Quantitatif + Monétaire |

---

## Plan de collecte type

### Phase 1 : Cartographie des systèmes sources

| Système | Type | Datapoints alimentés |
|---------|------|---------------------|
| ERP (SAP, Sage X3, etc.) | Transactionnel | Achats, CA, investissements, fournisseurs |
| SIRH (SAP HR, Sage, etc.) | RH | Effectifs, contrats, formation, rémunération, diversité |
| Logiciel HSE | Sécurité | AT/MP, incidents, DUERP, formations sécurité |
| Comptabilité énergie | Environnement | Consommation par énergie, par site |
| Bilan carbone (Bilan Carbone / GHG Protocol) | Environnement | Emissions GES Scope 1, 2, 3 |
| Registre déchets | Environnement | Volumes par type, taux de recyclage |
| GED / Sharepoint | Documents | Politiques, procédures, comptes-rendus |
| EcoVadis / plateforme achats | Achats responsables | Evaluations fournisseurs, scores ESG |

### Phase 2 : Analyse des écarts de données

Pour chaque datapoint, évaluer :
1. **Disponibilité** : la donnée existe-t-elle dans un système ?
2. **Qualité** : est-elle fiable, complète, auditée ?
3. **Format** : est-elle dans le format requis par l'ESRS ?
4. **Granularité** : niveau de détail suffisant (par site, genre, catégorie) ?
5. **Fréquence** : collectée à la bonne fréquence ?
6. **Périmètre** : couvre-t-elle le bon périmètre (groupe, chaîne de valeur) ?

### Phase 3 : Plan de remédiation

Pour chaque écart identifié :
- Données manquantes : identifier la source, mettre en place la collecte
- Données de qualité insuffisante : fiabiliser le processus, automatiser si possible
- Données au mauvais format : développer les transformations nécessaires
- Données hors périmètre : élargir la collecte (filiales, fournisseurs)

---

## Estimation et données de la chaîne de valeur

### Utilisation d'estimations (ESRS 1 §§99-101)

Quand les données directes ne sont pas disponibles :
- Utiliser des estimations basées sur des données sectorielles
- Documenter la méthodologie d'estimation
- Indiquer clairement dans le rapport quelles données sont estimées
- Améliorer progressivement avec des données réelles

### Provision de phase-in pour la chaîne de valeur (ESRS 1 §133)

Les 3 premières années de reporting :
- Possibilité d'utiliser des estimations sectorielles pour la chaîne de valeur
- Pas d'obligation de collecter des données primaires auprès des fournisseurs
- Obligation de décrire les efforts déployés pour collecter des données réelles

---

## Bonnes pratiques

1. **Commencer par les datapoints obligatoires** : ESRS 2, E1 (Scope 1+2), S1 (données de base)
2. **Prioriser par la matérialité** : concentrer les efforts sur les standards matériels
3. **Automatiser tôt** : mettre en place des interfaces entre systèmes dès le premier exercice
4. **Piste d'audit** : documenter la source, la date, la méthodologie pour chaque datapoint
5. **Contrôle interne** : mettre en place des contrôles de cohérence et de complétude
6. **Versionner** : garder l'historique des données pour les comparatifs N-1
