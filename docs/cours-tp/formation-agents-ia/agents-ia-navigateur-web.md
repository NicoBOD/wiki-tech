---
title: "Les agents IA et le navigateur web : une IA qui clique, remplit et réserve à votre place"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - navigateur
  - automatisation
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

# Les agents IA et le navigateur web

!!! abstract "Résumé"
    Un agent IA peut faire une bonne partie de ce que vous faites dans un navigateur web : lire une page, cliquer, remplir un formulaire, faire défiler, télécharger un fichier. Cette page explique comment un agent « voit » et pilote un site, avec la même boucle que les agents à la demande. Elle donne des exemples concrets, présente les logiciels qui le font, puis détaille les limites : lenteur, tests « Je ne suis pas un robot », sites qui changent, pages piégées. Elle dit aussi ce qu'il faut savoir sur les paiements et les mots de passe, et quand il vaut mieux passer par un connecteur.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 20 min de lecture |
| Module | Module 4, « Équiper un agent », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-17 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Installer l'extension Claude dans Chrome et lui faire remplir un formulaire de contact de test
- Confier à ChatGPT (onglet de travail, navigateur dans le cloud) la comparaison de trois devis en ligne ; vérifier d'abord quels sites sont pris en charge
- Utiliser le navigateur intégré d'Antigravity pour essayer un petit site
- Ajouter le connecteur MCP Playwright à Claude Code ou à Codex et faire télécharger des factures sur un site de démonstration
- Créer un profil de navigateur réservé à l'agent (séparé de son profil personnel)
- Essayer la connexion à un site de test avec des identifiants enregistrés dans un gestionnaire de mots de passe
-->

---

## Une IA qui utilise le web comme vous

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « J'ai regardé une IA remplir un formulaire administratif. Voici ce qui s'est passé. »
- « Votre IA peut cliquer, taper et réserver à votre place. Dans certaines limites. »
- « Une bonne partie de ce que vous faites dans Chrome, une IA peut le faire. Pas tout. »
Message clé : un agent IA peut piloter un navigateur comme vous le feriez : lire, cliquer, taper, faire défiler, télécharger. C'est le chemin qui existe sur presque tous les sites.
-->

Un chatbot peut vous **dire** comment remplir un formulaire. Un agent peut le **remplir lui-même** : il ouvre le site, lit la page, clique sur les bons boutons, tape les informations, passe à la page suivante et vous montre le résultat. On appelle **agent web** un agent qui pilote ainsi un navigateur.

La plupart des démarches du quotidien se font dans un navigateur, et beaucoup de sites n'ont **pas d'autre porte d'entrée** pour un agent : ni connecteur (un petit programme qui relie l'agent à un service), ni logiciel en ligne de commande (voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md)). Le navigateur est la porte qui existe presque partout.

!!! info "Analogie"
    C'est comme confier votre ordinateur à un assistant patient, assis à côté de vous. Vous lui dites : « Prends-moi rendez-vous chez le garage jeudi matin. » Il ouvre le site du garage, cherche le créneau, remplit le formulaire, puis vous le montre avant de cliquer sur « Confirmer ».

## Comment un agent « voit » et pilote une page

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Comment une IA voit un site web ? Pas comme vous le pensez. »
- « Réfléchir, agir, observer, recommencer : la même boucle, avec un navigateur. »
- « Pourquoi un agent web met dix minutes là où vous en mettez deux. »
Message clé : un agent web travaille avec la même boucle que tout agent (réfléchir, agir, observer, recommencer) ; seuls les outils changent : cliquer, taper, faire défiler, et observer la page par une capture d'écran ou par sa structure.
-->

Un agent qui pilote un navigateur travaille avec **la même boucle** que les agents à la demande (voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md)) : réfléchir, agir, observer, recommencer. Seuls les **outils** changent. Au lieu de lire un fichier ou de lancer une commande, le harness (le programme qui exécute ce que le modèle décide) sait ouvrir une page, cliquer, taper du texte et faire défiler.

La tâche commence par l'ouverture de la page. Puis la boucle tourne :

