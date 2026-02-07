# /esrs-csrd:supply-chain

Conformité CS3D/CSDDD, revue des contrats fournisseurs, devoir de vigilance et cartographie des risques chaîne d'approvisionnement.

## Utilisation

```
/esrs-csrd:supply-chain
```

## Entrée acceptée

- Upload de contrat fournisseur (PDF, DOCX)
- Liste de fournisseurs avec pays et catégorie d'achat
- Texte libre décrivant la chaîne d'approvisionnement
- Playbook sectoriel (`esrs-playbook.local.md`)

## Processus

### 1. Collecte du contexte

Demander :
- Le type d'analyse souhaité :
  - **Revue de contrat** : analyse d'un contrat fournisseur spécifique
  - **Cartographie des risques** : évaluation des risques de la chaîne d'approvisionnement
  - **Conformité CS3D** : audit de conformité au devoir de vigilance
  - **Clauses ESG** : génération de clauses types pour contrats fournisseurs
- Les informations sur le fournisseur ou la chaîne d'approvisionnement
- Le contexte réglementaire applicable (loi sur le devoir de vigilance FR, CS3D UE, LkSG DE)

### 2. Cadre réglementaire

#### CS3D / CSDDD (Directive européenne sur le devoir de vigilance)
- **Article 5** : Intégration dans la politique d'entreprise
- **Article 6** : Identification des incidences négatives (réelles et potentielles)
- **Article 7** : Prévention des incidences négatives potentielles
- **Article 8** : Cessation/atténuation des incidences négatives réelles
- **Article 9** : Mécanisme de plainte
- **Article 10** : Suivi de l'efficacité
- **Article 11** : Communication publique
- **Article 15** : Plan de transition climatique (aligné Paris)

#### Loi française sur le devoir de vigilance (L.225-102-4 C.com)
- Plan de vigilance couvrant : société mère, filiales, sous-traitants, fournisseurs
- Cartographie des risques, procédures d'évaluation, actions d'atténuation
- Mécanisme d'alerte et de recueil des signalements
- Dispositif de suivi et d'évaluation

#### 6 étapes du Guide OCDE sur le devoir de diligence
1. **Intégrer** la diligence raisonnable dans les politiques et systèmes de gestion
2. **Identifier et évaluer** les incidences négatives réelles et potentielles
3. **Cesser, prévenir et atténuer** les incidences négatives
4. **Suivre** la mise en oeuvre et les résultats
5. **Communiquer** sur la manière dont les incidences sont traitées
6. **Réparer** ou coopérer à la réparation le cas échéant

### 3. Analyse selon le type demandé

#### A. Revue de contrat fournisseur

Analyser le contrat clause par clause :

**Classification :**
- 🟢 **CONFORME** : Clause ESG présente et adéquate
- 🟡 **INSUFFISANT** : Clause présente mais incomplète ou imprécise
- 🔴 **ABSENT** : Clause ESG manquante et nécessaire

**Clauses à vérifier :**
- Code de conduite fournisseur (référence ou annexe)
- Engagements environnementaux (émissions, déchets, substances)
- Engagements sociaux (droits humains, travail des enfants, travail forcé, SST)
- Droit d'audit ESG (accès aux sites, documentation)
- Obligation de reporting ESG (données, KPI, fréquence)
- Clause de cascade (obligation de répercuter aux sous-traitants)
- Mécanisme de remédiation (plan d'action correctif, délais)
- Clause de résiliation ESG (en cas de violation grave)
- Protection des lanceurs d'alerte
- Conformité REACH, RoHS, minerais de conflit (si applicable)

#### B. Cartographie des risques

Pour chaque fournisseur ou catégorie :

| Critère de risque | Score (1-5) |
|-------------------|-------------|
| Pays / géographie (indices : Freedom House, TI CPI, EPI) | X |
| Secteur d'activité (risques inhérents) | X |
| Taille du fournisseur (capacité de gestion ESG) | X |
| Criticité de la relation (volume d'achats, dépendance) | X |
| Historique (incidents, audits, non-conformités) | X |
| Certification / évaluation ESG existante | X |

**Score de risque global** = moyenne pondérée

**Priorité de vigilance :**
- 🔴 Risque élevé (score > 3.5) : audit sur site, plan d'action immédiat
- 🟡 Risque moyen (score 2.5-3.5) : évaluation approfondie, suivi renforcé
- 🟢 Risque faible (score < 2.5) : suivi standard, réévaluation périodique

#### C. Conformité CS3D

Audit des 6 étapes OCDE avec niveau de maturité :
- **Niveau 1** : Non initié
- **Niveau 2** : En cours de mise en place
- **Niveau 3** : Opérationnel mais incomplet
- **Niveau 4** : Opérationnel et documenté
- **Niveau 5** : Mature et en amélioration continue

#### D. Clauses ESG types

Génération de clauses contractuelles adaptées au contexte :
- Préambule ESG
- Clause de code de conduite
- Clause d'audit et de transparence
- Clause de remédiation
- Clause de résiliation

## Format de sortie

Selon le type d'analyse, le rapport inclut :
1. **Synthèse exécutive** avec niveau de risque global
2. **Analyse détaillée** (clause par clause ou fournisseur par fournisseur)
3. **Recommandations** priorisées avec plan d'action
4. **Clauses types** proposées (si applicable)
5. **Références réglementaires** avec articles et paragraphes précis

## Avertissement

Cette analyse ne constitue pas un avis juridique. Les clauses contractuelles proposées doivent être revues et validées par un juriste avant intégration dans des contrats.
