---
title: "Les agents IA autonomes et proactifs : Hermes, Claude Duet, ChatGPT Dots et OpenClaw"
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

# Les agents IA autonomes et proactifs

!!! abstract "Résumé"
    Jusqu'ici, l'IA attendait vos questions. Les **agents proactifs** inversent la relation : ils travaillent en continu, surveillent ce que vous leur avez confié et **viennent vers vous** avec un briefing, un brouillon ou une alerte. Cet article explique la différence entre réactif et proactif, puis présente **Hermes Agent** (open source, à héberger soi-même), **Claude Duet** (Anthropic), **ChatGPT Dots** (OpenAI) et **OpenClaw** (open source), avec un comparatif complet, y compris leur disponibilité en France.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 30 min de lecture |
| Module | Les familles d'IA du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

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

## Réactif ou proactif : la vraie différence

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre IA attend que vous lui parliez. Celle-ci vous écrit la première. »
- « Et si votre assistant IA vous envoyait un message à 7 h avec votre journée prête ? »
- « Réactif, proactif : le mot qui va changer votre façon d'utiliser l'IA. »
Message clé : une IA réactive attend votre demande ; un agent proactif travaille en continu et prend l'initiative de vous proposer des actions.
-->

Un [chatbot](chatbots-ia-chatgpt-claude-gemini.md) et un [agent avec harness](agents-ia-harness-claude-code-codex-antigravity.md) sont **réactifs** : ils ne font rien tant que vous ne leur écrivez pas. Ils sont brillants, mais ils attendent.

Un **agent proactif** fonctionne autrement :

- il est **toujours actif**, même quand vous ne lui parlez pas ;
- il **surveille** ce que vous lui avez confié (vos mails, votre agenda, un site web, un serveur) ;
- il **prend l'initiative** : il vous envoie un briefing, prépare un brouillon, vous signale un problème ;
- il **demande votre accord** avant les actions importantes.

![Schéma d'une journée type de 7 h à 18 h : en haut, l'IA réactive attend, répond à une question à 10 h et fait une tâche à 15 h ; en bas, l'agent proactif envoie le briefing du jour à 7 h, prépare des brouillons de mails à 9 h, demande à 12 h s'il faut confirmer un rendez-vous, relance un client à 16 h après votre accord, envoie le bilan de la journée à 18 h, et travaille la nuit sur la veille, les sauvegardes et les rapports planifiés](images/agents-ia-autonomes-proactifs-hermes-duet-dots/schema-reactif-vs-proactif-journee.svg){ loading=lazy }

/// caption
L'agent proactif vient vers vous au bon moment.
///

!!! info "Analogie"
    L'IA réactive, c'est un **expert que vous appelez** quand vous avez une question. L'agent proactif, c'est un **assistant personnel** qui arrive le matin, a déjà trié le courrier et vous dit : « Trois choses demandent votre décision aujourd'hui. »

## Autonome ne veut pas dire incontrôlable

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un agent autonome peut-il envoyer un mail à votre patron sans vous demander ? »
- « Autonome, mais pas sans laisse. »
- « La règle qui rend les agents proactifs utilisables. »
Message clé : un agent autonome travaille seul sur les tâches courantes mais s'arrête et vous demande avant toute action importante (envoyer, payer, supprimer).
-->

**Autonome** signifie que l'agent peut avancer **sans vous demander à chaque étape**. Cela ne veut pas dire qu'il fait n'importe quoi :

- vous décidez **à quoi il a accès** (quelle boîte mail, quel agenda, quels dossiers) ;
- les bons agents **s'arrêtent avant les actions sensibles** : envoyer un message important, payer, supprimer, saisir un mot de passe ;
- vous pouvez consulter **ce qu'il a fait** et revenir sur ses réglages.

