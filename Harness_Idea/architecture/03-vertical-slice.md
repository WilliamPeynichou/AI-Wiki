# 3. Vertical slice

## Définition

Un **vertical slice** est une fonctionnalité rangée **verticalement** : tout ce qu'elle demande (décision, lecture, ports, tests, écran) est dans un seul dossier. C'est l'inverse d'un rangement **horizontal** par couche technique, où une fonctionnalité est éparpillée entre `controllers/`, `services/`, `repositories/`…

## Règles

- **Un slice = un cas d'usage**, nommé `{verbe}{Objet}` : `suspendCustomerAccount`, `registerOrder`, `loadViewForInvoice`.
- **Un slice n'importe jamais un autre slice.** Ce qui est commun (comme le runtime de persistance) vit dans `shared/`, et ce qui vient d'un autre contexte passe par sa `PublicApi`.
- **Un slice est soit une commande, soit une lecture** (voir [4. Anatomie](04-anatomie-dun-slice.md)).
- **Le même slice existe côté back et côté front**, au même chemin.

## Pourquoi

- On change une fonctionnalité en touchant **un seul dossier**.
- Ajouter une fonctionnalité **n'abîme pas** les autres : rien ne dépend d'un slice.
- Un slice se **supprime** proprement : on retire son dossier.
