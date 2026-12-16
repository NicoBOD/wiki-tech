---
title: "Où tourne une IA : cloud du fournisseur, votre PC Windows ou votre propre serveur"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - hebergement
  - cloud
  - auto-hebergement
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

# Où tourne une IA ?

!!! abstract "Résumé"
    Quand vous utilisez ChatGPT, Claude Code ou Hermes, **où** se passe réellement le travail ? Sur les serveurs d'une entreprise américaine, sur votre ordinateur, ou sur un serveur qui vous appartient ? Cet article explique les mots **hébergement**, **cloud**, **serveur**, **VPS**, **homelab** et **auto-hébergement**, puis montre qu'il faut toujours se poser trois questions distinctes : où tourne le **modèle**, où tourne l'**agent**, et où sont vos **données**.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 25 min de lecture |
| Module | Les bases de l'IA du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Installer Claude Code (ou Codex CLI) sur un PC Windows et constater que l'agent travaille sur les fichiers locaux
- Installer Ollama sur Windows et faire tourner un petit modèle ouvert 100 % en local
- Louer un VPS, s'y connecter en SSH et installer Hermes Agent comme service
- Relier Hermes (sur le VPS) à un modèle via une clé API, puis à un modèle local servi par Ollama
-->

---

## Pourquoi la question « où ? » est importante

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Quand vous parlez à ChatGPT, votre message part où exactement ? »
- « Votre IA travaille-t-elle chez vous ou chez quelqu'un d'autre ? La réponse change tout. »
- « La même IA peut tourner à trois endroits différents. Et ce n'est pas un détail. »
Message clé : Savoir où tourne une IA permet de comprendre qui voit vos données, ce qui se passe quand votre PC s'éteint et combien cela coûte.
-->

Savoir où tourne une IA, ce n'est pas une curiosité de technicien. Cela répond à des questions très concrètes :

- **Qui peut voir mes données ?** Mes mails, mes factures, mes photos partent-ils chez une entreprise ?
- **Est-ce que ça marche quand mon ordinateur est éteint ?** Un agent qui doit me préparer un résumé chaque matin à 7 h doit tourner quelque part en permanence.
- **Combien ça coûte ?** Un abonnement, une location de serveur, de l'électricité, une carte graphique ?
- **Qui décide des règles ?** Puis-je utiliser cet outil en France ? Puis-je choisir le modèle ?

Pour y répondre, il faut d'abord comprendre quelques mots.

## Le vocabulaire de base : serveur, hébergement, cloud

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le cloud, ce n'est pas un nuage. C'est l'ordinateur de quelqu'un d'autre. »
- « Serveur, hébergement, cloud : trois mots que tout le monde utilise, et que personne n'explique. »
- « Un serveur, c'est juste un ordinateur… qui ne dort jamais. »
Message clé : Un serveur est un ordinateur allumé en permanence qui rend des services ; l'héberger, c'est le faire tourner quelque part ; le cloud, ce sont les serveurs d'une entreprise loués à distance.
-->

### Le serveur

Un **serveur** est un ordinateur qui reste **allumé en permanence** et qui **rend un service** à d'autres appareils : afficher un site web, stocker des fichiers, envoyer des mails… ou faire tourner une IA. Il n'a généralement ni écran ni clavier : on le pilote à distance.

### L'hébergement

**Héberger** un logiciel, c'est le **faire tourner sur une machine** et le rendre accessible. L'**hébergeur** est celui qui fournit cette machine. Quand on demande « où est hébergé ChatGPT ? », on demande « sur quelles machines tourne ChatGPT ? ».

### Le cloud

Le **cloud** (« nuage » en anglais) désigne des **serveurs situés dans de grands centres de données** (des *data centers*), appartenant à une entreprise, et que l'on utilise **à distance, via Internet**. Les plus connus sont Amazon Web Services (AWS), Microsoft Azure et Google Cloud.

