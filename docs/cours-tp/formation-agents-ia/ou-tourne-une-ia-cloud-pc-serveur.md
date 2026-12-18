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

![Module 3, Le paysage : trois lieux (le cloud, votre ordinateur, votre serveur), un billet pour le coût et un groupe pour les acteurs.](images/ouvertures/ouverture-module-3.svg)

!!! abstract "Résumé"
    Quand vous utilisez ChatGPT, Claude Code ou Hermes, **où** se passe réellement le travail ? Sur les machines d'une grande entreprise, sur votre ordinateur, ou sur un serveur que vous gérez ? Cette page explique les mots **serveur**, **hébergement**, **cloud**, **VPS**, **homelab** et **auto-hébergement**. Elle montre qu'il faut se poser trois questions distinctes : où tourne le **modèle**, où tourne le **harness** (le programme qui exécute ce que le modèle décide), et où sont vos **données**.

    À la fin, vous saurez dire, pour n'importe quelle IA, ce qui reste chez vous et ce qui part ailleurs, et quoi regarder avant de choisir un hébergeur.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 20 min de lecture |
| Module | Module 3, « Le paysage : où, combien, qui », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-17 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Installer Claude Code (ou Codex CLI) sur un PC Windows et constater que le harness travaille sur les fichiers locaux
- Sous Windows : expliquer WSL (Windows Subsystem for Linux) pour les logiciels pensés d'abord pour Linux (détail d'installation retiré de la théorie)
- Installer Ollama sur Windows et faire tourner un petit modèle ouvert 100 % en local
- Comparer deux ou trois hébergeurs avec le tableau des critères, puis louer un VPS
- S'y connecter en SSH et installer Hermes Agent pour qu'il reste lancé en permanence
- Relier Hermes (sur le VPS) à un modèle via une clé API, puis à un modèle local servi par Ollama
-->

---

## Pourquoi la question « où ? » est importante

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Quand vous parlez à ChatGPT, votre message part où exactement ? »
- « Votre IA travaille-t-elle chez vous ou chez quelqu'un d'autre ? La réponse change beaucoup de choses. »
- « La même IA peut tourner à trois endroits différents. Et ce n'est pas un détail. »
Message clé : Savoir où tourne une IA permet de comprendre qui voit vos données, ce qui se passe quand votre PC s'éteint et ce qu'il faut payer.
-->

Savoir où tourne une IA n'est pas une curiosité de technicien. Cela répond à des questions très concrètes :

- **Qui peut voir mes données ?** Mes mails, mes factures, mes photos partent-ils chez une entreprise ?
- **Est-ce que ça marche quand mon ordinateur est éteint ?** Un agent qui doit me préparer un résumé chaque matin à 7 h doit tourner quelque part en permanence.
- **Qu'est-ce que je paie ?** Un abonnement, la location d'une machine, de l'électricité, du matériel ?
- **Qui décide des règles ?** Les lois de quel pays s'appliquent à mes données ? Puis-je choisir le modèle ?

Pour y répondre, il faut d'abord comprendre quelques mots.

## Le vocabulaire de base : serveur, hébergement, cloud

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le cloud, ce n'est pas un nuage. C'est l'ordinateur de quelqu'un d'autre. »
- « Serveur, hébergement, cloud : trois mots que l'on entend partout, et que l'on explique rarement. »
- « Un serveur, c'est juste un ordinateur… qui ne dort jamais. »
Message clé : Un serveur est un ordinateur allumé en permanence qui rend des services ; l'héberger, c'est le faire tourner quelque part ; le cloud, ce sont les serveurs d'une entreprise utilisés à distance.
-->

### Le serveur

Un **serveur** est un ordinateur qui reste **allumé en permanence** et qui **rend un service** à d'autres appareils : afficher un site web, stocker des fichiers, envoyer des mails… ou faire tourner une IA. Il n'a généralement ni écran ni clavier : on le pilote à distance, depuis un autre ordinateur.

### L'hébergement

