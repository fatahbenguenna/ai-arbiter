# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Projet

**ai-arbiter** — banc d'essai contrôlé de configurations IA agentiques (*Agentic AI Controlled Benchmark*). À partir d'un ticket de développement, l'outil exécute la même tâche avec N configurations isolées (CLI agent × modèle × effort × skills × outils × méthode) et produit un rapport comparatif défendable sur trois axes : qualité, vitesse, coût.

**Source de vérité : `docs/brief.md`** (brief produit v1). Toutes les références FR-x (exigences fonctionnelles), NFR-x (non fonctionnelles), D-x (décisions actées) et R-x (risques) citées ici y sont définies. Le lire avant toute conception.

## État du dépôt et trajectoire

Projet greenfield — aucun code pour l'instant. Deux étapes prévues (brief §13) :

1. **Spike** : 1 ticket, 2 configurations (témoin, témoin + skill), sortie limitée à un `metrics.json`. Objectif : lever les risques R-1 (comptage de tokens par CLI) et R-2 (enchaînement de phases sans approbation) et remplir l'annexe A du brief. Ce n'est pas une livraison.
2. **Produit** : PRD, architecture, epics/stories, développement (méthode BMAD niveau 3). Le brief tient lieu de product brief.

Si l'annexe A du brief est encore vide, le spike n'a pas eu lieu : ne pas concevoir les adaptateurs CLI sur des capacités supposées.

## Décisions non négociables

Ces décisions sont actées (brief §9). Ne pas les remettre en cause, ne pas proposer d'alternative « plus simple » :

- **Bash unique** (D-1, NFR-1). Pas de Python, pas de PowerShell, pas de Node pour l'orchestrateur. Windows passe par WSL2. La valeur de l'outil *est* la reproductibilité ; deux implémentations divergeraient sur les timeouts, le quoting et les codes de sortie.
- **Exécution strictement séquentielle** (D-3, FR-24). Ne jamais paralléliser les runs, même si c'est techniquement trivial : la contention CPU/mémoire/quota rendrait les durées incomparables.
- **Aucun LLM ne statue sur l'environnement** (D-7, FR-13). Toutes les vérifications préflight sont déterministes et codées. L'agent `confman` intervient uniquement *après*, pour reformuler l'erreur — jamais pour décider.
- **Pas d'agent approbateur** (D-6, FR-26). Les enchaînements multi-phases passent par la session persistante native de chaque CLI, jamais par un pilotage de terminal ou un LLM qui approuve.
- **Une image conteneur par configuration** (D-2, FR-19). Tout est cuit dans l'image (skills, plugins, versions de CLI) ; rien n'est installé au démarrage ni pendant un run (FR-15).
- **Témoin obligatoire** (D-8, FR-12). Sans configuration de référence (LLM nu), l'outil refuse de démarrer.
- **`runs = 1` par défaut, 1 seule MR par configuration** (D-4, FR-41). La relecture humaine est la ressource rare ; cette contrainte prime sur la rigueur statistique.
- **Credentials partagés entre configurations** (D-5, FR-22). L'isolation porte sur l'outillage, pas sur l'identité.

## Architecture cible

### Hiérarchie des artefacts

```
Campagne → Ticket (1..n) → Configuration (1..n) → Run (1..n)
                                                    ├── manifeste.json    conditions exactes (preuve de reproductibilité)
                                                    ├── metrics.json      mesures
                                                    ├── diff.patch        production de l'agent
                                                    ├── transcript.jsonl  trace brute
                                                    └── logs/             build, tests, lint
```

`manifeste.json` et `metrics.json` sont des **contrats stables au schéma versionné** : tous les rapports en dépendent. Tout changement de schéma est un changement de contrat, à traiter comme tel.

### Commandes du produit (cibles, FR-1 à FR-7)

`ai-arbiter doctor` · `run "<description>"` / `run --file=…` · `campaign --file=…` · `report [--campaign=…]` · `clean [--campaign=…]` — plus `--dry-run` et `--feature <nom>`. `report` régénère depuis les artefacts sans réexécution ; `clean` ne doit laisser ni worktree, ni branche, ni conteneur orphelin.

### Configuration

- Matrice des variantes en **YAML** dédié (FR-8) ; `.env` réservé aux secrets et chemins machine (FR-9).
- Résolution en cascade : `defaults` → surcharge de variante → flags CLI (FR-10). Rien n'est lu depuis la configuration globale de la machine.
- Génération de variantes par produit cartésien possible (FR-11).

### Adaptateurs CLI

Un adaptateur par CLI agent (`claude`, `gemini`, `agy`, `ollama`). Chaque adaptateur **déclare ses capacités** (annexe A du brief) ; le préflight refuse toute variante exigeant une capacité non supportée — on ne dégrade pas silencieusement.

