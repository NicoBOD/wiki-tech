---
title: "Connecter un agent IA à vos applications : connecteur MCP, CLI, clé API et OAuth expliqués simplement"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - mcp
  - api
  - oauth
  - connecteurs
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
    Un agent IA devient utile quand il peut **agir** dans les services que vous utilisez déjà : lire vos mails, ranger un fichier dans votre espace de stockage en ligne, créer un rendez-vous dans votre agenda.

    Cette page range les connexions selon **deux questions**. **Par où passe l'agent ?** Par un connecteur MCP, par un logiciel en ligne de commande (CLI) ou, en dernier recours, par le navigateur. **Comment prouve-t-il qu'il a le droit ?** Avec une clé API ou une autorisation OAuth, et pas avec votre mot de passe. Elle se termine par la règle du moindre privilège et par un tableau qui récapitule tout le module.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 25 min de lecture |
| Module | Module 4, « Équiper un agent », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-17 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Activer les connecteurs Gmail, Google Drive et Google Agenda dans l'application Claude (et l'équivalent dans ChatGPT et Vibe)
- Relier le connecteur MCP de Canva et créer un visuel depuis une conversation
- Ajouter un serveur MCP à Claude Code, Codex, Antigravity et Kilo Code (celui de GitHub par exemple)
- Créer une clé API chez un fournisseur de modèles et la ranger dans un coffre-fort de secrets
- Installer et connecter un logiciel en ligne de commande : gh (GitHub)
- Retirer une autorisation OAuth donnée à une application (compte Google, compte Microsoft), avec les captures d'écran des libellés exacts
-->

---

## Pourquoi connecter son agent à ses applications ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre IA sait rédiger… mais elle ne peut pas ouvrir votre boîte mail. Voici ce qui lui manque. »
- « Arrêtez de copier-coller entre ChatGPT et vos applications. »
- « Les mains d'un agent ne servent à rien devant une porte fermée. »
Message clé : connecter un agent à une application, c'est lui ajouter des outils pour cette application et lui donner le droit de s'en servir ; il peut alors agir dedans, au lieu de seulement conseiller.
-->

Sans connexion, un chatbot reste un **conseiller** : il vous dit quoi écrire, et c'est vous qui copiez-collez dans votre messagerie, dans Canva ou dans votre logiciel de facturation.

Avec des connexions, un agent peut **faire le travail dans vos applications** :

