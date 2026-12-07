# Rétro-documentation COBOL avec GitHub Copilot

> Guide pratique pour reconstituer la documentation d'un patrimoine COBOL (programmes, copybooks, JCL, DB2/CICS) à l'aide de GitHub Copilot Chat et du mode agent.

---

## 1. De quoi parle-t-on ?

La **rétro-documentation** consiste à produire *a posteriori* la documentation d'un système existant à partir de son code source, lorsque la documentation d'origine est absente, obsolète ou dispersée.

Sur un patrimoine COBOL, l'enjeu est critique :

- les experts COBOL partent à la retraite et la connaissance métier est enfouie dans le code ;
- les règles de gestion (calculs, contrôles, cas particuliers) ne sont écrites nulle part ailleurs ;
- toute modernisation (migration Java/.NET, cloud, réécriture) commence par **comprendre ce que fait l'existant**.

GitHub Copilot ne remplace pas l'analyste : il **accélère la lecture**, propose une première version de la documentation, et l'humain valide.

| Sans Copilot | Avec Copilot |
|---|---|
| Lecture ligne à ligne de milliers de lignes | Explication par programme en quelques minutes |
| Dépendance à un expert COBOL disponible | Un développeur Java/Python peut comprendre le code |
| Documentation rédigée à la main | Brouillon Markdown généré, puis relu |
| Règles métier extraites au fil de l'eau | Extraction systématique et structurée |

---

## 2. Prérequis

### Outils
- **VS Code** (recommandé) avec les extensions **GitHub Copilot** et **GitHub Copilot Chat**
- Une extension de coloration COBOL (ex. *IBM Z Open Editor* ou *COBOL Language Support*)
- Optionnel : **GnuCOBOL** pour compiler et exécuter localement, ou un **GitHub Codespace**
- Une licence Copilot (Free, Pro, Business ou Enterprise — en entreprise, préférer Business/Enterprise pour les garanties de confidentialité)

### Préparer le code source
1. Extraire les sources du mainframe (programmes `.cbl`, copybooks `.cpy`, JCL `.jcl`, DDL DB2, maps CICS BMS).
2. **Convertir l'encodage EBCDIC → UTF-8** avant import (sinon caractères illisibles).
3. Organiser l'arborescence dans un dépôt Git :

```
mon-patrimoine-cobol/
├── .github/
│   ├── copilot-instructions.md        # Règles globales pour Copilot
│   ├── instructions/
│   │   └── cobol.instructions.md      # Règles spécifiques aux fichiers COBOL
│   └── prompts/
│       ├── inventaire.prompt.md
│       ├── doc-programme.prompt.md
│       ├── regles-metier.prompt.md
│       ├── dictionnaire-donnees.prompt.md
│       └── flux-jcl.prompt.md
├── src/
│   ├── cobol/        # Programmes (.cbl)
│   ├── copybooks/    # Copybooks (.cpy)
│   ├── jcl/          # Chaînes batch
│   └── sql/          # DDL DB2
└── docs/             # Documentation générée (sortie)
    ├── 00-inventaire.md
    ├── programmes/
    ├── regles-metier/
    ├── donnees/
    └── flux/
```

> ⚠️ **Toujours inclure les copybooks** : sans eux, Copilot ne voit pas la structure des données et invente.

---

## 3. Configurer Copilot pour le COBOL

### 3.1 Instructions globales — `.github/copilot-instructions.md`

Ce fichier est ajouté automatiquement à chaque requête Copilot Chat dans le dépôt.

```markdown
# Contexte du dépôt
Ce dépôt contient un patrimoine COBOL mainframe (IBM z/OS) : programmes batch,
transactions CICS, accès DB2 et fichiers VSAM/séquentiels.
L'objectif est la RÉTRO-DOCUMENTATION, pas la modification du code.

# Règles
- Ne modifie JAMAIS les fichiers dans src/. Écris uniquement dans docs/.
- Rédige la documentation en français, au format Markdown.
- Cite toujours le programme, le paragraphe et les numéros de ligne sources.
- Si une information n'est pas visible dans le code (copybook manquant,
  sous-programme absent), écris "NON DÉTERMINÉ – à vérifier" au lieu de supposer.
- Distingue clairement : logique technique / règle métier / hypothèse.
- Utilise Mermaid pour les diagrammes (flowchart, sequenceDiagram).
- Conserve les noms COBOL d'origine (WS-MONTANT-TTC) et ajoute un libellé métier.
```

### 3.2 Instructions spécifiques — `.github/instructions/cobol.instructions.md`

```markdown
---
applyTo: "src/**/*.cbl,src/**/*.cpy"
---
- Lis les 4 divisions : IDENTIFICATION, ENVIRONMENT, DATA, PROCEDURE.
- Résous les COPY en ouvrant le copybook correspondant dans src/copybooks/.
- Pour les niveaux 88, documente chaque condition comme une valeur métier.
- Interprète les PIC (ex. PIC S9(7)V99 COMP-3 = montant signé, 7 entiers,
  2 décimales, packed decimal).
- Repère les CALL (sous-programmes), EXEC SQL (DB2), EXEC CICS (transactionnel).
```

