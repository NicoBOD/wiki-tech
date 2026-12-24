---
title: "Les chatbots IA : ChatGPT, Claude, Gemini et Vibe expliqués aux débutants"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - chatbot
  - chatgpt
  - claude
  - gemini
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

# Les chatbots IA

!!! abstract "Résumé"
    Le chatbot est la porte d'entrée de l'intelligence artificielle : une fenêtre de discussion dans laquelle vous posez une question et recevez une réponse rédigée. Cette page présente les principaux chatbots (ChatGPT, Claude, Gemini, Copilot, et Vibe, l'ancien Le Chat), montre ce qu'ils savent faire et où s'arrête leur rôle.

    À la fin, vous saurez pourquoi on dit qu'un chatbot **répond** alors qu'un agent **agit**, et pourquoi la différence entre les deux est une affaire de degré.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 20 min de lecture |
| Module | Module 1, « Comprendre l'IA », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-24 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Installer l'application Claude sur Windows et sur téléphone, créer un compte
- Installer l'application ChatGPT sur Windows et sur téléphone
- Utiliser Gemini dans le navigateur avec un compte Google
- Comparer la même question posée à ChatGPT, Claude, Gemini et Vibe
- Poser une question d'actualité sans puis avec la recherche web, et ouvrir les sources
- Créer un « projet » avec des documents et des instructions personnalisées
- Activer, consulter et effacer la mémoire d'un chatbot
-->

---

## Le chatbot en une phrase

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT, Claude, Gemini… c'est quoi exactement ? Réponse en 30 secondes. »
- « Vous parlez à ChatGPT tous les jours, mais savez-vous ce qu'il est vraiment ? »
- « Un chatbot, ce n'est pas un robot. C'est… »
Message clé : un chatbot est une fenêtre de discussion où une IA vous répond en langage naturel, comme un humain par écrit.
-->

Un **chatbot IA** est un programme avec lequel vous discutez **en langage naturel**, c'est-à-dire avec vos propres mots, comme dans une messagerie. Vous écrivez (ou dites) une demande, il vous répond par un texte rédigé, une image, un tableau ou un fichier.

Le mot vient de l'anglais *chat* (discuter) et *bot* (abréviation de *robot*).

!!! info "Analogie"
    Un chatbot, c'est comme un **conseiller très cultivé joignable par messagerie** : il a lu une quantité gigantesque de textes, il sait expliquer, rédiger et conseiller… mais il reste derrière son écran. Il ne vient pas chez vous faire le travail.

Derrière chaque chatbot se trouve un **modèle de langage** (un *LLM*), le « cerveau » qui fabrique les réponses. Si ces mots ne vous disent rien, la page [Comprendre l'IA générative](comprendre-ia-generative-llm.md) les explique pas à pas.

## Les principaux chatbots et leurs entreprises

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT, Claude, Gemini, Vibe : qui est derrière chacun ? »
- « Il existe un ChatGPT français. Vous le connaissez ? »
- « 5 chatbots, 5 entreprises. Le récap en 40 secondes. »
Message clé : chaque grand chatbot appartient à une entreprise différente, qui fabrique le plus souvent aussi le modèle qui le fait fonctionner.
-->

Chaque chatbot est proposé par une entreprise. Le plus souvent, elle développe aussi le modèle de langage qui tourne derrière ; Copilot fait exception, car il s'appuie en grande partie sur les modèles d'une autre entreprise :

| Chatbot | Entreprise | Pays de l'entreprise | Famille de modèles |
|---|---|---|---|
| **ChatGPT** | OpenAI | États-Unis | modèles GPT |
| **Claude** | Anthropic | États-Unis | modèles Claude |
| **Gemini** | Google | États-Unis | modèles Gemini |
| **Vibe** | Mistral AI | **France** | modèles Mistral |
| **Copilot** | Microsoft | États-Unis | s'appuie notamment sur des modèles d'OpenAI |

!!! note "Le nom du chatbot et le nom du modèle"
    Chez Anthropic, **Claude** désigne à la fois l'application et la famille de modèles. Chez OpenAI, l'application s'appelle **ChatGPT** et les modèles **GPT**. Chez Google, **Gemini** désigne l'application, les modèles… et l'assistant intégré à Android. Le chatbot de Mistral AI, **Vibe**, s'appelait Le Chat : vous croiserez encore souvent l'ancien nom, et son adresse est restée chat.mistral.ai. Si cela semble confus, la distinction entre modèle, produit et interface est expliquée dans [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

!!! tip "Logiciels similaires"
    D'autres chatbots existent : **Meta AI** (dans WhatsApp, Instagram et Messenger), **Grok** (de SpaceX, intégré au réseau social X), **Perplexity** (spécialisé dans la recherche web avec sources), **DeepSeek** (Chine). Vous pouvez aussi faire tourner votre propre chatbot sur votre ordinateur avec [Ollama](../../ia/installer-utiliser-ollama-llm-local.md) et [Open WebUI](../../ia/connecter-open-webui-ollama-chatgpt-local.md).

## Où l'utiliser : web, mobile, ordinateur

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous utilisez ChatGPT dans le navigateur ? Il y a d'autres façons. »
- « Le même chatbot, trois façons de l'utiliser. »
- « Commencez une conversation sur votre PC, finissez-la sur votre téléphone. »
Message clé : un chatbot s'utilise dans le navigateur, en application mobile ou en application de bureau, avec le même compte et le même historique partout.
-->

Les grands chatbots existent sous trois formes, toutes reliées au même compte :

=== "Dans le navigateur"

    Vous allez sur le site (chatgpt.com, claude.ai, gemini.google.com, chat.mistral.ai) et vous vous connectez. Rien à installer : c'est la façon la plus simple de commencer.

=== "Sur le téléphone"

    Les applications mobiles (iPhone et Android) ajoutent la **voix** (vous parlez et, selon les services, il vous répond à voix haute), l'**appareil photo** (vous photographiez un document, une plante, un panneau…) et les notifications.

=== "Sur l'ordinateur"

    Des applications de bureau existent, pour la plupart d'entre eux, sur Windows et Mac. Selon le service, elles s'ouvrent avec un raccourci clavier ou peuvent regarder une fenêtre que vous leur montrez. Et elles évitent de chercher l'onglet parmi vingt autres.

Comme tout est rangé dans votre compte, une conversation commencée sur l'ordinateur se poursuit sur le téléphone.

## Ce qui se passe quand vous posez une question

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Quand vous parlez à ChatGPT, votre question fait un voyage. »
- « Votre téléphone ne réfléchit pas : il envoie votre question ailleurs. »
- « Pourquoi ChatGPT ne marche pas en mode avion ? »
Message clé : un chatbot tourne dans le cloud de l'entreprise qui le fournit ; votre appareil n'est qu'une fenêtre qui envoie la question et affiche la réponse.
-->

Les grands chatbots (ChatGPT, Claude, Gemini, Vibe, Copilot) ne fonctionnent **pas** sur votre ordinateur ni sur votre téléphone. Ils tournent dans le **cloud** de l'entreprise qui les fournit, c'est-à-dire sur ses **serveurs** : des ordinateurs puissants, allumés en permanence, regroupés dans de grands bâtiments appelés centres de données.

[![Schéma : vous, sur une application web, mobile ou de bureau, envoyez votre question par Internet au cloud du fournisseur (OpenAI, Anthropic, Google, Mistral), où le modèle de langage rédige la réponse sur des serveurs équipés de puces spécialisées ; la réponse revient par Internet sur votre écran](images/chatbots-ia-chatgpt-claude-gemini/schema-fonctionnement-chatbot.svg){ loading=lazy }](images/chatbots-ia-chatgpt-claude-gemini/schema-fonctionnement-chatbot.svg "Ouvrir le schéma en grand")

/// caption
Votre appareil envoie la question et affiche la réponse. Le travail se fait dans le cloud.
///

Concrètement :

1. vous tapez votre demande dans l'application ;
2. elle part par Internet vers les serveurs de l'entreprise ;
3. le modèle de langage rédige la réponse, morceau par morceau (c'est pour cela que le texte s'affiche progressivement) ;
4. la réponse revient et s'affiche chez vous.

Deux conséquences pratiques : **sans Internet, pas de chatbot**, et **vos messages sont envoyés à l'entreprise**. Ce dernier point compte pour la confidentialité : la page [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md) dit ce qu'il vaut mieux ne pas y écrire. Les différents lieux où une IA peut tourner sont détaillés dans [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md).

## Rédiger, reformuler, traduire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le mail que vous repoussez depuis trois jours ? 20 secondes avec un chatbot. »
- « Votre lettre de réclamation, version polie… ou version ferme ? »
- « Traduire un texte en gardant le ton : demandez-le, tout simplement. »
Message clé : le premier usage d'un chatbot est d'écrire à votre place : mails, lettres, publications, traductions, dans le ton que vous choisissez.
-->

C'est l'usage le plus courant. Un chatbot écrit vite, dans le ton que vous lui demandez.

!!! example "Exemples concrets"
    - Un **artisan** : « Rédige un devis clair pour la pose de 30 m² de carrelage, avec un ton professionnel et chaleureux. »
    - Un **parent** : « Écris un mot pour l'école : mon fils sera absent jeudi matin pour un rendez-vous. »
    - Une **gérante de boutique** : « Propose 5 publications Instagram pour annoncer les soldes, avec des émojis. »
    - Un **retraité** : « Reformule cette lettre de réclamation à mon fournisseur d'énergie pour qu'elle soit ferme mais polie. »
    - Une **étudiante** : « Traduis ce mail en anglais professionnel pour mon stage. »

Plus votre demande est précise (destinataire, ton, longueur, informations à inclure), meilleure est la réponse. Vous pouvez ensuite affiner : « plus court », « moins formel », « ajoute une formule de politesse ». La méthode est détaillée dans [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md).

## Expliquer et apprendre

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un répétiteur patient, disponible à toute heure. »
- « Demandez-lui d'expliquer comme à un enfant de 10 ans. Essayez. »
- « Vous n'avez rien compris à votre fiche de paie ? Demandez-lui ligne par ligne. »
Message clé : un chatbot explique un sujet à votre niveau, autant de fois que nécessaire ; comme il peut se tromper, on recoupe avec une source fiable.
-->

Un chatbot peut servir de répétiteur patient : il s'adapte à votre niveau et répond autant de fois qu'il le faut. Comme il peut se tromper, recoupez avec votre cours ou une source fiable.

- « Explique-moi ce qu'est l'inflation comme à un enfant de 10 ans. »
- « Je ne comprends pas ma fiche de paie, voici les intitulés des lignes : que signifie chacun ? »
- « Fais-moi réviser le Code de la route avec un quiz de 10 questions. »
- « J'apprends l'espagnol : discutons en espagnol et corrige mes fautes. »

!!! tip "L'astuce du niveau"
    Ajoutez votre niveau à la demande : « Je suis débutant complet », « J'ai des bases en comptabilité »… Le chatbot ajustera son vocabulaire et ses exemples.

## Résumer et analyser des documents

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un PDF de 80 pages ? Résumé en 10 lignes. »
- « Envoyez une photo de votre facture, demandez ce qui cloche. »
- « Ne lisez plus les conditions générales seul. »
Message clé : vous pouvez donner au chatbot un document, une photo ou un tableau, et lui demander de le résumer, de l'expliquer ou d'y trouver une information.
-->

Vous pouvez **joindre des fichiers** à votre message : PDF, document Word, tableau Excel, photo, capture d'écran. Le chatbot les lit et répond à vos questions dessus.

- Résumer un rapport de 80 pages en 10 points.
- Comparer deux devis et repérer les différences de montants et de prestations.
- Extraire d'une photo de ticket de caisse le montant et la date.
- Expliquer un graphique ou un tableau de chiffres.
- Repérer les clauses importantes d'un contrat de location (à faire confirmer avant de signer).

Un résumé peut oublier un point ou le déformer : pour ce qui compte, retournez au passage du document.

!!! warning "Attention aux documents confidentiels"
    Le document est envoyé dans le cloud de l'entreprise. Ne joignez ni dossier médical, ni pièce d'identité, ni données de clients ou d'autres personnes : vérifier les réglages de confidentialité ne suffit pas à les protéger (voir la liste dans [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md)). Pour un document personnel moins sensible, comme votre propre fiche de paie, masquez d'abord ce qui ne sert pas à votre question (nom, adresse, numéro de sécurité sociale, coordonnées bancaires), puis vérifiez les réglages de confidentialité de votre compte.

!!! warning "Au travail"
    - **Demandez ce qui est autorisé.** Beaucoup d'employeurs ont une règle écrite sur l'IA, ou fournissent un compte professionnel.
    - **Pas de données de l'entreprise dans un compte personnel** : fichier clients, contrats, chiffres, documents internes.
    - Si votre métier est soumis au **secret professionnel**, il s'applique aussi à ce que vous collez dans un chatbot.

    Les offres destinées aux entreprises prévoient en général d'autres règles pour les données que les comptes personnels. C'est une bonne raison de passer par le compte fourni par l'employeur.

## Créer des images et plus encore

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre chatbot dessine aussi. Et il fait des tableaux Excel. »
- « Un logo, une affiche, un graphique : sans logiciel de dessin. »
- « Ce que ChatGPT fait en plus du texte, que peu de gens utilisent. »
Message clé : les chatbots actuels produisent aussi des images, des graphiques, des tableaux et des fichiers prêts à télécharger ; une image générée se signale et ne doit pas tromper.
-->

Les chatbots ne se limitent plus au texte. Selon le service et l'offre, ils savent :

- **générer des images** à partir d'une description (une affiche, une illustration, un visuel pour les réseaux sociaux) ;
- **modifier une image** (changer le fond, ajouter un élément) ;
- **créer des tableaux et des graphiques** à partir de chiffres ;
- **produire des fichiers** à télécharger : document Word, tableur, présentation, PDF ;
- pour certains, **générer de courtes vidéos** ou de la musique.

Une image générée peut ressembler à une œuvre existante, et une image réaliste peut être prise pour une photo. Dites ce qui a été généré, et ne présentez pas comme vraie l'image d'une personne réelle : voir la section sur les droits d'auteur de [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md).

!!! tip "Pour aller plus loin"
    Pour les images, des produits spécialisés vont plus loin : **Midjourney**, **Ideogram**, **FLUX**, **Canva** (avec ses fonctions d'IA). Pour la vidéo : **Veo** (Google), **Runway**, **Kling**.

## Chercher sur le web

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre chatbot connaît-il l'actualité d'hier ? Ça dépend. »
- « Quand ChatGPT cherche sur le web, il fait déjà un travail d'agent. En petit. »
- « Exigez toujours les sources. Voici pourquoi. »
Message clé : un chatbot peut chercher sur Internet pour obtenir des informations récentes et citer ses sources ; cette recherche est déjà un outil utilisé dans une petite boucle.
-->

Un modèle de langage est figé à sa **date de coupure** : sans aide, il ignore ce qui s'est passé depuis. C'est pourquoi les chatbots savent **chercher sur le web**.

Prenons la question « Quels sont les horaires de la déchetterie de ma commune cette semaine ? ». Voici ce qui se passe :

1. au lieu de répondre tout de suite, le modèle écrit la recherche à lancer ;
2. l'application lance cette recherche et lui renvoie la liste des résultats ;
3. le modèle choisit quelques pages, que l'application lui donne à lire ;
4. s'il manque une information, il relance une recherche ; sinon, il rédige sa réponse **avec les liens des pages** utilisées.

[![Schéma en quatre étapes reliées par des flèches. Étape 1 : vous posez une question sur un sujet récent. Étape 2 : le chatbot lance une recherche sur le web. Étape 3 : il lit trois pages trouvées. Étape 4 : il rédige sa réponse et affiche les liens de ces trois pages. Une flèche de retour relie l'étape 3 à l'étape 2 : s'il manque une information, il cherche encore. Mention sous le schéma : la recherche web est déjà un outil, et ces étapes forment une petite boucle.](images/chatbots-ia-chatgpt-claude-gemini/schema-recherche-web.svg){ loading=lazy }](images/chatbots-ia-chatgpt-claude-gemini/schema-recherche-web.svg "Ouvrir le schéma en grand")

/// caption
Chercher, lire, répondre avec les sources : c'est déjà un outil et une petite boucle.
///

Disons-le franchement : la recherche web est un **outil**, c'est-à-dire une action que l'application met à la disposition du modèle. Et ces allers-retours (chercher, lire, chercher encore) forment une petite **boucle**. Un outil et une boucle : ce sont les deux ingrédients d'un agent. Un chatbot qui cherche sur le web fait donc déjà, en petit, ce que fait un agent.

Certains chatbots proposent aussi un mode de **recherche approfondie**. C'est la même boucle, répétée bien plus longtemps : des dizaines de pages consultées pendant plusieurs minutes, pour aboutir à un rapport.

| | Recherche web | Recherche approfondie |
|---|---|---|
| **Durée** | Quelques secondes | Plusieurs minutes |
| **Pages lues** | Quelques-unes | Des dizaines |
| **Résultat** | Une réponse courte avec ses liens | Un rapport de plusieurs pages avec ses sources |
| **Pour quoi** | Un fait récent : un horaire, un tarif, une actualité | Un sujet à explorer : comparer des solutions, préparer une décision |

En pratique : la recherche web suffit pour un fait. Gardez la recherche approfondie pour les questions où vous auriez vous-même passé une heure à lire. Dans les deux cas, le chatbot peut mal résumer une page ou s'appuyer sur une source peu fiable : ouvrez une ou deux sources avant de vous y fier.

## Se souvenir de vous : la mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT se souvient de vous. Vous saviez qu'on peut voir ce qu'il sait ? »
- « Plus besoin de répéter que vous êtes végétarien à chaque recette. »
- « La mémoire de votre chatbot : utile… et à surveiller. »
Message clé : les chatbots peuvent garder des informations sur vous d'une conversation à l'autre ; c'est l'application qui les note, pas le modèle qui apprend, et vous pouvez consulter, modifier ou effacer cette mémoire.
-->

Sans mémoire, chaque conversation repart de zéro. ChatGPT, Claude, Gemini et Vibe proposent donc une **mémoire**, parfois activée d'office : l'application note des informations utiles (votre métier, vos préférences, vos projets en cours) et les redonne à lire au modèle dans les conversations suivantes. Le modèle, lui, n'a rien appris : c'est l'application qui garde ces notes.

!!! example "Exemple"
    Vous avez dit un jour : « Je suis végétarienne et je cuisine pour quatre. » Trois semaines plus tard, vous demandez une idée de repas : la recette proposée est végétarienne et pour quatre personnes, sans que vous ayez besoin de le rappeler.

Cette mémoire se **consulte, se modifie et s'efface** dans les réglages. Vous pouvez aussi utiliser une conversation **temporaire** (ou privée), qui n'alimente pas la mémoire et n'apparaît pas dans l'historique (le fournisseur peut toutefois la conserver quelque temps, par exemple pour des raisons de sécurité).

!!! note "Mémoire du chatbot et mémoire partagée"
    Cette mémoire reste enfermée dans **un** service : ce que ChatGPT sait de vous, Claude l'ignore. Pour retrouver les mêmes instructions et les mêmes notes dans plusieurs logiciels et sur plusieurs appareils, voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

## Organiser son travail : projets et instructions

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Arrêtez de tout mélanger dans le même fil de discussion. »
- « Un dossier par sujet, avec ses documents : la fonction que peu de gens utilisent. »
- « Donnez une fois pour toutes vos instructions à votre chatbot. »
Message clé : les projets regroupent conversations, documents et instructions autour d'un même sujet, pour que le chatbot ait le bon contexte sans tout réexpliquer.
-->

Les **projets** (ou espaces, selon les services ; chez Google, les *Gems* jouent un rôle proche pour les instructions et les documents) sont des dossiers dans lesquels vous rangez :

- les **conversations** liées à un même sujet ;
- des **documents de référence** que le chatbot peut consulter pour répondre (le catalogue de votre boutique, le règlement de votre association, vos notes de cours) ;
- des **instructions permanentes** (« Réponds toujours en tutoyant », « Mes clients sont des particuliers, évite le jargon »).

Vous pouvez aussi définir des **instructions personnalisées** générales, valables pour toutes vos conversations : votre métier, le ton souhaité, ce que vous voulez éviter.

Mémoire, instructions personnalisées, projet : ces trois fonctions évitent de se répéter, mais pas de la même façon.

| | Mémoire | Instructions personnalisées | Projet |
|---|---|---|---|
| **Ce que c'est** | Des notes que l'application prend sur vous au fil des conversations | Un texte que vous écrivez une fois : qui vous êtes, comment vous répondre | Un dossier par sujet : conversations, documents de référence, instructions |
| **Qui l'écrit** | L'application (vous pouvez corriger et effacer) | Vous | Vous |
| **Où cela s'applique** | Dans toutes vos conversations | Dans toutes vos conversations | Dans les conversations de ce projet |

En pratique : écrivez dans les instructions personnalisées ce qui vaut tout le temps (votre métier, le ton). Créez un projet dès qu'un sujet revient avec ses propres documents. Et relisez de temps en temps la mémoire : c'est l'application qui l'a rédigée, pas vous.

## Se connecter à vos applications : les connecteurs

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre chatbot peut lire vos mails. Faut-il le laisser faire ? »
- « Gmail, Drive, Agenda : connectez-les et posez vos questions. »
- « Le pont entre votre chatbot et vos applications s'appelle un connecteur. »
Message clé : les connecteurs permettent au chatbot de consulter vos services (messagerie, agenda, stockage) pour répondre avec vos propres données ; on n'autorise que ce dont on a besoin.
-->

Les **connecteurs** relient le chatbot à vos services en ligne : Gmail ou Outlook, Google Drive ou OneDrive, votre agenda, Notion, Canva… Une fois connecté, il peut répondre à des questions comme :

- « Quels rendez-vous ai-je cette semaine ? »
- « Retrouve le devis de M. Martin dans mon Drive et résume-le. »
- « Quels mails importants n'ai-je pas encore traités ? »

Vous autorisez l'accès une fois, en vous connectant au service, et vous pouvez le retirer quand vous voulez. Ces connexions reposent souvent sur une technologie appelée **MCP**, expliquée dans [Connecter un agent à ses applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

Un connecteur est, lui aussi, un **outil** donné au modèle. Certains ne font que lire (retrouver un document, lister des rendez-vous). D'autres peuvent agir : créer un événement, préparer un brouillon de mail. Au moment de connecter un service, lisez ce que vous autorisez, et n'accordez que ce dont vous avez besoin.

## Chatbot ou agent : une affaire de degré

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT ne peut pas ranger votre ordinateur. Voici pourquoi. »
- « Il vous dit comment faire. Il ne le fait pas. »
- « Entre un chatbot et un agent, il n'y a pas un mur. Il y a trois curseurs. »
Message clé : un chatbot vous explique quoi faire et c'est vous qui agissez ; un agent fait le travail. Entre les deux, la différence tient au nombre d'outils, à la longueur de la boucle et à l'accès à vos fichiers.
-->

Un chatbot, pour l'essentiel, **répond**. Il ne range pas vos dossiers et ne lance pas de programmes sur votre ordinateur. En général, il ne se met pas non plus au travail sans votre message. Certains savent déjà relancer une demande à heure fixe : c'est un premier pas vers l'agent proactif.

[![Schéma comparatif pour la demande « renomme mes 200 photos de vacances par date » : à gauche, le chatbot explique la marche à suivre et c'est vous qui faites chaque manipulation ; à droite, l'agent IA ouvre lui-même le dossier, lit la date de chaque photo, renomme les fichiers et vous laisse valider le résultat](images/chatbots-ia-chatgpt-claude-gemini/schema-chatbot-repond-agent-agit.svg){ loading=lazy }](images/chatbots-ia-chatgpt-claude-gemini/schema-chatbot-repond-agent-agit.svg "Ouvrir le schéma en grand")

/// caption
Le chatbot donne la recette. L'agent cuisine.
///

Pourtant, vous venez de le voir : avec la recherche web et les connecteurs, un chatbot utilise déjà des outils, dans une petite boucle. Entre un chatbot et un agent, il n'y a donc pas une frontière nette. La différence tient à trois curseurs :

| | Chatbot | Agent |
|---|---|---|
| **Nombre d'outils** | Quelques-uns : recherche web, lecture des fichiers joints, connecteurs | Beaucoup : lire et modifier vos fichiers, lancer des programmes, piloter un navigateur |
| **Longueur de la boucle** | Courte : quelques étapes, puis il vous rend la main | Longue : des dizaines d'étapes, jusqu'à la fin de la tâche |
| **Accès à vos fichiers** | Il lit ce que vous joignez à la conversation | Il travaille dans vos dossiers, sur votre ordinateur ou sur un serveur |
| **Ce que vous obtenez** | Une réponse, que vous appliquez vous-même | Un travail fait, que vous vérifiez |

En pratique : si vous devez recopier la réponse et faire vous-même les manipulations, vous utilisez un chatbot. Si l'IA a fait les manipulations et qu'il vous reste à vérifier le résultat, vous utilisez un agent.

Les éditeurs ne facilitent pas toujours la lecture : certains logent de vrais agents dans l'application du chatbot (les ChatGPT Dots, par exemple), d'autres leur donnent une application à part (Claude Duet).

Pour qu'une IA **fasse** le travail, il vous faut un agent : c'est le sujet de la page suivante, [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md). Et pour qu'elle se mette au travail sans attendre votre message, voyez [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md).

## Avant de vous fier à une réponse : un rappel

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « La règle d'or avant de croire une IA. »
- « Votre chatbot a l'air sûr de lui. Ce n'est pas une preuve. »
Message clé : un chatbot peut inventer une information ou donner une information périmée ; on vérifie ce qui compte.
-->

Un chatbot peut **inventer** une information crédible (une hallucination) ou donner une information **périmée** (sa date de coupure) : plus l'enjeu est important, plus vous vérifiez à la source. Les explications et la méthode sont dans [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md).

## Gratuit ou payant ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Faut-il payer un abonnement pour ChatGPT ? »
- « Version gratuite ou payante : ce qui change vraiment. »
- « Avant de payer un abonnement IA, regardez ça. »
Message clé : tous les grands chatbots ont une version gratuite ; l'abonnement donne surtout plus d'usage, des modèles plus capables et plus de fonctions.
-->

Tous les grands chatbots proposent une **version gratuite**, suffisante pour découvrir. Un abonnement apporte surtout **plus de messages** avant d'atteindre la limite, l'accès aux **modèles les plus capables** et des fonctions supplémentaires. Les principes sont expliqués dans [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md).

Les offres, les prix et les pays de disponibilité changent souvent : voir [Repères du moment](reperes-prix-disponibilites.md).

!!! tip "Pour débuter"
    Testez plusieurs chatbots gratuitement pendant quelques semaines avec vos vraies tâches. Si vous avez ensuite besoin d'un abonnement, prenez-en **un seul**, celui qui vous convient le mieux.

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le chatbot résumé en une image. Enregistrez-la. »
- « Ce qu'il fait, ce qu'il ne fait pas : la fiche à garder. »
Message clé : le chatbot répond, rédige, explique et analyse dans le cloud ; il utilise déjà quelques outils, mais il n'agit pas à votre place et peut se tromper.
-->

| Question | Réponse courte |
|---|---|
| Qu'est-ce qu'un chatbot ? | Un programme avec lequel on discute en langage naturel |
| Exemples | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Vibe (Mistral AI), Copilot (Microsoft) |
| Où il tourne | Dans le cloud de l'entreprise qui le fournit |
| Où l'utiliser | Navigateur, application mobile, application de bureau |
| Ce qu'il fait bien | Rédiger, expliquer, résumer, analyser des documents, créer des images, chercher sur le web |
| Ses outils | Recherche web, lecture de fichiers, connecteurs : peu d'outils, une boucle courte |
| Ce qu'il ne fait pas | Travailler dans vos dossiers ; se mettre au travail sans votre message (sauf une demande relancée à heure fixe, que certains proposent) |
| Pour ne pas se répéter | Mémoire, instructions personnalisées, projets |
| Ses limites | Hallucinations, date de coupure, données envoyées dans le cloud |
| Coût | Gratuit pour découvrir ; un abonnement donne plus d'usage et de fonctions |

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Votre ordinateur est en mode avion, sans aucune connexion Internet. Pouvez-vous utiliser ChatGPT ? Pourquoi ?
2. Repérez l'erreur : « Un chatbot ne fait qu'écrire du texte : il n'utilise aucun outil. Seuls les agents en ont. »
3. Un ami demande à ChatGPT de « ranger tout seul ses téléchargements par type de fichier ». Que va faire le chatbot ? De quel type d'IA aurait-il besoin ?
4. Chaque semaine, la gérante d'une boutique demande des idées de publications. À chaque fois, elle recolle son catalogue et répète que ses clients sont des particuliers. Quelle fonction du chatbot lui éviterait ce travail, et qu'y mettrait-elle ?
5. Un collègue colle le fichier clients de l'entreprise dans son compte personnel gratuit pour trier les adresses. Qu'est-ce qui pose problème, et que devrait-il faire ?
6. Vous joignez votre futur contrat de location et demandez les clauses importantes. Le chatbot en liste cinq, très clairement. Que faites-vous avant de signer ?

??? success "Corrigé"
    1. Non. Le chatbot tourne dans le cloud de l'entreprise : sans connexion Internet, la question ne peut pas lui parvenir. (Seul un chatbot installé sur l'ordinateur, par exemple avec Ollama, fonctionnerait hors ligne.)
    2. Un chatbot utilise déjà des outils : la recherche web, la lecture des fichiers joints, les connecteurs. Quand il cherche sur le web, il enchaîne même plusieurs étapes (chercher, lire, chercher encore), ce qui forme une petite boucle. La différence avec un agent est une affaire de degré : nombre d'outils, longueur de la boucle, accès à vos fichiers.
    3. Dans une conversation ordinaire, le chatbot va **expliquer** comment faire, mais il ne rangera rien lui-même : il n'a pas accès aux dossiers de l'ordinateur. Pour que le rangement soit fait, il faut un **agent à la demande**, qui agit sur les fichiers, comme Claude Code, Codex ou Antigravity.
    4. Un **projet** : elle y dépose son catalogue comme document de référence et y écrit ses instructions permanentes (« mes clients sont des particuliers, ton chaleureux, pas de jargon »). Chaque nouvelle conversation du projet part avec ces éléments.
    5. Il envoie des données de l'entreprise, et des données personnelles de clients, chez un fournisseur, par un compte que l'employeur ne maîtrise pas. Il devrait demander ce que l'entreprise autorise, utiliser le compte professionnel s'il en existe un, ou faire ce tri sans chatbot.
    6. Vous relisez dans le contrat les clauses qu'il a citées, pour vérifier qu'elles disent bien cela. Vous parcourez le reste : un résumé peut avoir oublié une clause. Pour les points qui vous engagent (durée, dépôt de garantie, charges, congé), vous faites confirmer par une personne compétente avant de signer.

## Ressources

- [ChatGPT](https://chatgpt.com) — Le chatbot d'OpenAI
- [Claude](https://claude.ai) — Le chatbot d'Anthropic
- [Gemini](https://gemini.google.com) — Le chatbot de Google
- [Vibe](https://chat.mistral.ai) — Le chatbot de Mistral AI
- [Microsoft Copilot](https://copilot.microsoft.com) — Le chatbot de Microsoft
- [CNIL — Intelligence artificielle](https://www.cnil.fr/fr/intelligence-artificielle) — Repères sur l'IA et la protection des données personnelles

Partie précédente : [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md) · Partie suivante : [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