- « Retrouve le dernier mail du comptable et range sa pièce jointe dans le dossier *Compta* de mon Drive. »
- « Crée un visuel Canva pour annoncer nos horaires de Noël, à nos couleurs. »
- « Ajoute un rendez-vous jeudi à 10 h avec Mme Martin dans mon agenda, et prépare-lui un mail de confirmation. »
- « Ouvre un ticket sur GitHub pour le bug que je viens de te décrire. » (GitHub est un site où l'on conserve des projets ; un ticket est une fiche qui décrit un problème à traiter.)

Ces applications sont des **services en ligne** : des logiciels que vous utilisez par Internet, sans les installer (Gmail, Google Drive, Google Agenda, Canva, Notion, Microsoft 365, votre logiciel de facturation…). Vos données ne sont pas sur votre ordinateur : elles sont **chez ces services**. Pour y travailler, l'agent doit pouvoir y entrer, avec votre autorisation.

Rappel de la page [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md) : un agent ne peut faire que ce que ses **outils** permettent. Dans l'exemple de cette page, l'agent créait un rendez-vous parce qu'il disposait de l'outil `creer_evenement`. Sans outil d'agenda, il ne peut pas toucher à votre agenda. Connecter un agent à une application, c'est donc deux choses : lui **ajouter des outils** pour cette application, et lui donner **le droit** de s'en servir sur votre compte.

!!! info "Analogie"
    Le modèle est le cerveau, et le harness (le programme qui exécute ce que le modèle décide) ce sont les mains. Les connexions sont **les portes** que ces mains peuvent ouvrir. Toute la question est de savoir quelles portes vous lui ouvrez, et avec quoi.

## Deux questions pour chaque connexion

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « MCP, API, OAuth, CLI : arrêtez de les mettre dans la même liste. »
- « Deux questions suffisent pour comprendre n'importe quelle connexion d'un agent IA. »
- « Par où passe-t-il ? Comment prouve-t-il qu'il a le droit ? Tout est là. »
Message clé : une connexion répond toujours à deux questions distinctes : par où passe l'agent (connecteur MCP, CLI, navigateur) et comment il prouve qu'il a le droit (clé API, autorisation OAuth).
-->

On lit souvent que MCP, clé API, OAuth et CLI sont quatre façons de connecter un agent, entre lesquelles il faudrait choisir. C'est trompeur : ces quatre mots ne répondent pas à la même question.

1. **Par où passe l'agent ?** C'est le chemin qu'il emprunte pour atteindre le service : un **connecteur MCP**, un **logiciel en ligne de commande** (CLI) ou, quand il n'y a rien d'autre, le **navigateur**.
2. **Comment prouve-t-il qu'il a le droit ?** C'est ce qu'il présente à la porte : une **clé API** (un code secret, remis par le service) ou une **autorisation OAuth** (un accord que vous donnez sur la page du service).

Chaque connexion répond aux deux questions à la fois. Quand un agent lit votre agenda, par exemple, il passe par un connecteur MCP (le chemin) et il présente une autorisation OAuth que vous lui avez accordée (la preuve).

[![Schéma en deux rangées. Rangée du haut, « Par où passe l'agent ? » : trois chemins partent de l'agent vers un service en ligne : le connecteur MCP, le chemin prévu pour les agents ; le logiciel en ligne de commande (CLI) ; et le navigateur, marqué « en dernier recours ». Rangée du bas, « Comment prouve-t-il qu'il a le droit ? » : la clé API, une clé qu'on vous remet et que vous devez garder ; l'autorisation OAuth, un laissez-passer nominatif délivré par le service, qu'il peut annuler ; et le mot de passe, barré, à ne pas écrire dans la conversation. Une mention relie les deux rangées : chaque connexion répond aux deux questions à la fois.](images/connecter-agent-ia-applications-mcp-api-oauth-cli/schema-deux-questions-connexion.svg){ loading=lazy }](images/connecter-agent-ia-applications-mcp-api-oauth-cli/schema-deux-questions-connexion.svg "Ouvrir le schéma en grand")
/// caption
Chaque connexion répond à deux questions : par où passe l'agent, et comment il prouve qu'il a le droit.
///

La suite de la page reprend ces deux questions l'une après l'autre.

## Première question : par où passe l'agent ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « MCP : le mot que toute la tech répète. Explication en 45 secondes. »
- « Le MCP, c'est l'USB-C des agents IA. »
- « Vous avez déjà des connecteurs dans ChatGPT et Claude. Vous ne les avez juste pas activés. »
- « Pas de connecteur ? L'agent peut encore cliquer à votre place. Mais c'est le dernier recours. »
Message clé : pour atteindre un service, l'agent passe par un connecteur MCP quand il existe (le plus simple et le plus fiable), par un logiciel en ligne de commande s'il sait utiliser un terminal, et par le navigateur en dernier recours.
-->

Il y a trois chemins. Les voici du plus recommandé au moins recommandé.

### Le connecteur MCP : le chemin prévu pour les agents

Un **connecteur** est un petit programme qui relie l'agent à un service. Il présente à l'agent une liste d'**outils** pour ce service, avec une courte description de chacun. Pour un agenda : `lister_evenements` et `creer_evenement`. Pour une messagerie : « chercher un mail », « créer un brouillon ».

La suite se passe comme dans tout appel d'outil (voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md)) : le modèle écrit quel outil il veut utiliser, le harness transmet la demande au connecteur, le connecteur agit dans le service, et le résultat revient au modèle. Le connecteur ne décide de rien : c'est toujours le modèle qui choisit d'appeler un outil.

Le **MCP** (*Model Context Protocol*) est la façon standard d'écrire ces connecteurs. C'est un **standard ouvert** : créé par Anthropic, il a été confié à une fondation indépendante et n'appartient plus à un seul fabricant. La plupart des logiciels d'IA le comprennent.

Avant le MCP, chaque logiciel d'IA devait écrire sa propre liaison avec chaque service. Avec le MCP, un service écrit **un seul** connecteur, et les agents compatibles peuvent tous s'en servir.

!!! info "Analogie"
    Avant l'USB-C, chaque téléphone avait son chargeur. Avec l'USB-C, un seul câble va sur la plupart des appareils. Le MCP fait la même chose entre les agents et les services : **un connecteur, de nombreux agents**.

Ce connecteur porte un nom technique : **serveur MCP**. Ici, « serveur » désigne un petit programme connecteur, pas une machine. Il en existe deux sortes :

- le connecteur **tenu par le service lui-même**, que l'agent joint par Internet. C'est le cas le plus simple : il n'y a rien à installer ;
- le connecteur **installé sur votre ordinateur**, qui tourne à côté de l'agent.

!!! warning "Un connecteur se choisit comme une skill"
    Un connecteur installé sur votre ordinateur est un **programme** qui tourne chez vous. Un connecteur en ligne, lui, **reçoit les données** que l'agent lui transmet. Et la description de ses outils est un texte que le modèle lit : elle peut contenir un texte écrit pour détourner l'agent (c'est l'injection de prompt, expliquée dans [Sécurité et limites des agents IA](securite-limites-agents-ia.md)). N'ajoutez que des connecteurs publiés par le service lui-même ou par une source de confiance, comme pour les [skills](skills-agents-ia.md).

### Pour commencer sans rien installer : les connecteurs des chatbots

Il n'est pas nécessaire d'être technicien pour essayer. Les grands chatbots (Claude, ChatGPT, Gemini, Vibe, l'ex-Le Chat de Mistral AI) proposent, dans leurs paramètres, une liste de **connecteurs prêts à l'emploi** : messagerie, agenda, stockage de fichiers, et de nombreuses autres applications. On les active en quelques clics, avec une autorisation OAuth (expliquée plus bas).

Certains permettent aussi d'ajouter un connecteur MCP de votre choix. La liste des connecteurs et cette possibilité dépendent de votre offre. Les offres, les prix et les pays de disponibilité changent souvent : voir [Repères du moment](reperes-prix-disponibilites.md).

### Le logiciel en ligne de commande (CLI)

Beaucoup de services techniques fournissent un logiciel qui s'utilise **en ligne de commande**, en anglais *CLI* (*Command Line Interface*). On ne clique pas : on lui donne un **ordre écrit, une ligne à la fois**, dans un **terminal** (une fenêtre où l'on tape du texte). Chaque ligne est une **commande**.

Un exemple, avec `gh`, le logiciel en ligne de commande de GitHub :

```text
gh issue create --title "Bug sur la page contact" --body "Le bouton Envoyer ne répond pas"
```

Cette ligne ouvre un ticket intitulé « Bug sur la page contact ». Vous n'avez pas à la retenir : c'est l'agent qui l'écrit.

Les agents à la demande, comme Claude Code, Codex, Antigravity ou Kilo Code, savent utiliser un terminal. Pour eux, un logiciel en ligne de commande est un chemin rapide et précis : une ligne suffit souvent là où il faudrait dix clics. Ils n'ont pas besoin de connecteur pour s'en servir : l'outil « lancer une commande » leur suffit.

On connecte ce logiciel à son compte **une fois**, le plus souvent par OAuth : une page officielle du service s'ouvre dans le navigateur, vous acceptez, et le logiciel garde cette connexion sur votre ordinateur.

!!! warning "Un logiciel en ligne de commande agit avec les droits du compte connecté"
    Un agent qui utilise un logiciel connecté à **votre** compte peut faire ce que ce compte a le droit de faire, y compris supprimer un projet. Quand le service le permet, connectez-le avec un compte aux droits limités (certains services parlent de « rôle »). Et gardez le réglage « il prépare, vous validez » (le cran 2 de l'échelle d'autonomie) : l'agent vous soumet chaque commande avant de la lancer.

### Le navigateur, en dernier recours

Beaucoup de sites (votre mutuelle, l'espace client d'un fournisseur, un site administratif) n'ont ni connecteur, ni logiciel en ligne de commande. L'agent peut alors **piloter un navigateur web** : il lit la page, clique et remplit les champs, comme vous le feriez.

Ce chemin existe presque partout, mais il est plus **lent**, plus **fragile** (le site change, un test « Je ne suis pas un robot » bloque) et plus **exposé** (l'agent lit des pages que n'importe qui a pu écrire). La page suivante lui est consacrée : [Les agents IA et le navigateur web](agents-ia-navigateur-web.md).

### Connecteur MCP, CLI ou navigateur : le comparatif

| | Connecteur MCP | Logiciel en ligne de commande (CLI) | Navigateur |
|---|---|---|---|
| **Ce que c'est** | Un petit programme qui présente à l'agent les outils d'un service | Un logiciel du service, auquel l'agent donne des ordres écrits dans un terminal | Le site lui-même, que l'agent utilise en cliquant comme vous |
| **Pour quels services** | Ceux qui en proposent un | Ceux qui en proposent un, surtout des services techniques | Presque tous les sites |
| **Rapidité et fiabilité** | Rapide et stable | Rapide et stable | Lent, fragile quand le site change |
| **Droits de l'agent** | Ceux que vous lui accordez (voir la deuxième question) | Ceux du compte connecté : à limiter | Tout ce que vous pouvez faire sur le site, une fois connecté |
| **Qui s'en sert surtout** | Les chatbots et tous les agents | Les agents à la demande, qui savent utiliser un terminal | Les agents web (extension de navigateur, navigateur dans le cloud), et tout agent quand il n'y a rien d'autre |

En pratique : cherchez d'abord un connecteur. S'il n'y en a pas et que votre agent sait utiliser un terminal, regardez si le service fournit un logiciel en ligne de commande. Le navigateur vient en dernier.

## Deuxième question : comment prouve-t-il qu'il a le droit ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Une clé API, c'est une clé sans nom dessus. Si quelqu'un la ramasse… »
- « Le bouton "Se connecter avec Google" cache un mécanisme très utile pour les agents IA. »
- « N'écrivez pas votre mot de passe dans une conversation avec une IA. Il y a mieux. »
- « Vous avez autorisé combien d'applications à lire vos mails ? Allez vérifier. »
Message clé : l'agent prouve son droit avec une clé API (une clé que vous devez garder) ou avec une autorisation OAuth (un laissez-passer que le service délivre, limite et peut annuler) ; le mot de passe, lui, ne s'écrit pas dans la conversation.
-->

Quel que soit le chemin, le service veut savoir **qui entre** et **avec quels droits**. Il y a deux bonnes réponses, la clé API et l'autorisation OAuth, et une mauvaise : votre mot de passe écrit dans la conversation.

### La clé API : une clé qu'on vous remet

Une **API** est la porte d'entrée d'un service **réservée aux programmes**. Vous, vous utilisez les boutons et les menus. Un programme utilise l'API : il envoie des demandes écrites dans un format convenu, et il reçoit des réponses dans le même format.

!!! info "Analogie"
    Au restaurant, vous lisez la carte et vous commandez en salle : c'est l'entrée des clients. Les fournisseurs, eux, passent par **la porte de service**, avec un bon de commande normalisé : c'est l'API.

Une **clé API** est un long code secret que le service vous remet. Elle dit : « Celui qui présente ce code a le droit d'utiliser l'API au nom de ce compte. » Elle fonctionne comme une vraie clé : on vous la remet, et c'est à vous de la garder. Elle ne porte pas de nom : quiconque la tient peut entrer.

On crée une clé API chez le service, sur la page de gestion de son compte développeur (souvent appelée « console »). On peut en général lui donner un nom et, selon les services, des **droits limités** (lecture seule, par exemple) et une **date d'expiration**. Elle n'est souvent affichée **qu'une seule fois**, au moment de sa création.

Les clés API servent aussi à payer un modèle à l'usage : voir [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md).

!!! danger "Une clé API se protège comme un mot de passe"
    - Celui qui a la clé peut agir **à votre place**, et parfois **dépenser votre argent** quand le service est facturé à l'usage.
    - Ne la collez ni dans une conversation, ni dans un mail, ni dans un document partagé, ni dans la mémoire de l'agent.
    - Rangez-la hors de la conversation : dans le champ prévu des réglages du logiciel et dans votre gestionnaire de mots de passe quand vous débutez, puis dans un **coffre-fort de secrets**, que l'agent peut utiliser sans avoir besoin de la lire, à condition que ses droits soient bien réglés : voir [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).
    - Si une clé a fuité, ou au moindre doute, **supprimez-la** tout de suite sur la page du service, créez-en une nouvelle, puis regardez si l'ancienne a été utilisée à votre insu.

### L'autorisation OAuth : un laissez-passer délivré par le service

Vous avez sans doute déjà utilisé **OAuth** sans le savoir : c'est le mécanisme qui se trouve derrière les boutons « Se connecter avec Google » ou « Se connecter avec Microsoft ». Pour un agent, OAuth sert à lui accorder un accès précis à votre compte, **sans lui donner votre mot de passe**.

Voici ce qui se passe :

1. Dans votre agent, vous cliquez sur **« Connecter »** en face du service voulu, votre messagerie par exemple.
2. Une **page officielle du service** s'ouvre. Vérifiez son adresse dans la barre du navigateur (pour Google : `accounts.google.com`). Si vous n'êtes pas déjà connecté, c'est **au service** que vous donnez votre mot de passe, pas à l'agent.
3. Le service affiche la liste de ce que l'agent demande : « Lire vos mails », « Créer des brouillons »… Chaque ligne est un droit précis.
4. Vous acceptez, ou vous refusez.
5. Le service remet à l'agent un **laissez-passer** (*jeton d'accès*), limité aux droits que vous avez acceptés. Rien à voir avec les tokens qui mesurent le texte : celui-ci est un code qui ouvre un accès. Il est souvent valable peu de temps, et renouvelé automatiquement tant que vous ne retirez pas l'autorisation.