!!! info "Analogie"
    Le cloud, c'est comme l'électricité du réseau : vous ne possédez pas la centrale, vous branchez la prise et vous payez ce que vous consommez. Avoir son propre serveur, c'est comme avoir des panneaux solaires sur son toit : plus d'autonomie, mais il faut les installer et les entretenir.

Pour aller plus loin sur ces notions, le wiki propose une partie [Le cloud : IaaS, PaaS, SaaS](../virtualisation/15-le-cloud.md) dans le parcours Virtualisation.

### En local, en ligne

- **En local** : le logiciel tourne **sur votre propre appareil** (votre PC, votre téléphone).
- **En ligne** (ou « à distance ») : le logiciel tourne **sur un serveur ailleurs**, et votre appareil ne fait qu'afficher le résultat.

## VPS, homelab et auto-hébergement

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Pour quelques euros par mois, vous pouvez avoir votre propre serveur. Et y installer votre propre agent IA. »
- « Homelab : quand votre placard devient un mini data center. »
- « Auto-héberger son IA, c'est quoi ? Et est-ce pour vous ? »
Message clé : Un VPS est un petit serveur loué à distance, un homelab est un serveur chez soi ; dans les deux cas on parle d'auto-hébergement quand on installe soi-même ses logiciels.
-->

### Le VPS : un serveur loué

Un **VPS** (*Virtual Private Server*, serveur privé virtuel) est un **petit serveur loué** chez un hébergeur (OVHcloud, Hetzner, Scaleway, Infomaniak, Hostinger, IONOS…). En réalité, c'est une **machine virtuelle** : un gros serveur physique est découpé en plusieurs petits serveurs indépendants, et vous en louez un.

- **Prix** : à partir de quelques euros par mois pour un petit VPS (état en décembre 2026).
- **Avantages** : allumé 24 h/24, accessible de partout, rien à brancher chez vous.
- **Limites** : un petit VPS n'a pas de carte graphique ; il fait très bien tourner un **agent** (Hermes, OpenClaw…), mais pas un gros **modèle** d'IA.

### Le homelab : un serveur à la maison

Un **homelab** (« laboratoire à la maison ») est un ou plusieurs ordinateurs installés **chez vous** et utilisés comme serveurs : un vieux PC, un mini-PC, un Raspberry Pi, ou une machine équipée d'une bonne carte graphique pour faire tourner des modèles en local.

- **Avantages** : pas de loyer mensuel, vos données restent chez vous (sauf les extraits envoyés à un modèle du cloud, si vous en utilisez un), possibilité d'ajouter une carte graphique.
- **Limites** : achat du matériel, consommation électrique, sécurité à gérer vous-même, panne de courant ou de box = service arrêté.

### L'auto-hébergement

L'**auto-hébergement** (*self-hosting*) consiste à **installer et faire tourner soi-même** un logiciel, sur un VPS ou un homelab, au lieu d'utiliser la version « clé en main » proposée par une entreprise. C'est possible avec les logiciels **open source** ou au code public comme Hermes Agent, OpenClaw, Multica ou Paperclip (voir [Qui fait quoi en IA](qui-fait-quoi-anthropic-openai-google-open-source.md)).

!!! tip "Pour aller plus loin"
    Le wiki contient de nombreux tutoriels d'auto-hébergement, par exemple [Déployer une solution RAG locale avec AnythingLLM et Docker](../../ia/deployer-rag-local-anythingllm-docker.md) ou [Déployer Dify en local avec Docker](../../ia/deployer-dify-local-docker.md).

## Les trois endroits où une IA peut tourner

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Cloud, PC ou serveur : où tourne votre IA ? Les trois cas en une minute. »
- « Votre agent IA s'arrête quand vous éteignez votre PC ? Voilà pourquoi. »
Message clé : Une IA peut tourner dans le cloud de son fournisseur, sur votre ordinateur ou sur votre propre serveur, chacun avec ses avantages et ses limites.
-->

