# Architecture du code produit par la factory

Les principes d'architecture qui vont avec la [factory software](../factory/software-factory.md). Ils viennent de la même source ([lien](https://claude.ai/artifact/LYd9njcUY1s5opGbHZzmCW)) et sont décrits ici de façon générique. Les exemples (`billing`, `suspendCustomerAccount`…) sont inventés.

## En une phrase

Un **monolithe modulaire** découpé en **bounded contexts** (DDD stratégique), où chaque fonctionnalité est un **vertical slice** écrit en **DCB** (event sourcing sans agrégat), à partir d'un **contrat figé d'abord**, et où des **checks bloquants** décident quand c'est fini.

## Les sous-points

| # | Principe | En bref |
|---|---|---|
| 1 | [DDD stratégique](01-ddd-strategique.md) | Découper le métier en sous-domaines core, supporting et generic, chacun avec son vocabulaire. Pas de DDD tactique. |
| 2 | [Bounded context](02-bounded-context.md) | Une donnée appartient au contexte dont les acteurs la font évoluer ; les autres la référencent. |
| 3 | [Vertical slice](03-vertical-slice.md) | Une fonctionnalité = un dossier `{verbe}{Objet}` qui porte tout. Un slice n'importe jamais un autre slice. |
| 4 | [Anatomie d'un slice](04-anatomie-dun-slice.md) | Une commande (decider, lookups, acl) ou une lecture (projection, sql, view), plus son front et ses tests. |
| 5 | [DCB](05-dcb.md) | Les faits sont tagués ; une commande lit les faits qui la concernent, décide, ajoute des faits. |
| 6 | [Contrat d'abord](06-contrat-dabord.md) | Signature, erreurs et scénarios écrits et commités avant le code ; back et front l'implémentent. |
| 7 | [Frontières entre contextes](07-frontieres-entre-contextes.md) | Une `PublicApi` côté appelé, une ACL côté appelant, rien d'autre. Pas de bus d'événements. |
| 8 | [Indépendance technique](08-independance-technique.md) | Ni clean archi en couches, ni entités : un decider pur, des ports, des types brandés. |
| 9 | [Règles, ADR et checks](09-regles-adr-checks.md) | Les règles par artefact, leur pourquoi dans des ADR, et la fin décidée par des checks. |

## Ce que ce n'est pas

- **Pas de clean architecture en couches** : le code n'est pas rangé en `domain/`, `application/`, `infrastructure/`.
- **Pas de DDD tactique** : ni entités, ni agrégats, ni classes value object.
- **Pas de microservices** : un seul déployable, découpé en modules qui ne se parlent que par des API publiques.

## Pourquoi c'est adapté à une factory d'agents

*Analyse, pas tirée de la source.*

- **Une unité de travail bornée.** Un slice tient dans un dossier et ne dépend pas des autres slices : un agent peut le produire sans charger tout le code dans son contexte.
- **Une spec exécutable.** Le contrat et ses scénarios donnent à la fois l'énoncé pour l'agent qui écrit et les tests pour la garde qui vérifie.
- **Des emplacements prévisibles.** L'arbre `{étage}/{contexte}/{slice}` et les suffixes de fichiers (`.decider`, `.acl`, `.view`…) disent où chaque chose doit aller : moins de choix à laisser au modèle, plus de choses vérifiables par un script.
- **Une logique testable sans infrastructure.** Le decider est du code pur : les tests unitaires tournent vite, ce qui rend les boucles red/green courtes.
- **Des frontières contrôlables.** « Un slice n'importe pas un autre slice » et « on ne traverse un contexte que par sa `PublicApi` » se vérifient avec une règle d'import, donc avec une garde.
