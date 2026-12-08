# Factory software (v0, la factory actuelle)

Ce qu'elle produit : une fonctionnalité livrée (back + front + tests), à partir d'une user story. L'architecture du code produit est décrite dans [`../architecture/`](../architecture/README.md).

Source : la page d'onboarding d'une équipe qui travaille avec cette factory ([lien](https://claude.ai/artifact/LYd9njcUY1s5opGbHZzmCW)). Cette note la décrit de façon générique, sans le métier du projet.

## Le principe

- **Contrat d'abord.** Avant toute ligne de code, la demande est figée dans un contrat : signature, erreurs possibles, scénarios *given / when / then*. Le back et le front implémentent ce contrat.
- **Ce n'est jamais l'agent qui dit « c'est fini ».** Chaque étape est franchie par une garde : un script de vérification, un commit jugé par un hook, ou un verdict écrit au format fixe.
- **Celui qui vérifie n'est pas celui qui a écrit.** Les étapes de contrôle sont confiées à des agents qui n'ont pas vu le code.
- **Chaque étape laisse un fichier.** Le run garde une trace lisible de tout ce qui s'est passé.

## La boucle humaine

```
define ──► implement ──► push
              ▲
fix-bug ──────┴──► push   (ou retour à define si le bug révèle un manque de spec)
```

| Commande | Quand | Ce qu'elle fait |
|---|---|---|
| define | une demande arrive | Raffine le besoin avec l'humain et écrit le contrat, jusqu'au commit. |
| implement | le contrat est commité | Déroule le graphe ci-dessous. |
| fix-bug | un ticket de bug | Lève les ambiguïtés avec l'humain, écrit d'abord un test rouge qui prouve le bug, corrige à la source. |
| push | implement ou fix terminé | Commite par périmètre, intègre `main`, pousse et attend la CI verte. |

Implement et fix-bug sont aussi testés à la main dans le navigateur.

## Le graphe d'implement

Rôles : **H** humain, **A** agent d'exécution (Sonnet), **S** script déterministe.

| # | Étape | Rôle | Ce qu'elle fait | Ce qu'elle laisse |
|---|---|---|---|---|
| 1 | entrée | H | Lance le run sur une demande dont le contrat est commité. | |
| 2 | contrat | A | Non détaillée dans la source. D'après l'étape suivante, elle s'assure au moins que le contrat compile. | |
| 3 | plan | A | Écrit ce qui devra **se voir à l'écran** une fois la demande livrée, en mots d'utilisateur, chaque point rattaché au contrat. Le quoi seulement, aucun détail technique. | le plan |
| 4 | red | A | Écrit tous les tests (unitaires, intégration, e2e, UI, étape du parcours navigateur). Ils doivent être **rouges pour la bonne raison** : le code manque, pas un test cassé. Commit RED. | `red.md` |
| 5 | green | A | Écrit le code de prod que le contrat déclare, et rien d'autre, jusqu'au check vert. Un cas imprévu donne un **avenant** au contrat ; un point du plan intenable est amendé avec son motif. | `green.md` |
| 6 | accès | S | Ouvre un navigateur headless connecté pour chaque compte de test. | les sessions |
| 7 | fonctionnel | A | Un agent **qui n'a pas écrit le code** utilise l'app : vérifie chaque point du plan et joue le parcours de non-régression (aucune requête en erreur, console vide, donnée bien en base). Il ne corrige rien : un point non vu renvoie à green. | `parcours.md` |
| 8 | iso proto | A | Un reviewer visuel, **sans accès au code**, compare l'écran livré au prototype. Ne bloque jamais. | rapport iso-proto |
| 9 | livrer | A | **Une seule passe** de correction des écarts visuels, relance toutes les suites, commit GREEN. Le code de prod n'est commité qu'ici. | `livrer.md` |
| 10 | preuve | A | Rapport de fin au format fixe : verdict `LIVRÉ` ou `ARRÊTÉ` avec motif, commits, écarts, prochaine action. La garde exige `LIVRÉ`. | `preuve.md` |
| 11 | fusion | S | Si un avenant a changé le contrat, montre l'avant/après et attend la validation humaine. Fusionne la branche dans `main` en local (le push reste humain). | |
| 12 | ticket fait | S | Passe le ticket à « fait ». | |

## L'exécution

- Chaque run tourne en **session neuve**, dans un **worktree** propre à la demande.
- La trace du run vit dans `.harness/runs/<id>/`.
- Deux sorties de côté :
  - **arbitrage** : rend la main à l'humain quand l'agent bute sur une ambiguïté ;
  - **réparation** : un modèle plus fort (Opus) corrige le harness lui-même quand c'est lui qui est en faute.

## Ce qu'on réutilisera dans les autres factories

- La fin décidée par des vérifications, jamais par l'agent.
- La séparation entre l'agent qui écrit et l'agent qui vérifie.
- Un contrat figé avant de produire, et des avenants explicites et validés.
- Un fichier laissé par étape, et un rapport de preuve au format fixe.
- L'isolation de chaque instance (session neuve, worktree, trace).

## Ce qui est propre au software

- Le cycle red / green (tests avant le code).
- Le parcours navigateur et la comparaison au prototype.
- La fusion git et le ticket.