![Trois zones. Le cloud du fournisseur (chez Anthropic, OpenAI, Google) : application Claude, ChatGPT, Gemini, Vibe (ex-Le Chat), Claude Duet, ChatGPT Dots, Codex Cloud ; rien à installer et utilisable sur tous vos appareils, mais vos données partent chez eux et vous dépendez de leurs règles. Votre ordinateur (Windows, Mac, Linux) : Claude Code, Codex, Antigravity, VS Code avec Kilo Code, Ollama ; l'agent agit sur vos fichiers et vous voyez tout, mais il s'arrête quand le PC s'éteint et un modèle local demande un PC puissant. Votre serveur (VPS loué ou homelab) : Hermes, OpenClaw, Multica, Paperclip, Ollama, Open WebUI ; tourne 24 heures sur 24 et vous gardez le contrôle, mais il faut l'installer, l'entretenir et le sécuriser. Votre PC et votre serveur peuvent appeler les modèles du cloud avec une clé API.](images/ou-tourne-une-ia-cloud-pc-serveur/schema-trois-lieux.svg){ loading=lazy }
/// caption
Les trois lieux d'exécution, souvent combinés entre eux.
///

### Dans le cloud du fournisseur

C'est le cas le plus simple : vous ouvrez **chatgpt.com** ou l'application Claude, et **tout** se passe sur les serveurs de l'entreprise. Votre téléphone ou votre PC ne fait qu'afficher la conversation.

C'est aussi le cas des **agents proactifs des grandes entreprises** :

- **Claude Duet** (Anthropic) travaille dans **son propre ordinateur dans le cloud** : il y ouvre des documents, lance des outils, puis vous rend le travail pour relecture ;
- **ChatGPT Dots** (OpenAI) tournent en arrière-plan sur les serveurs d'OpenAI, 24 h/24 ;
- **Codex Cloud** exécute des tâches de programmation dans des environnements isolés chez OpenAI.

### Sur votre ordinateur

Certains agents **s'installent sur votre PC** (Windows, Mac ou Linux) : **Claude Code**, **Codex** (en ligne de commande ou dans l'application), **Google Antigravity**, ou **VS Code avec l'extension Kilo Code**. Ils peuvent alors **lire et modifier vos fichiers**, lancer des programmes, piloter votre navigateur.

!!! note "Et sous Windows ?"
    La plupart des agents grand public s'installent désormais directement sur Windows. Certains outils pensés d'abord pour Linux passent par **WSL** (*Windows Subsystem for Linux*), une fonction de Windows qui permet de faire tourner Linux à l'intérieur de Windows.

### Sur votre propre serveur

Les agents **autonomes** qui doivent travailler en permanence, comme **Hermes Agent** ou **OpenClaw**, et les **orchestrateurs** comme **Multica** ou **Paperclip**, sont souvent installés sur un **VPS** ou un **homelab**. Ils restent joignables à toute heure, par exemple depuis Telegram ou WhatsApp, même quand votre PC est éteint.

## Les trois questions à se poser : modèle, agent, données

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Claude Code tourne sur votre PC… mais son cerveau, lui, est dans un data center. »
- « "Mon IA est installée chez moi" ne veut pas dire que vos données restent chez vous. »
- « Trois questions pour savoir vraiment où tourne une IA. »
Message clé : Le modèle, l'agent et vos données peuvent se trouver à trois endroits différents ; il faut se poser la question pour chacun.
-->

C'est **le point le plus important** de cet article. Dire « mon IA tourne sur mon PC » est souvent **à moitié vrai**, parce qu'une IA moderne est composée de plusieurs morceaux qui peuvent être à des endroits différents :

1. **Le modèle** (le cerveau, le LLM) : il calcule les réponses. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).
2. **L'agent** (le *harness*, ou harnais) : le programme qui donne des outils au modèle, exécute ses actions et gère la boucle de travail. Voir [Les agents IA avec harness](agents-ia-harness-claude-code-codex-antigravity.md).
3. **Vos données** : les fichiers, les mails, les notes, les conversations sur lesquels l'IA travaille et qu'elle garde en mémoire.

