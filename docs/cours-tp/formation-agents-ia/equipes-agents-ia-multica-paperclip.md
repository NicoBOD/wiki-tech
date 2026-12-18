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
  - ruflo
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
    Un seul agent suffit à la plupart des besoins ; cette page décrit l'étape d'après. Quand un travail est gros ou important, on peut le **répartir** entre plusieurs agents spécialisés, qui se relisent les uns les autres. La page explique pourquoi, présente les rôles, les **tickets** et l'**orchestration**, puis quatre façons de faire travailler plusieurs agents : les **sous-agents** de votre harness, la surcouche **ruflo**, et les plateformes **Multica** et **Paperclip**. Elle montre des usages concrets et les limites à connaître.

    À la fin, vous saurez distinguer ces quatre façons, et quels garde-fous poser avant de laisser une équipe travailler.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 25 min de lecture |
| Module | Module 2, « Les agents », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-17 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Demander à un agent à la demande de lancer des sous-agents sur une tâche découpable, et comparer avec un agent seul
- Créer un compte sur la version hébergée de Multica et assigner un premier ticket à un agent
- Installer Multica en auto-hébergement avec Docker et y relier Claude Code ou Codex
- Installer Paperclip (npx paperclipai onboard) et créer une première « entreprise » avec deux agents
- Installer ruflo dans un dossier de test, lancer un essaim sur une petite tâche et suivre le travail dans la console
- Définir des rôles (chef de projet, développeur, relecteur) et une règle de validation humaine
- Fixer un budget par agent et observer la consommation
-->

---

## Pourquoi plusieurs agents plutôt qu'un seul ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un agent IA, c'est bien. Cinq agents IA qui travaillent ensemble, c'est une entreprise. »
- « Pourquoi un agent IA ne devrait pas relire seul son propre travail. »
- « On ne parle plus à un assistant, on dirige une équipe. »
Message clé : un seul agent suffit le plus souvent ; répartir un gros travail entre plusieurs agents spécialisés permet de mieux faire (spécialisation), de vérifier (relecture croisée) et d'aller plus vite (travail en parallèle).
-->

Un [agent à la demande](agents-ia-harness-claude-code-codex-antigravity.md) sait mener une tâche du début à la fin. **Un seul agent suffit à la plupart des besoins.** Mais sur un long travail, un agent seul montre trois faiblesses : il perd des instructions en route, il relit mal ce qu'il a lui-même produit, et il ne fait qu'une chose à la fois. La première vient de son **contexte**, c'est-à-dire de ce que le modèle lit à cet instant : quand il est plein, le début de la session est résumé, et des instructions se perdent.

Une équipe d'agents apporte trois avantages :

| Avantage | Explication | Exemple |
|---|---|---|
| **La spécialisation** | Chaque agent a un rôle, des instructions et des outils adaptés | Un agent rédige, un autre vérifie l'orthographe et le ton |
| **La relecture croisée** | Un agent vérifie le travail d'un autre : il ne lit que le résultat, avec un contexte neuf | Le relecteur trouve l'erreur que le rédacteur n'a pas vue |
| **Le parallélisme** | Plusieurs agents travaillent en même temps | Trois agents écrivent trois chapitres simultanément |

La relecture croisée a une limite. Deux agents branchés sur le même modèle ont les mêmes points faibles : ce que l'un n'a pas vu, l'autre peut ne pas le voir non plus. Donner au relecteur un autre modèle aide un peu. Dans tous les cas, **la relecture finale reste la vôtre**.

!!! info "Analogie"
    Vous pourriez demander à un seul artisan de construire toute votre maison. Avec un maçon, un électricien, un plombier et quelqu'un qui contrôle le chantier, le travail avance plus vite et il est mieux vérifié. Une équipe d'agents suit la même logique.

## Les rôles typiques d'une équipe d'agents

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Voici l'organigramme de mon entreprise. Il n'y a que des IA. »
- « Chef de projet, développeur, relecteur : les postes d'une équipe d'agents. »
- « On recrute des agents IA comme on recrute des salariés ? Presque. »
Message clé : dans une équipe d'agents, chaque agent occupe un poste précis (chef de projet, développeur, relecteur, administrateur, rédacteur…) avec ses propres instructions.
-->

Un **rôle**, c'est un agent à qui l'on a donné des **instructions propres**, et parfois un modèle et des outils différents. Les rôles les plus courants :

