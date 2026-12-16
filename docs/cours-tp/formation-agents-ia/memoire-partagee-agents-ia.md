---
title: "La mémoire partagée des agents IA : une IA qui se souvient de tout, sur tous vos appareils"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - memoire
  - skills
  - github
  - obsidian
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

# La mémoire partagée des agents IA

!!! abstract "Résumé"
    Un agent IA oublie tout d'une conversation à l'autre, et ce qu'il apprend sur votre ordinateur ne suit pas sur votre téléphone ni dans un autre agent. Cet article explique **pourquoi** les agents oublient, ce que proposent les mémoires intégrées de ChatGPT, Claude, Gemini et Vibe (ex-Le Chat), à quoi servent les fichiers d'instructions comme `AGENTS.md`, puis présente deux façons de construire une **mémoire commune** à tous vos appareils et à tous vos agents : **Skillshare + GitHub** et **Obsidian + GitHub**.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 30 min de lecture |
| Module | Les super-pouvoirs des agents, du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Activer, consulter et nettoyer la mémoire de ChatGPT, Claude, Gemini et Vibe
- Écrire un premier fichier AGENTS.md / CLAUDE.md pour un projet
- Créer un compte GitHub et un dépôt privé « memoire-agents »
- Installer Skillshare, y ranger ses skills et les synchroniser vers Claude Code, Codex et Antigravity
- Retrouver la même configuration sur un deuxième ordinateur (clone du dépôt + skillshare sync)
- Créer un coffre Obsidian, le versionner avec le plugin Git et le faire lire/compléter par Claude Code et Codex
-->

---

## Pourquoi votre IA vous oublie

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous avez déjà expliqué 10 fois la même chose à ChatGPT ? Ce n'est pas un bug. »
- « Votre IA a la mémoire d'un poisson rouge. Voici pourquoi. »
- « Chaque nouvelle conversation, votre agent repart de zéro. »
Message clé : un modèle d'IA ne retient rien entre deux conversations ; il ne « voit » que ce qu'on met dans sa fenêtre de contexte.
-->

Un modèle d'IA (voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md)) n'apprend **rien** pendant qu'il discute avec vous. Il a été entraîné une fois pour toutes, puis il est figé. À chaque message, il relit simplement la conversation en cours, ce qu'on appelle sa **fenêtre de contexte**.

Conséquences :

- **Nouvelle conversation = page blanche.** L'agent ne sait plus ce que vous lui avez dit hier.
- **Conversation trop longue = début oublié.** Quand la fenêtre de contexte est pleine, les premiers échanges sont résumés ou effacés.
- **Autre appareil, autre agent = autre mémoire.** Ce que Claude Code a appris sur votre PC, Codex sur votre portable ne le sait pas. (Les applications de chatbot, elles, retrouvent leur mémoire sur tous vos appareils grâce à votre compte, mais elle reste propre à chaque fournisseur.)

!!! info "Analogie"
    Un agent IA ressemble à un consultant brillant qu'on appelle chaque matin… mais qui ne se souvient jamais de la veille. Pour qu'il soit efficace, il faut lui laisser un **carnet de bord** à lire en arrivant. Toute la question de la mémoire, c'est : où ranger ce carnet, et comment faire pour que tous vos consultants lisent le même ?

## La mémoire intégrée des chatbots

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT se souvient de vous. Savez-vous ce qu'il a retenu ? »
- « Allez voir ce que votre IA sait sur vous. Vous allez être surpris. »
Message clé : ChatGPT, Claude, Gemini et Vibe ont une mémoire intégrée, pratique mais enfermée chez chaque fournisseur.
-->

Les grands chatbots (voir [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md)) ont ajouté une **mémoire** : ils notent automatiquement ce qui semble important (votre métier, vos préférences, vos projets) et le relisent au début des conversations suivantes. Le modèle, lui, n'apprend toujours rien : l'application lui remet simplement ces notes dans sa fenêtre de contexte.

| Chatbot | Éditeur | Mémoire |
|---|---|---|
| ChatGPT | OpenAI | Souvenirs enregistrés et prise en compte de l'historique des conversations |
| Claude | Anthropic | Mémoire des conversations et des projets |
| Gemini | Google | Informations enregistrées et contexte personnel |
| Vibe | Mistral AI | Fonction « Souvenirs » (*Memories*), consultable et modifiable |