![Tableau : pour chaque cas, où se trouvent le modèle, l'agent et vos données. Application Claude ou ChatGPT : les trois dans le cloud du fournisseur. Claude Code sur votre PC Windows : modèle dans le cloud du fournisseur, agent et données sur votre ordinateur. Claude Duet ou ChatGPT Dots : les trois dans le cloud du fournisseur. Hermes sur un VPS : modèle dans le cloud du fournisseur, agent et données sur votre serveur. Hermes sur un VPS avec un modèle local : les trois sur votre serveur. Ollama et Open WebUI sur votre PC : les trois sur votre ordinateur.](images/ou-tourne-une-ia-cloud-pc-serveur/schema-modele-agent-donnees.svg){ loading=lazy }
/// caption
Le modèle, l'agent et les données : trois emplacements à vérifier séparément.
///

!!! warning "Attention à l'idée reçue"
    Quand un agent installé chez vous (Claude Code, Hermes, Kilo Code…) utilise un modèle du cloud, il **envoie au modèle** le texte dont celui-ci a besoin : votre demande, et les extraits de fichiers, de mails ou de documents qu'il est en train de traiter. Ces extraits **quittent donc votre machine**, même si l'agent, lui, est chez vous.

## Cas concret : l'application Claude ou ChatGPT

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Quand vous tapez dans ChatGPT, voilà le voyage que fait votre message. »
- « Le cas le plus simple : tout est chez eux. »
Message clé : Avec l'application ChatGPT, Claude, Gemini ou Vibe, le modèle, le produit et vos conversations sont chez le fournisseur.
-->

| Élément | Où est-il ? |
|---|---|
| Modèle | Serveurs d'OpenAI, d'Anthropic, de Google ou de Mistral |
| Agent / produit | Serveurs du fournisseur |
| Vos conversations et fichiers joints | Stockés par le fournisseur |
| Votre appareil | Sert seulement d'écran et de clavier |

**Pour qui ?** Tout le monde, pour démarrer. C'est le plus simple, et c'est suffisant pour discuter, rédiger, résumer, analyser un document. Voir [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md).

!!! tip "Bon réflexe"
    Dans les paramètres de ces applications, vérifiez si vos conversations peuvent servir à **entraîner** les futurs modèles, et désactivez cette option si vous ne le souhaitez pas. Les offres professionnelles (Team, Business, Enterprise) excluent en général vos données de l'entraînement par défaut.

## Cas concret : Claude Code sur votre PC Windows

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « L'agent est chez vous. Le cerveau est chez Anthropic. Explication. »
- « Claude Code modifie vos fichiers… sans que vos fichiers partent tous sur Internet. »
Message clé : Avec Claude Code, Codex ou Kilo Code installés sur votre PC, l'agent et vos fichiers sont chez vous, mais le modèle est appelé à distance.
-->

| Élément | Où est-il ? |
|---|---|
| Modèle | Serveurs d'Anthropic (ou d'OpenAI pour Codex, de Google pour Antigravity) |
| Agent (harness) | Votre ordinateur |
| Vos fichiers | Votre ordinateur |
| Ce qui voyage sur Internet | Vos demandes et les extraits de fichiers que l'agent envoie au modèle |

L'agent lit vos fichiers **localement**, choisit ce qu'il doit montrer au modèle, envoie ces extraits, reçoit la réponse, puis **modifie vos fichiers localement**. Si vous éteignez votre PC, l'agent s'arrête.

**Pour qui ?** Les personnes qui veulent qu'une IA travaille **directement sur leurs fichiers** : créer un site web, ranger des documents, écrire des scripts, traiter des tableaux.

## Cas concret : Hermes sur un VPS

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Mon agent IA vit sur un serveur à 5 € par mois. Et il m'écrit sur Telegram. »
- « Votre PC est éteint ? Votre agent, lui, continue de travailler. »
Message clé : Installé sur un VPS, un agent comme Hermes tourne 24 h/24 et garde vos données sur votre serveur, tout en appelant le modèle de votre choix.
-->