1. **Réfléchir** : le modèle compare ce qu'il sait de la page à l'objectif (« je dois trouver le bouton *Prendre rendez-vous* ») et choisit la prochaine action.
2. **Agir** : le harness exécute cette action dans le navigateur : cliquer à un endroit précis, taper un texte, faire défiler, choisir dans une liste.
3. **Observer** : le harness renvoie au modèle le nouvel état de la page. Selon les logiciels, c'est une **capture d'écran** (une image de la page), la **structure** de la page (la liste de ses boutons, de ses champs et de ses liens), ou les deux.
4. **Recommencer** : tant que l'objectif n'est pas atteint, retour à l'étape 1.

[![La boucle d'un agent dans le navigateur, avec les mêmes verbes que pour tout agent : réfléchir (le modèle choisit la prochaine action selon l'objectif), agir (le harness clique, tape ou fait défiler dans le navigateur), observer (une capture d'écran ou la structure de la page revient au modèle), recommencer tant que la tâche n'est pas finie ; selon le réglage choisi, l'agent s'arrête avant une action sensible (payer, envoyer, se connecter) et demande votre accord](images/agents-ia-navigateur-web/schema-boucle-navigateur.svg){ loading=lazy }](images/agents-ia-navigateur-web/schema-boucle-navigateur.svg "Ouvrir le schéma en grand")
/// caption
Réfléchir, agir, observer, recommencer : la même boucle que pour tout agent, avec un navigateur pour outil.
///

Cette boucle tourne des dizaines de fois pour une seule tâche. Deux conséquences :

- un agent web est **plus lent** qu'une personne habituée au site : il découvre chaque page ;
- ce qu'il observe est **envoyé au modèle**. Une page qui affiche vos messages ou vos relevés est donc lue par le modèle, chez son fournisseur.

## Deux façons de faire : votre navigateur ou un navigateur dans le cloud

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre IA utilise-t-elle VOTRE navigateur ou le sien ? La différence compte. »
- « Dans votre navigateur, l'agent a vos comptes ouverts. Dans le cloud, il faut le connecter. »
Message clé : un agent peut piloter votre propre navigateur, avec vos comptes déjà connectés, ou un navigateur dans le cloud du fournisseur, qui travaille même quand votre ordinateur est éteint.
-->

Il y a deux façons de donner un navigateur à un agent. La seconde utilise le **cloud**, c'est-à-dire des ordinateurs du fournisseur, que l'on joint par Internet (voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md)).