---

## 4. La démarche en 6 étapes

```mermaid
flowchart LR
    A[1. Inventaire] --> B[2. Cartographie<br/>des dépendances]
    B --> C[3. Doc par<br/>programme]
    C --> D[4. Extraction<br/>règles métier]
    D --> E[5. Dictionnaire<br/>de données]
    E --> F[6. Validation<br/>humaine]
    F -.corrections.-> C
```

### Étape 1 — Inventaire du patrimoine

Ouvrir Copilot Chat en **mode Agent** et lancer :

```text
Analyse le dossier src/ et produis docs/00-inventaire.md contenant :
- la liste des programmes COBOL avec leur PROGRAM-ID, nombre de lignes et
  type (batch, CICS, sous-programme) ;
- la liste des copybooks et les programmes qui les utilisent ;
- la liste des JCL et les programmes qu'ils exécutent ;
- les tables DB2 et fichiers manipulés.
Présente le tout sous forme de tableaux Markdown.
```

### Étape 2 — Cartographie des dépendances

```text
À partir de l'inventaire, génère docs/01-cartographie.md avec un diagramme
Mermaid montrant : JCL → programmes → sous-programmes (CALL) → tables/fichiers.
Identifie les programmes "pivots" (les plus appelés) et les programmes orphelins.
```

### Étape 3 — Documentation programme par programme

Sélectionner le fichier `.cbl` ouvert, puis utiliser le prompt réutilisable (voir §5) ou :

```text
#file:src/cobol/CALCFACT.cbl #file:src/copybooks/FACTURE.cpy
Documente ce programme dans docs/programmes/CALCFACT.md avec :
1. Objectif fonctionnel (en 3 phrases, pour un non-informaticien)
2. Entrées / sorties (fichiers, tables, paramètres LINKAGE)
3. Enchaînement des paragraphes (diagramme Mermaid)
4. Traitements principaux, paragraphe par paragraphe
5. Gestion des erreurs et codes retour
6. Points d'attention (code mort, GO TO, valeurs en dur)
```

> 💡 Astuce : utilisez `/explain` sur un paragraphe isolé quand un bloc est obscur, en précisant votre profil (« Je suis développeur Java, explique-moi ce code »).

### Étape 4 — Extraction des règles métier

C'est l'étape à plus forte valeur ajoutée.

```text
Extrais toutes les règles de gestion du programme CALCFACT.
Pour chaque règle, donne :
| ID | Règle en langage métier | Condition COBOL | Paragraphe | Lignes |
Exemple attendu :
| RG-001 | Remise de 5 % si client fidèle depuis plus de 3 ans | IF WS-ANCIENNETE > 3 | 2100-CALC-REMISE | 245-252 |
Ne formule aucune règle qui n'est pas explicitement dans le code.
```

### Étape 5 — Dictionnaire de données

```text
À partir des copybooks de src/copybooks/, produis docs/donnees/dictionnaire.md :
| Zone COBOL | Libellé métier proposé | Type (PIC) | Longueur | Valeurs 88 | Utilisée par |
Signale les zones REDEFINES et OCCURS DEPENDING ON.
```

### Étape 6 — Validation humaine

Voir §7. **Aucune documentation générée n'est publiée sans relecture.**

---

## 5. Prompt files réutilisables

Les *prompt files* (`.github/prompts/*.prompt.md`) se déclenchent dans le chat en tapant `/nom-du-prompt`. Ils garantissent que toute l'équipe produit une documentation au même format.

### `.github/prompts/doc-programme.prompt.md`

```markdown
---
description: "Rétro-documente un programme COBOL au format standard"
agent: agent
---
Tu es un analyste mainframe senior chargé de la rétro-documentation.

Documente le programme COBOL actuellement ouvert (${file}).
Ouvre tous les copybooks référencés par des instructions COPY.

Crée le fichier docs/programmes/${fileBasenameNoExtension}.md en suivant
EXACTEMENT ce plan :

# ${fileBasenameNoExtension}
## 1. Fiche d'identité
| Élément | Valeur |  (PROGRAM-ID, type, lignes, auteur/date si présents)
## 2. Objectif fonctionnel
## 3. Entrées / Sorties
## 4. Dépendances (CALL, COPY, SQL, CICS)
## 5. Logique de traitement (diagramme Mermaid + description)
## 6. Règles de gestion (tableau RG-xxx)
## 7. Gestion des erreurs
## 8. Dette technique et points d'attention
## 9. Questions ouvertes (ce qui reste NON DÉTERMINÉ)

Ne modifie pas le code source.
```

> Selon la version de VS Code, l'en-tête peut utiliser `mode: agent` au lieu de `agent: agent`.

### `.github/prompts/flux-jcl.prompt.md`

```markdown
---
description: "Documente une chaîne batch JCL"
agent: agent
---
Analyse le JCL ouvert (${file}) et produis docs/flux/${fileBasenameNoExtension}.md :
- tableau des STEP (nom, programme EXEC, conditions COND/IF, fichiers DD) ;
- diagramme Mermaid du séquencement ;
- fichiers créés, lus, supprimés (DISP) ;
- points de reprise en cas d'abend.
```

