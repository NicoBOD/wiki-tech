---
title: "Choisir son type d'IA"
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
    Chatbot, agent à la demande, agent proactif, équipe d'agents : ces quatre familles ne s'opposent pas, elles s'empilent. Cette page les compare côte à côte et situe à côté d'elles l'**automatisation à règles fixes**, qui n'est pas une IA. Elle propose un **arbre de décision** pour savoir quoi utiliser selon votre besoin, des exemples concrets, et une **progression conseillée** pour débuter, du premier chatbot jusqu'à l'équipe d'agents.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 15 min de lecture |
| Module | Module 2, « Les agents », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-17 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Exercice guidé : pour 10 besoins réels, choisir la famille d'IA adaptée avec l'arbre de décision
- Réaliser la même tâche (trier des factures) avec un chatbot, puis avec un agent à la demande, et comparer le temps passé
- Construire son « plan de progression » personnel sur 3 mois
-->

---

## Quatre familles qui s'empilent

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Chatbot, agent, agent proactif, équipe d'agents : comprenez tout en 45 secondes. »
- « Les 4 niveaux de l'IA. Vous êtes à quel niveau ? »
- « Chaque niveau ajoute surtout une chose. Voici laquelle. »
Message clé : chaque famille d'IA ajoute surtout une capacité à la précédente : répondre, puis agir, puis prendre l'initiative, puis travailler en équipe.
-->

Les quatre familles d'IA de ce cours forment un **escalier** : chaque marche ajoute surtout **une** capacité à la précédente. Le schéma de cet escalier figure sur la [page d'accueil du parcours](index.md).

