# Guide d'utilisation — VS Code Extension Generator (unifié)

> Générateur d'extensions VS Code : pipeline de génération + skills de maintenance, rôle explicite par skill, specs persistées, vérification exécutable, mémoire native. Thème VS Code natif (pas de design-system ni de palette).

---

## Structure du framework

```
vscode/
├── CLAUDE.md                 # Instructions core (EN) · persona · communication · index commandes
├── GUIDE.md                  # Ce fichier
├── README.md                 # Présentation du repo (EN)
├── CHANGELOG.md              # Changelog du générateur (distinct de celui des extensions générées)
├── LICENSE
└── .claude/
    ├── webview-ui.md         # UNIQUE référence visuelle (tokens --vscode-*, CSP+nonce, codicons, squelettes de layout/régions) — chargée à la demande si webview
    ├── standards/            # Catalogue de standards officiels (INDEX + un fichier par sujet, URL et date par entrée), cité par entrée dans les plans ; les rules gagnent
    ├── sf-cli-reference/     # Catalogue commandes/flags sf v2 (INDEX.md + 8 fichiers par capacité) — chargé par section si intégration Salesforce
    ├── agents/
    │   ├── vscode-executor.md  # Sous-agent Sonnet : exécute à la lettre une tâche d'un plan
    │   └── vscode-design-reviewer.md  # Sous-agent Sonnet en lecture seule : relit un plan et son design avant validation (Phase 4, maintenance)
    ├── references/rules/
    │   ├── plan.md          # Plans docs/plans/ : nommage, format, ordre de travail, cochage, arrêts, reprise
    │   ├── architecture.md  # Couches models/controllers/views, arbre, composition root, ordre de livraison
    │   ├── manifest.md      # package.json contributes, activationEvents (auto), engines
    │   ├── webview.md       # Création webview, lifecycle, message passing typé (côté extension host)
    │   ├── state.md         # globalState/workspaceState, SecretStorage, configuration
    │   ├── errors.md        # Notifications natives + OutputChannel, zéro throw nu
    │   ├── security.md      # CSP+nonce webview, validation des entrées, secrets, spawn args array
    │   ├── i18n.md          # package.nls.json (manifeste) + vscode.l10n (runtime)
    │   ├── config.md        # constants.ts, versions épinglées, esbuild.js, scripts
    │   ├── tests.md         # @vscode/test-cli + Mocha
    │   ├── sf-cli.md        # (opt-in) Runner sf --json, helpers typés, Org Manager, auth orchestrée
    │   ├── verification.md  # Vérification EXÉCUTABLE centralisée + intégrité statique
    │   ├── versioning.md    # SemVer, changelog canonique + miroir racine
    │   └── readme.md        # Synchro README post-livraison (régénération auto)
    ├── scripts/             # Scripts appelés par les skills et les agents, repli manuel s'ils ne tournent pas
    │   ├── read-section.mjs  # Lecture d'une section de plan, spec, rule (executor, relecteur)
    │   ├── outline.mjs       # Résumé public du code existant, sans corps (executor, relecteur)
    │   ├── check-contract.mjs      # Arbre du contrat comparé au disque
    │   ├── check-ids.mjs           # Cohérence des ids : constants.ts, contributes, handlers
    │   ├── static-checks.mjs       # Points de §B cherchés par motif
    │   ├── run-verification.mjs    # Échelle de vérification exécutable (run-tests)
    │   ├── write-delivery-files.mjs # settings.json livré (Phase 5)
    │   ├── bump-release.mjs        # Bump de version et miroir du changelog (release)
    │   └── search-sf-catalog.mjs   # Recherche de commande et de flags sf dans sf-cli-reference/
    ├── templates/delivery/  # Modèle du settings.json livré
    ├── skills/
    │   ├── vscode-app/            # Menu démarrage / reprise / maintenance (4 options)
    │   ├── vscode-p1-scoping/     # Scoping — paramètres + engine floor → docs/specs/01-scoping.md
    │   ├── vscode-p2-featuring/   # Fiche besoins → docs/specs/02-featuring.md
    │   ├── vscode-p3-surfaces/   # Surfaces & UX (contribution points) → docs/specs/03-surfaces.md
    │   ├── vscode-p4-architect/   # Contrat + solution design verrouillés, plan de création → docs/specs/04, 05, docs/plans/000
    │   ├── vscode-p5-development/ # Exécution du plan par l'executor, puis livraison et packaging .vsix
    │   ├── vscode-add-feature/    # Ajouter une feature à un projet livré (respect contrat + sécurité)
    │   ├── vscode-trace-feature/  # Tracer une fonctionnalité à travers les couches
    │   ├── vscode-fix-issue/      # Corriger un bug — arbre de décision, cause racine
    │   ├── vscode-refactor-code/  # Restructurer sous validation explicite uniquement
    │   ├── vscode-release/        # Figer une version SemVer (changelog cumulé)
    │   ├── vscode-run-tests/      # Vérification exécutable (typecheck, lint, build, package)
    │   ├── vscode-load-project/   # Chargement d'un projet existant
    │   ├── vscode-generate-readme/ # Génération README.md projet existant
    │   ├── vscode-save-session/   # Sauvegarde de session
    │   ├── vscode-show-state/     # État courant du projet
    │   ├── vscode-show-contract/  # Arborescence du contrat validé
    │   └── vscode-save-memory/    # Persiste dans la mémoire native Claude Code
    ├── settings.json         # Permissions d'exécution (npm, npx, node) + garde-fous deny (.env, secrets, artefacts, .vsix)
    └── settings.local.json   # Overrides locaux (non versionné)
```

