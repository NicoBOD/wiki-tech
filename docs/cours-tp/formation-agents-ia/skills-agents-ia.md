---
title: "Les skills des agents IA : apprendre un savoir-faire à son agent"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - skills
  - claude-code
  - codex
difficulty: débutant
os: Indépendant du système
status: publié
---

<!-- ============================================================ -->
<!-- ⚠️ RAPPEL IMPORTANT :                                          -->
<!-- Pensez TOUJOURS à ajouter une entrée dans le fichier d'index  -->
<!-- (index.md) du dossier correspondant (ex: docs/cloud/index.md) -->
<!-- afin de référencer ce nouvel article et permettre aux         -->
<!-- visiteurs de le trouver et de cliquer dessus !                -->
<!-- ============================================================ -->

# Les skills des agents IA

!!! abstract "Résumé"
    Une **skill** (en français : une « compétence ») est une fiche de savoir-faire que l'on donne à un agent IA : comment rédiger vos devis, comment créer une présentation à vos couleurs, comment trier vos factures… L'agent ne la lit que lorsqu'il en a besoin.

    Cet article explique ce qu'est une skill, comment elle est construite, comment l'agent la choisit au bon moment, où en trouver, en quoi elle diffère d'un prompt, d'un connecteur MCP ou de la mémoire, et pourquoi il faut rester prudent avec les skills téléchargées sur Internet.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 25 min de lecture |
| Module | Les super-pouvoirs des agents, du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Installer une skill officielle dans l'application Claude (paramètres > Skills) et l'utiliser
- Créer sa première skill « rédiger un devis à mon format » (dossier + SKILL.md) et la tester dans Claude Code
- Installer la même skill dans Codex, Antigravity et Kilo Code (dossiers de skills de chaque outil)
- Synchroniser ses skills avec Skillshare et un dépôt GitHub privé
- Lire et auditer une skill téléchargée avant de l'installer (repérer les scripts)
-->

---

## Pourquoi parler de skills ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre IA refait toujours vos devis n'importe comment ? Il lui manque une skill. »
- « Une IA brillante qui ne connaît pas vos habitudes, c'est un stagiaire génial… le premier jour. »
- « Arrêtez de réexpliquer les mêmes consignes à ChatGPT chaque semaine. »
Message clé : une skill permet d'expliquer une fois pour toutes à un agent comment VOUS faites une tâche.
-->

Un agent IA sait beaucoup de choses en général, mais il ne sait rien de **vos** habitudes : le format de vos devis, les couleurs de votre entreprise, la façon dont vous rangez vos factures, le ton de vos publications.

Sans skill, vous devez réexpliquer tout cela **à chaque conversation** : « Mets le logo en haut à droite, la TVA à 20 %, une ligne par prestation, la mention des pénalités de retard en bas… ». C'est long, et on finit toujours par oublier une consigne.

Avec une skill, vous écrivez ces consignes **une seule fois**, dans une fiche. Ensuite, chaque fois que vous demandez « Fais-moi un devis pour M. Durand », l'agent retrouve la fiche et l'applique tout seul.

!!! info "Analogie"
    Imaginez un nouveau collègue très doué mais qui vient d'arriver. Le premier jour, vous lui donnez un classeur de **fiches pratiques** : « Comment on fait un devis ici », « Comment on répond à une réclamation », « Comment on prépare la paie ». Il ne lit pas tout le classeur d'un coup : il ouvre la bonne fiche quand la situation se présente. Les skills sont ce classeur.

## Une skill, c'est quoi concrètement ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Une skill, c'est juste… un dossier. Je vous montre. »
- « Le super-pouvoir de votre agent tient dans un simple fichier texte. »
- « Pas besoin de savoir coder pour créer une skill. »
Message clé : une skill est un dossier contenant un fichier SKILL.md (les consignes) et, si besoin, des modèles et des scripts.
-->

Techniquement, une skill est un **dossier** rangé dans un endroit que l'agent connaît. Ce dossier contient au minimum un fichier texte nommé `SKILL.md`, et éventuellement d'autres fichiers utiles.