| | Votre propre navigateur | Un navigateur dans le cloud |
|---|---|---|
| **Où il tourne** | Sur votre ordinateur. L'agent s'y ajoute par une extension (un module qu'on installe dans le navigateur), ou bien le navigateur a son assistant intégré | Sur un ordinateur du fournisseur, que l'agent pilote à distance |
| **Vos comptes** | Vous êtes déjà connecté à vos sites : l'agent agit avec ces comptes ouverts | Rien n'est connecté au départ : vous vous connectez vous-même, ou vous autorisez l'agent à utiliser des identifiants enregistrés (voir plus bas) |
| **Ce que vous voyez** | L'agent travailler en direct, dans un onglet | Une fenêtre de suivi, ou le résultat à la fin |
| **Votre ordinateur** | Doit rester allumé | Peut être éteint : l'agent continue |
| **Exemples** | Claude dans Chrome, Gemini dans Chrome, Comet, le navigateur d'Antigravity | Claude Duet, ChatGPT Dots, ChatGPT pour une tâche en plusieurs étapes |

[![Deux endroits où l'agent navigue : à gauche, sur votre ordinateur, une extension ou un navigateur à assistant intégré pilote votre propre navigateur, avec vos comptes déjà connectés ; l'ordinateur doit rester allumé. À droite, dans le cloud du fournisseur, l'agent pilote un navigateur sur un ordinateur distant ; il continue même quand votre ordinateur est éteint ; pour vos comptes, vous vous connectez vous-même ou vous l'autorisez à utiliser des identifiants enregistrés dans un gestionnaire de mots de passe](images/agents-ia-navigateur-web/schema-navigateur-local-ou-cloud.svg){ loading=lazy }](images/agents-ia-navigateur-web/schema-navigateur-local-ou-cloud.svg "Ouvrir le schéma en grand")
/// caption
Votre navigateur, avec vos comptes ouverts, ou un navigateur dans le cloud, qui travaille même en votre absence.
///

En pratique : dans votre navigateur, l'agent a d'emblée accès à tout ce qui y est ouvert. C'est commode, et c'est aussi le risque : un profil de navigateur réservé à l'agent le limite (voir plus bas). Dans le cloud, l'agent peut travailler en votre absence, mais il faut décider comment il se connecte à vos sites.

## Des exemples pour la vie de tous les jours

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 5 corvées en ligne que vous pouvez confier à un agent IA. »
- « Rendez-vous chez le dentiste, table au restaurant, formulaire de la mairie : ce que l'agent prépare pour vous. »
Message clé : démarches, rendez-vous, comparaisons et réservations peuvent être préparés par un agent web ; la validation finale reste la vôtre.
-->

!!! example "Remplir un formulaire administratif"
    « Remplis la demande d'inscription à la cantine sur le site de la mairie avec les informations de ce document, et arrête-toi avant d'envoyer. » L'agent lit le document, remplit chaque champ et joint les pièces demandées. Vous relisez, puis vous envoyez vous-même.

!!! example "Prendre un rendez-vous"
    « Trouve-moi un créneau chez un dentiste à moins de 10 km, un mardi ou un jeudi après 17 h, sur le site de prise de rendez-vous en ligne. » Même chose pour la révision de la voiture ou un rendez-vous chez le coiffeur.

!!! example "Comparer des prix ou des devis"
    « Compare le prix de cet aspirateur sur cinq sites marchands, frais de livraison compris, et fais-moi un tableau. » Contrôlez vous-même deux ou trois prix : l'agent peut mal lire une page.

!!! example "Réserver un restaurant ou une activité"
    « Réserve une table pour 6 samedi soir dans un restaurant italien du quartier, en terrasse si possible. Montre-moi ton choix avant de confirmer. » L'agent cherche, propose, remplit la réservation et attend votre accord.

!!! example "Faire de la veille"
    « Chaque lundi, regarde les nouvelles annonces de maisons dans ces trois villes et envoie-moi celles qui correspondent à mes critères. » Un agent proactif peut le faire chaque semaine, par une tâche planifiée (une tâche lancée à heure fixe) : voir [Les actions proactives des agents IA](actions-proactives-agents-ia.md).

## Des exemples pour le travail

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Les factures fournisseurs à télécharger chaque mois : une corvée à confier à un agent. »
- « Artisans, commerçants, indépendants : 5 tâches web à déléguer à une IA. »
Message clé : télécharger des factures, publier des annonces, remplir un fichier clients ou essayer un site sont des tâches web répétitives qu'un agent peut prendre en charge, une fois la question de la connexion réglée.
-->

!!! example "Télécharger ses factures fournisseurs"
    « Va dans mes espaces clients (téléphonie, électricité, fournitures), télécharge les factures du mois et range-les dans le dossier *Compta*. » Une corvée mensuelle que l'agent peut prendre en charge, une fois que vous vous êtes connecté vous-même à chaque espace client.

!!! example "Publier une annonce"
    « Prépare cette annonce de location saisonnière sur les deux plateformes que j'utilise, avec ces photos et ce texte adapté à chacune, et montre-moi le résultat avant de publier. » Même chose pour une offre d'emploi ou un objet à vendre.

!!! example "Créer un compte sur un service"
    « Crée un compte professionnel sur ce site de fournitures, avec l'adresse de l'entreprise. » L'agent remplit le formulaire. Trois choses vous reviennent : choisir le mot de passe, saisir le code de vérification reçu par SMS ou par mail, et accepter les conditions d'utilisation, parce qu'elles vous engagent.

!!! example "Remplir un logiciel en ligne"
    « Pour chaque carte de visite photographiée au salon, crée la fiche du contact dans notre fichier clients en ligne. » (Ce genre de logiciel s'appelle un CRM.) C'est utile quand le logiciel n'a pas de connecteur.

!!! example "Recopier les données d'une page"
    « Récupère le tableau des tarifs sur cette page et mets-le dans un tableau que je peux modifier. » Ou la liste des exposants d'un salon, les horaires d'une ligne de bus.

!!! example "Essayer un site web"
    « Parcours mon site comme un client : ajoute un produit au panier, remplis le formulaire de livraison, et dis-moi ce qui ne marche pas ou ce qui prête à confusion. » Les agents à la demande s'en servent aussi pour contrôler le site qu'ils viennent de modifier.

## Les logiciels qui pilotent un navigateur

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Anthropic, OpenAI, Google, Perplexity : chacun a son IA qui navigue. Le point. »
- « Extension, navigateur à assistant intégré ou navigateur dans le cloud : trois formes à connaître. »
Message clé : chaque grand acteur propose son agent web, sous la forme d'une extension, d'un navigateur à assistant intégré ou d'un navigateur dans le cloud ; les agents à la demande reçoivent un navigateur par un connecteur MCP.
-->

### Pour tout le monde

| Logiciel | Fabricant | Forme |
|---|---|---|
| **Claude dans Chrome** | Anthropic | Extension pour le navigateur Chrome : Claude lit et pilote vos onglets |
| **Gemini dans Chrome** | Google | Gemini intégré au navigateur Chrome, qui peut enchaîner des actions à votre place |
| **Comet** | Perplexity | Navigateur web avec un assistant intégré, qui peut agir sur les pages |
| **ChatGPT** | OpenAI | Pour une tâche en plusieurs étapes, ChatGPT peut utiliser un navigateur dans le cloud, sur les sites pris en charge |
| **ChatGPT Dots** | OpenAI | Agents proactifs, qui naviguent avec leur propre navigateur dans le cloud |
| **Claude Duet** | Anthropic | Agent proactif qui travaille sur son propre ordinateur dans le cloud, navigateur compris |

Duet et les Dots sont présentés dans [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md).

### Pour les agents à la demande

Un agent à la demande, comme Claude Code ou Codex (voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md)), n'a pas de navigateur au départ. On lui en donne un avec un **connecteur MCP**, qui lui ajoute les outils nécessaires : ouvrir une page, cliquer, taper.

| Logiciel | Fabricant | Forme |
|---|---|---|
| **Navigateur d'Antigravity** | Google | Navigateur intégré à Antigravity, que l'agent pilote pour essayer ce qu'il vient de créer |
| **Playwright MCP** | Microsoft (open source) | Connecteur MCP qui donne un navigateur à piloter à Claude Code, Codex, Kilo Code et d'autres |
| **Chrome DevTools MCP** | Google (open source) | Connecteur MCP qui permet à un agent d'inspecter et de piloter le navigateur Chrome |

Les offres, les prix et les pays de disponibilité changent souvent : voir [Repères du moment](reperes-prix-disponibilites.md).

!!! tip "Logiciels similaires"
    D'autres navigateurs intègrent un assistant capable d'agir sur les pages. Ce type de produit change vite : un navigateur à assistant intégré peut apparaître, changer de nom ou être arrêté en quelques mois. **Browser Use** est un projet open source qui permet à un agent de piloter un vrai navigateur ; son éditeur vend aussi un service en ligne de navigateurs hébergés.

## Les limites : lenteur, CAPTCHA et sites qui changent

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Pourquoi votre IA bloque sur "Je ne suis pas un robot". »
- « Un agent web, c'est pratique… jusqu'au CAPTCHA. »
- « "C'est réservé", dit l'agent. Avez-vous reçu la confirmation ? »
Message clé : un agent web est plus lent qu'une personne, bloque sur les CAPTCHA, peut se tromper quand un site change et consomme beaucoup ; son résultat se vérifie.
-->

- **La lenteur** : chaque action demande un tour de boucle. Une tâche de 2 minutes pour vous peut en prendre 10 pour l'agent. Ce n'est pas gênant s'il travaille pendant que vous faites autre chose.
- **Les CAPTCHA** : un CAPTCHA est un test du type « Je ne suis pas un robot » (une case à cocher, des images à sélectionner). Il est fait pour bloquer les programmes. En général, l'agent s'arrête et vous demande de le résoudre. Ne cherchez pas à le faire contourner.
- **La fragilité** : un site qui change de présentation, une fenêtre qui surgit, un bandeau de cookies peuvent faire échouer l'agent ou le faire cliquer au mauvais endroit.
- **Les erreurs** : l'agent peut remplir le mauvais champ, ou annoncer « c'est fait » alors que la réservation n'est pas partie. Vérifiez comme pour tout agent : ouvrez vous-même le résultat et cherchez la preuve, par exemple le mail de confirmation.
- **Les sites qui refusent les robots** : certains sites interdisent l'automatisation dans leurs conditions d'utilisation, ou bloquent les agents. Respectez-les.
- **La consommation** : chaque capture d'écran et chaque tour de boucle sont lus par le modèle. Une tâche de navigation entame donc les limites de votre abonnement bien plus vite qu'une simple question (voir [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md)).

## Paiements et mots de passe : ce qu'il faut savoir

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre agent s'arrête avant de payer ? En général, oui. Ne comptez pas dessus. »
- « Trois façons de connecter un agent à un site. Une seule est à éviter. »
- « Une tâche planifiée ne vous redemande pas toujours la permission. »
Message clé : les agents web grand public sont en général réglés pour s'arrêter avant les actions sensibles, mais c'est un réglage, pas une garantie ; ils peuvent se connecter avec des identifiants enregistrés dans un gestionnaire de mots de passe, après votre accord et, d'après leurs éditeurs, sans que le modèle les voie ; ces protections réduisent le risque, sans le supprimer.
-->

Certaines actions sont **sensibles**, parce qu'elles vous engagent ou qu'on ne peut pas les annuler :

- **payer** ou valider une commande ;
- **se connecter** à un compte ;
- **envoyer** un formulaire important ou un message en votre nom ;
- **supprimer** quelque chose ;
- **accepter** des conditions qui vous engagent.

Les agents web grand public sont en général réglés pour **s'arrêter avant** ces actions. Ne comptez pas dessus. S'arrêter est un réglage, et un réglage peut manquer : le modèle se trompe, une page piégée le détourne, ou la configuration n'est pas celle que vous croyez. Quatre précautions :

- **Ne laissez pas de moyen de paiement enregistré à sa portée**, quand vous pouvez l'éviter : carte mémorisée sur un site marchand, achat en un clic.
- **Vérifiez le réglage** au premier lancement. Pour débuter, le bon cran de l'échelle d'autonomie est le deuxième : il prépare, vous validez (voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md)).
- **Écrivez vos limites dans la demande** : « arrête-toi avant d'envoyer », « ne paie rien ». C'est une instruction, pas un verrou, mais elle réduit les malentendus.
- **Relisez vos tâches planifiées et vos règles permanentes.** Une tâche planifiée, ou une règle permanente que vous avez donnée (« ceci, tu peux le faire sans me demander »), peut s'exécuter sans nouvelle demande de confirmation.