| Rôle | Ce qu'il fait |
|---|---|
| **Agent chef** (chef de projet, architecte) | Analyse la demande, découpe le travail, rédige une **spécification** (la description précise de ce qu'il faut faire), répartit les tâches |
| **Développeur / réalisateur** | Fait le travail concret : un programme, un document, un réglage |
| **Relecteur** | Vérifie la qualité, le respect des instructions, les erreurs |
| **Testeur** | Vérifie que le résultat fonctionne réellement (il essaie le site, il lance les vérifications prévues) |
| **Administrateur système** | Installe, met à jour et surveille les serveurs (des ordinateurs allumés en permanence, qui font tourner des sites et des applications) |
| **Rédacteur / marketing** | Produit des articles, des publications, des lettres d'information |
| **Support** | Trie les demandes des clients et prépare les réponses |
| **Commercial** | Prépare des propositions, relance des prospects |

[![Organigramme : en haut, vous, l'humain, qui fixez objectifs et budget et validez ; en dessous, un agent chef qui découpe et répartit le travail ; puis trois équipes : technique (développeur, testeur, admin système), marketing (rédacteur, réseaux sociaux, veille) et support (réponse clients, facturation) ; sur le côté, la plateforme Multica ou Paperclip fournit le tableau de tickets, les budgets, l'historique des actions et les réveils planifiés](images/equipes-agents-ia-multica-paperclip/schema-organigramme-agents.svg){ loading=lazy }](images/equipes-agents-ia-multica-paperclip/schema-organigramme-agents.svg "Ouvrir le schéma en grand")

/// caption
Une équipe d'agents s'organise comme une entreprise, avec un humain au sommet.
///

## Les sous-agents : une équipe dans une seule session

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre agent IA sait déjà déléguer. Vous ne lui avez juste jamais demandé. »
- « Les sous-agents : la mini-équipe cachée dans Claude Code. »
- « Avant d'installer une plateforme, essayez ça. »
Message clé : un sous-agent est un agent que l'agent principal lance lui-même pour une sous-tâche, dans la même session ; c'est la forme d'équipe la plus simple, sans rien installer.
-->

La façon la plus simple de faire travailler plusieurs agents ne demande rien à installer : elle se trouve déjà dans votre harness (le programme qui exécute ce que le modèle décide, comme Claude Code).

Un **sous-agent** est un agent que l'agent principal lance lui-même pour une sous-tâche, dans la même session (la même séance de travail avec l'agent). Il travaille avec son propre contexte, rend un résumé à l'agent principal, puis s'arrête.

!!! example "Exemple concret"
    Vous demandez à votre agent de vérifier quarante fiches produits. Il lance quatre sous-agents, dix fiches chacun, en même temps. Chacun lui rend la liste des erreurs trouvées. L'agent principal rassemble les quatre listes et vous répond.

Les sous-agents ont deux intérêts :

- le travail se fait **en parallèle** ;
- le contexte de l'agent principal **se remplit moins vite**, puisqu'il ne reçoit que des résumés (voir « Le contexte se remplit » dans [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md)).

Ils ont aussi trois limites :

- vous ne voyez que **le résumé** : si un sous-agent s'est trompé, son erreur s'y retrouve, écrite sur le même ton que le reste ;
- **rien ne reste** après la session, sauf ce que les agents ont écrit dans des fichiers : pas de tableau de suivi, pas d'historique ;
- chaque sous-agent **consomme** des tokens (les morceaux de texte qui mesurent l'usage d'un modèle) : quatre sous-agents coûtent plus cher qu'un seul agent.

Plusieurs harness savent lancer des sous-agents, dont Claude Code. D'autres permettent de lancer et de suivre plusieurs agents côte à côte : c'est le rôle de l'application d'Antigravity.

## Les tickets : comment on confie du travail à une équipe

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Je ne parle plus à mes agents IA. Je leur crée des tickets. »
- « Le ticket : la fiche des développeurs qui sert maintenant à tout le monde. »
- « Comment donner du travail à 5 agents IA sans perdre le fil. »
Message clé : dans une équipe d'agents, chaque demande est un ticket qui décrit le travail, passe de rôle en rôle et garde la trace de tout ce qui a été fait.
-->

Les sous-agents vivent le temps d'une session. Pour un travail qui dure des jours, avec plusieurs agents et parfois plusieurs personnes, on ne peut plus tout suivre dans une conversation. On utilise alors des **tickets** (on dit aussi *issues* ou tâches) : de petites fiches, comme sur un tableau d'affichage.

Un ticket contient :

- **le besoin** : « Ajouter un formulaire de contact sur le site » ;
- **le responsable** du moment (tel agent, ou vous) ;
- **le statut** : à faire, en cours, en revue, bloqué, terminé ;
- **l'historique** : chaque agent y note ce qu'il a fait, ses questions, ses résultats.

