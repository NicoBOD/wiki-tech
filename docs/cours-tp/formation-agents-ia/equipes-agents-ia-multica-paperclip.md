---
title: "Les équipes d'agents IA : faire travailler plusieurs agents ensemble avec Multica et Paperclip"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - multi-agents
  - multica
  - paperclip
  - orchestration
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

# Les équipes d'agents IA

!!! abstract "Résumé"
    Un agent seul peut déjà beaucoup. Mais comme dans une entreprise, on obtient souvent de meilleurs résultats en **répartissant le travail** entre plusieurs spécialistes qui se relisent les uns les autres. Cet article explique pourquoi et comment faire travailler des **équipes d'agents IA**, quels rôles leur donner, comment les tickets et l'**orchestration** fonctionnent, et présente deux plateformes au code public : **Multica** (licence avec restrictions) et **Paperclip** (open source). Il montre aussi les usages concrets (développer une application, administrer des serveurs, tâches d'entreprise) et les limites à connaître.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 30 min de lecture |
| Module | Les familles d'IA du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Créer un compte sur la version hébergée de Multica et assigner un premier ticket à un agent
- Installer Multica en auto-hébergement avec Docker et y relier Claude Code ou Codex
- Installer Paperclip (npx paperclipai onboard) et créer une première « entreprise » avec deux agents
- Définir des rôles (chef de projet, développeur, relecteur) et une règle de validation humaine
- Fixer un budget par agent et observer la consommation
-->

---

## Pourquoi plusieurs agents plutôt qu'un seul ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un agent IA, c'est bien. Cinq agents IA qui travaillent ensemble, c'est une entreprise. »
- « Pourquoi un agent IA ne devrait jamais relire son propre travail. »
- « L'IA en 2026 : on ne parle plus à un assistant, on dirige une équipe. »
Message clé : répartir une tâche entre plusieurs agents spécialisés permet de mieux faire (spécialisation), de vérifier (relecture croisée) et d'aller plus vite (travail en parallèle).
-->

Un [agent avec harness](agents-ia-harness-claude-code-codex-antigravity.md) sait mener une tâche du début à la fin. Mais quand le travail est gros ou important, un agent seul a les mêmes faiblesses qu'un humain seul : il se disperse, il ne voit pas ses propres erreurs et il ne peut faire qu'une chose à la fois.

Une équipe d'agents apporte trois avantages :

| Avantage | Explication | Exemple |
|---|---|---|
| **La spécialisation** | Chaque agent a un rôle, des consignes et des outils adaptés | Un agent rédige, un autre vérifie l'orthographe et le ton |
| **La relecture croisée** | Un agent vérifie le travail d'un autre, avec un regard neuf | Le relecteur trouve le bug que le développeur n'a pas vu |
| **Le parallélisme** | Plusieurs agents travaillent en même temps | Trois agents écrivent trois chapitres simultanément |

!!! info "Analogie"
    Vous pourriez demander à un seul artisan de construire toute votre maison. Mais avec un maçon, un électricien, un plombier et un chef de chantier qui contrôle, le travail est plus rapide et mieux vérifié. Une équipe d'agents, c'est la même logique.

## Les rôles typiques d'une équipe d'agents

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Voici l'organigramme de mon entreprise. Il n'y a que des IA. »
- « Chef de projet, développeur, relecteur : les postes d'une équipe d'agents. »
- « On recrute des agents IA comme on recrute des salariés ? Presque. »
Message clé : dans une équipe d'agents, chaque agent occupe un poste précis (chef de projet, développeur, relecteur, administrateur, rédacteur…) avec ses propres consignes.
-->

Un **rôle**, c'est simplement un agent à qui l'on a donné des **consignes spécifiques**, éventuellement un modèle et des outils différents. Les rôles les plus courants :

| Rôle | Ce qu'il fait |
|---|---|
| **Chef de projet / architecte** | Analyse la demande, découpe le travail, rédige une spécification, répartit les tâches |
| **Développeur / réalisateur** | Fait le travail concret : code, document, configuration |
| **Relecteur** | Vérifie la qualité, le respect des consignes, les erreurs |
| **Testeur** | Vérifie que ça fonctionne réellement (lance les tests, essaie le site) |
| **Administrateur système** | Installe, met à jour et surveille les serveurs |
| **Rédacteur / marketing** | Produit des articles, des publications, des newsletters |
| **Support** | Répond aux demandes des clients, trie les tickets |
| **Commercial** | Prépare des propositions, relance des prospects |

![Organigramme : en haut, vous, l'humain, qui fixez objectifs et budget et validez ; en dessous, un agent directeur qui découpe et répartit le travail ; puis trois équipes : technique (développeur, testeur, admin système), marketing (rédacteur, réseaux sociaux, veille) et support (réponse clients, facturation) ; sur le côté, la plateforme Multica ou Paperclip fournit le tableau de tickets, les budgets, l'historique des actions et les réveils planifiés](images/equipes-agents-ia-multica-paperclip/schema-organigramme-agents.svg){ loading=lazy }

/// caption
Une équipe d'agents s'organise comme une entreprise, avec un humain au sommet.
///

## Les tickets : comment on confie du travail à une équipe

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Je ne parle plus à mes agents IA. Je leur crée des tickets. »
- « Le ticket : l'outil des développeurs qui devient l'outil de tous. »
- « Comment donner du travail à 5 agents IA sans perdre le fil. »
Message clé : dans une équipe d'agents, chaque demande est un ticket qui décrit le travail, passe de rôle en rôle et garde la trace de tout ce qui a été fait.
-->

Quand plusieurs agents travaillent ensemble, on ne peut plus tout gérer dans une conversation. On utilise des **tickets** (on dit aussi *issues* ou tâches) : de petites fiches, comme dans un outil de gestion de projet type Trello.

Un ticket contient :

- **le besoin** : « Ajouter un formulaire de contact sur le site » ;
- **le responsable** du moment (tel agent, ou vous) ;
- **le statut** : à faire, en cours, en revue, bloqué, terminé ;
- **l'historique** : chaque agent y note ce qu'il a fait, ses questions, ses résultats.

Vous voyez ainsi à tout moment qui fait quoi, où en est chaque tâche, et pourquoi telle décision a été prise.

## L'orchestration : le chef d'orchestre

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Qui dit aux agents IA quoi faire et dans quel ordre ? »
- « L'orchestration, le mot compliqué pour une idée simple. »
- « Sans chef d'orchestre, 10 agents IA font n'importe quoi. »
Message clé : l'orchestration consiste à coordonner les agents : qui fait quoi, dans quel ordre, avec quelles règles, et quand rendre la main à l'humain.
-->

L'**orchestration**, c'est la coordination de l'équipe : comme un chef d'orchestre qui indique à chaque musicien quand jouer.

Elle décide :

- **dans quel ordre** les agents interviennent (spécification, réalisation, relecture…) ;
- **à qui** confier chaque ticket (souvent, un agent chef répartit le travail) ;
- **quand** les agents se réveillent (à chaque nouveau ticket, ou à intervalles réguliers) ;
- **combien d'essais** sont permis avant de déclarer un ticket bloqué ;
- **quand** l'humain doit intervenir.

Les plateformes d'orchestration ne créent pas les agents : elles **pilotent des agents existants** comme Claude Code, Codex, Gemini CLI, OpenCode ou Hermes. Ce sont des sortes de **chefs de chantier** pour les agents présentés dans les articles précédents.

## Le parcours d'une tâche, du ticket à la livraison

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Suivez un ticket de A à Z dans une équipe d'agents IA. »
- « Spec, build, review : les trois mots d'une équipe d'agents. »
- « Pourquoi le dernier mot revient toujours à l'humain. »
Message clé : un ticket passe du chef de projet au réalisateur puis au relecteur ; les erreurs repartent en correction, et l'humain valide avant la livraison.
-->

![Schéma du parcours d'une tâche : vous créez un ticket ; l'agent chef de projet rédige la spécification ; l'agent développeur fait le travail ; l'agent relecteur vérifie et teste ; s'il trouve un problème, le travail repart en correction avec un nombre d'essais limité ; si l'équipe bloque, le ticket vous revient avec une explication ; quand tout est bon, vous validez puis le travail est livré ; outils : Multica, Paperclip ; agents utilisés : Claude Code, Codex, Gemini CLI, OpenCode, Hermes](images/equipes-agents-ia-multica-paperclip/schema-pipeline-equipe-agents.svg){ loading=lazy }

/// caption
Spécification, réalisation, relecture, validation humaine, livraison.
///

1. **Vous créez le ticket** avec votre besoin, en français, sans jargon.
2. **L'agent chef de projet** le précise : il rédige une **spécification** (on dit souvent *spec*), c'est-à-dire la description exacte de ce qu'il faut faire et de comment vérifier que c'est réussi.
3. **L'agent réalisateur** fait le travail en suivant la spécification.
4. **L'agent relecteur** vérifie. S'il trouve un problème, il renvoie le ticket avec ses remarques. Après un nombre d'essais limité (par exemple trois), le ticket est déclaré **bloqué** et vous revient.
5. **Vous validez** (ou un agent valide automatiquement, si vous l'avez autorisé pour ce type de tâche).
6. **Le travail est livré** : publié, déployé, envoyé.

## Multica : des agents qui travaillent comme des coéquipiers

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Assignez un ticket à Claude Code comme à un collègue. »
- « Multica : le tableau de bord pour diriger une équipe d'agents IA. »
- « Code public, gratuit en auto-hébergement, et compatible avec presque tous les agents de code. »
Message clé : Multica est une plateforme au code public où l'on assigne des tickets à des agents de code comme à des collègues, en suivant leur travail dans un tableau de bord.
-->

| | |
|---|---|
| **Type** | Plateforme au **code source public** (licence dérivée d'Apache 2.0, avec des restrictions : on ne peut pas la proposer comme service en ligne à d'autres sans licence commerciale, ni retirer son nom et son logo). Gratuite en auto-hébergement pour votre propre organisation |
| **Principe** | Assigner des tickets à des agents comme à des collègues |
| **Agents compatibles** | Claude Code, Codex, GitHub Copilot CLI, OpenCode, Hermes, Gemini CLI, Grok Build (ex-Cursor), et d'autres |
| **Hébergement** | Version hébergée en ligne, ou **auto-hébergée** (avec Docker) |
| **Où tournent les agents** | Un petit programme (un *démon*) exécute les tâches sur votre machine ou sur un serveur cloud |

Ce que propose **Multica** :

- un **tableau de tickets** où chaque agent apparaît comme un membre de l'équipe ;
- le **suivi de l'exécution** : vous voyez ce que fait chaque agent en temps réel ;
- la **réutilisation des [skills](skills-agents-ia.md)** entre agents ;
- les **Squads** : un groupe d'agents (et éventuellement de personnes) dirigé par un **agent chef** qui distribue le travail au bon membre ;
- les **Autopilots** : du travail récurrent programmé (tous les jours, toutes les semaines) ou déclenché par un événement extérieur ;
- des **espaces de travail** séparés, chacun avec ses agents et ses tickets.

## Paperclip : une « entreprise » d'agents

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Une entreprise sans aucun salarié humain ? C'est la promesse de Paperclip. »
- « Organigramme, budgets, objectifs… pour des agents IA. »
- « Zéro humain ? Pas si vite. »
Message clé : Paperclip est une plateforme open source qui organise des agents en entreprise (organigramme, postes, budgets, objectifs), avec une validation humaine aux moments clés.
-->

| | |
|---|---|
| **Type** | Plateforme **open source** (licence MIT), lancée en mars 2026 |
| **Principe** | Organiser des agents comme une entreprise |
| **Agents compatibles** | Des agents existants, comme Claude Code, Codex ou OpenClaw |
| **Hébergement** | **Auto-hébergé** : un programme serveur et un tableau de bord web, à installer sur votre ordinateur ou sur un serveur |

**Paperclip** se présente comme un outil d'« orchestration pour entreprises zéro humain ». Concrètement, il permet de définir :

- un **organigramme** avec des postes (directeur, développeur, marketing…) ;
- des **objectifs** pour l'entreprise et chaque équipe ;
- des **budgets** pour limiter les dépenses de chaque agent ;
- le **suivi des tâches** et un **journal d'audit** de toutes les actions.

Les agents fonctionnent par **heartbeats** (« battements de cœur ») : ils se **réveillent à intervalles réguliers**, consultent leur liste de tâches, agissent, puis se rendorment. Comme un agent ne garde pas de souvenir d'une session à l'autre, c'est sa liste de tâches et l'historique conservés par Paperclip qui lui permettent, à chaque réveil, de reprendre là où il en était.

!!! warning "« Zéro humain » : à prendre avec recul"
    Le slogan est ambitieux. En pratique, Paperclip prévoit des **validations humaines aux points critiques**, et il est fortement recommandé de les garder. Une entreprise sans aucun contrôle humain reste aujourd'hui un objectif, pas une réalité.

!!! tip "Pour aller plus loin"
    Le wiki contient un retour d'expérience technique sur le [déploiement de Paperclip derrière Cosmos Server](../../ia/deploiement-paperclip-dans-cosmos-server.md).

## Multica ou Paperclip ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Multica ou Paperclip : lequel pour votre équipe d'agents ? »
- « Tableau de tickets ou organigramme d'entreprise ? »
Message clé : Multica est centré sur les tickets et les agents de code comme coéquipiers ; Paperclip sur l'organisation d'une entreprise d'agents avec objectifs et budgets.
-->

| | Multica | Paperclip |
|---|---|---|
| **Idée centrale** | Les agents sont des coéquipiers à qui l'on assigne des tickets | Les agents forment une entreprise avec un organigramme |
| **Point fort** | Suivi précis des tickets, nombreux agents de code compatibles | Objectifs, budgets, postes, journal d'audit |
| **Rythme de travail** | À chaque ticket, ou planifié (Autopilots) | Réveils réguliers (heartbeats) |
| **Hébergement** | Hébergé en ligne ou auto-hébergé | Auto-hébergé |
| **Open source** | Code public, licence avec restrictions | Oui (MIT) |
| **Idéal pour** | Développement, maintenance, tâches techniques | Expérimenter une organisation complète d'agents |

## Usage concret : développer une application

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « J'ai décrit une appli. Une équipe d'agents IA l'a construite. »
- « Développer une application avec une équipe d'IA : comment ça se passe vraiment. »
- « Le développeur de demain dirige des agents. »
Message clé : une équipe d'agents peut concevoir, coder, tester et publier une application, l'humain décrivant le besoin et validant les étapes.
-->

!!! example "Exemple : une application de prise de rendez-vous pour un salon de coiffure"
    - **Vous** créez le ticket : « Une page web où les clientes choisissent une prestation et un créneau, avec confirmation par e-mail. »
    - **L'agent architecte** choisit la technologie, découpe en tickets : page de réservation, gestion des créneaux, e-mails, page d'administration.
    - **Des agents développeurs** réalisent les tickets **en parallèle**.
    - **L'agent testeur** essaie de réserver, d'annuler, de réserver deux fois le même créneau.
    - **L'agent relecteur** vérifie la qualité et la sécurité.
    - **Vous** testez la version finale et validez la mise en ligne.

## Usage concret : administrer des systèmes informatiques

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Mes serveurs sont surveillés la nuit. Par des agents IA. »
- « Les mises à jour de 20 serveurs, faites pendant que vous dormez. »
- « L'administrateur système IA : jusqu'où peut-on le laisser faire ? »
Message clé : une équipe d'agents peut surveiller, mettre à jour et dépanner des serveurs, à condition de garder la validation humaine pour les opérations risquées.
-->

Les équipes d'agents sont aussi utilisées pour l'**administration système** :

- **surveillance** : un agent vérifie chaque heure que les sites répondent et que les disques ne sont pas pleins ;
- **mises à jour** : un agent prépare les mises à jour, un autre les teste sur une machine de test, l'humain valide avant la production ;
- **dépannage** : quand une alerte se déclenche, un agent analyse les journaux, propose un diagnostic et une correction ;
- **sauvegardes** : un agent vérifie chaque matin que les sauvegardes de la nuit ont réussi et sont restaurables ;
- **documentation** : un agent tient à jour la documentation de l'infrastructure.

!!! danger "Prudence en production"
    Un agent qui se trompe sur un serveur peut couper un service pour tous les utilisateurs. Pour les actions risquées (redémarrer, supprimer, modifier un pare-feu), gardez **toujours** une validation humaine et prévoyez une **sauvegarde** avant toute intervention.

## Usage concret : les tâches d'entreprise

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Pas besoin d'être développeur pour avoir une équipe d'agents IA. »
- « Veille, contenu, support client : la petite entreprise augmentée. »
- « Une équipe d'agents pour une boutique de 3 personnes ? Oui. »
Message clé : les équipes d'agents servent à toutes les tâches d'entreprise répétitives : veille, création de contenu, support client, administratif.
-->

Les équipes d'agents ne sont pas réservées à l'informatique :

- **Veille** : un agent surveille l'actualité du secteur, un autre en fait une synthèse hebdomadaire.
- **Contenu** : un agent propose des sujets, un autre rédige, un troisième relit et adapte pour chaque réseau social ; vous validez avant publication.
- **Support client** : un agent trie les demandes, un autre prépare les réponses, les cas délicats vous sont transmis.
- **Administratif** : un agent extrait les données des factures reçues, un autre prépare le tableau pour le comptable.
- **Commercial** : un agent prépare les propositions à partir de vos notes de rendez-vous, un autre programme les relances.

## Les limites : coût, erreurs en cascade, garde-fous

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Mes agents IA ont dépensé 80 € en une nuit. Voici pourquoi. »
- « Quand un agent se trompe, les autres peuvent amplifier l'erreur. »
- « Les 4 garde-fous indispensables pour une équipe d'agents. »
Message clé : une équipe d'agents coûte plus cher qu'un agent seul et peut amplifier les erreurs ; budgets, limites d'essais, relecture et validation humaine sont indispensables.
-->

Plus d'agents, c'est aussi plus de risques :

- **Le coût** : chaque agent consomme des tokens (l'unité de facturation des modèles). Une équipe qui tourne en boucle peut faire grimper la facture, surtout en paiement à l'usage (voir [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md)).
- **Les erreurs en cascade** : si le chef de projet comprend mal la demande, toute l'équipe travaille dans la mauvaise direction, avec beaucoup d'assurance.
- **Les boucles** : deux agents qui se renvoient indéfiniment un ticket (« corrige ça », « voilà », « non, corrige encore »).
- **La complexité** : plus l'organisation est grande, plus il est difficile de comprendre ce qui s'est passé.

!!! tip "Les garde-fous indispensables"
    - un **budget** par agent ou par projet ;
    - un **nombre maximal d'essais** avant de déclarer un ticket bloqué ;
    - une **relecture** systématique par un autre agent ;
    - une **validation humaine** avant toute livraison ou action risquée ;
    - un **historique** complet pour comprendre après coup.

Plus de détails dans [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## Les autres outils pour faire travailler des agents ensemble

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « CrewAI, LangGraph, n8n… les autres façons de créer une équipe d'agents. »
- « Pas de code ou beaucoup de code : choisissez votre outil multi-agents. »
Message clé : au-delà de Multica et Paperclip, d'autres outils permettent de créer des équipes d'agents, du plus visuel (n8n) au plus technique (CrewAI, LangGraph).
-->

| Outil | Type | Pour qui |
|---|---|---|
| **CrewAI** | Bibliothèque Python open source pour créer des équipes d'agents avec des rôles | Personnes à l'aise avec un peu de code — voir le tutoriel [Créer une équipe d'agents avec CrewAI et Ollama](../../ia/creer-agents-autonomes-crewai-ollama.md) |
| **LangGraph** | Bibliothèque open source pour décrire des enchaînements d'agents sous forme de graphe | Développeurs |
| **Microsoft Agent Framework** | Cadre de Microsoft pour les systèmes multi-agents, successeur d'AutoGen | Développeurs, entreprises |
| **n8n** | Outil d'automatisation visuel, avec des blocs « agent IA » | Débutants et automaticiens — voir [Les bases de n8n](../../automatisation/bases-n8n.md) |
| **Dify** | Plateforme visuelle pour créer des applications et agents IA | Débutants à intermédiaires — voir [Déployer Dify en local](../../ia/deployer-dify-local-docker.md) |
| **Sous-agents** | Certains agents, comme Claude Code, savent lancer eux-mêmes des sous-agents en parallèle ; le Gestionnaire d'agents d'Antigravity permet de lancer et suivre plusieurs agents à la fois | Utilisateurs de ces outils |

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Les équipes d'agents IA résumées en une image. »
- « Rôles, tickets, orchestration, validation : la fiche à garder. »
Message clé : une équipe d'agents = des rôles spécialisés + des tickets + une orchestration + des garde-fous, avec l'humain qui fixe les objectifs et valide.
-->

| Notion | À retenir |
|---|---|
| Équipe d'agents | Plusieurs agents spécialisés qui se répartissent et vérifient le travail |
| Rôle | Un agent avec des consignes, un modèle et des outils propres |
| Ticket | Fiche qui décrit une tâche, son responsable, son statut et son historique |
| Orchestration | Coordination : qui fait quoi, dans quel ordre, avec quelles règles |
| Spécification | Description précise de ce qu'il faut faire et de comment vérifier le résultat |
| Multica | Code public (licence avec restrictions), tickets assignés à des agents de code, hébergé ou auto-hébergé |
| Paperclip | Open source, entreprise d'agents (organigramme, budgets, heartbeats), auto-hébergé |
| Garde-fous | Budget, limite d'essais, relecture, validation humaine, historique |

## Glossaire

Équipe d'agents (système multi-agents)
:   Ensemble d'agents IA aux rôles différents qui collaborent sur un même objectif.

Orchestration
:   Coordination de plusieurs agents : répartition des tâches, ordre d'intervention, règles et moments de validation humaine.

Ticket (*issue*)
:   Fiche décrivant une tâche à faire, avec son responsable, son statut et l'historique des échanges.

Spécification (*spec*)
:   Description précise de ce qu'il faut réaliser et des critères qui permettent de vérifier que c'est réussi.

Relecture (*review*)
:   Vérification du travail d'un agent par un autre agent ou par un humain.

Heartbeat
:   Réveil planifié d'un agent, qui consulte alors sa liste de tâches et agit.

Validation humaine
:   Étape où une personne approuve (ou refuse) le travail ou l'action proposée par les agents.

Les principaux termes de la formation sont réunis dans [le glossaire complet](glossaire-ia.md).

## Questions de révision

1. Citez les trois avantages d'une équipe d'agents par rapport à un agent seul.
2. À quoi sert un ticket dans une équipe d'agents ?
3. Multica et Paperclip créent-ils leurs propres agents ? Expliquez.
4. Que se passe-t-il quand l'agent relecteur trouve un problème ? Et si le problème persiste ?
5. Citez trois garde-fous à mettre en place avant de laisser une équipe d'agents travailler seule.

??? success "Corrigé"
    1. La **spécialisation** (chaque agent a un rôle adapté), la **relecture croisée** (un agent vérifie le travail d'un autre) et le **parallélisme** (plusieurs agents travaillent en même temps).
    2. À décrire une tâche, désigner son responsable, suivre son statut (à faire, en cours, en revue, bloqué, terminé) et garder l'historique de tout ce qui a été fait.
    3. Non. Ce sont des plateformes d'**orchestration** : elles pilotent des agents existants comme Claude Code, Codex, OpenCode, Hermes ou OpenClaw. Elles fournissent les tickets, les rôles, les règles et le suivi.
    4. Le ticket repart vers l'agent réalisateur avec les remarques. Après un nombre d'essais limité, il est déclaré **bloqué** et revient à l'humain avec une explication.
    5. Par exemple : un budget par agent, un nombre maximal d'essais, une relecture systématique, une validation humaine avant livraison ou action risquée, un historique complet.

## Ressources

- [Multica — GitHub](https://github.com/multica-ai/multica) — Code source et documentation
- [Paperclip — documentation](https://paperclip.ing/docs) — Documentation officielle
- [CrewAI](https://www.crewai.com/) — Bibliothèque open source d'équipes d'agents
- [LangGraph](https://www.langchain.com/langgraph) — Bibliothèque d'orchestration d'agents
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) — Cadre multi-agents de Microsoft
- [n8n](https://n8n.io/) — Outil d'automatisation visuel avec agents IA