!!! example "En pratique"
    L'agent **prépare** le mail de relance et vous l'envoie pour validation. Vous répondez « OK » et c'est lui qui l'envoie. Le travail est fait, mais la décision reste la vôtre.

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
- **Les brouillons de mails** : il prépare les réponses aux messages reçus, vous n'avez plus qu'à relire.
- **Les rappels intelligents** : « Votre devis pour M. Durand expire vendredi, voulez-vous le relancer ? »
- **La veille** : il surveille un sujet, un concurrent ou un prix et vous prévient quand quelque chose change.
- **La surveillance technique** : il vérifie qu'un site web répond, qu'une sauvegarde a bien eu lieu.
- **Les bilans** : un résumé de la journée ou de la semaine.

Tous ces usages sont détaillés, avec de nombreux exemples, dans [Les actions proactives des agents IA](actions-proactives-agents-ia.md).

## Lui parler où vous êtes : messageries et voix

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « J'envoie un vocal WhatsApp à mon agent IA. Il s'occupe du reste. »
- « Votre agent IA a un numéro Telegram. »
- « Plus besoin d'ouvrir une application : il est dans votre messagerie. »
Message clé : les agents proactifs se contactent là où vous êtes déjà, par messagerie (Telegram, WhatsApp…), par message vocal, voire en conversation vocale en temps réel, comme au téléphone.
-->

Un agent proactif ne vous oblige pas à ouvrir une application : il vous rejoint là où vous êtes déjà.

- **Hermes** et **OpenClaw** se connectent à vos messageries : Telegram, WhatsApp, Discord, Slack, Signal, e-mail… Vous leur écrivez comme à un contact.
- Vous pouvez leur envoyer des **messages vocaux** : l'agent les transcrit, agit, et peut même vous répondre à voix haute.
- Avec **ChatGPT Dots**, vous pouvez aussi parler à un Dot en **conversation vocale en temps réel**, comme si vous l'appeliez au téléphone. Ce n'est pas un vrai appel téléphonique : la conversation se passe dans l'application ChatGPT.

Tout cela est détaillé dans [Parler à son agent IA : vocal et téléphone](parler-a-son-agent-ia-vocal-telephone.md).

## Hermes Agent : l'agent open source à héberger chez soi

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un agent IA personnel, gratuit, qui tourne sur VOTRE serveur. »
- « Hermes : l'assistant IA qui ne dépend d'aucun géant de la tech. »
- « Il vit sur un serveur à 5 €, il vous parle sur Telegram. »
Message clé : Hermes Agent est un agent proactif open source de Nous Research, que vous installez vous-même sur votre ordinateur ou un serveur, avec le modèle de votre choix.
-->

| | |
|---|---|
| **Créateur** | Nous Research (laboratoire de recherche en IA) |
| **Type** | Logiciel **open source** (licence MIT), sorti en février 2026 |
| **Où il tourne** | Chez vous : votre ordinateur, ou un **serveur loué (VPS)** allumé en permanence |
| **Modèle** | Au choix : fournisseurs cloud (OpenRouter, OpenAI, Anthropic, Nous Portal…) ou modèle local |
| **Canaux** | Telegram, WhatsApp, Discord, Slack, Signal, Matrix, e-mail, SMS, terminal… |
| **Prix** | Logiciel gratuit ; vous payez le serveur (quelques euros par mois) et l'usage du modèle |

**Hermes Agent** n'appartient à aucune des grandes entreprises (Anthropic, OpenAI, Google). C'est un logiciel **open source** : son code est public, gratuit, et vous pouvez l'**auto-héberger**, c'est-à-dire l'installer sur une machine que vous contrôlez.

Ce qu'il sait faire :

- **converser** avec vous par messagerie, y compris en **messages vocaux** ;
- **exécuter des tâches planifiées** grâce à son planificateur intégré : briefing du matin, rapport quotidien, sauvegarde nocturne, audit hebdomadaire, avec envoi du résultat sur la messagerie de votre choix ;
- **retenir** ce que vous lui apprenez grâce à sa **mémoire**, et s'améliorer avec le temps ;
- utiliser des **skills**, des savoir-faire réutilisables (voir [Les skills](skills-agents-ia.md)) ;
- agir avec des outils : terminal, fichiers, web, services connectés.

