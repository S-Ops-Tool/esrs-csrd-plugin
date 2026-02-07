# Plugin ESRS/CSRD pour Claude Cowork

Plugin spécialisé dans la conformité au reporting de durabilité européen (CSRD/ESRS). Conçu pour accompagner les équipes RSE, conformité et direction financière dans la mise en oeuvre des European Sustainability Reporting Standards.

## Installation

```bash
claude plugins add esrs-csrd
```

Ou cloner ce dépôt et l'ajouter comme plugin local :

```bash
git clone <repo-url> esrs-csrd-plugin
claude plugins add ./esrs-csrd-plugin
```

## Commandes disponibles

| Commande | Description |
|----------|-------------|
| `/esrs-csrd:audit-esrs` | Audit clause par clause d'un rapport de durabilité contre les standards ESRS avec notation 🟢🟡🔴 |
| `/esrs-csrd:materiality` | Evaluation de double matérialité selon ESRS 1 §§25-62 et méthodologie EFRAG |
| `/esrs-csrd:datapoints` | Inventaire des ~1100 datapoints ESRS requis, statut de collecte, systèmes sources |
| `/esrs-csrd:supply-chain` | Conformité CS3D/CSDDD, revue contrats fournisseurs, devoir de vigilance |
| `/esrs-csrd:brief-esg` | Veille réglementaire ESG, briefings quotidiens, préparation réponse incident |
| `/esrs-csrd:respond-esg` | Réponses types : EcoVadis, CDP, questionnaires investisseurs, DSAR |

## Compétences (Skills)

Les skills sont activés automatiquement par Claude lorsque le contexte est pertinent :

| Skill | Domaine |
|-------|---------|
| `materiality-assessment` | Double matérialité, scoring IRO, méthodologie EFRAG IG-1 |
| `esrs-gap-analysis` | Audit par standard E1-E5, S1-S4, G1, provisions de phase-in |
| `datapoint-inventory` | Architecture des ~1100 datapoints, plan de collecte, systèmes sources |
| `supply-chain-due-diligence` | 6 étapes OCDE, clauses ESG, cartographie risques fournisseurs |
| `sustainability-reporting` | Principes qualité ESRS 1, cross-référencement GRI/TCFD/ISSB |
| `regulatory-watch` | Ecosystème réglementaire UE, calendrier CSRD, taxonomie verte |

## Connecteurs MCP

Le fichier `.mcp.json` est pré-configuré pour :

- **Filesystem** : accès aux documents ESRS et rapports de durabilité locaux
- **Slack** : communication avec les équipes RSE et parties prenantes
- **Google Drive** : accès aux documents partagés, rapports et pièces justificatives

### Configuration

Adaptez le fichier `.mcp.json` à votre environnement :

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@anthropic/mcp-server-filesystem", "/chemin/vers/vos/documents"]
    },
    "slack": {
      "type": "http",
      "url": "https://mcp.slack.com/mcp"
    },
    "google-drive": {
      "type": "http",
      "url": "https://mcp.google.com/drive"
    }
  }
}
```

## Personnalisation

### Playbook sectoriel

Le fichier `esrs-playbook.local.md` contient la configuration sectorielle du plugin. Par défaut, il est pré-configuré pour le secteur **machines-outils / traitement de la tôle** (NACE 28.41).

Pour l'adapter à votre secteur :

1. Modifiez les enjeux matériels dans la section double matérialité
2. Ajustez les datapoints prioritaires selon votre activité
3. Mettez à jour les risques de chaîne d'approvisionnement
4. Personnalisez les seuils et KPI sectoriels

### Ajout de skills personnalisés

Créez un fichier `skills/mon-skill/SKILL.md` et référencez-le dans `.claude-plugin/plugin.json`.

## Standards couverts

- **ESRS 1** : Exigences générales (principes, double matérialité, qualité)
- **ESRS 2** : Informations générales (gouvernance, stratégie, IRO, métriques)
- **ESRS E1-E5** : Environnement (climat, pollution, eau, biodiversité, économie circulaire)
- **ESRS S1-S4** : Social (effectifs, chaîne de valeur, communautés, consommateurs)
- **ESRS G1** : Gouvernance (conduite des affaires)
- **CS3D/CSDDD** : Directive sur le devoir de vigilance
- **Taxonomie UE** : Règlement 2020/852, actes délégués climat et environnement

## Avertissement

Ce plugin est un outil d'assistance. Il ne se substitue pas à l'avis d'un expert en reporting de durabilité ou d'un commissaire aux comptes. Toutes les analyses produites doivent être revues par des professionnels qualifiés avant utilisation dans un rapport officiel.

## Licence

MIT