[![Le parcours d'une autorisation OAuth : vous cliquez sur « Connecter » dans l'agent ; la page officielle du service s'ouvre, et c'est là que vous saisissez votre mot de passe ; le service affiche les droits demandés (lire les mails, créer des brouillons) ; vous acceptez ; le service remet à l'agent un laissez-passer (jeton d'accès) limité à ces droits ; l'agent n'a pas reçu votre mot de passe, et vous pouvez retirer l'autorisation quand vous voulez](images/connecter-agent-ia-applications-mcp-api-oauth-cli/schema-parcours-oauth.svg){ loading=lazy }](images/connecter-agent-ia-applications-mcp-api-oauth-cli/schema-parcours-oauth.svg "Ouvrir le schéma en grand")
/// caption
Avec OAuth, l'agent reçoit un laissez-passer limité, que vous pouvez faire annuler. Il ne reçoit pas votre mot de passe.
///

!!! info "Analogie"
    À l'accueil d'un immeuble, on ne confie pas le trousseau du gardien à un visiteur. L'accueil lui remet un **laissez-passer à son nom**, valable pour certains étages, et peut l'annuler à tout moment. Avec OAuth, le service joue le rôle de l'accueil, l'agent est le visiteur, et c'est vous qui dites à l'accueil de le laisser entrer.

**Lisez l'écran d'autorisation.** C'est le moment où vous décidez. Si un agent qui doit seulement lire votre agenda demande aussi à « envoyer des mails en votre nom » ou à « supprimer vos fichiers », refusez, ou cherchez pourquoi il le demande.

**Vous pouvez retirer une autorisation quand vous voulez.** Chaque service a, dans les réglages du compte, une page qui liste les applications autorisées et permet de leur retirer l'accès (chez Google, elle s'appelle « Applications associées »). Les intitulés changent de temps en temps : en cas de doute, cherchez « applications tierces » dans l'aide de votre compte. Dans l'agent lui-même, la page des connecteurs permet aussi de déconnecter un service.