> Pas de `design-system.md` ni de `layout.md` : VS Code thème nativement toutes les surfaces non-webview. La seule référence visuelle est `webview-ui.md`, utile uniquement si l'extension embarque une webview.

---

## Spécificités de ce framework

| Apport                         | Détail                                                                                                                             |
| ------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Thème natif**                | Aucune palette, aucun design-system. Les surfaces VS Code suivent le thème utilisateur automatiquement.                            |
| **Surfaces (Phase 3)**         | La phase « design » devient « surfaces & UX » : choix des contribution points (commandes, vues arbre, status bar, menus, webview). |
| **Rôle par skill**             | Chaque skill ouvre sur un persona ciblé (Role / Goal / Deliverable).                                                               |
| **Specs persistées**           | Phases 1→4 écrivent `docs/specs/01-scoping.md` … `05-solution-design.md`, puis le plan `docs/plans/000-create-<app>.md`.            |
| **Contrat = source de vérité** | `docs/specs/04-architect.md` relu par load-project, show-contract, add-feature, refactor-code.                                     |
| **Intégration Salesforce CLI** | Option opt-in : runner `sf --json` + helpers typés + Org Manager (tree view), auth orchestrée via `sf`.                            |
| **Vérification exécutable**    | `references/rules/verification.md` : typecheck, lint, build esbuild, package vsce — échec bloquant.                                           |
| **Mémoire native**             | `/vscode-save-memory` écrit dans la mémoire native Claude Code + `MEMORY.md`.                                                      |

---

## Installation

```bash
# Démarrer Claude Code depuis le dossier du framework (ou copier dans le projet cible).
claude
```

### Prérequis

```bash
claude --version      # Claude Code CLI installé et connecté
node --version        # Node.js (pour construire les extensions générées)
code --version        # VS Code (pour lancer / déboguer l'extension : F5)
```

L'intégration Salesforce (opt-in) requiert en plus le CLI `sf` v2 dans le PATH pour exécuter l'extension générée.

### Activer la mémoire (une seule fois, par machine)

```
/config → Memory → Enable auto memory → On
```

---

## Démarrer une nouvelle extension

```
/vscode-app → 1
```

### Phase 1 — Scoping

Objectif + racine du projet + questions groupées : i18n FR/EN · tests (`@vscode/test-cli` + Mocha) · **webview** (oui/non) · **intégration Salesforce CLI** (oui/non) · icône. Pas de palette. Le plancher `engines.vscode` (conservateur) est annoncé et vérifié contre la version courante de VS Code.

Écrit `docs/specs/01-scoping.md`.

### Phase 2 — Featuring

Nom de l'extension + élicitation des features + MoSCoW + périmètre v1.0. Validation bloquante avant Phase 3. Écrit `docs/specs/02-featuring.md`.

### Phase 3 — Surfaces