Ces mémoires sont pratiques, mais elles ont trois limites :

- **Elles sont enfermées chez chaque fournisseur.** Ce que ChatGPT sait de vous, Claude ne le sait pas (certains outils proposent toutefois d'importer une mémoire depuis un concurrent).
- **Elles sont souvent floues.** L'IA choisit elle-même quoi retenir, et résume.
- **Elles ne suivent pas toujours dans les agents de code** comme Claude Code ou Codex, qui ont leur propre fonctionnement.

!!! tip "Bon réflexe"
    Dans les paramètres de chaque application, ouvrez la section **Mémoire** (ou *Personnalisation*) pour voir ce qui a été retenu, corriger et supprimer. Vous pouvez aussi désactiver la mémoire, ou utiliser une conversation temporaire qui ne laisse pas de trace.

## Les fichiers d'instructions : AGENTS.md, CLAUDE.md, GEMINI.md

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un simple fichier texte et votre agent sait tout de votre projet. »
- « AGENTS.md : le mode d'emploi que tous les agents lisent en arrivant. »
Message clé : un fichier d'instructions posé dans un dossier est lu automatiquement par l'agent à chaque session.
-->

Les agents avec harness (voir [Les agents IA avec harness](agents-ia-harness-claude-code-codex-antigravity.md)) utilisent une mémoire beaucoup plus simple et plus fiable : un **fichier texte** posé dans le dossier du projet, que l'agent lit automatiquement à chaque nouvelle session.

| Fichier | Lu par |
|---|---|
| `AGENTS.md` | Standard ouvert lu par Codex, GitHub Copilot, Grok Build (ex-Cursor), Antigravity et de nombreux autres agents |
| `CLAUDE.md` | Claude Code |
| `GEMINI.md` | Antigravity, Gemini CLI |

On y écrit ce que l'agent doit savoir **avant** de commencer : à quoi sert le projet, comment il est organisé, les règles à respecter, les erreurs à éviter.

```markdown title="AGENTS.md"
# Boutique en ligne « Les Bougies de Léa »

- Langue : toujours en français, vouvoiement des clients.
- Les fiches produits sont dans le dossier `produits/`, une fiche par bougie.
- Prix toujours TTC, avec deux décimales.
- Ne jamais publier un produit sans photo.
- Journal des décisions : voir `journal.md` (le lire avant de commencer, le compléter à la fin).
```

!!! tip "Un seul fichier pour tous les agents"
    Pour éviter d'écrire trois fois la même chose, beaucoup de gens écrivent tout dans `AGENTS.md` et mettent simplement dans `CLAUDE.md` une ligne qui y renvoie (Claude Code sait importer un autre fichier avec la syntaxe `@AGENTS.md`).

Il existe aussi des fichiers d'instructions **personnels**, valables pour tous vos projets, rangés dans votre dossier utilisateur (par exemple `~/.claude/CLAUDE.md` pour Claude Code). On y met vos préférences générales : « Réponds en français », « Explique avant d'agir ».

## Le vrai problème : plusieurs appareils, plusieurs agents

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Claude Code sur le PC, Codex sur le portable, Hermes sur un serveur… et aucun ne sait ce que fait l'autre. »
- « Votre IA du bureau et celle de la maison ne se parlent pas. Il y a une solution. »
Message clé : sans mémoire commune, chaque agent sur chaque appareil a sa propre mémoire isolée.
-->

Très vite, on utilise **plusieurs agents** sur **plusieurs appareils** :

- Claude Code sur le PC Windows du bureau ;
- Codex ou Antigravity sur l'ordinateur portable ;
- Hermes sur un petit serveur loué (un VPS, voir [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md)), joignable depuis le téléphone ;
- l'application ChatGPT ou Claude sur le téléphone.

Chacun a ses propres skills, ses propres fichiers d'instructions et sa propre mémoire. Vous améliorez une skill sur le PC ? Le portable ne le sait pas. Hermes a avancé sur un dossier cette nuit ? Claude Code l'ignore le lendemain matin.

La solution est de **ranger la mémoire à un seul endroit**, accessible depuis partout, et de la **synchroniser**. Cet endroit, c'est le plus souvent **GitHub**.

![Mémoire partagée : au centre, un dépôt GitHub privé qui contient les skills, le fichier AGENTS.md et un coffre de notes Obsidian ; autour, trois appareils (PC Windows avec Claude Code, ordinateur portable avec Codex et Antigravity, serveur VPS avec Hermes) qui récupèrent et envoient les modifications vers ce dépôt ; le téléphone parle à Hermes par messagerie](images/memoire-partagee-agents-ia/schema-memoire-partagee-github.svg){ loading=lazy }
/// caption
Une seule mémoire sur GitHub, lue et complétée par tous les agents, sur tous les appareils.
///

## Git et GitHub expliqués simplement

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « GitHub, ce n'est pas que pour les développeurs. C'est le meilleur cloud pour la mémoire de votre IA. »
- « Git, c'est le "Ctrl+Z" infini de vos fichiers. »
Message clé : Git garde l'historique de chaque modification, GitHub stocke ce dossier en ligne pour le retrouver partout.
-->

**Git** est un logiciel qui garde l'**historique complet** d'un dossier : chaque modification que l'on enregistre (un *commit*) est conservée avec sa date, son auteur et un petit message. On peut revenir à n'importe quelle version passée. Voir [Installer et configurer Git](../../logiciels/installer-configurer-git-versionner-projets.md).

**GitHub** est un site (appartenant à Microsoft) qui **héberge** ces dossiers suivis par Git, qu'on appelle des **dépôts** (*repositories*). Un dépôt peut être **public** (visible par tous) ou **privé** (visible seulement par vous et les personnes que vous invitez). Pour une mémoire, on choisit **toujours un dépôt privé**.

Le vocabulaire minimal :

| Mot | Ce que ça veut dire | Analogie |
|---|---|---|
| **Dépôt** | Le dossier suivi par Git | Le classeur |
| **Commit** | Un enregistrement de modifications, avec un message | Une page datée et signée ajoutée au classeur |
| **Push** | Envoyer ses commits vers GitHub | Ranger le classeur au bureau central |
| **Pull** | Récupérer les commits des autres depuis GitHub | Reprendre la dernière version du classeur |
| **Clone** | Copier un dépôt GitHub sur un nouvel appareil | Faire une copie du classeur pour un nouveau bureau |

Pourquoi GitHub plutôt qu'un simple Google Drive ? Parce que les agents IA **savent parfaitement utiliser Git** (c'est leur outil quotidien), que chaque modification est **tracée** (on sait quel agent a changé quoi, si chacun signe ses commits avec son nom) et qu'on peut **annuler** une modification malheureuse.