### Et votre mot de passe ? Pas dans la conversation

Écrire son mot de passe dans la conversation, pour que l'agent se connecte lui-même, semble plus simple. C'est la mauvaise réponse à la deuxième question, pour quatre raisons :

- **Il ouvre tout.** Un mot de passe ne connaît pas de droits limités : l'agent peut faire tout ce que vous pouvez faire sur ce compte.
- **Il ne se retire pas.** Pour reprendre l'accès, il faut changer le mot de passe, partout où il sert.
- **Il reste écrit.** La conversation est conservée dans l'historique et envoyée au modèle. L'agent peut aussi recopier le mot de passe dans un fichier ou dans ses notes.
- **Il ne suffit souvent pas.** Beaucoup de comptes demandent en plus un code, reçu sur le téléphone : c'est la double authentification. L'agent n'a pas ce code.

Certains agents savent se connecter à un site avec des identifiants **enregistrés dans un gestionnaire de mots de passe** (un logiciel qui range vos mots de passe), après votre accord et, d'après leurs éditeurs, sans que le modèle les voie. Ce n'est pas la même chose que d'écrire le mot de passe dans la conversation : la page [Les agents IA et le navigateur web](agents-ia-navigateur-web.md) explique la différence.

### Clé API, OAuth ou mot de passe : le comparatif

