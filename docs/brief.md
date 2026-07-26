# ai-arbiter — Brief produit

> *Agentic AI Controlled Benchmark — outil d'aide à la décision en solution IA agentique.*
> **Commande :** `ai-arbiter run "…"`
> **Destination :** alimenter la planification BMAD (niveau 3, après spike).
> **Version 1 — 26/07/2026**

---

## 1. Contexte et problème

J'interviens comme expert IA auprès de clients grands comptes. Je dois pouvoir démontrer, chiffres à l'appui, qu'une configuration agentique donnée — un modèle LLM, éventuellement couplé à des skills, des outils annexes et une méthode de travail — prend mieux en charge une tâche de développement qu'une autre.

« Mieux » se lit sur trois axes indissociables : **qualité du développement**, **vitesse d'exécution**, **coût**.

Aujourd'hui cette démonstration est artisanale : pas de protocole, pas de mesure comparable d'une configuration à l'autre, pas de rapport opposable à une DSI. ai-arbiter industrialise ce protocole.

## 2. Objectif

Un **outil d'aide à la décision en matière de solution IA agentique** : à partir d'un ticket, exécuter la même tâche avec N configurations mutuellement isolées, et produire un rapport comparatif défendable.

Objectifs mesurables :

| | Cible |
|---|---|
| O-1 | Lancer une campagne complète en **une seule commande** |
| O-2 | Rapport comparatif produit **automatiquement**, sans consolidation manuelle |
| O-3 | Charge de relecture humaine bornée à **1 merge request par configuration** |
| O-4 | Résultat **reproductible** : rejouer une campagne donne les mêmes conditions expérimentales |

## 3. Utilisateurs

- **v1 — un seul utilisateur** : moi, à la fois opérateur et unique relecteur du code produit.
- **v2 — hors périmètre** : usage d'équipe, plusieurs relecteurs, notation croisée.

> **Conséquence de conception structurante :** la relecture humaine est la ressource rare du système. Toute exigence qui multiplie le nombre de merge requests à relire est rejetée par défaut. Cette contrainte prime sur la rigueur statistique là où les deux s'opposent (voir D-4).

## 4. Périmètre

**Dans le périmètre v1**

- Orchestration de configurations agentiques sur un dépôt git local
- Isolation par conteneur, une image par configuration
- Exécution non interactive, séquentielle
- Collecte de métriques d'exécution et de qualité automatique
- Notation humaine en aveugle
- Rapports individuels et consolidé
- Ouverture optionnelle de merge requests GitLab

**Hors périmètre v1**

- Interface graphique ou web
- Notation multi-relecteurs, workflow d'équipe
- Intégration Jira automatique (le contenu du ticket est fourni en texte ou en fichier)
- Exécution distribuée sur plusieurs machines
- Outil « RTK » (mis de côté, à réintégrer ultérieurement)

## 5. Glossaire

| Terme | Définition |
|---|---|
| **Campagne** | Exécution d'un lot de tickets sur l'ensemble des configurations |
| **Ticket** | Unité de travail : besoin décrit en texte ou en fichier, assorti de critères d'acceptation |
| **Configuration** (ou variante) | Combinaison figée : CLI + modèle + effort + skills + outils + méthode |
| **Run** | Une exécution d'un ticket par une configuration |
| **Témoin** | Configuration de référence : LLM nu, sans skill, sans outil, sans méthode |
| **CLI agent** | Exécutable pilotant le LLM : `claude`, `gemini`, `agy`, `ollama` |
| **Méthode** | Cadre de travail imposé à l'agent : `bmad`, `speckit`, ou aucun |
| **Manifeste** | Fichier JSON décrivant les conditions exactes d'un run — la preuve de reproductibilité |
| **confman** | Agent d'aide à la configuration, cantonné à la formulation des erreurs (voir FR-13) |

## 6. Modèle de données

```
Campagne
 └── Ticket (1..n)
      └── Configuration (1..n)
           └── Run (1..n)
                ├── manifeste.json     conditions exactes du run
                ├── metrics.json       mesures
                ├── diff.patch         production de l'agent
                ├── transcript.jsonl   trace brute de l'agent
                └── logs/              sorties build, tests, lint
```

