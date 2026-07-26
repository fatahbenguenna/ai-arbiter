# ai-arbiter

> *Agentic AI Controlled Benchmark* — banc d'essai contrôlé de configurations IA agentiques.

Outil d'aide à la décision : à partir d'un ticket de développement, exécuter la même tâche avec N configurations agentiques mutuellement isolées, puis produire un rapport comparatif défendable devant une DSI.

« Mieux » se lit sur trois axes indissociables : **qualité du développement**, **vitesse d'exécution**, **coût**.

## Le problème

Démontrer qu'une configuration agentique — un modèle LLM, éventuellement couplé à des skills, des outils annexes et une méthode de travail — prend mieux en charge une tâche de développement qu'une autre reste artisanal : pas de protocole, pas de mesure comparable d'une configuration à l'autre, pas de rapport opposable. ai-arbiter industrialise ce protocole.

## Statut

**Phase de conception.** Le brief produit est figé ; l'implémentation n'a pas commencé.

| Étape | État |
|---|---|
| Brief produit | ✅ [`docs/brief.md`](docs/brief.md) |
| Spike — lever les risques de mesure (comptage de tokens, enchaînement de phases par CLI) | ⏳ à venir |
| Produit — PRD, architecture, epics & stories, développement | ⏳ à venir |

## Interface cible

```bash
ai-arbiter doctor                      # valide l'environnement sans rien exécuter
ai-arbiter run "<description>"         # traite un ticket sur toutes les configurations
ai-arbiter campaign --file=<lot>       # traite un lot de tickets
ai-arbiter report [--campaign=<id>]    # régénère les rapports depuis les artefacts
ai-arbiter clean [--campaign=<id>]     # supprime worktrees, branches et conteneurs
```

## Ce qui rend la mesure valide

Le protocole vaut par ses contraintes, pas par ses fonctionnalités :

- **Exécution strictement séquentielle.** La contention CPU, mémoire, disque et quota rendrait les durées incomparables en parallèle.
- **Un conteneur et une image par configuration.** Skills, plugins et versions de CLI sont cuits dans l'image ; rien n'est installé pendant un run, sous peine de mesurer un environnement en train de changer.
- **Une configuration témoin obligatoire.** Sans référence — un LLM nu, sans skill, sans outil, sans méthode — aucun écart n'a de sens.
- **Vérification de l'isolation.** La configuration effective est relevée au démarrage de chaque run et comparée à celle demandée ; en cas d'écart, le run échoue. On ne suppose pas que l'isolation a fonctionné.
- **Relecture en aveugle.** Les noms de branches et de worktrees sont opaques ; le mapping configuration → code n'est révélé qu'après notation, sur une grille de critères pondérés figée avant la campagne.
- **Aucun LLM ne statue sur l'environnement.** Les vérifications de préflight sont déterministes et codées : un LLM peut affirmer qu'un outil est installé.
- **Manifeste par run.** Les conditions exactes d'exécution — versions de CLI, de modèle, de skills, digests d'images — sont consignées, de sorte qu'un lecteur externe puisse reconstituer ce qui a été exécuté à partir des seuls artefacts.

Les décisions d'architecture et leurs justifications sont détaillées dans le [brief](docs/brief.md#9-décisions-actées).

## Prérequis

| Dépendance | Version |
|---|---|
| bash | implémentation unique ; sous Windows via WSL2 |
| git | ≥ 2.5 (worktrees) |
| docker | isolation par conteneur |
| jq, coreutils | traitement des métriques |
| CLI agents | selon la matrice de configurations |

## Documentation

- [`docs/brief.md`](docs/brief.md) — brief produit : exigences, décisions actées, risques, critères de succès.
- [`CLAUDE.md`](CLAUDE.md) — guide d'orientation pour les agents de code intervenant sur ce dépôt.

## Licence

[MIT](LICENSE) — © 2026 Fatah Benguenna
