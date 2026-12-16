---
title: "Les chatbots IA : ChatGPT, Claude, Gemini et Le Chat expliqués aux débutants"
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
    Le chatbot est la porte d'entrée de l'intelligence artificielle : une fenêtre de discussion dans laquelle vous posez une question et recevez une réponse rédigée. Cet article explique ce qu'est un chatbot (ou **agent conversationnel**), présente les principaux (ChatGPT, Claude, Gemini, Vibe (ex-Le Chat), Copilot), montre tout ce qu'il sait faire… et surtout ce qu'il ne fait pas. À la fin, vous saurez pourquoi on dit qu'un chatbot **répond** alors qu'un agent **agit**.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 25 min de lecture |
| Module | Les familles d'IA du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Installer l'application Claude sur Windows et sur téléphone, créer un compte
- Installer l'application ChatGPT sur Windows et sur téléphone
- Utiliser Gemini dans le navigateur avec un compte Google
- Comparer la même question posée à ChatGPT, Claude, Gemini et Vibe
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

Le mot vient de l'anglais *chat* (discuter) et *bot* (abréviation de *robot*). En français, on parle aussi d'**agent conversationnel** ou d'**assistant conversationnel** : ces trois expressions désignent la même chose. Attention : malgré le mot « agent », un agent conversationnel n'est pas un **agent IA** au sens de cette formation (une IA qui agit à votre place), comme on le verra plus bas.

!!! info "Analogie"
    Un chatbot, c'est comme un **conseiller très cultivé joignable par messagerie** : il a lu une quantité gigantesque de textes, il sait expliquer, rédiger et conseiller… mais il reste derrière son écran. Il ne vient pas chez vous faire le travail.

Derrière chaque chatbot se cache un **modèle de langage** (un *LLM*, pour *Large Language Model*), le « cerveau » qui fabrique les réponses. Si ces mots ne vous disent rien, l'article [Comprendre l'IA générative](comprendre-ia-generative-llm.md) les explique pas à pas.

## Les principaux chatbots et leurs entreprises

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT, Claude, Gemini, Vibe : qui est derrière chacun ? »
- « Il existe un ChatGPT français. Vous le connaissez ? »
- « 5 chatbots, 5 entreprises. Le récap en 40 secondes. »
Message clé : chaque grand chatbot appartient à une entreprise différente, qui fabrique aussi le modèle qui le fait fonctionner.
-->

Chaque chatbot est fabriqué par une entreprise, qui développe aussi le modèle de langage qui tourne derrière :

| Chatbot | Entreprise | Pays | Famille de modèles |
|---|---|---|---|
| **ChatGPT** | OpenAI | États-Unis | modèles GPT |
| **Claude** | Anthropic | États-Unis | modèles Claude |
| **Gemini** | Google | États-Unis | modèles Gemini |
| **Vibe** (ex-Le Chat) | Mistral AI | **France** | modèles Mistral |
| **Copilot** | Microsoft | États-Unis | s'appuie notamment sur des modèles d'OpenAI |

!!! info "Le Chat est devenu Vibe"
    Le chatbot de Mistral AI s'appelait **Le Chat** jusqu'au 28 mai 2026. Il s'appelle désormais **Vibe** : votre compte, vos conversations et votre abonnement ont été conservés, et l'adresse reste chat.mistral.ai. Vous croiserez encore souvent l'ancien nom.

!!! note "Le nom du chatbot et le nom du modèle"
    Chez Anthropic, **Claude** désigne à la fois l'application et la famille de modèles. Chez OpenAI, l'application s'appelle **ChatGPT** et les modèles **GPT**. Chez Google, **Gemini** désigne l'application, les modèles… et l'assistant intégré à Android. Ne vous inquiétez pas si cela semble confus : l'article [Qui fait quoi](qui-fait-quoi-anthropic-openai-google-open-source.md) remet tout à plat.

