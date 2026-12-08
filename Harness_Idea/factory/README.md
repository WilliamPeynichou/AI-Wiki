# La factory dans le harness

Une **factory** est une chaîne de production pilotée par des agents : une demande entre, traverse un graphe d'étapes, et chaque passage d'une étape à la suivante est décidé par une vérification, pas par l'agent.

## L'idée

- **Le harness ne contient pas une factory unique.** La factory est un objet : le harness en connaît plusieurs, et chacune peut être instanciée plusieurs fois et appelée.
- **Une factory par type de production.** Livrer du software, du web ou de la data visualisation ne demande ni les mêmes étapes, ni les mêmes vérifications.
- **On part de la factory actuelle** (software) : [`software-factory.md`](software-factory.md). L'architecture du code qu'elle produit est décrite dans [`../architecture/`](../architecture/README.md). Les autres factories viendront ensuite.

## Esquisse : définition, instance, harness

*Brouillon à discuter.*

| Notion | Ce que c'est | Exemple |
|---|---|---|
| **Définition de factory** | Le modèle : domaine, graphe d'étapes, garde de chaque étape, rôle qui la joue (humain, agent, script), fichier qu'elle laisse, sorties de côté (arbitrage, réparation). | `software`, plus tard `web`, `dataviz` |
| **Instance** | Un run de la factory sur une demande : sa session, son worktree, sa trace (`.harness/runs/<id>/`), son verdict. | « implémenter l'US 42 » |
| **Harness** | Le registre des factories : il choisit celle qui correspond à la demande, lance une ou plusieurs instances (en parallèle si les demandes sont indépendantes) et récupère leurs verdicts. | deux US en parallèle, chacune dans son worktree |

```ts
// Esquisse, pas une API figée
interface FactoryDefinition {
  id: string;                       // "software", "web", "dataviz"
  start: StepId;
  steps: Record<StepId, Step>;      // instructions, rôle, garde, étape suivante
  guards: Record<GuardId, Guard>;   // vérifications déterministes
  sideExits: { arbitration: Role; repair: Role };
}

interface Harness {
  register(def: FactoryDefinition): void;
  pick(request: Request): FactoryDefinition;            // quelle factory pour cette demande
  spawn(def: FactoryDefinition, input: Request): Run;   // une instance = un run isolé
}
```

## Lien avec Claake Code

Le moteur de run de Claake Code (`crates/claakecode-app/src/run_engine.rs`) a déjà la forme d'une factory :

- `Graph` (étapes + gardes) = une **définition** de factory ;
- `Run` (étape courante, refus, statut) = une **instance** ;
- `Verdict::Escalate` après trop de refus = la sortie **arbitrage** ;
- `Step.profile` peut porter le **rôle** ou le modèle de l'étape.

Ce qui manque pour aller vers plusieurs factories :

- un registre de graphes nommés et le choix de la factory selon la demande ;
- plusieurs runs en parallèle (aujourd'hui, un run par conversation) ;
- des gardes plus riches que fichier, commit et commande, par exemple « un agent qui n'a pas écrit le code a validé l'écran ».

## Questions à trancher

- Qu'est-ce qui est **commun** à toutes les factories (moteur de gardes, format de trace, rapport de preuve) et qu'est-ce qui leur est **propre** (étapes, vérificateurs) ?
- Comment le harness **choisit** la factory : demande explicite, classification par un modèle, ou les deux ?
- Une factory peut-elle **en appeler une autre** (la factory software qui demande un graphique à la factory dataviz) ?
- Pour **dataviz**, que vérifie l'étape « fonctionnel » : l'exactitude des chiffres par rapport aux données, la lisibilité du graphique, ou les deux ?