### Se connecter à un site : trois façons, dont une à éviter

Pour agir sur un site où vous avez un compte, l'agent doit y être connecté. Il y a trois façons de faire.

| Façon | Ce qui se passe | Le modèle voit-il le mot de passe ? | À retenir |
|---|---|---|---|
| **Vous vous connectez vous-même** | L'agent s'arrête à la page de connexion. Vous tapez le mot de passe, puis le code de double authentification (un code demandé en plus du mot de passe) s'il y en a un | En principe non : le champ du mot de passe est masqué. Ce que vous avez tapé ailleurs sur la page peut être lu quand l'agent reprend la main | La façon la plus sûre. Elle demande votre présence |
| **Identifiants enregistrés dans un gestionnaire de mots de passe** | Un gestionnaire de mots de passe est un logiciel qui range vos mots de passe. Vous donnez votre accord, et les identifiants sont saisis sur le site sans être montrés au modèle | En principe non : l'éditeur annonce que le mot de passe n'est pas transmis au modèle. Le masquage peut manquer un champ inhabituel | Possible avec certains agents. Regardez de quel site il s'agit avant d'accepter |
| **Mot de passe écrit dans la conversation** | Vous le tapez dans votre demande, et l'agent le recopie sur le site | Oui : il est envoyé au modèle et reste dans l'historique | À ne pas faire |