!!! tip "Outils similaires"
    D'autres chatbots existent : **Meta AI** (dans WhatsApp, Instagram et Messenger), **Grok** (xAI, intégré à X), **Perplexity** (spécialisé dans la recherche web avec sources), **DeepSeek** (Chine). Vous pouvez aussi faire tourner votre propre chatbot sur votre ordinateur avec [Ollama](../../ia/installer-utiliser-ollama-llm-local.md) et [Open WebUI](../../ia/connecter-open-webui-ollama-chatgpt-local.md).

## Où l'utiliser : web, mobile, ordinateur

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous utilisez ChatGPT dans le navigateur ? Il y a mieux. »
- « Le même chatbot, trois façons de l'utiliser. »
- « Commencez une conversation sur votre PC, finissez-la sur votre téléphone. »
Message clé : un chatbot s'utilise dans le navigateur, en application mobile ou en application de bureau, avec le même compte et le même historique partout.
-->

Les grands chatbots existent sous trois formes, toutes reliées au même compte :

=== "Dans le navigateur"

    Vous allez sur le site (chatgpt.com, claude.ai, gemini.google.com, chat.mistral.ai) et vous vous connectez. Rien à installer : c'est la façon la plus simple de commencer.

=== "Sur le téléphone"

    Les applications mobiles (iPhone et Android) ajoutent la **voix** (vous parlez, il vous répond à voix haute), l'**appareil photo** (vous photographiez un document, une plante, un panneau…) et les notifications.

=== "Sur l'ordinateur"

    Des applications de bureau existent, pour la plupart d'entre eux, sur Windows et Mac. Elles s'ouvrent avec un raccourci clavier, peuvent regarder une fenêtre ou une capture d'écran, et évitent de chercher l'onglet parmi vingt autres.

Comme tout est rangé dans votre compte, une conversation commencée sur l'ordinateur se poursuit sur le téléphone.

## Ce qui se passe quand vous posez une question

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Quand vous parlez à ChatGPT, votre question fait un voyage. »
- « Votre téléphone ne réfléchit pas : il envoie votre question ailleurs. »
- « Pourquoi ChatGPT ne marche pas en mode avion ? »
Message clé : un chatbot tourne dans le cloud de l'entreprise qui le fournit ; votre appareil n'est qu'une fenêtre qui envoie la question et affiche la réponse.
-->

Les grands chatbots (ChatGPT, Claude, Gemini, Vibe, Copilot) ne fonctionnent **pas** sur votre ordinateur ni sur votre téléphone. Ils tournent dans le **cloud** de l'entreprise qui les fournit, c'est-à-dire dans ses centres de données remplis de serveurs très puissants.

![Schéma : vous, sur une application web, mobile ou de bureau, envoyez votre question par Internet au cloud du fournisseur (OpenAI, Anthropic, Google, Mistral), où le modèle de langage rédige la réponse sur des serveurs équipés de puces spécialisées ; la réponse revient par Internet sur votre écran](images/chatbots-ia-chatgpt-claude-gemini/schema-fonctionnement-chatbot.svg){ loading=lazy }

/// caption
Votre appareil envoie la question et affiche la réponse. Le travail se fait dans le cloud.
///

Concrètement :

1. vous tapez votre demande dans l'application ;
2. elle part par Internet vers les serveurs de l'entreprise ;
3. le modèle de langage rédige la réponse, morceau par morceau (c'est pour cela que le texte s'affiche progressivement) ;
4. la réponse revient et s'affiche chez vous.

Deux conséquences pratiques : **sans Internet, pas de chatbot**, et **vos messages sont envoyés à l'entreprise**. Ce dernier point compte pour la confidentialité : l'article [Sécurité et limites](securite-limites-agents-ia.md) y revient. Les différents lieux où une IA peut tourner sont détaillés dans [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md).

