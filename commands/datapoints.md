# /esrs-csrd:datapoints

Inventaire des datapoints ESRS requis, avec statut de collecte, systèmes sources et plan d'action.

## Utilisation

```
/esrs-csrd:datapoints
```

## Processus

### 1. Collecte du contexte

Demander :
- Les résultats de l'évaluation de double matérialité (quels standards sont matériels)
- Le statut de l'entreprise pour les provisions de phase-in (taille, cotation, exercice)
- Les systèmes d'information en place (ERP, SIRH, HSE, etc.)
- Le playbook sectoriel si disponible (`esrs-playbook.local.md`)

### 2. Architecture des datapoints ESRS

Les ~1100 datapoints se répartissent en :

#### ESRS 2 - Informations générales (obligatoire pour tous)
- **GOV-1** : Rôle des organes d'administration (~15 datapoints)
- **GOV-2** : Information et enjeux de durabilité traités (~8 datapoints)
- **GOV-3** : Intégration dans les systèmes d'incitation (~10 datapoints)
- **GOV-4** : Déclaration de diligence raisonnable (~6 datapoints)
- **GOV-5** : Gestion des risques et contrôle interne (~8 datapoints)
- **SBM-1** : Stratégie, modèle économique, chaîne de valeur (~20 datapoints)
- **SBM-2** : Intérêts et points de vue des parties prenantes (~10 datapoints)
- **SBM-3** : Impacts, risques et opportunités matériels (~12 datapoints)
- **IRO-1** : Description du processus d'identification des IRO (~15 datapoints)
- **IRO-2** : Exigences de divulgation couvertes par les standards (~5 datapoints)
- **MDR-P** : Politiques (~8 datapoints par politique)
- **MDR-A** : Actions (~10 datapoints par action)
- **MDR-T** : Cibles (~8 datapoints par cible)
- **MDR-M** : Métriques (~5 datapoints par métrique)

#### ESRS E1 - Changement climatique (~90 datapoints)
- E1-1 : Plan de transition
- E1-2 : Politiques climat
- E1-3 : Actions climat
- E1-4 : Cibles climat
- E1-5 : Consommation d'énergie
- E1-6 : Emissions GES brutes Scope 1, 2, 3
- E1-7 : Absorptions et crédits carbone
- E1-8 : Tarification interne du carbone
- E1-9 : Effets financiers anticipés

#### ESRS E2 - Pollution (~60 datapoints)
- E2-1 à E2-6 : Politiques, actions, cibles, pollution air/eau/sol, substances préoccupantes, effets financiers

#### ESRS E3 - Eau et ressources marines (~50 datapoints)
- E3-1 à E3-5 : Politiques, actions, cibles, consommation d'eau, effets financiers

#### ESRS E4 - Biodiversité et écosystèmes (~70 datapoints)
- E4-1 à E4-6 : Plan de transition, politiques, actions, cibles, métriques d'impact, effets financiers

#### ESRS E5 - Utilisation des ressources et économie circulaire (~55 datapoints)
- E5-1 à E5-6 : Politiques, actions, cibles, flux de ressources, déchets, effets financiers

#### ESRS S1 - Effectifs propres (~100 datapoints)
- S1-1 à S1-17 : Politiques, engagement, remédiation, caractéristiques effectifs, santé-sécurité, rémunération, formation, dialogue social, équilibre vie pro/perso, incidents, diversité

#### ESRS S2 - Travailleurs chaîne de valeur (~50 datapoints)
- S2-1 à S2-5 : Politiques, engagement, remédiation, impacts, actions

#### ESRS S3 - Communautés affectées (~50 datapoints)
- S3-1 à S3-5

#### ESRS S4 - Consommateurs et utilisateurs (~50 datapoints)
- S4-1 à S4-5

#### ESRS G1 - Conduite des affaires (~35 datapoints)
- G1-1 à G1-6 : Culture d'entreprise, gestion fournisseurs, corruption, lobbying, paiements, lanceurs d'alerte

### 3. Inventaire par datapoint

Pour chaque standard matériel, générer un inventaire structuré :

| # | Standard | DR | Datapoint | Type | Obligatoire/Phase-in | Statut | Source | Responsable | Action |
|---|----------|----|-----------| -----|---------------------|--------|--------|-------------|--------|
| 1 | E1 | E1-6 | Emissions GES Scope 1 brutes (tCO2e) | Quantitatif | Obligatoire | A collecter | Bilan carbone | HSE | Réaliser bilan GES |

**Statuts possibles :**
- ✅ Disponible : donnée déjà collectée et fiable
- 🔄 En cours : collecte initiée, données partielles
- ⚠️ A collecter : donnée identifiée mais pas encore collectée
- ❌ Non disponible : donnée non accessible, système source absent
- 🔵 Phase-in : non requis pour cet exercice

### 4. Plan de collecte

Produire un plan de collecte priorisé :

**Priorité 1 - Données obligatoires exercice N :**
- Toutes les DR d'ESRS 2
- DR des standards matériels sans phase-in

**Priorité 2 - Données phase-in exercice N+1 :**
- Scope 3 (si applicable)
- Standards sociaux chaîne de valeur (S2-S4)

**Priorité 3 - Amélioration continue :**
- Granularité additionnelle
- Données volontaires (entité-spécifiques)

### 5. Analyse des écarts systèmes

Identifier les besoins en :
- Nouveaux systèmes de collecte
- Interfaces entre systèmes existants
- Processus manuels à automatiser
- Formations nécessaires

## Format de sortie

1. **Tableau d'inventaire complet** par standard
2. **Statistiques** : % de datapoints disponibles, en cours, à collecter, par standard
3. **Plan de collecte priorisé** avec responsables et échéances proposées
4. **Cartographie systèmes sources** : quels systèmes alimentent quels datapoints
5. **Liste des trous** : datapoints critiques sans source de données identifiée