!!! tip "Pourquoi l'auto-héberger ?"
    - **Vos données restent chez vous** (hormis ce qui est envoyé au modèle si vous utilisez un modèle dans le cloud).
    - **Vous choisissez le modèle** et pouvez en changer à tout moment.
    - **Aucun abonnement imposé**.
    
    En contrepartie, c'est vous qui l'installez, le mettez à jour et le sécurisez. Les notions de VPS et d'auto-hébergement sont expliquées dans [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md).

## Claude Duet : l'agent proactif d'Anthropic

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Anthropic a lancé un agent qui vous écrit avant que vous lui parliez. »
- « Claude Duet : l'agent qui fait le travail au lieu de vous dire quoi faire. »
- « L'agent IA qui a son propre ordinateur dans le cloud. »
Message clé : Claude Duet est l'agent proactif d'Anthropic, qui surveille vos outils de travail et prend des tâches en charge ; il est disponible en France.
-->

| | |
|---|---|
| **Entreprise** | Anthropic |
| **Type** | Service propriétaire dans le cloud |
| **Où il tourne** | Dans le cloud d'Anthropic, sur **son propre ordinateur virtuel** |
| **Sortie** | Fin de la préversion le 10 décembre 2026 |
| **Offres** | Inclus dans Pro, Max, Ultra et Team |
| **Applications** | iPhone, Android, Mac, web |
| **France** | **Disponible** (voir le site officiel pour les offres concernées) |

**Claude Duet** est présenté par Anthropic comme un agent proactif **pour le travail**. Il consulte les outils que vous lui connectez (e-mail, agenda, documents) et **prend en charge des tâches sans attendre qu'on le lui demande**.

Sa particularité : il dispose de son **propre ordinateur dans le cloud**. Plutôt que de vous envoyer une liste d'étapes à faire, il réalise lui-même une bonne partie du travail, puis vous le rend pour relecture. Il peut aussi démarrer une session de [Claude Code](agents-ia-harness-claude-code-codex-antigravity.md) pour une tâche technique. Il vérifie avec vous avant les actions importantes, comme l'envoi d'un message sensible ou un paiement.