Vous voyez ainsi à tout moment qui fait quoi, où en est chaque tâche, et pourquoi telle décision a été prise.

## L'orchestration : la plateforme et l'agent chef

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Qui dit aux agents IA quoi faire et dans quel ordre ? »
- « L'orchestration, le mot compliqué pour une idée simple. »
- « La plateforme tient le bureau. L'agent chef distribue le travail. Ne les confondez pas. »
Message clé : l'orchestration consiste à coordonner les agents ; la plateforme fournit le bureau et ses règles (tickets, réveils, budgets), l'agent chef répartit le travail, et l'humain garde la main.
-->

L'**orchestration**, c'est la coordination de l'équipe : qui fait quoi, dans quel ordre, avec quelles règles. Deux acteurs se la partagent, et on les confond facilement.

| | La plateforme | L'agent chef |
|---|---|---|
| **Ce que c'est** | Un logiciel classique, qui ne contient pas de modèle | Un agent comme les autres (un modèle et son harness), à qui l'on a donné ce rôle |
| **L'image** | Le bureau et ses règles : le tableau de tickets, l'horloge, les budgets | Celui qui répartit le travail |
| **Son travail** | Elle range les tickets, réveille les agents, compte les dépenses, garde l'historique | Il lit la demande, la découpe et confie chaque morceau au bon agent |
| **Les erreurs** | Elle applique ses règles, de la même façon à chaque fois | Il peut se tromper, comme tout agent : s'il comprend mal la demande, toute l'équipe part dans la mauvaise direction |