| Élément | Où est-il ? |
|---|---|
| Modèle | Au choix : chez un fournisseur via une clé API (Anthropic, OpenAI, OpenRouter…) **ou** sur votre propre serveur |
| Agent (Hermes) | Votre VPS |
| Mémoire, notes, fichiers de l'agent | Votre VPS |
| Comment vous lui parlez | Telegram, WhatsApp, Discord, e-mail… depuis n'importe quel appareil |

**Hermes Agent** (open source, créé par Nous Research) est conçu pour cela : il tourne comme un **service** sur le serveur, se connecte à vos messageries, exécute des **tâches planifiées** (le briefing de 7 h, le rapport du vendredi) et vous répond même quand votre PC est éteint. OpenClaw fonctionne sur le même principe.

**Pour qui ?** Les personnes qui veulent un **assistant personnel permanent**, maîtriser leurs données et choisir librement leur modèle. Voir [Les agents autonomes et proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md).

## Cas concret : Ollama, tout en local

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Une IA qui fonctionne sans Internet ? Oui, ça existe. »
- « Zéro abonnement, zéro donnée envoyée : l'IA 100 % locale. »
- « Le prix de la confidentialité totale : une bonne carte graphique. »
Message clé : Avec un modèle ouvert et un outil comme Ollama, le modèle, l'agent et les données restent sur votre machine, au prix d'un matériel plus puissant.
-->

| Élément | Où est-il ? |
|---|---|
| Modèle | Votre ordinateur ou votre serveur (modèle ouvert téléchargé) |
| Interface / agent | Votre ordinateur ou votre serveur (Open WebUI, Kilo Code…) |
| Vos données | Chez vous, rien ne sort |

**Ollama** est un logiciel gratuit qui télécharge et fait tourner des **modèles ouverts** (Llama, Mistral, Qwen, Gemma, DeepSeek…) sur votre machine. On peut ensuite y brancher une interface façon ChatGPT (Open WebUI) ou un agent (Kilo Code, Hermes…).

!!! warning "Le matériel compte"
    Les petits modèles tournent sur un PC récent, mais lentement sans carte graphique. Les modèles plus capables demandent une **carte graphique** avec beaucoup de mémoire vidéo, ou un ordinateur avec beaucoup de mémoire unifiée (comme les Mac récents). Les meilleurs modèles fermés (Claude, GPT, Gemini) restent, eux, **impossibles à faire tourner chez soi**.

Pour essayer, le wiki propose plusieurs tutoriels :