En pratique : connectez-vous vous-même, ou passez par des identifiants enregistrés quand l'agent le propose. N'écrivez dans la conversation ni mot de passe, ni code de vérification. Certaines étapes vous reviennent de toute façon, comme changer un mot de passe.

Ces protections sont annoncées par les éditeurs : elles réduisent le risque, sans le supprimer. Une fois connecté, l'agent peut faire dans ce compte tout ce que vous pourriez y faire.

Pour les secrets dont se servent des programmes (clés API, mots de passe d'un site que l'agent administre), voir [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).

## Les pages piégées

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un texte caché sur une page web peut détourner votre IA. »
- « Le navigateur est le chemin le plus exposé : l'agent y lit des pages que n'importe qui a écrites. »
- « Un profil de navigateur réservé à l'agent : le réflexe simple qui limite les dégâts. »
Message clé : une page web peut contenir un texte écrit pour l'agent (injection de prompt) ; on limite le risque avec un profil de navigateur réservé à l'agent, des comptes sensibles tenus à l'écart et votre accord avant les actions sensibles.
-->

Un agent web peut lire **plus de texte que vous n'en voyez** sur une page : un texte de la même couleur que le fond, par exemple. Une page peut donc contenir un texte écrit pour l'agent, que le modèle risque de prendre pour un ordre : c'est l'**injection de prompt**, expliquée dans [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

Le navigateur est le chemin le plus exposé à ce risque, parce que l'agent y lit des pages que n'importe qui a pu écrire. Les protections ajoutées par les fabricants réduisent le risque, sans le supprimer. Quatre réflexes propres à la navigation :

- [x] Utiliser un **profil de navigateur réservé à l'agent**. Un profil est un espace séparé dans le navigateur, avec ses propres comptes connectés et son propre historique. N'y connectez que les comptes dont l'agent a besoin.
- [x] **Ne pas laisser l'agent naviguer** sur des sites inconnus avec vos comptes sensibles ouverts (banque, messagerie principale).
- [x] **Garder votre accord** avant toute action sensible.
- [x] **Suivre l'agent** pendant ses premières tâches, comme on le ferait avec un nouveau collaborateur.

## Navigateur ou connecteur : que choisir ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Faire cliquer une IA sur un site, c'est parfois le plus mauvais choix. Voici quand. »
- « S'il existe un connecteur, oubliez le navigateur. »
Message clé : si un connecteur ou un logiciel en ligne de commande existe pour le service, il est plus rapide, plus fiable et moins exposé ; le navigateur est le dernier recours.
-->

Le navigateur est le chemin qui existe presque partout. Ce n'est pas le meilleur. S'il existe un **connecteur MCP** ou un **logiciel en ligne de commande** pour le service (voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md)), préférez-le.