!!! tip "Outils similaires"
    GitLab (qui peut être auto-hébergé, voir [Déployer GitLab CE](../../logiciels/deployer-gitlab-ce-auto-hebergee-docker-compose-ubuntu-server.md)), Codeberg ou Gitea/Forgejo font la même chose que GitHub.

## Solution 1 : Skillshare + GitHub pour partager ses skills

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Une skill créée une fois, disponible dans Claude Code, Codex et Antigravity. »
- « J'améliore une skill sur mon PC, elle est à jour sur mon portable. Voici comment. »
Message clé : Skillshare garde un seul dossier de skills et le recopie dans tous vos agents ; GitHub le transporte d'un appareil à l'autre.
-->

Chaque agent range ses [skills](skills-agents-ia.md) dans **son propre dossier**. Sans outil, il faudrait copier chaque skill à la main dans le dossier de Claude Code, puis dans celui de Codex, puis dans celui d'Antigravity… et recommencer à chaque modification.

**Skillshare** est un petit outil gratuit et open source, utilisé en **ligne de commande** (on tape des commandes dans un terminal). Son principe :

1. Vous gardez **un seul dossier central** de skills.
2. Skillshare **relie** ce dossier aux dossiers de skills de chaque agent installé (Claude Code, Codex, Grok Build (ex-Cursor), Gemini CLI, Antigravity…), le plus souvent par des *liens symboliques* (des raccourcis que les logiciels voient comme de vrais dossiers), ou par une simple copie si besoin.
3. Vous modifiez une skill **à un seul endroit** : tous les agents voient la nouvelle version.

![Skillshare : un dossier central de skills, versionné dans un dépôt GitHub privé, relié aux dossiers de skills de Claude Code, Codex, Antigravity et Gemini CLI ; sur un deuxième ordinateur, on récupère le dépôt puis on lance la synchronisation pour retrouver les mêmes skills](images/memoire-partagee-agents-ia/schema-skillshare-github.svg){ loading=lazy }
/// caption
Skillshare répartit les skills entre les agents d'un appareil ; GitHub les transporte d'un appareil à l'autre.
///

