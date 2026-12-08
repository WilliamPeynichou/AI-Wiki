# 8. Indépendance technique

## L'idée gardée de la clean architecture

« Le métier ne dépend pas de la technique. » On garde cette idée, mais **sans le rangement en couches** (`domain/`, `application/`, `infrastructure/`).

## Comment on la garde

- **Un decider est du code pur** : il n'importe ni le framework (NestJS), ni le driver de base (`pg`), ni la persistance.
- **Tout appel sortant passe par un port** : une interface déclarée par le slice, branchée par `.lookups.ts` (back) ou par un `repository` (front).
- **Le SQL est confiné** au fichier `.sql.ts` de chaque lecture.

## Pas d'entités ni de value objects

Il n'y a pas de classes métier. Un **invariant** (« un montant est positif », « un code client fait 8 caractères ») est porté par un **type brandé** :

```ts
type CustomerCode = string & { readonly __brand: "CustomerCode" };

function customerCode(raw: string): CustomerCode {
  if (!/^[A-Z0-9]{8}$/.test(raw)) throw new Error("INVALID_CUSTOMER_CODE");
  return raw as CustomerCode;
}
```

Une fois créé, un `CustomerCode` est forcément valide, et le compilateur refuse qu'on passe une `string` quelconque à sa place.

## Pourquoi

- Le decider se **teste sans infrastructure**, donc vite.
- On peut **changer de technique** (base, framework, fournisseur externe) en ne touchant que les adaptateurs.
- Moins de cérémonie qu'avec des entités et des couches : une fonction et des types suffisent.
