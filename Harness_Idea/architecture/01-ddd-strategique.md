# 1. DDD stratégique

## Définition

Le *Domain-Driven Design* a deux faces :

- le **DDD stratégique** découpe le métier en sous-domaines et fixe leurs frontières et leur vocabulaire ;
- le **DDD tactique** fournit des briques de code (entités, agrégats, value objects, repositories).

Ici, on applique **seulement le stratégique**.

## Les trois étages de sous-domaines

| Étage | Définition | Exemples (inventés) |
|---|---|---|
| **Core** | Là où est la valeur métier, ce qui différencie l'entreprise. On y met le plus de soin. | `catalog`, `pricing`, `billing` |
| **Supporting** | Nécessaire au core, mais pas différenciant. | `customerRelationshipManagement`, `shipping` |
| **Generic** | Problème que tout le monde a. On ne réinvente rien. | `identityAndAccessManagement`, `notifications` |

Chaque sous-domaine répond à **une question métier** (« Combien ça coûte ? », « Qui est le client ? »). C'est cette question qui décide où va une nouvelle fonctionnalité.

## Le langage ubiquitaire

Chaque contexte a son propre vocabulaire, écrit dans un lexique (`docs/lexique-{contexte}.md`). Le même mot peut avoir deux sens dans deux contextes : c'est normal, et c'est même un signe que la frontière est au bon endroit.

## Dans le dépôt

- `docs/bounded-contexts.md` : la carte des contextes, leur étage et leur question métier.
- `docs/lexique-{contexte}.md` : un lexique par contexte.
- Le code est rangé par étage : `src/{core|supporting|generic}/{contexte}/…`.
