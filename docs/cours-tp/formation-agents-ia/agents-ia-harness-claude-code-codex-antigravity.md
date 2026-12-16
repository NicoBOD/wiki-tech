---
title: "Les agents IA avec harness : Claude Code, Codex, Antigravity et Kilo Code expliqués aux débutants"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - harness
  - claude-code
  - codex
  - antigravity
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

# Les agents IA avec harness

!!! abstract "Résumé"
    Un chatbot vous explique quoi faire ; un **agent IA** le fait. Cet article explique ce qu'est un agent, ce que signifie le mot **harness** (le « harnais » qui donne des outils au modèle), comment fonctionne la **boucle agentique**, et présente les principaux agents : **Claude Code** (Anthropic), **Codex** (OpenAI), **Antigravity** (Google) et **Kilo Code** (open source). Vous verrez aussi qu'ils ne servent pas qu'aux développeurs, où ils tournent, et pourquoi ils vous demandent la permission.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 30 min de lecture |
| Module | Les familles d'IA du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Installer VS Code sur Windows puis l'extension Kilo Code, et lui confier une première tâche
- Installer Google Antigravity sur Windows et découvrir l'Éditeur, le Navigateur et le Gestionnaire d'agents
- Installer Claude Code (terminal et extension VS Code) et le connecter à un abonnement Claude
- Installer Codex (CLI ou application) et le connecter à un compte ChatGPT
- Générer une clé API chez un fournisseur et la donner à Kilo Code
- Écrire un premier fichier AGENTS.md / CLAUDE.md de consignes
- Régler les permissions : mode « demander avant chaque action » puis mode plus autonome
-->

---

## Du chatbot à l'agent

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT vous dit comment faire. Claude Code, lui, le fait. »
- « La différence entre un chatbot et un agent IA en 30 secondes. »
- « Vous pensez que l'IA, c'est juste discuter ? Vous êtes en retard d'une étape. »
Message clé : un agent IA ne se contente pas de répondre : il agit, en enchaînant des actions concrètes jusqu'à finir la tâche demandée.
-->

Avec un [chatbot](chatbots-ia-chatgpt-claude-gemini.md), vous recevez des **réponses**. Avec un **agent IA**, vous obtenez un **travail fait**.

Un agent IA est une IA qui peut **agir** : ouvrir et modifier des fichiers, lancer des programmes, consulter des sites web, utiliser vos services en ligne. Vous lui confiez une **tâche** (« crée-moi un site vitrine pour ma boulangerie », « trie ces 300 factures par fournisseur ») et il enchaîne lui-même toutes les étapes nécessaires.

!!! info "Analogie"
    Le chatbot est un **conseiller au téléphone** qui vous guide pas à pas. L'agent est un **artisan** à qui vous confiez les clés : il vient, il fait le travail, puis il vous montre le résultat.

## Le harness : le harnais qui donne des mains au cerveau

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Harness : le mot que personne n'explique dans l'IA. »
- « Un modèle d'IA n'a pas de mains. Le harness les lui donne. »
- « Claude et Claude Code, ce n'est pas la même chose. Voici pourquoi. »
Message clé : un agent IA = un modèle de langage (le cerveau) + un harness (le programme qui lui donne des outils, une méthode de travail et des règles).
-->

Un modèle de langage, seul, ne sait faire qu'une chose : **produire du texte** (ou, pour certains, des images ou du son). Il n'a ni mains, ni yeux sur votre ordinateur : il peut seulement *écrire* quelle action il souhaite faire. Pour qu'il puisse agir, on l'entoure d'un programme qu'on appelle un **harness**.

*Harness* est un mot anglais qui signifie **harnais** : l'équipement qui permet d'atteler un cheval à une charrette. Le cheval fournit la force ; le harnais la transforme en travail utile et permet de le diriger. Ici, le modèle fournit l'intelligence ; le harness la transforme en actions.

