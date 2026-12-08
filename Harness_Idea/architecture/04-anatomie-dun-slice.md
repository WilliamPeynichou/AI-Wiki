# 4. Anatomie d'un slice

Exemple inventé : `core/billing/suspendCustomerAccount`.

## Un slice commande (on change quelque chose)

| Fichier | Rôle |
|---|---|
| `.decider.ts` | Les étapes de la décision. Code **pur** : il reçoit les faits et les données utiles, et rend `ok` (avec les faits à ajouter) ou une **erreur métier** déclarée au contrat. |
| `.lookups.ts` | Branche chaque **port** du decider sur la `PublicApi` d'un contexte voisin. |
| `.acl.ts` | *Anti-corruption layer* : traduit la réponse du voisin dans la forme et le vocabulaire du slice. |
| `loadViewFor{Commande}/` | La lecture dont l'écran de la commande a besoin, rangée dans le dossier de la commande. |

Les faits produits sont ajoutés au store du contexte. Un effet externe (ERP, e-mail…) passe par un **port-verbe** déclaré au contrat (`notifyCustomer`, `sendToErp`).

## Un slice lecture (on affiche)

| Fichier | Rôle |
|---|---|
| `.projection.ts` | Quelles valeurs des faits on garde, et sous forme de quelles rangées. |
| `.sql.ts` | **Le seul endroit** où vit le SQL de cette lecture. |
| `.view.ts` | Assemble les rangées en une vue prête pour l'écran. |

Une lecture qui ne sert qu'une commande s'appelle `loadViewFor{Commande}` et vit dans le dossier de cette commande.

## Côté front

| Fichier | Rôle |
|---|---|
| `.component.tsx` | L'écran. |
| `use….useCase.ts` | La logique de l'écran (un hook). |
| `.repository.ts` | Le **port** : ce dont l'écran a besoin, sans dire comment. |
| `.fetchRepository.ts` | L'adaptateur HTTP réel. |
| `.inMemoryRepository.ts` | L'adaptateur en mémoire, pour les tests. |

## Les tests

Une couche de test **par dossier**, toutes jouées depuis les scénarios du contrat. La source ne donne que les noms des couches ; leur rôle ci-dessous est déduit de ces noms.

| Couche | Ce qu'elle vérifie |
|---|---|
| `unit` | Le decider seul, sans infrastructure. |
| `acl` | La traduction des réponses des voisins. |
| `integration-lite` | Le slice avec une infrastructure allégée. |
| `integration` | Le slice avec la vraie base. |
| `http` | L'endpoint de bout en bout côté back. |
| `e2e` | Le parcours complet, back et front. |