---

## 6. Modèle de livrable (exemple de sortie)

```markdown
# CALCFACT — Calcul des factures mensuelles

## 1. Fiche d'identité
| Élément | Valeur |
|---|---|
| PROGRAM-ID | CALCFACT |
| Type | Batch |
| Lignes | 1 248 |
| Appelé par | JCL FACTMENS (STEP020) |

## 2. Objectif fonctionnel
Calcule le montant des factures mensuelles de chaque client actif,
applique les remises de fidélité et écrit le fichier de facturation.

## 6. Règles de gestion
| ID | Règle | Condition | Paragraphe | Lignes |
|---|---|---|---|---|
| RG-001 | Remise 5 % si ancienneté > 3 ans | IF WS-ANCIENNETE > 3 | 2100-CALC-REMISE | 245-252 |
| RG-002 | Facture non émise si montant < 1 € | IF WS-MT-TTC < 1 | 3000-ECRITURE | 310-315 |

## 9. Questions ouvertes
- Sous-programme `TXTVA01` absent du dépôt : calcul de TVA NON DÉTERMINÉ.
```

---

## 7. Contrôle qualité : ne pas croire Copilot sur parole

Copilot produit des réponses **non déterministes** et peut halluciner, surtout sur le COBOL. Checklist de relecture :

- [ ] Chaque règle métier renvoie à des **numéros de ligne vérifiables**
- [ ] Les **PIC COMP-3 / COMP / signes** sont correctement interprétés
- [ ] Les **REDEFINES** ne sont pas confondus avec des zones distinctes
- [ ] Les **GO TO** et `PERFORM THRU` sont correctement suivis dans le diagramme
- [ ] Aucun comportement n'est « supposé » pour un sous-programme absent
- [ ] Un **expert métier** a validé les règles de gestion (pas seulement un développeur)
- [ ] Quand c'est possible, la doc est confrontée à une **exécution réelle** (GnuCOBOL + jeu de test)

### Technique de validation croisée
Demander à Copilot de **générer des cas de test** à partir de la documentation, puis les exécuter sur le programme réel : si le résultat diverge, la documentation est fausse.

```text
À partir de docs/programmes/CALCFACT.md, propose un plan de test
(TESTPLAN.md) couvrant chaque règle RG-xxx avec données d'entrée
et résultat attendu.
```

---

## 8. Limites et pièges connus

| Piège | Conséquence | Parade |
|---|---|---|
| Copybooks manquants | Structures de données inventées | Toujours livrer les copybooks avec les programmes |
| Fichiers en EBCDIC | Code illisible | Convertir en UTF-8 avant import |
| Programmes très longs (> 5 000 lignes) | Contexte saturé, analyse partielle | Documenter section par section / paragraphe par paragraphe |
| Code mort | Règles documentées mais jamais exécutées | Croiser avec les JCL et l'analyse d'appels |
| Logique dans le JCL ou les paramètres | Règles invisibles dans le COBOL | Documenter aussi JCL, PROC, cartes SYSIN |
| Code confidentiel (banque, assurance) | Risque de fuite | Copilot Business/Enterprise, politique de rétention, validation DSI/DPO |

---

## 9. Organisation d'un projet de rétro-documentation

1. **Pilote** : 3 à 5 programmes représentatifs, pour calibrer les prompts.
2. **Industrialisation** : prompt files partagés, gabarit unique, revue par paires.
3. **Priorisation** : commencer par les programmes pivots et ceux concernés par la modernisation.
4. **Versionner** la documentation dans Git, à côté du code (docs-as-code).
5. **Mesurer** : % de programmes documentés, nombre de règles extraites, nombre de « questions ouvertes » résolues.

---

## 10. Ce qu'il faut retenir

- Copilot est un **accélérateur de lecture**, pas une source de vérité.
- La qualité dépend de **trois leviers** : contexte complet (copybooks), instructions claires (`copilot-instructions.md`), prompts standardisés (`.prompt.md`).
- La valeur se trouve dans les **règles métier extraites et validées**, pas dans le commentaire du code.
- La rétro-documentation est la **première étape de toute modernisation** : on ne migre bien que ce que l'on comprend.

---

### Références
- GitHub Docs — *Documenting legacy code* : https://docs.github.com/en/copilot/tutorials/copilot-chat-cookbook/documenting-code/documenting-legacy-code
- GitHub Docs — *Explaining legacy code* : https://docs.github.com/en/copilot/tutorials/copilot-cookbook/document-code/explain-legacy-code
- GitHub Docs — *Modernizing legacy code with GitHub Copilot* : https://docs.github.com/en/copilot/tutorials/modernize-legacy-code
- GitHub Docs — *Prompt files* : https://docs.github.com/en/copilot/concepts/prompting-and-context/prompt-files
- GitHub Blog — *How GitHub Copilot and AI agents are saving legacy systems* : https://github.blog/ai-and-ml/github-copilot/how-github-copilot-and-ai-agents-are-saving-legacy-systems/
- Awesome Copilot (exemples communautaires) : https://awesome-copilot.github.com
