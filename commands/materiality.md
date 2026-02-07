# /esrs-csrd:materiality

Evaluation de double matérialité selon ESRS 1 §§25-62 et guide d'implémentation EFRAG IG-1.

## Utilisation

```
/esrs-csrd:materiality
```

## Processus

### 1. Collecte du contexte

Demander :
- Le secteur d'activité et code NACE
- La description du modèle économique et de la chaîne de valeur
- La liste des parties prenantes clés
- Les documents existants (rapport RSE précédent, analyse de risques, DPEF)
- Si le playbook sectoriel est disponible (`esrs-playbook.local.md`)

### 2. Identification des IRO (Impacts, Risques, Opportunités)

Selon ESRS 1 §§25-35, pour chaque enjeu de durabilité :

#### Matérialité d'impact (ESRS 1 §§43-44)

Evaluer les impacts de l'entreprise sur les personnes et l'environnement :
- **Impacts réels** : se produisent actuellement
  - Gravité = f(ampleur, portée, caractère irrémédiable)
- **Impacts potentiels** : pourraient se produire
  - Gravité = f(ampleur, portée, caractère irrémédiable) x probabilité

Echelle de scoring (1-5) :
| Score | Ampleur | Portée | Irrémédiabilité | Probabilité |
|-------|---------|--------|-----------------|-------------|
| 1 | Négligeable | Individuel | Facilement réversible | Très improbable |
| 2 | Mineur | Local | Réversible à court terme | Improbable |
| 3 | Significatif | Régional | Réversible à moyen terme | Possible |
| 4 | Grave | National/sectoriel | Difficilement réversible | Probable |
| 5 | Catastrophique | Global/systémique | Irréversible | Quasi-certain |

**Score d'impact** = Ampleur x Portée x Irrémédiabilité (x Probabilité si potentiel)

#### Matérialité financière (ESRS 1 §§45-51)

Evaluer les risques et opportunités financiers liés à la durabilité :
- **Risques** : événements ou conditions pouvant affecter négativement les flux de trésorerie, l'accès au financement, le coût du capital
- **Opportunités** : avantages financiers potentiels liés à la durabilité

Echelle de scoring (1-5) :
| Score | Magnitude financière | Probabilité |
|-------|---------------------|-------------|
| 1 | < 0.5% du CA | Très improbable (<5%) |
| 2 | 0.5-2% du CA | Improbable (5-20%) |
| 3 | 2-5% du CA | Possible (20-50%) |
| 4 | 5-15% du CA | Probable (50-80%) |
| 5 | > 15% du CA | Quasi-certain (>80%) |

**Score financier** = Magnitude x Probabilité

### 3. Matrice de double matérialité

Construire la matrice avec :
- **Axe X** : Score de matérialité financière (1-25)
- **Axe Y** : Score de matérialité d'impact (1-125 pour impacts réels, 1-625 pour potentiels)
- **Seuils** : définir les seuils de matérialité (proposer des seuils par défaut, ajustables)

Classification :
- **Matériel sur les deux dimensions** : standard ESRS à reporter obligatoirement
- **Matériel sur une seule dimension** : standard ESRS à reporter (la double matérialité est une union, pas une intersection - ESRS 1 §38)
- **Non matériel** : exempté de reporting, mais justification requise (ESRS 1 §35)

### 4. Consultation des parties prenantes

Rappeler l'exigence ESRS 1 §§22-24 :
- Le processus de matérialité doit intégrer les perspectives des parties prenantes affectées
- Engagement direct ou indirect (études, données sectorielles, experts)
- Documentation du processus d'engagement

### 5. Validation et documentation

Produire :
1. **Matrice de double matérialité** : représentation visuelle (texte) des résultats
2. **Liste des enjeux matériels** : par standard ESRS, avec justification
3. **Liste des enjeux non matériels** : avec justification de l'exclusion (ESRS 1 §35)
4. **Documentation du processus** : méthodologie, parties prenantes consultées, seuils appliqués
5. **Mapping vers les standards ESRS** : quels standards et DR sont à reporter

## Références ESRS

- ESRS 1 §§25-62 : Double matérialité
- ESRS 1 §§38-40 : Matérialité d'impact
- ESRS 1 §§43-44 : Critères de gravité des impacts
- ESRS 1 §§45-51 : Matérialité financière
- ESRS 2 IRO-1 : Description du processus d'identification des IRO
- ESRS 2 IRO-2 : Exigences de divulgation sur les IRO identifiés
- EFRAG IG-1 : Guide d'implémentation sur l'évaluation de matérialité
- EFRAG IG-2 : Guide sur la chaîne de valeur

## Format de sortie

Tableau récapitulatif par enjeu de durabilité avec :
- Enjeu, standard ESRS associé, score d'impact, score financier, matériel (Oui/Non), justification

Matrice visuelle en ASCII/texte avec positionnement des enjeux.

Recommandation sur les standards à inclure/exclure du premier reporting.
