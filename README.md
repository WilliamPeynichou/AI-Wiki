# AI-Wiki

Mon wiki IA : skills Claude, plans, recherches et idées.

| Dossier | Contenu |
|---|---|
| [`Skill/`](Skill) | Skills Claude, rangés par thème. Un dossier par skill, avec son `SKILL.md`. |
| [`Plan/`](Plan) | Plans de projets et de fonctionnalités. |
| [`Research/`](Research) | Notes de recherche et veille. |
| [`Idea/`](Idea) | Idées en vrac. |
| [`Harness_Idea/`](Harness_Idea) | Idées autour des harness d'agents : la [factory](Harness_Idea/factory/README.md) et l'[architecture](Harness_Idea/architecture/README.md) du code qu'elle produit. |

## Skills

| Thème | Skill | À quoi il sert |
|---|---|---|
| Design | [`front-anti-slop-ia`](Skill/design/front-anti-slop-ia/SKILL.md) | Toute création ou refonte de front : interdit les 20 signes du design « slop IA » (flèches, fonds crème, halos flous, chiffres inventés…), propose une alternative pour chacun et audite le code avec un script `grep` avant livraison. |
| Architecture | [`slice-factory`](Skill/architecture/slice-factory/SKILL.md) | Concevoir ou implémenter une fonctionnalité en bounded contexts, vertical slices et DCB : contrat d'abord, red/green, vérification indépendante, rapport de preuve. Tiré de [`Harness_Idea/`](Harness_Idea). |

### Installer un skill

- **Claude Code** : copier le dossier du skill (par exemple `Skill/design/front-anti-slop-ia/`) dans `~/.claude/skills/` pour tous les projets, ou dans `.claude/skills/` à la racine d'un projet.
- **Claude (app)** : zipper le dossier du skill et l'importer depuis les réglages des skills.

### Ajouter un skill

1. Créer `Skill/<thème>/<nom-du-skill>/SKILL.md`.
2. Ajouter une ligne au tableau ci-dessus.