| Famille | Ce qu'elle ajoute | En une phrase |
|---|---|---|
| [Chatbot](chatbots-ia-chatgpt-claude-gemini.md) | **Répondre** | Vous demandez, il répond |
| [Agent à la demande](agents-ia-harness-claude-code-codex-antigravity.md) | **Agir** | Vous confiez une tâche, il la fait |
| [Agent proactif](agents-ia-autonomes-proactifs-hermes-duet-dots.md) | **Prendre l'initiative** | Il se met au travail à heure fixe ou quand un événement survient, et vient vers vous |
| [Équipe d'agents](equipes-agents-ia-multica-paperclip.md) | **Se répartir le travail** | Plusieurs agents spécialisés se partagent un projet et se relisent |

Ces familles **ne se remplacent pas**. On en utilise souvent plusieurs, chacune pour ce qu'elle fait le mieux.

## Le grand comparatif

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le tableau qui résume les quatre familles d'IA. »
- « Qui déclenche, où ça tourne, quel risque : le comparatif. »
- « Et n8n dans tout ça ? Ce n'est pas un agent. »
Message clé : les quatre familles diffèrent par ce qu'elles font, par ce qui les déclenche, par leur autonomie, par l'endroit où elles tournent, par le niveau technique requis et par le coût. L'automatisation à règles fixes est à part : elle n'interprète rien.
-->

Deux mots reviennent dans ce tableau : le **cloud**, c'est-à-dire les ordinateurs d'un fournisseur, que l'on joint par Internet ; et un **serveur**, un ordinateur allumé en permanence, auquel on accède à distance.

| | Chatbot | Agent à la demande | Agent proactif | Équipe d'agents |
|---|---|---|---|---|
| **Ce qu'il fait** | Répond, rédige, explique | Réalise une tâche de bout en bout | Surveille, prépare, propose, agit dans le cadre fixé | Répartit, réalise et relit un projet entier |
| **Qui déclenche** | Vous, à chaque message | Vous, à chaque tâche | Une horloge ou un événement | Une fiche de travail (un ticket) que vous créez, ou une horloge |
| **Combien de temps il travaille seul** | Le temps d'une réponse | Le temps d'une tâche | En continu, dans le cadre que vous avez fixé | En continu, à plusieurs |
| **Où il tourne** | Dans le cloud du fournisseur, le plus souvent | Le plus souvent sur votre ordinateur, avec le modèle dans le cloud | Dans le cloud du fournisseur, ou sur un serveur que vous gérez | Sur un serveur, le vôtre ou celui d'un service en ligne |
| **Exemples** | ChatGPT, Claude, Gemini, Vibe, Copilot | Claude Code, Codex, Antigravity, Kilo Code | Hermes, OpenClaw, Claude Duet, ChatGPT Dots | Multica, Paperclip |
| **Niveau technique** | Aucun | Faible à moyen | Faible (clés en main) à moyen (installé par vous) | Moyen à élevé |
| **Coût** | Gratuit ou abonnement | Compris dans un abonnement, ou payé à l'usage | Abonnement, ou serveur et paiement à l'usage | L'usage de plusieurs agents : plus élevé |
| **Risque principal** | Une réponse fausse, suivie sans vérification | Un fichier modifié ou supprimé par erreur | Un accès permanent à vos données ; une action faite sans vous | Des erreurs qui s'enchaînent d'un agent à l'autre ; le coût |

Une solution voisine est souvent confondue avec un agent, alors que ce n'est pas une famille d'IA. Une **automatisation à règles fixes** applique une règle écrite à l'avance, par exemple : « si un mail contient le mot *facture*, range sa pièce jointe dans tel dossier ». Elle fait la même chose à chaque fois, sans modèle de langage. Un logiciel comme n8n sert à construire ce genre d'automatisation.

| | Une IA (les quatre familles) | Automatisation à règles fixes |
|---|---|---|
| **Ce qu'elle fait** | Lit, comprend, choisit | Applique seule une règle écrite à l'avance, à l'identique ; elle ne décide de rien |
| **Face à un cas imprévu** | S'adapte, peut se tromper | Ne s'adapte pas : la règle ne s'applique plus, ou s'applique à tort |
| **Coût** | L'usage d'un modèle | En général faible et prévisible |
| **Risque principal** | Une erreur d'interprétation | Une règle mal écrite, appliquée à chaque fois |
| **Exemple** | Hermes, Claude Code | n8n |

En pratique : si le travail est toujours exactement le même et ne demande aucune interprétation, une règle fixe suffit. Elle est plus prévisible et moins coûteuse qu'un agent. Dès qu'il faut lire, comprendre ou choisir, il faut un modèle. La différence est détaillée dans [Les actions proactives des agents IA](actions-proactives-agents-ia.md).

## L'arbre de décision

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 4 questions pour savoir de quelle IA vous avez besoin. »
- « Arrêtez de tout faire avec ChatGPT. Posez-vous cette question. »
- « Le test en 20 secondes pour choisir votre IA. »
Message clé : quatre questions suffisent pour choisir : une réponse ? un gros travail à plusieurs rôles ? une tâche lancée par vous ? un travail qui doit partir sans vous ?
-->

Pour chaque besoin, posez-vous ces questions **dans l'ordre**, et arrêtez-vous au premier « oui ».

1. **Vous voulez seulement une réponse, un texte, une explication ?** → un **chatbot**.
2. **C'est un gros travail, qui demande plusieurs rôles (concevoir, réaliser, relire) ?** → une **équipe d'agents**.
3. **C'est une tâche précise, que vous lancez vous-même ?** → un **agent à la demande**.
4. **Le travail doit partir sans vous, à heure fixe ou quand un événement survient ?** → un **agent proactif**.

[![Arbre de décision en quatre questions, de haut en bas ; on s'arrête au premier oui. Vous voulez seulement une réponse, un texte ou une explication ? Oui : un chatbot (ChatGPT, Claude, Gemini, Vibe). Sinon, est-ce un gros travail qui demande plusieurs rôles (concevoir, réaliser, relire) ? Oui : une équipe d'agents (Multica, Paperclip). Sinon, est-ce une tâche précise que vous lancez vous-même ? Oui : un agent à la demande (Claude Code, Codex, Antigravity, Kilo Code). Sinon, le travail doit-il partir sans vous, à heure fixe ou quand un événement survient ? Oui : un agent proactif (Hermes, OpenClaw, Claude Duet, ChatGPT Dots), ou une automatisation à règles fixes si le travail est toujours exactement le même](images/choisir-son-type-agent-ia/schema-arbre-decision.svg){ loading=lazy }](images/choisir-son-type-agent-ia/schema-arbre-decision.svg "Ouvrir le schéma en grand")

/// caption
Dans le doute, choisissez la famille la plus simple qui répond à votre besoin.
///

Deux précisions :

- **La question 2 vient tôt** parce qu'un gros projet se lance lui aussi « à la demande », alors qu'un seul agent n'y suffit pas. Si vous hésitez à répondre oui, répondez non : un seul agent suffit à la plupart des besoins.
- **À la question 4**, demandez-vous encore si le travail est toujours exactement le même. Si c'est le cas, une automatisation à règles fixes fait l'affaire, sans agent.

!!! tip "La règle de simplicité"
    Choisissez **la famille la plus simple** qui répond à votre besoin. Une équipe d'agents pour rédiger un mail, c'est comme affréter un camion pour poster une lettre : plus cher, plus lent et plus risqué.

## Des exemples pour chaque famille

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Ces tâches n'ont pas besoin d'un agent IA. Un chatbot suffit. »
- « Quand faut-il passer du chatbot à l'agent ? Voici des exemples. »
- « Vous oubliez toujours de relancer vos clients ? Ce n'est pas un chatbot qu'il vous faut. »
- « Quand un seul agent IA ne suffit plus. »
Message clé : pour écrire, comprendre ou résumer, un chatbot suffit ; dès qu'il faut agir sur des fichiers ou lancer des commandes, il faut un agent à la demande ; un besoin qui revient ou une surveillance demande un agent proactif ; un projet long, à plusieurs rôles, justifie une équipe d'agents.
-->

Voici des besoins courants, classés par famille. La dernière ligne rappelle qu'une IA n'est pas toujours nécessaire.

| Besoin | Ce qu'il faut | Pourquoi |
|---|---|---|
| Rédiger un mail de réclamation | Chatbot | C'est un texte à produire ; vous l'envoyez vous-même |
| Comprendre un courrier des impôts | Chatbot | C'est une explication |
| Résumer un rapport de 60 pages | Chatbot | Il suffit de joindre le fichier |
| Extraire les montants de 200 factures dans un tableau | Agent à la demande | Il faut ouvrir chaque fichier et produire un tableau |
| Créer le site vitrine d'une association | Agent à la demande | Il faut écrire de nombreux fichiers et essayer le résultat |
| Installer un logiciel sur un serveur | Agent à la demande | Il faut lancer des commandes |
| Recevoir chaque matin l'essentiel de la journée à venir | Agent proactif | Le besoin revient chaque jour, et il faut choisir ce qui compte |
| Relancer les devis restés sans réponse depuis 7 jours | Agent proactif | Il faut suivre les dossiers et rédiger une relance adaptée |
| Être prévenu quand un mail important arrive | Agent proactif | Il faut surveiller la boîte et juger ce qui est important |
| Développer et faire évoluer une application complète | Équipe d'agents | Conception, code, essais, relecture : plusieurs rôles |
| Produire chaque semaine des contenus pour quatre réseaux sociaux | Équipe d'agents | Idées, rédaction, adaptation et relecture en parallèle |
| Rédiger et vérifier une documentation de 50 pages | Équipe d'agents | Rédaction en parallèle et relecture croisée |
| Copier chaque lundi dans un tableau les réponses d'un formulaire | Automatisation à règles fixes | Toujours la même opération, rien à interpréter |

## Les familles se combinent

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « La meilleure installation IA n'utilise pas un seul logiciel. Elle en combine plusieurs. »
- « Comment les 4 familles d'IA travaillent ensemble dans une même journée. »
Message clé : les familles d'IA se combinent : un agent proactif peut lancer un agent à la demande, qui peut lui-même faire partie d'une équipe.
-->

Dans la réalité, les frontières sont floues et les familles se combinent :

- un **agent proactif** peut démarrer un **agent à la demande** pour une tâche technique (Claude Duet peut lancer Claude Code pour une tâche) ;
- une **équipe d'agents** est faite d'agents à la demande qu'une plateforme coordonne (Multica fait travailler ensemble Claude Code, Codex et d'autres) ;
- un **chatbot** qui cherche sur le web, ou qui utilise un connecteur (un module qui le relie à une autre application), fait déjà un peu le travail d'un agent ;
- une **automatisation à règles fixes** peut confier une seule de ses étapes à un modèle, par exemple résumer un mail avant de le classer ;
- et vous gardez le **chatbot** pour les questions rapides.