| | Clé API | Autorisation OAuth | Mot de passe écrit dans la conversation |
|---|---|---|---|
| **L'image** | Une clé qu'on vous remet et que vous devez garder | Un laissez-passer nominatif, délivré par le service, qu'il peut annuler | Votre trousseau complet |
| **Ce que l'agent reçoit** | Un code secret, à ranger dans un coffre-fort de secrets | Un laissez-passer (jeton d'accès), remis par le service | Le mot de passe lui-même |
| **Droits** | Ceux de la clé : limités quand le service le permet | Seulement ceux que vous avez acceptés à l'écran | Tous vos droits sur le compte |
| **Pour le retirer** | Supprimer la clé chez le service | Retirer l'autorisation dans les réglages du compte | Changer de mot de passe |
| **Le risque principal** | La clé fuit : quiconque la tient peut s'en servir | Accepter trop de droits sans lire l'écran | Il reste écrit dans l'historique, et il ouvre tout |

En pratique : quand un service propose OAuth, prenez OAuth : vous n'avez pas de clé à créer ni à ranger vous-même. Le laissez-passer est gardé par le logiciel : il reste un secret, mais vous pouvez le faire annuler quand vous voulez. Une clé API s'utilise quand le service ne propose que cela, ce qui est fréquent pour les services payés à l'usage : elle va alors dans un coffre-fort de secrets. Le mot de passe ne s'écrit pas dans une conversation.

