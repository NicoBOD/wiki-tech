---
title: "La carte de l'atelier : l'installation complète d'un coup d'œil"
date: 2026-12-17
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - hebergement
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

# La carte de l'atelier : l'installation complète d'un coup d'œil

!!! abstract "Résumé"
    Cette page clôt la partie théorique du cours. Elle réunit sur **une seule carte** les pièces présentées une par une : un poste de travail avec plusieurs harness, une mémoire commune et des skills synchronisées, un serveur loué, les services qui y tournent, un accès privé pour le joindre, et les agents reliés à l'ensemble. Elle explique trois notions utiles pour lire cette carte (**conteneur**, **réseau privé**, **passerelle de modèles**), puis montre quel service répond à quel besoin et qui fait quoi : vous, l'agent, le service. Elle ne contient aucune procédure : les travaux pratiques montreront l'installation pas à pas, et une courte section dit dans quel ordre.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — à lire après les autres pages du parcours |
| Durée estimée | 25 min de lecture |
| Module | Module 6, « Pour finir », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-24 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Installer plusieurs harness sur le poste de travail (Claude Code, Codex, Antigravity, Kilo Code)
- Créer le dépôt privé de la mémoire commune sur GitHub et répartir les skills avec Skillshare
- Louer un serveur chez un hébergeur et le préparer
- Installer Coolify, puis les services un par un : OpenBao, n8n, OmniRoute, Hermes Agent, Paperclip, Multica
- Mettre en place l'accès privé au serveur avec Tailscale
- Relier les agents aux services (CLI, clé API, connecteur MCP) et régler leur autonomie
- Mettre en place une sauvegarde hors de portée des agents et tester une restauration
-->

---

## Pourquoi une carte

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous connaissez toutes les pièces. Voici comment elles s'assemblent. »
- « Mon atelier d'agents IA, en une seule image. »
- « Vous n'avez pas besoin de tout : la carte sert à savoir où vous allez. »
Message clé : la carte de l'atelier montre comment les pièces du cours s'assemblent ; c'est un exemple, pas un modèle à copier, et un seul harness suffit pour débuter.
-->

Le cours a présenté les pièces une par une : les modèles, les harness (les programmes qui exécutent ce que le modèle décide), les agents proactifs, les équipes d'agents, les skills (des fiches de savoir-faire), la mémoire, les connexions, les secrets. Il reste à voir comment elles s'assemblent.

Cette page décrit une **installation type**, que ce cours appelle l'**atelier** : l'ensemble des machines, des logiciels et des réglages avec lesquels on fait travailler ses agents. Trois précisions avant de la lire :

- **C'est un exemple, pas un modèle à copier.** Chaque logiciel cité peut être remplacé par un autre du même genre.
- **Vous n'avez pas besoin de tout.** Un seul harness sur votre ordinateur suffit pour débuter. La progression conseillée est dans [Choisir son type d'IA](choisir-son-type-agent-ia.md).
- **Aucune installation n'est décrite ici.** Les travaux pratiques montreront l'installation pas à pas. Leurs grandes étapes sont données plus bas, dans « Ce que les travaux pratiques mettront en place ».

## La carte en un coup d'œil

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un PC, un dépôt GitHub, un serveur : l'atelier d'agents IA en six parties. »
- « Où tourne quoi ? La carte qui répond en une image. »
Message clé : l'atelier se lit en six parties : le poste de travail, la mémoire commune, le serveur loué, les services du serveur, l'accès privé, et les liaisons entre les agents et les services.
-->