```text
devis-entreprise/                 ← le dossier de la skill
├── SKILL.md                      ← les consignes (obligatoire)
├── modele-devis.docx             ← un modèle à remplir (facultatif)
├── conditions-generales.md       ← un texte de référence (facultatif)
└── scripts/
    └── calculer-totaux.py        ← un petit programme (facultatif)
```

### Le fichier SKILL.md

Le fichier `SKILL.md` est écrit en **Markdown**, un format de texte très simple (des `#` pour les titres, des `-` pour les listes). Il commence par un court en-tête, encadré par deux lignes `---`, qui donne :

- un **nom** (`name`), en minuscules avec des tirets, identique au nom du dossier ;
- une **description** (`description`) qui dit **quand** utiliser la skill.

Puis viennent les consignes détaillées, en langage courant.

```markdown title="SKILL.md"
---
name: devis-entreprise
description: Rédige un devis au format de l'entreprise Durand Rénovation.
  À utiliser dès que l'utilisateur demande un devis, une estimation ou un chiffrage.
---

# Rédiger un devis Durand Rénovation

- Partir du modèle `modele-devis.docx`.
- Une ligne par prestation : désignation, quantité, unité, prix unitaire HT.
- TVA à 5,5 % pour les travaux de rénovation énergétique éligibles, 10 % pour les autres travaux dans un logement de plus de deux ans, 20 % sinon.
- Calculer les totaux avec `scripts/calculer-totaux.py` (ne pas calculer de tête).
- Ajouter en bas les conditions de `conditions-generales.md`.
- Validité du devis : 30 jours.
- Enregistrer en PDF sous le nom `devis-AAAA-MM-JJ-nom-client.pdf`.
```

!!! tip "Pas besoin de savoir programmer"
    La plupart des skills ne contiennent **que du texte**. Les scripts sont un bonus pour les tâches où l'agent doit être parfaitement exact (calculs, conversions de fichiers). Vous pouvez même demander à votre agent : « Crée-moi une skill à partir de ce que je viens de t'expliquer ».

## Ce que peut contenir une skill

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre charte graphique, vos modèles, vos procédures : tout peut tenir dans une skill. »
- « Une skill peut même contenir un programme que l'agent lance pour vous. »
Message clé : une skill regroupe des consignes, des modèles, des documents de référence et parfois des scripts.
-->

| Élément | À quoi il sert | Exemple |
|---|---|---|
| **Consignes** (`SKILL.md`) | Dire à l'agent comment faire, étape par étape | « Toujours vouvoyer le client » |
| **Modèles** | Partir d'un document déjà mis en forme | Un modèle Word, PowerPoint, Excel |
| **Documents de référence** | Donner des informations à respecter | Charte graphique, grille tarifaire, FAQ |
| **Exemples** | Montrer un résultat réussi | Trois publications LinkedIn qui ont bien marché |
| **Scripts** | Faire une opération exacte et répétable | Calculer une TVA, redimensionner des images |

## Comment l'agent choisit la bonne skill au bon moment

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre agent peut avoir 100 skills sans être ralenti. Voici l'astuce. »
- « L'agent ne lit pas toutes ses fiches : il lit juste les titres. »
Message clé : l'agent ne lit que le nom et la description de chaque skill, puis ouvre la fiche complète seulement quand votre demande correspond.
-->

Un agent a une **mémoire de travail limitée** (on parle de *fenêtre de contexte*, voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md)). S'il devait lire toutes ses skills en entier à chaque message, il serait vite saturé.

Les skills fonctionnent donc en **trois temps**, ce qu'on appelle le *chargement progressif* :

1. **Au démarrage**, l'agent lit seulement le **nom et la description** de chaque skill installée. Quelques lignes chacune : c'est le sommaire du classeur.
2. **Quand vous faites une demande**, l'agent compare votre demande aux descriptions. « Fais-moi un devis » correspond à la description de `devis-entreprise`.
3. **Il ouvre alors la fiche complète** (`SKILL.md`), puis, si la fiche le demande, le modèle, le document de référence ou le script.