Le manifeste et les métriques sont des **contrats stables** : leur schéma est versionné, car tous les rapports en dépendent.

## 7. Exigences fonctionnelles

### 7.1 Commandes

| Id | Exigence |
|---|---|
| **FR-1** | `doctor` — valide l'environnement sans rien exécuter : dépôt git, branche de référence à jour, cohérence du fichier de configuration, présence et version des CLI, existence des images conteneur, validité des credentials. |
| **FR-2** | `run "<description>"` ou `run --file=<chemin>` — traite un ticket sur toutes les configurations actives. |
| **FR-3** | `campaign --file=<lot>` — traite plusieurs tickets, même moteur que `run`. |
| **FR-4** | `report [--campaign=<id>]` — régénère les rapports depuis les artefacts, sans réexécution. |
| **FR-5** | `clean [--campaign=<id>]` — supprime worktrees, branches et conteneurs d'une campagne. |
| **FR-6** | `--dry-run` — affiche le plan d'exécution (configurations, ordre, durée et budget estimés) sans rien lancer. |
| **FR-7** | `--feature <nom>` fixe le nom de la feature. À défaut, il est dérivé automatiquement de la description ; la saisie interactive n'est qu'un repli en présence d'un terminal, jamais un passage obligé. |

### 7.2 Configuration

| Id | Exigence |
|---|---|
| **FR-8** | La matrice des configurations est décrite dans un fichier **YAML** dédié (structures imbriquées et listes impossibles en `.env`). |
| **FR-9** | Le `.env` est **réservé aux secrets** et aux chemins machine. Aucune définition de variante ne s'y trouve. |
| **FR-10** | Résolution en cascade : `defaults` → surcharge de la variante → flags de ligne de commande. Rien n'est lu depuis la configuration globale de la machine. |
| **FR-11** | Une variante peut être générée par produit cartésien (ex. 3 modèles × 2 méthodes = 6 configurations) au lieu d'être écrite à la main. |
| **FR-12** | Une **configuration témoin** est obligatoire dans toute campagne. Sans elle, aucun delta n'est interprétable ; l'outil refuse de démarrer. |

Forme cible :

```yaml
defaults:
  runs: 1                 # voir D-4
  timeout: 45m
  max_budget_usd: 5
  cpus: 4
  memory: 8g

variants:
  - id: A
    description: "Témoin — LLM nu"
    cli: claude
    model: opus
    effort: high
    skills: []
    tools: []
    method: none
    control: true

  - id: B
    description: "Skill karpathy + méthode BMAD niveau 2"
    cli: claude
    model: opus
    effort: high
    skills: [karpathy]
    tools: []
    method: bmad
    bmad_level: 2
```

Niveaux de méthode BMAD :

| Niveau | Enchaînement |
|---|---|
| 1 | `/bmad-quick-dev` |
| 2 | `/bmad-spec` → `/bmad-dev-story` → développement |
| 3 | `/bmad-deep-recon` → `/bmad-prd` → `/bmad-architecture` → epics & stories → développement |

### 7.3 Préflight

| Id | Exigence |
|---|---|
| **FR-13** | Toutes les vérifications sont **déterministes et codées** : présence de binaires, versions, ping d'authentification, existence des images. Aucun LLM ne statue sur la disponibilité d'un outil — il pourrait l'affirmer à tort. |
| **FR-14** | L'agent `confman` n'intervient qu'**après** les vérifications, pour formuler l'erreur en langage clair et proposer un correctif. Il ne décide pas. |
| **FR-15** | Aucune installation d'outil ne se produit pendant un run : installer pendant la mesure modifie l'environnement mesuré et fausse le chrono. L'installation relève d'une étape distincte, antérieure. |
| **FR-16** | En cas d'échec, l'outil n'exécute rien et affiche un diagnostic **par configuration**, pas un message global. |

### 7.4 Préparation des environnements