[![Carte de l'atelier, en trois zones reliées. À gauche, le poste de travail : vous, et quatre harness côte à côte, Claude Code, Codex, Antigravity et Kilo Code, chacun branché sur un modèle. En haut, au centre, un dépôt privé sur GitHub : la mémoire commune (fichier d'instructions, dossier de notes) et les skills, que Skillshare répartit entre les harness du poste ; le poste et le serveur récupèrent tous deux cette mémoire et y envoient leurs modifications. À droite, un serveur loué chez un hébergeur, où tournent des services en conteneurs : Coolify, la plateforme qui installe et met à jour les autres ; OpenBao, le coffre-fort de secrets ; n8n, l'automatisation à règles fixes ; OmniRoute, la passerelle de modèles, d'où partent des flèches vers plusieurs fournisseurs de modèles situés hors du serveur ; Hermes Agent, l'agent proactif ; Paperclip et Multica, les équipes d'agents. Entre le poste et le serveur, un réseau privé (Tailscale) : les pages d'administration du serveur ne sont joignables que par vos appareils. Votre téléphone écrit à Hermes Agent par une messagerie. Des flèches relient les agents aux services, avec trois étiquettes : CLI, clé API, connecteur MCP. En bas, l'échelle d'autonomie à quatre crans rappelle que vous choisissez ce que l'agent fait sans vous demander. Une sauvegarde est dessinée à l'écart, hors de portée des agents.](images/carte-atelier-agents-ia/schema-carte-atelier.svg){ loading=lazy }](images/carte-atelier-agents-ia/schema-carte-atelier.svg "Ouvrir le schéma en grand")
/// caption
L'atelier d'un coup d'œil : un poste de travail, une mémoire commune, un serveur et ses services, un accès privé.
///

La carte se lit en six parties :

1. **Le poste de travail**, avec plusieurs harness côte à côte.
2. **La mémoire commune et les skills**, synchronisées entre les appareils et les harness.
3. **Le serveur loué** chez un hébergeur : un ordinateur allumé en permanence, auquel on accède à distance.
4. **Les services** qui tournent sur ce serveur.
5. **L'accès privé** au serveur, par un réseau privé.
6. **Les liaisons** entre les agents et les services, avec plus ou moins d'autonomie.

Les sections suivantes les reprennent dans cet ordre.

## Le poste de travail : plusieurs harness côte à côte

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Claude Code, Codex, Antigravity, Kilo Code : pourquoi en installer plusieurs ? »
- « Un harness suffit pour débuter. Voici ce que les autres apportent ensuite. »
Message clé : le poste de travail accueille un ou plusieurs harness ; en avoir plusieurs donne accès à plusieurs modèles, permet un second avis et évite de dépendre d'un seul fournisseur.
-->

Le poste de travail, c'est votre ordinateur. On y installe un ou plusieurs **harness** : Claude Code, Codex, Antigravity, Kilo Code. Chacun, branché sur un modèle, forme un **agent à la demande** : il se met au travail quand vous lui confiez une tâche, puis il s'arrête.

Pourquoi en installer plusieurs ?

- Claude Code, Codex et Antigravity donnent d'abord accès aux modèles de leur fabricant ; Kilo Code laisse choisir le modèle.
- Quand l'un atteint la limite d'utilisation de votre abonnement, vous continuez avec un autre.
- Vous pouvez faire relire par l'un le travail de l'autre : un second avis, donné par un autre modèle, peut repérer une erreur que le premier a laissée passer.
- Vous dépendez moins d'un seul fournisseur.

Ces quatre harness sont présentés et comparés dans [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

## La mémoire commune et les skills synchronisées

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Quatre harness, deux appareils, un serveur : et une seule mémoire. »
- « GitHub transporte, Skillshare répartit. »
Message clé : un dépôt privé sur GitHub contient les instructions, les notes et les skills ; GitHub les transporte d'un appareil à l'autre, Skillshare répartit les skills entre les harness d'un même appareil.
-->

Plusieurs harness sur plusieurs appareils, ce sont autant de dossiers de skills et de fichiers d'instructions séparés. L'atelier les réunit à un seul endroit : un **dépôt privé sur GitHub**. Un dépôt est un dossier dont le logiciel Git garde l'historique ; GitHub en conserve une copie en ligne, et « privé » veut dire que vous seul la voyez, avec les personnes que vous invitez.

On y range :

- le **fichier d'instructions** commun (`AGENTS.md`) : vos règles ;
- le **dossier de notes** et le journal : ce qui a été fait, ce qui reste à faire ;
- les **skills** : les fiches de savoir-faire.

Deux logiciels font circuler cette mémoire :

| | GitHub | Skillshare |
|---|---|---|
| **Ce que c'est** | Un site qui conserve en ligne une copie du dépôt | Un logiciel open source, installé sur chaque appareil |
| **Ce qu'il fait** | Il transporte la mémoire **d'un appareil à l'autre** | Il répartit les skills **entre les harness d'un même appareil** |
| **Le geste** | Récupérer la dernière version avant de travailler, envoyer ses modifications ensuite | Modifier une skill à un seul endroit : les harness reliés voient la nouvelle version |

En pratique : le serveur fait comme le poste de travail. L'agent proactif qui y tourne récupère la même mémoire. Ce que vous avez fait noter le matin sur votre ordinateur, il peut le relire le soir sur le serveur.

Une règle sans exception : **ni mot de passe ni clé API dans ce dépôt**, même privé. Une clé API est un code secret qui donne accès à un service et sert à vous facturer. Les secrets vont dans le coffre-fort de secrets, présenté plus bas.

Le principe est détaillé dans [Les skills des agents IA](skills-agents-ia.md) et dans [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

## Le serveur loué

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre PC s'éteint le soir. Votre agent proactif, lui, a besoin d'une machine qui reste allumée. »
- « Un petit serveur loué : la pièce qui fait tourner l'atelier jour et nuit. »
Message clé : un serveur loué chez un hébergeur reste allumé en permanence ; il fait tourner les harness et les services, pas les modèles, et c'est vous qui en êtes responsable.
-->

Votre ordinateur s'éteint, se met en veille, part en déplacement. Un agent proactif ou une équipe d'agents a besoin d'une machine allumée en permanence : un **serveur**.

Dans l'atelier, c'est un petit serveur loué chez un **hébergeur** (l'entreprise qui fournit la machine), par exemple OVHcloud ou Infomaniak. Les critères pour choisir un hébergeur (coût, lieu des données, engagement environnemental et éthique, support en français, simplicité) sont expliqués dans [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md).

Deux points à garder en tête :

- **Ce serveur fait tourner les harness et les services, pas les modèles.** Les modèles restent chez leurs fournisseurs, dans le **cloud** (les ordinateurs d'une entreprise, que l'on joint par Internet) : le serveur les appelle par Internet. Ce que les agents lisent part donc chez ces fournisseurs.
- **Louer un serveur, c'est en devenir responsable** : l'installer, le tenir à jour, le protéger, le sauvegarder.

## Trois notions pour lire la suite

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Conteneur, réseau privé, passerelle de modèles : trois mots, trois images. »
- « Un conteneur, c'est une boîte. Un réseau privé, c'est un couloir fermé. Une passerelle, c'est un standard téléphonique. »
- « Pourquoi la porte de votre serveur ne doit pas donner sur la rue. »
Message clé : un conteneur est une boîte qui contient une application et ce qu'il lui faut ; un réseau privé réserve l'accès au serveur à vos appareils ; une passerelle de modèles offre un point d'entrée unique vers plusieurs fournisseurs de modèles.
-->

Trois mots reviennent dans la description des services. Les voici, chacun avec une image.

### Le conteneur

Un **conteneur** est une boîte fermée qui contient une application et tout ce qu'il lui faut pour fonctionner. Un serveur fait tourner plusieurs conteneurs côte à côte, chacun dans son compartiment. On peut en installer un, le mettre à jour ou le supprimer sans toucher aux autres. **Docker** est un logiciel qui fait tourner des conteneurs ; vous croiserez souvent son nom.

!!! info "Analogie"
    Pensez au transport maritime. La même caisse métallique, aux dimensions standard, se pose sur n'importe quel bateau ou n'importe quel camion, sans que le transporteur ait à savoir ce qu'elle contient. De même, une application en conteneur se pose sur n'importe quel serveur équipé pour les recevoir.

À savoir : un conteneur **sépare** les applications, il ne les rend pas sûres pour autant. Une application mal réglée reste mal réglée dans sa boîte.

### L'accès privé au serveur : le réseau privé virtuel

Un serveur loué est relié à Internet. Ses pages d'administration (celles où l'on règle les services) peuvent donc, si l'on ne fait rien, être atteintes par n'importe qui. Des programmes automatiques parcourent Internet et essaient des mots de passe sur les serveurs qu'ils trouvent.

Un **réseau privé virtuel** (en anglais *VPN*, pour *Virtual Private Network*) relie vos appareils entre eux par des liaisons chiffrées, comme s'ils étaient branchés sur le même réseau à la maison. On règle alors le serveur pour que ses pages d'administration ne répondent qu'aux appareils de ce réseau : votre ordinateur, votre téléphone.

!!! info "Analogie"
    Sans réseau privé, la porte d'administration du serveur donne sur la rue : n'importe qui peut venir essayer la poignée. Avec un réseau privé, elle donne sur un couloir fermé, où seuls vos appareils entrent.

**Tailscale** est un service de ce genre. Il se présente comme un moyen de créer un réseau privé entre ses appareils, à partir de WireGuard, une technique de réseau privé chiffré dont le code est open source. Les appareils échangent directement entre eux, sans réglage compliqué du réseau. Les programmes installés sur les appareils sont en grande partie open source. Le service central qui met les appareils en relation, lui, est tenu par l'entreprise Tailscale, et son code n'est pas public.

Deux précisions :

- le mot « VPN » désigne aussi des services commerciaux qui servent à masquer sa position sur Internet. Ce n'est pas le même usage : ici, il s'agit de relier **vos propres appareils** ;
- un réseau privé protège l'accès, pas le reste. Il ne remplace ni des mots de passe solides, ni les mises à jour. Et un site destiné au public reste, lui, ouvert à tous.

!!! tip "Logiciels similaires"
    **WireGuard** peut s'utiliser seul, en réglant soi-même chaque appareil : voir sur le wiki [Mettre en place un VPN WireGuard simple entre deux machines Ubuntu](../../reseaux/mettre-en-place-vpn-wireguard-simple-entre-deux-machines-ubuntu.md), pour un public plus technique. **Headscale** est une version open source du service central de Tailscale, à installer soi-même ; elle est développée par une communauté indépendante de l'entreprise.

### La passerelle de modèles

Chaque fournisseur de modèles a sa propre adresse, sa propre clé API et ses propres limites. Avec quatre harness, un agent proactif et une équipe d'agents, cela fait vite beaucoup de clés à distribuer et à surveiller.

Une **passerelle de modèles** est un service placé entre vos agents et les fournisseurs. Vos agents ne connaissent qu'elle : une seule adresse, une seule clé. La passerelle garde les clés des fournisseurs, envoie chaque demande à l'un d'eux, et passe à un autre quand le premier est en panne ou a atteint sa limite. Elle tient aussi le compte de ce qui est consommé.

!!! info "Analogie"
    C'est un **standard téléphonique**. Vous composez toujours le même numéro ; le standard vous met en relation avec le bon interlocuteur et, s'il ne répond pas, essaie le suivant.

**OmniRoute** est une passerelle de ce genre : un logiciel open source (licence MIT), à installer soi-même. Son dépôt la décrit ainsi : elle réunit derrière une seule adresse les offres gratuites de nombreux fournisseurs, vos clés payantes et d'autres points d'accès compatibles ; elle choisit une route pour chaque demande, passe au fournisseur suivant quand l'un atteint sa limite, et suit ce qu'il reste de chaque quota.

Quatre précautions valent pour toute passerelle de modèles :

- **Les offres gratuites restent celles des fournisseurs.** C'est vous qui créez les comptes, et chaque fournisseur fixe ses limites et ses conditions d'utilisation. Lisez-les : certains refusent d'être appelés par un autre logiciel que le leur.
- **Changer de modèle, c'est changer de qualité.** Si la passerelle bascule vers un modèle plus petit, le travail de l'agent peut être moins bon. Fixez vous-même les modèles autorisés pour les tâches qui comptent.
- **Vos demandes partent chez plusieurs fournisseurs**, chacun avec ses propres règles pour vos données.
- **Tout passe par elle** : vos demandes, et les clés de vos fournisseurs. Elle se protège avec le même soin qu'un coffre-fort de secrets : accès privé, mises à jour, droits limités.

Des services en ligne rendent le même genre de service sans rien installer : ce sont les intermédiaires présentés dans [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md).

## Les services du serveur : quel service pour quel besoin

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Sept besoins, sept types de service : à quoi sert chacun ? »
- « Partez du besoin, pas de la liste. »
- « Un service de plus, c'est un logiciel de plus à mettre à jour, à sauvegarder et à protéger. »
Message clé : chaque service de l'atelier répond à un besoin précis (installer, garder les secrets, répéter, donner accès aux modèles, agir à heure fixe, travailler en équipe, accéder en privé) ; on n'installe que ceux dont on se sert.
-->

Sur le serveur, chaque service répond à un besoin. Les logiciels cités sont des **exemples** : d'autres rendent le même service.

| Votre besoin | Type de service | Exemple dans l'atelier | Où c'est expliqué |
|---|---|---|---|
| Installer des applications sur le serveur et les mettre à jour, sans tout faire à la main | Plateforme d'installation d'applications en conteneurs | Coolify | Cette page |
| Ranger les mots de passe et les clés API hors des conversations et des fichiers | Coffre-fort de secrets | OpenBao | [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md) |
| Répéter une suite d'étapes connue d'avance | Automatisation à règles fixes | n8n | [Les actions proactives des agents IA](actions-proactives-agents-ia.md) |
| Donner à tous les agents un seul point d'entrée vers les modèles | Passerelle de modèles | OmniRoute | Cette page |
| Avoir un agent qui travaille à heure fixe ou quand un événement survient, et qui vous écrit | Agent proactif | Hermes Agent | [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md) |
| Faire travailler plusieurs agents sur des tickets (des fiches qui décrivent chacune un travail à faire), avec un suivi | Équipe d'agents | Paperclip, Multica | [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md) |
| Joindre le serveur sans l'ouvrir à tout Internet | Réseau privé | Tailscale | Cette page |

En pratique : partez du besoin, pas de la liste. Un service de plus, c'est un logiciel de plus à mettre à jour, à sauvegarder et à protéger. N'installez que ceux dont vous vous servez.

### Coolify, la plateforme qui installe les autres

Sans aide, installer une application sur un serveur demande de taper des **commandes** (des ordres écrits donnés à l'ordinateur, une ligne à la fois). **Coolify** remplace une grande partie de ce travail par un tableau de bord, que l'on ouvre dans un navigateur. Le projet se décrit comme une plateforme open source, à installer sur ses propres serveurs, pour mettre en service des applications, des bases de données (des logiciels qui rangent des informations de façon organisée) et d'autres services.

Dans l'atelier, c'est par Coolify que l'on installe les autres services, chacun dans son conteneur. D'après sa présentation, il s'occupe aussi de leur donner une adresse web sécurisée, de programmer des sauvegardes et d'envoyer des alertes.

### Ce que chaque logiciel dit de lui-même

Ce second tableau reprend la description que chaque projet donne sur son site ou dans son dépôt, avec sa licence.

| Logiciel | Ce que c'est, d'après son éditeur | Code et licence | Où il tourne |
|---|---|---|---|
| **Coolify** | Une plateforme pour mettre en service des applications, des bases de données et des services sur ses propres serveurs | Open source (licence Apache 2.0) | Sur votre serveur ; l'éditeur propose aussi une version en ligne |
| **OpenBao** | Un logiciel pour gérer, stocker et distribuer des données sensibles : secrets, certificats, clés | Open source (licence MPL 2.0) | Sur votre serveur |
| **n8n** | Une plateforme d'automatisation, qui sait aussi faire appel à des modèles d'IA | Code public, licence avec restrictions | Sur votre serveur, ou dans la version en ligne de l'éditeur |
| **OmniRoute** | Une passerelle d'IA : un point d'entrée unique vers de nombreux fournisseurs de modèles | Open source (licence MIT) | Sur votre ordinateur ou sur votre serveur |
| **Hermes Agent** | Un agent à héberger soi-même, avec un planificateur, une mémoire et des messageries | Open source (licence MIT) | Sur votre ordinateur ou sur votre serveur |
| **Paperclip** | Une application pour gérer des agents IA au travail, organisés comme une entreprise | Open source (licence MIT) | Sur votre ordinateur ou sur votre serveur |
| **Multica** | Un espace de travail d'équipe, où des agents à la demande partagent un même tableau de tickets | Code public, licence avec restrictions | Dans la version en ligne de l'éditeur, ou sur votre serveur |
| **Tailscale** | Un réseau privé entre vos appareils | Programmes des appareils en grande partie open source ; service central au code non public | Un programme sur chaque appareil ; le service central est chez l'éditeur |

En pratique : « open source » et « code public » ne veulent pas dire la même chose. La différence est expliquée dans [Qui fait quoi en IA ?](qui-fait-quoi-anthropic-openai-google-open-source.md). Une licence peut changer : avant d'installer un logiciel pour votre travail ou pour un client, relisez-la sur le site du projet.

## Relier les agents aux services

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Par où passe l'agent ? Comment prouve-t-il qu'il a le droit ? Deux questions pour chaque liaison. »
- « Un agent qui administre un serveur : à quel cran d'autonomie ? »
Message clé : chaque liaison entre un agent et un service répond à deux questions (par où il passe, comment il prouve qu'il a le droit) et se règle sur un cran de l'échelle d'autonomie ; sur un service dont on se sert réellement, on reste au cran 2.
-->

Sur la carte, des flèches relient les agents aux services. Pour chacune, on retrouve les deux questions de la page [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md) :

| La question | Les réponses possibles |
|---|---|
| **Par où passe l'agent ?** | Par une **CLI** : un logiciel en ligne de commande, auquel on donne un ordre écrit, une ligne à la fois. Par un **connecteur MCP** : un petit programme qui présente à l'agent les actions possibles dans une application. Par le navigateur, en dernier recours |
| **Comment prouve-t-il qu'il a le droit ?** | Par une **clé API**, remise par le service. Ou par une autorisation que le service délivre lui-même et qu'il peut annuler. Pas par votre mot de passe |

En pratique : plusieurs services de l'atelier prévoient ces liaisons. Coolify et OmniRoute, par exemple, annoncent chacun une CLI et un serveur MCP (ici, « serveur » désigne un petit programme connecteur, pas une machine). Les clés qui ouvrent ces accès se rangent dans le coffre-fort de secrets.

Reste à choisir **ce que l'agent fait sans vous demander**. C'est l'échelle d'autonomie de la page [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md), appliquée ici au serveur :

| Cran | Exemple sur le serveur |
|---|---|
| **1. Il propose** | « Dis-moi quels services ont une mise à jour en attente. » Il lit et vous répond, sans rien modifier |
| **2. Il prépare, vous validez** | Il prépare la mise à jour d'un service et vous montre ce qu'il va faire ; vous lisez, puis vous acceptez |
| **3. Il agit seul sur ce qui est réversible** | Sur un service d'essai, sans données réelles, il installe, règle et recommence sans vous interrompre |
| **4. Il agit seul sur tout** | Seulement sur un serveur de test, que l'on peut effacer et refaire |

Sur un serveur, beaucoup d'actions engagent : un service arrêté, c'est un site qui ne répond plus ou un agent qui ne travaille plus. Pour tout service dont vous vous servez réellement (on dit qu'il est « en production »), restez au cran 2.

## Qui fait quoi dans l'atelier : vous, l'agent, le service

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous décidez, l'agent interprète, le service applique. »
- « Ce qui doit tenir à coup sûr ne se confie pas à une instruction. »
- « Dans un atelier d'agents IA, qui est responsable de quoi ? »
Message clé : vous décidez et vous répondez du résultat ; l'agent interprète et agit, et peut se tromper ; le service applique ses règles de la même façon à chaque fois. Ce qui doit tenir à coup sûr se règle dans un service.
-->

Trois acteurs se partagent le travail : vous, l'agent et le service.

| Ce qu'il y a à faire | Vous | L'agent | Le service |
|---|---|---|---|
| **Installer une application** | Vous choisissez et vous validez | Il prépare l'installation et la lance | Coolify crée le conteneur et le met à jour |
| **Utiliser un secret** | Vous fixez qui a droit à quoi | Il s'en sert sans avoir besoin de le lire, à condition que ses droits soient bien réglés | OpenBao garde le secret et peut tenir le journal des accès |
| **Répéter une tâche connue d'avance** | Vous écrivez la règle, ou vous la validez | Il peut vous aider à l'écrire | n8n l'exécute, de la même façon à chaque fois |
| **Faire appel à un modèle** | Vous fixez les fournisseurs autorisés et le budget | Il envoie ses demandes à la passerelle | OmniRoute les répartit entre les fournisseurs |
| **Recevoir un bilan chaque matin** | Vous donnez l'instruction et vous lisez le bilan | Hermes Agent prépare le bilan et vous l'envoie | Son planificateur le réveille à l'heure dite |
| **Mener un gros travail à plusieurs agents** | Vous écrivez les tickets et vous relisez avant livraison | Chaque agent traite son ticket | Paperclip ou Multica range les tickets, réveille les agents et compte les dépenses |
| **Sauvegarder** | Vous vérifiez que la sauvegarde existe et qu'elle se restaure | Il n'y a pas accès | Un service de sauvegarde fait la copie, hors de portée de l'agent |
| **Répondre du résultat** | Vous | — | — |

En pratique : le **service** applique ses règles, de la même façon à chaque fois. L'**agent** interprète et agit ; il peut se tromper. **Vous** décidez, et vous répondez du résultat. Ce qui doit tenir à coup sûr (un droit d'accès, un budget, une sauvegarde) se règle donc dans un service, pas dans une instruction donnée à l'agent.

!!! example "Exemple concret : une demande suivie sur la carte"
    Depuis votre téléphone, vous écrivez à votre agent proactif : « Chaque lundi à 8 h, envoie-moi l'état du serveur. »

    1. Hermes Agent, sur le serveur, crée une **tâche planifiée** (une action lancée automatiquement à heure fixe).
    2. Le lundi, son planificateur le réveille. Il relit la **mémoire commune**, où vos préférences sont notées.
    3. Pour réfléchir, il fait appel à un modèle, en passant par la **passerelle de modèles**.
    4. Pour connaître l'état des services, il interroge la plateforme d'installation, avec un droit de **lecture seule**. La clé qui ouvre cet accès est rangée dans le **coffre-fort de secrets**, pas dans ses fichiers.
    5. Il vous envoie le bilan par messagerie. Il n'a rien modifié : c'est le cran 1.
    6. Le bilan signale une mise à jour en attente. Vous ouvrez votre ordinateur, relié au serveur par le **réseau privé**, et vous demandez à un agent à la demande de la préparer. Il vous montre ce qu'il va faire, vous validez : c'est le cran 2.

## Sur un serveur, trois règles de sécurité avant les autres

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Trois règles avant de laisser un agent IA toucher à votre serveur. »
- « Moindre privilège, coffre-fort de secrets, sauvegardes hors de portée : le trio du serveur. »
Message clé : sur un serveur, trois règles comptent avant les autres : des droits limités à la tâche, des secrets dans le coffre-fort de secrets, et des sauvegardes que l'agent ne peut pas toucher.
-->

1. **Le moindre privilège.** Chaque agent ne reçoit que les droits nécessaires à sa tâche : la lecture seule pour surveiller, un seul service pour l'administrer, pas les droits d'administrateur de tout le serveur.
2. **Les secrets dans le coffre-fort de secrets.** Ni dans la conversation, ni dans la mémoire commune, ni dans un fichier d'instructions.
3. **Des sauvegardes hors de portée de l'agent.** Une sauvegarde qu'un agent peut modifier ou supprimer ne protège pas de ses erreurs.

Ces règles, et toutes les autres (injection de prompt, feu tricolore, coûts), sont expliquées dans [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## Ce que les travaux pratiques mettront en place

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « La carte montre la destination. Voici le chemin, en six étapes. »
- « Les deux premières étapes tiennent sur un seul ordinateur. Vous pouvez vous arrêter là. »
Message clé : les travaux pratiques, à venir, construiront l'atelier dans l'ordre de la carte, du poste de travail aux tâches confiées aux agents ; les deux premières étapes se font sans serveur.
-->

Les travaux pratiques, à venir, construiront cet atelier pièce par pièce, en suivant la carte :

1. **Préparer le poste de travail** et ses harness, réglés sur le cran 2 : il prépare, vous validez.
2. **Mettre en place la mémoire commune et les skills** : un fichier d'instructions, un dossier de notes et des skills, réunis dans un dépôt privé.
3. **Louer un serveur et le sécuriser** : accès privé, mises à jour, sauvegarde hors de portée des agents.
4. **Y installer les services**, un par un : plateforme d'installation, coffre-fort de secrets, automatisation à règles fixes, passerelle de modèles, agent proactif, équipe d'agents.
5. **Relier les agents aux services**, avec des droits limités à chaque tâche.
6. **Leur confier des tâches**, en choisissant pour chacune le bon cran d'autonomie.

Les deux premières étapes se font sur un seul ordinateur, sans serveur. Vous pouvez vous arrêter là. Le serveur et ses services ne deviennent utiles que le jour où vous voulez un agent qui travaille en permanence, ou une équipe d'agents.

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « L'atelier d'agents IA en une fiche. »
- « Six parties, trois notions, trois règles : la fiche à garder. »
Message clé : un poste de travail, une mémoire commune, un serveur et ses services, un accès privé ; vous décidez, l'agent interprète, le service applique.
-->

| À retenir | |
|---|---|
| L'atelier | Un exemple d'installation complète, pas un modèle à copier ; un seul harness suffit pour débuter |
| Le poste de travail | Un ou plusieurs harness, chacun branché sur un modèle : des agents à la demande |
| La mémoire commune | Un dépôt privé sur GitHub : fichier d'instructions, dossier de notes, skills ; aucun secret |
| Le serveur loué | Allumé en permanence ; il fait tourner les harness et les services, pas les modèles |
| Conteneur | Une boîte qui contient une application et ce qu'il lui faut pour fonctionner |
| Réseau privé | Un couloir fermé entre vos appareils : l'administration du serveur ne répond qu'à eux |
| Passerelle de modèles | Un point d'entrée unique vers plusieurs fournisseurs de modèles |
| Qui fait quoi | Vous décidez, l'agent interprète, le service applique ses règles |
| Trois règles sur un serveur | Moindre privilège, secrets dans le coffre-fort de secrets, sauvegardes hors de portée de l'agent |
| Les travaux pratiques | Six étapes dans l'ordre de la carte ; les deux premières se font sans serveur |

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Vous débutez, avec un seul ordinateur portable. Quelles parties de la carte vous concernent dès maintenant, et lesquelles peuvent attendre ?
2. Vous voulez recevoir chaque matin un résumé de votre agenda, même quand votre ordinateur est éteint. Quelles parties de la carte faut-il, et quels droits donnez-vous à l'agent ?
3. Un ami vous conseille de laisser la page d'administration de votre serveur accessible depuis tout Internet, « avec un bon mot de passe ». Que proposez-vous à la place, et pourquoi ?
4. Repérez l'erreur. Une personne explique : « J'ai mis mes clés API dans le fichier `AGENTS.md` de mon dépôt privé. Comme ça, tous mes agents les trouvent, sur tous mes appareils. »
5. Chaque fois qu'un fichier arrive dans un dossier, vous voulez qu'il soit copié dans un autre dossier, toujours de la même façon. Quel service de la carte choisissez-vous, et que font respectivement vous, l'agent et le service ?

??? success "Corrigé"
    1. Dès maintenant : le **poste de travail**, avec un seul harness, et les règles de sécurité de base (cran 2, travail sur une copie). Un fichier d'instructions vient vite ensuite. Peuvent attendre : la mémoire synchronisée entre appareils (vous n'en avez qu'un), le serveur, ses services et le réseau privé. Ils ne deviennent utiles que le jour où vous voulez un agent qui travaille en permanence ou une équipe d'agents.
    2. Il faut une machine allumée en permanence : le **serveur loué**, sur lequel tourne un **agent proactif**. Celui-ci a besoin d'un modèle (appelé directement, ou par la passerelle de modèles) et d'un moyen de vous écrire (une messagerie). Côté droits, la **lecture seule** de l'agenda suffit : ni modification, ni suppression, ni accès au reste du compte. Autre solution, sans serveur : un agent proactif clés en main, qui tourne dans le cloud de son fabricant.
    3. Un **réseau privé** entre vos appareils et le serveur : la page d'administration ne répond alors qu'à votre ordinateur et à votre téléphone. Une page ouverte à tout Internet peut être essayée par n'importe qui, y compris par des programmes automatiques qui testent des mots de passe à longueur de journée. Le bon mot de passe reste nécessaire : le réseau privé s'y ajoute, il ne le remplace pas.
    4. Un secret ne va **ni dans un fichier d'instructions ni dans la mémoire commune**, même dans un dépôt privé : le fichier est copié sur chaque appareil, lu par chaque agent et envoyé au modèle à chaque séance de travail, et l'historique du dépôt garde la clé même après sa suppression. La bonne place est le **coffre-fort de secrets**. Les clés déjà écrites dans le fichier sont à considérer comme compromises : on les remplace chez chaque fournisseur.
    5. La règle peut s'écrire à l'avance et ne demande aucune interprétation : c'est une **automatisation à règles fixes**, donc n8n sur la carte. **Vous** écrivez ou validez la règle. **L'agent** peut vous aider à la rédiger, mais il n'intervient pas à chaque fichier. **Le service** l'exécute, de la même façon à chaque fois, pour un coût très faible.

## Ressources

- [Coolify](https://coolify.io) — Site officiel de la plateforme d'installation d'applications
- [OpenBao](https://openbao.org/) — Site officiel du coffre-fort de secrets
- [n8n](https://n8n.io) — Site officiel du logiciel d'automatisation ; sa licence est expliquée dans [sa documentation](https://docs.n8n.io/sustainable-use-license/) (en anglais)
- [OmniRoute — GitHub](https://github.com/cheaper-inference/OmniRoute) — Dépôt et mode d'emploi de la passerelle de modèles (en anglais)
- [Tailscale](https://tailscale.com) — Site officiel ; la page [Open source](https://tailscale.com/opensource) précise ce qui est open source et ce qui ne l'est pas (en anglais)
- [Hermes Agent — documentation](https://hermesagent.com/docs) — Documentation officielle de Nous Research
- [Paperclip — documentation](https://docs.paperclip.ing/) — Documentation officielle de Paperclip
- [Multica — GitHub](https://github.com/multica-ai/multica) — Code public et documentation de Multica
- [Skillshare — documentation](https://skillshare.runkids.cc/docs/) — Répartir ses skills entre plusieurs harness et plusieurs appareils
- [Parcours Docker](../docker/index.md) — Sur le wiki, pour un public plus technique : les conteneurs en cours et en travaux pratiques

Partie précédente : [Sécurité et limites des agents IA](securite-limites-agents-ia.md) · Partie suivante : [Repères du moment](reperes-prix-disponibilites.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