Mapping des features sur les contribution points VS Code : commandes (Command Palette), vues arbre, conteneur de vues (activity bar), status bar, menus contextuels, keybindings, webview (si activée). Si ≥ 2 features passent par un webview, choix du **modèle d'hébergement** : un webview **hub** (navigation interne via `<nav>`) ou un **onglet dédié par feature** (recommandation contextuelle). Pour chaque webview : type (onglet `WebviewPanel` recommandé / vue dockée) + **structure de layout** (squelette de régions sémantiques `header/nav/main/aside/footer`, voir `webview-ui.md`). Validation bloquante. Écrit `docs/specs/03-surfaces.md`.

### Phase 4 — Architect

Arborescence + rôle de chaque fichier + **tableau des contribution points** (id → kind → handler/provider → model → surface) + **carte du manifeste** (`contributes`, `activationEvents`) + **carte d'état** (globalState/secrets/configuration) + par webview (si webview) : **modèle d'hébergement** (hub / onglet par feature), id `viewType`, type, squelette/régions et contrat de messages + surface sf-cli (si sf). Puis le **solution design** : design de l'extension et une fiche par fonctionnalité (signatures, arguments, messages et validation, erreurs et notifications, flux, tests). Contrat et design **verrouillés après validation**, écrits dans `docs/specs/04-architect.md` et `docs/specs/05-solution-design.md` (sources de vérité). Puis le **plan de création** `docs/plans/000-create-<app>.md` (fondations, socle, une tâche par fonctionnalité, chaque sous-tâche est un ordre de travail complet), relu par le sous-agent `vscode-design-reviewer` (signatures refusées par l'outillage, choix laissés à l'executor) puis validé à part. `add-feature`, `fix-issue` et `refactor-code` font relire leur plan de la même façon, sauf un petit correctif d'un seul fichier.

### Phase 5 — Development

Le plan est exécuté tâche par tâche par le sous-agent `vscode-executor` (Sonnet), qui suit chaque sous-tâche à la lettre et coche au fur et à mesure. Annonce `Tâche N/[total] - [titre]`. Enchaînement automatique, arrêt seulement sur blocage (échec après 2 tentatives, écart au contrat, hypothèse métier, environnement manquant). Vérification rapide à chaque tâche, complète en fin de plan. Puis fichiers de livraison : README, `CLAUDE.md`, changelog et son miroir racine, `.claude/settings.json` (hook Stop → `npm run lint`), session S0, et enfin `npm run package` → `.vsix`. Commandes de publication documentées (`vsce publish` / `ovsx publish`), aucune cible imposée.

---

## Reprendre une session

```
/vscode-save-session             # sauvegarder en fin de session (docs/sessions/)
/vscode-app → 2    # reprendre : fournir le chemin du fichier SESSION
```

La reprise est gérée par `/vscode-app` (option 2, ou un bloc SESSION collé directement dans le message — reprise directe sans menu) : lecture complète du fichier SESSION, réponse `Resuming [APP_NAME] — [phase suivante] | Plan [NNN-type-slug] at [T<n>.<m>] ([cochées/total]) | Open points: …`, puis enchaînement immédiat sans re-poser les questions résolues.

Pendant la Phase 5, le générateur tient automatiquement `docs/sessions/SESSION_[NomExtension]_S0.md` : créée au début, réécrite à chaque élément nouveau et à chaque arrêt, figée à la livraison. Une S0 non figée signale une exécution interrompue, que la Phase 5 reprend sans l'écraser. Les `/vscode-save-session` manuels sont numérotés à partir de S1.

---

## Travailler sur un projet livré

```
/vscode-app → 3     # ou directement /vscode-load-project depuis la racine du projet
```

Claude lit `docs/specs/04-architect.md` (priorité), sinon le README, sinon le code, puis applique toutes les règles. Projet sans README : `/vscode-generate-readme`.

La prise en charge est confirmée en un bloc au format unifié : `Project loaded: [APP_NAME] v[VERSION]`, stack (VS Code extension · TypeScript · esbuild), contributions (commandes/vues), entités détectées, webview (hub / onglet par feature / aucune), tests, Salesforce CLI, specs — puis `Generator rules applied. Ready for: development · fixes · improvements · adjustments.`

### Maintenance (`/vscode-app → 4`)