- [Installer et utiliser Ollama pour exécuter des LLM en local](../../ia/installer-utiliser-ollama-llm-local.md)
- [Connecter Open WebUI à Ollama (votre propre ChatGPT local)](../../ia/connecter-open-webui-ollama-chatgpt-local.md)
- [Accélérer Ollama avec le GPU NVIDIA dans Docker](../../ia/accelerer-ollama-gpu-nvidia-docker-container-toolkit.md)
- [Intégrer l'assistant IA Continue.dev à VS Code avec un modèle Ollama local](../../ia/integrer-continue-dev-vscode-ollama-local.md)

!!! tip "Outils similaires"
    **LM Studio** (application de bureau très simple pour essayer des modèles locaux), **Jan**, **GPT4All**, **llama.cpp** (le moteur utilisé par beaucoup de ces outils), **vLLM** (pour les serveurs plus puissants).

## Avantages et inconvénients de chaque lieu

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Cloud, PC, serveur : le match. »
- « Il n'y a pas de meilleur endroit pour faire tourner une IA. Il y a le bon endroit pour VOUS. »
Message clé : Le cloud est le plus simple, le PC le plus direct, le serveur le plus autonome ; le local complet est le plus confidentiel mais le plus exigeant en matériel.
-->

| Critère | Cloud du fournisseur | Votre ordinateur | Votre serveur (VPS / homelab) |
|---|---|---|---|
| **Installation** | Aucune | Simple (une application) | Technique (ligne de commande, sécurité) |
| **Disponibilité** | 24 h/24, partout | Seulement quand le PC est allumé | 24 h/24, partout |
| **Accès à vos fichiers** | Ceux que vous envoyez ou connectez | Directement | Ceux qui sont sur le serveur ou connectés |
| **Confidentialité** | Données chez le fournisseur | Fichiers chez vous, extraits envoyés au modèle | Données chez vous, extraits envoyés au modèle (sauf modèle local) |
| **Coût** | Abonnement | Abonnement ou API ; matériel si modèle local | Location ou achat du serveur + API ou matériel |
| **Contrôle** | Faible (règles du fournisseur) | Moyen | Fort |
| **Exemples** | ChatGPT, Claude, Gemini, Duet, Dots | Claude Code, Codex, Antigravity, Kilo Code | Hermes, OpenClaw, Multica, Paperclip |

## Vos données, le RGPD et la souveraineté

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vos données partent aux États-Unis quand vous utilisez ChatGPT ? Pas si simple. »
- « Pourquoi certaines entreprises françaises interdisent ChatGPT à leurs salariés. »
Message clé : Pour des données personnelles ou sensibles, il faut savoir où elles sont traitées, choisir des offres adaptées ou garder les traitements chez soi.
-->

Les grands fournisseurs (Anthropic, OpenAI, Google) sont des entreprises **américaines**. Même lorsqu'elles proposent un stockage en Europe pour certaines offres professionnelles, la question du **droit applicable** se pose. Le **RGPD** (Règlement général sur la protection des données) impose, en Europe, des règles strictes sur les **données personnelles** (noms, adresses, santé, etc.).

Quelques repères simples :

- **Usage personnel courant** (rédiger un mail, réviser un cours) : les applications grand public conviennent, en évitant d'y coller des informations sensibles.
- **Données de clients ou de salariés** : préférez les **offres professionnelles** (qui encadrent contractuellement l'usage des données) et informez-vous auprès de la CNIL.
- **Données très sensibles** (santé, juridique, secrets d'entreprise) : envisagez un **modèle local** ou un fournisseur européen (par exemple Mistral AI) avec des garanties adaptées.

!!! note "Souveraineté"
    On parle de **souveraineté numérique** quand une organisation cherche à garder le contrôle de ses données et de ses outils, sans dépendre d'acteurs étrangers. L'auto-hébergement et les modèles ouverts en sont des outils.

## Comment choisir pour débuter

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous débutez en IA ? Ne commencez surtout pas par installer un serveur. »
- « Le parcours idéal : du chatbot au serveur, en trois étapes. »
Message clé : Commencez dans le cloud, passez à un agent sur votre PC quand vous voulez qu'il agisse sur vos fichiers, puis à un serveur quand vous voulez un assistant permanent.
-->

Une progression simple, qui suit d'ailleurs l'ordre de ce parcours :

1. **Commencez dans le cloud** avec un chatbot (Claude, ChatGPT, Gemini ou Vibe). Zéro installation, vous apprenez à formuler vos demandes.
2. **Installez un agent sur votre PC** (Claude Code, Codex, Antigravity, ou VS Code + Kilo Code) quand vous voulez que l'IA **agisse** sur vos fichiers.
3. **Passez à un serveur** (un petit VPS suffit) quand vous voulez un **assistant permanent** qui travaille même quand vous dormez, comme Hermes ou OpenClaw.
4. **Explorez le 100 % local** (Ollama) si la confidentialité est prioritaire et que vous avez le matériel.

Le coût de chaque étape est détaillé dans [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md).

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Où tourne votre IA ? La fiche récap à garder. »
- « VPS, homelab, cloud, local : le lexique en 30 secondes. »
Message clé : Pour chaque IA, demandez-vous où sont le modèle, l'agent et vos données.
-->

| Mot | En une phrase |
|---|---|
| **Serveur** | Ordinateur allumé en permanence qui rend un service |
| **Hébergement** | Le fait de faire tourner un logiciel sur une machine |
| **Cloud** | Serveurs d'une entreprise utilisés à distance via Internet |
| **VPS** | Petit serveur virtuel loué quelques euros par mois |
| **Homelab** | Serveur installé chez soi |
| **Auto-hébergement** | Installer et faire tourner soi-même un logiciel |
| **Local** | Qui tourne sur votre propre appareil |

| Cas | Modèle | Agent | Données |
|---|---|---|---|
| Appli Claude / ChatGPT | Cloud | Cloud | Cloud |
| Claude Code sur PC | Cloud | PC | PC |
| Claude Duet / Dots | Cloud | Cloud | Cloud |
| Hermes sur VPS | Cloud (API) ou serveur | Serveur | Serveur |
| Ollama + Open WebUI | PC | PC | PC |

## Glossaire

Serveur
:   Ordinateur allumé en permanence qui fournit un service à d'autres appareils.

Hébergement / hébergeur
:   Fait de faire tourner un logiciel sur une machine ; l'hébergeur est celui qui fournit la machine.

Cloud
:   Ensemble de serveurs appartenant à une entreprise, utilisés à distance via Internet.

Data center (centre de données)
:   Bâtiment qui regroupe des milliers de serveurs.

VPS (serveur privé virtuel)
:   Machine virtuelle louée chez un hébergeur, qui se comporte comme un serveur indépendant.

Homelab
:   Serveur ou ensemble de machines installés à domicile.

Auto-hébergement (*self-hosting*)
:   Fait d'installer et de faire tourner soi-même un logiciel au lieu d'utiliser un service clé en main.

Local
:   Qui s'exécute sur votre propre appareil.

WSL
:   Fonction de Windows qui permet d'exécuter Linux à l'intérieur de Windows.

RGPD
:   Règlement européen qui encadre la collecte et le traitement des données personnelles.

Retrouvez les principaux termes du parcours dans [le glossaire complet](glossaire-ia.md).

## Questions de révision

1. Expliquez avec vos mots la différence entre un VPS et un homelab.
2. Claude Code est installé sur votre PC. Vos fichiers restent-ils entièrement sur votre machine ? Expliquez.
3. Pourquoi un agent qui doit vous envoyer un résumé tous les matins à 7 h est-il souvent installé sur un serveur plutôt que sur un PC ?
4. Dans quelle configuration le modèle, l'agent et les données restent-ils tous chez vous ?
5. Où travaille Claude Duet ?

??? success "Corrigé"
    1. Un **VPS** est un serveur virtuel **loué** chez un hébergeur et situé dans son centre de données ; un **homelab** est un serveur **installé chez vous**, sur votre propre matériel.
    2. Non, pas entièrement : les fichiers sont stockés chez vous et l'agent les lit localement, mais il **envoie au modèle** (chez Anthropic) les extraits dont celui-ci a besoin pour travailler.
    3. Parce qu'un serveur reste **allumé 24 h/24** : l'agent peut exécuter sa tâche planifiée même si votre PC est éteint.
    4. Avec un **modèle ouvert exécuté en local** (par exemple avec Ollama) et une interface ou un agent installés sur la même machine ou sur votre propre serveur.
    5. Dans **son propre ordinateur dans le cloud d'Anthropic**, où il ouvre des documents et utilise des outils avant de vous rendre le travail.

## Ressources

- [CNIL — Intelligence artificielle : les recommandations](https://www.cnil.fr/fr/intelligence-artificielle) — Repères sur l'IA et les données personnelles
- [Ollama](https://ollama.com/) — Faire tourner des modèles ouverts en local
- [LM Studio](https://lmstudio.ai/) — Application de bureau pour essayer des modèles locaux
- [Hermes Agent — Documentation](https://hermes-agent.nousresearch.com/docs/) — Installer Hermes sur un ordinateur ou un serveur
- [Microsoft — Qu'est-ce que WSL ?](https://learn.microsoft.com/fr-fr/windows/wsl/about) — Faire tourner Linux dans Windows
- [Anthropic — Politique de confidentialité](https://www.anthropic.com/legal/privacy) — Traitement des données par Anthropic
- [OpenAI — Contrôles des données dans ChatGPT](https://help.openai.com/fr-fr/articles/7730893-data-controls-in-chatgpt) — Désactiver l'utilisation de vos conversations pour l'entraînement
