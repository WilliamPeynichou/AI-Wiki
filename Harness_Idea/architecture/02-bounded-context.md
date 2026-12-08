# 2. Bounded context

## Définition

Un **bounded context** (contexte borné) est la frontière à l'intérieur de laquelle un modèle et son vocabulaire sont cohérents. Dans ce monolithe, c'est un dossier et un module (par exemple un module NestJS) par contexte.

## Règles

- **Une donnée appartient au contexte dont les acteurs la font évoluer.** Les autres contextes la **référencent par son code** (un identifiant), sans la dupliquer.
- **Un nouveau slice va dans le contexte qui répond à sa question métier.** En cas de doute, on relit la carte des contextes.
- **On ne traverse un contexte que par sa `PublicApi`** (voir [7. Frontières](07-frontieres-entre-contextes.md)).

## Même arbre côté back et côté front

```
backend/src/{étage}/{contexte}/{slice}/
frontend/src/{étage}/{contexte}/{slice}/
```

Retrouver une fonctionnalité dans le back ou dans le front, c'est suivre le même chemin.

## Monolithe modulaire

Les contextes vivent dans **un seul déployable**. On a les frontières des microservices (modules isolés, API publiques) sans leur coût (réseau, déploiements séparés, cohérence distribuée). Le prix à payer est expliqué dans [7. Frontières](07-frontieres-entre-contextes.md).