### Les commandes principales

| Commande | Ce qu'elle fait |
|---|---|
| `skillshare install <source>` | Installe une skill depuis GitHub ou un dossier local |
| `skillshare sync` | Recopie (ou relie) le dossier central vers tous les agents |
| `skillshare collect` | Récupère dans le dossier central une skill créée directement dans un agent |
| `skillshare list` | Liste les skills |
| `skillshare status` | Montre l'état de la synchronisation |

### Ajouter GitHub pour passer d'un appareil à l'autre

Skillshare synchronise les agents **d'un même appareil**. Pour retrouver les skills sur **tous** vos appareils, il suffit de faire du dossier central un **dépôt Git** envoyé sur GitHub (en privé) :

- sur le PC : vous modifiez une skill, puis vous faites un *commit* et un *push* ;
- sur le portable : vous faites un *pull*, puis `skillshare sync`.

Skillshare sait aussi le faire en une commande : `skillshare push` (commit et push) et `skillshare pull` (pull puis synchronisation).

Vous pouvez demander à votre agent de faire ces opérations pour vous : « Enregistre mes skills sur GitHub », « Récupère mes dernières skills et synchronise-les ».

!!! tip "Pour aller plus loin"
    - **`gh skill`** : depuis avril 2026, l'outil officiel en ligne de commande de GitHub sait installer et mettre à jour des skills pour plusieurs agents (Copilot, Claude Code, Grok Build (ex-Cursor), Codex, Gemini CLI…).
    - D'autres outils de synchronisation de skills existent, souvent de petits projets publiés sur GitHub : vérifiez leur sérieux avant de les installer. Le principe reste le même : une source unique, des copies partout.

## Solution 2 : un coffre Obsidian sur GitHub comme mémoire commune

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « J'ai donné un deuxième cerveau à toutes mes IA. Il s'appelle Obsidian. »
- « Vos notes, lues et complétées par Claude, Codex et Hermes. »
- « Le carnet de bord que tous vos agents lisent en arrivant le matin. »
Message clé : un coffre Obsidian (des notes Markdown) versionné sur GitHub devient une mémoire lisible par vous et par tous vos agents.
-->

Les skills disent **comment** faire. Mais il faut aussi se souvenir de **ce qui a été fait** : décisions, avancement des projets, contacts, idées. C'est le rôle d'une base de notes partagée.

**Obsidian** est une application gratuite de prise de notes. Sa particularité : vos notes sont de **simples fichiers texte Markdown** rangés dans un dossier de votre ordinateur, qu'on appelle un **coffre** (*vault*). Voir [Obsidian : créer sa base de connaissances](../../logiciels/obsidian-base-connaissances-technique-markdown.md).

Ce format est idéal pour les agents IA : ils lisent et écrivent du Markdown naturellement. Il suffit donc de :

1. créer un coffre Obsidian ;
2. en faire un **dépôt Git privé** sur GitHub (le module communautaire *Obsidian Git* automatise les commits, push et pull depuis Obsidian) ;
3. dire à chaque agent, dans son `AGENTS.md` ou `CLAUDE.md` : « Avant de commencer, lis `journal.md` et la note du projet concerné ; à la fin, ajoute un résumé de ce que tu as fait ».

### Ce qu'on peut mettre dans le coffre

```text
memoire/                      ← le coffre Obsidian = le dépôt GitHub privé
├── AGENTS.md                 ← les règles communes à tous les agents
├── journal.md                ← le carnet de bord daté : qui a fait quoi, quand
├── projets/
│   ├── site-boutique.md      ← avancement, décisions, prochaines étapes
│   └── salon-mars-2027.md
├── personnes/
│   └── fournisseurs.md       ← contacts utiles (sans données sensibles)
└── idees.md
```

### Une journée avec une mémoire commune

!!! example "Exemple concret"
    - **8 h, au bureau** : Claude Code lit `journal.md`, voit que la page « Livraison » du site doit être réécrite, la réécrit et note dans le journal : « Page Livraison réécrite, reste à ajouter les tarifs Belgique ».
    - **13 h, sur le téléphone** : vous envoyez un message vocal à Hermes, installé sur un serveur : « Note que le transporteur augmente ses tarifs de 5 % en janvier ». Hermes ajoute l'information dans `projets/site-boutique.md` et l'envoie sur GitHub.
    - **20 h, sur le portable** : Codex récupère le coffre, lit le journal et la note du projet, et ajoute les tarifs Belgique **en tenant compte de la hausse de 5 %**, sans que vous ayez rien réexpliqué.

    Et vous, vous pouvez tout relire dans Obsidian, avec l'historique complet sur GitHub.

