---
name: slice-factory
description: À utiliser pour concevoir ou implémenter une fonctionnalité dans un monolithe modulaire en bounded contexts, vertical slices et DCB : contrat d'abord, red/green, vérification indépendante, rapport de preuve.
---

# Slice factory

Ce skill sert à produire une fonctionnalité de bout en bout (back, front, tests) dans un code organisé en **bounded contexts**, **vertical slices** et **DCB**, en suivant une chaîne où **ce n'est jamais l'agent qui décide que c'est fini** : ce sont les checks.

Il s'applique quand :
- on implémente une user story ou une fonctionnalité dans un projet qui suit cette architecture ;
- on corrige un bug dans un tel projet ;
- on démarre un projet et qu'on veut cette architecture.

Si le projet a ses propres règles (`regles/`, `docs/adr/`, `docs/bounded-contexts.md`, lexiques), **elles priment** sur ce skill : les lire avant d'écrire.

## 1. L'architecture à respecter

### Ce que ce n'est pas
- Pas de clean architecture en couches (`domain/`, `application/`, `infrastructure/`).
- Pas de DDD tactique : ni entités, ni agrégats, ni classes value object.
- Pas de microservices : un seul déployable, des modules qui ne se parlent que par des API publiques.

### Les contextes (DDD stratégique)
- Le métier est découpé en sous-domaines rangés par étage : **core** (la valeur métier), **supporting** (nécessaire, pas différenciant), **generic** (on ne réinvente rien).
- Chaque contexte répond à **une question métier** et a son lexique.
- **Une donnée appartient au contexte dont les acteurs la font évoluer.** Les autres la référencent par son code, sans la dupliquer.
- Un nouveau slice va dans le contexte qui répond à sa question métier. En cas de doute, relire la carte des contextes, et demander à l'humain si elle ne tranche pas.
- Même arbre côté back et front : `backend/src/{étage}/{contexte}/{slice}/` et `frontend/src/{étage}/{contexte}/{slice}/`.

### Les slices
- **Un slice = un cas d'usage**, nommé `{verbe}{Objet}` (`suspendCustomerAccount`).
- **Un slice n'importe jamais un autre slice.** Le commun vit dans `shared/`, ce qui vient d'un autre contexte passe par sa `PublicApi`.
- Un slice est **soit une commande, soit une lecture**.

**Commande** (on change quelque chose) :

| Fichier | Rôle |
|---|---|
| `.decider.ts` | Code **pur** : reçoit les faits et les données utiles, rend `ok` avec les faits à ajouter, ou une erreur métier déclarée au contrat. |
| `.lookups.ts` | Branche chaque port du decider sur la `PublicApi` d'un voisin. |
| `.acl.ts` | Traduit la réponse du voisin dans la forme du slice ; une panne du voisin devient un refus déclaré (`…_UNAVAILABLE`). |
| `loadViewFor{Commande}/` | La lecture qui ne sert que l'écran de cette commande. |

Un effet externe (ERP, e-mail) passe par un **port-verbe** déclaré au contrat.

**Lecture** (on affiche) :

| Fichier | Rôle |
|---|---|
| `.projection.ts` | Les valeurs des faits gardées, en rangées. |
| `.sql.ts` | Le **seul** endroit où vit le SQL de la lecture. |
| `.view.ts` | Assemble les rangées en vue pour l'écran. |

**Front** : `.component.tsx`, `use….useCase.ts`, `.repository.ts` (port), `.fetchRepository.ts` (HTTP), `.inMemoryRepository.ts` (tests).

**Tests** : une couche par dossier (`unit`, `acl`, `integration-lite`, `integration`, `http`, `e2e`), toutes jouées depuis les scénarios du contrat.

### DCB (event sourcing sans agrégat)
- Chaque fait porte un ou plusieurs **tags** (`customer:42`).
- Une commande : **lit** les faits qui correspondent à sa requête (tags et types) en notant la dernière position, **décide**, puis **ajoute** ses faits avec une **condition d'ajout** (même requête, même position). Si un fait correspondant est arrivé entre-temps, l'ajout est refusé.
- Une lecture **plie** les faits en projection.
- Utiliser le runtime DCB partagé du projet, ne jamais en écrire un second.

### Frontières entre contextes
- Entre deux contextes : **une `PublicApi`** (une méthode, typée par un contrat) côté appelé, **une ACL** côté appelant, rien d'autre.
- Pas de bus d'événements : réagir au fait d'un voisin = un port-verbe dont l'adaptateur appelle sa `PublicApi`.
- Les appels sont synchrones ; les dépendances circulaires entre modules sont un prix accepté.

### Indépendance technique
- Un decider n'importe **ni le framework, ni le driver de base, ni la persistance**.
- Tout appel sortant passe par un **port**.
- Un invariant est porté par un **type brandé**, pas par une classe :

```ts
type CustomerCode = string & { readonly __brand: "CustomerCode" };
const customerCode = (raw: string): CustomerCode => {
  if (!/^[A-Z0-9]{8}$/.test(raw)) throw new Error("INVALID_CUSTOMER_CODE");
  return raw as CustomerCode;
};
```

