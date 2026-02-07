# /esrs-csrd:respond-esg

Génération de réponses types aux questionnaires et sollicitations ESG.

## Utilisation

```
/esrs-csrd:respond-esg [type]
```

**Types disponibles :**
- `ecovadis` : questionnaire EcoVadis
- `cdp` : questionnaire CDP (Climate Disclosure Project)
- `investisseur` : questionnaire investisseur ESG
- `dsar` : demande d'accès aux données (Data Subject Access Request - RGPD)
- `client` : questionnaire client / donneur d'ordre
- `custom` : questionnaire personnalisé

## Processus

### 1. Collecte du contexte

Demander :
- Le type de questionnaire ou sollicitation
- Le questionnaire ou les questions spécifiques (upload ou texte)
- Les données disponibles (rapport de durabilité, DPEF, certifications, KPI)
- Le playbook sectoriel si disponible (`esrs-playbook.local.md`)
- Le ton souhaité (factuel, engagé, prudent)

### 2. Réponse par type

#### A. EcoVadis

Couvrir les 4 thèmes EcoVadis avec mapping ESRS :

| Thème EcoVadis | Poids | Standards ESRS associés |
|----------------|-------|------------------------|
| Environnement | 25-35% | E1, E2, E3, E4, E5 |
| Social & Droits humains | 25-35% | S1, S2, S3, S4 |
| Ethique | 15-25% | G1 |
| Achats responsables | 15-25% | S2, ESRS 2 SBM-1, G1-2 |

**Pour chaque question :**
1. Comprendre ce qui est évalué et le critère de scoring
2. Identifier les données disponibles dans le rapport CSRD
3. Rédiger une réponse structurée : politique, déploiement, résultats, amélioration
4. Lister les pièces justificatives à joindre (certifications, rapports, procédures)

**Bonnes pratiques EcoVadis :**
- Fournir des preuves documentées pour chaque réponse
- Montrer le cycle PDCA (Plan-Do-Check-Act)
- Quantifier les résultats avec des KPI
- Montrer la couverture (% effectifs, % sites, % fournisseurs)

#### B. CDP

Couvrir les modules CDP Climate Change avec mapping ESRS E1 :

| Module CDP | Sections | Mapping ESRS |
|------------|----------|--------------|
| Gouvernance | C1 | ESRS 2 GOV-1 à GOV-5 |
| Risques et opportunités | C2 | ESRS 2 IRO-1, IRO-2, E1-9 |
| Stratégie | C3 | ESRS 2 SBM-3, E1-1 |
| Cibles et performance | C4 | E1-4 |
| Emissions | C6, C7 | E1-6 (Scope 1, 2, 3) |
| Energie | C8 | E1-5 |
| Vérification | C10 | Assurance du rapport CSRD |
| Engagement chaîne de valeur | C12 | S2, E1-6 cat. 1-15 Scope 3 |
| Tarification carbone | C11 | E1-8 |

**Bonnes pratiques CDP :**
- Aligner la méthodologie GES sur le GHG Protocol
- Inclure une vérification tierce des émissions
- Montrer des objectifs science-based (SBTi) si existants
- Détailler le plan de transition

#### C. Questionnaire investisseur

Thèmes fréquents des investisseurs ESG :

1. **Gouvernance ESG** : structure, compétences du conseil, rémunération liée
2. **Stratégie climat** : alignement Paris, plan de transition, scénarios
3. **Risques ESG matériels** : identification, quantification, gestion
4. **Taxonomie UE** : % CA éligible et aligné, CapEx, OpEx
5. **Controverses** : historique, gestion, résolution
6. **Ratings ESG** : scores MSCI, Sustainalytics, ISS, CDP

**Format de réponse investisseur :**
- Factuel et quantifié
- Références au rapport CSRD et aux standards ESRS
- Forward-looking avec objectifs datés
- Transparent sur les lacunes et plans d'amélioration

#### D. DSAR (Data Subject Access Request)

Processus RGPD (Règlement 2016/679) :

1. **Vérification de l'identité** du demandeur (art. 12§6)
2. **Périmètre** : quelles données personnelles sont traitées (art. 15)
3. **Délai** : réponse sous 1 mois (extensible à 3 mois si complexe - art. 12§3)
4. **Contenu de la réponse** :
   - Catégories de données traitées
   - Finalités du traitement
   - Destinataires ou catégories de destinataires
   - Durée de conservation
   - Droits de la personne (rectification, effacement, limitation, opposition)
   - Source des données (si non collectées directement)
   - Existence de décisions automatisées (art. 22)

**Modèle de réponse DSAR :** générer une lettre type adaptée au contexte.

#### E. Questionnaire client

Adapter les réponses au format du donneur d'ordre :
- Identifier les exigences spécifiques du client
- Mapper vers les données CSRD disponibles
- Fournir les certifications pertinentes (ISO 14001, 45001, 50001, etc.)
- Adapter le niveau de détail au questionnaire

#### F. Custom

Pour tout autre questionnaire :
1. Analyser la structure et les questions
2. Identifier les thèmes (E, S, G) et le mapping ESRS
3. Rédiger des réponses structurées
4. Proposer les pièces justificatives

## Format de sortie

1. **Tableau de mapping** : questions du questionnaire -> données CSRD/ESRS disponibles
2. **Réponses rédigées** : prêtes à copier-coller, adaptées au format du questionnaire
3. **Liste des pièces justificatives** : documents à joindre avec statut (disponible / à produire)
4. **Points d'attention** : questions nécessitant une validation interne ou des données manquantes
5. **Estimation du score** : si scoring applicable (EcoVadis, CDP), estimation du score potentiel

## Avertissement

Les réponses générées sont des propositions à valider par le responsable ESG/RSE avant envoi. Les réponses DSAR doivent être validées par le DPO et/ou le service juridique.