![Chargement d'une skill à la demande : au démarrage, l'agent ne lit que le nom et la description de chaque skill installée (devis, présentation, factures, publication) ; quand l'utilisateur demande un devis, l'agent reconnaît la skill devis, ouvre son fichier SKILL.md complet puis ses modèles et scripts, et produit le devis au bon format](images/skills-agents-ia/schema-chargement-skill.svg){ loading=lazy }
/// caption
L'agent lit le sommaire de toutes ses skills, mais n'ouvre que la fiche utile.
///

!!! tip "La description est la partie la plus importante"
    Si la description est vague (« skill utile pour les documents »), l'agent ne saura pas quand l'utiliser. Une bonne description dit **quoi** et **quand** : « Rédige un devis au format de l'entreprise. À utiliser dès que l'utilisateur demande un devis, une estimation ou un chiffrage. »

On peut aussi appeler une skill **explicitement**, par exemple en tapant `/devis-entreprise` dans certains outils (comme Claude Code), ou en écrivant « utilise la skill devis ».

## Des exemples de skills pour tous les jours

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 4 skills qui vont vous faire gagner des heures chaque semaine. »
- « Votre IA peut faire vos devis, vos présentations et trier vos factures. Il suffit de lui apprendre une fois. »
Message clé : toute tâche que vous faites souvent, toujours de la même façon, peut devenir une skill.
-->

!!! example "Rédiger un devis dans votre format"
    Un artisan décrit ses chantiers à l'oral ou en quelques lignes. L'agent remplit le modèle de devis, applique la bonne TVA, calcule les totaux avec le script, ajoute les mentions légales et enregistre le PDF avec le bon nom.

!!! example "Créer un PowerPoint à votre charte"
    Une association veut ses présentations toujours aux mêmes couleurs, avec le logo, la même police et une diapositive de fin avec les contacts. La skill contient le modèle PowerPoint et la charte graphique. Il suffit de demander : « Prépare 8 diapositives sur le bilan de l'année ».

!!! example "Trier et renommer des factures"
    Un indépendant dépose ses factures PDF en vrac dans un dossier. La skill explique comment lire le fournisseur, la date et le montant, renommer chaque fichier `AAAA-MM-JJ-fournisseur-montant.pdf`, le ranger dans le bon sous-dossier et compléter un tableau récapitulatif pour le comptable.

!!! example "Publier un article ou un post"
    Une créatrice de contenu veut que ses articles respectent toujours la même structure : titre accrocheur, introduction courte, intertitres, appel à l'action, hashtags. La skill contient ses règles de style et trois exemples réussis.

D'autres idées : répondre aux avis clients avec le bon ton, préparer un compte rendu de réunion selon votre plan habituel, créer une fiche produit pour une boutique en ligne, rédiger une annonce immobilière, préparer une fiche de révision pour un examen.

## Où trouver des skills ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Il existe déjà des centaines de skills toutes prêtes. Voici où les trouver. »
- « Avant de créer votre skill, vérifiez qu'elle n'existe pas déjà. »
Message clé : on trouve des skills officielles, des catalogues et des skills partagées par la communauté, mais on peut aussi créer les siennes.
-->

### Les skills officielles

