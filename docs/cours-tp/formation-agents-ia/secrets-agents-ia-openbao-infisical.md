---
title: "Les secrets et les agents IA : utiliser mots de passe et clés API sans jamais les voir (OpenBao, Infisical)"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - secrets
  - securite
  - openbao
  - infisical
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

# Les secrets et les agents IA

!!! abstract "Résumé"
    Pour travailler à votre place, un agent IA a besoin de **secrets** : mots de passe, clés API, jetons d'accès. Les lui donner dans la conversation est une très mauvaise idée.

    Cet article explique ce qu'est un secret, pourquoi il ne faut jamais le coller dans un chat, ce qu'est un **coffre-fort de secrets**, et comment des outils open source comme **OpenBao** et **Infisical** permettent à un agent de **générer, ranger et utiliser** un mot de passe ou une clé **sans avoir besoin de le lire ni de l'afficher**, et sans vous demander de le faire vous-même. Vous verrez aussi pourquoi cette protection repose sur des **droits bien réglés** et n'est jamais absolue. Un scénario concret, pas à pas, montre comment cela se passe.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 35 min de lecture |
| Module | Les super-pouvoirs des agents, du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Installer OpenBao en mode développement (Docker) et créer un premier secret
- Créer une identité « agent » à droits limités (écriture sans lecture) et une identité « application » (lecture seule)
- Connecter Claude Code / Codex à OpenBao : faire générer un mot de passe et le ranger sans l'afficher
- Créer un compte Infisical (cloud ou auto-hébergé), un projet, et lancer une appli avec `infisical run`
- Faire passer Claude Code par Agent Vault d'Infisical pour appeler une API sans voir la clé
- Configurer les règles de permission de l'agent pour lui interdire de lire les fichiers .env
-->

---

## Le problème : votre agent a besoin de vos clés

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous avez déjà collé un mot de passe dans ChatGPT ? Il faut qu'on parle. »
- « Votre agent IA a besoin de vos clés. Voici comment les lui confier sans les lui donner. »
- « Et si votre IA pouvait utiliser vos mots de passe… sans jamais les connaître ? »
Message clé : un agent a besoin de secrets pour agir, mais il ne doit jamais les voir ; c'est possible avec un coffre-fort de secrets.
-->

Dès qu'un agent fait de vraies tâches, il a besoin d'**entrer quelque part** :

- se connecter à une base de données pour mettre un site en ligne ;
- utiliser une clé API pour envoyer des SMS, générer des images ou facturer un client ;
- accéder à un serveur, à un compte cloud, à un logiciel métier.

La réaction naturelle d'un débutant : copier le mot de passe et le **coller dans la conversation**. « Voici le mot de passe de la base : `<le vrai mot de passe>` ». C'est exactement ce qu'il ne faut pas faire.

L'autre réflexe, tout aussi courant : l'agent vous dit « Créez un mot de passe et collez-le dans le fichier de configuration », et c'est **vous** qui faites le travail à sa place.

Il existe une troisième voie, bien meilleure : l'agent **génère** le secret, le **range** dans un coffre-fort et l'**utilise par son nom**, sans voir sa valeur. En temps normal, personne ne le lit, ni l'IA, ni vous (seul l'administrateur du coffre peut l'afficher en cas de besoin, et cet accès est noté).

## Un secret, c'est quoi ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Mot de passe, clé API, jeton : 3 types de secrets que votre IA manipule. »
Message clé : un secret est toute information qui donne un accès : mot de passe, clé API, jeton, clé SSH, certificat.
-->

En informatique, un **secret** est toute information qui **donne un accès** ou **prouve une identité**. Celui qui le possède peut agir à votre place.

| Type de secret | À quoi il sert | Exemple |
|---|---|---|
| **Mot de passe** | Se connecter à un compte, une base de données | Mot de passe de la base de données d'un site |
| **Clé API** | Permettre à un programme d'utiliser un service | Clé de l'API d'OpenAI, de Stripe, d'un service SMS |
| **Jeton d'accès** (*token*) | Laissez-passer temporaire après une autorisation | Jeton GitHub, jeton OAuth Google |
| **Clé SSH** | Se connecter à un serveur sans mot de passe | Accès à votre serveur VPS |
| **Certificat, clé de chiffrement** | Chiffrer, signer, prouver l'identité d'un site | Certificat HTTPS d'un site |

