---
title: "Connecter un agent IA à vos applications : MCP, clé API, OAuth et CLI expliqués simplement"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - mcp
  - api
  - oauth
  - saas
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

# Connecter un agent IA à vos applications

!!! abstract "Résumé"
    Un agent IA devient vraiment utile quand il peut **agir** dans les services que vous utilisez déjà : lire vos e-mails Gmail, ranger un fichier dans Google Drive, créer un visuel Canva, ouvrir un ticket GitHub, envoyer un message Teams, démarrer un serveur sur AWS…

    Cet article explique ce qu'est un **SaaS**, puis les quatre grandes façons de relier un agent à ces services : le **MCP** (la prise universelle), la **clé API** (le badge d'accès), l'**OAuth** (« Se connecter avec Google ») et la **CLI** (les outils en ligne de commande). Il se termine par des exemples concrets plateforme par plateforme et par la règle d'or : ne donner que les droits nécessaires.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 35 min de lecture |
| Module | Les super-pouvoirs des agents, du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Activer les connecteurs Gmail, Google Drive et Google Agenda dans l'application Claude (et l'équivalent dans ChatGPT / Vibe (ex-Le Chat))
- Connecter le MCP Canva et créer un visuel depuis une conversation
- Ajouter un serveur MCP à Claude Code, Codex et Antigravity (MCP GitHub par exemple)
- Générer une clé API (OpenAI, Anthropic ou Google AI Studio) et la ranger dans un coffre de secrets
- Installer et authentifier une CLI : gh (GitHub), puis gcloud / az / aws
- Révoquer une autorisation OAuth donnée à une application (compte Google, compte Microsoft)
-->

---

## Pourquoi connecter son agent à ses applications ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre IA sait tout faire… sauf ouvrir votre boîte mail. Jusqu'à aujourd'hui. »
- « Arrêtez de copier-coller entre ChatGPT et vos applications. »
- « Une IA sans connexion, c'est un cerveau sans mains. »
Message clé : une IA connectée à vos services ne se contente plus de conseiller, elle agit directement dedans.
-->

Sans connexion, un chatbot est un **conseiller** : il vous dit quoi écrire, et c'est vous qui copiez-collez dans Gmail, dans Canva ou dans votre logiciel de facturation.

Avec des connexions, un agent devient un **assistant qui agit** :

- « Retrouve le dernier e-mail du comptable et range sa pièce jointe dans le dossier *Compta 2026* de mon Drive. »
- « Crée un visuel Canva pour annoncer nos horaires de Noël, à nos couleurs. »
- « Ajoute un rendez-vous jeudi 10 h avec Mme Martin dans mon agenda et envoie-lui une confirmation. »
- « Ouvre un ticket GitHub pour le bug que je viens de te décrire. »

!!! info "Analogie"
    Un agent IA sans connexion, c'est un **cerveau sans mains**. Les connexions lui donnent des mains, et surtout des **clés** pour entrer dans les bonnes pièces de la maison. Toute la question est de savoir **quelles clés** on lui donne.

## Un SaaS, c'est quoi ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Gmail, Canva, Notion… vous utilisez des SaaS tous les jours sans le savoir. »
- « SaaS : 4 lettres qu'il faut comprendre pour parler d'agents IA. »
Message clé : un SaaS est un logiciel qu'on utilise en ligne, sans l'installer ; c'est là que vivent vos données.
-->

