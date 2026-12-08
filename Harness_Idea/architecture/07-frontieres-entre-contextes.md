# 7. Frontières entre contextes

## La règle

Entre deux contextes : **une `PublicApi`, une ACL, rien d'autre.**

| Côté | Élément | Rôle |
|---|---|---|
| Contexte appelé | `{slice}.publicApi.ts` | Expose **une méthode**, typée par un contrat. C'est la seule chose qu'un autre contexte a le droit d'importer. |
| Contexte appelant | `.acl.ts` | Traduit la réponse dans le vocabulaire du slice appelant, et transforme une **panne du voisin** en refus déclaré (`…_UNAVAILABLE`). |

## Pas de bus d'événements

Pour **réagir à un fait** d'un autre contexte, on n'utilise pas de bus. On déclare un **port-verbe** au contrat, dont l'adaptateur appelle la `PublicApi` du voisin.

## Le prix assumé

- Les appels entre contextes sont **synchrones**.
- Des contextes s'appellent **dans les deux sens**, ce qui crée des dépendances circulaires entre modules (gérées par exemple avec `forwardRef` dans NestJS).

C'est le prix d'un monolithe modulaire simple : pas d'infrastructure de messagerie, pas de cohérence à terme à gérer.

## Comment le vérifier

Compter ce que visent les imports d'un contexte vers un autre. Dans un code sain, la quasi-totalité vise des `PublicApi`, le reste étant du transverse (authentification, modules). Ce comptage peut devenir une **garde** : un import vers l'intérieur d'un autre contexte fait échouer le check.
