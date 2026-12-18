---
title: "Les agents proactifs : Hermes, Claude Duet, ChatGPT Dots"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - agent-proactif
  - hermes
  - claude-duet
  - chatgpt-dots
  - openclaw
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

# Les agents proactifs : Hermes, Claude Duet, ChatGPT Dots

!!! abstract "Résumé"
    Un chatbot ou un agent à la demande attend que vous lui écriviez. Un **agent proactif** est lancé par une horloge ou par un événement : il regarde ce que vous lui avez confié et **vient vers vous** avec un briefing, un brouillon ou une alerte. Cette page explique la différence entre réactif et proactif, puis **ce qui rend un agent proactif** : un déclencheur, une instruction, des outils, un moyen de vous écrire et une mémoire. Elle présente ensuite **Hermes Agent** et **OpenClaw** (open source, à héberger soi-même), **Claude Duet** (Anthropic) et **ChatGPT Dots** (OpenAI), avec un tableau comparatif et les précautions à prendre.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 20 min de lecture |
| Module | Module 2, « Les agents », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-17 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Louer un petit VPS, s'y connecter en SSH et y installer Hermes Agent
- Créer un bot Telegram avec BotFather et le relier à Hermes
- Relier Hermes à WhatsApp
- Programmer un briefing quotidien à 7 h avec le planificateur de Hermes
- Envoyer un message vocal à Hermes et recevoir une réponse vocale
- Activer un premier Dot dans ChatGPT (briefing agenda + boîte mail)
- Installer OpenClaw et comparer avec Hermes
-->

---

## Réactif ou proactif : la différence

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre IA attend que vous lui parliez. Celle-ci vous écrit la première. »
- « Et si votre assistant IA vous envoyait un message à 7 h avec votre journée prête ? »
- « Réactif, proactif : le mot qui va changer votre façon d'utiliser l'IA. »
Message clé : une IA réactive attend votre demande ; un agent proactif est lancé par une heure ou un événement et vient vers vous avec une information ou une proposition.
-->

Un [chatbot](chatbots-ia-chatgpt-claude-gemini.md) et un [agent à la demande](agents-ia-harness-claude-code-codex-antigravity.md) sont **réactifs** : ils ne font rien tant que vous ne leur demandez rien.

Un **agent proactif** fonctionne autrement :

- il est **lancé sans vous** : une horloge ou un événement le met au travail, même quand vous ne lui écrivez pas ;
- il **regarde** ce que vous lui avez confié : vos mails, votre agenda, un site web, un serveur (un ordinateur allumé en permanence) ;
- il **vient vers vous** : il vous envoie un briefing (un résumé de ce qui vous attend), prépare un brouillon, vous signale un problème ;
- il peut être réglé pour **demander votre accord** avant les actions importantes, et il doit l'être.

[![Schéma d'une journée type de 7 h à 18 h : en haut, l'IA réactive (chatbot, agent à la demande) attend, répond à une question à 10 h et fait une tâche à 15 h ; en bas, l'agent proactif envoie le briefing du jour à 7 h, prépare des brouillons de mails à 9 h, demande à 12 h s'il faut confirmer un rendez-vous, relance un client à 16 h après votre accord, envoie le bilan de la journée à 18 h, et travaille la nuit sur la veille, les sauvegardes et les rapports planifiés](images/agents-ia-autonomes-proactifs-hermes-duet-dots/schema-reactif-vs-proactif-journee.svg){ loading=lazy }](images/agents-ia-autonomes-proactifs-hermes-duet-dots/schema-reactif-vs-proactif-journee.svg "Ouvrir le schéma en grand")
/// caption
L'agent proactif vient vers vous sans attendre votre message.
///

!!! info "Analogie"
    L'IA réactive, c'est un **conseiller que vous appelez** quand vous avez une question. L'agent proactif, c'est un **assistant personnel** qui arrive le matin, a déjà trié le courrier et vous dit : « Trois choses demandent votre décision aujourd'hui. »

