---
title: "Chatbot, agent, agent proactif ou équipe d'agents : choisir le bon type d'IA pour son besoin"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - comparatif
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

# Choisir son type d'IA

!!! abstract "Résumé"
    Chatbot, agent avec harness, agent proactif, équipe d'agents : ces quatre familles ne s'opposent pas, elles s'empilent. Cet article les compare côte à côte, propose un **arbre de décision** pour savoir laquelle utiliser selon votre besoin, donne de nombreux exemples concrets et une **progression conseillée** pour un débutant, du premier chatbot jusqu'à l'équipe d'agents.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 20 min de lecture |
| Module | Les familles d'IA du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Exercice guidé : pour 10 besoins réels de l'apprenant, choisir la famille d'IA adaptée avec l'arbre de décision
- Réaliser la même tâche (trier des factures) avec un chatbot, puis avec un agent, et comparer le temps passé
- Construire son « plan de progression » personnel sur 3 mois
-->

---

## Quatre familles qui s'empilent

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Chatbot, agent, agent proactif, équipe d'agents : comprenez tout en 45 secondes. »
- « Les 4 niveaux de l'IA. Vous êtes à quel niveau ? »
- « Chaque niveau ajoute une seule chose. Voici laquelle. »
Message clé : chaque famille d'IA ajoute une capacité à la précédente : répondre, puis agir, puis prendre l'initiative, puis travailler en équipe.
-->

Les quatre familles d'IA de cette formation forment un **escalier** : chaque marche ajoute **une seule** capacité à la précédente.

