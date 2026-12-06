# Guide complet : écrire les instructions d'un agent GitHub Copilot

> Version : décembre 2026 — basé sur la documentation officielle GitHub Docs et VS Code.
> L'écosystème Copilot évolue vite : vérifiez les liens en fin de document avant un déploiement en production.

---

## Sommaire

1. [Vue d'ensemble : les 9 leviers de personnalisation](#1-vue-densemble--les-9-leviers-de-personnalisation)
2. [Instructions globales du dépôt — `copilot-instructions.md`](#2-instructions-globales-du-dépôt--githubcopilot-instructionsmd)
3. [Instructions ciblées par chemin — `*.instructions.md`](#3-instructions-ciblées-par-chemin--githubinstructionsinstructionsmd)
4. [Instructions d'agent multi-outils — `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`](#4-instructions-dagent-multi-outils--agentsmd-claudemd-geminimd)
5. [Instructions personnelles et d'organisation](#5-instructions-personnelles-et-dorganisation)
6. [Agents personnalisés — `*.agent.md`](#6-agents-personnalisés--githubagentsagentmd)
7. [Fichiers de prompt réutilisables — `*.prompt.md`](#7-fichiers-de-prompt-réutilisables--githubpromptspromptmd)
8. [Agent Skills — `SKILL.md`](#8-agent-skills--githubskillsnomskillmd)
9. [Hooks — `.github/hooks/*.json`](#9-hooks--githubhooksjson)
10. [Environnement du cloud agent — `copilot-setup-steps.yml` et MCP](#10-environnement-du-cloud-agent--copilot-setup-stepsyml-et-mcp)
11. [Ordre de priorité et combinaison](#11-ordre-de-priorité-et-combinaison)
12. [Méthode de rédaction : écrire des instructions qui marchent](#12-méthode-de-rédaction--écrire-des-instructions-qui-marchent)
13. [Arborescence de référence complète](#13-arborescence-de-référence-complète)
14. [Modèles prêts à copier](#14-modèles-prêts-à-copier)
15. [Débogage et checklist finale](#15-débogage-et-checklist-finale)
16. [Sources](#16-sources)
17. [Exercice pratique : une équipe de 5 agents orchestrés](#17-exercice-pratique--une-équipe-de-5-agents-orchestrés)

---

## 1. Vue d'ensemble : les 9 leviers de personnalisation

Copilot ne se configure pas avec un seul fichier. Chaque levier répond à une question différente.

| # | Levier | Fichier / emplacement | Question à laquelle il répond | Chargement |
|---|--------|----------------------|-------------------------------|------------|
| 1 | Instructions globales | `.github/copilot-instructions.md` | « Que doit savoir Copilot sur ce projet, toujours ? » | Automatique, à chaque requête |
| 2 | Instructions par chemin | `.github/instructions/**/*.instructions.md` | « Quelles règles pour ce type de fichier / ce dossier ? » | Automatique si le fichier correspond au glob `applyTo` |
| 3 | Instructions d'agent | `AGENTS.md` (racine + sous-dossiers), `CLAUDE.md`, `GEMINI.md` | « Instructions portables entre Copilot, Claude, Codex… » | Automatique (selon l'outil) |
| 4 | Instructions perso / organisation | Paramètres GitHub.com, `~/.copilot/…` | « Mes préférences à moi / celles de toute l'entreprise » | Automatique |
| 5 | Agents personnalisés | `.github/agents/*.agent.md` | « Un rôle spécialisé avec ses propres outils » | Sélection manuelle ou invocation par un autre agent |
| 6 | Fichiers de prompt | `.github/prompts/*.prompt.md` | « Une tâche récurrente lancée par `/commande` » | Manuel (VS Code, Visual Studio) |
| 7 | Agent Skills | `.github/skills/<nom>/SKILL.md` | « Un savoir-faire + scripts, chargé seulement quand c'est utile » | À la demande, décidé par l'agent |
| 8 | Hooks | `.github/hooks/*.json` | « Exécuter un script avant/après une action de l'agent » | Événementiel (CLI, cloud agent, VS Code) |
| 9 | Environnement cloud | `.github/workflows/copilot-setup-steps.yml` + config MCP | « De quoi l'agent a besoin pour builder et tester ? » | Avant chaque tâche du cloud agent |

**Règle d'or de répartition :**

- Ce qui est **vrai tout le temps** → instructions globales (1) ou `AGENTS.md` (3).
- Ce qui dépend **du fichier touché** → instructions par chemin (2).
- Ce qui est **un rôle** (relecteur, architecte, testeur) → agent personnalisé (5).
- Ce qui est **une tâche ponctuelle répétable** → prompt (6) ou skill (7).
- Ce qui doit être **garanti, pas seulement demandé** → hook (8).

---

## 2. Instructions globales du dépôt — `.github/copilot-instructions.md`

### 2.1 Principe

Un fichier Markdown unique, placé dans le dossier `.github` à la racine du dépôt. Il est injecté dans le contexte de chaque requête faite dans ce dépôt. Pas de frontmatter YAML nécessaire.

### 2.2 Où il est pris en compte

- Copilot Chat dans VS Code, Visual Studio, JetBrains, Xcode, Eclipse et sur GitHub.com
- Copilot code review (relecture de PR)
- Copilot cloud agent (ex-« coding agent ») et Copilot CLI

C'est donc **le fichier le plus universel** : si vous n'en faites qu'un, faites celui-là.

### 2.3 Création

- **Manuelle** : créez `.github/copilot-instructions.md`.
- **Générée** : dans VS Code, tapez `/init` dans le Chat ; sur GitHub.com, depuis l'onglet Agents (`github.com/copilot/agents`), demandez au cloud agent de générer le fichier.

Conseil : générez une première version, puis **réécrivez-la vous-même**. Une version générée décrit souvent ce qui est évident dans le code et oublie ce qui ne l'est pas.

### 2.4 Contenu recommandé (dans cet ordre)

1. **Contexte du projet** — en 3 à 5 lignes : ce que fait l'application, pour qui.
2. **Stack technique** — langages, frameworks, versions.
3. **Structure du dépôt** — les dossiers clés et leur rôle.
4. **Commandes** — build, test, lint, lancement local. *Exactes et copiables.*
5. **Conventions de code** — nommage, patterns imposés, patterns interdits.
6. **Règles de test** — framework, où placer les tests, couverture attendue.
7. **Sécurité et limites** — ce que l'agent ne doit jamais faire.
8. **Définition de « terminé »** — ce qui doit être vrai avant de proposer un changement.

### 2.5 Exemple

```markdown
# Instructions Copilot — Plateforme FormIA

## Contexte
SaaS de génération de programmes de formation. Utilisateurs : organismes de formation belges et africains.
Interface en français. Code et commentaires en anglais.

## Stack
- Front : Next.js 15 (App Router), TypeScript strict, Tailwind CSS
- Back : API routes Next.js + Supabase (PostgreSQL, Auth, Storage)
- IA : appels LLM via `lib/llm/` uniquement

## Structure
- `app/` — routes et pages
- `components/ui/` — composants génériques, sans logique métier
- `lib/` — logique métier, clients API
- `supabase/migrations/` — migrations SQL (ne jamais modifier une migration existante)

## Commandes
- Installer : `pnpm install`
- Lancer : `pnpm dev`
- Tester : `pnpm test`
- Lint + types : `pnpm lint && pnpm typecheck`

## Conventions
- Composants React : fonctions fléchées, PascalCase, un composant par fichier.
- Pas de `any`. Utiliser `unknown` puis un type guard.
- Accès base de données uniquement via `lib/db/`. Jamais d'appel Supabase direct dans un composant.
- Textes visibles par l'utilisateur : passer par `lib/i18n/fr.ts`.

## Tests
- Vitest pour l'unitaire, Playwright pour l'E2E.
- Tout nouveau module dans `lib/` a un fichier `*.test.ts` à côté.

## Interdits
- Ne jamais committer de clé API, même de test.
- Ne pas ajouter de dépendance npm sans le justifier dans la description de PR.
- Ne pas modifier `supabase/migrations/` existantes : créer une nouvelle migration.

## Avant de considérer une tâche terminée
1. `pnpm lint && pnpm typecheck && pnpm test` passent.
2. Les nouveaux textes utilisateur sont en français et dans `fr.ts`.
3. La PR explique le *pourquoi*, pas seulement le *quoi*.
```

### 2.6 Inclure d'autres fichiers (Copilot CLI)

Dans `.github/copilot-instructions.md`, `AGENTS.md` ou `CLAUDE.md`, Copilot CLI accepte la syntaxe `@chemin/relatif.md` pour inclure un autre fichier (les références imbriquées sont suivies). Cette expansion **ne fonctionne pas** dans `GEMINI.md` ni dans les `*.instructions.md`.

### 2.7 Activer / désactiver

- VS Code : paramètre `github.copilot.chat.codeGeneration.useInstructionFiles`.
- Vérification : quand le fichier a été utilisé, il apparaît dans la liste **References** sous la réponse du Chat.

---

## 3. Instructions ciblées par chemin — `.github/instructions/**/*.instructions.md`

### 3.1 Principe

Plusieurs fichiers, chacun avec un **frontmatter YAML** qui indique à quels fichiers ils s'appliquent. Ils s'ajoutent aux instructions globales quand Copilot travaille sur un fichier correspondant.

### 3.2 Frontmatter

| Champ | Obligatoire | Rôle |
|-------|-------------|------|
| `applyTo` | Recommandé | Glob(s) des fichiers concernés. Plusieurs globs séparés par des virgules. `**` = tous les fichiers. |
| `description` | Recommandé | Description en langage naturel. Dans VS Code, sert aussi à la **correspondance sémantique** : l'instruction peut être chargée si la question porte sur le sujet décrit, même sans fichier ouvert. |
| `name` | Optionnel | Nom affiché dans l'interface (VS Code). |
| `excludeAgent` | Optionnel | Exclut un agent précis : `"code-review"` ou `"coding-agent"` (cloud agent). Utile pour des règles qui n'ont de sens que pour l'un des deux. |

### 3.3 Exemples

**Règles TypeScript / React**

```markdown
---
description: 'Standards React et TypeScript du front'
applyTo: '**/*.ts, **/*.tsx'
---

# Règles React / TypeScript

- Hooks personnalisés préfixés par `use`, placés dans `hooks/`.
- Props typées avec `type`, pas `interface`.
- Pas de `useEffect` pour dériver un état : calculer directement dans le rendu.
- Gestion d'erreur : `ErrorBoundary` au niveau de la route, jamais de `try/catch` silencieux.
```

**Règles pour les migrations SQL, exclues de la relecture de code**

```markdown
---
description: 'Écriture de migrations Supabase'
applyTo: 'supabase/migrations/**/*.sql'
excludeAgent: 'code-review'
---

- Une migration = un changement logique.
- Toujours écrire la migration inverse en commentaire en bas du fichier.
- Activer RLS sur toute nouvelle table et créer au moins une policy.
```

**Règles pour les tests**

```markdown
---
description: 'Conventions de tests unitaires'
applyTo: '**/*.test.ts, **/*.spec.ts'
---

- Structure Arrange / Act / Assert, séparée par une ligne vide.
- Un `describe` par fonction testée.
- Pas de dépendance au réseau : mocker `lib/llm/` avec `vi.mock`.
```

### 3.4 Organisation conseillée

```
.github/instructions/
├── frontend/
│   ├── react.instructions.md
│   └── accessibility.instructions.md
├── backend/
│   ├── api-routes.instructions.md
│   └── sql-migrations.instructions.md
├── testing.instructions.md
└── security.instructions.md        # applyTo: '**'
```

### 3.5 Support

Pris en charge par VS Code, Visual Studio, Copilot CLI, le cloud agent et la code review. Certains IDE (JetBrains, Xcode, Eclipse) ne lisent historiquement que `copilot-instructions.md` : vérifiez la matrice de fonctionnalités pour votre version.

---

## 4. Instructions d'agent multi-outils — `AGENTS.md`, `CLAUDE.md`, `GEMINI.md`

### 4.1 Pourquoi

`AGENTS.md` est un **format ouvert** partagé par plusieurs agents de code (Copilot, Codex, et d'autres). Si votre équipe utilise plusieurs assistants, un seul `AGENTS.md` évite de maintenir trois fichiers.

### 4.2 Règles de chargement (Copilot)

- `AGENTS.md` à la **racine** = instructions principales.
- `AGENTS.md` dans des **sous-dossiers** = instructions complémentaires, appliquées quand on travaille dans ce dossier (pratique en monorepo).
- Si `AGENTS.md` **et** `.github/copilot-instructions.md` existent tous deux à la racine, **les deux sont utilisés**.
- `CLAUDE.md` et `GEMINI.md` sont reconnus s'ils sont à la racine.
- Copilot CLI : la variable d'environnement `COPILOT_CUSTOM_INSTRUCTIONS_DIRS` (liste de dossiers séparés par des virgules) permet d'ajouter d'autres emplacements où chercher `AGENTS.md` et des `*.instructions.md`.

### 4.3 Stratégie recommandée

| Situation | Choix |
|-----------|-------|
| Équipe 100 % Copilot | `.github/copilot-instructions.md` + `.github/instructions/` |
| Équipe multi-agents (Copilot + Claude Code + Codex) | `AGENTS.md` comme source de vérité ; `copilot-instructions.md` court qui renvoie aux spécificités Copilot |
| Monorepo | `AGENTS.md` racine (règles communes) + un `AGENTS.md` par package |

**Attention aux contradictions** : si les deux fichiers coexistent, ne répétez pas les mêmes règles avec des formulations différentes. Un fichier = une responsabilité.

---

## 5. Instructions personnelles et d'organisation

### 5.1 Personnelles

| Où | Comment | S'applique à |
|----|---------|--------------|
| GitHub.com | Paramètres Copilot → instructions personnelles | Copilot Chat sur GitHub.com |
| Copilot CLI / VS Code (harness Copilot) | `~/.copilot/copilot-instructions.md` (général) et `~/.copilot/instructions/**/*.instructions.md` (modulaire) | Toutes vos sessions locales |
| JetBrains | Fichier `global-copilot-instructions.md` dans le dossier de config Copilot de l'IDE | Tous vos projets JetBrains |

Usage typique : langue de réponse, niveau de détail, style d'explication. **Pas** de règles de projet ici : elles ne seraient pas partagées avec l'équipe.

```markdown
Réponds en français.
Sois concis : code d'abord, explication ensuite en 3 lignes maximum.
Signale toujours les risques de sécurité, même si je ne les demande pas.
```

### 5.2 Organisation

Définies par un propriétaire d'organisation dans les paramètres Copilot de l'organisation. Prises en charge par Copilot Chat sur GitHub.com, la code review sur GitHub.com et le cloud agent.

Usage typique : règles de sécurité transverses, base de connaissances à utiliser, exigences de conformité (RGPD, AI Act).

---

## 6. Agents personnalisés — `.github/agents/*.agent.md`

### 6.1 Principe

Un agent personnalisé est un **profil** : un fichier Markdown avec un frontmatter YAML (identité, outils, modèle, serveurs MCP) et un corps qui contient le **prompt système** du rôle. L'utilisateur le choisit dans le menu déroulant des agents, l'assigne à une issue, ou un autre agent l'invoque comme sous-agent.

> Les anciens fichiers `.chatmode.md` sont remplacés par `.agent.md` : renommez-les.

### 6.2 Où les placer

| Niveau | Emplacement | Portée |
|--------|-------------|--------|
| Dépôt | `.github/agents/NOM.agent.md` | Ce dépôt |
| Organisation | `agents/NOM.md` dans le dépôt `.github` ou `.github-private` de l'organisation | Tous les dépôts de l'organisation |
| Entreprise | `agents/NOM.md` dans le `.github-private` désigné par l'entreprise | Toute l'entreprise |
| Utilisateur | `~/.copilot/agents/` | Vous seul |
| Format Claude | `.claude/agents/` (projet) ou `~/.claude/agents/` | Lu par VS Code au format Claude |

**Conflit de noms** : le nom du fichier (sans `.md` / `.agent.md`) sert d'identifiant. Le niveau le plus bas gagne : dépôt > organisation > entreprise.

### 6.3 Où ils fonctionnent

Cloud agent sur GitHub.com (onglet Agents, assignation d'issue, PR), VS Code, JetBrains, Eclipse, Xcode (préversion publique pour ces trois derniers), Copilot CLI et l'application GitHub Copilot.

### 6.4 Champs du frontmatter

**Champs communs (GitHub.com + IDE + CLI)**

| Champ | Type | Rôle |
|-------|------|------|
| `description` | chaîne, **obligatoire** | Ce que fait l'agent et quand l'utiliser. Sert aussi à l'invocation automatique. |
| `name` | chaîne | Nom affiché. Par défaut : le nom du fichier. |
| `tools` | liste ou chaîne CSV | Outils autorisés. Absent ou `["*"]` = tous. `[]` = aucun. Noms inconnus ignorés. |
| `model` | chaîne (ou liste ordonnée dans VS Code) | Modèle à utiliser. Absent = modèle par défaut. |
| `target` | `vscode` ou `github-copilot` | Restreint l'environnement. Absent = les deux. |
| `user-invocable` | booléen (défaut `true`) | `false` = l'agent n'apparaît pas dans le menu ; il n'est appelable que par un autre agent. |
| `disable-model-invocation` | booléen (défaut `false`) | `true` = l'agent ne peut pas être appelé automatiquement ; sélection manuelle uniquement. |
| `infer` | — | **Retiré.** Remplacé par les deux champs ci-dessus. |

**Champs spécifiques au cloud agent / GitHub.com**

| Champ | Rôle |
|-------|------|
| `mcp-servers` | Serveurs MCP propres à cet agent (ignoré par VS Code). |
| `metadata` | Paires clé/valeur d'annotation (ignoré par les IDE). |

**Champs spécifiques à VS Code** (ignorés sur GitHub.com)

| Champ | Rôle |
|-------|------|
| `argument-hint` | Texte d'aide affiché dans le champ de saisie. |
| `handoffs` | Boutons de passage de relais vers un autre agent après une réponse. |
| `agents` | Liste des sous-agents autorisés (`['*']` = tous, `[]` = aucun). Nécessite l'outil `agent` dans `tools`. |
| `model-policy` | `preferred` (l'utilisateur peut changer) ou `required`. |
| `reasoning-effort` | Effort de raisonnement initial, si le modèle le permet. |
| `skills` | Skills à charger d'office dans le contexte de l'agent. |
| `hooks` | Hooks actifs uniquement quand cet agent est sélectionné. |
| `github` | Configuration du serveur MCP GitHub (`toolsets`, `permissions`). |
| `include-custom-instructions`, `strict-tools-list`, `deferred-tool-loading` | Options fines sur le chargement des instructions et des outils. |

### 6.5 Alias d'outils (portables entre environnements)

| Alias | Équivalents reconnus | Effet |
|-------|---------------------|-------|
| `read` | Read, NotebookRead | Lire des fichiers |
| `edit` | Edit, MultiEdit, Write, NotebookEdit | Modifier des fichiers |
| `search` | Grep, Glob | Chercher dans le code |
| `execute` | shell, Bash, powershell | Lancer des commandes |
| `agent` | custom-agent, Task | Appeler d'autres agents |
| `web` | WebSearch, WebFetch | Web (non disponible pour le cloud agent) |
| `todo` | TodoWrite | Liste de tâches (non disponible pour le cloud agent) |

Outils MCP : `nom-du-serveur/nom-outil` ou `nom-du-serveur/*` pour tous les outils d'un serveur.

### 6.6 Limites

- Corps du prompt : **30 000 caractères maximum**.
- Versionnement : le cloud agent utilise la version du fichier au dernier commit de la branche ; une PR garde la même version du profil du début à la fin.

### 6.7 Exemples

**Relecteur en lecture seule**

```markdown
---
name: Relecteur sécurité
description: Relit le code pour détecter les failles de sécurité. À utiliser avant toute PR touchant l'authentification, les paiements ou les données personnelles.
tools: ['read', 'search']
---

Tu es un ingénieur sécurité applicative senior.

## Mission
Analyser les changements fournis et produire un rapport de risques. Tu ne modifies jamais de fichier.

## Méthode
1. Identifier les points d'entrée (routes API, formulaires, webhooks).
2. Vérifier pour chacun : validation des entrées, contrôle d'accès, gestion des secrets, journalisation.
3. Croiser avec le Top 10 OWASP.

## Format de sortie
Un tableau : | Gravité | Fichier:ligne | Problème | Correction proposée |
Gravités : Critique, Élevée, Moyenne, Faible. Trier de la plus grave à la moins grave.
Si aucun problème : le dire en une phrase, sans remplissage.
```

**Planificateur avec passage de relais (VS Code)**

```markdown
---
name: Planificateur
description: Produit un plan d'implémentation détaillé sans écrire de code.
tools: ['read', 'search', 'web']
handoffs:
  - label: Implémenter le plan
    agent: agent
    prompt: Implémente le plan ci-dessus, étape par étape, en lançant les tests après chaque étape.
    send: false
---

Tu es architecte logiciel. Tu ne modifies aucun fichier.

Pour chaque demande, produis :
1. Un résumé du besoin en 2 phrases.
2. Les fichiers à créer ou modifier, avec la raison.
3. Les étapes ordonnées, chacune testable isolément.
4. Les risques et questions ouvertes.
```

**Agent cloud avec serveur MCP et secret**

```markdown
---
name: analyste-donnees
description: Interroge la base analytique et produit des rapports SQL commentés.
tools: ['read', 'edit', 'search', 'warehouse/run_query']
mcp-servers:
  warehouse:
    type: 'local'
    command: 'npx'
    args: ['-y', '@exemple/warehouse-mcp']
    tools: ['run_query']
    env:
      WAREHOUSE_TOKEN: ${{ secrets.COPILOT_MCP_WAREHOUSE_TOKEN }}
---

Tu es analyste data. Toute requête SQL est en lecture seule (SELECT uniquement).
Chaque rapport commence par la question métier, puis la requête, puis l'interprétation.
```

Notes MCP pour le cloud agent :
- Le type `stdio` (Claude Code, VS Code) correspond à `local`.
- Variables : `$VAR`, `${VAR}`, `${VAR:-défaut}` partout ; `${{ secrets.NOM }}` et `${{ vars.NOM }}` uniquement dans le YAML d'agent.
- Seuls les secrets préfixés `COPILOT_MCP_` sont exposés à la configuration MCP.

**Orchestrateur avec sous-agents (VS Code)**

```markdown
---
name: Chef de projet
description: Découpe une fonctionnalité et délègue à des agents spécialisés.
tools: ['read', 'search', 'agent']
agents: ['Planificateur', 'Relecteur sécurité', 'testeur']
---

Pour chaque fonctionnalité :
1. Appelle Planificateur pour obtenir le plan.
2. Implémente toi-même ou délègue l'implémentation.
3. Appelle testeur pour écrire les tests manquants.
4. Appelle Relecteur sécurité avant de conclure.
Résume à la fin ce que chaque agent a produit.
```

Un sous-agent « technique » qui ne doit pas encombrer le menu :

```markdown
---
name: testeur
description: Écrit les tests unitaires manquants pour un module donné.
user-invocable: false
tools: ['read', 'edit', 'search', 'execute']
---
```

---

## 7. Fichiers de prompt réutilisables — `.github/prompts/*.prompt.md`

### 7.1 Principe

Un prompt « enregistré », lancé manuellement par `/nom-du-prompt` dans le Chat. Contrairement aux instructions, il n'est **jamais appliqué automatiquement**.

> **Point de vigilance (décembre 2026)** : dans VS Code, l'invocation des prompt files passe par le harness « Local », que la documentation VS Code annonce comme déprécié et retiré d'ici février 2027. Pour une tâche répétable pérenne et multi-outils, préférez une **Agent Skill** (section 8), invocable elle aussi par `/nom`.

### 7.2 Frontmatter

| Champ | Rôle |
|-------|------|
| `name` | Nom après `/`. Par défaut : nom du fichier. |
| `description` | Courte description. |
| `argument-hint` | Aide affichée dans le champ de saisie. |
| `agent` | `ask`, `agent`, `plan` ou nom d'un agent personnalisé. Si `tools` est défini, défaut = `agent`. |
| `model` | Modèle à utiliser. |
| `tools` | Outils autorisés (`serveur/*` pour un serveur MCP entier). |

### 7.3 Variables et références

- `${input:nom}` ou `${input:nom:texte indicatif}` — demande une valeur à l'utilisateur.
- `${selection}` — la sélection courante dans l'éditeur.
- Fichiers : lien Markdown `[normes](../instructions/react.instructions.md)` ou `#file:chemin`.
- Outils dans le corps : `#tool:nom-outil`.

**Priorité des outils** : outils du prompt > outils de l'agent référencé > outils par défaut.

### 7.4 Exemple

```markdown
---
name: nouveau-composant
description: Crée un composant React conforme aux conventions du projet
argument-hint: Nom du composant et rôle en une phrase
agent: agent
tools: ['read', 'edit', 'search']
---

Crée le composant `${input:nom:NomDuComposant}`.

1. Respecte [les règles React](../instructions/frontend/react.instructions.md).
2. Place-le dans `components/` sauf s'il est purement visuel (alors `components/ui/`).
3. Crée le fichier de test associé.
4. Ajoute une story si le dossier `stories/` existe.
```

Création rapide : dans VS Code, **Chat: New Prompt File**, ou `/create-prompt` dans le Chat.

---

## 8. Agent Skills — `.github/skills/<nom>/SKILL.md`

### 8.1 Principe

Une skill est un **dossier** : un `SKILL.md` (instructions) plus, si besoin, des scripts, références et modèles. Contrairement aux instructions, elle **n'occupe pas le contexte en permanence** : l'agent lit seulement le nom et la description, puis charge le contenu complet quand la tâche le justifie. C'est un **standard ouvert** (agentskills.io) également utilisé par Claude et Codex.

### 8.2 Où elles fonctionnent

Cloud agent et code review sur GitHub.com, Copilot CLI, application GitHub Copilot, mode agent de VS Code, Visual Studio et JetBrains (selon version).

### 8.3 Emplacements

| Type | Emplacements reconnus |
|------|----------------------|
| Projet | `.github/skills/`, `.claude/skills/`, `.agents/skills/` |
| Personnel | `~/.copilot/skills/`, `~/.claude/skills/`, `~/.agents/skills/` |

Un sous-dossier par skill, nom en minuscules avec tirets. Le fichier doit s'appeler exactement `SKILL.md`.

### 8.4 Frontmatter

| Champ | Obligatoire | Rôle |
|-------|-------------|------|
| `name` | Oui | Identifiant unique, minuscules + tirets, en général = nom du dossier. |
| `description` | Oui | **Ce que fait la skill ET quand l'utiliser.** C'est le seul texte que l'agent voit pour décider. |
| `license` | Non | Licence applicable. |
| `allowed-tools` | Non | Outils pré-approuvés : l'agent ne demandera pas de confirmation pour ceux-là. |

### 8.5 Structure type

```
.github/skills/notes-de-version/
├── SKILL.md
├── scripts/
│   └── collecter-commits.sh
├── references/
│   └── format-changelog.md
└── templates/
    └── release-notes.md
```

### 8.6 Exemple

```markdown
---
name: notes-de-version
description: Rédige les notes de version à partir des commits et PR fusionnées depuis le dernier tag. À utiliser quand on demande un changelog, des release notes ou un résumé de version.
allowed-tools: ['execute']
---

# Notes de version

## Étapes
1. Lance `scripts/collecter-commits.sh` depuis le dossier de la skill. Il renvoie les commits depuis le dernier tag au format JSON.
2. Classe chaque entrée : Nouveautés, Corrections, Changements cassants, Interne.
3. Ignore les commits `chore:` et `ci:` sauf s'ils modifient le comportement utilisateur.
4. Remplis `templates/release-notes.md`.

## Règles de rédaction
- Une ligne par changement, orientée utilisateur (« Vous pouvez maintenant… »).
- Les changements cassants en premier, avec la marche à suivre pour migrer.
- Voir `references/format-changelog.md` pour le format exact.
```

### 8.7 Installer des skills existantes

- Catalogue communautaire : `awesome-copilot.github.com/skills/`.
- GitHub CLI (préversion, v2.90.0+) : `gh skill install OWNER/REPO NOM-SKILL`.
- Copilot CLI : `copilot skill list`, `copilot skill add <fichier|URL|dossier>`, `/skills info NOM`.
- Invocation explicite : préfixer le nom de la skill par `/` dans le prompt.

### 8.8 Skill ou instruction ?

| Critère | Instruction | Skill |
|---------|-------------|-------|
| Toujours pertinent | ✅ | ❌ |
| Pertinent pour une tâche précise | ❌ (pollue le contexte) | ✅ |
| Contient des scripts | ❌ | ✅ |
| Long (procédure détaillée) | ❌ | ✅ |

---

## 9. Hooks — `.github/hooks/*.json`

### 9.1 Principe

Les instructions **demandent** ; les hooks **imposent**. Un hook exécute une commande à un moment précis du cycle de vie de l'agent : journaliser, bloquer une commande dangereuse, lancer un linter après chaque édition.

### 9.2 Où ils fonctionnent

- Copilot cloud agent : uniquement `.github/hooks/*.json` du dépôt cloné ; sous-ensemble d'événements ; seules les entrées `bash`/`command` sont exécutées ; réseau limité aux hôtes GitHub/Copilot sauf règle de pare-feu.
- Copilot CLI : en plus, `~/.copilot/hooks/*.json`, bloc `hooks` dans `.github/copilot/settings.json` (versionné) ou `settings.local.json` (local), `~/.copilot/settings.json`, hooks fournis par des plugins, et **hooks de politique** machine (`/etc/github-copilot/policy.d/*.json` sous Linux/macOS) que l'utilisateur ne peut pas désactiver.
- VS Code : pris en charge (paramètre `chat.useHooks`, espace de travail de confiance).
- Les noms d'événements s'écrivent en camelCase (`preToolUse`) ou PascalCase (`PreToolUse`), ce qui rend les fichiers compatibles avec Claude Code.

### 9.3 Événements principaux

| Événement | Moment | Usage typique |
|-----------|--------|---------------|
| `sessionStart` | Début de session | Journalisation, préparation |
| `userPromptSubmitted` | Envoi d'un prompt | Audit des demandes |
| `preToolUse` | Avant un outil | **Autoriser / refuser** une action |
| `postToolUse` | Après un outil | Lint, formatage, contrôle |
| `errorOccurred` | Erreur | Alerte, traçage |
| `sessionEnd` | Fin de session | Rapport, nettoyage |

La liste exacte et les payloads diffèrent entre CLI et cloud agent : consultez la référence des hooks.

### 9.4 Exemple

```json
{
  "version": 1,
  "hooks": {
    "sessionStart": [
      {
        "type": "command",
        "bash": "echo \"Session démarrée : $(date)\" >> logs/copilot-sessions.log"
      }
    ],
    "preToolUse": [
      {
        "type": "command",
        "bash": "./.github/hooks/scripts/bloquer-commandes-dangereuses.sh",
        "timeoutSec": 10
      }
    ],
    "postToolUse": [
      {
        "type": "command",
        "bash": "pnpm lint --fix --quiet || true"
      }
    ]
  }
}
```

Le script `preToolUse` lit le contexte JSON sur l'entrée standard et peut écrire sur la sortie standard un objet de décision (autoriser, refuser, demander) avec une raison. Gardez des **délais courts** : un hook lent bloque l'agent.

---

## 10. Environnement du cloud agent — `copilot-setup-steps.yml` et MCP

Le cloud agent travaille dans un environnement GitHub Actions éphémère. Des instructions parfaites ne servent à rien si l'agent ne peut pas installer les dépendances ni lancer les tests.

### 10.1 `copilot-setup-steps.yml`

- Emplacement : `.github/workflows/copilot-setup-steps.yml`, **sur la branche par défaut** (sinon il n'est pas déclenché).
- Doit contenir **un seul job nommé exactement `copilot-setup-steps`**.
- Seuls certains réglages du job sont pris en compte (étapes, `runs-on`, permissions, environnement, timeout…) ; les autres sont ignorés.
- La code review le réutilise par défaut ; un `copilot-code-review.yml` dédié permet de la configurer séparément.

```yaml
name: "Copilot Setup Steps"

on:
  workflow_dispatch:
  push:
    paths: [.github/workflows/copilot-setup-steps.yml]
  pull_request:
    paths: [.github/workflows/copilot-setup-steps.yml]

jobs:
  copilot-setup-steps:          # Nom obligatoire
    runs-on: ubuntu-latest
    permissions:
      contents: read
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "22"
          cache: "pnpm"
      - run: pnpm install --frozen-lockfile
```

Les déclencheurs `push`/`pull_request` sur le fichier lui-même permettent de vérifier dans l'onglet Actions qu'il s'exécute correctement.

### 10.2 Serveurs MCP au niveau du dépôt

Paramètres du dépôt → Copilot → Cloud agent → **MCP configuration** (JSON). Partagé par le cloud agent et la code review.

```json
{
  "mcpServers": {
    "sentry": {
      "type": "local",
      "command": "npx",
      "args": ["-y", "@sentry/mcp-server"],
      "tools": ["get_issue_details", "search_issues"],
      "env": {
        "SENTRY_TOKEN": "COPILOT_MCP_SENTRY_TOKEN"
      }
    }
  }
}
```

Limites à connaître :
- Seuls les **outils** MCP sont pris en charge (pas les resources ni les prompts MCP).
- Pas de serveurs distants authentifiés par OAuth.
- Secrets et variables : environnement `copilot` du dépôt, noms préfixés `COPILOT_MCP_`.
- Listez les outils précis plutôt que `"*"` : moins de surface d'attaque, moins de confusion pour l'agent.

### 10.3 Gouvernance

Protégez `copilot-setup-steps.yml`, `.github/agents/`, `.github/hooks/` et les instructions par des **rulesets** et un fichier **CODEOWNERS** : par défaut, toute personne avec un droit d'écriture peut les modifier, donc changer le comportement de l'agent.

---

## 11. Ordre de priorité et combinaison

Quand plusieurs sources s'appliquent, Copilot les **combine** (il ne choisit pas l'une contre l'autre). En cas de contradiction, l'ordre de priorité documenté est :

1. Instructions **personnelles** (les plus prioritaires)
2. Instructions **par chemin** (`*.instructions.md` correspondants)
3. Instructions **globales du dépôt** (`copilot-instructions.md`)
4. Instructions d'**agent** (`AGENTS.md`…)
5. Instructions d'**organisation** (les moins prioritaires)

Bonne pratique : **ne comptez pas sur la priorité pour arbitrer**. Les contradictions produisent des réponses instables. Relisez l'ensemble pour qu'aucune règle n'en contredise une autre.

Pour les agents personnalisés : dépôt > organisation > entreprise (le plus spécifique gagne). Pour MCP : configuration intégrée → profil d'agent → paramètres du dépôt, chaque niveau pouvant surcharger le précédent.

---

## 12. Méthode de rédaction : écrire des instructions qui marchent

### 12.1 Les 10 principes

1. **Court et dense.** Chaque ligne consomme du contexte à chaque requête. Visez 1 à 2 pages pour le fichier global. Tout ce qui est long et ponctuel va dans une skill.
2. **Impératif et vérifiable.** « Utiliser Vitest » plutôt que « on aime bien Vitest ». Une règle doit pouvoir être contrôlée en relisant le code.
3. **Dire le pourquoi des règles non évidentes.** « Pas d'appel Supabase dans les composants, car les policies RLS sont testées uniquement via `lib/db/` » : l'agent généralise mieux.
4. **Donner les commandes exactes.** L'agent cloud exécute ce que vous écrivez. `pnpm test` et non « lancer les tests ».
5. **Montrer, ne pas seulement décrire.** Un mini-exemple de code « bon / mauvais » vaut trois paragraphes.
6. **Écrire les interdits explicitement.** Les agents ont tendance à « bien faire » au-delà du demandé : ajouter des dépendances, refactorer, modifier des migrations.
7. **Définir « terminé ».** Liste de contrôle finale : tests verts, lint, documentation, description de PR.
8. **Une responsabilité par fichier.** Global = projet ; par chemin = technologie ; agent = rôle ; skill = procédure.
9. **Pas d'informations que le code donne déjà.** Inutile de lister toutes les dépendances du `package.json`.
10. **Versionner et relire comme du code.** Les instructions passent en PR, avec relecture.

### 12.2 Anti-patterns

| À éviter | Pourquoi | À la place |
|----------|----------|------------|
| « Écris du code propre et maintenable » | Vague, invérifiable | Règles concrètes (taille de fonction, nommage, patterns) |
| Copier le README entier | Bruit, contexte gaspillé | 5 lignes de contexte + liens |
| Instructions contradictoires entre fichiers | Comportement aléatoire | Une source de vérité par sujet |
| « Réponds toujours en JSON » dans le global | Casse le Chat, la review… | Le mettre dans un agent ou un prompt dédié |
| Règles dépendantes d'un outil externe que l'agent n'a pas | Échec silencieux | Ajouter l'outil (MCP, setup steps) ou retirer la règle |
| Secrets, URLs internes sensibles | Fuite possible dans les sorties | Variables `COPILOT_MCP_*`, jamais en clair |

### 12.3 Structure d'un prompt d'agent personnalisé

```markdown
Tu es [rôle précis + niveau d'expertise].

## Mission
[Ce que l'agent produit, en 1-2 phrases. Ce qu'il ne fait jamais.]

## Contexte
[Ce qu'il doit savoir du projet que les instructions globales ne disent pas.]

## Méthode
1. [Étape vérifiable]
2. [Étape vérifiable]
3. [Étape vérifiable]

## Règles
- [Règle impérative]
- [Interdit explicite]

## Format de sortie
[Structure exacte attendue : tableau, sections, longueur.]

## Quand t'arrêter / demander
[Cas où il doit poser une question plutôt que deviner.]
```

### 12.4 Écrire une bonne `description`

La `description` (agents, skills, instructions par chemin) est lue par l'agent pour **décider** d'utiliser l'élément. Elle doit contenir :

- **Ce que ça fait** (verbe d'action + objet).
- **Quand l'utiliser** (mots-clés que l'utilisateur emploiera vraiment).

Mauvais : `description: Aide pour les tests`
Bon : `description: Écrit les tests Vitest manquants pour un module de lib/. À utiliser quand on demande d'ajouter des tests, d'améliorer la couverture ou de tester une fonction.`

### 12.5 Tester ses instructions

1. Posez 5 à 10 demandes représentatives, avant et après la modification.
2. Vérifiez dans **References** (VS Code) que les bons fichiers sont chargés.
3. Pour le cloud agent : assignez une petite issue et lisez les logs de session.
4. Retirez toute règle qui ne change rien au résultat : elle coûte du contexte pour rien.

---

## 13. Arborescence de référence complète

```
mon-projet/
├── AGENTS.md                                  # Instructions portables (multi-agents)
├── .github/
│   ├── copilot-instructions.md                # Instructions globales Copilot
│   ├── instructions/
│   │   ├── frontend/react.instructions.md     # applyTo: '**/*.tsx'
│   │   ├── backend/api.instructions.md        # applyTo: 'app/api/**'
│   │   ├── sql-migrations.instructions.md     # excludeAgent: code-review
│   │   └── security.instructions.md           # applyTo: '**'
│   ├── agents/
│   │   ├── planificateur.agent.md
│   │   ├── relecteur-securite.agent.md
│   │   └── testeur.agent.md                   # user-invocable: false
│   ├── prompts/
│   │   └── nouveau-composant.prompt.md
│   ├── skills/
│   │   └── notes-de-version/
│   │       ├── SKILL.md
│   │       ├── scripts/collecter-commits.sh
│   │       └── templates/release-notes.md
│   ├── hooks/
│   │   ├── projet.json
│   │   └── scripts/bloquer-commandes-dangereuses.sh
│   ├── workflows/
│   │   └── copilot-setup-steps.yml
│   └── CODEOWNERS                             # Protège tout ce qui précède
└── packages/
    └── api/
        └── AGENTS.md                          # Règles propres au package (monorepo)
```

---

## 14. Modèles prêts à copier

### 14.1 `copilot-instructions.md` minimal

```markdown
# Instructions Copilot — [NOM DU PROJET]

## Contexte
[Ce que fait l'application, pour qui, en 3 lignes.]

## Stack
- [Langage + version]
- [Framework + version]
- [Base de données]

## Structure
- `[dossier]/` — [rôle]
- `[dossier]/` — [rôle]

## Commandes
- Installer : `[commande]`
- Tester : `[commande]`
- Lint : `[commande]`

## Conventions
- [Règle 1]
- [Règle 2]

## Interdits
- [Interdit 1]
- [Interdit 2]

## Définition de terminé
1. [Condition]
2. [Condition]
```

### 14.2 `*.instructions.md`

```markdown
---
description: '[Ce que couvrent ces règles]'
applyTo: '[glob1], [glob2]'
---

# [Titre]

- [Règle]
- [Règle]
```

### 14.3 `*.agent.md`

```markdown
---
name: [Nom affiché]
description: [Ce que fait l'agent. À utiliser quand ...]
tools: ['read', 'search']
---

Tu es [rôle].

## Mission
## Méthode
## Règles
## Format de sortie
```

### 14.4 `SKILL.md`

```markdown
---
name: [nom-en-minuscules]
description: [Ce que fait la skill. À utiliser quand ...]
---

# [Titre]

## Étapes
1.
2.

## Règles
-
```

### 14.5 Hook

```json
{
  "version": 1,
  "hooks": {
    "postToolUse": [
      { "type": "command", "bash": "[commande]", "timeoutSec": 30 }
    ]
  }
}
```

---

## 15. Débogage et checklist finale

### 15.1 « Copilot ignore mes instructions »

| Symptôme | Cause probable | Vérification |
|----------|----------------|--------------|
| Le fichier n'apparaît pas dans References | Mauvais chemin ou nom | `.github/copilot-instructions.md` exactement |
| Instructions par chemin non appliquées | Glob `applyTo` qui ne correspond pas | Tester le glob ; guillemets autour de la valeur |
| Ignorées par l'IDE JetBrains / Xcode | Fonction non prise en charge par l'IDE | Matrice de fonctionnalités Copilot |
| Agent introuvable dans le menu | Mauvais dossier, extension, ou `user-invocable: false` | `.github/agents/*.agent.md` |
| Skill jamais utilisée | `description` trop vague | Réécrire avec les mots de l'utilisateur |
| Cloud agent échoue au build | Dépendances non installées | `copilot-setup-steps.yml` sur la branche par défaut |
| Outil MCP indisponible | Secret mal préfixé ou OAuth | `COPILOT_MCP_*`, serveur local |
| Règle appliquée « parfois » | Contradiction entre deux fichiers | Relire toutes les sources (section 11) |
| Instructions désactivées | Paramètre IDE | `github.copilot.chat.codeGeneration.useInstructionFiles` |

VS Code : le panneau **Agent Debug Log** (menu `…` du Chat) affiche la découverte des fichiers et les erreurs de chargement.

### 15.2 Checklist avant mise en production

- [ ] `.github/copilot-instructions.md` existe, < 2 pages, avec commandes exactes
- [ ] Les règles spécifiques à une technologie sont dans `.github/instructions/` avec `applyTo`
- [ ] `AGENTS.md` présent si l'équipe utilise plusieurs agents, sans contradiction avec le reste
- [ ] Chaque agent a une `description` qui dit **quand** l'utiliser
- [ ] Chaque agent a la liste d'outils **minimale** nécessaire
- [ ] Les agents en lecture seule n'ont ni `edit` ni `execute`
- [ ] Les procédures longues sont des skills, pas des instructions
- [ ] `copilot-setup-steps.yml` passe en vert dans l'onglet Actions
- [ ] Les secrets MCP sont préfixés `COPILOT_MCP_` et absents des fichiers
- [ ] Les hooks critiques (sécurité) ont un délai court et sont testés
- [ ] CODEOWNERS / rulesets protègent `.github/agents`, `.github/hooks`, `.github/workflows/copilot-setup-steps.yml`
- [ ] 5 à 10 demandes test donnent le comportement attendu

---

## 16. Sources

Documentation officielle GitHub :
- Custom instructions (concepts et priorité) : https://docs.github.com/en/copilot/concepts/prompting-and-context/custom-instructions
- Instructions de dépôt dans l'IDE : https://docs.github.com/en/copilot/how-tos/configure-custom-instructions-in-your-ide/add-repository-instructions-in-your-ide
- Instructions dans Copilot CLI : https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
- Référence de configuration des agents personnalisés : https://docs.github.com/en/copilot/reference/custom-agents-configuration
- Créer des agents personnalisés (cloud agent) : https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/create-custom-agents
- Agent Skills : https://docs.github.com/en/copilot/concepts/customizations/agent-skills
- Créer des skills : https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/create-skills
- Hooks : https://docs.github.com/en/copilot/concepts/agents/hooks — référence : https://docs.github.com/en/copilot/reference/hooks-reference
- Environnement du cloud agent : https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/customize-the-agent-environment
- MCP pour le cloud agent : https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/configure-mcp-servers

Documentation VS Code :
- Référence des instructions : https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference
- Référence des fichiers d'agent : https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference
- Prompt files : https://code.visualstudio.com/docs/agent-customization/prompt-files
- Référence Agent Skills : https://code.visualstudio.com/docs/agents/reference/agent-skills-reference

Communauté :
- Awesome GitHub Copilot (exemples d'agents, instructions, skills) : https://awesome-copilot.github.com/
