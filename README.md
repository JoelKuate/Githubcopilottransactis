# GitHub Copilot — Formation pratique Transactis
 
Supports, exercices et guides de référence de la formation **GitHub Copilot** dispensée aux équipes de développement de Transactis.
 
Le dépôt couvre tout le parcours : les bases de l'IA, les commandes, la maîtrise des coûts, la personnalisation de Copilot (instructions, agents, skills, hooks, MCP), puis la pratique sur une petite application d'exercice.
 
> Tout le contenu d'exercice est **fictif**. Aucune donnée, aucun code ni aucun système de Transactis n'est utilisé.
 
---
 
## Contenu du dépôt
 
```text
.
├── README.md                                    Ce fichier
├── Support_Formation_124_Slides.html            Support de la journée (124 slides)
├── Guide-instructions-agent-GitHub-Copilot.md   Guide : écrire les instructions et les agents Copilot
├── guide-commandes-github-copilot-vscode.md     Aide-mémoire des commandes Copilot dans VS Code
├── guide-commandes-github-copilot-cli.md        Aide-mémoire de GitHub Copilot CLI
└── Exercice_Copilot_60_Etapes/
    ├── README.md                                Mode d'emploi de l'atelier
    ├── participant.html                         Feuille participant (60 étapes à remplir)
    ├── Jour2_100_Prompts_Developpeurs.html      100 prompts prêts à l'emploi, classés et filtrables
    └── codebase/                                Application d'exercice TaskBoard (HTML / CSS / JS)
```
 
| Fichier | À quoi il sert | Pour qui |
|---------|----------------|----------|
| `Support_Formation_124_Slides.html` | Support projeté pendant la journée. Navigation au clavier, export PDF. | Formateur, puis participants |
| `Exercice_Copilot_60_Etapes/participant.html` | Atelier progressif en 60 étapes, à remplir directement dans le navigateur, export PDF en fin de session. | Participants |
| `Exercice_Copilot_60_Etapes/codebase/` | TaskBoard, mini-application volontairement incomplète (un bug, plusieurs `TODO`, un fichier CSS à refactorer). C'est le terrain de jeu des exercices. | Participants |
| `Exercice_Copilot_60_Etapes/Jour2_100_Prompts_Developpeurs.html` | 100 prompts pour développeurs, structurés en six blocs, avec recherche et filtres. | Participants, après la formation |
| `Guide-instructions-agent-GitHub-Copilot.md` | Référence complète : `copilot-instructions.md`, `*.instructions.md`, `AGENTS.md`, agents personnalisés, prompt files, skills, hooks, `copilot-setup-steps.yml`, MCP, priorités, méthode de rédaction, modèles. | Tous |
| `guide-commandes-github-copilot-vscode.md` | Préfixes `/`, `@`, `#`, commandes du chat, autonomie de l'agent, outils du navigateur intégré, scénarios complets. | Utilisateurs de VS Code |
| `guide-commandes-github-copilot-cli.md` | Installation, configuration, permissions, agents et sous-agents, sessions, diagnostic de Copilot CLI. | Utilisateurs du terminal |
 
---
 
## Démarrage rapide
 
### Prérequis
 