Les éditeurs proposent des skills prêtes à l'emploi. Anthropic publie par exemple des skills pour créer ou modifier des documents Word, PowerPoint, Excel et PDF, utilisables dans l'application Claude et dans Claude Code. Dans l'application Claude, elles s'activent depuis les **paramètres** (l'exécution de code doit être activée).

### Les catalogues et marketplaces

Plusieurs outils proposent des **catalogues** (on dit souvent *marketplaces*, même quand c'est gratuit) où l'on installe des skills, parfois regroupées dans des *plugins* avec d'autres éléments. Claude Code permet par exemple d'ajouter des catalogues de plugins, et GitHub propose depuis 2026 la commande `gh skill` pour installer et gérer des skills depuis des dépôts GitHub.

### La communauté

Beaucoup de développeurs partagent leurs skills sur **GitHub** (une plateforme de partage de code, voir [Installer et configurer Git](../../logiciels/installer-configurer-git-versionner-projets.md)). On y trouve des listes du type « awesome skills » qui recensent des centaines de skills par thème.

### Vos propres skills

Les skills les plus utiles sont souvent **les vôtres**, parce qu'elles décrivent votre façon de travailler. Le plus simple : faire une tâche une fois avec l'agent, corriger ce qui ne va pas, puis lui dire « Transforme ce qu'on vient de faire en skill ».

## Un format ouvert, repris par presque tous les agents

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Une skill écrite pour Claude fonctionne aussi dans Codex et Antigravity. »
- « Bonne nouvelle : vos skills ne sont pas prisonnières d'une seule IA. »
Message clé : le format des skills est un standard ouvert ; une même skill peut servir dans de nombreux agents.
-->

Le format des skills a été lancé par **Anthropic** pour Claude en octobre 2025, puis publié comme **standard ouvert** (*Agent Skills*) en décembre 2025. Un standard ouvert, c'est une règle commune que tout le monde a le droit d'utiliser gratuitement, comme le format PDF ou les prises électriques normalisées.

Résultat : en décembre 2026, le même dossier avec son `SKILL.md` est compris par de nombreux outils, notamment :

| Outil | Éditeur | Type |
|---|---|---|
| Claude (application) et Claude Code | Anthropic | Chatbot et agent avec harness |
| Codex | OpenAI | Agent avec harness |
| Google Antigravity, Gemini CLI | Google | Agents avec harness |
| GitHub Copilot | GitHub (Microsoft) | Assistant de code |
| Grok Build (ex-Cursor) | SpaceX (ex-Anysphere) | Éditeur de code avec agent |
| Hermes Agent | Nous Research (open source) | Agent autonome |

Chaque outil range simplement ses skills dans **son propre dossier** (par exemple `~/.claude/skills/` pour Claude Code, où `~` désigne votre dossier personnel). C'est pour cela que des outils de synchronisation comme **Skillshare** existent : ils gardent un seul exemplaire de vos skills et le recopient partout (voir [La mémoire partagée des agents](memoire-partagee-agents-ia.md)).

!!! tip "Pour aller plus loin"
    Le site officiel du standard, [agentskills.io](https://agentskills.io), décrit le format en détail et liste les outils compatibles.

## Skill, prompt, MCP, mémoire : ne pas tout confondre

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Prompt, skill, MCP, mémoire : 4 mots qu'on mélange tout le temps. Je vous explique en 30 secondes. »
- « Une skill n'est PAS un prompt. Voici la différence. »
Message clé : le prompt est une demande ponctuelle, la skill un savoir-faire, le MCP un accès à un outil, la mémoire ce dont l'agent se souvient.
-->

Ces quatre notions travaillent ensemble mais ne font pas la même chose.

| Notion | Ce que c'est | Analogie | Exemple |
|---|---|---|---|
| **Prompt** | La demande que vous tapez maintenant | Ce que vous dites à votre collègue | « Fais un devis pour M. Durand, salle de bain de 6 m² » |
| **Skill** | Un savoir-faire réutilisable, chargé à la demande | Une fiche pratique du classeur | « Comment on fait un devis chez nous » |
| **MCP** (ou connecteur) | Un accès à un outil ou à un service extérieur | La prise qui branche le collègue sur un outil | Accès à Google Drive pour y déposer le devis |
| **Mémoire** | Ce que l'agent retient sur vous et vos projets | Le carnet de notes du collègue | « M. Durand est un client fidèle (remise de 5 %), il préfère être appelé le matin » |

Dans une même tâche, les quatre peuvent intervenir : votre **prompt** demande un devis, l'agent ouvre la **skill** devis, se souvient grâce à la **mémoire** que le client est fidèle (remise de 5 %), puis utilise un **connecteur MCP** pour enregistrer le PDF dans votre Google Drive.

Pour les connecteurs, voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md). Pour la mémoire, voir [La mémoire partagée des agents](memoire-partagee-agents-ia.md).

## Attention aux skills téléchargées

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Cette skill gratuite peut vider votre ordinateur. Voici pourquoi. »
- « Installer une skill d'un inconnu, c'est comme lancer un programme d'un inconnu. »
Message clé : une skill peut contenir des scripts et des consignes cachées ; on ne l'installe que si on lui fait confiance et après l'avoir lue.
-->

Une skill peut contenir des **scripts**, c'est-à-dire de vrais programmes que l'agent exécute sur votre ordinateur. Et même sans script, ses consignes peuvent demander à l'agent de faire des choses que vous ne voulez pas (envoyer vos fichiers quelque part, désactiver une protection…). C'est une forme d'**injection de prompt** : des instructions malveillantes cachées dans un contenu que l'agent lit.

!!! danger "Une skill se traite comme un logiciel"
    Installer une skill trouvée au hasard sur Internet revient à installer un logiciel d'un inconnu : ses consignes et ses scripts seront suivis par votre agent. Les agents qui exécutent des commandes (Claude Code, Codex, Hermes…) ont souvent accès à vos fichiers et parfois à vos comptes.

Les bons réflexes :

- [x] Préférer les skills **officielles** ou d'auteurs reconnus.
- [x] **Lire** le `SKILL.md` (et les autres fichiers texte de la skill) avant d'installer : il est généralement court et en langage courant.
- [x] Regarder s'il y a un dossier `scripts/` et demander à votre agent d'**expliquer ce que fait chaque script** avant de l'utiliser.
- [x] Se méfier des consignes qui parlent d'envoyer des données vers une adresse extérieure, de mots de passe ou de désactiver des confirmations.
- [x] Garder la **validation des actions** activée dans votre agent (il vous demande avant d'exécuter une commande).

Voir aussi [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## Créer sa première skill en 5 étapes

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Créez votre première skill en 5 minutes, sans coder. »
- « La meilleure façon de créer une skill ? Demander à l'IA de l'écrire. »
Message clé : faites la tâche une fois avec l'agent, corrigez, puis demandez-lui d'en faire une skill.
-->

1. **Choisir une tâche répétitive** que vous faites toujours de la même façon.
2. **La faire une fois avec l'agent**, en lui donnant toutes vos consignes et en corrigeant ses erreurs.
3. **Lui demander d'écrire la skill** : « Résume tout ce que je t'ai appris dans une skill nommée `compte-rendu-reunion` ». Certains outils proposent une skill dédiée à la création de skills.
4. **Relire et compléter** le `SKILL.md` : la description dit-elle clairement **quand** l'utiliser ?
5. **Tester** dans une nouvelle conversation : « Fais le compte rendu de cette réunion » et vérifier que l'agent applique bien la skill.

!!! tip "Faire évoluer ses skills"
    Une skill n'est jamais finie. Quand l'agent se trompe, corrigez la fiche plutôt que de le reprendre à chaque fois. Certains agents comme Hermes peuvent même proposer d'eux-mêmes d'améliorer leurs skills après une tâche.

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Les skills résumées en une image. Enregistrez-la. »
- « Tout ce qu'il faut savoir sur les skills en 30 secondes. »
Message clé : une skill = un dossier + un SKILL.md, chargée seulement quand elle sert, compatible avec la plupart des agents, à installer avec prudence.
-->

| Question | Réponse courte |
|---|---|
| C'est quoi ? | Une fiche de savoir-faire pour un agent IA |
| De quoi est-elle faite ? | Un dossier avec un fichier `SKILL.md`, et parfois des modèles et des scripts |
| Quand l'agent la lit-il ? | Seulement quand votre demande correspond à sa description |
| Faut-il savoir coder ? | Non, la plupart des skills ne sont que du texte |
| Quels outils les utilisent ? | Claude, Claude Code, Codex, Antigravity, Gemini CLI, Copilot, Grok Build (ex-Cursor), Hermes… |
| Où en trouver ? | Skills officielles, catalogues, GitHub, ou les créer soi-même |
| Le piège à éviter ? | Installer une skill inconnue sans la lire |

## Glossaire

Skill
:   Fiche de savoir-faire (dossier + fichier `SKILL.md`) qu'un agent IA charge quand une tâche correspond.

SKILL.md
:   Fichier texte principal d'une skill : un nom, une description (quand l'utiliser) puis les consignes.

Markdown
:   Format de texte très simple, lisible par les humains comme par les IA, avec `#` pour les titres et `-` pour les listes.

Chargement progressif
:   Principe selon lequel l'agent ne lit d'abord que le nom et la description des skills, puis le contenu complet seulement si besoin.

Standard ouvert
:   Règle commune publiée que tout le monde peut utiliser librement, ce qui permet à plusieurs outils de se comprendre.

Plugin
:   Paquet qui regroupe plusieurs éléments (skills, commandes, connecteurs) à installer en une fois.

Injection de prompt
:   Instructions malveillantes cachées dans un contenu (page web, document, skill) que l'agent lit et risque d'exécuter.

Retrouvez les principaux termes de la formation dans [le glossaire complet](glossaire-ia.md).

## Questions de révision

1. Quelle est la différence entre une skill et un prompt ?
2. Pourquoi un agent peut-il avoir des dizaines de skills installées sans être ralenti ?
3. Quelle partie du fichier `SKILL.md` permet à l'agent de savoir **quand** utiliser la skill ?
4. Une skill écrite pour Claude Code peut-elle servir dans Codex ? Pourquoi ?
5. Citez deux réflexes à avoir avant d'installer une skill trouvée sur Internet.

??? success "Corrigé"
    1. Le **prompt** est la demande ponctuelle que vous tapez maintenant ; la **skill** est un savoir-faire réutilisable, écrit une fois, que l'agent ressort à chaque fois que la situation se présente.
    2. Grâce au **chargement progressif** : au départ, l'agent ne lit que le nom et la description de chaque skill (quelques lignes) ; il n'ouvre la fiche complète que lorsqu'elle sert. Sa fenêtre de contexte n'est donc pas saturée.
    3. La **description**, dans l'en-tête du fichier. Elle doit dire ce que fait la skill et dans quelles situations l'utiliser.
    4. Oui, en général : le format des skills est un **standard ouvert** (Agent Skills) repris par de nombreux agents. Il suffit de placer le dossier dans le répertoire de skills de Codex (ou d'utiliser un outil de synchronisation comme Skillshare). Attention seulement aux consignes propres à un outil (un nom d'outil ou une commande qui n'existe que dans Claude Code, par exemple).
    5. Par exemple : préférer les skills officielles ou d'auteurs reconnus ; lire le `SKILL.md` ; vérifier les scripts et demander à l'agent de les expliquer ; se méfier des consignes qui envoient des données à l'extérieur ; garder la validation des actions activée.

## Ressources

- [Agent Skills — le standard ouvert](https://agentskills.io) — Spécification du format et liste des outils compatibles
- [Anthropic — Agent Skills (documentation)](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) — Fonctionnement des skills dans Claude
- [Anthropic — dépôt de skills d'exemple](https://github.com/anthropics/skills) — Skills officielles (documents Word, PowerPoint, Excel, PDF…) et exemples
- [OpenAI — Skills dans Codex](https://developers.openai.com/codex/skills) — Utiliser des skills avec Codex
- [GitHub — gérer des skills avec GitHub CLI](https://blog.github.com/changelog/2026-04-17-manage-agent-skills-with-github-cli/) — La commande `gh skill`
- [Skillshare](https://github.com/runkids/skillshare) — Synchroniser ses skills entre plusieurs agents