## Rédiger, reformuler, traduire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le mail que vous repoussez depuis trois jours ? 20 secondes avec un chatbot. »
- « Votre lettre de réclamation, version polie… ou version ferme ? »
- « Traduire un texte en gardant le ton : l'IA le fait mieux qu'un traducteur automatique classique. »
Message clé : la force première d'un chatbot est d'écrire à votre place : mails, lettres, publications, traductions, dans le ton que vous choisissez.
-->

C'est l'usage le plus courant. Un chatbot écrit vite et bien, dans le ton que vous lui demandez.

!!! example "Exemples concrets"
    - Un **artisan** : « Rédige un devis clair pour la pose de 30 m² de carrelage, avec un ton professionnel et chaleureux. »
    - Un **parent** : « Écris un mot pour l'école : mon fils sera absent jeudi pour un rendez-vous médical. »
    - Une **gérante de boutique** : « Propose 5 publications Instagram pour annoncer les soldes, avec des émojis. »
    - Un **retraité** : « Reformule cette lettre de réclamation à mon fournisseur d'énergie pour qu'elle soit ferme mais polie. »
    - Une **étudiante** : « Traduis cet e-mail en anglais professionnel pour mon stage. »

Plus votre demande est précise (destinataire, ton, longueur, informations à inclure), meilleure est la réponse. Vous pouvez ensuite affiner : « plus court », « moins formel », « ajoute une formule de politesse ».

## Expliquer et apprendre

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le prof particulier le plus patient du monde est gratuit. »
- « Demandez-lui d'expliquer comme à un enfant de 10 ans. Essayez. »
- « Vous n'avez rien compris à votre contrat ? Collez-le dans un chatbot. »
Message clé : un chatbot explique n'importe quel sujet à votre niveau, autant de fois que nécessaire, sans jamais s'impatienter.
-->

Un chatbot est un excellent professeur particulier : il s'adapte à votre niveau et ne se lasse jamais de vos questions.

- « Explique-moi ce qu'est l'inflation comme à un enfant de 10 ans. »
- « Je ne comprends pas ma fiche de paie, voici les lignes : que signifie chacune ? »
- « Fais-moi réviser le Code de la route avec un quiz de 10 questions. »
- « J'apprends l'espagnol : discutons en espagnol et corrige mes fautes. »

!!! tip "L'astuce du niveau"
    Ajoutez toujours votre niveau à la demande : « Je suis débutant complet », « J'ai des bases en comptabilité »… Le chatbot ajustera son vocabulaire et ses exemples.

## Résumer et analyser des documents

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un PDF de 80 pages ? Résumé en 10 lignes. »
- « Envoyez une photo de votre facture, demandez ce qui cloche. »
- « Ne lisez plus jamais les conditions générales seul. »
Message clé : vous pouvez donner au chatbot un document, une photo ou un tableau, et lui demander de le résumer, de l'expliquer ou d'y trouver une information.
-->

Vous pouvez **joindre des fichiers** à votre message : PDF, document Word, tableau Excel, photo, capture d'écran. Le chatbot les lit et répond à vos questions dessus.

- Résumer un rapport de 80 pages en 10 points.
- Comparer deux devis et repérer les différences de prix et de prestations.
- Extraire d'une photo de ticket de caisse le montant et la date.
- Expliquer un graphique ou un tableau de chiffres.
- Repérer les clauses importantes d'un contrat de location.

!!! warning "Attention aux documents confidentiels"
    Le document est envoyé dans le cloud de l'entreprise. Avant de transmettre une fiche de paie, un dossier médical ou des données de clients, vérifiez les réglages de confidentialité de votre compte et la politique de votre employeur.

## Créer des images et plus encore

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre chatbot dessine aussi. Et il fait des tableaux Excel. »
- « Un logo, une affiche, un graphique : sans logiciel de dessin. »
- « Ce que ChatGPT fait en plus du texte, que peu de gens utilisent. »
Message clé : les chatbots actuels produisent aussi des images, des graphiques, des tableaux et des fichiers prêts à télécharger.
-->