## Des exemples, service par service

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Ce que votre agent peut faire dans Gmail, Drive, Agenda et Canva. »
- « Pour chaque application, posez les deux questions : par où, et avec quelle preuve. »
- « Une seule phrase, quatre connexions : la matinée d'une gérante d'agence. »
Message clé : pour chaque service, on retrouve les deux réponses : un chemin (connecteur, CLI ou navigateur) et une preuve (OAuth ou clé API).
-->

Le tableau applique les deux questions à quelques services courants.

| Service | Ce que l'agent peut y faire | Par où il passe | Comment il prouve son droit |
|---|---|---|---|
| **Gmail** | Résumer les mails du jour, retrouver une pièce jointe, préparer des brouillons de réponse | Connecteur | Autorisation OAuth |
| **Google Drive** | Chercher un document, le résumer, ranger des fichiers | Connecteur | Autorisation OAuth |
| **Google Agenda** | Trouver un créneau libre, créer un rendez-vous | Connecteur | Autorisation OAuth |
| **Canva** | Créer un visuel à partir d'un modèle | Connecteur MCP de Canva | Autorisation OAuth |
| **GitHub** | Lire un projet, ouvrir et commenter des tickets | Connecteur MCP de GitHub, ou son logiciel en ligne de commande `gh` | Autorisation OAuth |
| **Un service payé à l'usage** (envoi de SMS, paiement en ligne…) | Envoyer un SMS de rappel, retrouver un paiement | Connecteur, quand le service en propose un | Clé API, aux droits limités si possible |
| **L'espace client d'un petit fournisseur** | Télécharger la facture du mois | Navigateur | Votre compte, auquel vous vous connectez vous-même |

!!! example "Exemple concret : la matinée d'une gérante d'agence immobilière"
    « Regarde mes mails de la nuit, ajoute les demandes de visite dans mon agenda sur les créneaux libres, prépare les réponses de confirmation en brouillon, et crée dans Canva la publication du nouveau mandat avec les photos du dossier Drive *Mandat Dupont*. »

    Ici, l'agent utilise **quatre connexions** : Gmail, Google Agenda, Google Drive et Canva. Toutes passent par un connecteur, et toutes ont été autorisées par OAuth. Les réponses restent en **brouillon** : c'est elle qui clique sur « Envoyer ».

## La règle d'or : le moindre privilège

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Donneriez-vous les clés de toute la maison à quelqu'un qui doit juste arroser les plantes ? »
- « La règle n° 1 de sécurité avec un agent IA tient en trois mots. »
Message clé : on n'ouvre à un agent que les portes nécessaires à sa tâche, avec les droits les plus limités possibles, et on les referme quand il n'en a plus besoin.
-->

Le **principe du moindre privilège** est une règle de base de la sécurité informatique : chaque personne, et chaque agent, ne reçoit **que** les droits nécessaires à sa mission.

En pratique :

- [x] **Lecture seule** quand l'agent n'a besoin que de lire : résumer des mails ne demande pas de pouvoir les supprimer.
- [x] **Brouillons plutôt qu'envoi** : l'agent prépare, vous validez.
- [x] **Un dossier, pas tout le Drive** ; un seul projet sur GitHub, pas tous.
- [x] **Clés API aux droits limités**, avec une date d'expiration, quand le service le permet.
- [x] **Comptes séparés** pour les tâches sensibles : une adresse mail réservée à l'agent, un compte de test.
- [x] **Votre accord avant les actions qu'on ne peut pas annuler** : envoyer, payer, supprimer, publier.
- [x] **Ménage régulier** : retirez les autorisations qui ne servent plus.