![Schéma en escalier des quatre familles d'IA : le chatbot répond (ChatGPT, Claude, Gemini, Vibe (ex-Le Chat)) ; l'agent avec harness agit sur demande (Claude Code, Codex, Antigravity, Kilo Code) ; l'agent proactif prend l'initiative (Hermes, Claude Duet, ChatGPT Dots, OpenClaw) ; l'équipe d'agents se répartit le travail (Multica, Paperclip) ; une flèche indique l'autonomie croissante](images/accueil/schema-quatre-familles-ia.svg){ loading=lazy }

/// caption
Répondre, agir, prendre l'initiative, travailler en équipe.
///

| Famille | Ce qu'elle ajoute | En une phrase |
|---|---|---|
| [Chatbot](chatbots-ia-chatgpt-claude-gemini.md) | **Répondre** | Vous demandez, il répond |
| [Agent avec harness](agents-ia-harness-claude-code-codex-antigravity.md) | **Agir** | Vous confiez une tâche, il la fait |
| [Agent proactif](agents-ia-autonomes-proactifs-hermes-duet-dots.md) | **Prendre l'initiative** | Il travaille en continu et vient vers vous |
| [Équipe d'agents](equipes-agents-ia-multica-paperclip.md) | **Se répartir le travail** | Plusieurs agents spécialisés se relisent et collaborent |

Ces familles **ne se remplacent pas** : la plupart des utilisateurs avancés se servent des quatre, chacune pour ce qu'elle fait de mieux.

## Le grand comparatif

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le tableau qui résume toute l'IA en 2026. »
- « Où tourne votre IA, combien elle coûte, qui la fabrique : le comparatif. »
Message clé : les quatre familles diffèrent par ce qu'elles font, le niveau d'autonomie, l'endroit où elles tournent, le niveau technique requis et le coût.
-->

| | Chatbot | Agent avec harness | Agent proactif | Équipe d'agents |
|---|---|---|---|---|
| **Ce qu'il fait** | Répond, rédige, explique | Réalise une tâche de bout en bout | Surveille, prépare, propose, agit en continu | Répartit, réalise et vérifie des projets entiers |
| **Qui déclenche** | Vous, à chaque message | Vous, à chaque tâche | Lui-même (planning, événements) | Les tickets et la plateforme |
| **Autonomie** | Aucune | Pendant la tâche | Permanente | Permanente et collective |
| **Où il tourne** | Cloud du fournisseur | Votre PC (modèle dans le cloud) ou cloud | Cloud du fournisseur, ou votre PC ou serveur | Votre serveur ou hébergé |
| **Exemples** | ChatGPT, Claude, Gemini, Vibe, Copilot | Claude Code, Codex, Antigravity, Kilo Code | Hermes, ChatGPT Dots, OpenClaw, Claude Duet | Multica, Paperclip |
| **Niveau technique** | Aucun | Faible à moyen | Faible (cloud) à moyen (auto-hébergé) | Moyen à élevé |
| **Coût typique** | Gratuit à ~20 €/mois | Inclus dans un abonnement ou à l'usage | Abonnement ou serveur + usage | Usage de plusieurs agents (plus élevé) |
| **Risque principal** | Hallucinations | Modification de fichiers | Accès à vos données personnelles | Erreurs en cascade, coût |

## L'arbre de décision

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 4 questions pour savoir de quelle IA vous avez besoin. »
- « Arrêtez de tout faire avec ChatGPT. Posez-vous cette question. »
- « Le test en 20 secondes pour choisir votre IA. »
Message clé : quatre questions suffisent pour choisir : une réponse ? une tâche lancée par vous ? une surveillance continue ? plusieurs rôles ?
-->

Pour chaque besoin, posez-vous ces questions **dans l'ordre**, et arrêtez-vous au premier « oui ». Une seule exception : si la tâche que vous lancez est en réalité un **gros projet** qui demande plusieurs rôles et des relectures, passez directement à la question 4.

![Arbre de décision : si vous voulez seulement une réponse, un texte ou une explication, choisissez un chatbot (ChatGPT, Claude, Gemini, Vibe) ; sinon, si vous voulez qu'une tâche soit faite quand vous la lancez, un agent avec harness (Claude Code, Codex, Antigravity, Kilo Code) ; sinon, si l'IA doit surveiller et agir en continu sans que vous la sollicitiez, un agent proactif (Hermes, ChatGPT Dots, OpenClaw, Claude Duet) ; si le travail demande plusieurs rôles, des relectures et du parallélisme, une équipe d'agents (Multica, Paperclip)](images/choisir-son-type-agent-ia/schema-arbre-decision.svg){ loading=lazy }

/// caption
Commencez toujours par la famille la plus simple qui répond à votre besoin.
///

1. **Je veux seulement une réponse, un texte, une explication ?** → un **chatbot**.
2. **Je veux qu'une tâche ponctuelle soit faite, quand je la lance ?** → un **agent avec harness**.
3. **Je veux que l'IA surveille et agisse en continu, sans la solliciter ?** → un **agent proactif**.
4. **Le travail demande plusieurs rôles, des relectures, du parallélisme ?** → une **équipe d'agents**.

!!! tip "La règle de simplicité"
    Choisissez toujours **la famille la plus simple** qui répond à votre besoin. Une équipe d'agents pour rédiger un mail, c'est comme affréter un camion pour poster une lettre : plus cher, plus lent et plus risqué.

## Exemples de besoins : le chatbot suffit

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Ces 6 tâches n'ont pas besoin d'un agent IA. Un chatbot suffit. »
- « Pas besoin de sortir l'artillerie lourde. »
Message clé : pour écrire, comprendre, résumer ou apprendre, un chatbot est le bon outil : simple, rapide, souvent gratuit.
-->

| Besoin | Pourquoi un chatbot |
|---|---|
| Rédiger un mail de réclamation | C'est un texte à produire, vous l'enverrez vous-même |
| Comprendre un courrier des impôts | C'est une explication |
| Résumer un rapport PDF de 60 pages | Il suffit de joindre le fichier |
| Préparer une liste de courses pour la semaine | C'est une réponse |
| Réviser un examen avec un quiz | C'est une conversation |
| Trouver des idées de nom pour une boutique | C'est de la créativité, sans action |

## Exemples de besoins : il faut un agent avec harness

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Ces tâches, un chatbot ne peut pas les faire. Un agent, si. »
- « Quand faut-il passer du chatbot à l'agent ? Voici 6 exemples. »
Message clé : dès qu'il faut manipuler des fichiers, lancer des programmes ou produire quelque chose de concret, il faut un agent avec harness.
-->

| Besoin | Pourquoi un agent |
|---|---|
| Renommer et ranger 500 photos par date | Il faut agir sur des fichiers |
| Créer le site vitrine d'une association | Il faut écrire de nombreux fichiers et les tester |
| Extraire les montants de 200 factures dans un tableau | Il faut ouvrir chaque fichier et produire un tableur |
| Installer et configurer un logiciel sur un serveur | Il faut lancer des commandes |
| Convertir un dossier de documents Word en PDF | Il faut manipuler des fichiers en série |
| Corriger un bug dans une petite application | Il faut lire, modifier et tester le code |

## Exemples de besoins : il faut un agent proactif

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous oubliez toujours de relancer vos clients ? Ce n'est pas un chatbot qu'il vous faut. »
- « Les besoins qui reviennent chaque jour méritent un agent proactif. »
Message clé : dès qu'un besoin revient régulièrement ou demande de surveiller quelque chose, un agent proactif s'en charge sans qu'on le lui redemande.
-->

| Besoin | Pourquoi un agent proactif |
|---|---|
| Recevoir chaque matin le programme de la journée | C'est récurrent et planifié |
| Être prévenu quand un mail important arrive | Il faut surveiller en continu |
| Relancer les devis restés sans réponse depuis 7 jours | Il faut suivre et prendre l'initiative |
| Surveiller le prix d'un billet de train | Il faut vérifier régulièrement |
| Vérifier chaque nuit que la sauvegarde a fonctionné | C'est une tâche planifiée |
| Lui envoyer un message vocal sur Telegram (en mains libres si vous conduisez) | Il faut un agent joignable par messagerie |

## Exemples de besoins : il faut une équipe d'agents

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Quand un seul agent IA ne suffit plus. »
- « Les projets qui demandent une vraie équipe d'IA. »
Message clé : une équipe d'agents se justifie pour les projets longs, les travaux qui exigent relecture et contrôle qualité, ou les tâches nombreuses à mener en parallèle.
-->

| Besoin | Pourquoi une équipe |
|---|---|
| Développer et maintenir une application complète | Conception, code, tests, relecture : plusieurs rôles |
| Produire chaque semaine des contenus pour 4 réseaux sociaux | Idées, rédaction, adaptation, relecture en parallèle |
| Administrer un parc de serveurs | Surveillance, mises à jour, tests, documentation |
| Gérer le support client d'une boutique en ligne | Tri, réponses, escalade, suivi |
| Rédiger et vérifier une documentation de 50 pages | Rédaction en parallèle et relecture croisée |

## Les familles se combinent

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le meilleur setup IA n'utilise pas un outil. Il en utilise quatre. »
- « Comment les 4 familles d'IA travaillent ensemble dans une même journée. »
Message clé : les familles d'IA se combinent : un agent proactif peut lancer un agent avec harness, qui peut lui-même faire partie d'une équipe.
-->

Dans la réalité, les frontières sont floues et les outils se combinent :

- un **agent proactif** peut démarrer un **agent avec harness** pour une tâche technique (Claude Duet peut lancer une session Claude Code) ;
- une **équipe d'agents** est composée d'**agents avec harness** (Multica pilote Claude Code, Codex…) ;
- un **chatbot** gagne des fonctions d'agent grâce aux connecteurs et aux modes « agent » ;
- et vous gardez le **chatbot** pour les questions rapides.

!!! example "Une journée type d'une gérante de boutique en ligne"
    - 7 h : son **agent proactif** lui envoie sur Telegram le résumé des commandes de la nuit et deux réclamations à traiter.
    - 9 h : elle demande à son **chatbot** de reformuler une réponse délicate à une cliente.
    - 11 h : elle confie à un **agent avec harness** la mise à jour des fiches produits du nouveau catalogue.
    - Toute la semaine : une **équipe d'agents** prépare les publications des réseaux sociaux, qu'elle valide chaque vendredi.

## Les critères qui comptent aussi

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Avant de choisir une IA, posez-vous ces 5 questions. »
- « Le meilleur outil IA n'est pas forcément le plus puissant. »
Message clé : au-delà du besoin, le choix dépend aussi de la confidentialité, du budget, du niveau technique, de la disponibilité en France et de l'écosystème que vous utilisez déjà.
-->

Une fois la famille choisie, plusieurs outils sont possibles. Pour les départager :

- **Confidentialité** : vos données peuvent-elles partir dans le cloud d'une entreprise américaine ? Sinon, privilégiez l'auto-hébergement ou un modèle local (voir [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md)).
- **Budget** : gratuit, abonnement fixe ou paiement à l'usage ? (voir [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md)).
- **Niveau technique** : une application clé en main ou une installation sur un serveur ?
- **Disponibilité en France** : certains services arrivent plus tard en Europe, ou y sont proposés avec d'autres conditions. Vérifiez sur le site officiel que le service et l'offre visés sont bien disponibles en France.
- **Votre écosystème** : vous vivez dans Google (Gmail, Drive) ? Gemini s'y intègre naturellement, et Antigravity utilise le même compte Google. Dans Microsoft 365 ? Copilot. Déjà abonné à ChatGPT ? Codex et les Dots s'utilisent avec le même compte (les offres concernées sont indiquées sur le site d'OpenAI). Déjà abonné à Claude ? Claude Code et Claude Duet s'utilisent avec le même compte (offres concernées sur le site d'Anthropic).

## La progression conseillée pour un débutant

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous débutez en IA ? Voici par où commencer, et dans quel ordre. »
- « Ne commencez pas par les agents autonomes. Commencez par là. »
- « Le plan en 4 étapes pour passer de ChatGPT à une équipe d'agents. »
Message clé : commencez par un chatbot, passez à un agent avec harness sur des fichiers de test, puis à un agent proactif, et seulement ensuite aux équipes d'agents.
-->

![Progression en quatre étapes : chatbot les premières semaines (écrire, comprendre, résumer, tester 2 ou 3 chatbots gratuitement) ; agent avec harness ensuite (Antigravity, Codex, Claude, Kilo Code, sur un dossier de test en validant chaque action) ; agent proactif une fois à l'aise (un Dot dans ChatGPT, Claude Duet ou Hermes sur un VPS, en commençant par un briefing quotidien) ; équipe d'agents pour les projets ambitieux (Multica, Paperclip, avec budgets et validation humaine) ; à chaque étape, ajouter skills, mémoire partagée, connexions aux applications et secrets](images/choisir-son-type-agent-ia/schema-progression-debutant.svg){ loading=lazy }

/// caption
Une marche à la fois : chaque étape prépare la suivante.
///

1. **Le chatbot (les premières semaines)** : utilisez-en un tous les jours pour de vraies tâches. Testez-en deux ou trois gratuitement, puis choisissez votre préféré. Apprenez à formuler vos demandes et à vérifier les réponses.
2. **L'agent avec harness (ensuite)** : installez une application comme Antigravity, Codex ou Claude, ou VS Code avec Kilo Code. Confiez-lui des tâches sur un **dossier de test**, en **validant chaque action**. Écrivez votre premier fichier de consignes.
3. **L'agent proactif (une fois à l'aise)** : activez un Dot dans ChatGPT ou Claude Duet dans l'application Claude, ou installez Hermes sur un petit serveur. Commencez par **une seule** routine utile, comme le briefing du matin.
4. **L'équipe d'agents (pour les projets ambitieux)** : quand un projet dépasse ce qu'un agent seul peut faire, essayez Multica ou Paperclip, avec des budgets et une validation humaine.

À chaque étape, ajoutez progressivement les « super-pouvoirs » présentés dans le module suivant : [les skills](skills-agents-ia.md), [la mémoire partagée](memoire-partagee-agents-ia.md), [les connexions aux applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md), [la gestion des secrets](secrets-agents-ia-openbao-infisical.md) et [la navigation web](agents-ia-navigateur-web.md).

## Les erreurs de débutant à éviter

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 5 erreurs que font tous les débutants avec les agents IA. »
- « J'ai fait toutes ces erreurs pour que vous n'ayez pas à les faire. »
Message clé : vouloir aller trop vite, donner trop d'accès, ne pas vérifier et multiplier les abonnements sont les erreurs les plus fréquentes.
-->

- **Brûler les étapes** : installer une équipe d'agents sans avoir compris comment travaille un agent seul.
- **Donner tous les accès d'un coup** : boîte mail, Drive, banque… Commencez petit, élargissez ensuite.
- **Ne pas vérifier** : un agent qui se trompe avec assurance reste dans l'erreur.
- **Travailler sur des fichiers originaux** : faites toujours une copie ou une sauvegarde avant.
- **Multiplier les abonnements** : un seul abonnement bien choisi suffit pour débuter.
- **Suivre chaque nouveauté** : un nouvel outil sort chaque semaine. Maîtrisez-en un avant d'en essayer un autre.

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « La fiche à enregistrer pour ne plus jamais choisir la mauvaise IA. »
- « 4 familles, 4 questions, 4 réponses. »
Message clé : une réponse → chatbot ; une tâche → agent ; une routine → agent proactif ; un projet à plusieurs rôles → équipe d'agents.
-->

| Votre besoin | La famille | Pour commencer |
|---|---|---|
| Une **réponse** | Chatbot | ChatGPT, Claude, Gemini, Vibe |
| Une **tâche** à réaliser | Agent avec harness | Antigravity, Codex, Claude Code, Kilo Code |
| Une **routine** ou une **surveillance** | Agent proactif | ChatGPT Dots, Claude Duet, Hermes, OpenClaw |
| Un **projet** à plusieurs rôles | Équipe d'agents | Multica, Paperclip |

## Glossaire

Famille d'IA
:   Dans cette formation, l'une des quatre grandes catégories d'IA selon leur autonomie : chatbot, agent avec harness, agent proactif, équipe d'agents.

Autonomie
:   Capacité d'une IA à avancer sans intervention humaine à chaque étape.

Arbre de décision
:   Suite de questions à réponse oui/non qui mène à un choix.

Écosystème
:   Ensemble de services d'une même entreprise qui fonctionnent bien ensemble (par exemple Gmail, Drive et Gemini chez Google).

Les principaux termes de la formation sont réunis dans [le glossaire complet](glossaire-ia.md).

## Questions de révision

1. Quelle capacité chaque famille ajoute-t-elle à la précédente ?
2. Vous voulez qu'une IA vous prévienne chaque fois qu'un client laisse un avis négatif sur votre fiche d'établissement Google. Quelle famille choisir ?
3. Vous voulez transformer 80 fichiers Excel en un seul tableau récapitulatif. Quelle famille choisir ?
4. Pourquoi ne pas utiliser une équipe d'agents pour rédiger un simple mail ?
5. Dans quel ordre un débutant devrait-il découvrir les quatre familles ?

??? success "Corrigé"
    1. Le chatbot **répond** ; l'agent avec harness **agit** ; l'agent proactif **prend l'initiative** ; l'équipe d'agents **se répartit le travail**.
    2. Un **agent proactif** : il faut surveiller en continu et vous prévenir sans que vous le demandiez.
    3. Un **agent avec harness** : il faut ouvrir de nombreux fichiers et en produire un nouveau.
    4. Parce que c'est disproportionné : plus cher, plus lent, plus complexe et plus risqué. Un chatbot suffit (règle de simplicité).
    5. Chatbot, puis agent avec harness (sur des fichiers de test, en validant chaque action), puis agent proactif (une routine à la fois), puis équipe d'agents pour les projets ambitieux, avec des budgets et une validation humaine.

## Ressources

- [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md) — Rappel sur la première famille
- [Les agents IA avec harness](agents-ia-harness-claude-code-codex-antigravity.md) — Rappel sur la deuxième famille
- [Les agents IA autonomes et proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md) — Rappel sur la troisième famille
- [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md) — Rappel sur la quatrième famille
- [CNIL — Intelligence artificielle](https://www.cnil.fr/fr/intelligence-artificielle) — Repères sur l'IA et les données personnelles
