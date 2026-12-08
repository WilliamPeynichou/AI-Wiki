# 6. Contrat d'abord

## Définition

Avant d'écrire le code d'un slice, on écrit et on **commite son contrat**. Le back et le front implémentent ce contrat, et les tests en sortent.

## Ce que contient un contrat

Rangé dans un paquet partagé : `packages/feature-shared-contract/src/{contexte}/{slice}/`.

| Fichier | Contenu |
|---|---|
| `.contract.json` / `.contract.ts` | La **signature** figée : entrées, sorties, erreurs métier possibles, ports-verbes (effets externes). |
| `.scenarios.json` / `.scenarios.ts` | Les **scénarios** *given / when / then* : étant donné ces faits, quand on lance cette commande, alors on obtient ce résultat ou cette erreur. |

## Règles

- **Le contrat est autoportant** : il se comprend sans lire le code.
- **Le contrat doit compiler** avant qu'on écrive le moindre test.
- **Un cas imprévu donne un avenant**, commité à part et visible. Si un avenant change le contrat, un humain valide l'avant/après avant la fusion.
- **Toutes les couches de tests jouent les mêmes scénarios.**

## Pourquoi

- Le back et le front peuvent avancer **en parallèle** sur la même signature.
- Le contrat est la **spec que l'agent reçoit** et la **référence que la garde vérifie**.
- Les écarts entre ce qui était prévu et ce qui a été fait sont **explicites** (avenants), au lieu d'être noyés dans le code.