Ces règles sont reprises dans [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## Synthèse du module : cinq façons d'équiper un agent

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Prompt, fichier d'instructions, skill, mémoire, connexion : cinq mots, cinq rôles. »
- « Tout ce que vous pouvez donner à un agent IA, en un seul tableau. »
- « Quatre choses qu'il lit, une chose qui le fait agir. »
Message clé : le prompt, le fichier d'instructions, la skill et la mémoire donnent à l'agent quelque chose à lire ; la connexion lui donne de quoi agir dans un service. C'est pour elle que les droits comptent le plus.
-->

Ce module a présenté plusieurs façons d'équiper un agent. Elles ne servent ni au même moment, ni à la même chose. Le tableau les met côte à côte, avec l'exemple d'un artisan qui fait préparer ses devis par un agent.

| Équipement | Ce que c'est | Quand l'agent s'en sert | Exemple | Où c'est expliqué |
|---|---|---|---|---|
| **Prompt** | La demande que vous écrivez maintenant | Une fois, dans cette conversation | « Fais un devis pour M. Durand, salle de bain de 6 m² » | [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md) |
| **Fichier d'instructions** | Vos règles, écrites une fois | En entier, au début de chaque session | « Toujours vouvoyer les clients. Ne supprime aucun fichier. » | [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md) |
| **Skill** | Un savoir-faire pour une tâche précise | Seulement quand la tâche s'y prête | « Comment on fait un devis chez nous » | [Les skills des agents IA](skills-agents-ia.md) |
| **Mémoire** (notes et journal) | Ce qui a été fait, décidé, appris | Il la lit en début de session et la complète à la fin | « M. Durand préfère être appelé le matin » | [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md) |
| **Connexion** | Des outils pour agir dans un service, et le droit de s'en servir | Quand la tâche demande d'agir dans ce service | Le connecteur de l'agenda, autorisé par OAuth, pour proposer un rendez-vous à M. Durand | Cette page |

En pratique : les quatre premiers donnent à l'agent **quelque chose à lire**. Ils changent ce qu'il sait, pas ce qu'il peut faire. Une réserve : une skill peut apporter des scripts, que l'agent exécute avec les outils qu'il a déjà (voir [Les skills des agents IA](skills-agents-ia.md)). La connexion est d'une autre nature : elle lui donne **de quoi agir** dans vos services. C'est donc pour elle que les droits comptent le plus.

Le module se termine par deux pages qui prolongent celle-ci : [Les agents IA et le navigateur web](agents-ia-navigateur-web.md), le chemin de dernier recours, et [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md), pour ranger les clés API et les mots de passe dont les connexions ont besoin.

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Connecter une IA à vos applications : le résumé en une image. »
- « Deux questions, cinq réponses : la fiche à enregistrer. »
Message clé : par où passe l'agent (connecteur MCP, CLI, navigateur en dernier recours) ; comment il prouve qu'il a le droit (OAuth de préférence, clé API rangée dans un coffre-fort de secrets, pas de mot de passe dans la conversation) ; et le moindre privilège.
-->

| Je veux… | Par où passe l'agent | Comment il prouve son droit |
|---|---|---|
| Que mon chatbot lise mes mails et mon agenda | Le connecteur prêt à l'emploi, dans les paramètres | Une autorisation OAuth |
| Relier un même service à plusieurs agents | Le connecteur MCP du service | OAuth, ou une clé API |
| Qu'un agent à la demande travaille dans GitHub | Le logiciel en ligne de commande du service, ou son connecteur MCP | OAuth, accordé une fois |
| Qu'un agent utilise un service payé à l'usage | Un connecteur, quand le service en propose un | Une clé API, rangée dans un coffre-fort de secrets |
| Agir sur un site qui n'offre aucun de ces moyens | Le navigateur, en dernier recours | Votre compte, auquel vous vous connectez vous-même |

À retenir aussi : pas de mot de passe écrit dans la conversation, et seulement les droits nécessaires à la tâche (le moindre privilège).

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Vous voulez que votre agent lise votre agenda en ligne pour vous proposer des créneaux. Répondez aux deux questions de cette page : par où passe-t-il, et comment prouve-t-il qu'il a le droit ?
2. Lors d'une autorisation OAuth, à qui donnez-vous votre mot de passe : à l'agent ou au service ? Que reçoit l'agent ?
3. Repérez les erreurs dans ce raisonnement : « Pour aller plus vite, j'ai écrit le mot de passe de ma boîte mail dans la conversation avec mon agent. S'il y a un problème, je lui dirai de l'oublier. »
4. Vous reliez un agent à votre messagerie pour qu'il vous résume les mails du matin. L'écran d'autorisation annonce : « Lire, envoyer et supprimer vos mails ». Que faites-vous ?
5. Vous vous apercevez que vous avez collé hier une clé API dans un document partagé avec plusieurs personnes. Que faites-vous ?
6. Rangez chaque élément dans le bon équipement (prompt, fichier d'instructions, skill, mémoire ou connexion) : (a) « Réponds toujours en français » ; (b) la marche à suivre pour préparer une facture ; (c) « Le client a validé le devis hier » ; (d) le droit de créer un rendez-vous dans votre agenda ; (e) « Prépare la facture de Mme Martin ».

??? success "Corrigé"
    1. **Par où** : par un connecteur (un connecteur MCP, ou le connecteur prêt à l'emploi de votre chatbot), qui lui présente des outils comme « lister les événements ». **La preuve** : une autorisation OAuth. Vous cliquez sur « Connecter », vous acceptez sur la page officielle du service les droits demandés (ici, lire l'agenda suffit), et le service remet à l'agent un laissez-passer limité à ces droits.
    2. **Au service**, sur sa page officielle, et seulement si vous n'y êtes pas déjà connecté. L'agent ne reçoit pas le mot de passe : il reçoit un **laissez-passer** (jeton d'accès), limité aux droits que vous avez acceptés, et que vous pouvez faire annuler en retirant l'autorisation.
    3. Il y a deux erreurs. D'abord, écrire le mot de passe dans la conversation : il ouvre tout le compte, sans droits limités, il reste dans l'historique et il est envoyé au modèle. Ensuite, croire que l'agent peut « l'oublier » : le texte reste écrit dans la conversation, et l'agent a pu le recopier ailleurs. La seule façon de reprendre l'accès est de **changer le mot de passe**. Il fallait passer par le connecteur de la messagerie, avec une autorisation OAuth.
    4. Vous n'acceptez pas tel quel. Pour résumer des mails, **lire** suffit : c'est le principe du moindre privilège. Cherchez si le connecteur propose un accès en lecture seule, ou un autre connecteur plus limité. Si vous acceptez quand même, réglez l'agent pour qu'il prépare des brouillons et vous demande votre accord avant tout envoi ou toute suppression.
    5. Vous considérez la clé comme compromise : vous la **supprimez** sur la page du service et vous en créez une nouvelle, sans attendre de savoir si quelqu'un s'en est servi. Vous retirez la clé du document, vous regardez sur la page du service si elle a été utilisée à votre insu, et vous rangez la nouvelle dans un coffre-fort de secrets.
    6. (a) **Fichier d'instructions** : c'est une règle, relue à chaque session. (b) **Skill** : c'est un savoir-faire, ouvert quand on demande une facture. (c) **Mémoire** : c'est un fait à retrouver plus tard, noté dans le journal ou la note du projet. (d) **Connexion** : c'est un outil pour agir dans un service, avec le droit de s'en servir. (e) **Prompt** : c'est la demande du moment.

## Ressources

- [Model Context Protocol](https://modelcontextprotocol.io) — Site officiel du standard MCP
- [Serveurs MCP de référence](https://github.com/modelcontextprotocol/servers) — Exemples de connecteurs publiés par le projet MCP
- [Serveur MCP officiel de GitHub](https://github.com/github/github-mcp-server) — Le connecteur MCP de GitHub
- [GitHub CLI](https://cli.github.com) — Le logiciel en ligne de commande `gh`
- [Claude — centre d'aide](https://support.claude.com) — Activer et gérer les connecteurs de Claude
- [ChatGPT — centre d'aide](https://help.openai.com) — Activer et gérer les applications connectées à ChatGPT
- [Mistral — connecteurs de Vibe](https://docs.mistral.ai/vibe/work/web/connectors) — Documentation des connecteurs de Vibe
- [Google — gérer les applications associées à votre compte](https://support.google.com/accounts/answer/13533235?hl=fr) — Voir et retirer les autorisations données à des applications

Partie précédente : [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md) · Partie suivante : [Les agents IA et le navigateur web](agents-ia-navigateur-web.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
