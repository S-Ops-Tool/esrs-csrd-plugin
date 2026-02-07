# /esrs-csrd:brief-esg

Veille réglementaire ESG, briefings synthétiques et préparation de réponse à incident.

## Utilisation

```
/esrs-csrd:brief-esg [type]
```

**Types disponibles :**
- `daily` ou `quotidien` : briefing quotidien de veille ESG
- `topic` ou `sujet` : briefing thématique approfondi
- `incident` : préparation de réponse à un incident ESG

## Processus

### Mode 1 : Briefing quotidien (`daily`)

Demander :
- Les sujets d'intérêt prioritaires (climat, social, gouvernance, réglementation)
- Le secteur d'activité
- Les sources de veille préférées

Produire un briefing structuré :

#### Format du briefing quotidien

**En-tête :**
- Date du briefing
- Période couverte

**Sections :**

1. **Réglementation UE / France**
   - Nouveaux textes publiés (JOUE, JORF)
   - Consultations publiques en cours
   - Décisions de justice pertinentes
   - Calendrier des échéances à venir (30 jours)

2. **Standards et référentiels**
   - Mises à jour ESRS / EFRAG
   - Evolution GRI, ISSB/IFRS S1-S2
   - Nouvelles guidelines sectorielles

3. **Actualité sectorielle**
   - Rapports de durabilité publiés par des pairs
   - Controverses ESG dans le secteur
   - Etudes et benchmarks

4. **Signaux faibles**
   - Tendances émergentes
   - Positions de parties prenantes (ONG, investisseurs)
   - Initiatives de place

**Pour chaque élément :**
- Titre et source
- Résumé en 2-3 phrases
- Impact potentiel pour l'entreprise (Faible / Moyen / Elevé)
- Action suggérée (A suivre / A analyser / Action requise)

### Mode 2 : Briefing thématique (`topic`)

Demander :
- Le sujet à approfondir
- Le public cible du briefing (direction, conseil, équipe RSE, opérationnel)
- Le niveau de détail souhaité

Produire :
1. **Contexte** : historique et état des lieux du sujet
2. **Cadre réglementaire** : textes applicables avec références précises
3. **Enjeux pour l'entreprise** : impacts identifiés et risques
4. **Benchmark** : pratiques de marché et bonnes pratiques
5. **Recommandations** : actions proposées, priorisées
6. **Annexes** : sources, références, glossaire

### Mode 3 : Réponse incident (`incident`)

Demander :
- Nature de l'incident (environnemental, social, gouvernance, controverse médiatique)
- Faits connus et chronologie
- Parties prenantes impactées ou impliquées
- Actions déjà prises

Produire :
1. **Qualification de l'incident**
   - Type : environnemental / social / gouvernance / mixte
   - Gravité estimée : mineure / significative / majeure / critique
   - Exposition médiatique : faible / moyenne / forte
   - Implications réglementaires potentielles

2. **Obligations de reporting**
   - Déclaration réglementaire requise ? (DREAL, inspection du travail, CNIL, AMF)
   - Délais de déclaration
   - Impact sur le rapport de durabilité CSRD en cours

3. **Eléments de langage**
   - Communication interne (salariés, CSE)
   - Communication externe (médias, investisseurs, clients)
   - Positions à tenir et à éviter

4. **Plan d'action immédiat**
   - Mesures conservatoires
   - Investigations à mener
   - Parties prenantes à contacter
   - Calendrier des 72 premières heures

5. **Suivi post-incident**
   - Plan de remédiation
   - Retour d'expérience (REX)
   - Mise à jour des processus

## Sources de veille recommandées

- **EFRAG** : mises à jour standards ESRS, guides d'implémentation
- **Commission européenne** : JOUE, consultations publiques DG FISMA / DG JUST
- **AMF** : rapports, recommandations, décisions
- **ISSB / IFRS Foundation** : standards IFRS S1, S2
- **GRI** : mises à jour standards GRI
- **Légifrance** : JORF, textes consolidés
- **ADEME** : publications, outils, méthodologies
- **Proxinvest / ISS / Glass Lewis** : politiques de vote, analyses
- **ONG sectorielles** : rapports, classements, campagnes

## Format de sortie

Briefing formaté en markdown avec :
- Résumé exécutif (5 lignes max)
- Sections détaillées selon le mode choisi
- Tableau d'actions recommandées avec priorités
- Liens vers les sources originales (quand disponibles)