!!! example "Une journée type d'une gérante de boutique en ligne"
    - 7 h : son **agent proactif** lui envoie sur Telegram le résumé des commandes de la nuit et deux réclamations à traiter.
    - 9 h : elle demande à son **chatbot** de reformuler une réponse délicate à une cliente.
    - 11 h : elle confie à un **agent à la demande** la mise à jour des fiches produits du nouveau catalogue.
    - Toute la semaine : une **équipe d'agents** prépare les publications des réseaux sociaux, qu'elle valide chaque vendredi.

## Les critères qui comptent aussi

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Avant de choisir une IA, posez-vous ces questions. »
- « Le meilleur logiciel d'IA n'est pas forcément le plus puissant. »
Message clé : au-delà du besoin, le choix dépend aussi de la confidentialité, du budget, du niveau technique, de ce que vous utilisez déjà, des règles de votre employeur et de la disponibilité des offres.
-->

Une fois la famille choisie, plusieurs logiciels sont possibles. Pour les départager :

- **Confidentialité** : vos données peuvent-elles être envoyées dans le cloud d'un fournisseur ? Sinon, regardez du côté d'un logiciel installé sur une machine que vous contrôlez, ou d'un modèle installé sur votre ordinateur (voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md)).
- **Budget** : gratuit, abonnement fixe ou paiement à l'usage ? (voir [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md)).
- **Niveau technique** : une application prête à l'emploi, ou une installation à faire vous-même sur un serveur ?
- **Ce que vous utilisez déjà** : vous utilisez surtout les services de Google (Gmail, Drive) ? Gemini s'y intègre, et Antigravity utilise le même compte Google. Vous travaillez avec Microsoft 365 ? Copilot. Vous êtes déjà abonné à ChatGPT ? Codex s'utilise avec le même compte. Déjà abonné à Claude ? Claude Code aussi.
- **Au travail** : demandez ce que votre employeur autorise avant d'utiliser un logiciel d'IA avec des données de l'entreprise.
- **Disponibilité** : toutes les offres ne sont pas proposées partout, ni aux mêmes conditions. Les offres, les prix et les pays de disponibilité changent souvent : voir [Repères du moment](reperes-prix-disponibilites.md).