Les chatbots ne se limitent plus au texte. Selon le service et l'offre, ils savent :

- **générer des images** à partir d'une description (une affiche, une illustration, un visuel pour les réseaux sociaux) ;
- **modifier une image** (changer le fond, ajouter un élément) ;
- **créer des tableaux et des graphiques** à partir de chiffres ;
- **produire des fichiers** à télécharger : document Word, tableur, présentation, PDF ;
- pour certains, **générer de courtes vidéos** ou de la musique.

!!! tip "Pour aller plus loin"
    Pour les images, des outils spécialisés vont plus loin : **Midjourney**, **Ideogram**, **FLUX**, **Canva** (avec ses fonctions d'IA). Pour la vidéo : **Veo** (Google), **Sora** (OpenAI), **Runway**, **Kling**.

## Chercher sur le web

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre chatbot connaît-il l'actualité d'hier ? Ça dépend. »
- « Google ou ChatGPT pour chercher ? Pourquoi pas les deux. »
- « Exigez toujours les sources. Voici pourquoi. »
Message clé : un chatbot peut chercher sur Internet pour obtenir des informations récentes, et il doit alors citer ses sources, que vous pouvez vérifier.
-->

Un modèle de langage a appris à partir de textes **jusqu'à une certaine date** (sa *date de connaissances*). Sans aide, il ignore ce qui s'est passé ensuite.

C'est pourquoi les chatbots savent maintenant **chercher sur le web** : ils lancent une recherche, lisent les pages trouvées, puis vous rédigent une synthèse **avec les liens des sources**. Certains proposent aussi un mode de **recherche approfondie** qui consulte des dizaines de pages pendant plusieurs minutes et produit un véritable rapport.

!!! tip "Le bon réflexe"
    Pour tout ce qui est récent (actualité, prix, horaires, lois), demandez explicitement : « Cherche sur le web et cite tes sources. » Puis cliquez sur une ou deux sources pour vérifier.

## Se souvenir de vous : la mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT se souvient de vous. Vous saviez qu'on peut voir ce qu'il sait ? »
- « Plus besoin de répéter que vous êtes végétarien à chaque recette. »
- « La mémoire de votre chatbot : utile… et à surveiller. »
Message clé : les chatbots peuvent mémoriser des informations sur vous d'une conversation à l'autre ; vous pouvez consulter, modifier ou effacer cette mémoire.
-->

Au départ, chaque conversation repartait de zéro. Aujourd'hui, ChatGPT, Claude, Gemini et Vibe proposent une **mémoire** : ils retiennent des informations utiles d'une conversation à l'autre (votre métier, vos préférences, vos projets en cours).

!!! example "Exemple"
    Vous avez dit un jour : « Je suis végétarienne et je cuisine pour quatre. » Trois semaines plus tard, vous demandez une idée de repas : la recette proposée est végétarienne et pour quatre personnes, sans que vous ayez besoin de le rappeler.

Cette mémoire se **consulte, se modifie et s'efface** dans les réglages. Vous pouvez aussi utiliser une conversation **temporaire** (ou privée), qui n'alimente pas la mémoire et n'apparaît pas dans l'historique (le fournisseur peut toutefois la conserver quelque temps, par exemple pour des raisons de sécurité).

!!! note "Mémoire du chatbot et mémoire partagée"
    Cette mémoire reste enfermée dans **un** service : ce que ChatGPT sait de vous, Claude l'ignore. Pour une mémoire commune à plusieurs outils et plusieurs appareils, voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

## Organiser son travail : projets et instructions

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Arrêtez de tout mélanger dans le même fil de discussion. »
- « Un dossier par sujet, avec ses documents : la fonction que personne n'utilise. »
- « Donnez une fois pour toutes vos consignes à votre chatbot. »
Message clé : les projets regroupent conversations, documents et consignes autour d'un même sujet, pour que le chatbot ait toujours le bon contexte.
-->

Les **projets** (ou espaces, selon les services ; chez Google, les *Gems* jouent un rôle proche pour les consignes et les documents) sont des dossiers dans lesquels vous rangez :

- les **conversations** liées à un même sujet ;
- des **documents de référence** que le chatbot peut consulter pour répondre (le catalogue de votre boutique, le règlement de votre association, vos notes de cours) ;
- des **instructions permanentes** (« Réponds toujours en tutoyant », « Mes clients sont des particuliers, évite le jargon »).

Vous pouvez aussi définir des **instructions personnalisées** générales, valables pour toutes vos conversations : votre métier, le ton souhaité, ce que vous voulez éviter.

## Se connecter à vos applications : les connecteurs

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre chatbot peut lire vos mails. Faut-il le laisser faire ? »
- « Gmail, Drive, Agenda : connectez-les et posez vos questions. »
- « Le pont entre votre chatbot et vos outils s'appelle un connecteur. »
Message clé : les connecteurs permettent au chatbot de consulter vos services (messagerie, agenda, stockage) pour répondre avec vos propres données.
-->

Les **connecteurs** relient le chatbot à vos services en ligne : Gmail ou Outlook, Google Drive ou OneDrive, votre agenda, Notion, Canva, GitHub… Une fois connecté, il peut répondre à des questions comme :

- « Quels rendez-vous ai-je cette semaine ? »
- « Retrouve le devis de M. Martin dans mon Drive et résume-le. »
- « Quels mails importants n'ai-je pas encore traités ? »

Vous autorisez l'accès une seule fois (en vous connectant au service), et vous pouvez le retirer à tout moment. Ces connexions reposent souvent sur une technologie appelée **MCP**, expliquée dans [Connecter un agent à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

!!! note "Une frontière qui bouge"
    Avec les connecteurs, certains chatbots commencent à **agir** (créer un événement, préparer un brouillon de mail). C'est le signe que les familles d'IA se rapprochent. Mais le principe reste : **vous demandez, il répond**, puis il attend votre prochaine demande. Les mêmes applications donnent d'ailleurs parfois accès à de vrais agents (par exemple les ChatGPT Dots ou Claude Duet) : ils relèvent alors d'une autre famille d'IA, présentée plus loin dans la formation.

## Ce qu'un chatbot ne fait pas

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT ne peut pas ranger votre ordinateur. Voici pourquoi. »
- « Il vous dit comment faire. Il ne le fait pas. »
- « La grosse différence entre un chatbot et un agent, en un exemple. »
Message clé : un chatbot vous explique quoi faire, mais c'est vous qui agissez ; un agent IA, lui, fait le travail.
-->

Un chatbot, en tant que tel, **répond**. Il ne travaille pas à votre place sur votre ordinateur, ne lance pas de programmes, ne range pas vos dossiers et ne prend pas d'initiative pendant que vous dormez.

![Schéma comparatif pour la demande « renomme mes 200 photos de vacances par date » : à gauche, le chatbot explique la marche à suivre et c'est vous qui faites chaque manipulation ; à droite, l'agent IA ouvre lui-même le dossier, lit la date de chaque photo, renomme les fichiers et vous laisse valider le résultat](images/chatbots-ia-chatgpt-claude-gemini/schema-chatbot-repond-agent-agit.svg){ loading=lazy }

/// caption
Le chatbot donne la recette. L'agent cuisine.
///

Si vous voulez qu'une IA **fasse** le travail, il vous faut un **agent IA** : c'est le sujet de l'article [Les agents IA avec harness](agents-ia-harness-claude-code-codex-antigravity.md). Et si vous voulez qu'elle prenne des initiatives sans attendre vos questions, voyez [Les agents autonomes et proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md).

## Il peut se tromper avec aplomb : les hallucinations

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT m'a inventé un livre qui n'existe pas. »
- « L'IA ne ment pas. Elle invente. Et c'est pire. »
- « La règle d'or avant de croire une IA. »
Message clé : un chatbot peut inventer des informations fausses mais crédibles (une « hallucination ») ; vérifiez toujours ce qui compte.
-->

Un modèle de langage fabrique la réponse la plus **plausible**, pas forcément la plus **vraie**. Il lui arrive donc d'inventer, avec un aplomb parfait, une date, un chiffre, une citation, un article de loi ou un livre qui n'existe pas. On appelle cela une **hallucination**.

!!! danger "La règle d'or"
    Plus l'enjeu est important (santé, argent, droit, sécurité), plus vous devez **vérifier** : demander les sources, les ouvrir, recouper avec un site officiel ou un professionnel. Le chatbot est un assistant, pas une autorité.

Bonnes pratiques :

- demandez-lui de **citer ses sources** et de dire quand il n'est pas sûr ;
- reformulez la question pour voir si la réponse reste la même ;
- méfiez-vous des chiffres précis et des références non vérifiables.

## Il ne sait pas tout : la date de connaissances

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre IA vit peut-être encore l'année dernière. »
- « Pourquoi ChatGPT ne connaît pas le dernier smartphone sorti. »
- « Le piège de la date de connaissances. »
Message clé : un modèle ne connaît que ce qu'il a appris jusqu'à une certaine date ; pour l'actualité, il doit chercher sur le web.
-->

Chaque modèle a été entraîné sur des textes s'arrêtant à une date précise. Tout ce qui s'est produit ensuite (nouvelles lois, nouveaux produits, prix actuels) lui est **inconnu**, sauf s'il fait une **recherche web** ou si vous lui donnez l'information.

!!! example "Exemple"
    Si vous demandez « Quel est le tarif actuel du timbre ? » sans recherche web, le chatbot risque de donner un tarif périmé. Avec la recherche activée, il ira vérifier sur un site à jour.

## Gratuit ou payant ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Faut-il payer 20 € par mois pour ChatGPT ? »
- « Version gratuite ou payante : ce qui change vraiment. »
- « Avant de payer un abonnement IA, regardez ça. »
Message clé : tous les grands chatbots ont une version gratuite ; l'abonnement (environ 20 €/mois) donne surtout plus d'usage, de meilleurs modèles et plus de fonctions.
-->

Tous les grands chatbots proposent une **version gratuite**, suffisante pour découvrir. Les abonnements payants (environ **20 € par mois** pour l'offre standard, état en décembre 2026 ; certains services proposent aussi une offre d'entrée de gamme moins chère) apportent :

- **plus de messages** avant d'atteindre la limite ;
- l'accès aux **modèles les plus performants** ;
- des fonctions avancées (recherche approfondie, génération d'images, agents, projets, connecteurs).

Il existe aussi des offres plus chères (d'environ 100 à 220 € par mois, et jusqu'à 500 $ pour le palier le plus élevé de ChatGPT Pro) pour un usage intensif, et des offres pour les entreprises. Le détail est dans [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md).

!!! tip "Conseil de débutant"
    Testez plusieurs chatbots gratuitement pendant quelques semaines avec vos vraies tâches, puis payez **un seul** abonnement, celui qui vous convient le mieux.

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le chatbot résumé en une image. Enregistrez-la. »
- « Ce qu'il fait, ce qu'il ne fait pas : la fiche à garder. »
Message clé : le chatbot répond, rédige, explique et analyse dans le cloud, mais il n'agit pas à votre place et peut se tromper.
-->

| Question | Réponse courte |
|---|---|
| Qu'est-ce qu'un chatbot ? | Un programme avec lequel on discute en langage naturel |
| Autres noms | Agent conversationnel, assistant conversationnel |
| Exemples | ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Vibe (Mistral AI), Copilot (Microsoft) |
| Où il tourne | Dans le cloud de l'entreprise qui le fournit |
| Où l'utiliser | Navigateur, application mobile, application de bureau |
| Ce qu'il fait bien | Rédiger, expliquer, résumer, analyser des documents, créer des images, chercher sur le web |
| Ce qu'il ne fait pas | Agir sur votre ordinateur, prendre des initiatives |
| Ses défauts | Hallucinations, date de connaissances, données envoyées dans le cloud |
| Prix | Gratuit pour découvrir, environ 20 €/mois pour l'offre standard |

## Glossaire

Chatbot (agent conversationnel)
:   Programme avec lequel on dialogue en langage naturel, par écrit ou à l'oral, et qui répond par du texte, des images ou des fichiers.

Modèle de langage (LLM)
:   Le « cerveau » du chatbot : un programme entraîné sur d'énormes quantités de textes, capable de produire des réponses rédigées.

Cloud
:   Ensemble de serveurs appartenant à une entreprise et accessibles par Internet. Le chatbot y tourne, pas sur votre appareil.

Hallucination
:   Information inventée par l'IA mais présentée comme vraie, souvent de façon très convaincante.

Date de connaissances
:   Date à laquelle s'arrêtent les textes ayant servi à entraîner le modèle. Au-delà, il ne sait rien, sauf recherche web ou information que vous lui fournissez.

Connecteur
:   Lien autorisé entre le chatbot et un de vos services (messagerie, agenda, stockage) pour qu'il puisse y lire ou y faire des choses.

Projet
:   Espace qui regroupe des conversations, des documents de référence et des consignes autour d'un même sujet.

Les principaux termes de la formation sont réunis dans [le glossaire complet](glossaire-ia.md).

## Questions de révision

1. Citez trois chatbots et l'entreprise qui fabrique chacun d'eux.
2. Votre ordinateur est en mode avion, sans aucune connexion Internet. Pouvez-vous utiliser ChatGPT ? Pourquoi ?
3. Qu'est-ce qu'une hallucination, et comment s'en protéger ?
4. Un ami demande à ChatGPT de « ranger tout seul ses téléchargements par type de fichier ». Que va faire le chatbot ? De quel type d'IA aurait-il besoin ?
5. À quoi sert un projet dans un chatbot ?

??? success "Corrigé"
    1. Par exemple : ChatGPT (OpenAI), Claude (Anthropic), Gemini (Google), Vibe (Mistral AI, entreprise française), Copilot (Microsoft).
    2. Non. Le chatbot tourne dans le cloud de l'entreprise : sans connexion Internet, la question ne peut pas lui parvenir. (Seul un chatbot installé en local, par exemple avec Ollama, fonctionnerait hors ligne.)
    3. C'est une information fausse mais présentée comme vraie, inventée par le modèle. On s'en protège en demandant les sources, en les ouvrant, en recoupant avec des sites officiels, surtout pour la santé, l'argent ou le droit.
    4. Le chatbot va **expliquer** comment faire (ou proposer un script à lancer soi-même), mais il ne rangera rien lui-même. Pour que ce soit fait automatiquement, il faut un **agent IA** capable d'agir sur les fichiers, comme Claude Code, Codex ou Antigravity.
    5. À regrouper conversations, documents de référence et consignes permanentes sur un même sujet, pour que le chatbot ait toujours le bon contexte sans tout réexpliquer.

## Ressources

- [ChatGPT](https://chatgpt.com) — Le chatbot d'OpenAI
- [Claude](https://claude.ai) — Le chatbot d'Anthropic
- [Gemini](https://gemini.google.com) — Le chatbot de Google
- [Vibe (ex-Le Chat)](https://chat.mistral.ai) — Le chatbot de Mistral AI
- [Microsoft Copilot](https://copilot.microsoft.com) — Le chatbot de Microsoft
- [CNIL — Intelligence artificielle](https://www.cnil.fr/fr/intelligence-artificielle) — Repères sur l'IA et la protection des données personnelles