**SaaS** signifie *Software as a Service*, « logiciel en tant que service ». C'est un logiciel que vous **utilisez en ligne**, dans votre navigateur ou une application, **sans l'installer** ni le maintenir vous-même. Le plus souvent, vous payez un abonnement (ou vous l'utilisez gratuitement avec des limites).

Exemples : Gmail, Google Drive, Google Agenda, Canva, Notion, Slack, Microsoft 365 (Outlook, Teams, OneDrive), Dropbox, Shopify, Stripe, votre logiciel de facturation en ligne, votre CRM…

Les grandes **plateformes cloud** (Google Cloud, Microsoft Azure, Amazon Web Services ou AWS) fonctionnent sur le même principe, mais elles louent des briques techniques (serveurs, bases de données, stockage) plutôt que des applications prêtes à l'emploi.

Le point important : **vos données vivent chez ces services**. Pour qu'un agent puisse y travailler, il faut qu'il puisse s'y connecter, avec votre autorisation.

## Les quatre façons de connecter un agent

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « MCP, API, OAuth, CLI : les 4 façons de donner des mains à votre IA. »
- « Il n'y a que 4 façons de brancher une IA sur vos applis. Les voici. »
Message clé : MCP, clé API, OAuth et CLI sont les quatre grands moyens de connexion ; le navigateur est le dernier recours.
-->

| Moyen | En une phrase | Analogie |
|---|---|---|
| **MCP** | Un connecteur standard qui présente à l'agent les outils d'un service | Une **prise USB-C** universelle |
| **Clé API** | Un code secret qui identifie votre compte (ou votre programme) auprès d'un service | Un **badge d'accès** |
| **OAuth** | Vous autorisez l'agent via la page de connexion officielle, sans donner votre mot de passe | Le **double des clés** limité que l'on donne à un artisan |
| **CLI** | Un programme en ligne de commande que l'agent tape dans un terminal | La **télécommande** du service |

Ces moyens se **combinent** souvent : un connecteur MCP utilise en coulisses une connexion OAuth ou une clé API ; une CLI se connecte le plus souvent avec OAuth (parfois avec une clé).

Et quand rien de tout cela n'existe, l'agent peut encore **utiliser un navigateur** comme un humain (voir [Les agents IA et le navigateur web](agents-ia-navigateur-web.md)).

![L'agent IA au centre, relié à quatre types de connexion : MCP (prise universelle), clé API (badge), OAuth (autorisation sans mot de passe) et CLI (commandes dans un terminal) ; autour, les services qu'il peut atteindre : Gmail, Google Drive, Google Agenda, Canva, Notion, Slack, GitHub, Microsoft 365, Google Cloud, Azure, AWS et Stripe ; en bas, le navigateur en dernier recours](images/connecter-agent-ia-applications-mcp-api-oauth-cli/schema-agent-connexions-saas.svg){ loading=lazy }
/// caption
Quatre types de connexion pour atteindre vos services, et le navigateur en dernier recours.
///

## Le MCP : la prise universelle des IA

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « MCP : le mot que toute la tech répète. Explication en 45 secondes. »
- « Le MCP, c'est l'USB-C de l'intelligence artificielle. »
- « Grâce au MCP, une même connexion marche avec Claude, ChatGPT et Gemini. »
Message clé : le MCP est un standard ouvert qui permet à tout agent compatible d'utiliser les outils de tout service qui propose un serveur MCP.
-->

Le **MCP** (*Model Context Protocol*, « protocole de contexte pour modèles ») est un **standard ouvert** lancé par Anthropic fin 2024. Fin 2025, il a été confié à une fondation neutre de la **Linux Foundation** (l'*Agentic AI Foundation*). Il est aujourd'hui adopté par OpenAI, Google, Microsoft, Mistral et la plupart des outils d'IA.

### Le problème qu'il résout

Avant le MCP, chaque outil d'IA devait développer **sa propre** connexion à Gmail, **sa propre** connexion à GitHub, etc. Avec le MCP, un service écrit **un seul** connecteur, appelé **serveur MCP**, et tous les agents compatibles peuvent l'utiliser. Côté agent, la partie qui se branche sur ces serveurs s'appelle le **client MCP** : il est intégré à Claude, ChatGPT, Vibe, Claude Code, Codex, etc.

!!! info "Analogie"
    Avant l'USB-C, chaque téléphone avait son chargeur. Avec l'USB-C, un seul câble marche partout. Le MCP fait la même chose entre les IA et les services : **un connecteur, tous les agents**.

### Comment ça marche, simplement

Un serveur MCP présente surtout à l'agent une **liste d'outils**, avec une description pour chacun (il peut aussi fournir des documents ou des modèles de consignes). Par exemple, pour un serveur MCP d'agenda :

- `lister_evenements` — « Liste les événements entre deux dates » ;
- `creer_evenement` — « Crée un événement avec un titre, une date et des invités ».

Quand vous dites « Ajoute un rendez-vous jeudi 10 h », l'agent voit qu'il dispose de l'outil `creer_evenement`, l'appelle avec les bons paramètres, et vous montre le résultat. Selon les réglages, il vous **demande confirmation** avant. C'est toujours le modèle qui décide d'appeler un outil : le MCP ne fait que lui présenter les outils disponibles et transmettre ses demandes.

### MCP local ou MCP distant

| Type | Où il tourne | Exemple |
|---|---|---|
| **MCP local** | Sur votre ordinateur, lancé par l'agent | Un serveur MCP qui accède à vos fichiers ou à un navigateur |
| **MCP distant** | Chez l'éditeur du service, accessible par Internet | Les serveurs MCP officiels de GitHub, Notion, Canva, Stripe… |

Techniquement, un MCP local dialogue avec l'agent directement sur votre machine, tandis qu'un MCP distant est joint par Internet, comme un site web (en HTTP).

Les MCP distants se connectent le plus souvent avec **OAuth** : vous cliquez sur « Connecter », une page officielle du service s'ouvre, vous acceptez, et c'est fait.

!!! warning "Un MCP peut être dangereux"
    Un serveur MCP local est un **programme** qui tourne sur votre machine. Un serveur MCP distant, lui, reçoit les données que l'agent lui transmet, et les descriptions de ses outils peuvent contenir des consignes piégées (injection de prompt). Comme pour les [skills](skills-agents-ia.md), on n'ajoute que des serveurs MCP **officiels ou de confiance**.

## La clé API : le badge d'accès

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Une clé API, c'est comme le badge de votre bureau. Si quelqu'un le vole… »
- « API : 3 lettres derrière toutes les applis que vous utilisez. »
Message clé : une clé API est un code secret qui permet à un programme d'utiliser un service en votre nom ; elle se protège comme un mot de passe.
-->

### D'abord, une API

Une **API** (*Application Programming Interface*, « interface de programmation ») est la **porte d'entrée réservée aux programmes** d'un service. Les humains utilisent l'interface graphique (boutons, menus) ; les programmes utilisent l'API (des demandes et des réponses en texte structuré).

!!! info "Analogie"
    Au restaurant, vous lisez le menu et parlez au serveur : c'est l'interface pour les humains. Les fournisseurs, eux, passent par **la porte de service** avec un bon de commande normalisé : c'est l'API.

### Puis, la clé API

Une **clé API** est un **long code secret** (par exemple `sk-…` suivi de dizaines de caractères) que le service vous donne et qui dit : « Celui qui présente ce code a le droit d'utiliser l'API au nom de ce compte ».

On génère une clé API dans les **paramètres développeur** du service : console d'OpenAI, d'Anthropic, Google AI Studio, tableau de bord Stripe, paramètres d'un CRM… On peut souvent lui donner un **nom** et, selon les services, des **droits limités** (lecture seule par exemple) et une **date d'expiration**. La clé n'est souvent affichée **qu'une seule fois**, au moment de sa création.

!!! danger "Une clé API = un mot de passe"
    - Celui qui a la clé peut agir **à votre place**, et parfois **dépenser votre argent** (une clé d'API d'IA est facturée à l'usage).
    - On ne la colle **jamais** dans une conversation, un e-mail, un document partagé ou un dépôt GitHub.
    - On la range dans un **coffre-fort de secrets** que l'agent peut utiliser sans la voir : voir [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).
    - Si une clé a fuité (ou au moindre doute), on la **supprime** immédiatement dans les paramètres du service et on en crée une nouvelle.

## L'OAuth : autoriser sans donner son mot de passe

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le bouton "Se connecter avec Google" cache une technologie géniale. »
- « Ne donnez JAMAIS votre mot de passe à une IA. Il y a mieux : l'OAuth. »
- « Vous avez autorisé 50 applis à lire vos mails ? Allez vérifier. »
Message clé : avec OAuth, vous autorisez un agent sur la page officielle du service, avec des droits limités et révocables, sans jamais lui confier votre mot de passe.
-->

Vous connaissez déjà l'OAuth : c'est le mécanisme utilisé quand vous cliquez sur **« Se connecter avec Google »** ou **« Se connecter avec Microsoft »** (techniquement, ces boutons de connexion utilisent une variante bâtie sur OAuth). Pour un agent, l'OAuth sert à **autoriser** un accès précis à votre compte.

### Comment ça se passe

1. Dans votre agent, vous cliquez sur **« Connecter Gmail »**.
2. Une page **officielle de Google** s'ouvre (vérifiez l'adresse : `accounts.google.com`). C'est **à Google** que vous donnez votre mot de passe (si vous n'êtes pas déjà connecté), pas à l'agent.
3. Google affiche la liste de ce que l'agent demande : « Lire vos e-mails », « Créer des brouillons »… Ce sont les **portées** (*scopes*) de l'autorisation.
4. Vous acceptez (ou refusez).
5. Google remet à l'agent un **jeton d'accès** (*token*) : un laissez-passer limité aux portées acceptées, souvent valable peu de temps et renouvelé automatiquement tant que vous ne retirez pas l'autorisation.

![Le parcours OAuth : l'utilisateur clique sur Connecter dans l'agent ; la page officielle du service s'ouvre et l'utilisateur y saisit son mot de passe ; le service affiche les autorisations demandées (lire les e-mails, créer des brouillons) ; l'utilisateur accepte ; le service remet à l'agent un jeton limité à ces autorisations ; l'agent n'a jamais vu le mot de passe, et l'utilisateur peut révoquer le jeton à tout moment](images/connecter-agent-ia-applications-mcp-api-oauth-cli/schema-parcours-oauth.svg){ loading=lazy }
/// caption
Avec OAuth, l'agent reçoit un jeton limité et révocable, jamais votre mot de passe.
///

!!! info "Analogie"
    Quand un artisan vient chez vous pendant votre absence, vous ne lui donnez pas votre trousseau complet : vous lui laissez **un double de la clé du garage**, valable le temps du chantier. Et vous pouvez le lui reprendre quand vous voulez.

### Lire attentivement les autorisations

L'écran d'autorisation est **le moment le plus important**. Si un agent qui doit seulement lire votre agenda demande aussi à « Envoyer des e-mails en votre nom » ou à « Supprimer vos fichiers Drive », posez-vous la question.

### Révoquer une autorisation

Vous pouvez à tout moment retirer l'accès donné à une application :

- **Google** : compte Google > *Sécurité* > *Vos connexions à des applications et services tiers* ;
- **Microsoft** : compte Microsoft > *Confidentialité* > *Applications et services* (ou *Mes applications* pour un compte professionnel) ;
- **GitHub** : *Settings* > *Applications* ;
- et, dans chaque agent, la page **Connecteurs** ou **Intégrations** permet de déconnecter un service.

## La CLI : la télécommande des services

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Les agents IA adorent l'écran noir du terminal. Voici pourquoi. »
- « Une seule ligne de commande, et votre IA crée un serveur dans le cloud. »
Message clé : la CLI est un outil en ligne de commande ; les agents avec harness l'utilisent très efficacement pour piloter GitHub, Google Cloud, Azure ou AWS.
-->

Une **CLI** (*Command Line Interface*, « interface en ligne de commande ») est un programme qu'on utilise en **tapant des commandes** dans un **terminal** (la fenêtre de texte, souvent noire, de votre ordinateur) au lieu de cliquer.

Les grands services proposent leur CLI officielle :

| CLI | Service | Exemple de commande |
|---|---|---|
| `gh` | GitHub | `gh issue create --title "Bug sur la page contact" --body "…"` |
| `gcloud` | Google Cloud | `gcloud run deploy` (mettre en ligne une application) |
| `az` | Microsoft Azure | `az vm list` (lister les machines virtuelles) |
| `aws` | Amazon Web Services | `aws s3 ls` (lister les espaces de stockage S3) |
| `m365` | Microsoft 365 (CLI for Microsoft 365, outil open source de la communauté Microsoft) | `m365 teams message send …` |

Pourquoi c'est important pour les agents ? Les **agents avec harness** comme Claude Code, Codex ou Antigravity (voir [Les agents IA avec harness](agents-ia-harness-claude-code-codex-antigravity.md)) savent utiliser un terminal. Pour eux, une CLI est un outil **rapide, précis et bien documenté**. Souvent, une seule ligne suffit là où il faudrait dix clics.

La connexion d'une CLI au service se fait en général **une fois**, souvent par OAuth : `gh auth login`, `gcloud auth login`, `az login` ouvrent la page de connexion officielle dans votre navigateur. La CLI garde ensuite cette connexion sur votre ordinateur.

!!! warning "Une CLI connectée agit avec vos droits"
    Un agent qui utilise une CLI connectée à **votre** compte peut faire tout ce que ce compte a le droit de faire : supprimer un dépôt, éteindre un serveur, créer des ressources payantes… Pour un agent, préférez un compte ou un rôle aux **droits limités**, et gardez la confirmation des commandes activée.

!!! tip "Pour aller plus loin"
    Sur le wiki : [Configurer et utiliser AWS CLI](../../cloud/installer-configurer-aws-cli.md) et [Déployer une application avec Google Cloud Run](../../cloud/deployer-application-docker-google-cloud-run.md).

## Le navigateur : le dernier recours

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Pas d'API ? Pas de problème : votre IA clique à votre place. »
Message clé : quand aucun connecteur n'existe, l'agent peut utiliser le site comme un humain, dans un navigateur, mais c'est plus lent et plus fragile.
-->

Beaucoup de sites (votre mutuelle, l'espace client d'un fournisseur, un site administratif) n'ont ni MCP, ni API, ni CLI. L'agent peut alors **piloter un navigateur** : il regarde la page, clique, remplit les champs, comme vous le feriez.

C'est très puissant, mais plus **lent**, plus **fragile** (le site change, un CAPTCHA bloque) et plus **risqué** (une page piégée peut tenter de manipuler l'agent). Tout est expliqué dans [Les agents IA et le navigateur web](agents-ia-navigateur-web.md).

## Exemples concrets, plateforme par plateforme

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Ce que votre IA peut faire dans Gmail, Canva, Teams et AWS. Liste complète. »
- « 12 applications que votre agent IA peut piloter dès aujourd'hui. »
Message clé : presque tous les services du quotidien et du cloud sont pilotables par un agent, via MCP, OAuth, API ou CLI.
-->

| Plateforme | Ce que l'agent peut faire | Comment il s'y connecte |
|---|---|---|
| **Gmail** | Résumer les e-mails du jour, retrouver une pièce jointe, préparer des brouillons de réponse | Connecteur intégré (OAuth), serveur MCP |
| **Google Drive** | Chercher un document, le résumer, ranger des fichiers, créer un document Google | Connecteur intégré (OAuth), serveur MCP |
| **Google Agenda** | Trouver un créneau libre, créer un rendez-vous, préparer la journée | Connecteur intégré (OAuth), serveur MCP |
| **Canva** | Créer un visuel ou une présentation à partir d'un modèle, l'exporter | Serveur MCP officiel de Canva (OAuth) |
| **Notion** | Rechercher dans vos pages, créer une page de compte rendu, mettre à jour une base | Serveur MCP officiel (OAuth) |
| **Slack** | Résumer un canal, retrouver une discussion, poster un message | Connecteur / serveur MCP (OAuth) |
| **GitHub** | Lire du code, ouvrir et commenter des tickets, créer des demandes de fusion (*pull requests*) | Serveur MCP officiel, CLI `gh` |
| **Microsoft 365** | Lire et rédiger des e-mails Outlook, résumer un fil Teams, chercher dans OneDrive et SharePoint | Connecteurs intégrés (OAuth avec compte Microsoft), CLI `m365` |
| **Google Cloud** | Mettre en ligne une application, lire les journaux d'erreurs, créer une base de données | CLI `gcloud`, serveurs MCP |
| **Microsoft Azure** | Créer une machine virtuelle, surveiller les coûts, gérer le stockage | CLI `az`, serveur MCP Azure de Microsoft |
| **AWS** | Créer un espace de stockage S3, consulter la facture, gérer des serveurs | CLI `aws`, serveurs MCP d'AWS |
| **Stripe** | Retrouver un paiement, créer un lien de paiement, préparer un remboursement | Serveur MCP officiel, clé API à droits restreints |

!!! example "Exemple concret : la matinée d'une gérante d'agence immobilière"
    « Regarde mes e-mails de la nuit, ajoute les demandes de visite dans mon agenda sur les créneaux libres, prépare les réponses de confirmation en brouillon, et crée dans Canva la publication Instagram du nouveau mandat avec les photos du dossier Drive *Mandat Dupont*. »

    Ici, l'agent utilise **quatre connexions** : Gmail, Google Agenda, Google Drive et Canva. Les réponses restent en **brouillon** : c'est elle qui clique sur « Envoyer ».

## Les connecteurs intégrés des chatbots

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous avez déjà des connecteurs dans ChatGPT et Claude. Vous ne les avez juste jamais activés. »
- « 2 clics pour que votre IA lise votre Google Drive. »
Message clé : Claude, ChatGPT, Gemini et Vibe proposent des connecteurs prêts à l'emploi qui s'activent en quelques clics.
-->

Pas besoin d'être technicien pour commencer : les grands chatbots proposent des **connecteurs prêts à l'emploi**, qui s'activent en quelques clics dans les paramètres.

=== "Claude (Anthropic)"

    Rubrique **Connecteurs** : Gmail, Google Drive, Google Agenda, Microsoft 365, Canva, Notion, Slack, GitHub et bien d'autres, plus la possibilité d'ajouter un **connecteur personnalisé** en donnant l'adresse d'un serveur MCP distant.

=== "ChatGPT (OpenAI)"

    Rubrique **Applications / connecteurs** : Gmail, Google Drive, Google Agenda, Outlook, SharePoint, GitHub, Canva, Notion… Ajouter ses propres connecteurs MCP (un serveur MCP personnalisé) est réservé aux offres **Business et Enterprise/Edu**, sur la version web, et se fait par l'administrateur de l'espace.

=== "Gemini (Google)"

    Connexion naturelle aux services Google (Gmail, Drive, Agenda, Docs, YouTube, Maps) via les **applications connectées** de Gemini. L'ajout d'un serveur MCP personnalisé existe, mais il est pour l'instant réservé aux États-Unis (en anglais).

=== "Vibe, ex-Le Chat (Mistral AI)"

    Plus de 100 connecteurs basés sur le MCP (GitHub, Notion, Gmail, Google Drive, Outlook, SharePoint, Slack…), et la possibilité pour une entreprise d'ajouter ses propres connecteurs MCP.

La liste exacte évolue chaque mois et dépend de votre offre (gratuite, payante, entreprise).

## La règle d'or : le moindre privilège

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Donneriez-vous les clés de toute votre maison à quelqu'un qui doit juste arroser les plantes ? »
- « La règle n°1 de sécurité avec un agent IA tient en 3 mots. »
Message clé : on ne donne à un agent que les accès strictement nécessaires à sa tâche, et on les retire quand il n'en a plus besoin.
-->

Le **principe du moindre privilège** est la règle de base de la sécurité informatique : chaque personne, et chaque agent, ne reçoit **que** les droits nécessaires à sa mission. Rien de plus.

En pratique :

- [x] **Lecture seule** quand l'agent n'a besoin que de lire (résumer des e-mails ne demande pas de pouvoir les supprimer).
- [x] **Brouillons plutôt qu'envoi** : l'agent prépare, vous validez.
- [x] **Un dossier, pas tout le Drive** ; **un dépôt GitHub**, pas tous.
- [x] **Clés API à droits restreints** et avec **date d'expiration** (Stripe, par exemple, propose des clés « restreintes »).
- [x] **Comptes séparés** pour les tâches sensibles (une adresse e-mail dédiée à l'agent, un compte cloud de test).
- [x] **Confirmation obligatoire** pour les actions irréversibles : envoyer, payer, supprimer, publier.
- [x] **Ménage régulier** : révoquer les connexions qui ne servent plus.

Voir aussi [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## Tableau comparatif

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « MCP, API, OAuth, CLI ou navigateur : lequel choisir ? Le comparatif. »
Message clé : le connecteur intégré ou MCP est le plus simple, la CLI le plus efficace pour les agents de code, le navigateur le plus universel mais le plus fragile.
-->

| Critère | MCP | Clé API | OAuth | CLI | Navigateur |
|---|---|---|---|---|---|
| Facilité pour un débutant | ★★★ (connecteurs intégrés) | ★ | ★★★ | ★ | ★★ |
| Fiabilité | ★★★ | ★★★ | ★★★ | ★★★ | ★ |
| Rapidité | ★★★ | ★★★ | (mode de connexion) | ★★★ | ★ |
| Droits limitables | Oui | Souvent | Oui (portées) | Oui (selon le compte) | Non (mêmes droits que vous) |
| Révocable facilement | Oui | Oui (supprimer la clé) | Oui | Oui | Changer de mot de passe |
| Utilisé surtout par | Tous les agents | Les programmes, les agents de code | Les connecteurs, les CLI | Les agents avec harness | Les agents proactifs, Duet, Dots |

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Connecter une IA à vos applis : le résumé en une image. »
Message clé : MCP = prise universelle, clé API = badge, OAuth = double de clé limité, CLI = télécommande, navigateur = dernier recours.
-->

| Je veux… | J'utilise… |
|---|---|
| Que mon chatbot lise mes mails et mon Drive | Le **connecteur intégré** (OAuth) dans les paramètres |
| Brancher un service sur plusieurs agents à la fois | Son **serveur MCP** |
| Qu'un programme ou un agent utilise un service payant | Une **clé API** rangée dans un coffre de secrets |
| Autoriser un accès sans donner mon mot de passe | **OAuth** (« Se connecter avec… ») |
| Que Claude Code ou Codex pilote GitHub ou le cloud | La **CLI** officielle (`gh`, `gcloud`, `az`, `aws`) |
| Agir sur un site sans aucun de ces moyens | Le **navigateur** piloté par l'agent |
| Rester en sécurité | Le **moindre privilège** + confirmation des actions sensibles |

## Glossaire

SaaS
:   *Software as a Service* : logiciel utilisé en ligne, sans installation, généralement par abonnement (Gmail, Canva, Notion…).

MCP (Model Context Protocol)
:   Standard ouvert qui permet à un agent IA d'utiliser les outils d'un service grâce à un connecteur appelé serveur MCP.

Serveur MCP
:   Programme, local ou distant, qui présente à l'agent une liste d'outils d'un service (créer un événement, lire un fichier…).

Client MCP
:   Partie de l'application d'IA (Claude, ChatGPT, Claude Code…) qui se branche sur les serveurs MCP et transmet les demandes de l'agent.

API
:   *Application Programming Interface* : porte d'entrée d'un service réservée aux programmes.

Clé API
:   Code secret qui permet à un programme d'utiliser une API au nom d'un compte.

OAuth
:   Méthode d'autorisation où l'on se connecte sur la page officielle d'un service pour accorder à une application des droits limités, sans lui donner son mot de passe.

Portée (scope)
:   Droit précis demandé lors d'une autorisation OAuth (lire les e-mails, créer des brouillons…).

Jeton (token)
:   Laissez-passer numérique remis après une autorisation, limité dans ses droits et dans le temps.

CLI
:   *Command Line Interface* : programme que l'on utilise en tapant des commandes dans un terminal.

Terminal
:   Fenêtre de texte où l'on tape des commandes (Terminal Windows ou PowerShell sous Windows, application Terminal sous macOS et Linux).

Moindre privilège
:   Principe de sécurité : ne donner que les droits strictement nécessaires à une tâche.

Retrouvez les principaux termes de la formation dans [le glossaire complet](glossaire-ia.md).

## Questions de révision

1. Qu'est-ce qu'un SaaS ? Donnez deux exemples.
2. Pourquoi compare-t-on le MCP à une prise USB-C ?
3. Lors d'une connexion OAuth, à qui donnez-vous votre mot de passe : à l'agent ou au service ? Que reçoit l'agent ?
4. Pourquoi une clé API doit-elle être protégée comme un mot de passe ?
5. Un agent doit seulement résumer vos e-mails chaque matin. Quels droits devez-vous lui accorder, en appliquant le moindre privilège ?

??? success "Corrigé"
    1. Un logiciel utilisé **en ligne**, sans installation, généralement par abonnement. Exemples : Gmail, Google Drive, Canva, Notion, Slack, Microsoft 365.
    2. Parce qu'il s'agit d'un **standard universel** : un service écrit un seul connecteur (serveur MCP) et tous les agents compatibles peuvent l'utiliser, comme un seul câble USB-C fonctionne avec tous les appareils.
    3. **Au service** (par exemple à Google, sur `accounts.google.com`). L'agent ne voit jamais le mot de passe : il reçoit un **jeton** limité aux autorisations acceptées (les portées), et révocable.
    4. Parce que quiconque possède la clé peut utiliser le service **à votre place**, accéder à vos données et parfois **dépenser votre argent** (API facturées à l'usage). En cas de fuite, il faut la supprimer et en créer une nouvelle.
    5. Uniquement la **lecture** des e-mails (pas l'envoi, ni la suppression). Si vous voulez qu'il prépare des réponses, la création de **brouillons** au maximum, en gardant l'envoi pour vous.

## Ressources

- [Model Context Protocol](https://modelcontextprotocol.io) — Site officiel du standard MCP
- [Serveurs MCP de référence](https://github.com/modelcontextprotocol/servers) — Liste de serveurs MCP officiels et communautaires
- [Claude — utiliser les connecteurs](https://support.claude.com) — Centre d'aide d'Anthropic
- [ChatGPT — applications et connecteurs](https://help.openai.com) — Centre d'aide d'OpenAI
- [Mistral — Vibe, connecteurs MCP et mémoire](https://mistral.ai/fr/news/le-chat-mcp-connectors-memories) — Annonce de Mistral AI
- [Serveur MCP officiel de GitHub](https://github.com/github/github-mcp-server) — Piloter GitHub depuis un agent
- [GitHub CLI](https://cli.github.com) — La CLI `gh`
- [CLI for Microsoft 365](https://pnp.github.io/cli-microsoft365/) — La CLI `m365`
- [Google — applications tierces ayant accès à votre compte](https://myaccount.google.com/connections) — Vérifier et révoquer les autorisations OAuth