!!! note "Disponible en France"
    Claude Duet est disponible en France. Les abonnements qui y donnent accès peuvent évoluer : vérifiez les offres concernées sur le [site officiel d'Anthropic](https://claude.com/) avant de vous abonner.

## ChatGPT Dots : les agents proactifs d'OpenAI

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Les Dots de ChatGPT sont disponibles en France. Voici ce qu'ils font. »
- « Un ChatGPT qui travaille pour vous 24 h sur 24. »
- « Parlez à votre Dot à voix haute, comme au téléphone. »
Message clé : les Dots sont les agents proactifs de ChatGPT, toujours actifs en arrière-plan ; lancés le 29 septembre 2026, ils sont disponibles en France depuis le 2 décembre 2026.
-->

| | |
|---|---|
| **Entreprise** | OpenAI |
| **Type** | Fonction de ChatGPT, dans le cloud |
| **Où il tourne** | Dans le cloud d'OpenAI |
| **Sortie** | 29 septembre 2026 (en France : 2 décembre 2026) |
| **Offres** | Plus, Pro et Business |
| **France** | **Disponible** (voir le site officiel pour les offres concernées) |

Les **Dots** sont des agents qui restent **actifs en arrière-plan, 24 heures sur 24**, sur les tâches que vous leur avez confiées. Chaque Dot a sa mission. Exemple donné par OpenAI : chaque matin de semaine, parcourir votre agenda et votre boîte mail, puis vous signaler les décisions qui demandent votre attention.

Vous pouvez aussi échanger avec un Dot de vive voix, en **conversation vocale en temps réel**, comme lors d'un appel téléphonique. Ce n'est pas un véritable appel passé sur le réseau téléphonique : vous parlez avec le Dot depuis l'application ChatGPT, et il ne téléphone à personne à votre place.

Les limites à connaître en France :

- pour les étapes sensibles (un virement, un mot de passe), le Dot **vous rend la main** ;
- le **paiement automatisé** n'est pas disponible, car le portefeuille de ChatGPT est pour l'instant réservé aux États-Unis.

## OpenClaw : l'autre grand agent open source

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le projet open source d'agent IA le plus populaire du monde s'appelle OpenClaw. »
- « Hermes ou OpenClaw : lequel installer ? »
- « Même Microsoft a construit son agent sur ce projet open source. »
Message clé : OpenClaw est un agent personnel open source très populaire, géré par une fondation indépendante ; c'est l'alternative la plus connue à Hermes.
-->

**OpenClaw** est un agent personnel **open source** (licence MIT), comme Hermes. Il fait partie des projets les plus suivis de l'histoire de GitHub et compte des milliers de contributeurs. Depuis 2026, il est géré par l'**OpenClaw Foundation**, une fondation à but non lucratif soutenue notamment par OpenAI, GitHub et Nvidia. Sa version 2.0, sortie fin août 2026, a beaucoup simplifié l'installation.

Comme Hermes, il s'installe sur votre ordinateur ou un serveur, se connecte à vos messageries et fonctionne avec le modèle de votre choix. Des entreprises construisent aussi leurs propres agents à partir d'OpenClaw.

!!! tip "Outils similaires"
    - **Hermes Agent** et **OpenClaw** sont les deux grandes références open source.
    - **Vibe** (le nouveau nom de Le Chat de Mistral AI depuis le 28 mai 2026) propose un mode « Work » qui enchaîne des tâches en plusieurs étapes dans vos applications (mails, agenda, documents).
    - **Microsoft** a présenté en juin 2026 un agent personnel toujours actif construit sur OpenClaw, Scout (renommé depuis Autopilot), destiné aux entreprises clientes de Microsoft 365.
    - Pour automatiser des tâches récurrentes sans agent « intelligent », un outil comme [n8n](../../automatisation/bases-n8n.md) reste une excellente option.

## Clé en main ou auto-hébergé ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Payer un abonnement ou héberger son agent soi-même ? »
- « Cloud ou serveur perso : où vit votre agent IA ? »
- « Le choix que tout le monde fait sans y penser. »
Message clé : Claude Duet et ChatGPT Dots sont clés en main dans le cloud de leur entreprise ; Hermes et OpenClaw s'installent chez vous, avec plus de contrôle mais plus de travail.
-->

![Schéma : à gauche, clé en main, Claude Duet et ChatGPT Dots tournent avec leur modèle dans le cloud d'Anthropic ou d'OpenAI, connectés à vos mails, agenda et documents, sans installation, avec un abonnement, vos données restant chez le fournisseur, et vous y accédez par l'application ; à droite, auto-hébergé, Hermes ou OpenClaw tournent sur votre PC ou votre serveur VPS allumé en permanence, avec mémoire, skills et tâches planifiées, un modèle au choix dans le cloud ou en local, un logiciel gratuit que vous installez vous-même, et vous leur parlez par Telegram, WhatsApp, Discord ou e-mail](images/agents-ia-autonomes-proactifs-hermes-duet-dots/schema-ou-tournent-agents-proactifs.svg){ loading=lazy }

/// caption
Deux philosophies : la simplicité ou le contrôle.
///

=== "Clé en main (Duet, Dots)"

    - :material-check: Rien à installer, ça marche tout de suite.
    - :material-check: Interface soignée, mises à jour automatiques.
    - :material-close: Abonnement payant obligatoire.
    - :material-close: Vos données sont traitées chez le fournisseur.
    - :material-close: Offres et fonctions variables selon les pays : vérifiez sur le site officiel.

=== "Auto-hébergé (Hermes, OpenClaw)"

    - :material-check: Logiciel gratuit, vous choisissez le modèle.
    - :material-check: Vous gardez le contrôle de vos données et de la configuration.
    - :material-check: Fonctionne partout où vous l'installez, sans dépendre des choix d'un éditeur.
    - :material-close: Il faut l'installer, le mettre à jour et le sécuriser.
    - :material-close: Il faut un ordinateur ou un serveur allumé en permanence.

## Le comparatif

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Hermes, Duet, Dots, OpenClaw : le comparatif en une image. »
- « Lequel est open source ? Lequel est gratuit ? »
Message clé : les quatre agents proactifs, tous disponibles en France, se distinguent par leur éditeur, le lieu où ils tournent, leur ouverture (open source ou non), leurs canaux et leur prix.
-->

| | Hermes Agent | Claude Duet | ChatGPT Dots | OpenClaw |
|---|---|---|---|---|
| **Éditeur** | Nous Research | Anthropic | OpenAI | OpenClaw Foundation |
| **Open source** | Oui (MIT) | Non | Non | Oui (MIT) |
| **Où il tourne** | Votre PC ou votre serveur | Cloud d'Anthropic | Cloud d'OpenAI | Votre PC ou votre serveur |
| **Modèle** | Au choix | Claude | GPT | Au choix |
| **Canaux** | Telegram, WhatsApp, Discord, Slack, Signal, e-mail, SMS… | Application Claude Duet, distincte de l'application Claude (iPhone, Android, Mac, web) | Application ChatGPT, y compris en conversation vocale en temps réel (comme un appel) | Messageries (WhatsApp, Telegram…) |
| **Prix** | Gratuit + serveur + usage du modèle | Inclus dans Pro, Max, Ultra, Team | Inclus dans Plus, Pro, Business | Gratuit + serveur + usage du modèle |
| **Disponible en France** | Oui | Oui | Oui | Oui |
| **Niveau technique** | Intermédiaire (installation) | Débutant | Débutant | Intermédiaire (installation) |

!!! note "État en décembre 2026"
    Ces services évoluent toutes les semaines. Vérifiez la disponibilité et les offres sur les pages officielles avant de vous décider.

## Ses limites et ses risques

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Donner ses mails à une IA : bonne ou mauvaise idée ? »
- « Le vrai risque des agents proactifs, ce n'est pas celui que vous croyez. »
- « 3 règles avant d'activer un agent qui lit votre boîte mail. »
Message clé : un agent proactif a accès à beaucoup de données personnelles ; limitez ses accès, gardez la validation humaine pour les actions sensibles et surveillez ce qu'il fait.
-->

Un agent proactif est puissant parce qu'il a **accès à beaucoup de choses** : votre messagerie, votre agenda, vos documents. C'est aussi ce qui le rend sensible.

- **Confidentialité** : il lit des données personnelles et professionnelles. Vérifiez où elles vont et ce que dit votre employeur.
- **Erreurs** : il peut mal interpréter un mail ou se tromper de destinataire. D'où l'importance de valider les envois.
- **Manipulation** : un mail piégé peut contenir des instructions cachées destinées à tromper l'agent (on parle d'**injection de prompt**).
- **Coûts** : un agent qui travaille 24 h sur 24 sollicite le modèle à chaque tâche, jour et nuit. Surveillez votre facture, surtout en auto-hébergé avec paiement à l'usage.

!!! danger "Trois règles de base"
    1. Ne lui donnez accès **qu'à ce dont il a besoin**.
    2. Gardez la **validation humaine** pour tout ce qui envoie, paie ou supprime.
    3. **Relisez régulièrement** ce qu'il a fait.

Ces sujets sont développés dans [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « L'agent proactif résumé en une fiche. »
- « Ce qu'il faut retenir avant d'adopter un agent qui travaille seul. »
Message clé : un agent proactif travaille en continu, prend l'initiative, se contacte par messagerie et demande votre accord pour les actions sensibles.
-->

| Notion | À retenir |
|---|---|
| Réactif | Attend vos demandes (chatbot, agent avec harness) |
| Proactif | Travaille en continu et prend l'initiative |
| Autonome | Avance seul, mais s'arrête avant les actions sensibles |
| Hermes Agent | Open source, Nous Research, auto-hébergé, messageries, tâches planifiées |
| Claude Duet | Anthropic, cloud, ordinateur virtuel dédié, disponible en France |
| ChatGPT Dots | OpenAI, cloud, lancé le 29 septembre 2026, disponible en France depuis le 2 décembre 2026, conversation vocale en temps réel |
| OpenClaw | Open source, fondation, alternative à Hermes |
| Règle d'or | Accès minimum, validation humaine, relecture régulière |

## Glossaire

Agent proactif
:   Agent IA qui travaille en continu et prend l'initiative de vous proposer ou de réaliser des actions, sans attendre votre demande.

Agent autonome
:   Agent capable d'avancer seul sur une tâche sans demander votre avis à chaque étape.

Auto-héberger
:   Installer et faire fonctionner un logiciel sur une machine que vous contrôlez (votre ordinateur, votre serveur) plutôt que d'utiliser un service en ligne.

VPS (serveur privé virtuel)
:   Serveur loué chez un hébergeur, allumé en permanence et accessible par Internet, sur lequel vous installez ce que vous voulez.

Tâche planifiée
:   Action que l'agent exécute automatiquement à une heure ou une fréquence donnée (tous les jours à 7 h, chaque lundi…).

Passerelle de messagerie
:   Partie d'un agent qui le relie à des messageries (Telegram, WhatsApp…) pour que vous puissiez lui écrire comme à un contact.

Injection de prompt
:   Instructions cachées dans un contenu (mail, page web, document) pour tromper un agent IA et lui faire faire autre chose que ce que vous voulez.

Les principaux termes de la formation sont réunis dans [le glossaire complet](glossaire-ia.md).

## Questions de révision

1. Quelle est la différence entre un agent réactif et un agent proactif ?
2. Un agent autonome peut-il envoyer un paiement sans votre accord ? Que font les agents présentés ici ?
3. Quelle est la particularité de Claude Duet pour réaliser une tâche, et que fait-il avant une action importante ?
4. Citez deux avantages et deux inconvénients d'Hermes Agent par rapport à ChatGPT Dots.
5. Où tourne Hermes Agent ? Où tourne ChatGPT Dots ?

??? success "Corrigé"
    1. Un agent **réactif** attend vos demandes et ne fait rien sans elles. Un agent **proactif** travaille en continu, surveille ce que vous lui avez confié et prend l'initiative de vous proposer des actions.
    2. Un agent bien conçu ne devrait **pas** payer sans votre accord : les agents présentés ici sont conçus pour **s'arrêter et vous demander** avant les actions sensibles comme un paiement. De plus, le paiement automatisé de ChatGPT n'est pas disponible en France.
    3. Claude Duet dispose de **son propre ordinateur dans le cloud** : plutôt que de vous donner une liste d'étapes, il réalise lui-même une bonne partie du travail (il peut même lancer une session de Claude Code), puis vous le rend pour relecture. Avant une action importante (message sensible, paiement), il **vérifie avec vous**.
    4. Avantages d'Hermes : open source et logiciel gratuit, choix du modèle, données sous votre contrôle, messageries variées (Telegram, WhatsApp…). Inconvénients : il faut l'installer, le maintenir et le sécuriser, et disposer d'une machine allumée en permanence.
    5. Hermes tourne **chez vous** (votre ordinateur ou un VPS que vous louez). ChatGPT Dots tourne **dans le cloud d'OpenAI**.

## Ressources

- [Hermes Agent — documentation](https://hermes-agent.nousresearch.com/docs/) — Documentation officielle de Nous Research
- [Hermes Agent — GitHub](https://github.com/NousResearch/hermes-agent) — Code source
- [Présentation des Dots — OpenAI](https://openai.com/fr-FR/index/introducing-dots/) — Annonce officielle en français
- [Claude](https://claude.com/) — Site d'Anthropic (Claude Duet)
- [OpenClaw](https://openclaw.ai/) — Site officiel du projet