En pratique : les règles qui doivent tenir à coup sûr (un budget, un nombre d'essais, une validation obligatoire) se règlent dans la plateforme. On ne compte pas sur l'agent chef pour les faire respecter.

Ces règles fixent :

- **dans quel ordre** les agents interviennent (spécification, réalisation, relecture…) ;
- **à qui** revient chaque ticket (à l'agent que vous désignez, ou à celui que l'agent chef choisit) ;
- **quand** les agents se réveillent : à chaque nouveau ticket, ou à heure fixe. C'est le mécanisme du déclencheur, expliqué dans [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md) ;
- **combien d'essais** sont permis avant de déclarer un ticket bloqué ;
- **quand** l'humain doit intervenir.

Les plateformes ne fabriquent pas les agents : elles **font travailler des agents existants**. Elles pilotent les harness présentés dans les pages précédentes, comme Claude Code, Codex, Antigravity, OpenCode ou Hermes, chacun branché sur son modèle.

## Le parcours d'une tâche, du ticket à la livraison

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Suivez un ticket de A à Z dans une équipe d'agents IA. »
- « Spec, build, review : les trois mots d'une équipe d'agents. »
- « Pourquoi le dernier mot revient à l'humain. »
Message clé : un ticket passe du chef de projet au réalisateur puis au relecteur ; les erreurs repartent en correction, et l'humain valide avant la livraison.
-->

[![Schéma du parcours d'une tâche : vous créez un ticket ; l'agent chef de projet rédige la spécification ; l'agent développeur fait le travail ; l'agent relecteur vérifie et teste ; s'il trouve un problème, le travail repart en correction avec un nombre d'essais limité ; si l'équipe bloque, le ticket vous revient avec une explication ; quand tout est bon, vous validez puis le travail est livré ; plateformes : Multica, Paperclip ; agents utilisés : Claude Code, Codex, Antigravity, OpenCode, Hermes](images/equipes-agents-ia-multica-paperclip/schema-pipeline-equipe-agents.svg){ loading=lazy }](images/equipes-agents-ia-multica-paperclip/schema-pipeline-equipe-agents.svg "Ouvrir le schéma en grand")

/// caption
Spécification, réalisation, relecture, validation humaine, livraison.
///

1. **Vous créez le ticket** avec votre besoin, en français, sans jargon.
2. **L'agent chef**, dans son rôle de chef de projet, le précise : il rédige une **spécification** (on dit souvent *spec*), c'est-à-dire la description exacte de ce qu'il faut faire et de la façon de vérifier que c'est réussi.
3. **L'agent réalisateur** fait le travail en suivant la spécification.
4. **L'agent relecteur** vérifie. S'il trouve un problème, il renvoie le ticket avec ses remarques. Après un nombre d'essais limité (par exemple trois), le ticket est déclaré **bloqué** et vous revient.
5. **Vous validez.** Vous pouvez aussi autoriser un agent à valider à votre place, pour un type de tâche peu risqué et facile à annuler.
6. **Le travail est livré** : publié, mis en ligne, envoyé.

## Multica : des agents qui travaillent comme des coéquipiers

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Assignez un ticket à Claude Code comme à un collègue. »
- « Multica : le tableau de bord pour diriger une équipe d'agents IA. »
- « Code public, à installer chez soi, et compatible avec beaucoup d'agents à la demande. »
Message clé : Multica est une plateforme au code public où l'on assigne des tickets à des agents à la demande comme à des collègues, en suivant leur travail dans un tableau de bord.
-->

| Caractéristique | Détail |
|---|---|
| **Type** | Plateforme au **code public**, sous une licence avec restrictions |
| **Principe** | Assigner des tickets à des agents comme à des collègues |
| **Agents compatibles** | Claude Code, Codex, Antigravity, GitHub Copilot CLI, OpenCode, Hermes, OpenClaw, Grok Build (ex-Cursor), et d'autres |
| **Hébergement** | Version en ligne, tenue par l'éditeur, ou **auto-hébergement** : vous installez la plateforme sur une machine que vous contrôlez. Une application de bureau existe aussi |
| **Où travaillent les agents** | Sur les machines que vous reliez à la plateforme : votre ordinateur, ou un serveur. Un petit programme installé sur la machine y lance les agents. Les harness doivent déjà s'y trouver, connectés à leur compte |

« Code public, licence avec restrictions » : vous pouvez lire le code de Multica et l'installer chez vous pour votre propre organisation, mais sa licence interdit certains usages commerciaux. Ce n'est donc pas de l'open source au sens strict. La différence est expliquée dans [Qui fait quoi en IA ?](qui-fait-quoi-anthropic-openai-google-open-source.md).

Ce que propose **Multica** :

- un **tableau de tickets** où chaque agent apparaît comme un membre de l'équipe : on lui assigne un ticket comme à un collègue ;
- un **journal d'exécution** : chaque action de l'agent, chaque commande (un ordre écrit donné à l'ordinateur), chaque erreur est enregistrée et peut être relue ;
- une **relecture avant livraison** : le travail terminé arrive « en revue », et c'est vous qui décidez de ce qui est livré ;
- la **réutilisation des [skills](skills-agents-ia.md)** (des fiches de savoir-faire) entre agents ;
- un **agent chef** : dans une équipe d'agents et de personnes (Multica l'appelle une *Squad*), il confie chaque ticket au bon membre ;
- du **travail programmé** (les *Autopilots*) : lancé à heure fixe, ou déclenché par un événement extérieur ;
- le **coût** de chaque exécution, par agent et par ticket ;
- des **espaces de travail** séparés, chacun avec ses agents et ses tickets.

La documentation de Multica dit elle-même à qui la plateforme ne s'adresse pas : une personne seule, qui lance quelques agents côte à côte, n'en a sans doute pas besoin. Elle prend son intérêt quand plusieurs personnes partagent les mêmes agents.

## Paperclip : une « entreprise » d'agents

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Si un agent est un employé, Paperclip est l'entreprise. »
- « Organigramme, budgets, objectifs… pour des agents IA. »
- « Une entreprise qui tourne seule, jour et nuit ? Pas si vite. »
Message clé : Paperclip est une plateforme open source qui organise des agents en entreprise (organigramme, postes, budgets, objectifs), avec des étapes d'approbation humaine à garder.
-->

| Caractéristique | Détail |
|---|---|
| **Type** | Plateforme **open source** (licence MIT), publiée par une entreprise |
| **Principe** | Organiser des agents comme une entreprise |
| **Agents compatibles** | Des agents existants, comme Claude Code, Codex, Antigravity, Hermes ou OpenClaw |
| **Hébergement** | **Auto-hébergé** : un programme serveur et un tableau de bord web, à installer sur votre ordinateur ou sur un serveur |

**Paperclip** se décrit comme l'application qui sert à gérer des agents IA au travail. Ses auteurs le résument ainsi : si un agent est un employé, Paperclip est l'entreprise. Concrètement, il permet de définir :

- un **organigramme** : chaque agent a un poste, un intitulé et un responsable ;
- des **objectifs** pour l'entreprise, auxquels les tâches sont rattachées ;
- des **budgets** par entreprise, par agent et par projet, avec une alerte puis une mise en pause quand la limite est atteinte ;
- des **étapes de relecture et d'approbation** ;
- un **historique** : les actions, les dépenses et les approbations sont enregistrées, pour comprendre après coup ce qui s'est passé.

Les agents fonctionnent par **heartbeats** (« battements de cœur ») : un agent se **réveille** quand une tâche lui est confiée, quand un message arrive ou à l'heure prévue. Il consulte ses tâches, agit, puis s'arrête. Comme un modèle ne garde pas de souvenir d'une session à l'autre, c'est la liste de tâches et l'historique conservés par Paperclip qui lui permettent, à chaque réveil, de reprendre là où il en était.

!!! warning "Une organisation qui tourne seule : à prendre avec recul"
    Paperclip met en avant des organisations d'agents qui travaillent seules, jour et nuit. Il prévoit aussi des **étapes d'approbation** et des **budgets** : gardez-les. Une entreprise sans contrôle humain reste un objectif, pas une réalité.

!!! tip "Pour aller plus loin"
    Le wiki contient un retour d'expérience technique sur le [déploiement de Paperclip derrière Cosmos Server](../../ia/deploiement-paperclip-dans-cosmos-server.md).

## ruflo : multiplier les agents à l'intérieur de votre harness

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Et si Claude Code lançait lui-même une équipe entière ? »
- « ruflo : pas une plateforme, une surcouche. »
- « Un essaim d'agents dans votre terminal : comment ça marche, et quoi vérifier avant d'installer. »
Message clé : ruflo est une surcouche open source qui s'ajoute à un harness comme Claude Code ou Codex et lui permet de lancer un essaim d'agents sur une tâche ; ses extensions s'exécutent avec vos droits, on lit avant d'installer.
-->

| Caractéristique | Détail |
|---|---|
| **Type** | Logiciel **open source** (licence MIT), publié par son auteur, ruvnet |
| **Principe** | Une surcouche : elle s'ajoute au harness que vous utilisez déjà |
| **Harness visés** | Claude Code et Codex en premier lieu |
| **Où il s'installe** | Dans le dossier d'un projet, sur votre ordinateur |
| **Comment on suit le travail** | Dans une console, appelée « Mission Control » |

**ruflo** (ex-Claude Flow) se décrit comme un « méta-harness » pour Claude Code et Codex. Comprenez : une **surcouche**, un programme qui s'ajoute au harness déjà installé sans le remplacer. Vous continuez à parler à Claude Code ou à Codex ; ruflo leur apporte de quoi travailler à plusieurs.

Une fois installé dans le dossier d'un projet, ruflo fournit au harness :

- une **bibliothèque d'agents spécialisés** : programmation, tests, sécurité, documentation, architecture… ;
- des **[skills](skills-agents-ia.md)** ;
- une **mémoire**, que les agents consultent et complètent d'une session à l'autre ;
- des **automatismes** (*hooks*) : de petites actions que le harness lance tout seul à certains moments de son travail ;
- un **serveur MCP**, par lequel le harness accède aux fonctions de ruflo. Ici, « serveur » désigne un petit programme connecteur, pas une machine (voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md)).

Vous demandez ensuite au harness, en français, de lancer un **essaim** (*swarm* en anglais) : un groupe d'agents qui se partagent une tâche. Par exemple : « Utilise un essaim ruflo pour relire ce projet : trouve la partie la plus risquée, écris des tests pour elle, et résume ce que tu as changé. » (Un test est une vérification automatique du programme.)

La console **Mission Control** montre les agents au travail, les modèles utilisés, les tokens consommés et le coût. Elle permet aussi de relire le déroulement d'une tâche.

La différence avec Multica et Paperclip tient en une phrase. Multica et Paperclip sont des **plateformes** : un tableau de tickets où chaque agent est un coéquipier, qui reste en place d'une semaine à l'autre. ruflo est une **surcouche** : il multiplie les agents **à l'intérieur** d'une session de votre harness.

!!! warning "Lire avant d'installer"
    ruflo ajoute des fichiers et des automatismes à votre projet, et ses extensions s'exécutent **avec les droits de votre compte** : elles peuvent faire sur votre ordinateur ce que vous pouvez y faire vous-même. Sa documentation demande de relire leur code avant de les installer. Si vous ne savez pas lire ce code, faites vos essais dans un dossier de test, sur une machine sans données importantes. La même règle vaut pour toute skill et tout connecteur venus d'Internet (voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md)).

La documentation de ruflo donne aussi le bon réflexe après une tâche : demander à l'agent de montrer ce qu'il a fait, puis regarder soi-même ce qui a changé dans le projet. Ce sont les gestes de vérification vus dans [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

## Sous-agents, ruflo, Multica, Paperclip : les quatre côte à côte

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Sous-agents, ruflo, Multica ou Paperclip : lequel pour votre équipe d'agents ? »
- « Une fonction, une surcouche, deux plateformes : ne comparez pas des choses différentes. »
- « Tableau de tickets ou organigramme d'entreprise ? »
Message clé : les sous-agents sont une fonction du harness, ruflo une surcouche qui lance un essaim dans une session, Multica une plateforme de tickets et Paperclip une plateforme organisée en entreprise ; on commence par le plus simple.
-->

Ces quatre noms servent tous à faire travailler plusieurs agents, mais ce ne sont pas des choses de même nature.

| | Sous-agents | ruflo | Multica | Paperclip |
|---|---|---|---|---|
| **Ce que c'est** | Une fonction de votre harness | Une surcouche ajoutée au harness, dans un projet | Une plateforme avec un tableau de tickets | Une plateforme organisée comme une entreprise |
| **Qui répartit le travail** | L'agent principal | Le harness, à qui vous demandez de lancer un essaim | Vous, en assignant les tickets, ou un agent chef | L'organigramme : chaque agent a un poste et un responsable |
| **Combien de temps vit l'équipe** | Le temps d'une session | Le temps d'une session ; une mémoire garde la trace pour la suivante | En permanence : les agents prennent les tickets qu'on leur assigne | En permanence : les agents se réveillent quand une tâche arrive ou à l'heure prévue |
| **Comment vous suivez** | Dans la conversation : l'agent principal vous rend un résumé | Dans une console (« Mission Control ») | Sur le tableau de tickets et dans le journal d'exécution | Sur le tableau de bord : tâches, dépenses, historique |
| **Ce qu'il faut installer** | Rien : c'est dans le harness | ruflo, dans le dossier du projet | Le petit programme qui relie votre machine à la plateforme ; et la plateforme elle-même, si vous l'hébergez | La plateforme, sur votre ordinateur ou votre serveur |
| **Pour quel besoin** | Une grosse tâche ponctuelle, qui se découpe | Un gros travail sur un projet, sans quitter son harness | Des personnes et des agents qui suivent des tickets dans la durée | Une organisation complète d'agents, avec objectifs et budgets |

En pratique : commencez par les sous-agents de votre harness, il n'y a rien à installer. Passez à une plateforme quand le travail dure, quand plusieurs personnes doivent le suivre, ou quand il vous faut des budgets et un historique. Une surcouche comme ruflo intéresse ceux qui travaillent déjà tous les jours avec Claude Code ou Codex et veulent lancer plus d'agents sans changer de logiciel.

!!! tip "Logiciels similaires"
    D'autres logiciels servent à faire travailler des agents ensemble. La plupart demandent de savoir programmer, ou au moins d'assembler des blocs.

    - **CrewAI** : un logiciel open source pour créer, avec un peu de code, des équipes d'agents qui ont chacun un rôle. Voir le tutoriel [Créer une équipe d'agents avec CrewAI et Ollama](../../ia/creer-agents-autonomes-crewai-ollama.md).
    - **LangGraph** : un logiciel open source destiné aux développeurs, pour décrire pas à pas l'enchaînement de plusieurs agents.
    - **Microsoft Agent Framework** : le logiciel de Microsoft pour construire des agents ; il prend la suite de deux projets plus anciens de l'éditeur, AutoGen et Semantic Kernel.
    - **n8n** : un logiciel d'automatisation à règles fixes, au code public (licence avec restrictions), où l'on relie des blocs à la souris ; certains blocs sont des agents IA. Voir [Les bases de n8n](../../automatisation/bases-n8n.md) et [Les actions proactives](actions-proactives-agents-ia.md).
    - **Dify** : une plateforme visuelle pour créer des applications et des agents IA. Voir [Déployer Dify en local](../../ia/deployer-dify-local-docker.md).

## Usage concret : développer une application

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « J'ai décrit une appli. Une équipe d'agents IA l'a construite. »
- « Développer une application avec une équipe d'IA : comment ça se passe vraiment. »
- « Le développeur de demain dirige des agents. »
Message clé : une équipe d'agents peut concevoir, coder, tester et publier une application, l'humain décrivant le besoin et validant les étapes.
-->

!!! example "Exemple : une application de prise de rendez-vous pour un salon de coiffure"
    - **Vous** créez le ticket : « Une page web où les clientes choisissent une prestation et un créneau, avec confirmation par mail. »
    - **L'agent chef**, dans son rôle d'architecte, choisit la technologie et découpe le travail en tickets : page de réservation, gestion des créneaux, mails, page d'administration.
    - **Des agents développeurs** réalisent les tickets **en parallèle**.
    - **L'agent testeur** essaie de réserver, d'annuler, de réserver deux fois le même créneau.
    - **L'agent relecteur** vérifie la qualité et la sécurité.
    - **Vous** essayez la version finale et validez la mise en ligne.

## Usage concret : administrer des systèmes informatiques

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Mes serveurs sont surveillés la nuit. Par des agents IA. »
- « Les mises à jour de 20 serveurs, préparées pendant que vous dormez. »
- « L'administrateur système IA : jusqu'où peut-on le laisser faire ? »
Message clé : une équipe d'agents peut surveiller, mettre à jour et dépanner des serveurs, à condition de garder la validation humaine pour les opérations risquées.
-->

Les équipes d'agents servent aussi à l'**administration système**, c'est-à-dire à l'entretien des serveurs :

- **surveillance** : un agent vérifie chaque heure que les sites répondent et que les disques ne sont pas pleins ;
- **mises à jour** : un agent prépare les mises à jour, un autre les essaie sur une machine de test, et l'humain valide avant de toucher à la **production** (le vrai serveur, celui que vos clients utilisent) ;
- **dépannage** : quand une alerte se déclenche, un agent lit les messages d'erreur enregistrés par le serveur, propose un diagnostic et une correction ;
- **sauvegardes** : un agent vérifie chaque matin que les sauvegardes de la nuit ont réussi et qu'elles peuvent être restaurées ;
- **documentation** : un agent tient à jour la description de l'installation.

!!! danger "Prudence en production"
    Un agent qui se trompe sur un serveur peut couper un service pour tous ses utilisateurs. Pour les actions risquées (redémarrer, supprimer, modifier un réglage de sécurité), gardez une validation humaine et faites une **sauvegarde** avant l'intervention.

## Usage concret : les tâches d'entreprise

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Pas besoin d'être développeur pour avoir une équipe d'agents IA. »
- « Veille, contenu, support client : ce qu'une petite entreprise peut confier à une équipe d'agents. »
- « Une équipe d'agents pour une boutique de 3 personnes ? Oui. »
Message clé : les équipes d'agents servent aux tâches d'entreprise répétitives : veille, création de contenu, support client, administratif.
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
- « Mes agents IA ont vidé mon budget en une nuit. Voici pourquoi. »
- « Quand un agent se trompe, les autres peuvent amplifier l'erreur. »
- « Les garde-fous à poser avant de laisser une équipe d'agents travailler. »
Message clé : une équipe d'agents coûte plus cher qu'un agent seul et peut amplifier les erreurs ; budgets, limites d'essais, relecture et validation humaine sont nécessaires.
-->

Plus d'agents, c'est aussi plus de risques :

- **Le coût** : chaque agent consomme des tokens. Une équipe qui tourne en boucle peut faire grimper la facture, surtout en paiement à l'usage (voir [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md)). Elle consomme aussi plus d'électricité qu'un agent seul.
- **Les erreurs en cascade** : si l'agent chef comprend mal la demande, toute l'équipe travaille dans la mauvaise direction, et le résultat est présenté avec la même assurance qu'un bon travail.
- **Les boucles** : deux agents se renvoient indéfiniment un ticket (« corrige ça », « voilà », « non, corrige encore »).
- **La complexité** : plus l'organisation est grande, plus il est difficile de comprendre ce qui s'est passé.

!!! tip "Les garde-fous à poser"
    - un **budget** par agent ou par projet ;
    - un **nombre maximal d'essais** avant de déclarer un ticket bloqué ;
    - une **relecture** systématique par un autre agent ;
    - une **validation humaine** avant toute livraison ou action risquée : c'est le cran « il prépare, vous validez » de l'échelle d'autonomie vue dans [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md) ;
    - un **historique** complet pour comprendre après coup.

Plus de détails dans [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Les équipes d'agents IA résumées en une image. »
- « Rôles, tickets, orchestration, validation : la fiche à garder. »
Message clé : une équipe d'agents = des rôles spécialisés + des tickets + une orchestration + des garde-fous, avec l'humain qui fixe les objectifs et valide.
-->

| Notion | À retenir |
|---|---|
| Équipe d'agents | Plusieurs agents spécialisés qui se répartissent et vérifient le travail ; un seul agent suffit le plus souvent |
| Rôle | Un agent avec des instructions, un modèle et des outils propres |
| Sous-agent | Un agent que l'agent principal lance pour une sous-tâche, dans la même session |
| Ticket | Fiche qui décrit une tâche, son responsable, son statut et son historique |
| Orchestration | Coordination : qui fait quoi, dans quel ordre, avec quelles règles |
| Plateforme et agent chef | La plateforme tient le bureau et ses règles ; l'agent chef répartit le travail |
| Spécification | Description précise de ce qu'il faut faire et de la façon de vérifier le résultat |
| Multica | Plateforme au code public (licence avec restrictions) : des tickets assignés à des agents, en ligne ou auto-hébergée |
| Paperclip | Plateforme open source : une entreprise d'agents (organigramme, budgets, heartbeats), auto-hébergée |
| ruflo | Surcouche open source : un essaim d'agents à l'intérieur d'une session de harness |
| Garde-fous | Budget, limite d'essais, relecture, validation humaine, historique |

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Vous devez faire contrôler soixante fiches produits par votre agent à la demande, et vous craignez que son contexte se remplisse. Quelle forme d'équipe est la plus simple à essayer, et pourquoi ?
2. À quoi sert un ticket dans une équipe d'agents ?
3. Repérez l'erreur : « Mon agent relecteur a validé le texte de mon agent rédacteur. Je peux donc le publier sans le relire. »
4. Une plateforme d'équipe d'agents contient-elle son propre modèle ? Qu'apporte-t-elle, et que fait l'agent chef ?
5. Quelle différence y a-t-il entre une surcouche qui lance un essaim d'agents dans une session et une plateforme à tickets ? Que vérifiez-vous avant d'installer une surcouche trouvée sur Internet ?
6. Un matin, vous découvrez que deux agents se sont renvoyé le même ticket toute la nuit, et que votre crédit est épuisé. Quels garde-fous auraient évité cela ?

??? success "Corrigé"
    1. Les **sous-agents** : il n'y a rien à installer, la fonction est dans le harness. L'agent principal lance plusieurs sous-agents, qui contrôlent chacun une partie des fiches avec leur propre contexte et ne lui rendent qu'un résumé. Son contexte se remplit donc moins vite, et le travail se fait en parallèle. Il reste à contrôler vous-même un échantillon de fiches : vous ne voyez que les résumés.
    2. À décrire une tâche, désigner son responsable, suivre son statut (à faire, en cours, en revue, bloqué, terminé) et garder l'historique de ce qui a été fait.
    3. La relecture par un autre agent ne remplace pas la vôtre. Deux agents branchés sur le même modèle ont les mêmes points faibles : ce que l'un n'a pas vu, l'autre peut ne pas le voir non plus. La relecture finale reste humaine, surtout avant une publication.
    4. Non. La plateforme est un logiciel classique : elle fournit le bureau et ses règles (tableau de tickets, réveils, budgets, historique) et fait travailler des agents existants, chacun formé d'un harness et d'un modèle. L'agent chef est un agent comme les autres, chargé de découper la demande et de confier chaque morceau au bon agent ; il peut se tromper.
    5. La surcouche s'ajoute à votre harness et multiplie les agents à l'intérieur d'une session ; la plateforme reste en place dans la durée, avec un tableau de tickets où chaque agent est un coéquipier. Avant d'installer une surcouche, vous regardez qui la publie et ce qu'elle ajoute à votre projet. Ses extensions s'exécutent avec les droits de votre compte : vous relisez leur code ou, à défaut, vous faites vos essais dans un dossier de test, sur une machine sans données importantes.
    6. Un **nombre maximal d'essais**, après lequel le ticket est déclaré bloqué et vous revient ; et un **budget** par agent ou par projet, qui met le travail en pause quand la limite est atteinte. Ces deux règles se posent dans la plateforme, pas dans les instructions données aux agents.

## Ressources

- [Multica — GitHub](https://github.com/multica-ai/multica) — Code public et documentation de Multica
- [Paperclip — documentation](https://docs.paperclip.ing/) — Documentation officielle de Paperclip
- [ruflo — GitHub](https://github.com/ruvnet/ruflo) — Code source et mode d'emploi de ruflo
- [CrewAI](https://www.crewai.com/) — Logiciel open source d'équipes d'agents
- [LangGraph](https://www.langchain.com/langgraph) — Logiciel d'enchaînement d'agents, pour développeurs
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) — Le logiciel de Microsoft pour construire des agents
- [n8n](https://n8n.io/) — Logiciel d'automatisation visuel, avec des blocs « agent IA »

Partie précédente : [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md) · Partie suivante : [Choisir son type d'IA](choisir-son-type-agent-ia.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