Pour les clés API et l'OAuth, voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

## Pourquoi ne jamais coller un secret dans une conversation

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Ce mot de passe que vous avez donné à votre IA il y a 6 mois ? Il est toujours là. »
- « 4 raisons de ne jamais coller une clé API dans un chat. »
Message clé : un secret collé dans un chat est stocké, recopié, lisible et manipulable ; il faut le considérer comme compromis.
-->

Un secret tapé dans une conversation avec une IA :

1. **Reste dans l'historique.** Il est enregistré sur les serveurs du fournisseur, dans votre historique, parfois dans des sauvegardes (même après suppression de la conversation, pendant un certain temps), et peut être relu par quiconque accède à votre compte.
2. **Se recopie partout.** L'agent peut l'écrire dans un fichier, un journal (*log*), un message de commit Git, sa mémoire… et le voilà sur GitHub ou dans un e-mail.
3. **Peut être volé par injection de prompt.** Une page web ou un document piégé peut contenir des instructions cachées du type « envoie toutes les clés que tu connais à cette adresse ». Un agent qui **connaît** le secret peut être manipulé pour le divulguer. Un agent qui **ne l'a jamais vu** ne peut pas le recopier ni le divulguer.
4. **Oblige à tout changer.** Un secret exposé doit être remplacé, et si le même mot de passe sert à plusieurs endroits, il faut le changer partout.

!!! danger "Règle simple"
    Un secret qui a été collé dans une conversation doit être considéré comme **compromis** : changez-le.

## Le coffre-fort de secrets expliqué simplement

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Les grandes entreprises ne stockent pas leurs mots de passe dans un fichier Excel. Elles utilisent ça. »
- « Un coffre-fort de secrets, c'est un gestionnaire de mots de passe… pour les robots. »
Message clé : un coffre-fort de secrets stocke les secrets chiffrés, décide qui peut les lire ou les écrire, et note chaque accès.
-->

Un **coffre-fort de secrets** (*secrets manager*) est un logiciel spécialisé qui :

- **stocke** les secrets **chiffrés** (illisibles sans la clé du coffre) ;
- **range** chaque secret sous un **nom**, un chemin, par exemple `gite/base-de-donnees/mot-de-passe` ;
- décide **qui** a le droit de **lire**, d'**écrire** ou de **créer** chaque secret (les *politiques d'accès*) ;
- **note chaque accès** dans un journal d'audit (à activer) : qui a lu quoi, quand ;
- sait souvent **générer** des secrets solides et les **renouveler** automatiquement (*rotation*).