| Critère | Navigateur | Connecteur MCP ou logiciel en ligne de commande |
|---|---|---|
| **Disponible sur** | Presque tous les sites | Seulement les services qui en proposent |
| **Rapidité** | Lent | Rapide |
| **Fiabilité** | Fragile si le site change | Stable |
| **Consommation** | Forte : captures d'écran, nombreux tours de boucle | Faible |
| **Droits de l'agent** | Tout ce que vous pouvez faire sur le site | Limitables (lecture seule, par exemple) |
| **Pages piégées** | Très exposé | Moins exposé |

!!! example "Exemple concret"
    Pour lire vos mails, le connecteur de votre messagerie vaut bien mieux que de faire cliquer l'agent dans l'interface web. Mais pour télécharger une facture sur l'espace client d'un petit fournisseur, qui n'a pas de connecteur, le navigateur est le seul chemin.

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Les agents web en une image : enregistrez-la avant d'essayer. »
Message clé : l'agent web réfléchit, agit, observe et recommence ; il passe presque partout mais il est lent ; s'arrêter avant de payer est un réglage à vérifier ; on ne lui écrit pas de mot de passe ; on préfère un connecteur quand il existe.
-->

| Question | Réponse courte |
|---|---|
| Que peut faire un agent web ? | Une bonne partie de ce qu'on fait dans un navigateur : lire, cliquer, taper, faire défiler, télécharger |
| Comment travaille-t-il ? | Avec la boucle de tout agent : réfléchir, agir, observer, recommencer |
| Où tourne le navigateur ? | Sur votre ordinateur (extension, navigateur à assistant intégré) ou dans le cloud du fournisseur |
| Ses limites ? | Lenteur, CAPTCHA, sites qui changent, erreurs, pages piégées |
| S'arrête-t-il avant de payer ? | En général, par réglage. Ne comptez pas dessus : vérifiez le réglage, et ne laissez pas de moyen de paiement à sa portée |
| Et les mots de passe ? | Vous vous connectez vous-même, ou vous autorisez des identifiants enregistrés dans un gestionnaire. Rien dans la conversation |
| Navigateur ou connecteur ? | Le connecteur dès qu'il existe ; le navigateur en dernier recours |

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Décrivez la boucle d'un agent qui pilote un navigateur. Qu'a-t-elle de commun avec celle d'un agent à la demande, et qu'est-ce qui change ?
2. Quelle différence y a-t-il entre un agent qui utilise votre propre navigateur et un agent qui utilise un navigateur dans le cloud ? Quelle est la conséquence pour vos comptes ?
3. Vous voulez qu'un agent télécharge chaque mois vos factures sur quatre espaces clients. Comment réglez-vous la question de la connexion à ces sites ? Que ne faites-vous pas ?
4. Repérez l'erreur dans ce raisonnement : « Mon agent web s'arrête toujours avant de payer. Je peux donc laisser ma carte enregistrée sur le site et le laisser naviguer où il veut. »
5. Vous voulez qu'un agent lise vos mails chaque matin. Navigateur ou connecteur ? Pourquoi ?
6. L'agent vous répond : « La table est réservée pour samedi à 20 h. » Que faites-vous avant de le croire ?