## Ce qui rend un agent proactif

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un agent proactif, ce n'est pas magique : c'est un réveil et une instruction. »
- « 5 éléments pour qu'une IA travaille sans que vous lui écriviez. »
- « Non, votre agent ne "décide" pas de se réveiller. Voici ce qui se passe vraiment. »
Message clé : un agent proactif est un agent ordinaire (modèle + harness) auquel on ajoute un déclencheur, une instruction, des outils, un moyen de vous écrire et une mémoire ; ce n'est pas le modèle qui décide de se réveiller.
-->

Un agent proactif n'est pas une IA d'une autre nature. C'est **le même agent** que dans la page précédente : un **modèle** qui décide, et un **harness** (le programme qui exécute ce que le modèle décide). Hermes, par exemple, est un harness : branché sur un modèle, il forme un agent.

Ce qui change, c'est ce qu'on ajoute autour. Cinq éléments suffisent.

[![Schéma : au centre, le même agent que dans la page précédente, un modèle qui décide et un harness qui exécute avec ses outils. Autour de lui, ce qui le rend proactif : une horloge (déclencheur à heure fixe, « tous les jours à 7 h ») et une sonnette (déclencheur par événement, « un nouveau mail arrive ») qui le lancent ; une feuille « instruction » qui dit quoi faire à chaque réveil ; une messagerie, pour vous écrire le résultat ; un carnet, sa mémoire, où il note ce qu'il a fait et qu'il relit au réveil suivant. En bas : ce n'est pas le modèle qui décide de se réveiller.](images/agents-ia-autonomes-proactifs-hermes-duet-dots/schema-ce-qui-rend-proactif.svg){ loading=lazy }](images/agents-ia-autonomes-proactifs-hermes-duet-dots/schema-ce-qui-rend-proactif.svg "Ouvrir le schéma en grand")
/// caption
Le même agent, avec un déclencheur, une instruction, une messagerie et une mémoire.
///

### Un déclencheur

Le modèle ne « décide » pas de se réveiller. Quelque chose d'extérieur lance l'agent. Il existe deux sortes de déclencheurs :

- **l'heure** : *« tous les jours de semaine à 7 h »*, *« chaque vendredi à 17 h »*, *« toutes les heures »*. On parle de **tâche planifiée** : une action lancée automatiquement à une heure ou à une fréquence donnée ;
- **un événement** : *« quand un nouveau mail arrive »*, *« quand une facture passe en retard »*, *« quand le site ne répond plus »*. L'événement est souvent signalé par un **webhook**, un signal qu'un service envoie à un autre quand quelque chose se produit.

!!! info "Analogie"
    La tâche planifiée, c'est le **réveil** qui sonne tous les matins à la même heure. Le webhook, c'est la **sonnette** de la porte d'entrée : elle sonne quand quelqu'un arrive, à n'importe quel moment.

Beaucoup d'agents ne sont pas prévenus à la seconde : ils vont voir à intervalles réguliers s'il y a du nouveau. Un agent proactif peut donc découvrir une urgence avec du retard. Il ne remplace pas une alarme.

### Une instruction

À chaque réveil, le harness transmet au modèle une **instruction** écrite en français, comme un message que vous lui enverriez : *« Lis mes mails non lus depuis hier, ignore les lettres d'information, résume les importants en une ligne chacun, ajoute mon agenda du jour et la météo à Lyon, puis envoie-moi le tout sur Telegram. »*

Plus l'instruction est précise, meilleur est le résultat. Une instruction qui sert souvent peut être rangée dans une **skill**, une fiche de savoir-faire réutilisable (voir [Les skills des agents IA](skills-agents-ia.md)).

### Des outils

Un **outil** est une action que le harness offre au modèle : lire vos mails, lire votre agenda, chercher sur le web, écrire un fichier. Pour disposer de ces outils, l'agent doit être **connecté** à vos applications : c'est le sujet de [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md). Sans connexion, pas de proactivité : l'agent ne peut pas deviner ce qu'il y a dans votre boîte mail.

### Un moyen de vous écrire

Le résultat doit arriver jusqu'à vous : un message sur une messagerie (Telegram, WhatsApp…), une notification de son application, ou un mail. Sans cela, le travail serait fait, mais vous n'en sauriez rien.

### Une mémoire

L'agent dispose de **fichiers de notes** : il y écrit ce qu'il a fait et ce que vous lui avez appris, et il les relit au réveil suivant. C'est ce qui lui évite de relancer deux fois le même client. Le modèle, lui, n'apprend pas : chaque réveil ouvre une **session** neuve, c'est-à-dire une conversation qui repart de zéro. Tout ce que l'agent « retient » se trouve dans ces notes (voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md)).

### Un réveil, pas à pas

Voici ce qui se passe pour un briefing programmé à 7 h :

1. À 7 h, le **déclencheur** lance le harness.
2. Le harness envoie au modèle l'**instruction**, avec les notes de sa **mémoire**.
3. Le modèle déroule la boucle habituelle : **réfléchir, agir, observer, recommencer**. Il agit avec ses **outils** : lire les mails, lire l'agenda.
4. Le harness vous **envoie** le résultat sur votre messagerie.
5. L'agent **note** ce qu'il a fait. Puis il s'arrête, jusqu'au prochain déclencheur.

« Toujours actif » veut donc dire : prêt à être réveillé à tout moment. Entre deux réveils, le modèle ne travaille pas.

## Autonome ne veut pas dire incontrôlable

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un agent autonome peut-il envoyer un mail à votre patron sans vous demander ? »
- « Demander votre accord : un réglage, pas une garantie. »
- « La règle qui rend les agents proactifs utilisables. »
Message clé : « autonome » décrit un degré, que vous réglez ; demander votre accord avant d'envoyer, de payer ou de supprimer est un réglage à vérifier, et une tâche planifiée peut s'exécuter sans vous le redemander.
-->

**Autonome** décrit un **degré**, pas une famille d'IA : c'est la distance que l'agent parcourt **sans vous demander à chaque étape**. Ce degré se règle, selon l'échelle d'autonomie présentée dans [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md). Pour débuter, le bon cran est le deuxième : **il prépare, vous validez**.

Avec un agent proactif, vous gardez quatre leviers :

- vous décidez **à quoi il a accès** : quelle boîte mail, quel agenda, quels dossiers ;
- demander votre accord avant d'envoyer, de payer ou de supprimer est **un réglage** : vérifiez qu'il est en place, ne le supposez pas ;
- vous pouvez consulter **ce qu'il a fait** (son historique) et revenir sur ses réglages ;
- vous pouvez **l'arrêter** : mettre en pause ou supprimer une tâche planifiée, lui retirer un accès. Regardez ensuite dans son historique ce qu'il avait déjà fait.

!!! example "Exemple concret"
    L'agent **prépare** le mail de relance et vous l'envoie pour validation. Vous répondez « OK » et c'est lui qui l'envoie. Le travail est fait, mais la décision reste la vôtre.

!!! warning "Deux points à connaître avant d'activer un agent proactif"
    - **Tâches planifiées et règles permanentes.** Une tâche planifiée, ou une règle permanente que vous lui avez donnée (« ceci, tu peux le faire sans me demander »), peut s'exécuter sans nouvelle demande de confirmation. Écrivez dans l'instruction ce qui doit attendre votre accord, et relisez vos tâches et vos règles de temps en temps.
    - **Identifiants.** Les agents clés en main présentés plus bas peuvent se connecter à un site sans que vous écriviez le mot de passe dans la conversation : un Dot utilise, après votre accord, des identifiants enregistrés dans un gestionnaire de mots de passe (un logiciel qui range vos mots de passe) ; Claude Duet vous fait saisir le mot de passe dans un formulaire à part. Ces dispositifs sont conçus pour tenir le mot de passe hors de la vue du modèle ; ce n'est pas une garantie sur tous les sites. Avec un agent que vous installez vous-même, ne comptez pas sur cette protection. Dans tous les cas, regardez de quel site il s'agit avant d'accepter, et n'écrivez pas de mot de passe dans la conversation.

## Ce qu'un agent proactif fait pour vous

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 6 choses qu'un agent IA peut faire pendant que vous dormez. »
- « Le premier message que je reçois le matin vient de mon agent IA. »
- « Votre journée, déjà préparée avant le café. »
Message clé : un agent proactif prépare votre journée, rédige des brouillons, surveille, relance et fait des bilans, sans que vous ayez à le lui redemander chaque jour.
-->

Quelques exemples typiques :

- **Le briefing du matin** : vos rendez-vous du jour, les mails importants, la météo, les tâches en retard.
- **Les brouillons de mails** : il prépare les réponses aux messages reçus, il vous reste à les relire.
- **Les rappels** : « Votre devis pour M. Durand expire vendredi, voulez-vous le relancer ? »
- **La veille** : il surveille un sujet, un concurrent ou un tarif et vous prévient quand quelque chose change.
- **La surveillance technique** : il vérifie qu'un site web répond, qu'une sauvegarde a bien eu lieu.
- **Les bilans** : un résumé de la journée ou de la semaine.

Ces usages sont détaillés, avec de nombreux exemples, dans [Les actions proactives des agents IA](actions-proactives-agents-ia.md).

## Lui parler où vous êtes : messageries et voix

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « J'envoie un vocal WhatsApp à mon agent IA. Il s'occupe du reste. »
- « Votre agent IA a un numéro Telegram. »
- « Plus besoin d'ouvrir une application : il est dans votre messagerie. »
Message clé : les agents proactifs se contactent là où vous êtes déjà, par messagerie (Telegram, WhatsApp…), par message vocal ou par le mode vocal de leur application.
-->

Un agent proactif vous rejoint là où vous êtes déjà.

- **Hermes** et **OpenClaw** comprennent une **passerelle de messagerie** : la partie du logiciel qui les relie à Telegram, WhatsApp, Discord, Slack, Signal ou au mail. Vous leur écrivez comme à un contact. Vérifiez qu'elle n'accepte que vos propres messages : c'est un réglage.
- Vous pouvez leur envoyer des **messages vocaux** : l'agent les transcrit en texte, agit, et peut vous répondre à voix haute.
- **Claude Duet** et les **ChatGPT Dots** vous écrivent dans leur application. Avec un Dot, vous pouvez aussi échanger à voix haute.

Tout cela est détaillé dans [Parler à son agent IA](parler-a-son-agent-ia-vocal-telephone.md).

## Hermes Agent : open source, à héberger soi-même

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un agent IA personnel, gratuit, qui tourne sur VOTRE serveur. »
- « Hermes : l'assistant IA qui ne dépend d'aucun géant de la tech. »
- « Il vit sur un petit serveur loué, il vous parle sur Telegram. »
Message clé : Hermes Agent est un harness open source de Nous Research, que vous installez vous-même sur votre ordinateur ou un serveur et que vous branchez sur le modèle de votre choix pour former un agent proactif.
-->

| Caractéristique | Détail |
|---|---|
| **Créateur** | Nous Research (laboratoire de recherche en IA) |
| **Type** | Logiciel **open source** (licence MIT) |
| **Où il tourne** | Chez vous : votre ordinateur, ou un **serveur loué (VPS)** allumé en permanence |
| **Modèle** | Au choix : un fournisseur en ligne (OpenAI, Anthropic, ou un intermédiaire comme OpenRouter) ou un modèle installé sur votre machine |
| **Messageries** | Telegram, WhatsApp, Discord, Slack, Signal, Matrix, mail, SMS… |
| **Ce que vous payez** | Le logiciel est gratuit ; restent le serveur, si vous en louez un, et l'usage du modèle |

**Hermes Agent** n'appartient à aucune des grandes entreprises de l'IA. C'est un logiciel **open source** : son code est public, et sa licence (la licence MIT) autorise chacun à l'utiliser et à le modifier gratuitement. Vous pouvez l'**auto-héberger**, c'est-à-dire l'installer sur une machine que vous contrôlez.

On y retrouve les cinq éléments de la section précédente :

- un **planificateur** intégré : vous décrivez une tâche en langage courant, et il l'exécute à l'heure dite. Ses auteurs citent en exemple les rapports quotidiens, les sauvegardes nocturnes et les audits hebdomadaires ; la documentation propose aussi un tutoriel pour recevoir un briefing chaque matin ;
- une **passerelle de messagerie**, pour vous écrire et recevoir vos messages, y compris vocaux ;
- une **mémoire** : il note dans ses fichiers de mémoire ce que vous lui apprenez et le relit ensuite (le modèle, lui, n'apprend pas) ;
- des **skills**, des fiches de savoir-faire réutilisables (voir [Les skills des agents IA](skills-agents-ia.md)) ;
- des **outils** pour agir : lire et écrire des fichiers, chercher sur le web, lancer une commande (un ordre écrit donné à l'ordinateur), utiliser les services que vous lui connectez.

!!! tip "Pourquoi l'auto-héberger ?"
    - **Vos données restent sur une machine que vous gérez**, à trois réserves près : ce qui est envoyé au modèle si vous utilisez un modèle en ligne, ce qui passe par la messagerie quand l'agent vous écrit, et, pour un serveur loué, le fait que la machine se trouve chez un hébergeur.
    - **Vous choisissez le modèle** et pouvez en changer.
    - **Aucun abonnement n'est imposé** par le logiciel.

    En contrepartie, c'est vous qui l'installez, le mettez à jour et le sécurisez. Le cloud, le serveur loué et l'auto-hébergement sont expliqués dans [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md).

## OpenClaw : l'autre agent open source

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Hermes ou OpenClaw : lequel installer ? »
- « Un agent IA personnel géré par une fondation, pas par une entreprise. »
- « Même Microsoft a construit son agent sur ce projet open source. »
Message clé : OpenClaw est un agent personnel open source géré par une fondation indépendante ; c'est l'alternative la plus connue à Hermes, sur le même principe.
-->

**OpenClaw** est un agent personnel **open source** (licence MIT), comme Hermes. Il est géré par l'**OpenClaw Foundation**, une fondation à but non lucratif, et non par une entreprise.

Le principe est le même : il s'installe sur votre ordinateur ou sur un serveur, se relie à vos messageries et fonctionne avec le modèle de votre choix. Des entreprises construisent aussi leurs propres agents à partir d'OpenClaw.

## Claude Duet : l'agent proactif d'Anthropic

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « L'agent d'Anthropic qui vous écrit avant que vous lui parliez. »
- « Claude Duet : l'agent qui fait le travail au lieu de vous dire quoi faire. »
- « L'agent IA qui a son propre ordinateur dans le cloud. »
Message clé : Claude Duet est l'agent proactif clés en main d'Anthropic ; il consulte les applications que vous lui connectez, travaille sur son propre ordinateur dans le cloud et a sa propre application.
-->

| Caractéristique | Détail |
|---|---|
| **Entreprise** | Anthropic |
| **Type** | Service propriétaire (son code n'est pas public) et **clés en main** : il n'y a rien à installer |
| **Où il tourne** | Dans le cloud d'Anthropic, c'est-à-dire sur les ordinateurs de l'entreprise, accessibles par Internet. Il y dispose de **son propre ordinateur virtuel** (un ordinateur simulé, réservé à votre agent) |
| **Modèle** | Claude |
| **Application** | **Sa propre application**, distincte de l'application Claude : téléphone, Mac, web |
| **Ce que vous payez** | Un abonnement |

**Claude Duet** est présenté par Anthropic comme un agent proactif **pour le travail**. Il consulte à intervalles réguliers les applications que vous lui connectez (mail, agenda, documents) et **prend des tâches en charge sans attendre qu'on le lui demande**. Il s'appuie sur votre compte Claude : il y retrouve la mémoire, les skills et les connexions déjà en place.

Sa particularité : il dispose de son **propre ordinateur dans le cloud**. Plutôt que de vous envoyer une liste d'étapes à faire, il réalise lui-même une bonne partie du travail, puis vous le rend pour relecture. Il peut aussi confier une tâche technique à [Claude Code](agents-ia-harness-claude-code-codex-antigravity.md).

Il est conçu pour vous montrer ce qu'il compte faire et attendre votre accord avant une action importante, comme l'envoi d'un mail ou un paiement. Ce n'est pas systématique : une tâche que vous avez planifiée, ou une règle permanente que vous lui avez donnée, peut s'exécuter sans qu'il vous repose la question.

## ChatGPT Dots : les agents proactifs d'OpenAI

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Les Dots de ChatGPT : voici ce qu'ils font pendant que vous faites autre chose. »
- « Un ChatGPT qui travaille pour vous en arrière-plan. »
- « Un Dot, une mission : le principe des agents proactifs d'OpenAI. »
Message clé : les Dots sont les agents proactifs clés en main d'OpenAI ; ils vivent dans l'application ChatGPT, chacun avec sa mission, et restent en service en arrière-plan.
-->

| Caractéristique | Détail |
|---|---|
| **Entreprise** | OpenAI |
| **Type** | Fonction de ChatGPT, propriétaire, clés en main |
| **Où il tourne** | Dans le cloud d'OpenAI |
| **Modèle** | GPT |
| **Application** | Dans l'application ChatGPT |
| **Ce que vous payez** | Un abonnement |

Les **Dots** sont des agents qui restent **en service en arrière-plan** sur les tâches que vous leur avez confiées. Chaque Dot a sa mission et sa mémoire. OpenAI donne ce type d'exemple : demander à son Dot de consulter chaque matin de semaine l'agenda et les messages récents, puis de résumer ce qui a changé et ce qui attend une décision.

C'est vous qui écrivez, dans les instructions du Dot, ce qu'il peut faire seul et quand il doit vous consulter. Certaines étapes vous sont rendues, comme changer un mot de passe.

!!! tip "Logiciels similaires"
    - **Hermes Agent** et **OpenClaw** sont les deux références open source.
    - **Google** (l'agent de l'application Gemini) et **Meta** (Muse) proposent eux aussi des agents proactifs clés en main.
    - **Vibe (ex-Le Chat)**, de Mistral AI, a un mode « Work » qui enchaîne des tâches en plusieurs étapes dans vos applications (mails, agenda, documents) et sait les lancer à heure fixe.
    - **Microsoft** propose aux entreprises clientes de Microsoft 365 un agent personnel construit sur OpenClaw, annoncé sous le nom de Scout.
    - Une tâche qui se déroule de la même façon à chaque fois n'a pas besoin d'un agent : une automatisation à règles fixes suffit. La différence est expliquée dans [Les actions proactives des agents IA](actions-proactives-agents-ia.md).

## Clés en main ou à héberger soi-même : le comparatif

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Payer un abonnement ou héberger son agent soi-même ? »
- « Hermes, OpenClaw, Duet, Dots : le comparatif en un tableau. »
- « Lequel est open source ? Lequel s'installe sans rien configurer ? »
Message clé : Claude Duet et ChatGPT Dots sont clés en main, dans le cloud de leur entreprise ; Hermes et OpenClaw s'installent chez vous, avec plus de contrôle mais plus de travail.
-->

| | Hermes Agent | OpenClaw | Agents clés en main (Claude Duet, ChatGPT Dots) |
|---|---|---|---|
| **Code** | Open source (licence MIT) | Open source (licence MIT) | Propriétaire : le code n'est pas public |
| **Où il tourne** | Sur votre ordinateur ou votre serveur | Sur votre ordinateur ou votre serveur | Dans le cloud de l'entreprise |
| **Modèle** | Au choix | Au choix | Celui de l'entreprise : Claude pour Duet, GPT pour les Dots |
| **Comment vous lui parlez** | Par vos messageries (Telegram, WhatsApp…) | Par vos messageries (Telegram, WhatsApp…) | Duet : dans sa propre application ; Dots : dans l'application ChatGPT |
| **Qui installe, met à jour et sécurise** | Vous | Vous | L'entreprise |
| **Ce que vous payez** | Logiciel gratuit ; le serveur et l'usage du modèle | Logiciel gratuit ; le serveur et l'usage du modèle | Un abonnement |

**En pratique.** Vous débutez et vous ne voulez rien installer : un agent clés en main fonctionne tout de suite, mais vos données sont traitées chez le fournisseur et vous dépendez de ses choix. Vous voulez choisir le modèle, garder la main sur vos données et sur la configuration, et vous acceptez d'entretenir une machine allumée en permanence : Hermes ou OpenClaw. Les deux reposent sur le même principe ; ce cours prend Hermes comme exemple.

La différence entre « dans le cloud » et « chez vous » est illustrée dans [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md). Les offres, les prix et les pays de disponibilité changent souvent : voir [Repères du moment](reperes-prix-disponibilites.md).

## Ses limites et ses risques

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Donner ses mails à une IA : bonne ou mauvaise idée ? »
- « Le vrai risque des agents proactifs, ce n'est pas celui que vous croyez. »
- « 3 règles avant d'activer un agent qui lit votre boîte mail. »
Message clé : un agent proactif a accès à beaucoup de données personnelles ; limitez ses accès, gardez la validation humaine pour les actions sensibles et relisez ce qu'il fait.
-->

Un agent proactif est utile parce qu'il a **accès à beaucoup de choses** : votre messagerie, votre agenda, vos documents. C'est aussi ce qui le rend sensible.

- **Confidentialité** : il lit des données personnelles et professionnelles. Vérifiez où elles sont traitées. Au travail, demandez d'abord ce qui est autorisé.
- **Erreurs** : il peut mal interpréter un mail, oublier une information dans un résumé ou se tromper de destinataire. D'où l'importance de valider les envois.
- **Manipulation** : un mail piégé peut contenir des instructions cachées, écrites pour que l'agent les suive à la place des vôtres. On parle d'**injection de prompt**.
- **Coûts** : chaque réveil fait travailler le modèle. Un agent qui se réveille souvent, jour et nuit, consomme beaucoup. Surveillez votre consommation, surtout si vous payez le modèle à l'usage (voir [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md)).

!!! danger "Trois règles de base"
    1. Ne lui donnez accès **qu'à ce dont il a besoin**.
    2. Gardez la **validation humaine** pour ce qui envoie, paie ou supprime, et vérifiez que ce réglage est bien en place.
    3. **Relisez régulièrement** ce qu'il a fait.

Ces sujets sont développés dans [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « L'agent proactif résumé en une fiche. »
- « Ce qu'il faut retenir avant d'adopter un agent qui travaille sans vous. »
Message clé : un agent proactif est lancé par un déclencheur, suit une instruction, agit avec ses outils, vous écrit et note ce qu'il a fait ; demander votre accord est un réglage à vérifier.
-->

| Notion | À retenir |
|---|---|
| Réactif | Ne fait rien tant que vous ne demandez rien (chatbot, agent à la demande) |
| Proactif | Lancé par une heure ou un événement, il vient vers vous |
| Ce qui le rend proactif | Un déclencheur, une instruction, des outils, un moyen de vous écrire, une mémoire |
| Autonome | Un degré, pas une famille : jusqu'où il avance sans vous demander |
| Votre accord | Un réglage, à vérifier ; une tâche planifiée peut s'exécuter sans vous le redemander |
| Mémoire | Il note dans des fichiers et relit ; le modèle n'apprend pas |
| Hermes Agent, OpenClaw | Open source, à héberger soi-même, modèle au choix, messageries |
| Claude Duet, ChatGPT Dots | Clés en main, dans le cloud de leur entreprise, sur abonnement |
| Trois règles | Accès minimum, validation humaine, relecture régulière |

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Quelle est la différence entre une IA réactive et un agent proactif ?
2. Un collègue affirme : « Mon agent proactif est si intelligent qu'il décide tout seul de se réveiller à 7 h pour m'écrire. » Qu'est-ce qui est inexact dans cette phrase ?
3. Citez les cinq éléments qui rendent un agent proactif.
4. D'une semaine à l'autre, votre agent tient compte du fait que vous préférez les rendez-vous le matin. Le modèle a-t-il appris cette préférence ? Expliquez.
5. Vous voulez recevoir un briefing chaque matin. Vous n'avez jamais installé de logiciel sur un serveur et vous ne souhaitez pas vous en occuper. Quelle sorte d'agent proactif choisissez-vous, et à quoi renoncez-vous ?
6. Lundi matin, votre agent vous écrit : « J'ai relancé les trois clients en retard. » Vous pensiez qu'il vous demanderait votre accord avant chaque envoi. Que vérifiez-vous, et que changez-vous ?

??? success "Corrigé"
    1. Une IA **réactive** (chatbot, agent à la demande) ne fait rien tant que vous ne lui demandez rien. Un agent **proactif** est lancé sans vous, par une heure ou un événement : il regarde ce que vous lui avez confié et vient vers vous avec une information, un brouillon ou une alerte.
    2. Le modèle ne décide pas de se réveiller. C'est un **déclencheur** qui lance l'agent : ici une tâche planifiée, réglée sur 7 h. Le harness transmet alors l'instruction au modèle, qui fait le travail, puis l'agent s'arrête jusqu'au prochain déclencheur.
    3. Un **déclencheur** (une heure ou un événement), une **instruction**, des **outils** (grâce aux connexions à vos applications), un **moyen de vous écrire** et une **mémoire**.
    4. Non. Le modèle n'apprend pas : chaque réveil ouvre une session neuve. L'agent a **noté** cette préférence dans ses fichiers de mémoire et il la **relit** à chaque réveil. Si la note est effacée, la préférence disparaît.
    5. Un agent **clés en main** : il n'y a rien à installer ni à mettre à jour. En échange, vous payez un abonnement, vos données sont traitées dans le cloud du fournisseur, et vous ne choisissez ni le modèle ni la façon dont le service évolue. Un agent à héberger soi-même donne ce contrôle, mais demande d'installer, de mettre à jour et de sécuriser une machine.
    6. Vous **vérifiez ce qui est réellement parti** : l'historique de l'agent et le dossier des messages envoyés (à qui, quel texte, la facture était-elle vraiment impayée ?). Puis vous regardez **pourquoi il n'a pas demandé** : une tâche planifiée ou une règle permanente peut s'exécuter sans nouvelle confirmation. Vous réécrivez l'instruction (« prépare les brouillons et attends mon accord ») et vous contrôlez le réglage des validations.

## Ressources

- [Hermes Agent — documentation](https://hermesagent.com/docs) — Documentation officielle de Nous Research : installation, messageries, planificateur, mémoire
- [Hermes Agent — GitHub](https://github.com/NousResearch/hermes-agent) — Code source et présentation du projet
- [OpenClaw](https://openclaw.ai/) — Site officiel du projet
- [Présentation des Dots — OpenAI](https://openai.com/fr-FR/index/introducing-dots/) — Annonce officielle en français
- [Premiers pas avec votre dot — aide d'OpenAI](https://help.openai.com/fr-fr/articles/20001530) — Tâches planifiées, identifiants enregistrés, ce que le Dot peut faire seul
- [Commencer avec Claude Duet — aide d'Anthropic](https://support.claude.com/fr/articles/17631495-commencer-avec-claude-duet) — Fonctionnement, validations et règles permanentes

Partie précédente : [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md) · Partie suivante : [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