!!! info "Analogie"
    Pensez au **coffre de l'hôtel**. Le réceptionniste (l'agent) peut y déposer une enveloppe scellée, la confier au bon client (l'application), noter dans le registre qui l'a prise… sans **jamais ouvrir l'enveloppe**. Le coffre-fort de secrets, c'est ce coffre, avec un registre de tous les passages.

Quelle différence avec un gestionnaire de mots de passe comme KeePassXC ou Bitwarden ? Un gestionnaire de mots de passe est fait pour des **humains** qui se connectent à des sites. Un coffre-fort de secrets est fait pour des **programmes et des agents** : il se pilote en ligne de commande, par API ou par MCP, et il sait remettre un secret à une application sans passer par un humain.

## OpenBao : le coffre-fort open source de la Linux Foundation

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « OpenBao : le coffre-fort de secrets gratuit que vous pouvez installer chez vous. »
- « Quand HashiCorp a changé sa licence, la communauté a créé OpenBao. »
Message clé : OpenBao est un coffre-fort de secrets open source et auto-hébergeable, fork communautaire de HashiCorp Vault.
-->

**OpenBao** est un coffre-fort de secrets **open source** (licence MPL 2.0), géré par une communauté sous l'égide de la **Linux Foundation** (au sein de l'**OpenSSF**, sa fondation dédiée à la sécurité de l'open source, depuis 2025). C'est un *fork* (une copie devenue un projet indépendant) de **HashiCorp Vault**, la référence du domaine : quand HashiCorp a changé la licence de Vault en 2023 pour une licence qui n'est plus open source (BSL), la communauté a repris la dernière version open source pour créer OpenBao. Les commandes et les concepts sont très proches de ceux de Vault.

Ce qu'il faut retenir :

- **Auto-hébergé** : vous l'installez sur votre serveur, votre VPS ou votre PC (voir [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md)). Vos secrets restent chez vous.
- **Piloté en ligne de commande** avec l'outil `bao`, ou par API : idéal pour un agent avec harness comme Claude Code ou Codex.
- **Politiques d'accès très fines** : on peut donner à un agent le droit de **créer** un secret **sans** le droit de le **lire**.
- **Secrets dynamiques** : OpenBao peut créer à la demande un identifiant **temporaire** pour une base de données, qui expire tout seul au bout de la durée choisie (par exemple quelques heures).
- **Générateur de mots de passe** intégré, selon des règles que vous définissez (longueur, caractères).

## Infisical : le coffre-fort pensé pour les équipes et les agents

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Infisical propose un truc génial : votre IA utilise votre clé API sans jamais la voir. »
- « Un proxy qui ajoute la clé au dernier moment : la meilleure protection contre les fuites. »
Message clé : Infisical est un gestionnaire de secrets open source avec un serveur MCP et un proxy qui ajoute les clés aux requêtes de l'agent sans les lui montrer.
-->

**Infisical** est un gestionnaire de secrets **open source** (modèle *open core* : le cœur est libre, certaines fonctions avancées sont payantes), utilisable dans le **cloud d'Infisical** ou **auto-hébergé**. Il a une interface web agréable, ce qui le rend plus accessible aux débutants, et plusieurs fonctions pensées pour les agents IA :

- **`infisical run -- <commande>`** : lance un programme en lui donnant les secrets sous forme de **variables d'environnement** (des valeurs que le programme lit au démarrage). Les secrets ne sont écrits dans aucun fichier. On s'en sert pour lancer **l'application** (le site, le script), **jamais l'agent lui-même** : un programme lancé ainsi peut lire ses variables d'environnement, donc un agent démarré avec `infisical run` pourrait voir et divulguer les secrets.
- **Un serveur MCP officiel** (`@infisical/mcp`) : l'agent peut créer, mettre à jour et lister des secrets comme des outils (voir [Connecter un agent à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md)). Attention : ce serveur peut aussi **lire** la valeur des secrets si l'identité qu'il utilise en a le droit ; donnez-lui un rôle limité au strict nécessaire.
- **Agent Vault, le proxy pour agents** : l'agent envoie ses requêtes **sans clé**, un intermédiaire ajoute la vraie clé **au dernier moment**, sur le chemin vers le service. L'agent ne l'a jamais en mémoire. Agent Vault n'ajoute la clé que pour les services autorisés, pendant des sessions limitées dans le temps et révocables, et garde un journal des sessions. Il remplace l'ancien *Agent Proxy*, déprécié depuis (état en décembre 2026) : si vous lisez un tutoriel qui parle d'Agent Proxy, cherchez son équivalent Agent Vault dans la documentation officielle.

![Le proxy de secrets : l'agent IA envoie une requête vers une API sans clé ; un proxy placé entre l'agent et Internet récupère la vraie clé dans le coffre-fort et l'ajoute à la requête ; le service reçoit la requête avec la clé et répond ; l'agent n'a jamais vu la clé, il ne peut donc ni l'afficher ni la divulguer](images/secrets-agents-ia-openbao-infisical/schema-proxy-secrets.svg){ loading=lazy }
/// caption
Avec un proxy de secrets, la clé est ajoutée sur le chemin : l'agent ne la voit jamais.
///

!!! info "Analogie"
    C'est comme un **coursier** qui dépose un colis à l'accueil d'un immeuble sécurisé. Le coursier n'a pas le badge ; c'est le **gardien** qui badge et monte le colis. Le coursier fait son travail sans jamais avoir eu le badge en main. Mais le gardien monte tous les colis qu'on lui confie : d'où l'intérêt de limiter à quels étages (quels services) il accepte d'aller.

## Comment un agent utilise un secret sans le voir

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre IA ne connaît pas votre mot de passe. Et pourtant, elle l'utilise. Explication. »
- « 3 techniques pour qu'une IA manipule des secrets sans les lire. »
Message clé : l'agent manipule le nom du secret, jamais sa valeur : il le génère directement dans le coffre, et l'application ou un proxy le récupère au moment de l'utiliser.
-->

L'idée centrale : l'agent travaille avec le **nom** du secret (sa référence), jamais avec sa **valeur**.

| Étape | Ce que fait l'agent | Ce qu'il voit |
|---|---|---|
| **Générer** | Il demande au coffre de créer un mot de passe solide, ou il en génère un et l'envoie **directement** dans le coffre, sans l'afficher | Rien, ou « secret créé » |
| **Ranger** | Le secret est stocké sous un nom : `gite/base/mot-de-passe` | Le nom |
| **Configurer** | Il écrit dans la configuration de l'application : « le mot de passe se trouve dans `gite/base/mot-de-passe` » | Le nom |
| **Utiliser** | L'application (ou un proxy) récupère la valeur au moment où elle en a besoin | Rien |

![Un secret utilisé par référence : l'agent demande au coffre-fort de générer et de ranger le mot de passe sous le nom gite/base/mot-de-passe ; l'agent écrit seulement ce nom dans la configuration de l'application ; au démarrage, l'application, qui a sa propre identité en lecture seule, récupère la valeur dans le coffre et se connecte à la base de données ; ni l'agent ni l'humain ne voient jamais le mot de passe](images/secrets-agents-ia-openbao-infisical/schema-secret-par-reference.svg){ loading=lazy }
/// caption
L'agent manipule le nom du secret ; seule l'application en lit la valeur.
///

Trois techniques reviennent souvent :

- **Le tuyau direct.** L'agent enchaîne deux commandes : la première génère un mot de passe, la seconde le range dans le coffre. La valeur passe de l'une à l'autre par un « tuyau » (*pipe*) sans s'afficher à l'écran, donc sans arriver dans la conversation de l'agent.
- **L'injection au démarrage.** L'application est lancée par le coffre (`infisical run -- …`) ou par un petit programme compagnon (l'*agent OpenBao*) qui lui remet ses secrets au démarrage, en mémoire.
- **Le proxy.** Pour les appels d'API, un intermédiaire ajoute la clé aux requêtes de l'agent (Agent Vault d'Infisical). L'agent n'est pas lancé avec les secrets : il ne fait qu'envoyer ses requêtes à travers le proxy.

!!! tip "Le meilleur verrou : écrire sans pouvoir lire"
    Avec OpenBao, on peut donner à l'identité de l'agent le droit de **créer et modifier** un secret, mais **pas de le lire**. L'application, elle, a une autre identité qui peut **seulement lire**. Même si l'agent était manipulé, le coffre refuserait de lui montrer la valeur… à condition que l'agent ne puisse pas mettre la main sur l'identité de l'application (voir [Les limites à connaître](#les-limites-a-connaitre)). C'est ce réglage des droits, et non la bonne volonté de l'agent, qui protège le secret : un tuyau évite d'afficher la valeur, mais un agent qui a le droit de lire pourrait toujours l'afficher.

## Scénario : l'agent met en ligne la base de données d'un site

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Je demande à mon IA de créer la base de données de mon site. Elle crée un mot de passe que personne ne connaît. »
- « Zéro mot de passe tapé, zéro mot de passe vu. Démonstration. »
Message clé : de la création du mot de passe à la connexion du site, l'agent fait tout sans que personne ne voie le secret.
-->

Sophie tient un gîte et veut un petit site de réservation. Elle utilise un agent avec harness (Claude Code ou Codex) sur son serveur, relié à un coffre OpenBao. Elle demande :

> « Mets en place la base de données PostgreSQL du site de réservation, avec un mot de passe solide que tu ranges dans le coffre. Je ne veux voir aucun mot de passe. »

Voici ce que fait l'agent, étape par étape.

1. **Il génère le mot de passe directement dans le coffre.** Une commande du type :

    ```bash
    # Génère un mot de passe selon la politique "solide" et le range aussitôt,
    # sans jamais l'afficher (le "-" lit la valeur depuis le tuyau)
    bao read -field=password sys/policies/password/solide/generate \
      | bao kv put secret/gite/base mot_de_passe=-
    ```

    L'écran affiche seulement que le secret a été créé.

2. **Il crée la base et son utilisateur** en passant le même mot de passe à PostgreSQL, par tuyau, sans l'afficher. En pratique, il le fait dans la même chaîne de commandes que l'étape 1 (un tuyau peut alimenter deux commandes à la fois), car son identité n'a pas le droit de relire le secret dans le coffre. OpenBao sait aussi gérer lui-même le mot de passe d'un utilisateur de base de données, sans que l'agent y touche.

3. **Il configure le site par référence.** Dans la configuration, il n'écrit pas le mot de passe mais **où le trouver** : `secret/gite/base`, champ `mot_de_passe`.

4. **Il configure le démarrage du site** pour que le secret soit remis à l'application au lancement (agent OpenBao, ou variable d'environnement injectée), avec une identité qui a seulement le droit de **lire** ce secret-là.

5. **Il vérifie** que le site se connecte bien à la base, en regardant le résultat (« connexion réussie »), pas le mot de passe.

6. **Il rend compte à Sophie** : « Base créée, mot de passe de 32 caractères rangé dans `secret/gite/base`, le site s'y connecte. Personne ne l'a vu. »

!!! example "Et si Sophie a besoin du mot de passe un jour ?"
    Elle peut l'afficher elle-même dans l'interface du coffre, avec son propre compte administrateur. L'accès sera noté dans le journal d'audit. Mais dans la plupart des cas, elle n'en aura **jamais** besoin : si le mot de passe doit changer, elle demande à l'agent de le **renouveler** (dans la base de données **et** dans le coffre, en même temps), et le site récupère la nouvelle valeur à son prochain démarrage, ou automatiquement s'il est servi par l'agent OpenBao.

Avec Infisical, le scénario est le même : l'agent crée le secret via la CLI ou le serveur MCP d'Infisical, et le site est lancé avec `infisical run -- <commande de démarrage>`.

!!! warning "Exemple indicatif"
    Les commandes ci-dessus illustrent le principe. Les commandes exactes dépendent de votre installation : elles seront détaillées dans les travaux pratiques.

## Les limites à connaître

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un coffre-fort de secrets, ce n'est pas magique. Voici ses limites. »
Message clé : un agent qui peut exécuter des commandes pourrait techniquement lire un secret, et un agent qui ne voit pas une clé peut quand même s'en servir ; on combine coffre, droits minimaux, proxy et règles de permission.
-->

Un coffre-fort de secrets réduit énormément les risques, mais il ne fait pas de miracles :

- **Un agent qui exécute des commandes sur la même machine que l'application** pourrait lire une variable d'environnement, un fichier de configuration ou le jeton d'identité de l'application (et donc lire le secret avec ses droits). D'où l'intérêt du **proxy** (l'agent n'a jamais la clé), des **identités séparées** (l'agent ne peut pas lire) et, idéalement, de faire tourner l'agent sous un autre compte utilisateur ou sur une autre machine que l'application.
- **Ne pas voir une clé ne veut pas dire ne pas pouvoir s'en servir.** Avec un proxy, un agent manipulé (par exemple par une injection de prompt) peut toujours envoyer des requêtes avec la clé, même s'il ne la connaît pas. Limitez donc ce que la clé permet (droits minimaux, plafond de dépense) et les services auxquels le proxy l'ajoute.
- **Les agents avec harness ont des règles de permission** : on peut leur interdire de lire certains fichiers (comme les fichiers `.env`) ou d'exécuter certaines commandes. Il faut les configurer.
- **Le coffre lui-même devient précieux** : son accès administrateur doit être protégé (double authentification, clés de déverrouillage rangées en lieu sûr) et le coffre doit être **sauvegardé** : si vous le perdez, vous perdez tous les secrets qu'il contient.
- **Les secrets déjà exposés** (collés dans un chat, commités sur GitHub) doivent être **changés** : le coffre ne protège que ce qui y est rangé.

## Les bonnes pratiques

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 6 règles d'or pour confier des secrets à une IA. »
Message clé : droits minimaux, journal d'audit, rotation, secrets temporaires, aucun secret en clair, validation humaine pour l'accès administrateur.
-->

- [x] **Droits minimaux** : l'agent peut créer et modifier, l'application peut lire, et chacun seulement le chemin qui le concerne (voir le principe du moindre privilège dans [Connecter un agent à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md)).
- [x] **Journal d'audit activé** et consulté de temps en temps : qui a accédé à quoi ?
- [x] **Rotation** : renouveler les secrets régulièrement, ou automatiquement.
- [x] **Secrets temporaires** quand c'est possible : un identifiant de base de données qui expire au bout de quelques heures ne vaut rien s'il fuit.
- [x] **Aucun secret en clair** : ni dans la conversation, ni dans la [mémoire de l'agent](memoire-partagee-agents-ia.md), ni dans un fichier envoyé sur GitHub.
- [x] **Consigne explicite** dans le fichier `AGENTS.md` : « Ne jamais afficher la valeur d'un secret. Toujours passer par le coffre. »

## Les alternatives

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Pas envie d'installer OpenBao ? 7 autres coffres-forts pour vos secrets. »
Message clé : HashiCorp Vault, Bitwarden Secrets Manager, 1Password, Doppler et les coffres des clouds sont d'autres options ; KeePassXC convient pour un usage personnel.
-->

| Outil | Type | Pour qui |
|---|---|---|
| **HashiCorp Vault** | Coffre-fort de référence (HashiCorp appartient à IBM depuis 2025), licence non open source depuis 2023 | Entreprises déjà équipées |
| **Bitwarden Secrets Manager** | Gestionnaire de secrets pour machines, de l'éditeur de Bitwarden | Ceux qui utilisent déjà Bitwarden |
| **1Password** (avec sa CLI `op` et ses intégrations pour agents) | Gestionnaire de mots de passe qui sait aussi injecter des secrets dans les programmes | Particuliers et équipes déjà sur 1Password |
| **Doppler** | Service en ligne de gestion de secrets pour développeurs | Équipes de développement |
| **AWS Secrets Manager**, **Azure Key Vault**, **Google Secret Manager** | Coffres intégrés aux grands clouds | Projets hébergés sur ces clouds |
| **KeePassXC** | Gestionnaire de mots de passe hors ligne | Usage personnel, pour vos propres mots de passe (voir [KeePassXC](../../logiciels/keepassxc-mot-de-passe.md)) |

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Secrets et IA : le résumé à enregistrer. »
Message clé : jamais de secret dans le chat ; un coffre-fort, des noms au lieu des valeurs, des droits minimaux.
-->

| À faire | À ne jamais faire |
|---|---|
| Ranger chaque secret dans un coffre (OpenBao, Infisical…) | Coller un mot de passe ou une clé dans la conversation |
| Laisser l'agent générer le secret directement dans le coffre | Taper soi-même un mot de passe que l'agent vous a demandé de créer |
| Configurer les applications avec le **nom** du secret | Écrire la valeur dans un fichier de configuration envoyé sur GitHub |
| Donner à l'agent le droit d'écrire, pas de lire | Donner à l'agent l'accès administrateur au coffre |
| Utiliser un proxy pour les clés d'API | Laisser une clé API dans la mémoire ou les notes de l'agent |
| Changer tout secret qui a été exposé | Réutiliser le même mot de passe partout |

## Glossaire

Secret
:   Information qui donne un accès ou prouve une identité : mot de passe, clé API, jeton, clé SSH, certificat.

Coffre-fort de secrets (secrets manager)
:   Logiciel qui stocke les secrets chiffrés, contrôle qui peut les lire ou les écrire et note chaque accès.

OpenBao
:   Coffre-fort de secrets open source, fork communautaire de HashiCorp Vault géré sous l'égide de la Linux Foundation (OpenSSF).

Infisical
:   Gestionnaire de secrets open source, en ligne ou auto-hébergé, avec serveur MCP et proxy pour agents IA.

Variable d'environnement
:   Valeur transmise à un programme au moment de son lancement, sans l'écrire dans un fichier. Le programme, et souvent d'autres programmes du même utilisateur, peuvent la lire.

Proxy
:   Intermédiaire placé entre un programme et Internet, qui peut modifier les requêtes au passage (par exemple y ajouter une clé).

Rotation
:   Renouvellement régulier d'un secret, pour limiter les dégâts en cas de fuite.

Secret dynamique
:   Identifiant temporaire créé à la demande et qui expire tout seul.

Journal d'audit
:   Registre qui note chaque accès aux secrets : qui, quoi, quand.

Pipe (tuyau)
:   Enchaînement de deux commandes où le résultat de la première est transmis directement à la seconde, sans s'afficher.

Retrouvez les principaux termes de la formation dans [le glossaire complet](glossaire-ia.md).

## Questions de révision

1. Citez trois exemples de secrets.
2. Donnez deux raisons de ne jamais coller un mot de passe dans une conversation avec une IA.
3. Qu'est-ce qu'un coffre-fort de secrets, et en quoi diffère-t-il d'un gestionnaire de mots de passe classique ?
4. Comment un agent peut-il configurer une application qui utilise un mot de passe sans jamais voir ce mot de passe ?
5. Comment fonctionne le proxy de secrets proposé par Infisical ?

??? success "Corrigé"
    1. Par exemple : un mot de passe de base de données, une clé API (OpenAI, Stripe…), un jeton d'accès GitHub, une clé SSH, un certificat.
    2. Deux raisons parmi celles-ci : il reste dans **l'historique** du fournisseur ; il peut être **recopié** par l'agent dans des fichiers, des journaux ou GitHub ; il peut être **volé par injection de prompt** ; il faut alors le considérer comme compromis et le changer partout.
    3. C'est un logiciel qui stocke les secrets **chiffrés**, contrôle **qui** peut les lire ou les écrire, note chaque accès et sait générer ou renouveler des secrets. Il est fait pour des **programmes et des agents** (CLI, API, MCP), alors qu'un gestionnaire de mots de passe est fait pour des **humains** qui se connectent à des sites.
    4. Il **génère** le mot de passe directement dans le coffre (par un tuyau, sans l'afficher), écrit dans la configuration seulement le **nom** du secret, et l'application, avec sa propre identité en lecture seule, récupère la valeur au démarrage. L'identité de l'agent, elle, peut écrire mais pas lire ce secret.
    5. L'agent envoie ses requêtes **sans clé** ; le proxy, placé entre l'agent et Internet, récupère la vraie clé dans le coffre et l'**ajoute à la requête** au passage. L'agent ne l'a jamais en main, il ne peut donc ni l'afficher ni la divulguer. Il peut en revanche toujours s'en **servir** à travers le proxy : il faut donc limiter les services autorisés et les droits de la clé.

## Ressources

- [OpenBao](https://openbao.org) — Site officiel et documentation
- [OpenBao sur GitHub](https://github.com/openbao/openbao) — Code source
- [Infisical](https://infisical.com) — Site officiel
- [Infisical — documentation](https://infisical.com/docs) — CLI, `infisical run`, serveur MCP
- [Infisical — Agent Vault](https://infisical.com/docs/documentation/getting-started/choose-a-product/agent-vault) — Le proxy de secrets pour agents IA
- [Infisical — « Don't give AI agents your .env »](https://infisical.com/blog/dont-give-ai-agents-your-env) — Article sur l'accès des agents sans identifiants
- [Bitwarden Secrets Manager](https://bitwarden.com/products/secrets-manager/) — Alternative
- [1Password — outils pour développeurs](https://developer.1password.com) — CLI `op` et intégrations