## Mémoire partagée : ce qu'il ne faut JAMAIS y mettre

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « L'erreur que font 9 débutants sur 10 avec la mémoire de leur IA. »
- « Votre mot de passe n'a rien à faire dans la mémoire de votre agent. »
Message clé : jamais de mot de passe, de clé API ni de donnée sensible dans la mémoire d'un agent ; on utilise un coffre-fort de secrets.
-->

Tout ce qui est dans la mémoire est **relu par les agents**, recopié sur plusieurs appareils et conservé dans l'historique Git **pour toujours** (même si vous l'effacez ensuite, l'ancienne version reste dans l'historique). Si un mot de passe ou une clé y est passé par erreur, considérez-le comme **compromis** : changez-le ou supprimez la clé, puis créez-en une nouvelle.

!!! danger "À ne jamais mettre dans une mémoire, un AGENTS.md ou un coffre de notes"
    - Mots de passe, codes, clés API, jetons d'accès.
    - Numéros de carte bancaire, IBAN complets.
    - Données de santé, numéros de sécurité sociale.
    - Données personnelles de clients au-delà du strict nécessaire (RGPD).

Pour les mots de passe et les clés, on utilise un **coffre-fort de secrets** que l'agent peut utiliser sans jamais lire le secret : voir [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).

Autres bonnes pratiques :

- [x] Dépôt GitHub **privé**, avec la double authentification activée sur le compte.
- [x] Mémoire **courte et à jour** : un agent lit mieux 2 pages claires que 50 pages en vrac. Faites régulièrement le ménage (ou demandez à un agent de le faire).
- [x] Séparer ce qui est **public** (méthodes, skills génériques) de ce qui est **privé** (projets clients).

## Les autres solutions de mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Pas fan de GitHub ? Voici 5 autres façons de donner de la mémoire à vos agents. »
Message clé : Obsidian Sync, Syncthing, les serveurs MCP de mémoire, la mémoire intégrée de Hermes et les projets des chatbots sont d'autres options.
-->

| Solution | Principe | Pour qui |
|---|---|---|
| **Obsidian Sync** | Service payant d'Obsidian qui synchronise le coffre entre vos appareils, avec chiffrement | Ceux qui veulent synchroniser leurs notes sans Git |
| **Syncthing** | Logiciel libre qui synchronise un dossier directement entre vos appareils, sans cloud | Ceux qui veulent garder tout chez eux |
| **Serveurs MCP de mémoire** | Un connecteur MCP (voir [Connecter un agent à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md)) qui offre à n'importe quel agent des outils « retenir » et « rechercher un souvenir » : serveur *memory* de référence du projet MCP, Mem0 / OpenMemory, Basic Memory (qui écrit des notes Markdown compatibles Obsidian)… | Ceux qui veulent une mémoire commune à des agents de marques différentes |
| **Mémoire intégrée de Hermes** | Hermes tient ses propres notes sur vous et vos projets et peut rechercher dans ses conversations passées (voir [Les agents autonomes et proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md)) | Ceux qui passent surtout par un agent personnel |
| **Projets des chatbots** | Les « Projets » de ChatGPT et Claude, les « Gems » de Gemini regroupent des documents et des consignes communes | Usage simple dans un seul chatbot |

On peut combiner plusieurs solutions : par exemple Skillshare + GitHub pour les skills, et un coffre Obsidian sur GitHub pour le journal de bord.

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « La mémoire des agents IA en une image. Enregistrez-la. »
Message clé : contexte = mémoire de travail, fichiers d'instructions = règles, Skillshare = skills partout, Obsidian + GitHub = journal commun.
-->

| Besoin | Solution |
|---|---|
| Que le chatbot se souvienne de mes préférences | Mémoire intégrée (ChatGPT, Claude, Gemini, Vibe) |
| Que l'agent connaisse les règles d'un projet | Fichier `AGENTS.md` / `CLAUDE.md` / `GEMINI.md` dans le dossier |
| Les mêmes skills dans tous mes agents | Skillshare (ou `gh skill`) |
| Les mêmes skills sur tous mes appareils | Dossier de skills dans un dépôt GitHub privé |
| Un journal de bord commun à tous mes agents | Coffre Obsidian versionné sur GitHub |
| Des mots de passe et des clés | **Jamais en mémoire** : coffre-fort de secrets |

