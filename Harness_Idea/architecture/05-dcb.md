# 5. DCB (Dynamic Consistency Boundary)

## Définition

Le **DCB** est une variante de l'event sourcing **sans agrégat**, proposée en 2024 par Sara Pellegrini et Milan Savic.

- En event sourcing classique, on choisit dès la conception des **agrégats**, et chaque agrégat a son flux d'événements. La cohérence est garantie par flux.
- En DCB, chaque événement porte un ou plusieurs **tags** (`customer:42`, `invoice:7`). Une commande définit **au moment où elle s'exécute** quels événements la concernent, par une requête sur les tags et les types. Cette requête *est* sa frontière de cohérence.

## Le cycle d'une commande

1. **Lire** les faits qui correspondent à sa requête (par tags et types), et noter la dernière position lue.
2. **Décider** : le decider rend `ok` avec de nouveaux faits, ou une erreur métier.
3. **Ajouter** les nouveaux faits avec une **condition d'ajout** : la même requête et la position lue. Si un fait correspondant a été ajouté entre-temps, l'ajout est refusé (conflit de concurrence) et la commande est rejouée ou refusée.

## Le cycle d'une lecture

Une lecture **plie** les faits en une projection (ici, des rangées SQL), puis les assemble en vue. C'est le trio `.projection` / `.sql` / `.view` du slice.

## Pourquoi sans agrégat

- La frontière s'adapte à **chaque commande** : une règle qui touche un client et une facture lit les faits des deux, sans inventer un agrégat artificiel.
- Un même fait peut appartenir à **plusieurs frontières** à la fois (il a plusieurs tags).
- On évite les grands agrégats qui deviennent des goulets d'étranglement.

## Dans le dépôt

- Le runtime DCB est partagé : `backend/src/shared/persistence/dcb`.
- Chaque contexte a son store de faits.

## Pour aller plus loin

- [Page DCB d'Axoniq](https://www.axoniq.io/concepts/dynamic-consistency-boundary)
- [DCB dans la bibliothèque Python `eventsourcing`](https://eventsourcing.readthedocs.io/en/stable/topics/dcb.html)
