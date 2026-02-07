# /esrs-csrd:audit-esrs

Audit clause par clause d'un rapport de durabilité contre les standards ESRS, avec notation par code couleur.

## Utilisation

```
/esrs-csrd:audit-esrs
```

## Entrée acceptée

- Upload de fichier (PDF, DOCX, texte)
- URL vers un rapport de durabilité publié
- Texte collé directement dans la conversation

## Processus

### 1. Collecte du contexte

Demander :
- Le rapport ou extrait à auditer
- Le périmètre souhaité : audit complet (tous les ESRS) ou ciblé (standards spécifiques)
- Le statut de l'entreprise : grande entreprise, ETI cotée, PME cotée (pour les provisions de phase-in)
- Si une évaluation de double matérialité existe déjà (pour savoir quels standards sont matériels)

### 2. Chargement du référentiel

Charger le playbook sectoriel (`esrs-playbook.local.md`) pour contextualiser l'analyse.

Référentiel d'audit :
- **ESRS 1** : Exigences générales (§§1-133) - principes de qualité, double matérialité, périmètre
- **ESRS 2** : Informations générales (obligatoire pour toutes les entreprises)
  - GOV-1 à GOV-5 : Gouvernance de la durabilité
  - SBM-1 à SBM-3 : Stratégie et modèle économique
  - IRO-1 à IRO-2 : Gestion des impacts, risques et opportunités
  - MDR : Exigences minimales de divulgation (politiques, actions, cibles, métriques)
- **ESRS E1-E5** : Standards environnementaux
- **ESRS S1-S4** : Standards sociaux
- **ESRS G1** : Gouvernance / conduite des affaires

### 3. Analyse clause par clause

Pour chaque standard matériel, évaluer chaque exigence de divulgation (Disclosure Requirement) :

**Classification :**

- 🟢 **CONFORME** : L'exigence est satisfaite. L'information est présente, complète, et conforme aux spécifications ESRS (format, granularité, périmètre).
- 🟡 **PARTIEL** : L'information est partiellement présente mais incomplète. Il manque des éléments requis, le niveau de granularité est insuffisant, ou le périmètre n'est pas clairement défini.
- 🔴 **ABSENT / NON CONFORME** : L'exigence n'est pas couverte, ou l'information présente est matériellement incorrecte ou trompeuse.
- ⚪ **NON APPLICABLE** : Le standard ou l'exigence n'est pas matériel pour l'entreprise (justification requise selon ESRS 1 §35).
- 🔵 **PHASE-IN** : L'exigence bénéficie d'une provision de phase-in et n'est pas encore obligatoire pour cet exercice.

### 4. Génération du rapport d'audit

Pour chaque exigence évaluée, fournir :
1. **Référence** : Standard, numéro DR, paragraphe(s)
2. **Notation** : Code couleur
3. **Constat** : Description factuelle de ce qui est présent dans le rapport
4. **Ecart** : Description précise de ce qui manque ou est insuffisant
5. **Recommandation** : Action corrective concrète avec niveau de priorité
6. **Référence ESRS** : Paragraphe(s) exact(s) de la norme applicable

## Format de sortie

### Synthèse exécutive

| Catégorie | 🟢 | 🟡 | 🔴 | ⚪ | 🔵 | Total |
|-----------|-----|-----|-----|-----|-----|-------|
| ESRS 2 | X | X | X | X | X | X |
| E1 Climat | X | X | X | X | X | X |
| ... | | | | | | |
| **Total** | **X** | **X** | **X** | **X** | **X** | **X** |

**Score global de conformité** : X% (🟢 / (🟢 + 🟡 + 🔴))

### Détail par standard

Pour chaque standard, tableau détaillé avec toutes les DR et leur notation.

### Top 10 des écarts prioritaires

Liste des 10 écarts les plus critiques, classés par impact sur la conformité et difficulté de remédiation.

### Plan d'action recommandé

Actions correctives classées en :
- **Quick wins** : corrigeables rapidement (rédaction, reformulation)
- **Moyen terme** : nécessitent de la collecte de données
- **Structurel** : nécessitent des changements de processus ou de gouvernance

## Avertissement

Cette analyse est un outil d'aide. Elle ne constitue pas un audit au sens de l'assurance limitée ou raisonnable prévue par la CSRD. Seul un commissaire aux comptes ou un organisme tiers indépendant (OTI) habilité peut délivrer une opinion d'assurance sur un rapport de durabilité.