- Un compte GitHub avec une licence Copilot active (fournie par l'organisation).
- **Visual Studio Code** avec l'extension **GitHub Copilot** (le chat est inclus).
- Un navigateur récent (Chrome, Edge ou Firefox).
- Optionnel : **GitHub Copilot CLI** pour la partie terminal.
 
Aucune installation de dépendance n'est nécessaire : TaskBoard fonctionne sans serveur ni étape de build.
 
### Récupérer le dépôt
 
```bash
git clone https://github.com/JoelKuate/Githubcopilottransactis.git
cd Githubcopilottransactis
```
 
Ou, sans Git : bouton **Code → Download ZIP** sur la page du dépôt.
 
### Participants
 
1. Ouvrez le dossier `Exercice_Copilot_60_Etapes/codebase/` dans VS Code.
2. Ouvrez `Exercice_Copilot_60_Etapes/codebase/index.html` dans votre navigateur pour voir l'application.
3. Ouvrez `Exercice_Copilot_60_Etapes/participant.html` dans un autre onglet et suivez les étapes.
4. En fin de session, cliquez sur **Exporter en PDF** (en haut à droite de la feuille) et remettez votre copie.
 
### Formateur
 
1. Ouvrez `Support_Formation_124_Slides.html` dans le navigateur et passez en plein écran (`F11`).
2. Naviguez avec les flèches du clavier.
3. Gardez `Guide-instructions-agent-GitHub-Copilot.md` et les deux aide-mémoire ouverts pour répondre aux questions de détail.
 
---
 
## Programme de la journée
 
| Horaire | Module | Contenu |
|---------|--------|---------|
| 09h00 – 09h30 | Fondamentaux | Notions d'IA et de LLM, panorama Copilot, gratuit et payant |
| 09h30 – 10h15 | Coûts et sobriété | AI Credits, tokens d'entrée et de sortie, bonnes pratiques d'optimisation |
| 10h15 – 11h15 | Fiche de référence | Variables `#`, participants `@`, commandes slash par IDE, raccourcis, modèles |
| 11h15 – 12h15 | Agents et écosystème avancé | Agent mode, cloud agent, sous-agents, MCP, skills, hooks, plugins, workflows agentiques |
| 12h15 – 13h15 | Pause déjeuner | |
| 13h15 – 14h00 | Personnalisation | `copilot-instructions.md`, `applyTo`, `AGENTS.md`, instructions d'organisation |
| 14h00 – 14h45 | Bien formuler sa demande | Prompt engineering, avant / après, demandes floues à reformuler |
| 14h45 – 15h00 | Sécurité | Règles d'usage, ce qu'il ne faut jamais coller, responsabilités |
| 15h00 – 17h30 | Pratique sur TaskBoard | Exercice guidé, 3 niveaux |
| 17h30 – 17h45 | Synthèse | Plan d'action individuel |
 
---
 
## L'atelier en 60 étapes
 
Session d'environ 4 h (4 h 30 avec les pauses), en trois niveaux :
 
| Niveau | Étapes | Durée | Thèmes |
|--------|--------|-------|--------|
| 🟢 Débutant | 1 – 20 | ~42 min | Installation, suggestions inline, Copilot Chat, variables `#`, commandes slash, premiers prompts |
| 🟡 Intermédiaire | 21 – 40 | ~91 min | Mode Edit et Agent multi-fichiers, nettoyage de code, `copilot-instructions.md`, `*.instructions.md`, prompt files, `AGENTS.md`, choix du modèle, qualité, sécurité |
| 🔴 Expert | 41 – 60 | ~112 min | Cloud agent, agents personnalisés, sous-agents, skills, MCP, plugins, hooks, workflows agentiques, gouvernance, Copilot CLI, projet final |
 
Détails et mode d'emploi : [`Exercice_Copilot_60_Etapes/README.md`](Exercice_Copilot_60_Etapes/README.md).
 
### TaskBoard, l'application d'exercice
 
Une petite application de gestion de tâches en HTML, CSS et JavaScript, sans framework :
 
- `index.html`, `task-detail.html`, `about.html` : les trois pages ;
- `css/` : six feuilles de styles, dont `legacy-styles.css`, volontairement mal écrite, à refactorer ;
- `js/app.js` : formatage de date (bug volontaire), création de carte de tâche, persistance `localStorage` à compléter ;
- `docs/` : architecture et checklist d'accessibilité, que Copilot doit apprendre à respecter.
 
Voir [`Exercice_Copilot_60_Etapes/codebase/README.md`](Exercice_Copilot_60_Etapes/codebase/README.md).
 
---
 
## Après la formation
 
Ordre de lecture conseillé pour continuer seul :
 
1. **`guide-commandes-github-copilot-vscode.md`** : à garder ouvert au quotidien.
2. **`Jour2_100_Prompts_Developpeurs.html`** : cherchez un prompt par tâche, adaptez-le, cochez ceux que vous avez essayés.
3. **`Guide-instructions-agent-GitHub-Copilot.md`** : pour configurer Copilot sur vos propres dépôts (instructions d'équipe, agents spécialisés, skills, hooks).
4. **`guide-commandes-github-copilot-cli.md`** : si vous travaillez beaucoup dans le terminal.
 
---
 
## Règles d'usage rappelées pendant la formation
 
- Ne jamais coller dans Copilot de secret, mot de passe, clé d'API, donnée client ou donnée personnelle.
- Relire et tester tout code proposé : la responsabilité du code reste celle du développeur.
- Respecter la politique Copilot définie par l'organisation (modèles autorisés, MCP autorisés, fonctionnalités activées).
- Préférer les instructions de dépôt versionnées aux consignes répétées à la main dans le chat.
 
---
 
## Sources officielles
 
- Documentation GitHub Copilot : https://docs.github.com/copilot
- Copilot dans VS Code : https://code.visualstudio.com/docs/copilot/overview
- Exemples communautaires (agents, instructions, skills) : https://awesome-copilot.github.com/
 
Les fonctionnalités de Copilot évoluent vite. Les supports reflètent l'état de la documentation à la date de la formation ; en cas de doute, la documentation officielle fait foi.
 
---
 
## Auteur
 
**Kuate Joël Parfait** — Digital House Company
Consultant et formateur en IA et data
www.digitalhousecompany.com · hello@dhcompany.pro · [LinkedIn](https://www.linkedin.com/in/joelparfaitkuate/)
 