![Schéma : au centre, le modèle de langage, le cerveau qui décide ; autour, le harness apporte les outils (fichiers, commandes, web), la boucle qui enchaîne les actions, la mémoire et les consignes, les permissions et l'interface (terminal, éditeur, application) ; à gauche, vous donnez la tâche ; à droite, le harness agit sur vos fichiers, programmes, serveurs, sites web et services en ligne](images/agents-ia-harness-claude-code-codex-antigravity/schema-anatomie-harness.svg){ loading=lazy }

/// caption
Agent IA = modèle + harness.
///

Le harness apporte cinq choses au modèle :

| Élément | Rôle | Exemple |
|---|---|---|
| **Les outils** | Ce que l'agent peut faire concrètement | Lire un fichier, écrire un fichier, lancer une commande, ouvrir une page web |
| **La boucle** | La méthode de travail : décider, agir, vérifier, recommencer | Voir la section suivante |
| **La mémoire et les consignes** | Ce que l'agent doit savoir sur le projet | Un fichier `AGENTS.md` ou `CLAUDE.md` qui décrit les règles |
| **Les permissions** | Ce que l'agent a le droit de faire sans demander | « Lire, oui. Supprimer, demande-moi d'abord. » |
| **L'interface** | La façon dont vous lui parlez | Terminal, éditeur de code, application |

!!! note "Claude et Claude Code"
    **Claude** est un modèle (et un chatbot). **Claude Code** est un **harness** qui utilise le modèle Claude pour agir sur vos fichiers. Même cerveau, mais équipé de mains. Il en va de même pour les modèles GPT d'OpenAI, utilisés par le harness **Codex**, et pour les modèles Gemini de Google, utilisés par **Antigravity**.

## La boucle agentique : réfléchir, agir, observer

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un agent IA travaille comme vous : il essaie, il regarde, il corrige. »
- « Le secret des agents IA tient en quatre mots. »
- « Pourquoi un agent IA peut travailler 30 minutes sans vous. »
Message clé : un agent répète une boucle réfléchir → agir → observer → recommencer, jusqu'à ce que la tâche soit terminée ; c'est ce qui lui permet de se corriger seul.
-->

Le cœur d'un agent est une **boucle** qui tourne jusqu'à ce que la tâche soit finie :

1. **Réfléchir** : le modèle regarde où il en est et décide de la prochaine action ;
2. **Agir** : le harness exécute l'action avec un outil (ouvrir un fichier, lancer une commande…) ;
3. **Observer** : le résultat de l'action est renvoyé au modèle (le contenu du fichier, un message d'erreur…) ;
4. **Recommencer** : si ce n'est pas fini, retour à l'étape 1.

![Schéma de la boucle agentique : vous confiez une tâche ; l'agent réfléchit (le modèle choisit l'action), agit (le harness lance un outil : lire ou écrire un fichier, lancer une commande, ouvrir une page web), observe le résultat puis recommence si la tâche n'est pas finie ; pour une action sensible, il demande votre accord ; une fois la tâche terminée, il présente le résultat pour validation](images/agents-ia-harness-claude-code-codex-antigravity/schema-boucle-agentique.svg){ loading=lazy }

/// caption
La boucle tourne parfois des dizaines de fois pour une seule tâche.
///

!!! example "Exemple concret : « Trie mes factures par fournisseur »"
    - *Réfléchir* : « Je dois d'abord voir ce qu'il y a dans le dossier. » → *Agir* : il liste le dossier → *Observer* : 312 fichiers PDF.
    - *Réfléchir* : « Il faut lire le nom du fournisseur dans chaque facture. » → *Agir* : il ouvre les PDF → *Observer* : il trouve 14 fournisseurs.
    - *Réfléchir* : « Je crée un dossier par fournisseur et je range. » → *Agir* → *Observer* : 3 fichiers n'ont pas pu être lus.
    - *Réfléchir* : « Je les mets à part et je préviens l'utilisateur. » → fin : il vous présente le résultat et les 3 cas à vérifier.