## 2. La chaîne de travail

```
define ──► implement ──► push
fix-bug ──► push   (ou retour à define si le bug révèle un manque de spec)
```

Ne jamais pousser (`git push`) sans demande explicite de l'humain.

### define : écrire le contrat
1. Raffiner le besoin avec l'humain jusqu'à lever les ambiguïtés. Ne pas inventer de règle métier.
2. Choisir le contexte et nommer le ou les slices.
3. Écrire le contrat dans le paquet partagé (`packages/feature-shared-contract/src/{contexte}/{slice}/`) :
   - `.contract` : entrées, sorties, erreurs métier, ports-verbes ;
   - `.scenarios` : cas *given / when / then*, nominaux et d'erreur.
4. Le contrat doit être **autoportant** (lisible sans le code) et **compiler**. Commit.

### implement : le graphe d'étapes
Chaque étape laisse un fichier dans `.harness/runs/<id>/` (ou un équivalent du projet) et ne passe à la suivante que si sa garde est verte.

| Étape | Ce qu'il faut faire | Garde |
|---|---|---|
| **plan** | Écrire ce qui devra **se voir à l'écran** une fois livré, en mots d'utilisateur, chaque point rattaché au contrat. Le quoi seulement : ni route, ni sélecteur. | Plan écrit, chaque point relié au contrat |
| **red** | Écrire les tests de chaque slice (toutes les couches utiles + l'étape du parcours navigateur). Ils doivent être **rouges pour la bonne raison** : le code de prod manque, pas un test cassé. Commit RED. | Tests rouges, échecs dus au code absent (`red.md`) |
| **green** | Écrire le code de prod que le contrat déclare, **et rien d'autre**, back puis front. Un cas imprévu = un **avenant** au contrat, commité à part. Un point du plan intenable = amendé avec son motif. | `check:green` vert (`green.md`) |
| **fonctionnel** | Vérifier l'app **comme un utilisateur**, idéalement par un agent qui n'a pas écrit le code (sous-agent si disponible, sinon une passe séparée qui repart du plan sans relire le code) : chaque point du plan, plus un parcours de non-régression (requêtes sans erreur, console vide, donnée en base). **Ne rien corriger ici** : un point non vu renvoie à green. | Tous les points vus (`parcours.md`) |
| **iso proto** | S'il existe une maquette, comparer l'écran livré écran par écran. Ne bloque pas. | Rapport écrit |
| **livrer** | **Une seule passe** de correction des écarts visuels, relancer toutes les suites, commit GREEN. Le code de prod n'est commité qu'ici. | Toutes les suites vertes (`livrer.md`) |
| **preuve** | Écrire le rapport de fin (format ci-dessous). | `Verdict : LIVRÉ` |
| **fusion** | Si un avenant a changé le contrat, montrer l'avant/après et **attendre la validation de l'humain**. Fusion en local seulement. | Validation humaine si avenant |

### fix-bug
1. Lever les ambiguïtés avec l'humain.
2. Écrire d'abord un **test rouge qui prouve le bug**.
3. Corriger **à la source**, pas le symptôme.
4. Commit, puis rapport de preuve.

### Sorties de côté
- **Arbitrage** : une ambiguïté métier, une contradiction entre contrat et plan, ou une garde qui refuse plusieurs fois pour la même raison. S'arrêter, écrire le blocage, rendre la main à l'humain.
- **Réparation** : si c'est l'outillage (script de check, config, harness) qui est en faute et pas le code, le dire explicitement. Ne jamais contourner une garde.

## 3. Le rapport de preuve

```markdown
# Preuve — <US ou bug>

Verdict : LIVRÉ | ARRÊTÉ (motif : …)

## Commits
- <sha> RED …
- <sha> GREEN …

## Avenants au contrat
- … (ou « aucun »)

## Plan
- [x] <point du plan> — vu dans le navigateur
- [ ] <point amendé> — motif

## Suites
unit … · acl … · integration … · e2e … · parcours …

## Écarts et bypass
- … (ou « aucun »)

## Reste non commité
- … (ou « rien »)

## Prochaine action
<ex. « /push en session neuve » ou « define : préciser la règle X »>
```

## 4. Interdits

- Déclarer « c'est fini » sans checks verts.
- Écrire du code de prod avant le commit RED.
- Écrire dans le green du code que le contrat ne déclare pas.
- Modifier un contrat sans avenant visible.
- Importer un slice depuis un autre slice, ou l'intérieur d'un autre contexte.
- Mettre du SQL hors de `.sql.ts`, ou importer framework, driver ou persistance dans un decider.
- Ajouter un bus d'événements, des entités, des agrégats ou des couches techniques.
- Changer une convention sans écrire d'abord une ADR (`docs/adr/`). Une décision métier va dans le contrat ou le lexique, pas dans une ADR.
- Corriger pendant l'étape fonctionnelle.
- Pousser sans demande de l'humain.