## La progression conseillée pour débuter

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous débutez en IA ? Voici par où commencer, et dans quel ordre. »
- « Ne commencez pas par les agents proactifs. Commencez par là. »
- « Le plan en 4 étapes pour passer de ChatGPT à une équipe d'agents. »
Message clé : commencez par un chatbot, passez à un agent à la demande sur des fichiers de test, puis à un agent proactif, et seulement ensuite aux équipes d'agents.
-->

[![Progression en quatre étapes, de gauche à droite : le chatbot, les premières semaines (écrire, comprendre, résumer, en essayer deux ou trois) ; l'agent à la demande, ensuite (Claude Code, Codex, Antigravity ou Kilo Code, sur un dossier de test, en validant chaque action) ; l'agent proactif, une fois à l'aise (un Dot dans ChatGPT, Claude Duet ou Hermes sur un serveur, en commençant par un seul rendez-vous quotidien) ; l'équipe d'agents, pour les projets ambitieux (Multica, Paperclip, avec des budgets et une validation humaine) ; à chaque étape, ajouter peu à peu les skills, la mémoire partagée, les connexions aux applications et la gestion des secrets](images/choisir-son-type-agent-ia/schema-progression-debutant.svg){ loading=lazy }](images/choisir-son-type-agent-ia/schema-progression-debutant.svg "Ouvrir le schéma en grand")

/// caption
Une marche à la fois : chaque étape prépare la suivante.
///

1. **Le chatbot (les premières semaines)** : utilisez-en un tous les jours, pour de vraies tâches. Essayez-en deux ou trois, puis gardez celui qui vous convient. Apprenez à formuler vos demandes et à vérifier les réponses (voir [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md)).
2. **L'agent à la demande (ensuite)** : installez l'un des logiciels présentés dans [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md). Confiez-lui des tâches sur un **dossier de test**, au cran 2 de l'échelle d'autonomie : il prépare, **vous validez chaque action**. Écrivez votre premier fichier d'instructions.
3. **L'agent proactif (une fois à l'aise)** : essayez un agent proactif clés en main, si votre abonnement y donne accès (un Dot dans ChatGPT, ou Claude Duet, qui a sa propre application), ou installez Hermes sur un petit serveur. Commencez par **un seul** rendez-vous utile, comme le résumé du matin. Donnez-lui d'abord des accès en lecture seule, et gardez votre validation pour tout envoi.
4. **L'équipe d'agents (pour les projets ambitieux)** : quand un projet dépasse ce qu'un agent seul peut faire, essayez Multica ou Paperclip, avec des budgets et une validation humaine.

À chaque étape, ajoutez progressivement les équipements du module « Équiper un agent » : [les skills](skills-agents-ia.md), [la mémoire partagée](memoire-partagee-agents-ia.md), [les connexions aux applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md), [la navigation web](agents-ia-navigateur-web.md) et [la gestion des secrets](secrets-agents-ia-openbao-infisical.md). Pour voir à quoi ressemble une installation complète, voir [La carte de l'atelier](carte-atelier-agents-ia.md).

## Les erreurs à éviter quand on débute

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Les erreurs que l'on fait presque tous en débutant avec les agents IA. »
- « J'ai fait toutes ces erreurs pour que vous n'ayez pas à les faire. »
Message clé : vouloir aller trop vite, donner trop d'accès ou trop d'autonomie, ne pas vérifier et multiplier les abonnements sont les erreurs les plus fréquentes.
-->

- **Brûler les étapes** : installer une équipe d'agents sans avoir compris comment travaille un agent seul.
- **Donner tous les accès d'un coup** : boîte mail, documents, banque… Commencez petit, élargissez ensuite.
- **Laisser trop d'autonomie trop tôt** : restez au cran 2 de l'échelle d'autonomie tant que vous ne connaissez pas bien l'agent.
- **Ne pas vérifier** : un agent peut annoncer « c'est fait » alors que le résultat est faux ou incomplet. Ouvrez toujours le résultat.
- **Travailler sur les fichiers originaux** : faites une copie ou une sauvegarde avant.
- **Multiplier les abonnements** : un seul, bien choisi, suffit pour débuter.
- **Courir après chaque nouveauté** : de nouveaux logiciels sortent sans cesse. Prenez-en un en main avant d'en essayer un autre.

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « La fiche à enregistrer pour ne plus choisir la mauvaise IA. »
- « 4 familles, 4 questions, 4 réponses. »
Message clé : une réponse → chatbot ; une tâche → agent à la demande ; un besoin qui revient ou une surveillance → agent proactif ; un projet à plusieurs rôles → équipe d'agents ; toujours la même opération → règle fixe.
-->

| Votre besoin | Ce qu'il faut | Pour commencer |
|---|---|---|
| Une **réponse** | Chatbot | ChatGPT, Claude, Gemini, Vibe |
| Une **tâche** à réaliser | Agent à la demande | Claude Code, Codex, Antigravity, Kilo Code |
| Un besoin qui **revient** ou une **surveillance** | Agent proactif | ChatGPT Dots, Claude Duet, Hermes, OpenClaw |
| Un **projet** à plusieurs rôles | Équipe d'agents | Multica, Paperclip |
| Toujours **la même opération**, sans rien interpréter | Automatisation à règles fixes | n8n |

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Quelle capacité chaque famille ajoute-t-elle surtout à la précédente ?
2. Vous tenez un commerce. Vous voulez qu'à chaque avis négatif laissé sur la fiche en ligne de votre établissement, une IA vous prévienne et prépare une réponse adaptée au ton de l'avis. Que choisissez-vous ?
3. Vous voulez réunir 80 fichiers de tableur en un seul tableau récapitulatif. Que choisissez-vous ?
4. Chaque lundi, il faut copier dans un tableau les commandes reçues par un formulaire en ligne. Les colonnes sont toujours les mêmes. Faut-il un agent proactif ?
5. Pourquoi ne pas utiliser une équipe d'agents pour rédiger un simple mail ?
6. Repérez les erreurs dans ce projet : « Je débute. J'installe tout de suite une équipe d'agents, je lui donne accès à ma boîte mail et à mes comptes, je la laisse agir seule sur tout, et je regarderai le résultat à la fin du mois. »

??? success "Corrigé"
    1. Le chatbot **répond** ; l'agent à la demande **agit** ; l'agent proactif **prend l'initiative** (il se met au travail à heure fixe ou quand un événement survient) ; l'équipe d'agents **se répartit le travail**.
    2. Un **agent proactif** : le travail doit partir sans vous, à chaque nouvel avis, et il faut lire l'avis pour rédiger une réponse adaptée. Si vous vouliez seulement être prévenu, la notification du service lui-même suffirait : c'est la règle de simplicité.
    3. Un **agent à la demande** : c'est une tâche précise que vous lancez vous-même, et il faut ouvrir de nombreux fichiers pour en produire un nouveau.
    4. Non. L'opération est toujours la même et ne demande aucune interprétation : une **automatisation à règles fixes** suffit. Elle est plus prévisible et moins coûteuse qu'un agent.
    5. Parce que c'est disproportionné : plus cher, plus lent, plus compliqué et plus risqué. Un chatbot suffit (règle de simplicité).
    6. Quatre erreurs. Il brûle les étapes : une équipe d'agents avant d'avoir appris à travailler avec un seul agent. Il donne tous les accès d'un coup, au lieu de commencer petit. Il laisse une autonomie complète (le cran 4 de l'échelle, réservé à un environnement de test isolé) au lieu de valider chaque action. Il ne vérifie qu'à la fin du mois, alors qu'il faut contrôler le résultat de chaque tâche.

## Ressources

- [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md) — Rappel sur la première famille
- [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md) — Rappel sur la deuxième famille, et l'échelle d'autonomie
- [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md) — Rappel sur la troisième famille
- [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md) — Rappel sur la quatrième famille
- [CNIL — Intelligence artificielle](https://www.cnil.fr/fr/intelligence-artificielle) — Repères sur l'IA et les données personnelles

Partie précédente : [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md) · Partie suivante : [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