C'est cette boucle qui fait la différence : quand une action échoue, l'agent **voit l'erreur** et essaie autre chose, comme vous le feriez.

## Claude Code, l'agent d'Anthropic

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Claude Code, ce n'est pas que pour les développeurs. »
- « L'outil qui a lancé la mode des agents IA dans le terminal. »
- « Claude Code en 40 secondes : ce que c'est, où ça tourne, combien ça coûte. »
Message clé : Claude Code est l'agent d'Anthropic : il utilise les modèles Claude pour travailler sur vos fichiers, dans le terminal, l'éditeur, l'application ou le cloud.
-->

| | |
|---|---|
| **Entreprise** | Anthropic |
| **Modèles utilisés** | Claude |
| **Interfaces** | Terminal (ligne de commande), extensions VS Code et JetBrains, application de bureau, version web (dans le cloud) |
| **Accès** | Inclus dans les abonnements Claude payants (Pro, Max…) ou payé à l'usage avec une clé API |

**Claude Code** est l'agent de programmation d'Anthropic. Il lit votre projet, propose un plan, modifie les fichiers, lance les commandes et les tests, puis vous présente le travail. On peut le lancer sur son ordinateur ou dans le cloud d'Anthropic, depuis un navigateur ou même son téléphone.

Il est conçu pour le code, mais il travaille en réalité sur **n'importe quel dossier de fichiers** : documents, tableaux, notes, configurations de serveurs.

## Codex, l'agent d'OpenAI

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous payez ChatGPT ? Vous avez déjà un agent IA sans le savoir. »
- « Codex : l'agent caché dans votre abonnement ChatGPT. »
- « Codex en 40 secondes. »
Message clé : Codex est l'agent d'OpenAI, accessible avec un compte ChatGPT, en ligne de commande, dans l'éditeur, en application ou dans le cloud.
-->

| | |
|---|---|
| **Entreprise** | OpenAI |
| **Modèles utilisés** | GPT |
| **Interfaces** | Ligne de commande (Codex CLI), extension d'éditeur, application de bureau, Codex Cloud |
| **Accès** | Avec votre compte ChatGPT (ou une clé API) : inclus dans les offres, avec des limites qui varient selon l'abonnement ; Codex Cloud à partir de l'offre Plus (état en décembre 2026) |

**Codex** est l'agent d'OpenAI. Toutes ses versions peuvent se connecter avec le **même compte ChatGPT**. La version **Cloud** travaille sur une copie de votre projet dans les serveurs d'OpenAI : vous pouvez lancer plusieurs tâches en parallèle et revenir plus tard voir le résultat.

## Antigravity, l'agent de Google

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Google a créé un logiciel où ce sont les agents qui travaillent, pas vous. »
- « Antigravity : l'IA qui code ET teste dans le navigateur. »
- « Gratuit, sur Windows, signé Google : Antigravity en 40 secondes. »
Message clé : Antigravity est la plateforme de Google pensée pour les agents : un éditeur, un navigateur piloté par l'IA et un gestionnaire pour suivre plusieurs agents en parallèle.
-->