## Pièges connus (à ne pas redécouvrir)

- **Montage des worktrees** (FR-21) : dans un worktree, `.git` est un *fichier* pointant vers le dépôt principal. Il faut monter le répertoire parent (dépôt principal + worktrees) **au même chemin absolu** dans le conteneur, sinon git casse.
- **Chronomètre** (FR-30) : il démarre après que le conteneur est prêt, pour ne pas pénaliser les grosses images.
- **Aveugle** (FR-18, FR-39) : les noms de worktrees et de branches sont opaques (`A`, `B`, `C` + id de campagne). Aucune information de configuration dans un nom lisible — c'est le manifeste qui la porte. Ne jamais « améliorer » le nommage en le rendant descriptif.
- **Vérification d'isolation** (FR-36) : la configuration effective est relevée au démarrage du run et comparée à la demandée ; en cas d'écart le run **échoue**. On ne suppose pas que l'isolation a fonctionné.
- **Coût au forfait** (FR-32) : quand l'authentification est par abonnement, publier la valeur sous l'intitulé « coût équivalent API », jamais comme un coût réel.
- **Incidents** (FR-35) : rate limits, retries et refus sont des métriques de premier ordre — une configuration bridée par un quota paraît lente sans que sa configuration y soit pour rien.

## Outillage BMAD

BMAD **v6.10.0**, module `bmm`, est installé (46 skills). `_bmad/` et `.claude/skills/` sont **gitignorés** : c'est du code tiers sans licence embarquée, réinstallable à l'identique par cette commande — c'est l'épinglage de version qui assure la reproductibilité (NFR-4), pas la redistribution.

```bash
npx bmad-method@6.10.0 install --yes \
  --directory "$(pwd)" --modules bmm --tools claude-code
```

Seul `_bmad/custom/config.toml` est versionné : il épingle le français (`communication_language`, `document_output_language`) et `user_skill_level: expert`.

**Piège de configuration.** La config existe en quatre couches ; `_bmad/config.toml` et `_bmad/config.user.toml` sont **régénérés à chaque install** — les éditer ne sert à rien. Seul `_bmad/custom/config.toml` (équipe, versionné) et `_bmad/custom/config.user.toml` (personnel, gitignoré) survivent. Les skills, eux, lisent le YAML dérivé `_bmad/bmm/config.yaml`. Un `quick-update` ne propage pas toujours les clés `core` vers ce YAML : après toute mise à jour de BMAD, vérifier que `_bmad/bmm/config.yaml` porte bien `French` sur les deux clés de langue.

### Correspondance brief → skills v6.10

Les workflows cités dans le brief §7.2 existent sous ces noms, **à une exception près** :

| Brief | Skill v6.10 |
|---|---|
| `/bmad-quick-dev` (niveau 1) | `bmad-quick-dev` |
| `/bmad-spec` → `/bmad-dev-story` (niveau 2) | `bmad-spec` → `bmad-dev-story` |
| `/bmad-prd`, `/bmad-architecture`, epics & stories (niveau 3) | `bmad-prd`, `bmad-architecture`, `bmad-create-epics-and-stories` |
| **`/bmad-deep-recon` (niveau 3)** | **n'existe pas en v6.10** |

Substituts pour la phase de reconnaissance du niveau 3 : `bmad-technical-research` (le plus proche de l'intention — lever R-1 et R-2, remplir l'annexe A), `bmad-domain-research`, et `bmad-document-project` une fois qu'il y a du code à documenter. Ce point reste à arbitrer avec l'auteur du brief avant de lancer l'étape 2.

Éviter les skills marqués DEPRECATED (`bmad-create-prd`, `bmad-edit-prd`, `bmad-validate-prd`, `bmad-create-architecture`) : ils sont consolidés dans `bmad-prd` et `bmad-architecture`.

## Développement

- **Tests : bats** sur le moteur (NFR-8). TDD : le test avant l'implémentation.
- **Robustesse bash** (NFR-6) : `set -euo pipefail` partout, `trap` de nettoyage sur interruption.
- **Dépendances hôte autorisées** (NFR-2) : git ≥ 2.5, jq, coreutils, docker, les CLI agents — rien d'autre sans décision explicite. Toute nouvelle dépendance doit être vérifiée par `doctor`.
- **Secrets** (FR-23, NFR-7) : jamais dans une image, un log, ou un nom de branche. Injection au démarrage du conteneur uniquement.
- Tout choix de conception doit être traçable à une exigence FR-x/NFR-x ou signalé comme nouveau point à arbitrer.
