# 9. Règles, ADR et checks

## Les règles par artefact

Chaque type d'artefact (decider, test, migration, repository, module, page front…) a **sa page de règles** dans un catalogue (`regles/`). Les skills qui créent un artefact **chargent sa page de règles** avant d'écrire.

## Les ADR

Une **ADR** (*Architecture Decision Record*) est une courte note qui explique une décision d'architecture : le contexte, la décision, ses conséquences. Elles vivent dans `docs/adr/`.

- **On écrit l'ADR avant de changer une convention.** Une garde (`adr-obligatoire`) refuse le commit qui change une convention sans ADR.
- **Jamais pour une décision métier** : celles-là vont dans le contrat ou le lexique.
- Les règles disent **quoi** faire ; les ADR disent **pourquoi**.

## Les checks décident de la fin

- Ce qui dit « c'est fini » n'est **jamais l'agent** : ce sont les checks (`check:green` pour un slice, `check:all` pour tout) et la garde de commit (un hook git).
- Un check rouge bloque. Un agent ne peut pas déclarer une tâche terminée tant qu'il l'est.

## Pourquoi

- Les conventions sont **écrites** et **chargées au bon moment**, au lieu d'être supposées connues du modèle.
- Changer une convention laisse une **trace** et une justification.
- La qualité ne dépend pas de la bonne foi de l'agent, mais de **vérifications déterministes**.