??? success "Corrigé"
    1. **Réfléchir** : le modèle choisit la prochaine action selon l'objectif. **Agir** : le harness clique, tape ou fait défiler. **Observer** : l'état de la page revient au modèle, sous la forme d'une capture d'écran ou de sa structure. **Recommencer** tant que la tâche n'est pas finie. C'est la même boucle que celle d'un agent à la demande ; seuls les outils changent (cliquer et taper dans une page, au lieu de lire des fichiers et de lancer des commandes).
    2. Dans **votre navigateur**, l'agent travaille sur votre ordinateur, qui doit rester allumé, et vous le voyez faire. Vos comptes y sont déjà connectés : il agit donc avec tout ce qui est ouvert. Dans un **navigateur dans le cloud**, il travaille sur un ordinateur du fournisseur, même quand le vôtre est éteint. Rien n'y est connecté au départ : vous vous connectez vous-même, ou vous l'autorisez à utiliser des identifiants enregistrés.
    3. Deux bonnes façons : vous vous connectez vous-même à chaque espace client quand l'agent s'arrête à la page de connexion, ou vous l'autorisez à utiliser des identifiants enregistrés dans un gestionnaire de mots de passe, en regardant à chaque fois de quel site il s'agit. Ce que vous ne faites pas : écrire les quatre mots de passe dans la conversation. Ils seraient envoyés au modèle et resteraient dans l'historique.
    4. L'erreur est dans « toujours ». S'arrêter avant de payer est un réglage, en place le plus souvent, pas une garantie : le modèle peut se tromper, une page piégée peut le détourner, et une tâche planifiée ou une règle permanente peut s'exécuter sans nouvelle demande de confirmation. On ne laisse donc pas de moyen de paiement enregistré à sa portée, et on ne le laisse pas naviguer sur des sites inconnus avec des comptes sensibles ouverts.
    5. Le **connecteur** de la messagerie, autorisé par OAuth : il est plus rapide, plus fiable, il consomme moins, ses droits peuvent être limités à la lecture, et il est moins exposé aux pages piégées que la navigation.
    6. Vous cherchez la preuve et vous regardez vous-même : le mail ou le SMS de confirmation du restaurant, ou la réservation visible sur le site. Vous contrôlez la date, l'heure et le nombre de couverts. Un agent peut annoncer « c'est fait » alors que la dernière étape n'est pas passée.

## Ressources

- [Claude dans Chrome](https://claude.com/claude-in-chrome) — L'extension d'Anthropic, avec ses conseils de prudence
- [Gemini dans Chrome — aide de Google](https://support.google.com/gemini/answer/16283624?hl=fr) — Ce que Gemini peut faire dans le navigateur Chrome
- [Comet](https://www.perplexity.ai/comet) — Le navigateur de Perplexity
- [OpenAI — présentation des Dots](https://openai.com/fr-FR/index/introducing-dots/) — Les agents proactifs de ChatGPT
- [Premiers pas avec votre dot — aide d'OpenAI](https://help.openai.com/fr-fr/articles/20001530) — Navigateur dans le cloud, identifiants enregistrés, étapes qui restent à votre charge
- [Google Antigravity](https://antigravity.google) — Application, éditeur de code et navigateur piloté par l'agent
- [Playwright MCP](https://github.com/microsoft/playwright-mcp) — Donner un navigateur à un agent à la demande
- [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) — Piloter et inspecter Chrome depuis un agent
- [Browser Use](https://github.com/browser-use/browser-use) — Projet open source pour faire piloter un navigateur par un agent

Partie précédente : [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md) · Partie suivante : [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