## Glossaire

Fenêtre de contexte
:   Quantité de texte qu'un modèle peut « voir » en même temps ; c'est sa mémoire de travail pendant une conversation.

Mémoire (d'un agent)
:   Informations conservées entre deux conversations pour que l'agent s'en souvienne.

AGENTS.md
:   Fichier d'instructions au format standard, lu automatiquement par de nombreux agents en arrivant dans un dossier.

Git
:   Logiciel qui enregistre l'historique de toutes les modifications d'un dossier.

GitHub
:   Site qui héberge des dépôts Git, publics ou privés, accessibles depuis tous vos appareils.

Dépôt (repository)
:   Dossier suivi par Git, avec tout son historique.

Commit, push, pull
:   Enregistrer une modification, l'envoyer sur GitHub, récupérer les modifications des autres.

Skillshare
:   Outil open source en ligne de commande qui garde un dossier central de skills et le synchronise vers tous les agents installés.

Obsidian
:   Application de prise de notes qui stocke les notes en fichiers Markdown dans un dossier appelé coffre.

Lien symbolique
:   Raccourci vers un dossier ou un fichier, que les logiciels utilisent comme s'il s'agissait de l'original.

Retrouvez les principaux termes de la formation dans [le glossaire complet](glossaire-ia.md).

## Questions de révision

1. Pourquoi un agent IA ne se souvient-il pas d'une conversation à l'autre ?
2. Quelle est la principale limite des mémoires intégrées de ChatGPT, Claude ou Gemini ?
3. À quoi sert un fichier `AGENTS.md` ?
4. Quel est le rôle de Skillshare, et quel est celui de GitHub, dans la solution « Skillshare + GitHub » ?
5. Pourquoi ne faut-il jamais mettre un mot de passe dans un coffre Obsidian versionné sur GitHub, même si le dépôt est privé ?

??? success "Corrigé"
    1. Le modèle est **figé** après son entraînement : il n'apprend rien en discutant. Il ne voit que ce qui est dans sa **fenêtre de contexte**, c'est-à-dire la conversation en cours (plus, éventuellement, les notes de mémoire que l'application y ajoute).
    2. Elles sont **enfermées chez chaque fournisseur** (ce que sait ChatGPT, Claude ne le sait pas), souvent floues et pas toujours disponibles dans les agents de code.
    3. C'est un fichier d'instructions posé dans un dossier, **lu automatiquement** par l'agent à chaque session : il y trouve le but du projet, son organisation et les règles à respecter.
    4. **Skillshare** recopie (ou relie) un dossier central de skills vers les dossiers de **tous les agents d'un même appareil**. **GitHub** transporte ce dossier central **d'un appareil à l'autre**.
    5. Parce que le contenu est relu par les agents, copié sur plusieurs appareils et conservé **dans l'historique Git pour toujours**. Une fuite (compte piraté, dépôt rendu public par erreur, agent manipulé) exposerait le secret. Les secrets vont dans un **coffre-fort de secrets** ; un secret publié par erreur doit être changé.

## Ressources

- [Skillshare (GitHub)](https://github.com/runkids/skillshare) — Synchroniser ses skills entre Claude Code, Codex, Grok Build (ex-Cursor), Gemini CLI, Antigravity…
- [GitHub — gérer des skills avec GitHub CLI](https://blog.github.com/changelog/2026-04-17-manage-agent-skills-with-github-cli/) — La commande `gh skill`
- [AGENTS.md](https://agents.md) — Le format standard des fichiers d'instructions pour agents
- [Claude Code — gérer la mémoire](https://code.claude.com/docs/en/memory) — Les fichiers `CLAUDE.md`
- [Obsidian](https://obsidian.md) — Application de notes en Markdown
- [Obsidian Git](https://github.com/Vinzent03/obsidian-git) — Module communautaire pour versionner un coffre avec Git
- [Syncthing](https://syncthing.net) — Synchronisation de dossiers entre appareils, sans cloud
- [Serveurs MCP de référence](https://github.com/modelcontextprotocol/servers) — Dont le serveur *memory*
