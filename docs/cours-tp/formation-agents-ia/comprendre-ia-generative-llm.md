---
title: "Comprendre l'IA générative : modèle de langage (LLM), token et contexte"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - llm
  - ia-generative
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

# Comprendre l'IA générative

![Module 1, Comprendre l'IA : une personne pose une question et un modèle lui répond mot après mot.](images/ouvertures/ouverture-module-1.svg)

!!! abstract "Résumé"
    Avant de parler d'agents, il faut comprendre la pièce centrale de toutes les IA dont on parle aujourd'hui : le **modèle de langage** (LLM). Cette page explique simplement ce qu'est l'IA générative, comment un modèle fabrique une réponse, ce que sont un **token**, le **contexte** et la **fenêtre de contexte**, pourquoi il existe des petits et des grands modèles, et pourquoi il ne faut pas confondre le **modèle**, le **produit** et l'**interface**.

    À la fin, vous saurez lire sans vous perdre une phrase comme « Claude Code utilise un modèle Claude avec une fenêtre de contexte d'un million de tokens ».

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 25 min de lecture |
| Module | Module 1, « Comprendre l'IA », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-17 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Créer un compte gratuit sur Claude, ChatGPT, Gemini et Vibe (ex-Le Chat), et poser la même question aux quatre
- Installer l'application Claude et l'application ChatGPT sur Windows et sur son téléphone
- Observer la limite de la fenêtre de contexte : coller un très long document et poser une question sur le début
- Poser deux fois la même question dans deux conversations neuves et comparer les deux réponses
- Poser le même problème à étapes à un petit modèle, à un grand modèle, puis avec le mode réflexion
-->

---

## Pourquoi commencer par là

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous utilisez ChatGPT tous les jours… mais savez-vous ce qu'il y a vraiment derrière ? »
- « Chatbot, agent, LLM, modèle… Si ces mots vous perdent, cette vidéo est pour vous. »
- « Tous les agents IA reposent sur la même pièce. Une seule. »
Message clé : Tous les produits d'IA de ce parcours, du chatbot à l'équipe d'agents, reposent sur une même pièce : le modèle de langage.
-->

ChatGPT, Claude, Gemini, Claude Code, Codex, Hermes, Multica… Ces noms désignent des choses très différentes : certaines discutent avec vous, d'autres travaillent pendant des heures sur une tâche, d'autres encore font travailler plusieurs agents ensemble.

Pourtant, **toutes reposent sur la même pièce centrale** : un **modèle de langage**, souvent appelé **LLM**. Comprendre cette pièce, c'est comprendre :

- pourquoi une IA peut écrire un bon mail… et inventer une information fausse sur le même ton assuré ;
- pourquoi elle « oublie » parfois le début d'une longue conversation ;
- pourquoi son usage se compte en « tokens » ;
- pourquoi un même modèle peut se retrouver dans dix produits différents.

## Qu'est-ce que l'intelligence artificielle ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « L'IA existe depuis les années 1950. Alors pourquoi tout le monde en parle seulement maintenant ? »
- « Votre téléphone utilisait déjà de l'IA bien avant ChatGPT. »
- « IA, IA générative, LLM : trois mots, trois choses différentes. »
Message clé : L'IA générative n'est qu'une branche de l'IA : celle qui crée du contenu nouveau (texte, image, son) au lieu de simplement classer ou reconnaître.
-->

L'**intelligence artificielle** (IA) regroupe toutes les techniques qui permettent à une machine de réaliser des tâches qu'on associe à l'intelligence humaine : reconnaître un visage, comprendre une phrase, traduire, jouer aux échecs, conduire…

Vous en utilisez depuis longtemps sans le savoir :

- le **filtre anti-spam** de votre messagerie ;
- la **reconnaissance de visages** qui range vos photos ;
- les **suggestions** de films ou de musique.

Ces IA « classiques » **reconnaissent** ou **classent** des choses : ce mail est-il un spam ? Ce visage est-il celui de votre fille ?

### L'IA générative : une IA qui crée

L'**IA générative** est une famille d'IA qui **produit du contenu nouveau** : du texte, des images, de la musique, de la voix, de la vidéo, du code informatique. C'est elle que le grand public a découverte avec ChatGPT.

| Type d'IA générative | Ce qu'elle produit | Exemples |
|---|---|---|
| Texte | Réponses, mails, résumés, articles, code | ChatGPT, Claude, Gemini, Vibe (ex-Le Chat, de Mistral AI) |
| Image | Illustrations, photos réalistes, logos | Midjourney, Nano Banana (Google), FLUX, Ideogram |
| Vidéo | Clips, animations | Veo (Google), Kling, Runway |
| Voix et son | Voix off, musique | ElevenLabs, Suno |

Dans ce parcours, on s'intéresse surtout à l'IA qui **lit et produit du texte**, parce que c'est elle qui fait fonctionner les chatbots et les agents.

## Le modèle de langage, le « cerveau » des chatbots et des agents

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « LLM. Trois lettres que vous allez entendre partout. Voilà ce qu'elles veulent dire. »
- « Un LLM a "lu" plus de texte que vous ne pourriez en lire en mille vies. »
- « ChatGPT n'est pas un LLM. Surprise ! »
Message clé : Un LLM (grand modèle de langage) est un programme entraîné sur d'immenses quantités de texte pour lire et produire du langage. Une fois entraîné, il n'apprend plus.
-->

**LLM** est l'abréviation anglaise de *Large Language Model*, en français **grand modèle de langage**. Dans ce cours, on dira le plus souvent « modèle de langage », ou « modèle » tout court.

- **Modèle** : c'est un très gros fichier de nombres, réglés pendant l'entraînement. C'est avec ces nombres que la réponse est calculée.
- **De langage** : il est spécialisé dans le langage humain (et dans les langages informatiques).
- **Grand** : il a été entraîné sur une quantité gigantesque de textes (livres, sites web, articles, code informatique).

!!! info "Analogie"
    On dit souvent que le modèle est le **cerveau** des chatbots et des agents. L'image est commode, et ce cours la reprend. Gardez seulement en tête de quel cerveau il s'agit : un cerveau qui **devine la suite d'un texte**, pas un cerveau qui sait.

### Comment un modèle apprend

Le modèle est fabriqué par une entreprise, avant que vous ne l'utilisiez. Il a appris en lisant d'énormes quantités de textes et en s'exerçant, des milliards de fois, à deviner la suite. Puis on lui a appris à se comporter en assistant : suivre des instructions, répondre poliment, refuser les demandes dangereuses.

Une fois entraîné, le modèle est **figé** : il n'apprend plus rien en discutant avec vous. Deux conséquences :

- Ce qu'il « sait » s'arrête à une date, appelée **date de coupure**. Pour connaître l'actualité, il faut une **recherche web**, et c'est l'application qui la fait pour lui.
- Quand une application semble « se souvenir » de vous, ce n'est pas le modèle qui a appris : c'est l'application qui a gardé des notes et qui les lui redonne à lire. On y revient plus bas.

!!! info "Analogie"
    Un modèle de langage ressemble à un étudiant qui aurait lu toute une bibliothèque, puis qu'on aurait enfermé dans une pièce sans téléphone ni journal. Il connaît énormément de choses, mais rien de ce qui s'est passé depuis qu'il est entré dans la pièce, sauf si vous lui passez des documents sous la porte.

## Comment un modèle fabrique une réponse

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT ne "réfléchit" pas comme vous. Il fait quelque chose de beaucoup plus étrange. »
- « Votre clavier de téléphone et ChatGPT font… presque la même chose. »
- « Posez deux fois la même question à une IA : vous n'aurez pas deux fois la même réponse. Voici pourquoi. »
Message clé : Un modèle écrit sa réponse morceau par morceau, en choisissant à chaque fois une suite probable compte tenu de tout ce qui précède. Le résultat est plausible, souvent juste, pas toujours.
-->

Le principe de base est étonnamment simple : un modèle de langage **prédit la suite d'un texte**, un petit morceau à la fois. Le clavier de votre téléphone fait la même chose, en beaucoup plus simple, quand il propose le mot suivant.

[![Schéma : le début de phrase « Pour faire une pâte à crêpes, il faut de la farine, des œufs et du… » entre dans le modèle de langage, qui propose les suites possibles avec leur probabilité : lait 82 %, sucre 9 %, beurre 6 %, sel 3 %. « lait » est ajouté au texte, puis le modèle recommence pour le mot suivant.](images/comprendre-ia-generative-llm/schema-prediction-mot-suivant.svg){ loading=lazy }](images/comprendre-ia-generative-llm/schema-prediction-mot-suivant.svg "Ouvrir le schéma en grand")
/// caption
Un modèle complète le texte morceau par morceau, en boucle, jusqu'à la fin de la réponse.
///

Concrètement :

1. Le modèle lit tout le texte qu'on lui donne (votre question, le début de la conversation, les documents joints…).
2. Il calcule, pour chaque suite possible, une **probabilité**.
3. Il en choisit une : souvent la plus probable, avec un peu de hasard pour varier.
4. Il ajoute ce morceau au texte… et recommence.

C'est pour cela que les réponses s'affichent **progressivement** à l'écran : vous voyez le modèle écrire en direct.

!!! note "La même question, deux réponses différentes"
    À cause de ce peu de hasard, la même question posée deux fois peut recevoir **deux réponses différentes** : une autre tournure, un autre plan, parfois une autre conclusion. Ce n'est pas une panne. C'est aussi un bon moyen de contrôle : si deux essais se contredisent sur un fait, aucun des deux n'est fiable sans vérification. Et s'ils concordent, ce n'est pas encore une preuve : un modèle peut répéter deux fois la même erreur.

### Alors, une IA « comprend »-elle ?

C'est un débat ouvert. Ce qui est sûr, c'est qu'à force de prédire la suite de milliards de textes, les modèles sont devenus capables de résumer, de traduire, d'écrire du code, de dérouler un raisonnement ou d'expliquer une notion à un enfant de 8 ans.

Retenez surtout la conséquence pratique : un modèle produit un texte **plausible**, qui est **très souvent juste**… mais pas toujours.

### Deux conséquences pour vous

- **Il peut inventer.** Une suite plausible n'est pas forcément vraie : une date inexacte, une citation fabriquée, un livre qui n'existe pas. On appelle cela une **hallucination**, et c'est la raison pour laquelle on vérifie ce qui compte.
- **Votre demande compte.** Le texte que vous envoyez au modèle s'appelle le **prompt**. Comme le modèle complète ce qu'il reçoit, une demande précise donne une meilleure réponse qu'une demande vague.

Ces deux sujets ont leur propre page, la suivante : [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md).

## Le token : l'unité de mesure des IA

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Les IA ne lisent pas des mots. Elles lisent des tokens. »
- « Un token, c'est quoi ? Et pourquoi ça se compte ? »
- « "Bonjour" = 1 token. "Anticonstitutionnellement" = plusieurs. »
Message clé : Un token est un petit morceau de texte (souvent une partie de mot) ; c'est l'unité avec laquelle on mesure la taille d'un texte, la place disponible dans le contexte et le coût d'usage.
-->

Un modèle ne découpe pas le texte en mots, mais en **tokens**. Un token est un **petit morceau de texte** : un mot court, une partie de mot, un signe de ponctuation, un espace.

| Texte | Découpage possible en tokens |
|---|---|
| « Bonjour » | `Bonjour` → 1 token |
| « chauffe-eau » | `ch` `auffe` `-` `eau` → 4 tokens dans cet exemple |
| « 2026 » | `202` `6` → 2 tokens dans cet exemple |

Le découpage exact dépend de chaque modèle. Un seul repère suffit : selon le modèle, **1 000 tokens représentent environ 550 à 750 mots en anglais, un peu moins en français**.

### Pourquoi les tokens comptent pour vous

Les tokens servent à mesurer trois choses très concrètes :

1. **La place disponible** pour ce que le modèle lit (la fenêtre de contexte, juste en dessous).
2. **Le coût** quand on paie à l'usage : on paie les tokens **envoyés** au modèle (entrée) et les tokens qu'il **produit** (sortie). Voir [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md).
3. **Les limites d'usage** des abonnements : quand une application vous dit « vous avez atteint votre limite, revenez dans quelques heures », c'est souvent une histoire de tokens consommés.

## Le contexte et la fenêtre de contexte

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Pourquoi ChatGPT oublie le début de votre conversation ? »
- « Une IA n'a pas de mémoire. Enfin… pas comme vous le croyez. »
- « Ce qui n'est pas dans son contexte, l'IA ne le voit pas. Point. »
Message clé : Le contexte est ce que le modèle lit à cet instant ; la fenêtre de contexte en est la taille maximale. Ce qui n'y est pas, ou n'y est plus, le modèle ne le voit pas.
-->

À chaque fois que vous envoyez un message, le modèle ne consulte pas « ses souvenirs ». L'application lui envoie **un grand paquet de texte**, et il répond à partir de ce paquet, sans rien d'autre. Deux mots à ne pas confondre :

- le **contexte** : ce que le modèle lit à cet instant, c'est-à-dire le contenu du paquet ;
- la **fenêtre de contexte** : la **taille maximale** du contexte, mesurée en tokens. Elle dépend du modèle.

[![Schéma : le contexte, limité par la fenêtre de contexte, contient de haut en bas les instructions de l'application (prompt système), la mémoire et les préférences, les documents joints, le début de la conversation et votre nouveau message. À droite, hors du contexte, ce que le modèle ne voit pas : les plus vieux messages d'une très longue discussion, vos autres conversations, et ce qui s'est passé après son entraînement.](images/comprendre-ia-generative-llm/schema-fenetre-contexte.svg){ loading=lazy }](images/comprendre-ia-generative-llm/schema-fenetre-contexte.svg "Ouvrir le schéma en grand")
/// caption
Le modèle ne « voit » que ce qui est dans son contexte.
///

Dans ce paquet, il y a votre nouveau message, mais aussi le début de la conversation, les documents que vous avez joints, et des instructions que l'application ajoute sans vous les montrer (le *prompt système*, expliqué à la page suivante).

Selon les modèles, la fenêtre de contexte va de quelques dizaines de milliers de tokens à **plus d'un million** (l'équivalent de plusieurs romans).

!!! info "Analogie"
    Le contexte, c'est ce qui est posé sur le **plan de travail** d'un cuisinier : il ne peut cuisiner qu'avec cela. La fenêtre de contexte, c'est la taille du plan de travail. Un plan plus grand permet des recettes plus complexes, mais s'il déborde, il faut ranger quelque chose pour faire de la place.

### Quand le contexte déborde

Une longue conversation grossit à chaque message. Quand elle approche de la taille de la fenêtre, l'application doit faire de la place : elle **retire** les messages les plus anciens, ou les **remplace par un résumé**.

[![Schéma en trois états, de gauche à droite. Premier état : la fenêtre de contexte est à moitié vide, la conversation tient largement. Deuxième état : la fenêtre est pleine, il n'y a plus de place pour un nouveau message. Troisième état : les premiers messages ont été remplacés par un petit bloc « résumé », ce qui libère de la place mais fait perdre des détails du début.](images/comprendre-ia-generative-llm/schema-contexte-qui-deborde.svg){ loading=lazy }](images/comprendre-ia-generative-llm/schema-contexte-qui-deborde.svg "Ouvrir le schéma en grand")
/// caption
Quand le contexte déborde, les premiers messages sont retirés ou résumés : des détails se perdent.
///

Un résumé garde l'essentiel et perd des détails. C'est ce qui explique plusieurs comportements :

- **L'oubli dans les longues conversations** : une précision donnée au début (« ne me tutoie pas », « je cuisine pour quatre ») peut ne plus être dans le contexte deux heures plus tard.
- **Les conversations séparées** : une nouvelle conversation repart d'un contexte presque vide. Le modèle ne sait pas ce que vous avez dit hier, sauf si l'application a une fonction de **mémoire**.
- **L'intérêt de joindre des documents** : un document joint entre dans le contexte, et le modèle peut s'appuyer dessus au lieu de deviner.

!!! tip "Astuce"
    Si une longue conversation commence à « perdre le fil », ouvrez-en une nouvelle et redonnez en quelques lignes ce qui compte. C'est souvent plus efficace que d'insister.

### Contexte, fenêtre de contexte, mémoire : ne pas confondre

| Mot | Ce que c'est | Combien de temps cela dure |
|---|---|---|
| **Contexte** | Ce que le modèle lit à cet instant | Le temps d'une réponse : il est recomposé à chaque message |
| **Fenêtre de contexte** | La taille maximale du contexte, en tokens | Fixe pour un modèle donné |
| **Mémoire** d'une application | Des notes que l'application conserve sur vous et replace dans le contexte | D'une conversation à l'autre, tant que vous ne les effacez pas |

En pratique : le modèle ne retient rien par lui-même. Tout ce qu'il « sait » de vous à un instant donné est écrit dans son contexte, parce que vous l'avez dit dans la conversation ou parce que l'application l'y a remis. La mémoire des chatbots est présentée dans [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md), celle des agents dans [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

## Pas seulement du texte : images, son, fichiers

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Prenez en photo votre message d'erreur. L'IA le lit. »
- « Multimodal : un mot compliqué pour dire que l'IA ne lit plus seulement du texte. »
- « Une photo de ticket de caisse, un PDF, votre voix : tout cela entre dans le même modèle. »
Message clé : Les modèles récents sont multimodaux : en plus du texte, ils lisent des images, des fichiers et de la voix. Ils peuvent se tromper en lisant une image comme en lisant un texte.
-->

Les premiers modèles de langage ne lisaient que du texte. Les modèles récents sont **multimodaux** : ils acceptent plusieurs sortes de contenus.

| Vous donnez… | Exemple |
|---|---|
| Une **image** | La photo d'un ticket de caisse, la capture d'écran d'un message d'erreur, un schéma dessiné à la main |
| Un **fichier** | Un PDF, un tableau de chiffres, un document de plusieurs pages |
| Du **son** | Une question posée à voix haute, un enregistrement à transcrire |

Dans l'autre sens, la réponse peut être un texte, mais aussi une image ou une voix. Selon les cas, c'est le modèle lui-même qui la produit, ou bien l'application qui fait appel à un autre modèle, spécialisé dans l'image ou dans la voix. Pour vous, tout se passe dans la même fenêtre.

Deux choses à savoir :

- une image ou un enregistrement occupent eux aussi de la place dans le contexte, souvent bien plus qu'une phrase ;
- un modèle peut **mal lire** une image (une écriture manuscrite, un petit chiffre dans un tableau, un texte flou), comme il peut se tromper sur un texte. Contrôlez les montants et les dates qu'il en tire.

## Petit modèle, grand modèle, mode réflexion

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le plus gros modèle n'est pas toujours le bon choix. »
- « Rapide ou réfléchi ? Votre chatbot a plusieurs vitesses. »
- « Ce bouton "réflexion" que vous n'avez jamais essayé. »
Message clé : Un fabricant propose son modèle en plusieurs tailles : petit et rapide, grand et plus lent. Le mode réflexion laisse le modèle raisonner au brouillon avant de répondre ; il aide pour les problèmes à étapes, sans garantir une réponse juste.
-->

Un fabricant ne propose pas un seul modèle, mais une **gamme en plusieurs tailles**. Les noms changent d'un fabricant à l'autre et d'une année à l'autre, mais la logique reste la même : un petit modèle rapide, un grand modèle plus capable et plus lent. Par exemple, chez Anthropic, les noms Opus, Sonnet et Haiku désignent trois tailles, de la plus grande à la plus petite ; d'autres noms s'ajoutent parfois à la gamme. Ailleurs, des mots comme *mini*, *flash* ou *lite* dans le nom d'un modèle signalent en général une petite taille.

À cela s'ajoute un réglage : le **mode réflexion** (appelé aussi « raisonnement », ou *thinking* en anglais). Quand il est activé, le modèle rédige d'abord un brouillon de raisonnement, parfois visible, parfois caché, puis sa réponse. Certaines applications l'activent toutes seules quand la question semble difficile.

| | Petit modèle | Grand modèle | Mode réflexion |
|---|---|---|---|
| **Ce que c'est** | La version allégée de la gamme | La version la plus capable | Un réglage : le modèle raisonne au brouillon avant de répondre |
| **Vitesse** | Rapide | Plus lent | Encore plus lent : de quelques secondes à plusieurs minutes |
| **Consommation** | Faible | Élevée | Plus élevée : le brouillon compte aussi en tokens |
| **Bon pour** | Reformuler, traduire, résumer un texte court, répondre à une question simple | Un long texte nuancé, un document complexe, du code | Un problème à plusieurs étapes : un calcul, une comparaison, un plan, la recherche d'une erreur |

En pratique : commencez avec le réglage proposé par défaut. Passez au grand modèle, ou activez le mode réflexion, quand la réponse reste superficielle ou se trompe sur un problème à étapes. Le mode réflexion aide sur ce genre de problème ; il ne garantit pas une réponse juste. Et comme les grands modèles consomment davantage, les abonnements en limitent souvent l'usage (voir [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md)).

## Modèle, produit, interface : ne plus confondre

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Quand vous dites "Claude", vous parlez de quoi exactement ? Il y a trois réponses possibles. »
- « ChatGPT et GPT, ce n'est pas la même chose. »
- « Le même cerveau peut se cacher dans dix applications différentes. »
Message clé : Le modèle est le cerveau, le produit est le service construit autour, l'interface est l'endroit où vous l'utilisez ; un même modèle peut faire fonctionner plusieurs produits.
-->

Ces trois mots sont souvent pris l'un pour l'autre, d'autant qu'un même nom peut désigner les trois. Les distinguer rend la suite plus facile.

[![Schéma en trois étages. En haut, l'interface : là où vous tapez ou parlez (site web, appli mobile, appli de bureau, terminal, Telegram ou WhatsApp). Au milieu, le produit : le service construit autour du modèle, qui ajoute compte, historique, mémoire, fichiers, outils et connexions (appli Claude, ChatGPT, Gemini, Vibe, Claude Code, Codex). En bas, le modèle (LLM) : le cerveau qui calcule la réponse (modèles Claude, GPT, Gemini, Mistral, Llama, Qwen). Votre question descend de l'interface vers le modèle, la réponse remonte.](images/comprendre-ia-generative-llm/schema-modele-produit-interface.svg){ loading=lazy }](images/comprendre-ia-generative-llm/schema-modele-produit-interface.svg "Ouvrir le schéma en grand")
/// caption
Trois étages : le modèle calcule, le produit organise, l'interface affiche.
///

### Le modèle

Le **modèle** est le cerveau : le LLM lui-même. Il reçoit du texte (et, pour les modèles récents, des images ou du son) et produit une réponse. Il n'a ni compte utilisateur, ni historique, ni bouton « joindre un fichier ».

Exemples : les modèles **Claude** d'Anthropic, les modèles **GPT** d'OpenAI, les modèles **Gemini** de Google, les modèles de **Mistral AI**, les modèles ouverts **Llama**, **Qwen**, **DeepSeek**, **Gemma**…

### Le produit

Le **produit** est le service construit autour du modèle : une application, le plus souvent. C'est lui qui ajoute tout ce qui rend le modèle utilisable :

- votre **compte** et votre **abonnement** ;
- l'**historique** des conversations ;
- la **mémoire** de vos préférences ;
- la possibilité de **joindre des fichiers**, de **chercher sur le web**, de **générer des images** ;
- les **connexions** à vos autres applications (votre messagerie, votre agenda…).

Exemples : l'application **ChatGPT** (qui utilise les modèles GPT), l'application **Claude** (modèles Claude), **Gemini** (modèles Gemini), **Vibe** (modèles Mistral). **Claude Code**, **Codex** ou **Hermes** sont aussi des produits, mais d'un autre genre : ils permettent au modèle d'agir, et pas seulement de répondre. La fin de cette page les situe.

### L'interface

L'**interface** est l'endroit où vous utilisez le produit : un **site web**, une **application mobile**, une **application de bureau** (Windows, Mac), un **terminal** (une fenêtre où l'on tape des commandes, c'est-à-dire des ordres écrits, au lieu de cliquer), une **extension** (un module ajouté à un logiciel), ou même une **messagerie** comme Telegram ou WhatsApp.

!!! example "Exemple concret"
    « J'utilise Claude Code dans VS Code avec Claude Opus » se lit ainsi :

    - **Claude Opus** = le **modèle** (le cerveau, ici dans sa grande taille) ;
    - **Claude Code** = le **produit** (le programme qui permet au modèle de lire et de modifier des fichiers) ;
    - **VS Code** = l'**interface** (un éditeur de code, c'est-à-dire un logiciel pour écrire des programmes, dans lequel Claude Code s'affiche).

### Un modèle, plusieurs produits ; un produit, plusieurs modèles

Les combinaisons sont nombreuses :

- un même modèle Claude fait fonctionner l'application Claude, Claude Code, Claude Duet… mais aussi des produits d'autres entreprises, comme Kilo Code ;
- un même produit peut proposer plusieurs modèles : Kilo Code, Hermes ou OpenClaw vous laissent choisir entre des modèles d'Anthropic, d'OpenAI, de Google ou des modèles ouverts.

C'est pour cela que la question « quelle est la meilleure IA ? » n'a pas de réponse simple : on compare parfois des modèles, parfois des produits, parfois des interfaces. La page [Qui fait quoi](qui-fait-quoi-anthropic-openai-google-open-source.md) range les principaux noms.

## Modèle fermé, modèle ouvert

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Certaines IA, vous pouvez les télécharger et les faire tourner chez vous. »
- « Fermé ou ouvert : la différence tient à un fichier. »
- « Les modèles de ChatGPT restent chez OpenAI. Llama, lui, se télécharge. »
Message clé : Un modèle fermé ne s'utilise qu'à travers les services de son fabricant ; un modèle ouvert peut être téléchargé et exécuté sur votre propre matériel.
-->

Les modèles se répartissent en deux grandes catégories. Tout dépend d'une question : le fichier du modèle sort-il de chez son fabricant ?

| | Modèle **fermé** | Modèle **ouvert** |
|---|---|---|
| Principe | Le fichier du modèle reste chez le fabricant | Le fichier du modèle est téléchargeable |
| Comment l'utiliser | Par l'application du fabricant, ou par un accès réservé aux programmes (une API), toujours par Internet | Sur votre ordinateur, ou sur un serveur : un ordinateur allumé en permanence, à vous, ou loué chez l'hébergeur de votre choix (une entreprise qui loue des serveurs) |
| Exemples | Claude (Anthropic), GPT (OpenAI), Gemini (Google), certains modèles Mistral | Llama (Meta), une partie des modèles Mistral, Qwen (Alibaba), DeepSeek, Gemma (Google), gpt-oss (OpenAI) |
| Points forts | Souvent les plus performants, rien à installer | Vos données peuvent rester chez vous, indépendance, pas d'abonnement obligatoire |
| Points faibles | Dépendance au fabricant, données envoyées chez lui | Les grands modèles demandent un ordinateur puissant |

En pratique : pour débuter, vous utiliserez surtout des modèles fermés, à travers leurs applications. Les modèles ouverts prennent de l'intérêt quand la confidentialité ou l'indépendance passent avant tout.

!!! note "Ouvert ne veut pas dire « open source »"
    Vous lirez souvent qu'un tel modèle est « open source ». Ce cours dit **modèle ouvert**, car on peut télécharger le modèle et s'en servir sans avoir forcément accès à tout ce qui a servi à le fabriquer, et ses conditions d'utilisation (sa licence) peuvent imposer des limites. La différence est expliquée dans [Qui fait quoi](qui-fait-quoi-anthropic-openai-google-open-source.md).

Pour voir où et comment ces modèles tournent, lisez [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md). Pour un premier essai concret d'un modèle ouvert sur votre machine, le wiki propose [Installer et utiliser Ollama pour exécuter des LLM en local](../../ia/installer-utiliser-ollama-llm-local.md).

## Du modèle à l'agent : ce qui change

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un chatbot vous dit comment faire. Un agent le fait. »
- « Donnez des mains à un cerveau, et vous obtenez un agent. »
- « Modèle + harness = agent. L'équation à retenir. »
Message clé : Un agent IA, c'est un modèle (qui décide) branché sur un harness (qui exécute), avec des outils utilisés en boucle pour accomplir une tâche.
-->

Un modèle seul ne fait que **produire une réponse**. Il ne peut ni envoyer un mail, ni modifier un fichier, ni remplir un formulaire. Pour qu'il **agisse**, il faut le brancher sur un programme qui :

1. lui propose des **outils**, c'est-à-dire des actions possibles (lire un fichier, chercher sur le web, cliquer dans un navigateur…) ;
2. exécute réellement l'action que le modèle a choisie ;
3. lui renvoie le résultat, pour qu'il décide de la suite ;
4. recommence jusqu'à ce que la tâche soit terminée.

Ce programme s'appelle un **harness** (le mot anglais pour « harnais »). Si le modèle est le cerveau, le harness, ce sont **les mains**. Dans le schéma à trois étages vu plus haut, il se range à l'étage du produit : Claude Code, Codex et Hermes sont des harness. Le modèle et le harness, ensemble, forment un **agent IA** :

> **modèle (il décide) + harness (il exécute) = agent**

C'est tout le sujet de la suite du parcours, qui présente quatre familles :

- [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md) : vous posez une question, il répond ;
- [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md) : vous confiez une tâche, il agit jusqu'à la terminer ;
- [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md) : il se met au travail à une heure fixée ou quand un événement se produit, sans attendre votre message ;
- [Les équipes d'agents](equipes-agents-ia-multica-paperclip.md) : plusieurs agents se répartissent le travail.

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 8 mots pour enfin comprendre l'IA. Enregistrez cette vidéo. »
- « Le lexique de l'IA en 60 secondes. »
Message clé : Huit mots suffisent pour comprendre de quoi on parle : IA générative, LLM, token, contexte, fenêtre de contexte, multimodal, modèle/produit/interface, harness.
-->

| Terme | En une phrase |
|---|---|
| **IA générative** | Une IA qui crée du contenu nouveau (texte, image, son, vidéo) |
| **Modèle de langage (LLM)** | Le « cerveau » des chatbots et des agents : il devine la suite d'un texte, il ne « sait » pas |
| **Date de coupure** | La date où s'arrête ce que le modèle a appris ; ensuite, il est figé |
| **Token** | Petit morceau de texte (souvent une partie de mot) : l'unité de mesure des IA |
| **Contexte** | Ce que le modèle lit à cet instant |
| **Fenêtre de contexte** | La taille maximale du contexte, en tokens |
| **Multimodal** | Se dit d'un modèle qui lit aussi des images, des fichiers ou du son |
| **Mode réflexion** | Le modèle raisonne au brouillon avant de répondre : plus lent, utile pour un problème à étapes |
| **Modèle / produit / interface** | Le cerveau / le service autour / l'endroit où vous l'utilisez |
| **Modèle ouvert** | Un modèle téléchargeable, que l'on peut faire tourner chez soi |
| **Harness** | Le programme qui exécute ce que le modèle décide ; modèle + harness = agent |

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Quelle est la différence entre l'IA « classique » d'un filtre anti-spam et l'IA générative ?
2. Expliquez avec vos mots comment un modèle de langage produit une réponse. Pourquoi la même question, posée deux fois, peut-elle recevoir deux réponses différentes ?
3. Vous discutez depuis deux heures avec un chatbot. Au début, vous lui avez demandé de ne proposer que des recettes sans gluten ; il vient d'en proposer une à base de farine de blé. Que s'est-il passé, et que faites-vous ?
4. Dans la phrase « j'utilise ChatGPT sur mon téléphone avec un modèle GPT », identifiez le modèle, le produit et l'interface.
5. Vous avez deux demandes : (a) reformuler un mail de trois lignes sur un ton plus aimable ; (b) comparer trois offres de crédit qui n'ont ni la même durée, ni le même taux, ni les mêmes frais. Pour laquelle un petit modèle rapide suffit-il ? Pour laquelle le mode réflexion est-il utile ? Pourquoi ?
6. Repérez l'erreur : « Mon chatbot apprend de nos conversations : plus je lui parle, plus son modèle devient intelligent. »

??? success "Corrigé"
    1. Le filtre anti-spam **classe** des messages (spam ou pas spam) ; l'IA générative **crée** du contenu nouveau (un texte, une image…).
    2. Le modèle lit tout le texte qu'il reçoit, calcule la probabilité de chaque suite possible, choisit un petit morceau de texte (un token), l'ajoute et recommence jusqu'à la fin de la réponse. Comme ce choix comporte un peu de hasard, deux essais ne prennent pas exactement le même chemin : la tournure, le plan et parfois la conclusion changent.
    3. La conversation a grossi jusqu'à approcher la taille de la **fenêtre de contexte**. L'application a retiré ou résumé les premiers messages, et la demande « sans gluten » n'est plus dans le **contexte** : le modèle ne la voit plus. Redonnez-la, ou ouvrez une nouvelle conversation en rappelant en quelques lignes ce qui compte.
    4. Modèle : **GPT** ; produit : **ChatGPT** ; interface : l'**application mobile** sur le téléphone.
    5. (a) Le petit modèle suffit : reformuler un texte court est une tâche simple, et la réponse arrive vite. (b) Le mode réflexion est utile : c'est un problème à plusieurs étapes (calculer le coût de chaque offre, puis comparer), où une réponse écrite d'un seul jet se trompe plus facilement. Dans les deux cas, les chiffres qui comptent se vérifient.
    6. Le modèle est **figé** après son entraînement : il n'apprend rien en discutant. Si le chatbot semble se souvenir de vous, c'est que l'application a une fonction de mémoire : elle garde des notes et les replace dans le contexte. Le modèle, lui, reste le même.

## Ressources

- [Anthropic — Présentation des modèles Claude](https://platform.claude.com/docs/fr/models/overview) — Les tailles de modèles Claude et leurs fenêtres de contexte
- [OpenAI — Qu'est-ce qu'un token ?](https://help.openai.com/en/articles/4936856-understanding-and-counting-tokens) — Explication officielle des tokens (en anglais)
- [OpenAI Tokenizer](https://platform.openai.com/tokenizer) — Pour voir comment un texte est découpé en tokens
- [CNIL — Intelligence artificielle](https://www.cnil.fr/fr/intelligence-artificielle) — Ressources de la CNIL sur l'IA et les données personnelles

Partie précédente : [Accueil de la formation](index.md) · Partie suivante : [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