| Besoin                                | Commande                |
| ------------------------------------- | ----------------------- |
| Ajouter une fonctionnalité            | `/vscode-add-feature`   |
| Comprendre / tracer le code           | `/vscode-trace-feature` |
| Corriger un bug                       | `/vscode-fix-issue`     |
| Restructurer (sous validation)        | `/vscode-refactor-code` |
| Figer une version SemVer (changelog cumulé) | `/vscode-release`       |
| Vérifier le build / lancer les checks | `/vscode-run-tests`     |

`/vscode-add-feature` suit un protocole à deux validations : cadrage léger (4 questions), diff du contrat (fichiers créés/modifiés, points de contribution, tests) et fiche de design de la fonctionnalité, **première validation**, puis plan `docs/plans/NNN-feature-<slug>.md` relu par `vscode-design-reviewer`, **seconde validation**, et exécution par `vscode-executor`.

---

## Vérification exécutable

`references/rules/verification.md` est la source unique. Commandes (échec bloquant quand l'environnement le permet) :

```bash
npm install
npm run typecheck            # tsc --noEmit
npm run lint                 # eslint
npm run build                # esbuild → dist/extension.js
npm test                     # vscode-test (si tests activés)
npm run package              # vsce package → .vsix
```

> Smoke fonctionnel : `F5` lance l'Extension Development Host (activation, commandes, vues).

`/vscode-run-tests` exécute cette échelle ; `/vscode-fix-issue` y renvoie pour confirmer une correction.

---

## Sécurité

`references/rules/security.md` est non négociable et appliqué à 100% : isolation webview (CSP stricte + nonce, `asWebviewUri`, `localResourceRoots` minimal), validation de toute entrée non fiable (messages webview, arguments de commande, URIs), secrets uniquement dans `SecretStorage`, et tout appel CLI (`sf`) via `cross-spawn` avec un tableau d'arguments (zéro injection shell, jamais de binaire pris dans le dossier courant). `/vscode-fix-issue` et `/vscode-add-feature` y renvoient systématiquement.

---

## Intégration Salesforce CLI (option)

Activée en Phase 1 (recommandée automatiquement si l'objectif mentionne Salesforce, Apex, org, SOQL, etc.). Le scaffold par défaut fournit :

- `src/models/sf-cli.ts` : runner `sf … --json` (`spawn` args array, parse défensif de l'enveloppe) + helpers typés (`listOrgs`, `setDefaultOrg`, `loginWeb`, `logout`, `reconnect`, `query`, `queryTooling`, `deploy`, `retrieve`, `runApex`).
- Un **Org Manager** : vue arbre listant les orgs (statut connecté/déconnecté, org par défaut) avec commandes add / remove / reconnect / set-default / refresh.
- Auth orchestrée : l'extension pilote `sf org login/logout`, `sf` possède le flow OAuth et les tokens (keychain). L'extension ne manipule jamais de token.

`sf` v2 est requis au runtime (détecté, message clair si absent). Le pack officiel Salesforce reste une recommandation documentée, pas une dépendance dure.

Les commandes et flags `sf` ne sont jamais inventés : le générateur s'appuie sur le catalogue `.claude/sf-cli-reference/` (INDEX + 8 fichiers par capacité), consulté par section selon le besoin (orgs/auth → `auth-orgs.md`, requêtes → `data.md`, Apex → `apex.md`, etc.). Il sert de source de vérité en génération comme en maintenance (add-feature, fix-issue, refactor, trace).

---

## Gestion des anomalies et mémoire

Après correction (`/vscode-fix-issue` ou Phase 5), Claude produit un bilan de nettoyage puis propose `Veux-tu mémoriser ce point ? /vscode-save-memory`. `/vscode-save-memory` catégorise et écrit dans la **mémoire native Claude Code** (+ `MEMORY.md`).

Prérequis : la mémoire auto doit être activée (`/config → Memory → Enable auto memory → On`). Sans cette activation, `/vscode-save-memory` formule les notes mais ne les persiste pas entre sessions.

---

## Commandes de référence

| Commande                  | Modèle | Action                                          |
| ------------------------- | ------ | ----------------------------------------------- |
| `/vscode-app`             | Haiku  | Menu démarrage / reprise / maintenance          |
| `/vscode-p1-scoping`      | Sonnet | Scoping — paramètres + engine floor             |
| `/vscode-p2-featuring`    | Opus   | Fiche besoins                                   |
| `/vscode-p3-surfaces`     | Opus   | Surfaces & UX (contribution points)             |
| `/vscode-p4-architect`    | Opus   | Contrat + solution design verrouillés, plan     |
| `/vscode-p5-development`  | Sonnet | Exécution du plan (agent executor) + .vsix      |
| `/vscode-add-feature`     | Opus   | Concevoir et planifier une feature, l'executor code |
| `/vscode-trace-feature`   | Opus   | Tracer une fonctionnalité à travers les couches |
| `/vscode-fix-issue`       | Opus   | Corriger un bug — cause racine                  |
| `/vscode-refactor-code`   | Opus   | Restructurer sous validation                    |
| `/vscode-release`         | Haiku  | Figer une version SemVer depuis le changelog cumulé |
| `/vscode-run-tests`       | Haiku  | Vérification exécutable                         |
| `/vscode-load-project`    | Sonnet | Charger un projet existant                      |
| `/vscode-generate-readme` | Sonnet | Générer README.md d'un projet existant          |
| `/vscode-save-session`    | Haiku  | Sauvegarder la session                          |
| `/vscode-show-state`      | Haiku  | État courant                                    |
| `/vscode-show-contract`   | Haiku  | Contrat architectural validé                    |
| `/vscode-save-memory`     | Haiku  | Persister dans la mémoire native                |

---

## Structure d'une extension générée

```
my-extension/
├── package.json              # Manifeste : engines.vscode, contributes, scripts
├── package.nls.json          # i18n du manifeste (si i18n) — + package.nls.fr.json
├── esbuild.js                # Bundler → dist/extension.js
├── tsconfig.json · eslint.config.mjs · .prettierrc · .vscodeignore
├── .vscode/                  # launch.json (F5) + tasks.json
├── CHANGELOG.md              # Miroir racine dérivé (versions publiées, exigé par vsce)
├── README.md
├── l10n/                     # bundle.l10n*.json (si i18n)
├── media/                    # Assets webview (si webview) : main.css, main.js
├── resources/                # Icône d'extension (128px)
├── docs/
│   ├── release/CHANGELOG.md  # Changelog canonique ([Unreleased] + versions)
│   ├── plans/                # Plans de création et de maintenance (NNN-type-slug.md)
│   └── specs/                # 01-scoping.md … 05-solution-design.md (langue utilisateur)
└── src/
    ├── extension.ts          # activate()/deactivate() — composition root
    ├── constants.ts          # Ids commandes/vues/settings (as const)
    ├── types.ts              # Result<T>, DTOs, union de messages webview
    ├── models/               # storage.ts · secrets.ts · configuration.ts · errors.ts · [entity].model.ts (+ sf-cli.ts si sf)
    ├── controllers/          # index.ts (registerAll) + [entity].controller.ts
    └── views/                # [entity]-tree.ts · status-bar.ts · webview/ (si webview)
```

Détail des rôles : `.claude/references/rules/architecture.md`.

### Versioning & changelog

Chaque extension générée porte une version SemVer et un changelog `docs/release/CHANGELOG.md` (format Keep a Changelog, rédigé en anglais). Les skills de maintenance (`add-feature`, `fix-issue`, `refactor-code`) accumulent leurs entrées sous `## [Unreleased]` ; `/vscode-release` les fige en un bloc de version daté et incrémente la source de version (`package.json`) ainsi que le miroir racine `CHANGELOG.md` exigé par vsce/marketplace (la source canonique reste `docs/release/CHANGELOG.md` ; `docs/**` est exclu du `.vsix`). La version n'est jamais incrémentée en silence. Voir `references/rules/versioning.md`.

---

## Points de vigilance

- `.claude/webview-ui.md` est la **seule** référence visuelle, et uniquement pour les webviews — ne pas chercher de palette ni de design-system.
- Sécurité (`.claude/references/rules/security.md`) non négociable — CSP+nonce webview, validation des entrées, secrets en `SecretStorage`, `spawn` args array.
- Les ids de commandes/vues/settings sont centralisés dans `src/constants.ts` — zéro id en dur ailleurs.
- Le contrat (`docs/specs/04-architect.md`) est verrouillé. Tout changement structurel passe par `/vscode-add-feature` ou le protocole de déclaration d'écart.
- `engines.vscode` et `@types/vscode` épinglés au même plancher conservateur — vérifier la version courante à la génération.
- Aucune ressource distante (CDN) dans une webview — tout est embarqué via `asWebviewUri`.