| Id | Exigence |
|---|---|
| **FR-17** | Un **git worktree par configuration**, créé depuis la branche de référence à jour. |
| **FR-18** | Le nom du worktree et de la branche **ne révèle pas la configuration** : identifiant opaque (`A`, `B`, `C`…) plus un identifiant de campagne. Le nom lisible ne porte aucune information ; le manifeste la porte. |
| **FR-19** | Une **image conteneur par configuration**, construite depuis une base commune identique. Skills, plugins, outils et versions de CLI sont cuits dans l'image, jamais installés au démarrage. |
| **FR-20** | Le digest de l'image est consigné dans le manifeste de chaque run. |
| **FR-21** | Le dépôt parent — contenant le dépôt principal **et** les worktrees — est monté **au même chemin absolu** dans le conteneur. *(Dans un worktree, `.git` est un fichier pointant vers le dépôt principal : monter le seul worktree casse git.)* |
| **FR-22** | Les credentials d'authentification sont **partagés** entre configurations (volume monté, copié dans le home propre à chaque conteneur au démarrage). L'isolation porte sur l'outillage, pas sur l'identité. |
| **FR-23** | Aucun secret n'entre dans une image. Injection au démarrage uniquement. |

### 7.5 Exécution

| Id | Exigence |
|---|---|
| **FR-24** | Les runs s'exécutent **strictement en séquence**, jamais en parallèle (voir D-3). |
| **FR-25** | Chaque agent est invoqué en **mode non interactif natif**, avec sortie structurée exploitable par script. |
| **FR-26** | Les enchaînements multi-commandes (BMAD, speckit) se font par **session persistante** de l'agent, sans surveillance d'un terminal ni approbation par un tiers agent. |
| **FR-27** | Chaque run est borné par un **budget maximum**, un **nombre maximum de tours** et un **timeout mur**. Le dépassement termine le run proprement et l'enregistre comme tel. |
| **FR-28** | Tous les artefacts sont conservés : trace brute, diff, logs de build et de tests, sorties d'outils. |
| **FR-29** | Une campagne interrompue est **reprenable** : les runs déjà terminés ne sont pas rejoués. |
| **FR-30** | Le chronomètre démarre **après** que le conteneur est prêt, pour ne pas facturer le démarrage inégalement selon la taille des images. |

### 7.6 Métriques collectées

| Id | Exigence |
|---|---|
| **FR-31** | Tokens, **quatre compteurs distincts** : entrée, sortie, lecture de cache, écriture de cache — les tarifs diffèrent. |
| **FR-32** | Coût, calculé depuis une **table de prix par modèle** versionnée dans la configuration. Quand l'authentification est au forfait (licence, abonnement), la valeur est publiée sous l'intitulé explicite **« coût équivalent API »**. |
| **FR-33** | Durées : totale, et par phase quand la méthode en comporte plusieurs. |
| **FR-34** | Qualité automatique : compilation, tests existants, tests d'acceptation du ticket, lint / quality gate, taille du diff, nombre de fichiers touchés. |
| **FR-35** | Incidents : événements de limitation de débit, retries, refus du modèle, dépassements de bornes. *(Une configuration bridée par un quota paraît lente sans que sa configuration y soit pour rien.)* |
| **FR-36** | Configuration **effective résolue** relevée au démarrage du run et comparée à la configuration demandée. En cas d'écart, le run **échoue**. On ne suppose pas que l'isolation a fonctionné, on le vérifie. |
| **FR-37** | Présence éventuelle de politiques de configuration managées, susceptibles de primer sur les paramètres passés. |

### 7.7 Évaluation