**Héberger** un logiciel, c'est le **faire tourner sur une machine** et le rendre accessible. L'**hébergeur** est l'entreprise qui fournit cette machine. Quand on demande « où est hébergé ChatGPT ? », on demande « sur quelles machines tourne ChatGPT ? ».

### Le cloud

Le **cloud** (« nuage » en anglais) désigne des **serveurs regroupés dans de grands bâtiments**, les **centres de données** (*data centers*). Ils appartiennent à une entreprise, et on les utilise **à distance, par Internet**. Les plus connus sont Amazon Web Services (AWS), Microsoft Azure et Google Cloud.

!!! info "Analogie"
    Le cloud, c'est comme l'électricité du réseau : vous ne possédez pas la centrale, vous branchez la prise. Avoir son propre serveur, c'est comme avoir des panneaux solaires sur son toit : plus d'autonomie, mais il faut les installer et les entretenir.

Le wiki propose une page [pour aller plus loin sur le cloud](../virtualisation/15-le-cloud.md), dans le parcours Virtualisation.

### En local, en ligne

- **En local** : le logiciel tourne **sur votre propre appareil** (votre PC, votre téléphone).
- **En ligne** (ou « à distance ») : le logiciel tourne **sur un serveur ailleurs**, et votre appareil ne fait qu'afficher le résultat.

## Louer un serveur, en avoir un chez soi, tout installer soi-même

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous pouvez louer votre propre serveur. Et y installer votre propre agent IA. »
- « Homelab : quand votre placard devient un mini centre de données. »
- « Auto-héberger son IA, c'est quoi ? Et est-ce pour vous ? »
Message clé : Un VPS est un petit serveur loué à distance, un homelab est un serveur chez soi ; dans les deux cas on parle d'auto-hébergement quand on installe soi-même ses logiciels.
-->

### Le VPS : un serveur loué

Un **VPS** (*Virtual Private Server*, serveur privé virtuel) est un **petit serveur loué** chez un hébergeur. En réalité, c'est une **machine virtuelle** : l'hébergeur découpe un gros serveur physique en plusieurs petits serveurs indépendants, et vous en louez un.

- **Avantages** : allumé 24 h/24, accessible de partout, rien à brancher chez vous, un loyer mensuel modeste pour les plus petits.
- **Limites** : il faut l'installer, le tenir à jour et le protéger vous-même.

