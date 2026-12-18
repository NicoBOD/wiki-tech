---
title: "La mémoire partagée des agents IA : retrouver les mêmes instructions et les mêmes notes sur tous vos appareils"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - memoire
  - skills
  - github
  - obsidian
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

# La mémoire partagée des agents IA

!!! abstract "Résumé"
    Un agent IA repart de zéro à chaque nouvelle session, et ce qu'il a noté sur votre ordinateur ne suit ni sur votre téléphone, ni dans un autre agent. Cette page explique **pourquoi** un agent oublie, puis ce que l'on range sous le mot « mémoire » : des **règles** (le fichier d'instructions), des **savoir-faire** (les skills) et des **souvenirs** (les notes et le journal). Elle montre ensuite le principe d'une **mémoire commune** à tous vos appareils et à tous vos agents : un dossier privé sur **GitHub**, avec **Skillshare** pour les skills et un dossier de notes **Obsidian** pour le journal. Elle dit enfin ce qu'une mémoire ne doit pas contenir.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 25 min de lecture |
| Module | Module 4, « Équiper un agent », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-17 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Activer, consulter et nettoyer la mémoire de ChatGPT, Claude, Gemini et Vibe
- Écrire un premier fichier AGENTS.md pour un projet, puis un fichier d'instructions personnel
- Créer un compte GitHub et un dépôt privé « memoire-agents »
- Installer Skillshare, y ranger ses skills et les répartir vers Claude Code, Codex, Antigravity et Kilo Code (toutes les commandes sont ici)
- Retrouver la même configuration sur un deuxième ordinateur (récupérer le dépôt, puis répartir)
- Créer un dossier de notes Obsidian, le suivre avec Git et le faire lire et compléter par Claude Code et Codex
-->

---

## Pourquoi un agent oublie

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous avez déjà expliqué 10 fois la même chose à ChatGPT ? Ce n'est pas un bug. »
- « Votre IA a la mémoire d'un poisson rouge. Voici pourquoi. »
- « Chaque nouvelle session, votre agent repart de zéro. »
Message clé : un modèle d'IA ne retient rien entre deux sessions ; il ne « voit » que ce qui est dans son contexte.
-->

Un modèle de langage (voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md)) n'apprend **rien** pendant qu'il travaille avec vous. Il a été entraîné une fois, puis il est figé. À chaque message, il ne lit que son **contexte** : la conversation en cours, et ce que l'application ou le harness (le programme qui exécute ce que le modèle décide) y a ajouté.

Une **session** est une séance de travail avec l'agent, de son lancement à sa fermeture.

Trois conséquences :

- **Nouvelle session, page blanche.** L'agent ne sait plus ce que vous lui avez dit hier.
- **Session trop longue, début résumé.** Quand la fenêtre de contexte (la taille maximale du contexte) est pleine, les premiers échanges sont résumés, et des détails se perdent.
- **Autre appareil ou autre agent, autre mémoire.** Ce que Claude Code a noté sur votre PC, Codex sur votre portable ne le sait pas.

!!! info "Analogie"
    Un agent IA ressemble à un consultant compétent, que l'on appelle chaque matin… mais qui ne se souvient pas de la veille. Pour qu'il soit utile, il faut lui laisser un **carnet de bord** à lire en arrivant. Toute la question de la mémoire tient en deux points : où ranger ce carnet, et comment faire pour que tous vos consultants lisent le même.

Donner une mémoire à un agent, ce n'est donc pas changer le modèle. C'est **écrire quelque part** ce qu'il doit savoir, et faire en sorte que ce soit replacé dans son contexte au bon moment.