| Id | Exigence |
|---|---|
| **FR-38** | Les **critères d'acceptation du ticket sont figés avant** le lancement, et versionnés avec le ticket. |
| **FR-39** | La relecture est **en aveugle** : le relecteur ne sait pas quelle configuration a produit quel code. Le mapping n'est révélé qu'après notation. |
| **FR-40** | La note s'appuie sur une **grille de critères pondérés figée** — pertinence de la solution, respect du besoin, lisibilité, qualité des tests, dette introduite — et non sur une impression globale. |
| **FR-41** | **Une seule merge request par configuration**, quel que soit le nombre de runs. Quand `runs > 1`, la MR ouverte est celle du **run médian**, sélectionné selon une règle **objective, écrite avant la campagne** (tests verts d'abord, puis départage déterministe). Les autres runs alimentent les métriques automatiques sans coût de relecture. |
| **FR-42** | *Optionnel.* Un LLM-juge peut noter les runs non relus. Il est **fixe et hors compétition** : jamais un modèle présent dans la matrice. |

### 7.8 Restitution

| Id | Exigence |
|---|---|
| **FR-43** | Un rapport détaillé **par run** : tokens, coût, durées, résultats qualité, incidents, conditions d'exécution. |
| **FR-44** | Un rapport **consolidé comparatif** par ticket et par campagne, en Markdown, exportable. |
| **FR-45** | Le rapport présente le **delta par rapport au témoin**, pas seulement des valeurs absolues. |
| **FR-46** | Le rapport indique explicitement le nombre de runs par configuration et, si `runs = 1`, la **portée limitée** des écarts observés (voir D-4). |
| **FR-47** | Ouverture optionnelle des merge requests GitLab, avec les métriques en description et un libellé de campagne. L'étape est désactivable et n'est jamais bloquante. |

## 8. Exigences non fonctionnelles

| Id | Exigence |
|---|---|
| **NFR-1** | **Implémentation unique en bash.** Sous Windows, exécution via WSL2. Ni portage `cmd`, ni portage PowerShell : deux implémentations divergeraient sur la mesure du temps, la sémantique des timeouts, les codes de sortie et le quoting des prompts — or la valeur de l'outil *est* la reproductibilité. Si un environnement client interdisait WSL2, la réponse est un **lanceur mince** (une vingtaine de lignes) qui démarre le conteneur et délègue à l'orchestrateur à l'intérieur, jamais une seconde implémentation. |
| **NFR-2** | Dépendances hôte minimales et vérifiées par `doctor` : git ≥ 2.5, jq, coreutils, docker, les CLI agents. |
| **NFR-3** | Isolation : aucune écriture dans la configuration globale de la machine, aucune contamination d'une configuration par une autre. |
| **NFR-4** | Reproductibilité : versions de CLI, de modèle, de skills, de plugins et digests d'images tous épinglés et consignés. |
| **NFR-5** | Ressources conteneur identiques d'une configuration à l'autre (CPU, mémoire). |
| **NFR-6** | Robustesse : `set -euo pipefail`, `trap` de nettoyage sur interruption, aucun worktree ni conteneur orphelin. |
| **NFR-7** | Secrets jamais journalisés, jamais présents dans une image, jamais dans un nom de branche. |
| **NFR-8** | Testabilité : suite de tests bats sur le moteur. Un banc d'essai non testé n'est pas un banc d'essai. |
| **NFR-9** | Réseau d'entreprise : proxy et autorité de certification configurables ; les CLI Node ne lisent pas le magasin système. |
| **NFR-10** | Durée acceptable : une campagne de 4 configurations sur un ticket tient dans une demi-journée. |

## 9. Décisions actées

| Id | Décision | Justification |
|---|---|---|
| **D-1** | Implémentation **bash unique**, Windows via WSL2 | PowerShell 7 était une alternative défendable comme implémentation unique ; le cumul bash + PowerShell a été écarté. Une seule base de code, aucune dérive de comportement entre plateformes, une seule suite de tests |
| **D-2** | Isolation totale par conteneur, une image par configuration | Certains skills et plugins ne sont pas relocalisables au niveau projet |
| **D-3** | **Exécution strictement séquentielle** | La contention CPU, mémoire, disque et quota rend les durées incomparables en parallèle. Élimine aussi la gestion de concurrence, les collisions de ports et le cas particulier du GPU partagé |
| **D-4** | `runs = 1` par défaut, `runs > 1` possible avec **une seule MR par configuration** (FR-41) | La relecture humaine est la ressource rare. La répétition ne doit rien coûter en relecture ; à `runs = 1` la variance n'est pas mesurée et le rapport doit le dire |
| **D-5** | Authentification par credentials partagés, isolation portant sur l'outillage | L'authentification par clé API n'est pas envisageable pour toutes les CLI ; l'identité partagée ne compromet pas la comparabilité |
| **D-6** | Pas d'agent orchestrateur donnant l'approbation aux agents | Piloter un terminal interactif est fragile, et un approbateur LLM introduit une variable non contrôlée dans un banc d'essai contrôlé |
| **D-7** | Validation d'environnement déterministe, LLM cantonné à la formulation | Un LLM peut affirmer qu'un outil est installé |
| **D-8** | Une configuration témoin obligatoire | Sans référence, aucun écart n'a de sens |

## 10. Risques

| Id | Risque | Parade |
|---|---|---|
| **R-1** | Une CLI ne fournit pas de comptage de tokens exploitable | Établi par le spike (annexe A). À défaut : proxy local de comptage, ou exclusion de la CLI de la matrice |
| **R-2** | Une CLI n'accepte pas d'enchaîner des phases sans approbation | Établi par le spike. À défaut : la méthode concernée est retirée des variantes de cette CLI |
| **R-3** | Rafraîchissement concurrent des credentials | Exécution séquentielle (D-3) réduit fortement le risque ; validation d'authentification par `doctor` avant chaque lot |
| **R-4** | Quotas atteints, faussant la mesure du temps | Incidents consignés (FR-35) ; runs concernés signalés ou écartés |
| **R-5** | À `runs = 1`, un écart observé n'est que du bruit | Ne conclure que sur des écarts larges ; mention explicite dans le rapport (FR-46) |
| **R-6** | Biais du relecteur unique | Relecture en aveugle (FR-39) et grille figée (FR-40) |
| **R-7** | Confidentialité : code propriétaire soumis à des API externes | À cadrer avec le client avant toute campagne ; le mode conteneur facilite la restriction réseau |
| **R-8** | Une politique managée côté client contraint silencieusement une variante | Détection et consignation (FR-37) |
| **R-9** | Tests d'intégration : conteneurs de test créés depuis le conteneur agent | Daemon hôte joignable en TCP, ports dynamiques |

## 11. Questions ouvertes

- **Q-1** — Réintégration de l'outil « RTK » : quel périmètre, quelle version.
- **Q-2** — Table de prix : source et fréquence de mise à jour.
- **Q-3** — Ollama : coût exprimé en temps machine ; quelle unité retenir pour rester comparable aux coûts API.
- **Q-4** — Format d'export du rapport pour restitution client (Markdown seul, ou HTML / tableur).

## 12. Critères de succès

1. Une campagne de 4 configurations sur un ticket réel se lance en une commande et se termine sans intervention.
2. Le rapport consolidé est directement présentable, sans retouche manuelle.
3. Rejouer la même campagne reproduit les mêmes conditions d'exécution (manifestes identiques hors horodatage).
4. La charge de relecture reste de 1 merge request par configuration.
5. Un lecteur externe peut, à partir des artefacts seuls, reconstituer ce qui a été exécuté et comment.

## 13. Trajectoire

**Étape 1 — Spike (`/bmad-quick-dev`)**
Périmètre volontairement étroit : 1 ticket, 2 configurations (témoin et témoin + skill), aucune méthode imbriquée, sortie limitée à un `metrics.json` avec tokens et durées. Objectif : lever les risques R-1 et R-2 et remplir l'annexe A. Ce n'est pas une livraison.

**Étape 2 — Produit (BMAD niveau 3)**
`/bmad-deep-recon` recadré sur ce que le spike n'a pas tranché, puis PRD, architecture, epics et stories, développement. Les phases de brainstorming et de product brief sont sautées : le présent document en tient lieu.

## Annexe A — Capacités CLI à établir par le spike

À remplir pour chaque CLI de la matrice (`claude`, `gemini`, `agy`, `ollama`) :

| Capacité | À déterminer |
|---|---|
| Invocation non interactive | Flag, format de sortie structurée |
| Sélection du modèle | Flag ou variable d'environnement |
| Niveau d'effort | Supporté ou non, valeurs admises |
| Bornes | Budget, nombre de tours, timeout |
| Permissions | Mode d'auto-approbation des actions |
| Session persistante | Reprise possible pour enchaîner les phases |
| Comptage de tokens | Compteurs disponibles, granularité |
| Authentification non interactive | Mécanisme, durée de validité |
| Niveau d'isolation atteignable | projet / variables d'environnement / home / conteneur |
| Configuration effective inspectable | Commande permettant de vérifier FR-36 |

Chaque adaptateur du programme **déclare ses capacités** ; le préflight refuse toute variante qui en exige une non supportée.