| | |
|---|---|
| **Entreprise** | Google |
| **Modèles utilisés** | Gemini (d'autres modèles peuvent être proposés) |
| **Interfaces** | Application de bureau Windows, macOS et Linux pour lancer et suivre des agents, outil en ligne de commande (Antigravity CLI) et éditeur de code séparé (Antigravity IDE) |
| **Accès** | Gratuit avec des limites hebdomadaires ; limites plus élevées avec Google AI Pro ou Ultra (état en décembre 2026) |

**Google Antigravity** est une plateforme de développement dite *agent-first* : elle est pensée d'abord pour des agents, pas pour un humain qui tape du code. Elle réunit, entre son application et son éditeur :

- un **Éditeur**, pour voir et modifier les fichiers ;
- un **Navigateur** que l'agent pilote lui-même, par exemple pour tester le site qu'il vient de créer ;
- un **Gestionnaire d'agents** (*Agent Manager*), une sorte de tableau de bord où l'on lance et surveille plusieurs agents qui travaillent en même temps.

Lancée fin 2025, la plateforme est passée en version 2.0 en mai 2026 (une application de bureau dédiée aux agents, plus un outil en ligne de commande, **Antigravity CLI**), puis a reçu en novembre 2026 des **agents distants** (qui tournent dans le cloud de Google) et un **mode vocal**.

## Kilo Code, l'agent open source dans VS Code

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un agent IA gratuit, open source, qui marche avec n'importe quel modèle. »
- « Vous ne voulez dépendre ni d'OpenAI, ni de Google, ni d'Anthropic ? »
- « Kilo Code : l'agent qui vous laisse choisir votre cerveau. »
Message clé : Kilo Code est un agent open source qui s'installe dans VS Code et fonctionne avec le modèle de votre choix, y compris un modèle local.
-->

| | |
|---|---|
| **Éditeur** | Kilo Code (projet open source) |
| **Modèles utilisés** | Au choix : des centaines de modèles de nombreux fournisseurs, y compris des modèles locaux |
| **Interface** | Extension pour VS Code (l'éditeur de code gratuit de Microsoft) ; existe aussi pour les éditeurs JetBrains et en ligne de commande |
| **Accès** | Extension gratuite ; vous payez le fournisseur du modèle (ou rien si le modèle tourne chez vous) |

**Kilo Code** est une extension **open source** (son code est public et réutilisable) pour **VS Code**. Sa particularité : il n'est lié à aucun fabricant de modèle. Vous pouvez y brancher un modèle Claude, GPT, Gemini, Mistral, un modèle open source via un service comme OpenRouter, ou un modèle qui tourne sur votre propre ordinateur avec [Ollama](../../ia/installer-utiliser-ollama-llm-local.md).

Pour cela, il suffit souvent de lui donner une **clé API**, une sorte de mot de passe qui permet d'utiliser un modèle et de payer à l'usage. Ce mécanisme est expliqué dans [Connecter un agent à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md) et dans [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md).

!!! info "Une famille d'outils"
    Kilo Code descend de **Roo Code**, lui-même issu de **Cline** : trois agents open source pour VS Code qui partagent la même philosophie.

## Les autres agents à connaître

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Grok Build, Copilot, Windsurf, Gemini CLI… on s'y perd. Voici la carte. »
- « 10 agents IA en 45 secondes. »
- « Lequel choisir quand on débute ? »
Message clé : il existe de nombreux agents avec harness ; ils se distinguent par leur interface (terminal ou éditeur), leur fabricant et les modèles qu'ils acceptent.
-->

| Agent | Fabricant | Type | À retenir |
|---|---|---|---|
| **Gemini CLI** | Google | Ligne de commande | Open source ; remplacé pour les particuliers par Antigravity CLI depuis juin 2026 (reste proposé aux entreprises) |
| **GitHub Copilot** | GitHub (Microsoft) | Extension d'éditeur, ligne de commande, cloud | Très répandu en entreprise, plusieurs modèles au choix |
| **Grok Build** (ex-Cursor) | SpaceX (ex-Anysphere) | Éditeur complet (basé sur VS Code) | Éditeur pensé pour l'IA, très populaire ; s'appelait Cursor jusqu'à fin novembre 2026 |
| **Windsurf** | Cognition | Éditeur complet | Concurrent direct de Grok Build (ex-Cursor) |
| **Cline** | Projet open source | Extension VS Code | L'ancêtre de Roo Code et Kilo Code |
| **Roo Code** | Projet open source | Extension VS Code | Modes spécialisés (architecte, codeur…) |
| **OpenCode** | Projet open source | Ligne de commande | Fonctionne avec de nombreux fournisseurs |
| **Vibe** (mode Code) | Mistral AI | Ligne de commande, extension VS Code et agents distants dans le cloud | L'agent de code de l'entreprise française, intégré à Vibe (ex-Le Chat) |

!!! tip "Pour aller plus loin"
    Pour une approche 100 % locale, le wiki explique comment brancher l'extension [Continue.dev sur un modèle Ollama](../../ia/integrer-continue-dev-vscode-ollama-local.md) ou installer [Tabby, une alternative auto-hébergée à GitHub Copilot](../../ia/deployer-tabby-local-alternative-github-copilot.md).

## Terminal, éditeur, application : trois façons de lui parler

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le terminal fait peur ? Vous n'êtes pas obligé de l'utiliser. »
- « Même agent, trois écrans différents. »
- « Écran noir ou belle interface : quelle différence pour un agent IA ? »
Message clé : un même agent peut s'utiliser dans un terminal, dans un éditeur de code comme VS Code, ou dans une application ; l'interface change, pas l'intelligence.
-->

=== "Le terminal (CLI)"

    Le **terminal** est la fenêtre noire dans laquelle on tape des commandes (sous Windows : PowerShell ou Windows Terminal). Un outil qui s'utilise ainsi s'appelle une **CLI** (*Command Line Interface*, interface en ligne de commande). Claude Code, Codex CLI, Gemini CLI et OpenCode y fonctionnent. Impressionnant au début, mais on y écrit simplement ses demandes en français.

=== "L'éditeur de code"

    Un **éditeur de code** comme **VS Code** affiche vos dossiers et fichiers à gauche, leur contenu au centre, et l'agent dans un panneau latéral. C'est l'interface la plus confortable pour suivre ce que fait l'agent fichier par fichier : Kilo Code, Cline, Copilot, ou les extensions de Claude Code et Codex.

=== "L'application"

    Des **applications de bureau** (Claude, Codex, Antigravity) offrent une interface graphique complète : liste des tâches, suivi des agents, validation des modifications en un clic. C'est souvent le point de départ le plus rassurant pour un débutant.

=== "Le cloud"

    Certains agents s'utilisent **depuis le navigateur** mais tournent sur un ordinateur virtuel prêté par le fournisseur (Claude Code sur le web, Codex Cloud, agents distants d'Antigravity). Vous lancez la tâche, fermez l'onglet, et revenez voir le résultat plus tard, même depuis votre téléphone.

## Où tourne un agent avec harness ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Claude Code tourne sur votre PC… mais son cerveau est dans le cloud. »
- « Votre agent IA travaille même quand votre ordinateur est éteint. Comment ? »
- « L'agent et le modèle : deux endroits différents. »
Message clé : le plus souvent, le harness tourne sur votre ordinateur et le modèle dans le cloud du fournisseur ; mais l'agent peut aussi tourner entièrement dans le cloud, ou entièrement chez vous.
-->

C'est une distinction essentielle : **l'agent** (le harness) et **le modèle** (le cerveau) ne sont pas forcément au même endroit.

![Schéma : à gauche, cas courant, l'agent (harness) tourne sur votre ordinateur Windows, Mac ou Linux et agit sur vos fichiers, tandis que le modèle tourne dans le cloud du fournisseur, les deux échangeant par Internet ; à droite, l'agent tourne sur un ordinateur virtuel dans le cloud du fournisseur avec une copie du projet (Claude Code web, Codex Cloud, agents distants d'Antigravity) ; variante 100 % locale avec Ollama ou LM Studio](images/agents-ia-harness-claude-code-codex-antigravity/schema-ou-tourne-agent-harness.svg){ loading=lazy }

/// caption
L'agent agit là où il tourne ; le modèle réfléchit là où il est hébergé.
///

| Situation | L'agent (harness) | Le modèle | Exemple |
|---|---|---|---|
| **Cas le plus courant** | Sur votre ordinateur | Dans le cloud du fournisseur | Claude Code ou Kilo Code installés sur votre PC Windows |
| **Agent dans le cloud** | Sur un ordinateur virtuel du fournisseur | Dans le cloud du fournisseur | Codex Cloud, Claude Code sur le web |
| **Tout chez vous** | Sur votre ordinateur ou votre serveur | Sur votre ordinateur ou votre serveur | Kilo Code + Ollama |

Dans le premier cas, l'agent **agit sur vos fichiers réels** mais envoie leur contenu au modèle dans le cloud pour réfléchir. Dans le dernier cas, rien ne quitte votre machine, mais il faut un ordinateur puissant et les modèles locaux sont généralement moins capables. Tous ces lieux sont détaillés dans [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md).

## Pas seulement pour coder

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Je ne suis pas développeur et j'utilise Claude Code tous les jours. Voici pour quoi faire. »
- « 5 tâches non techniques qu'un agent de code fait mieux que vous. »
- « Les agents de code sont mal nommés. »
Message clé : les agents avec harness travaillent sur n'importe quels fichiers : ils rangent, transforment, produisent des documents et administrent des serveurs, pas seulement du code.
-->

On les appelle souvent « agents de code », mais ils savent travailler sur **tout ce qui est fichier** ou **commande**. Quelques exemples accessibles à un débutant :

!!! example "Exemples concrets"
    - **Ranger un dossier** : trier des téléchargements par type, renommer des photos par date, supprimer les doublons.
    - **Transformer des documents** : convertir 50 fichiers Word en PDF, fusionner des tableaux Excel, extraire des données de factures dans un tableau.
    - **Produire des documents** : rédiger un rapport à partir de notes, créer une présentation, mettre en page un catalogue.
    - **Créer un petit site ou un outil** : un site vitrine pour une association, un calculateur de devis, une page de réservation.
    - **Administrer un serveur** : installer un logiciel, faire les mises à jour, vérifier pourquoi un site ne répond plus, mettre en place une sauvegarde.
    - **Analyser des données** : « Voici les ventes de l'année en CSV : fais-moi un graphique par mois et dis-moi ce qui ressort. »

## Les permissions : il vous demande avant d'agir

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un agent IA peut-il effacer votre disque dur ? »
- « Pourquoi Claude Code vous demande la permission toutes les deux minutes. »
- « Le bouton que tout débutant devrait laisser activé. »
Message clé : un agent agit sur votre ordinateur, donc il vous demande la permission avant les actions sensibles ; plus vous lui faites confiance, plus vous pouvez lui laisser d'autonomie.
-->

Un agent peut modifier ou supprimer des fichiers et lancer des programmes : c'est puissant, donc potentiellement risqué. C'est pourquoi le harness intègre des **permissions** :

- par défaut, l'agent **demande votre accord** avant les actions sensibles, comme modifier un fichier ou lancer une commande (le réglage par défaut varie selon les outils : vérifiez-le au premier lancement) ;
- vous pouvez **autoriser certaines actions** une fois pour toutes (« lire les fichiers, c'est toujours oui ») ;
- les modes plus autonomes le laissent travailler sans interruption, idéalement dans un **environnement isolé** (un dossier de test, une machine virtuelle, le cloud) ;
- il vous montre les **modifications proposées** avant de les appliquer, et la plupart des outils permettent d'**annuler**.

!!! warning "Conseils de débutant"
    - Commencez en mode « demander avant chaque action » et **lisez** ce qu'il propose.
    - Faites-le travailler sur une **copie** de vos fichiers importants, ou sauvegardez-les avant.
    - Ne lui confiez jamais un dossier qui contient des mots de passe en clair.
    - Méfiez-vous des fichiers et pages web d'origine inconnue : ils peuvent contenir des instructions cachées destinées à détourner l'agent (*injection de prompt*).
    
    Tout cela est détaillé dans [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## Ses consignes : le fichier AGENTS.md

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le fichier qui transforme un agent IA moyen en excellent collègue. »
- « Arrêtez de répéter les mêmes consignes à votre IA. »
- « AGENTS.md : le mode d'emploi que votre agent lit en premier. »
Message clé : un fichier de consignes placé dans le dossier (AGENTS.md, CLAUDE.md) est lu automatiquement par l'agent à chaque session, pour qu'il respecte vos règles.
-->

Chaque fois que vous lancez un agent, il démarre en général sans souvenir de la session précédente. Pour lui transmettre les règles d'un projet, on place dans le dossier un **fichier de consignes** qu'il lit automatiquement :

- `AGENTS.md` : standard ouvert, lu par Codex, Antigravity, Copilot, Grok Build (ex-Cursor), Kilo Code et bien d'autres ;
- `CLAUDE.md` : l'équivalent pour Claude Code ;
- `GEMINI.md` : l'équivalent chez Google (Antigravity, Gemini CLI) ; Antigravity lit aussi `AGENTS.md`.

On y écrit, en français, ce que l'agent doit savoir : « Ce dossier contient les factures de l'entreprise. Ne supprime jamais rien. Range toujours par année puis par fournisseur. »

Ces fichiers sont une première forme de **mémoire**. Pour aller plus loin (retrouver la même mémoire sur tous vos appareils et tous vos agents), voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md). Pour leur apprendre des savoir-faire réutilisables, voir [Les skills](skills-agents-ia.md).

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Les 4 agents IA à connaître, en une image. »
- « Claude Code, Codex, Antigravity, Kilo Code : le comparatif express. »
Message clé : Claude Code, Codex, Antigravity et Kilo Code sont des harness qui donnent des mains aux modèles ; ils se distinguent par leur fabricant, leur interface et les modèles acceptés.
-->

| | Claude Code | Codex | Antigravity | Kilo Code |
|---|---|---|---|---|
| **Fabricant** | Anthropic | OpenAI | Google | Open source |
| **Modèles** | Claude | GPT | Gemini (principalement) | Au choix, y compris locaux |
| **Interfaces** | Terminal, éditeur, application, web | Terminal, éditeur, application, cloud | Application de bureau, CLI, éditeur (Antigravity IDE) | Extension VS Code |
| **Compte nécessaire** | Abonnement Claude ou clé API | Compte ChatGPT ou clé API | Compte Google | Clé API du fournisseur choisi (ou modèle local) |
| **Fichier de consignes** | `CLAUDE.md` | `AGENTS.md` | `AGENTS.md` ou `GEMINI.md` | `AGENTS.md` et ses propres règles |

| À retenir | |
|---|---|
| Agent IA | Une IA qui agit, pas seulement qui répond |
| Harness | Le programme qui entoure le modèle : outils, boucle, mémoire, permissions, interface |
| Boucle agentique | Réfléchir → agir → observer → recommencer |
| Où il tourne | Souvent : agent sur votre PC, modèle dans le cloud |
| Sécurité | Permissions, validation, copie de sauvegarde |

## Glossaire

Agent IA
:   IA capable d'agir (lire et modifier des fichiers, lancer des programmes, utiliser des services) en enchaînant des actions jusqu'à terminer une tâche.

Harness (harnais)
:   Programme qui entoure un modèle de langage pour en faire un agent : il lui fournit des outils, la boucle de travail, la mémoire, les permissions et l'interface.

Boucle agentique
:   Cycle « réfléchir, agir, observer, recommencer » que répète l'agent jusqu'à la fin de la tâche.

Outil (*tool*)
:   Action précise que le harness met à disposition du modèle : lire un fichier, lancer une commande, ouvrir une page web…

Terminal / CLI
:   Fenêtre dans laquelle on tape des commandes. Une CLI (*Command Line Interface*) est un programme qui s'utilise dans le terminal.

Éditeur de code
:   Logiciel pour voir et modifier des fichiers de code ou de texte, comme VS Code. Les agents s'y intègrent sous forme d'extension.

Extension
:   Module qu'on ajoute à un logiciel pour lui donner de nouvelles fonctions (par exemple Kilo Code dans VS Code).

Open source
:   Logiciel dont le code est public : chacun peut le lire, l'utiliser, le modifier et le redistribuer selon sa licence.

Permissions
:   Règles qui fixent ce que l'agent peut faire seul et ce pour quoi il doit vous demander votre accord.

AGENTS.md
:   Fichier de consignes placé dans un dossier, lu automatiquement par la plupart des agents au début de chaque session (Claude Code lit, lui, `CLAUDE.md`).

Les principaux termes de la formation sont réunis dans [le glossaire complet](glossaire-ia.md).

## Questions de révision

1. Quelle est la différence entre Claude et Claude Code ?
2. Expliquez la boucle agentique avec vos propres mots.
3. Vous utilisez Claude Code sur votre PC Windows. Où tourne l'agent ? Où tourne le modèle ?
4. Pourquoi Kilo Code peut-il fonctionner sans Internet, alors que Codex, utilisé avec votre compte ChatGPT, ne le peut pas ?
5. Citez deux tâches non liées à la programmation qu'un agent avec harness peut réaliser.
6. Pourquoi est-il conseillé de laisser l'agent demander la permission au début ?

??? success "Corrigé"
    1. **Claude** est un modèle de langage (et le chatbot qui porte son nom) : il répond. **Claude Code** est un harness qui utilise ce modèle et lui donne des outils pour agir sur des fichiers et lancer des commandes.
    2. L'agent décide de la prochaine action (réfléchir), l'exécute avec un outil (agir), lit le résultat (observer), puis recommence tant que la tâche n'est pas finie. Cela lui permet de corriger ses erreurs tout seul.
    3. L'agent (le harness) tourne sur votre PC et agit sur vos fichiers ; le modèle Claude tourne dans le cloud d'Anthropic. Les deux communiquent par Internet : le contenu des fichiers que l'agent lit est envoyé au modèle.
    4. Parce que Kilo Code accepte n'importe quel modèle, y compris un modèle qui tourne sur votre propre ordinateur (avec Ollama, par exemple). Avec un compte ChatGPT, Codex utilise les modèles GPT, qui tournent uniquement dans le cloud d'OpenAI. (Codex CLI propose aussi une option avancée pour utiliser un modèle local, mais ce n'est pas son usage normal.)
    5. Par exemple : renommer et ranger des photos, convertir des documents en PDF, extraire les données de factures dans un tableau, rédiger un rapport à partir de notes, installer un logiciel sur un serveur.
    6. Parce qu'un agent peut modifier ou supprimer des fichiers et lancer des programmes. Valider chaque action permet de comprendre ce qu'il fait, de repérer une erreur avant qu'elle ne cause des dégâts, et de lui faire confiance progressivement.

## Ressources

- [Claude Code — documentation](https://code.claude.com/docs/en/overview) — Documentation officielle d'Anthropic
- [Codex — OpenAI](https://openai.com/codex/) — Présentation officielle de Codex
- [Google Antigravity](https://antigravity.google/) — Site officiel
- [Kilo Code](https://kilo.ai/) — Site officiel de l'extension open source
- [Visual Studio Code](https://code.visualstudio.com/) — L'éditeur de code gratuit de Microsoft
- [AGENTS.md](https://agents.md/) — Le standard ouvert des fichiers de consignes pour agents
- [Gemini CLI](https://github.com/google-gemini/gemini-cli) — L'agent en ligne de commande de Google