## Les étages de la mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « La "mémoire" d'une IA, ce sont en réalité quatre tiroirs différents. »
- « Règles, savoir-faire, souvenirs : trois choses qu'on appelle toutes "mémoire". »
- « Contexte, fichier d'instructions, notes, skills : qui retient quoi ? »
Message clé : sous le mot « mémoire » se cachent des règles (fichier d'instructions), des savoir-faire (skills) et des souvenirs (notes et journal) ; seul le contexte disparaît à la fin de la session.
-->

Le mot « mémoire » désigne en réalité trois choses différentes :

- des **règles** : ce que l'agent doit toujours respecter ;
- des **savoir-faire** : comment faire telle ou telle tâche ;
- des **souvenirs** : ce qui a été fait, décidé ou appris.

Chacune a sa place. On peut se représenter la mémoire d'un agent comme un meuble à quatre tiroirs.

[![Les étages de la mémoire d'un agent, dessinés comme un meuble à quatre tiroirs. Tiroir du haut : le contexte, ce que le modèle lit à cet instant ; il se vide à la fin de la session. Deuxième tiroir : le fichier d'instructions, qui contient les règles, relues au début de chaque session. Troisième tiroir : les notes et le journal, qui contiennent ce qui a été fait et décidé, lus en arrivant et complétés en partant. Quatrième tiroir : les skills, qui disent comment faire une tâche, ouvertes seulement quand la tâche s'y prête. Les trois tiroirs du bas sont des fichiers : ils restent d'une session à l'autre.](images/memoire-partagee-agents-ia/schema-etages-memoire.svg){ loading=lazy }](images/memoire-partagee-agents-ia/schema-etages-memoire.svg "Ouvrir le schéma en grand")
/// caption
Quatre tiroirs : seul celui du haut se vide à la fin de la session.
///

Les chatbots ajoutent un cinquième cas, la **mémoire intégrée** : c'est l'application qui tient un tiroir de notes à votre place. Le tableau met ces cinq mots côte à côte.

| Étage | Ce qu'il contient | Qui l'écrit | Quand il est lu |
|---|---|---|---|
| **Contexte** | Ce que le modèle lit à cet instant | Vous et l'agent, au fil de la session | En permanence, mais il disparaît à la fin de la session |
| **Mémoire intégrée** d'un chatbot | Des notes sur vous : métier, préférences, projets | L'application, automatiquement | Au début de vos conversations, dans cette application seulement |
| **Fichier d'instructions** | Vos règles | Vous | En entier, au début de chaque session |
| **Notes et journal** | Ce qui a été fait, décidé, appris | L'agent et vous | Quand le fichier d'instructions le demande : en arrivant, puis complété en partant |
| **Skill** | Un savoir-faire pour une tâche précise | Vous, souvent avec l'aide de l'agent | Seulement quand la tâche s'y prête |

En pratique : seul le contexte s'efface tout seul. Les autres étages sont des textes écrits quelque part, que quelqu'un doit **tenir à jour**. Une règle va dans le fichier d'instructions, une marche à suivre dans une skill, un fait ou une décision dans les notes. Les sections suivantes reprennent ces étages un par un.

## La mémoire intégrée des chatbots

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT se souvient de vous. Savez-vous ce qu'il a retenu ? »
- « Allez voir ce que votre IA a noté sur vous. »
Message clé : ChatGPT, Claude, Gemini et Vibe ont une mémoire intégrée, pratique mais enfermée chez chaque fournisseur.
-->

Les chatbots (voir [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md)) ont une fonction de **mémoire** : l'application note ce qui lui semble important (votre métier, vos préférences, vos projets) et le replace dans le contexte au début des conversations suivantes. Le modèle, lui, n'a rien appris : il relit ces notes.

| Chatbot | Fabricant | Mémoire |
|---|---|---|
| ChatGPT | OpenAI | Souvenirs enregistrés, et prise en compte de l'historique des conversations |
| Claude | Anthropic | Mémoire des conversations et des projets |
| Gemini | Google | Informations enregistrées et contexte personnel |
| Vibe (ex-Le Chat) | Mistral AI | Souvenirs, que l'on peut consulter et modifier |

Cette mémoire vous suit sur tous vos appareils, puisqu'elle est attachée à votre compte. Elle a pourtant trois limites :

- **Elle est enfermée chez chaque fournisseur.** Ce que ChatGPT a noté sur vous, Claude ne le sait pas. Certaines applications proposent toutefois d'importer la mémoire d'un concurrent.
- **Elle est souvent floue.** C'est l'application qui choisit quoi retenir, et elle résume.
- **Elle ne suit pas toujours dans les agents à la demande**, comme Claude Code ou Codex, qui ont leur propre fonctionnement.

!!! tip "Bon réflexe"
    Dans les paramètres de chaque application, ouvrez la section **Mémoire** (ou *Personnalisation*) pour voir ce qui a été retenu, le corriger ou le supprimer. Vous pouvez aussi désactiver la mémoire, ou utiliser une conversation temporaire.

## Le fichier d'instructions : les règles

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un simple fichier texte, et votre agent connaît les règles de votre projet. »
- « AGENTS.md : un fichier pour le projet, un autre pour toutes vos préférences. »
Message clé : le fichier d'instructions est l'étage des règles ; il existe pour un projet et pour tous vos projets, et chaque harness a le sien.
-->

Les agents utilisent un moyen plus simple et plus prévisible, puisque c'est vous qui l'écrivez : le **fichier d'instructions**, un fichier texte que le harness lit au début de chaque session. La page [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md) l'explique en détail : ce qu'on y écrit, son nom selon le logiciel (`AGENTS.md`, `CLAUDE.md`), et ses limites. Ce sont des instructions, pas un verrou.

Deux compléments servent pour la suite.

### Un fichier pour le projet, un fichier pour tous vos projets

| | Fichier du projet | Fichier personnel |
|---|---|---|
| **Où il se trouve** | Dans le dossier du projet | Dans le dossier de réglages du harness, sur votre ordinateur |
| **Quand il est lu** | Quand l'agent travaille dans ce dossier | Dans tous vos projets |
| **Ce qu'on y met** | Les règles de ce projet | Vos préférences générales |
| **Exemple** | « Les fiches produits sont dans le dossier `produits/`. Prix toujours TTC. » | « Réponds en français. Annonce ton plan avant d'agir. » |

En pratique : quand les deux existent, le harness lit les deux. Le fichier personnel porte le même genre de nom que celui du projet : `CLAUDE.md` pour Claude Code, `AGENTS.md` pour Codex. Chaque harness range le sien dans son propre dossier de réglages : avec trois harness, vous avez trois fichiers personnels à tenir identiques. Une mémoire commune sert aussi à régler ce problème.

### AGENTS.md et CLAUDE.md dans le même dossier

Claude Code lit `AGENTS.md` quand le dossier ne contient pas de `CLAUDE.md`. Un seul fichier `AGENTS.md` suffit donc pour les quatre harness présentés dans ce cours : Claude Code, Codex, Antigravity et Kilo Code. Si le dossier contient les deux, Claude Code ne lit par défaut que `CLAUDE.md` : pour ne pas écrire deux fois les mêmes règles, on fait alors renvoyer `CLAUDE.md` vers `AGENTS.md`. La manipulation sera vue en travaux pratiques.

## Les notes et le journal : les souvenirs

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le carnet de bord que votre agent lit en arrivant et complète en partant. »
- « Votre agent ne se souvient pas. Il relit ses notes. »
- « Une erreur écrite dans la mémoire est une erreur que tous vos agents vont relire. »
Message clé : les souvenirs d'un agent sont des fichiers de notes : un journal daté et une note par projet, lus en arrivant, complétés en partant, et relus par vous de temps en temps.
-->

Le fichier d'instructions dit les **règles**. Les [skills](skills-agents-ia.md) disent **comment faire**. Il reste à se souvenir de **ce qui a été fait** : les décisions, l'avancement des projets, les contacts, les idées.

La solution est la même : des fichiers texte. Le plus souvent, on tient :

- un **journal** daté, où chaque agent ajoute quelques lignes à la fin de son travail (« Page Livraison réécrite, il reste les tarifs pour la Belgique ») ;
- une **note par projet** : où il en est, ce qui a été décidé, les prochaines étapes.

Pour que l'agent s'en serve, on l'écrit dans son fichier d'instructions : « Avant de commencer, lis `journal.md` et la note du projet concerné. À la fin, ajoute un résumé de ce que tu as fait. » C'est l'habitude « faire noter l'avancement dans un fichier », vue dans [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md), rendue permanente.

Certains harness prennent aussi des notes d'eux-mêmes. Claude Code, par exemple, garde pour chaque projet ses propres notes sur vos corrections et vos préférences. Hermes fait de même (voir [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md)). Ces notes sont pratiques, mais chaque harness garde les siennes, sur la machine où il travaille : un autre harness, ou un autre appareil, ne les voit pas.

!!! warning "Une mémoire se relit"
    Un agent peut noter une erreur : un chiffre mal recopié, une décision mal comprise. Cette erreur sera ensuite **relue comme un fait** par tous les agents qui ouvrent la note, et répétée dans leur travail. Relisez de temps en temps ce que vos agents écrivent dans la mémoire, et corrigez-le.

## Le vrai problème : plusieurs appareils, plusieurs agents

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Claude Code sur le PC, Codex sur le portable, Hermes sur un serveur… et aucun ne sait ce que fait l'autre. »
- « Votre IA du bureau et celle de la maison ne se parlent pas. Il y a une solution. »
Message clé : sans mémoire commune, chaque agent sur chaque appareil a ses propres skills, ses propres instructions et ses propres notes.
-->

Très vite, on utilise **plusieurs agents** sur **plusieurs appareils** :

- Claude Code sur le PC du bureau ;
- Codex ou Antigravity sur l'ordinateur portable ;
- Hermes sur un **serveur** loué (un ordinateur allumé en permanence, auquel on accède à distance, voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md)), que l'on joint depuis le téléphone ;
- l'application ChatGPT ou Claude sur le téléphone.

Chacun a ses propres skills, ses propres fichiers d'instructions et ses propres notes. Vous améliorez une skill sur le PC ? Le portable ne le sait pas. Hermes a avancé sur un dossier cette nuit ? Claude Code l'ignore le lendemain matin.

La solution tient en deux idées : **ranger la mémoire à un seul endroit**, que l'on peut atteindre depuis tous les appareils, et la **synchroniser**, c'est-à-dire faire en sorte que chaque appareil en ait la même version. Une solution répandue chez les utilisateurs avancés est un dossier privé sur **GitHub**. La section suivante explique ce que c'est.

## Git et GitHub expliqués simplement

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « GitHub, ce n'est pas que pour les développeurs. On peut y ranger la mémoire de son IA. »
- « Git, c'est un cahier dont on ne déchire aucune page. »
- « Enregistrer une version, synchroniser : deux gestes suffisent pour comprendre Git. »
Message clé : Git garde l'historique d'un dossier, comme un cahier dont chaque page est datée et signée ; GitHub en conserve une copie en ligne, que l'on retrouve depuis tous ses appareils.
-->

**Git** est un logiciel qui garde l'**historique** d'un dossier. Voyez-le comme un **cahier dont chaque page est datée et signée**. Chaque fois que l'on **enregistre une version** du dossier, Git ajoute une page : ce qui a changé, à quelle date, par qui, avec un court message. On ne déchire aucune page. On peut donc relire toute l'histoire du dossier, et revenir à une version passée. Un dossier suivi par Git s'appelle un **dépôt**.

**GitHub** est un site (il appartient à Microsoft) qui conserve **en ligne** une copie de ce cahier. Chaque appareil garde son exemplaire, et GitHub sert de point de rendez-vous. Un dépôt GitHub peut être **public** (visible par tout le monde) ou **privé** (visible seulement par vous et par les personnes que vous invitez). Pour une mémoire, on choisit un dépôt **privé**.

Deux gestes suffisent pour comprendre le principe :

| Geste | Ce qui se passe | Avec l'image du cahier |
|---|---|---|
| **Enregistrer une version** | Git note ce qui a changé depuis la dernière fois, avec la date, l'auteur et un message | On ajoute une page datée et signée |
| **Synchroniser** | On **envoie** ses nouvelles versions vers GitHub, et on **récupère** celles qui viennent des autres appareils | On recopie ses nouvelles pages dans l'exemplaire en ligne, et on y prend celles que l'on n'a pas encore |

En pratique : rien n'est synchronisé tant que personne n'a envoyé ni récupéré. Vous pouvez le demander à l'agent : « Enregistre une version et envoie-la sur GitHub », « Récupère la dernière version avant de commencer ». Les noms techniques de ces gestes et leurs commandes seront vus en travaux pratiques ; le wiki a aussi une page [Installer et configurer Git](../../logiciels/installer-configurer-git-versionner-projets.md).

Pourquoi GitHub plutôt qu'un espace de stockage en ligne comme Google Drive ?

- Les agents à la demande **savent bien utiliser Git**.
- Chaque modification est **tracée** : on sait quel agent a changé quoi, si chacun signe ses versions de son nom.
- On peut **revenir en arrière** après une modification malheureuse.

Une limite à connaître : si deux agents modifient le même passage avant de synchroniser, Git signale un conflit, et il faut choisir quelle version garder.

!!! tip "Logiciels similaires"
    GitLab (qui peut être installé sur son propre serveur, voir [Déployer GitLab CE](../../logiciels/deployer-gitlab-ce-auto-hebergee-docker-compose-ubuntu-server.md)), Codeberg, Gitea et Forgejo rendent le même service que GitHub.

Voici ce que donne une mémoire rangée sur GitHub :

[![Mémoire partagée : au centre, un dépôt GitHub privé, la mémoire commune, qui contient les skills, le fichier AGENTS.md et un dossier de notes ; autour, trois appareils : le PC du bureau avec Claude Code, l'ordinateur portable avec Codex et Antigravity, un serveur avec Hermes, agent proactif. Chaque appareil récupère la mémoire avant de travailler et envoie ses modifications ensuite. Le téléphone parle à Hermes par messagerie.](images/memoire-partagee-agents-ia/schema-memoire-partagee-github.svg){ loading=lazy }](images/memoire-partagee-agents-ia/schema-memoire-partagee-github.svg "Ouvrir le schéma en grand")
/// caption
Une seule mémoire sur GitHub : chaque agent la récupère en arrivant et envoie ses modifications en partant.
///

Les deux sections suivantes montrent ce que l'on y range : d'abord les skills, puis les notes. On peut tout mettre dans un seul dépôt, ou en créer un pour les skills et un autre pour les notes.

## Les mêmes skills partout : Skillshare et GitHub

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Une skill créée une fois, disponible dans Claude Code, Codex, Antigravity et Kilo Code. »
- « J'améliore une skill sur mon PC, elle est à jour sur mon portable. Voici le principe. »
Message clé : Skillshare garde un seul dossier de skills et le répartit entre tous les harness d'un appareil ; GitHub le transporte d'un appareil à l'autre.
-->

Chaque harness cherche ses [skills](skills-agents-ia.md) dans un dossier précis. Sans aide, il faudrait copier chaque skill à la main dans le dossier de Claude Code, puis dans celui d'un autre harness, et recommencer à chaque modification.

**Skillshare** est un logiciel open source (son code est public) qui s'utilise en **ligne de commande** : on tape des commandes dans un terminal (une fenêtre où l'on écrit des ordres au lieu de cliquer), ou on demande à l'agent de le faire. Son principe tient en trois points :

1. Vous gardez **un seul dossier central** de skills.
2. Skillshare **relie** ce dossier aux dossiers de skills de chaque harness installé sur l'appareil : Claude Code, Codex, Antigravity, Kilo Code et beaucoup d'autres.
3. Vous modifiez une skill **à un seul endroit** : les harness reliés voient tous la nouvelle version.

Skillshare répartit les skills entre les harness **d'un même appareil**. Pour les retrouver sur **tous** vos appareils, on fait du dossier central un dépôt privé sur GitHub :

- sur le PC, vous modifiez une skill, vous enregistrez une version et vous l'envoyez sur GitHub ;
- sur le portable, vous récupérez la nouvelle version, puis Skillshare la répartit entre les harness.

[![Skillshare et GitHub : sur chaque ordinateur, un dossier central de skills, géré par Skillshare, est relié aux dossiers de skills de Claude Code, Codex, Antigravity et Kilo Code. Le dossier central du premier ordinateur est conservé dans un dépôt GitHub privé, où l'on envoie chaque nouvelle version. Sur le deuxième ordinateur, on récupère cette version, puis Skillshare la répartit entre les mêmes harness.](images/memoire-partagee-agents-ia/schema-skillshare-github.svg){ loading=lazy }](images/memoire-partagee-agents-ia/schema-skillshare-github.svg "Ouvrir le schéma en grand")
/// caption
Skillshare répartit les skills entre les harness d'un appareil ; GitHub les transporte d'un appareil à l'autre.
///

Skillshare sait enchaîner ces étapes, et vous pouvez les demander à votre agent : « Envoie mes skills sur GitHub », « Récupère mes dernières skills et répartis-les ». Les commandes seront vues en travaux pratiques.

Une précaution : une skill répartie partout est suivie partout. Les règles de prudence de la page [Les skills des agents IA](skills-agents-ia.md) comptent donc d'autant plus : lisez une skill avant de la mettre dans le dossier central.

!!! tip "Logiciels similaires"
    Le logiciel en ligne de commande de GitHub sait lui aussi installer et mettre à jour des skills pour plusieurs agents. D'autres logiciels de synchronisation de skills existent, souvent de petits projets publiés sur GitHub : regardez qui les publie avant de les installer. Le principe reste le même : une source unique, répartie partout.

## Les mêmes notes partout : un dossier de notes sur GitHub

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vos notes, lues et complétées par Claude Code, Codex et Hermes. »
- « Le carnet de bord que tous vos agents lisent en arrivant le matin. »
- « Obsidian + GitHub : un journal commun à tous vos agents. »
Message clé : un dossier de notes en Markdown (Obsidian l'appelle un « coffre »), conservé sur GitHub, devient une mémoire lisible par vous et par tous vos agents.
-->

Le journal et les notes de projet peuvent être rangés de la même façon : dans un dossier, conservé sur GitHub, que chaque agent récupère avant de travailler.

**Obsidian** est une application de prise de notes, pratique pour cela. Vos notes y sont de simples fichiers texte en **Markdown** (du texte avec quelques signes de mise en forme, comme dans le fichier d'instructions), rangés dans un dossier de votre ordinateur. Obsidian appelle ce dossier un « coffre » (*vault*). Ce cours dit **dossier de notes**, pour ne pas le confondre avec le **coffre-fort de secrets**, qui sert à tout autre chose (voir plus bas). Le wiki présente l'application dans [Obsidian : créer sa base de connaissances](../../logiciels/obsidian-base-connaissances-technique-markdown.md).

Ce format convient bien aux agents : lire et écrire du Markdown est pour eux une tâche ordinaire. Le principe tient en trois étapes :

1. créer un dossier de notes ;
2. en faire un **dépôt privé** sur GitHub (un module complémentaire d'Obsidian peut enregistrer les versions et synchroniser à votre place) ;
3. écrire les mêmes lignes dans le fichier d'instructions personnel de chaque harness : « Avant de commencer, récupère la dernière version du dossier de notes. Lis son fichier `AGENTS.md`, puis `journal.md` et la note du projet concerné. À la fin, ajoute un résumé de ce que tu as fait et envoie-le. »

Les règles communes sont ainsi écrites **une seule fois**, dans le dossier de notes. Chaque fichier personnel ne contient plus que ces quelques lignes, qui y renvoient.

### Ce que contient le dossier de notes

```text
memoire/                      ← le dossier de notes = le dépôt GitHub privé
├── AGENTS.md                 ← les règles communes à tous les agents
├── journal.md                ← le carnet de bord daté : qui a fait quoi, quand
├── projets/
│   ├── site-boutique.md      ← avancement, décisions, prochaines étapes
│   └── salon-de-printemps.md
├── personnes/
│   └── fournisseurs.md       ← contacts utiles (sans données sensibles)
└── idees.md
```

### Une journée avec une mémoire commune

!!! example "Exemple concret"
    - **8 h, au bureau** : Claude Code lit `journal.md`, voit que la page « Livraison » du site doit être réécrite, la réécrit et note dans le journal : « Page Livraison réécrite, il reste les tarifs pour la Belgique. »
    - **13 h, sur le téléphone** : vous envoyez un message à Hermes, installé sur un serveur : « Note que le transporteur augmente ses tarifs de 5 % en janvier. » Hermes ajoute l'information dans `projets/site-boutique.md` et l'envoie sur GitHub.
    - **20 h, sur le portable** : Codex récupère le dossier de notes, lit le journal et la note du projet, puis ajoute les tarifs pour la Belgique **en tenant compte de la hausse de 5 %**, sans que vous ayez rien réexpliqué.

    Et vous, vous pouvez tout relire dans Obsidian, avec l'historique complet sur GitHub.

Cette organisation ne fonctionne que si chaque agent suit la règle : lire en arrivant, noter en partant, synchroniser. Comme toute instruction, elle est suivie le plus souvent, pas toujours. Vérifiez de temps en temps que le journal est bien tenu.

## Ce qu'il ne faut pas mettre dans une mémoire partagée

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « L'erreur classique avec la mémoire de son IA : y noter un mot de passe. »
- « Votre mot de passe n'a rien à faire dans la mémoire de votre agent. »
- « Dossier de notes et coffre-fort de secrets : deux choses à ne pas confondre. »
Message clé : pas de mot de passe, de clé API ni de donnée sensible dans la mémoire d'un agent ; les secrets vont dans un coffre-fort de secrets, qui n'est pas un dossier de notes.
-->

Tout ce qui est dans la mémoire est **relu par les agents**, donc envoyé au modèle, recopié sur plusieurs appareils et conservé dans l'historique de Git. Effacer une ligne ne suffit pas : l'ancienne version reste dans l'historique. Si un mot de passe y est passé par erreur, considérez-le comme **compromis** et changez-le.

!!! danger "À ne pas mettre dans une mémoire, un fichier d'instructions ou un dossier de notes"
    - Les mots de passe et les codes.
    - Les **clés API** (les codes secrets qui donnent accès à un service) et les **laissez-passer** (jetons d'accès), que certains services remettent à l'agent pour qu'il se connecte. Rien à voir avec les tokens qui mesurent le texte.
    - Les numéros de carte bancaire et les IBAN complets.
    - Les données de santé et les numéros de sécurité sociale.
    - Les données personnelles de clients au-delà du strict nécessaire (c'est une exigence du RGPD, le règlement européen sur la protection des données).

Deux rangements portent des noms proches. Ne les confondez pas :

| | Dossier de notes | Coffre-fort de secrets |
|---|---|---|
| **Ce qu'on y range** | Le journal, les notes de projet, les règles | Les mots de passe, les clés API, les laissez-passer |
| **Qui le lit** | Vous et tous vos agents, en entier | Seulement les personnes et les programmes qui en ont le droit, secret par secret |
| **Exemple** | Un dossier Obsidian sur GitHub | OpenBao, Infisical |

En pratique : un secret va dans un **coffre-fort de secrets**, que l'agent peut utiliser sans avoir besoin de lire le secret, à condition que ses droits soient bien réglés. C'est le sujet de la page [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).

Autres bonnes pratiques :

- [x] Un dépôt GitHub **privé**, avec la double authentification activée sur le compte (un code demandé en plus du mot de passe).
- [x] Une mémoire **courte et à jour** : un agent suit mieux deux pages claires que cinquante pages en vrac. Faites régulièrement le tri, ou demandez à un agent de vous proposer ce qui peut être retiré.
- [x] **Relire** ce que les agents écrivent dans la mémoire : une erreur notée est une erreur répétée.
- [x] Séparer ce qui peut être **partagé** (méthodes, skills générales) de ce qui doit rester **privé** (projets de clients).

## D'autres façons de partager une mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Pas envie d'utiliser GitHub ? Voici d'autres façons de donner une mémoire à vos agents. »
Message clé : la synchronisation d'Obsidian, Syncthing, les connecteurs de mémoire, la mémoire de Hermes et les projets des chatbots sont d'autres options.
-->

GitHub n'est pas la seule solution.

| Solution | Principe | Pour qui |
|---|---|---|
| **Obsidian Sync** | Service par abonnement d'Obsidian, qui synchronise le dossier de notes entre vos appareils | Ceux qui veulent synchroniser leurs notes sans Git |
| **Syncthing** | Logiciel open source qui synchronise un dossier directement entre vos appareils, sans passer par un service en ligne | Ceux qui veulent tout garder chez eux |
| **Connecteurs de mémoire** | Un connecteur est un petit programme qui relie l'agent à un service (voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md)). Celui-ci lui offre deux outils : « retenir » et « retrouver un souvenir ». Exemples : Mem0, Basic Memory | Ceux qui veulent une mémoire commune à des agents de fabricants différents |
| **Mémoire de Hermes** | Hermes tient ses propres notes sur vous et vos projets | Ceux qui passent surtout par un agent proactif |
| **Projets des chatbots** | Les « Projets » de ChatGPT et de Claude, les « Gems » de Gemini regroupent des documents et des instructions communes | Un usage simple, dans un seul chatbot |

En pratique : ces solutions se combinent. Par exemple, Skillshare et GitHub pour les skills, et un dossier de notes sur GitHub pour le journal. L'installation complète est dessinée dans [La carte de l'atelier](carte-atelier-agents-ia.md).

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « La mémoire des agents IA en une image. Enregistrez-la. »
Message clé : contexte = le temps d'une session ; fichier d'instructions = les règles ; notes et journal = ce qui a été fait ; skills = comment faire ; GitHub = le même contenu sur tous les appareils ; les secrets, jamais en mémoire.
-->

| Besoin | Solution |
|---|---|
| Que le chatbot retrouve mes préférences | Sa mémoire intégrée (à consulter et à corriger dans les paramètres) |
| Que l'agent connaisse les règles d'un projet | Un fichier d'instructions (`AGENTS.md`) dans le dossier |
| Que l'agent sache ce qui a été fait hier | Un journal et des notes de projet, lus en arrivant, complétés en partant |
| Les mêmes skills dans tous mes harness | Skillshare : un dossier central, réparti partout |
| Les mêmes skills et les mêmes notes sur tous mes appareils | Un dépôt privé sur GitHub : on envoie, on récupère |
| Garder l'historique et pouvoir revenir en arrière | Git : chaque version est datée et signée |
| Des mots de passe et des clés API | **Pas dans la mémoire** : dans un coffre-fort de secrets |

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Lundi, vous dites à votre agent que le client Durand préfère être appelé le matin. Mardi, dans une nouvelle session, l'agent propose de l'appeler à 17 h. Que s'est-il passé ? Que mettez-vous en place pour que cela ne se reproduise pas ?
2. Rangez chaque élément au bon endroit : (a) « Toujours vouvoyer les clients » ; (b) la marche à suivre pour rédiger un devis ; (c) « La page Livraison a été réécrite hier, il reste les tarifs pour la Belgique » ; (d) le mot de passe de la boutique en ligne.
3. Vous utilisez deux harness sur votre PC et un troisième sur votre portable. Dans la solution « Skillshare et GitHub », à quoi sert Skillshare, et à quoi sert GitHub ?
4. Repérez les erreurs dans ce raisonnement : « Mon dépôt GitHub est privé. Je peux donc y noter la clé API de ma boutique. Si je change d'avis, j'effacerai la ligne. »
5. Un agent a écrit dans le journal commun : « Le transporteur baisse ses tarifs de 5 % », alors qu'il s'agit d'une hausse. Que risque-t-il de se passer ? Quelle habitude limite ce risque ?
6. Vous utilisez un chatbot sur votre téléphone et un agent à la demande sur votre PC. La mémoire intégrée du chatbot suffit-elle pour que l'agent connaisse vos projets ? Pourquoi ?

??? success "Corrigé"
    1. Le modèle n'a rien appris : il est **figé** après son entraînement. L'information de lundi était dans le **contexte** de la session de lundi, qui a disparu avec elle. Pour qu'elle reste, il faut l'écrire dans un fichier que l'agent relit : une note sur le client ou le projet, avec, dans le fichier d'instructions, la demande de lire les notes en arrivant et de les compléter en partant.
    2. (a) Dans le **fichier d'instructions** : c'est une règle, à relire à chaque session. (b) Dans une **skill** : c'est un savoir-faire, ouvert seulement quand on demande un devis. (c) Dans le **journal** ou la note du projet : c'est un souvenir de ce qui a été fait. (d) Dans **aucun** des trois : un mot de passe va dans un coffre-fort de secrets.
    3. **Skillshare** garde un dossier central de skills et le répartit entre les harness **d'un même appareil** : les deux harness du PC voient les mêmes skills. **GitHub** conserve ce dossier central en ligne et le transporte **d'un appareil à l'autre** : le portable récupère la dernière version, puis Skillshare la répartit à son tour.
    4. Il y a deux erreurs. Un dépôt privé n'est pas un coffre-fort de secrets : son contenu est relu par les agents, donc envoyé au modèle, et recopié sur tous vos appareils ; un compte piraté ou un dépôt rendu public par mégarde exposerait la clé. Et effacer la ligne ne suffit pas : l'ancienne version reste dans l'historique de Git. Une clé API va dans un coffre-fort de secrets ; si elle a été notée dans la mémoire, il faut la remplacer par une nouvelle.
    5. Tous les agents qui lisent le journal prendront cette phrase pour un fait. L'un d'eux peut, par exemple, baisser les frais de port affichés sur le site. L'erreur se répète alors dans leur travail, sur tous les appareils. L'habitude qui limite ce risque : relire régulièrement ce que les agents écrivent dans la mémoire, et corriger. L'historique de Git aide à retrouver quel agent a écrit la ligne, et quand.
    6. Non. La mémoire intégrée appartient à l'application du chatbot : elle vous suit sur vos appareils **dans cette application**, mais un agent à la demande ne la lit pas forcément, et un agent d'un autre fabricant ne la lit pas du tout. Pour partager des informations entre des agents différents, il faut des fichiers que tous peuvent lire : un fichier d'instructions et un dossier de notes, synchronisés entre les appareils.

## Ressources

- [Claude Code — fichiers d'instructions et mémoire](https://code.claude.com/docs/en/memory) — Les fichiers `CLAUDE.md` et `AGENTS.md`, et les notes que Claude Code prend lui-même
- [AGENTS.md](https://agents.md) — Le format ouvert des fichiers d'instructions pour agents
- [Skillshare — documentation](https://skillshare.runkids.cc/docs/) — Répartir ses skills entre plusieurs harness et plusieurs appareils
- [GitHub — gérer des skills avec GitHub CLI](https://blog.github.com/changelog/2026-04-17-manage-agent-skills-with-github-cli/) — L'annonce de cette fonction du logiciel en ligne de commande de GitHub
- [Obsidian](https://obsidian.md) — Application de notes en Markdown
- [Obsidian Git](https://github.com/Vinzent03/obsidian-git) — Module complémentaire qui suit un dossier de notes avec Git
- [Syncthing](https://syncthing.net) — Synchronisation de dossiers entre appareils, sans service en ligne

Partie précédente : [Les skills des agents IA](skills-agents-ia.md) · Partie suivante : [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