Un petit VPS suffit pour faire tourner un **harness** (le programme d'un agent) comme Hermes ou OpenClaw. Il ne suffit pas pour faire tourner un gros **modèle**. Les calculs d'un modèle se font sur un composant spécialisé, la **carte graphique**, bien plus rapide pour ce travail que le reste de l'ordinateur. Un petit VPS n'en a pas : le modèle reste alors dans le cloud, et le harness l'appelle par Internet.

### Le homelab : un serveur à la maison

Un **homelab** (« laboratoire à la maison ») est un ou plusieurs ordinateurs installés **chez vous** et utilisés comme serveurs : un vieux PC, un mini-ordinateur, ou une machine équipée d'une carte graphique puissante pour faire tourner des modèles en local.

- **Avantages** : pas de loyer mensuel, vos données restent chez vous (sauf les extraits envoyés à un modèle du cloud, si vous en utilisez un), possibilité d'ajouter une carte graphique.
- **Limites** : achat du matériel, consommation électrique, sécurité à gérer vous-même. Une panne de courant ou de box Internet arrête le service.

### L'auto-hébergement

L'**auto-hébergement** (*self-hosting*) consiste à **installer et faire tourner soi-même** un logiciel, sur un VPS ou un homelab, au lieu d'utiliser la version « clés en main » proposée par une entreprise. C'est possible avec les logiciels **open source** (leur code est public, et chacun peut le réutiliser) et avec ceux dont le code est seulement public (leur licence pose des restrictions). Hermes Agent, OpenClaw et Paperclip sont open source ; Multica a un code public, sous une licence avec restrictions (voir [Qui fait quoi en IA ?](qui-fait-quoi-anthropic-openai-google-open-source.md)).

| | Service clés en main | VPS (serveur loué) | Homelab (serveur chez vous) |
|---|---|---|---|
| **Où est la machine** | Chez le fournisseur du service | Chez un hébergeur | Chez vous |
| **Qui installe et entretient** | Le fournisseur | Vous | Vous |
| **Ce que vous payez** | Un abonnement | Un loyer mensuel | Le matériel et l'électricité |
| **Si votre connexion Internet tombe** | Le service continue | Le service continue | Le service s'arrête |

En pratique : commencez par un service clés en main. Un VPS devient utile le jour où vous voulez un agent qui travaille en permanence et que vous gérez vous-même. Un homelab s'adresse à ceux qui aiment s'occuper du matériel.

## Choisir un hébergeur : les critères

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Avant de louer un serveur, posez ces cinq questions à l'hébergeur. »
- « Le moins cher n'est pas toujours le bon choix : cinq critères pour choisir un hébergeur. »
- « Où sont vos données ? Regardez deux choses : le centre de données, et le pays de l'entreprise. »
Message clé : Pour choisir un hébergeur, on compare cinq critères : le prix, le lieu des données, l'engagement environnemental et éthique, le support en français et la simplicité. Aucun hébergeur n'est le meilleur sur tous.
-->

Si vous louez un jour un serveur, vous devrez choisir un hébergeur. Il en existe des dizaines. Cinq critères permettent de les comparer.

| Critère | Les questions à se poser | Où trouver la réponse |
|---|---|---|
| **Prix** | Combien par mois, taxes comprises ? L'engagement est-il mensuel ou annuel ? Les sauvegardes sont-elles comprises ? | La page des tarifs |
| **Lieu des données** | Dans quel pays se trouve le centre de données ? De quel pays dépend l'entreprise ? | La page « centres de données » et les mentions légales |
| **Engagement environnemental et éthique** | D'où vient l'électricité ? Comment les machines sont-elles refroidies ? Combien de temps le matériel est-il gardé ? L'entreprise publie-t-elle ses chiffres ? À qui appartient-elle ? | La page « environnement » ou le rapport annuel |
| **Support en français** | Le site, la documentation et l'assistance sont-ils en français ? Par téléphone, par mail ? À quelles heures ? | La page « support » ou « assistance » |
| **Simplicité** | L'espace client est-il clair ? Peut-on installer le serveur en quelques clics ? Y a-t-il des guides pour débuter ? | La documentation, et un essai sur le plus petit serveur |

Voici quatre hébergeurs européens souvent cités, par ordre alphabétique. Ce tableau n'est **pas un classement** : il montre le genre d'informations à relever.

| Hébergeur | Pays du siège | Centres de données | Ce qu'il met en avant sur son site |
|---|---|---|---|
| **Hetzner** | Allemagne | Allemagne et Finlande ; aussi hors d'Europe | Une électricité d'origine renouvelable pour ses centres de données d'Allemagne et de Finlande ; un site traduit en français |
| **Infomaniak** | Suisse | Suisse | Une électricité renouvelable, un refroidissement à l'air extérieur, la chaleur des serveurs réutilisée, du matériel gardé longtemps ; une fondation comme actionnaire de référence ; une assistance par téléphone et par mail depuis la Suisse |
| **OVHcloud** | France | Sur plusieurs continents, dont l'Europe | Le refroidissement de ses serveurs à l'eau ; des offres qualifiées SecNumCloud par l'ANSSI, l'agence française de cybersécurité |
| **Scaleway** | France | France, notamment | Une électricité renouvelable, peu d'eau pour le refroidissement, des chiffres publiés par centre de données ; une position d'« alternative européenne » |

Ces indications viennent des sites officiels de ces hébergeurs : relisez-les avant de choisir. D'autres hébergeurs existent, comme Hostinger ou IONOS. Les offres, les prix et les pays de disponibilité changent souvent : voir [Repères du moment](reperes-prix-disponibilites.md).

En pratique : aucun hébergeur n'est le meilleur sur les cinq critères. Choisissez d'abord **les deux critères qui comptent le plus pour vous**, par exemple le lieu des données et le support en français, puis comparez les prix entre ceux qui restent. Quand un hébergeur a des centres de données dans plusieurs pays, c'est vous qui choisissez le pays au moment de la commande : faites-le en connaissance de cause.

## Les trois endroits où une IA peut tourner

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Cloud, PC ou serveur : où tourne votre IA ? Les trois cas en une minute. »
- « Votre agent IA s'arrête quand vous éteignez votre PC ? Voilà pourquoi. »
Message clé : Une IA peut tourner dans le cloud de son fournisseur, sur votre ordinateur ou sur votre propre serveur, chacun avec ses avantages et ses limites.
-->

[![Trois zones. Le cloud du fournisseur (chez Anthropic, OpenAI, Google) : application Claude, ChatGPT, Gemini, Vibe, Claude Duet, ChatGPT Dots, Codex Cloud ; rien à installer et utilisable sur tous vos appareils, mais vos données partent chez le fournisseur et vous dépendez de ses règles. Votre ordinateur (Windows, Mac, Linux) : Claude Code, Codex, Antigravity, VS Code avec Kilo Code, Ollama ; le harness agit sur vos fichiers et vous voyez ce qu'il fait, mais il s'arrête quand le PC s'éteint et un modèle local demande un PC puissant. Votre serveur (VPS loué ou homelab) : Hermes, OpenClaw, Multica, Paperclip, Ollama, Open WebUI ; il tourne 24 heures sur 24 et vous gardez le contrôle, mais il faut l'installer, l'entretenir et le sécuriser. Votre PC et votre serveur peuvent appeler les modèles du cloud avec une clé API.](images/ou-tourne-une-ia-cloud-pc-serveur/schema-trois-lieux.svg){ loading=lazy }](images/ou-tourne-une-ia-cloud-pc-serveur/schema-trois-lieux.svg "Ouvrir le schéma en grand")
/// caption
Les trois lieux d'exécution, souvent combinés entre eux.
///

### Dans le cloud du fournisseur

C'est le cas le plus simple : vous ouvrez le site ou l'application d'un chatbot, et **tout** se passe sur les serveurs de l'entreprise. Votre téléphone ou votre PC ne fait qu'afficher la conversation.

C'est aussi le cas des **agents proactifs clés en main** et de certains agents à la demande :

- **Claude Duet** (Anthropic) travaille sur **un ordinateur qui lui est réservé dans le cloud** : il y ouvre des documents, y utilise des logiciels, puis vous rend le travail pour relecture ;
- les **ChatGPT Dots** (OpenAI) tournent en arrière-plan sur les serveurs d'OpenAI, 24 h/24 ;
- **Codex Cloud** exécute des tâches de programmation sur une machine à part, chez OpenAI.

### Sur votre ordinateur

Certains harness **s'installent sur votre PC** (Windows, Mac ou Linux) : **Claude Code**, **Codex**, **Google Antigravity**, ou **Kilo Code**, qui s'ajoute à l'éditeur de code VS Code. Ils peuvent alors **lire et modifier vos fichiers** et lancer des programmes. Si vous éteignez votre PC, ils s'arrêtent.

### Sur votre propre serveur

Les **agents proactifs** que l'on installe soi-même, comme **Hermes Agent** ou **OpenClaw**, et les **plateformes d'équipes d'agents**, comme **Multica** ou **Paperclip**, sont souvent installés sur un **VPS** ou un **homelab**. Ils restent joignables à toute heure, par exemple depuis Telegram ou WhatsApp, même quand votre PC est éteint.

## Les trois questions à se poser : modèle, harness, données

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Claude Code tourne sur votre PC… mais son modèle, lui, est dans un centre de données. »
- « "Mon IA est installée chez moi" ne veut pas dire que vos données restent chez vous. »
- « Trois questions pour savoir vraiment où tourne une IA. »
Message clé : Le modèle, le harness et vos données peuvent se trouver à trois endroits différents ; il faut se poser la question pour chacun.
-->

C'est le point à retenir de cette page. Dire « mon IA tourne sur mon PC » est souvent **à moitié vrai**, parce qu'un agent est fait de plusieurs pièces, qui peuvent se trouver à des endroits différents :

1. **Le modèle** : il calcule les réponses et décide de la prochaine action. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).
2. **Le harness** (le programme de l'agent) : il exécute ce que le modèle décide, par exemple lire un fichier ou lancer un programme. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md). Pour un chatbot, cette pièce est simplement l'application.
3. **Vos données** : les fichiers, les mails, les notes et les conversations sur lesquels l'IA travaille, et les notes qu'elle garde d'une fois sur l'autre.

[![Tableau : pour chaque cas, où se trouvent le modèle, le harness (ou l'application, pour un chatbot) et vos données. Application Claude ou ChatGPT : les trois dans le cloud du fournisseur. Claude Code sur votre PC : modèle dans le cloud du fournisseur, harness et données sur votre ordinateur. Claude Duet ou ChatGPT Dots : les trois dans le cloud du fournisseur. Hermes sur un VPS : modèle dans le cloud du fournisseur, harness et données sur votre serveur. Hermes sur un serveur équipé pour faire tourner un modèle local : les trois sur votre serveur. Ollama et Open WebUI sur votre PC : les trois sur votre ordinateur.](images/ou-tourne-une-ia-cloud-pc-serveur/schema-modele-agent-donnees.svg){ loading=lazy }](images/ou-tourne-une-ia-cloud-pc-serveur/schema-modele-agent-donnees.svg "Ouvrir le schéma en grand")
/// caption
Le modèle, le harness et les données : trois emplacements à vérifier séparément.
///

!!! warning "Attention à l'idée reçue"
    Quand un harness installé chez vous (Claude Code, Hermes, Kilo Code…) utilise un modèle du cloud, il **envoie au modèle** le texte dont celui-ci a besoin : votre demande, et les extraits de fichiers, de mails ou de documents qu'il est en train de traiter. Ces extraits **quittent donc votre machine**, même si le harness, lui, est chez vous.

## Quatre situations courantes

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Quand vous tapez dans ChatGPT, voilà le voyage que fait votre message. »
- « Le harness est chez vous. Le modèle est chez Anthropic. Explication. »
- « Mon agent IA vit sur un petit serveur loué. Et il m'écrit sur Telegram. »
- « Une IA qui fonctionne sans Internet ? Oui, ça existe. »
Message clé : Chatbot dans le cloud, harness sur votre PC, agent proactif sur un serveur, tout en local : dans chaque situation, le modèle, le harness et les données ne sont pas au même endroit, et ce qui voyage sur Internet change.
-->

| Situation | Le modèle | Le harness (ou l'application) | Vos données | Ce qui voyage sur Internet |
|---|---|---|---|---|
| **Un chatbot** (application Claude, ChatGPT, Gemini, Vibe) | Chez le fournisseur | Chez le fournisseur | Conversations et fichiers joints gardés par le fournisseur | Tout ce que vous écrivez et joignez |
| **Un harness sur votre PC** (Claude Code, Codex, Antigravity, Kilo Code) | Chez le fournisseur | Votre ordinateur | Votre ordinateur | Vos demandes et les extraits de fichiers envoyés au modèle |
| **Un agent proactif sur un VPS** (Hermes, OpenClaw) | Chez un fournisseur, au choix | Votre serveur | Votre serveur | Les extraits envoyés au modèle, et vos messages avec l'agent |
| **Tout en local** (Ollama avec Open WebUI ou Kilo Code) | Votre ordinateur ou votre serveur | Votre ordinateur ou votre serveur | Chez vous | Rien, tant que vous ne lui demandez pas de chercher sur le web |

### Un chatbot dans le cloud

Votre appareil sert seulement d'écran et de clavier. C'est le plus simple, et c'est suffisant pour discuter, rédiger, résumer ou analyser un document. Voir [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md).

!!! tip "Bon réflexe"
    Dans les paramètres de ces applications, regardez si vos conversations peuvent servir à **entraîner** les futurs modèles, et désactivez cette option si vous ne le souhaitez pas. Les offres pour les entreprises excluent en général vos données de l'entraînement par défaut : vérifiez-le dans les conditions de l'offre.

### Un harness sur votre PC

Le harness lit vos fichiers **sur place**, choisit ce qu'il doit montrer au modèle, envoie ces extraits, reçoit la réponse, puis **modifie vos fichiers sur place**. Cette situation convient quand vous voulez qu'une IA travaille **directement sur vos fichiers** : créer un site web, ranger des documents, remplir un tableau.

### Un agent proactif sur un VPS

Pour appeler un modèle du cloud, le harness a besoin d'une **clé API** : un code secret, remis par le fournisseur du modèle, qui identifie votre compte et sert à vous facturer l'usage (voir [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md)).

**Hermes Agent** (open source, créé par Nous Research) est conçu pour cette situation : il reste lancé en permanence sur le serveur, travaille à heures fixes (le résumé de 7 h, le rapport du vendredi) et vous répond sur vos messageries, même quand votre PC est éteint. OpenClaw fonctionne sur le même principe. Cette situation convient à ceux qui veulent un **assistant permanent**, garder leurs données sur une machine qu'ils gèrent et choisir leur modèle. Voir [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md).

### Tout en local

**Ollama** est un logiciel gratuit qui télécharge et fait tourner des **modèles ouverts** (Llama, Mistral, Qwen, Gemma, DeepSeek…) sur votre machine. On peut ensuite y brancher une interface de discussion (Open WebUI) ou un harness (Kilo Code, Hermes…). Vos demandes et vos fichiers ne sortent alors plus de chez vous, tant que vous ne demandez pas à l'IA de chercher sur le web, et l'ensemble fonctionne sans connexion Internet.

!!! warning "Le matériel compte"
    Les petits modèles tournent sur un PC récent, mais lentement. Les modèles plus capables demandent un ordinateur puissant, le plus souvent avec une carte graphique haut de gamme. Les grands modèles fermés (Claude, GPT, Gemini) ne sont pas téléchargeables : on ne peut pas les faire tourner chez soi.

Pour essayer, le wiki propose plusieurs tutoriels :

- [Installer et utiliser Ollama pour exécuter des LLM en local](../../ia/installer-utiliser-ollama-llm-local.md)
- [Connecter Open WebUI à Ollama (votre propre ChatGPT local)](../../ia/connecter-open-webui-ollama-chatgpt-local.md)
- [Accélérer Ollama avec le GPU NVIDIA dans Docker](../../ia/accelerer-ollama-gpu-nvidia-docker-container-toolkit.md) (pour un public plus technique)
- [Intégrer l'assistant IA Continue.dev à VS Code avec un modèle Ollama local](../../ia/integrer-continue-dev-vscode-ollama-local.md)

!!! tip "Logiciels similaires"
    **LM Studio** (une application de bureau simple pour essayer des modèles locaux), **Jan**, **GPT4All**, **llama.cpp** (le moteur que beaucoup de ces logiciels utilisent), **vLLM** (pour les serveurs puissants).

## Avantages et inconvénients de chaque lieu

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Cloud, PC, serveur : le match. »
- « Il n'y a pas de meilleur endroit pour faire tourner une IA. Il y a le bon endroit pour VOUS. »
Message clé : Le cloud est le plus simple, le PC le plus direct, le serveur le plus autonome ; le local complet est le plus confidentiel mais le plus exigeant en matériel.
-->

| Critère | Cloud du fournisseur | Votre ordinateur | Votre serveur (VPS ou homelab) |
|---|---|---|---|
| **Installation** | Rien à installer, ou une application | Un logiciel à installer | Technique : installation à distance, mises à jour, sécurité |
| **Disponibilité** | 24 h/24, partout | Seulement quand le PC est allumé | 24 h/24, partout |
| **Accès à vos fichiers** | Ceux que vous envoyez ou connectez | Direct | Ceux qui sont sur le serveur, ou connectés |
| **Confidentialité** | Données chez le fournisseur | Fichiers chez vous, extraits envoyés au modèle | Données sur votre serveur, extraits envoyés au modèle (sauf modèle local) |
| **Ce que vous payez** | Un abonnement | Un abonnement ou l'usage du modèle ; du matériel pour un modèle local | Le serveur, plus l'usage du modèle ou du matériel |
| **Contrôle** | Faible : les règles du fournisseur | Moyen | Fort |
| **Exemples** | ChatGPT, Claude, Gemini, Duet, Dots | Claude Code, Codex, Antigravity, Kilo Code | Hermes, OpenClaw, Multica, Paperclip |

En pratique : ces lieux se combinent. Beaucoup de personnes gardent un chatbot dans le cloud pour les questions rapides, un harness sur leur PC pour agir sur leurs fichiers, et, plus tard, un agent proactif sur un serveur. L'ordre dans lequel les essayer est décrit dans [Choisir son type d'IA](choisir-son-type-agent-ia.md).

## Vos données, le RGPD et le droit applicable

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vos données sont stockées en Europe. Est-ce que cela suffit ? Pas toujours. »
- « Pourquoi certaines entreprises interdisent ChatGPT à leurs salariés. »
- « Le lieu du serveur ne dit pas tout : regardez aussi le pays de l'entreprise. »
Message clé : Pour des données personnelles ou sensibles, il faut savoir où elles sont traitées et de quel pays dépend l'entreprise qui les traite, puis choisir une offre adaptée ou garder les traitements chez soi.
-->

Le **RGPD** (Règlement général sur la protection des données) impose, en Europe, des règles sur les **données personnelles** : tout ce qui se rapporte à une personne identifiable (un nom, une adresse, un numéro de téléphone, un dossier de santé…).

Deux questions se posent pour vos données :

- **Où sont-elles stockées et traitées ?** Dans un centre de données en Europe, ou ailleurs ?
- **De quel pays dépend l'entreprise ?** Les grands fournisseurs d'IA (Anthropic, OpenAI, Google) sont des entreprises américaines. Or une entreprise américaine reste soumise aux lois de son pays, qui peuvent l'obliger à fournir des données aux autorités américaines, **même quand ces données sont stockées en Europe**.

Le lieu de stockage ne suffit donc pas à répondre. C'est pour cette raison que le tableau des hébergeurs, plus haut, distingue le pays du siège et le pays des centres de données.

Quelques repères simples :

- **Usage personnel courant** (rédiger un mail, réviser un cours) : les applications grand public conviennent, à condition de ne pas y coller d'informations sensibles.
- **Données de clients ou de salariés** : au travail, demandez d'abord ce que votre employeur autorise. Préférez une **offre professionnelle**, et lisez ce qu'elle dit de vos données : où elles sont traitées, si elles servent à l'entraînement, combien de temps elles sont gardées.
- **Données très sensibles** (santé, dossiers juridiques, secrets d'entreprise) : envisagez un **modèle local**, ou un fournisseur européen (par exemple Mistral AI) qui s'engage par contrat sur ces points. Ces données obéissent souvent à des règles propres (secret professionnel, règles d'hébergement particulières pour les données de santé) : renseignez-vous avant de les confier à un service.

!!! note "Souveraineté"
    On parle de **souveraineté numérique** quand une organisation cherche à garder le contrôle de ses données et de ses logiciels, sans dépendre des lois ni des décisions d'un autre pays. L'auto-hébergement et les modèles ouverts sont deux moyens d'y parvenir.

Les règles sur les données sont détaillées dans [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Où tourne votre IA ? La fiche récap à garder. »
- « VPS, homelab, cloud, local : le lexique en 30 secondes. »
Message clé : Pour chaque IA, demandez-vous où sont le modèle, le harness et vos données.
-->

| Mot | En une phrase |
|---|---|
| **Serveur** | Ordinateur allumé en permanence qui rend un service |
| **Hébergement** | Le fait de faire tourner un logiciel sur une machine |
| **Cloud** | Serveurs d'une entreprise, utilisés à distance par Internet |
| **VPS** | Petit serveur virtuel loué chez un hébergeur |
| **Homelab** | Serveur installé chez soi |
| **Auto-hébergement** | Installer et faire tourner soi-même un logiciel |
| **Local** | Qui tourne sur votre propre appareil |

Les trois questions à poser pour n'importe quelle IA :

1. Où tourne le **modèle** ?
2. Où tourne le **harness** (ou l'application) ?
3. Où sont mes **données**, et de quel pays dépend l'entreprise qui les garde ?

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Expliquez avec vos mots la différence entre un VPS et un homelab.
2. Un harness est installé sur votre PC et utilise un modèle du cloud. Vous lui demandez de résumer un contrat rangé dans vos documents. Le contrat reste-t-il entièrement sur votre machine ? Expliquez.
3. Vous voulez recevoir un résumé de vos mails chaque matin à 7 h, même quand votre PC est éteint. Où l'agent doit-il tourner ? Donnez deux solutions.
4. Dans quelle situation le modèle, le harness et les données restent-ils tous chez vous ? Quelle en est la contrepartie ?
5. Repérez l'erreur : « Mon fournisseur est une entreprise américaine, mais mes données sont stockées en Europe. Seules les lois européennes s'y appliquent donc. »
6. Une association veut louer un petit serveur pour y installer un agent. Elle tient à ce que ses données restent en Europe et veut pouvoir demander de l'aide en français. Que vérifie-t-elle avant de choisir un hébergeur ?

??? success "Corrigé"
    1. Un **VPS** est un serveur virtuel **loué** chez un hébergeur, dans son centre de données ; un **homelab** est un serveur **installé chez vous**, sur votre propre matériel. Dans les deux cas, c'est vous qui installez et entretenez les logiciels.
    2. Non, pas entièrement. Le fichier est stocké chez vous et le harness le lit sur place, mais il **envoie au modèle** le texte dont celui-ci a besoin pour le résumer. Ce texte quitte donc votre machine et part chez le fournisseur du modèle.
    3. Sur une machine **allumée en permanence**, donc pas sur votre PC. Première solution : un agent proactif clés en main, qui tourne dans le cloud de son fournisseur. Seconde solution : un agent proactif que vous installez sur un serveur, loué (VPS) ou chez vous (homelab).
    4. Quand un **modèle ouvert tourne en local** (par exemple avec Ollama), avec une interface ou un harness installés sur la même machine ou sur votre propre serveur. La contrepartie : il faut un ordinateur puissant, et les modèles que l'on peut faire tourner chez soi sont moins capables que les grands modèles du cloud.
    5. L'erreur est de croire que le lieu de stockage suffit. Une entreprise américaine reste soumise aux lois de son pays, qui peuvent l'obliger à fournir des données même stockées en Europe. Il faut regarder **deux** choses : le pays du centre de données, et le pays dont dépend l'entreprise.
    6. Elle relève, sur le site de chaque hébergeur : le **pays du siège** et le **pays des centres de données** (et elle choisit un centre de données en Europe à la commande) ; la langue du site, de la documentation et de l'**assistance**, et la façon de la joindre. Elle regarde ensuite le prix, taxes comprises, l'engagement environnemental et la simplicité, puis compare les hébergeurs qui restent.

## Ressources

- [CNIL — Intelligence artificielle](https://www.cnil.fr/fr/intelligence-artificielle) — Repères sur l'IA et les données personnelles
- [Ollama](https://ollama.com/) — Faire tourner des modèles ouverts en local
- [LM Studio](https://lmstudio.ai/) — Application de bureau pour essayer des modèles locaux
- [Hermes Agent — Documentation](https://hermesagent.com/docs) — Installer Hermes sur un ordinateur ou un serveur
- [Anthropic — Politique de confidentialité](https://www.anthropic.com/legal/privacy) — Traitement des données par Anthropic
- [OpenAI — Contrôles des données dans ChatGPT](https://help.openai.com/fr-fr/articles/7730893-data-controls-in-chatgpt) — Désactiver l'utilisation de vos conversations pour l'entraînement
- [Hetzner](https://www.hetzner.com/), [Infomaniak](https://www.infomaniak.com/fr), [OVHcloud](https://www.ovhcloud.com/fr/), [Scaleway](https://www.scaleway.com/fr/) — Les sites officiels des quatre hébergeurs cités, pour relever vous-même les cinq critères

Partie précédente : [Choisir son type d'IA](choisir-son-type-agent-ia.md) · Partie suivante : [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
