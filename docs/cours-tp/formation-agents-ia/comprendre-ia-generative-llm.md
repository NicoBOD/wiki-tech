---
title: "Comprendre l'IA générative : modèle, LLM, prompt, token et contexte"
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

!!! abstract "Résumé"
    Avant de parler d'agents, il faut comprendre la pièce centrale de toutes les IA dont on parle aujourd'hui : le **modèle de langage** (LLM). Cet article explique simplement ce qu'est l'IA générative, comment un LLM fabrique une réponse, ce que sont un **prompt**, un **token** et la **fenêtre de contexte**, et pourquoi il ne faut pas confondre le **modèle**, le **produit** et l'**interface**.

    À la fin, vous saurez lire sans vous perdre une phrase comme « Claude Code utilise un modèle Claude avec une fenêtre de contexte d'un million de tokens ».

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 25 min de lecture |
| Module | Les bases de l'IA du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Créer un compte gratuit sur Claude, ChatGPT, Gemini et Vibe (ex-Le Chat), et poser la même question aux quatre
- Installer l'application Claude et l'application ChatGPT sur Windows et sur son téléphone
- Observer la limite de la fenêtre de contexte : coller un très long document et poser une question sur le début
- Comparer deux formulations d'un même prompt (vague / précise) et noter la différence de résultat
-->

---

## Pourquoi commencer par là

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous utilisez ChatGPT tous les jours… mais savez-vous ce qu'il y a vraiment derrière ? »
- « Chatbot, agent, LLM, modèle… Si ces mots vous perdent, cette vidéo est pour vous. »
- « Tous les agents IA reposent sur la même pièce. Une seule. »
Message clé : Tous les outils d'IA de ce parcours, du chatbot à l'équipe d'agents, reposent sur un même moteur : le modèle de langage.
-->

ChatGPT, Claude, Gemini, Claude Code, Codex, Hermes, Multica… Ces noms désignent des choses très différentes : certaines discutent avec vous, d'autres travaillent seules pendant des heures, d'autres encore pilotent des équipes entières d'agents.

Pourtant, **toutes reposent sur la même pièce centrale** : un **modèle de langage**, souvent appelé **LLM**. Comprendre cette pièce, c'est comprendre :

- pourquoi une IA peut écrire un mail parfait… et inventer une information fausse avec le même aplomb ;
- pourquoi elle « oublie » parfois le début d'une longue conversation ;
- pourquoi les prix sont exprimés en « tokens » ;
- pourquoi un même modèle peut se retrouver dans dix produits différents.

!!! info "Analogie"
    Le modèle de langage, c'est le **moteur**. Les chatbots, les agents et les équipes d'agents sont des **véhicules** différents construits autour de ce moteur : une citadine, une camionnette de livraison, une flotte de camions. Le moteur ne suffit pas à rouler, mais sans lui rien n'avance.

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
- les **suggestions** de films ou de musique ;
- le **clavier** de votre téléphone qui propose le mot suivant.

Ces IA « classiques » **reconnaissent** ou **classent** des choses : ce mail est-il un spam ? Ce visage est-il celui de votre fille ?

### L'IA générative : une IA qui crée

L'**IA générative** est une famille d'IA qui **produit du contenu nouveau** : du texte, des images, de la musique, de la voix, de la vidéo, du code informatique. C'est elle qui a explosé fin 2022 avec l'arrivée de ChatGPT.

| Type d'IA générative | Ce qu'elle produit | Exemples d'outils |
|---|---|---|
| Texte | Réponses, mails, résumés, articles, code | ChatGPT, Claude, Gemini, Vibe |
| Image | Illustrations, photos réalistes, logos | Midjourney, Nano Banana (Google), FLUX, Ideogram |
| Vidéo | Clips, animations | Veo (Google), Kling, Runway |
| Voix et son | Voix off, musique | ElevenLabs, Suno |

Dans ce parcours, on s'intéresse surtout à l'IA qui **comprend et produit du texte**, parce que c'est elle qui sert de « cerveau » aux agents.

## Le LLM, le cerveau des chatbots et des agents

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « LLM. Trois lettres que vous allez entendre partout. Voilà ce qu'elles veulent dire. »
- « Un LLM a "lu" plus de texte que vous ne pourriez en lire en mille vies. »
- « ChatGPT n'est pas un LLM. Surprise ! »
Message clé : Un LLM (grand modèle de langage) est un programme entraîné sur d'immenses quantités de texte pour comprendre et produire du langage.
-->

**LLM** est l'abréviation anglaise de *Large Language Model*, en français **grand modèle de langage**.

- **Modèle** : c'est un programme mathématique, concrètement un très gros fichier qui contient des milliards de nombres appelés **paramètres**.
- **De langage** : il est spécialisé dans le langage humain (et les langages informatiques).
- **Grand** : il a été entraîné sur une quantité gigantesque de textes (livres, sites web, code, articles…) et contient énormément de paramètres.

### Comment un LLM apprend

L'apprentissage d'un LLM se fait en deux grandes étapes, réalisées par l'entreprise qui le fabrique, avant que vous ne l'utilisiez :

1. **Le pré-entraînement** : le modèle lit des milliards de pages et apprend, à force d'exercices, à deviner la suite d'un texte. C'est l'étape la plus longue et la plus coûteuse (des milliers de puces spécialisées pendant des semaines ou des mois).
2. **L'ajustement** : on lui apprend ensuite à se comporter en assistant utile, à suivre des instructions, à refuser les demandes dangereuses, souvent avec l'aide d'humains qui notent ses réponses.

Une fois entraîné, le modèle est **figé** : il n'apprend plus rien de lui-même en discutant avec vous. Ce qu'il « sait » s'arrête à une date appelée **date de coupure des connaissances**. Pour connaître l'actualité, il doit faire une **recherche web**, et c'est le produit qui lui fournit cet outil.

!!! info "Analogie"
    Un LLM ressemble à un étudiant qui aurait lu toute une bibliothèque, puis qu'on aurait enfermé dans une pièce sans téléphone ni journal. Il connaît énormément de choses, mais rien de ce qui s'est passé depuis qu'il est entré dans la pièce, sauf si vous lui passez des documents sous la porte.

## Comment un LLM fabrique une réponse

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT ne "réfléchit" pas comme vous. Il fait quelque chose de beaucoup plus étrange. »
- « Votre clavier de téléphone et ChatGPT font… presque la même chose. »
- « Une IA écrit mot par mot. Littéralement. »
Message clé : Un LLM écrit sa réponse morceau par morceau, en choisissant à chaque fois la suite la plus probable compte tenu de tout ce qui précède.
-->

Le principe de base est étonnamment simple : un LLM **prédit la suite d'un texte**, un petit morceau à la fois.

![Schéma : le début de phrase « Pour faire une pâte à crêpes, il faut de la farine, des œufs et du… » entre dans le modèle de langage, qui propose les suites possibles avec leur probabilité : lait 82 %, sucre 9 %, beurre 6 %, sel 3 %. « lait » est ajouté au texte, puis le modèle recommence pour le mot suivant.](images/comprendre-ia-generative-llm/schema-prediction-mot-suivant.svg){ loading=lazy }
/// caption
Un LLM complète le texte morceau par morceau, en boucle, jusqu'à la fin de la réponse.
///

Concrètement :

1. Le modèle lit tout le texte qu'on lui donne (votre question, l'historique, les documents…).
2. Il calcule, pour chaque suite possible, une **probabilité**.
3. Il en choisit une (souvent la plus probable, avec un peu de hasard pour varier).
4. Il ajoute ce morceau au texte… et recommence.

C'est pour cela que les réponses s'affichent **progressivement** à l'écran : vous voyez le modèle écrire en direct.

### Alors, une IA « comprend »-elle ?

C'est un débat ouvert. Ce qui est sûr, c'est qu'à force de prédire la suite de milliards de textes, les LLM ont développé des capacités impressionnantes : raisonner sur un problème, résumer, traduire, écrire du code, expliquer une notion à un enfant de 8 ans… Les modèles récents peuvent aussi **« réfléchir » avant de répondre** : ils écrivent d'abord un brouillon de raisonnement (parfois visible, parfois caché) avant de rédiger la réponse finale.

Retenez surtout la conséquence pratique : un LLM produit un texte **plausible**, qui est **très souvent juste**… mais pas toujours.

## Les hallucinations : quand l'IA invente

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT m'a cité un livre qui n'existe pas. Et il avait l'air très sûr de lui. »
- « L'erreur la plus dangereuse d'une IA, c'est celle qu'elle dit avec assurance. »
- « Pourquoi une IA peut-elle mentir sans le savoir ? »
Message clé : Un LLM peut inventer une information fausse mais crédible (une « hallucination ») : il faut toujours vérifier ce qui compte.
-->

Puisqu'un LLM produit la suite **la plus plausible**, il lui arrive de produire une information **plausible mais fausse** : une date inexacte, un article de loi qui n'existe pas, une citation inventée, un lien vers une page imaginaire. On appelle cela une **hallucination**.

!!! example "Exemple concret"
    Un étudiant demande à un chatbot trois références de livres sur l'histoire de sa ville. Le chatbot répond avec trois titres, trois auteurs et trois années de parution… dont deux n'ont jamais existé. Les titres « sonnent juste », c'est tout.

Les hallucinations ont fortement diminué avec les modèles récents, surtout quand l'IA peut **chercher sur le web** ou **lire vos documents**, mais elles n'ont pas disparu.

!!! warning "La bonne habitude"
    Plus une information est **importante** (santé, argent, droit, sécurité), plus vous devez la **vérifier** à la source. Demandez à l'IA ses sources, puis ouvrez-les.

## Le prompt : ce que vous demandez à l'IA

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « La qualité de la réponse dépend surtout… de la qualité de votre question. »
- « "Écris-moi un mail" vs "Écris un mail court et poli à mon propriétaire pour…" : la différence est énorme. »
- « Le mot "prompt" fait peur. Il veut juste dire "consigne". »
Message clé : Le prompt est la consigne que vous donnez à l'IA ; plus il est précis (contexte, objectif, format), meilleure est la réponse.
-->

Le **prompt** (prononcez « prompte ») est le texte que vous envoyez à l'IA : votre question, votre consigne, votre demande. En français, on peut simplement dire **consigne** ou **requête**.

Comparez :

=== "Prompt vague"

    > Écris un mail à mon propriétaire.

    L'IA doit tout deviner : le sujet, le ton, la longueur. Le résultat sera générique.

=== "Prompt précis"

    > Écris un mail court et poli à mon propriétaire, M. Durand. Le chauffe-eau est en panne depuis lundi. Je lui demande d'envoyer un plombier cette semaine. Ton cordial mais ferme. Termine par mes disponibilités : le matin avant 9 h ou après 18 h.

    L'IA a tout ce qu'il lui faut : le destinataire, le contexte, l'objectif, le ton et le format.

### Les ingrédients d'un bon prompt

| Ingrédient | Question à se poser | Exemple |
|---|---|---|
| **Rôle / contexte** | Qui suis-je, quelle est la situation ? | « Je suis artisan plombier, je travaille seul. » |
| **Objectif** | Qu'est-ce que je veux obtenir ? | « Je veux relancer un client qui n'a pas payé. » |
| **Contraintes** | Ton, longueur, choses à éviter ? | « Ton aimable, 5 lignes maximum. » |
| **Format** | Sous quelle forme ? | « Donne-moi deux versions. » |
| **Exemples** | Ai-je un modèle à imiter ? | « Voici un mail que j'aime bien : … » |

!!! tip "Astuce"
    N'hésitez pas à **discuter** : si la première réponse ne convient pas, dites ce qui ne va pas (« plus court », « moins formel », « ajoute le prix »). L'IA corrige en tenant compte de tout l'échange.

!!! warning "Attention à ce que vous mettez dans un prompt"
    Avec un chatbot en ligne, tout ce que vous écrivez ou joignez est envoyé chez le fournisseur. N'y collez pas de **mots de passe**, de **codes bancaires** ni de **données personnelles sensibles** (santé, documents d'identité) sur vous ou sur d'autres personnes. Les règles détaillées sont dans [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

### Le prompt système : les consignes que vous ne voyez pas

Avant même votre message, le produit envoie au modèle des **instructions cachées** : c'est le **prompt système**. Il explique au modèle qui il est (« Tu es Claude, un assistant… »), quelle date on est, quels outils il peut utiliser, quelles règles respecter. C'est l'une des raisons pour lesquelles un même modèle se comporte différemment selon le produit dans lequel il est utilisé.

## Le token : l'unité de mesure des IA

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Les IA ne lisent pas des mots. Elles lisent des tokens. »
- « Un token, c'est quoi ? Et pourquoi ça coûte de l'argent ? »
- « "Bonjour" = 1 token. "Anticonstitutionnellement" = plusieurs. »
Message clé : Un token est un petit morceau de texte (souvent une partie de mot) ; c'est l'unité avec laquelle on mesure la taille d'un texte, la mémoire d'une IA et son prix.
-->

Un LLM ne découpe pas le texte en mots, mais en **tokens** (en français, on dit parfois « jetons »). Un token est un **petit morceau de texte** : un mot court, une partie de mot, un signe de ponctuation, un espace.

| Texte | Découpage possible en tokens |
|---|---|
| « Bonjour » | `Bonjour` → 1 token |
| « chauffe-eau » | `ch` `auffe` `-` `eau` → plusieurs tokens |
| « 2026 » | `202` `6` → souvent 1 ou 2 tokens |

Le découpage exact dépend de chaque modèle. Pour vous faire une idée :

- **1 token ≈ 4 caractères** en anglais, soit environ **¾ de mot** ; en français, les tokens sont un peu plus courts (souvent 3 à 4 caractères) ;
- **1 000 tokens ≈ 700 à 750 mots** en anglais, plutôt 600 à 700 mots en français ;
- une page de roman ≈ 400 à 500 tokens.

### Pourquoi les tokens comptent pour vous

Les tokens servent à mesurer trois choses très concrètes :

1. **La taille de la mémoire de travail** du modèle (la fenêtre de contexte, juste en dessous).
2. **Le prix** quand on paie à l'usage : on paie les tokens **envoyés** (entrée) et les tokens **produits** (sortie). Voir [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md).
3. **Les limites d'usage** des abonnements : quand une application vous dit « vous avez atteint votre limite, revenez dans 3 heures », c'est souvent une histoire de tokens consommés.

## La fenêtre de contexte : la mémoire de travail

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Pourquoi ChatGPT oublie le début de votre conversation ? »
- « Une IA n'a pas de mémoire. Enfin… pas comme vous le croyez. »
- « Ce qui n'est pas dans sa fenêtre, l'IA ne le voit pas. Point. »
Message clé : La fenêtre de contexte est tout ce que le modèle peut lire à un instant donné ; ce qui en sort est oublié.
-->

À chaque fois que vous envoyez un message, le modèle ne relit pas « ses souvenirs » : il reçoit **un grand paquet de texte** qui contient tout ce dont il a besoin, et il répond à partir de ce paquet. Ce paquet s'appelle la **fenêtre de contexte** (ou simplement **contexte**).

![Schéma : la fenêtre de contexte contient, de haut en bas, les instructions du produit (prompt système), la mémoire et les préférences, les documents joints, l'historique de la conversation et votre nouveau message. À droite, hors de la fenêtre, ce qui est oublié : les plus vieux messages d'une très longue discussion, vos autres conversations, et ce qui s'est passé après l'entraînement du modèle.](images/comprendre-ia-generative-llm/schema-fenetre-contexte.svg){ loading=lazy }
/// caption
La fenêtre de contexte : le modèle ne « voit » que ce qui est à l'intérieur.
///

La taille de cette fenêtre se mesure en **tokens**. Selon les modèles, elle va de quelques dizaines de milliers de tokens à **plus d'un million** (l'équivalent de plusieurs romans).

### Ce que cela explique

- **L'oubli dans les longues conversations** : quand la fenêtre est pleine, le produit doit retirer ou résumer les plus anciens messages. Le modèle « oublie » alors des détails du début.
- **Les conversations séparées** : par défaut, une nouvelle conversation repart d'une fenêtre vide. Le modèle ne se souvient pas de ce que vous avez dit hier… sauf si le produit a une fonction de **mémoire** qui remet automatiquement des informations dans la fenêtre.
- **L'intérêt de joindre des documents** : un document joint entre dans la fenêtre, et le modèle peut alors s'appuyer dessus au lieu de deviner.

!!! info "Analogie"
    La fenêtre de contexte, c'est le **plan de travail** d'un cuisinier. Il ne peut cuisiner qu'avec ce qui est posé dessus. Un plan de travail plus grand permet de préparer des recettes plus complexes, mais s'il déborde, il faut ranger quelque chose pour faire de la place.

!!! tip "Pour aller plus loin"
    La **mémoire partagée** entre plusieurs agents et plusieurs appareils (fichiers `AGENTS.md`, coffres Obsidian synchronisés avec GitHub…) est expliquée dans [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

## Modèle, produit, interface : ne plus confondre

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Quand vous dites "Claude", vous parlez de quoi exactement ? Il y a trois réponses possibles. »
- « ChatGPT et GPT, ce n'est pas la même chose. »
- « Le même cerveau peut se cacher dans dix applications différentes. »
Message clé : Le modèle est le cerveau, le produit est le service construit autour, l'interface est l'endroit où vous l'utilisez ; un même modèle peut alimenter plusieurs produits.
-->

C'est **la** confusion la plus fréquente chez les débutants, et elle rend tout le reste incompréhensible. Le même nom peut désigner trois choses différentes.

![Schéma en trois étages. En haut, l'interface : là où vous tapez ou parlez (site web, appli mobile, appli de bureau, terminal, Telegram ou WhatsApp). Au milieu, le produit : le service construit autour du modèle, qui ajoute compte, historique, mémoire, fichiers, outils et connexions (appli Claude, ChatGPT, Gemini, Vibe, Claude Code, Codex). En bas, le modèle (LLM) : le cerveau qui calcule la réponse (modèles Claude, GPT, Gemini, Mistral, Llama, Qwen). Votre question descend de l'interface vers le modèle, la réponse remonte.](images/comprendre-ia-generative-llm/schema-modele-produit-interface.svg){ loading=lazy }
/// caption
Trois étages : le modèle calcule, le produit organise, l'interface affiche.
///

### Le modèle

Le **modèle** est le cerveau : le LLM lui-même. Il ne fait qu'une chose : recevoir du texte et produire du texte. Il n'a ni compte utilisateur, ni historique, ni bouton « joindre un fichier ».

Exemples : les modèles **Claude** (Opus, Sonnet, Haiku) d'Anthropic, les modèles **GPT** d'OpenAI, les modèles **Gemini** de Google, les modèles de **Mistral AI**, les modèles ouverts **Llama**, **Qwen**, **DeepSeek**, **Gemma**…

### Le produit

Le **produit** est le service construit autour du modèle. C'est lui qui ajoute tout ce qui rend le modèle utilisable :

- votre **compte** et votre **abonnement** ;
- l'**historique** des conversations ;
- la **mémoire** de vos préférences ;
- la possibilité de **joindre des fichiers**, de **chercher sur le web**, de **générer des images** ;
- les **outils** et les **connexions** à vos applications (Gmail, Google Drive…).

Exemples : l'application **ChatGPT** (qui utilise les modèles GPT), l'application **Claude** (modèles Claude), **Gemini** (modèles Gemini), **Vibe** (modèles Mistral), mais aussi **Claude Code**, **Codex** ou **Hermes**, qui sont des produits d'un autre genre : des agents.

### L'interface

L'**interface** est l'endroit où vous utilisez le produit : un **site web**, une **application mobile**, une **application de bureau** (Windows, Mac), un **terminal** (une fenêtre noire où l'on tape des commandes), une **extension** dans un logiciel, ou même une **messagerie** comme Telegram ou WhatsApp.

!!! example "Exemple concret"
    « J'utilise Claude Code dans VS Code avec Claude Opus » se lit ainsi :

    - **Claude Opus** = le **modèle** (le cerveau) ;
    - **Claude Code** = le **produit** (un agent qui sait lire et modifier des fichiers) ;
    - **VS Code** = l'**interface** (l'éditeur de code dans lequel il s'affiche).

### Un modèle, plusieurs produits ; un produit, plusieurs modèles

Les combinaisons sont nombreuses :

- un même modèle Claude alimente l'application Claude, Claude Code, Claude Duet… mais aussi des produits d'autres entreprises (par exemple des assistants de code comme Kilo Code ou Cursor) ;
- un même produit peut proposer plusieurs modèles : Kilo Code, Hermes ou OpenClaw vous laissent choisir entre des modèles d'Anthropic, d'OpenAI, de Google ou des modèles ouverts.

C'est pour cela que la question « quelle est la meilleure IA ? » n'a pas de réponse simple : on compare parfois des modèles, parfois des produits, parfois des interfaces.

## Modèle fermé, modèle ouvert

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Certaines IA, vous pouvez les télécharger et les faire tourner chez vous. Gratuitement. »
- « Open source, open weight : la différence que personne n'explique. »
- « Les modèles de ChatGPT restent chez OpenAI. Llama, lui, se télécharge. »
Message clé : Un modèle fermé ne s'utilise qu'à travers les services de son fabricant ; un modèle ouvert peut être téléchargé et exécuté sur votre propre matériel.
-->

Les modèles se répartissent en deux grandes catégories.

| | Modèle **fermé** (propriétaire) | Modèle **ouvert** (*open weight*) |
|---|---|---|
| Principe | Le fichier du modèle reste chez le fabricant | Le fichier du modèle est téléchargeable |
| Comment l'utiliser | Via le produit ou l'API du fabricant, sur Internet | Sur votre PC, votre serveur, ou chez un hébergeur de votre choix |
| Exemples | Claude (Anthropic), GPT (OpenAI), Gemini (Google), certains modèles Mistral | Llama (Meta), une partie des modèles Mistral, Qwen (Alibaba), DeepSeek, Gemma (Google), gpt-oss (OpenAI) |
| Points forts | Souvent les plus performants, rien à installer | Confidentialité, indépendance, pas d'abonnement obligatoire |
| Points faibles | Dépendance au fabricant, données envoyées chez lui | Demande du matériel puissant pour les gros modèles |

!!! note "Open source ou open weight ?"
    On dit souvent « modèle open source » par abus de langage. En réalité, la plupart des modèles ouverts sont **open weight** : on peut télécharger le modèle (ses « poids », c'est-à-dire ses paramètres) et l'utiliser, mais on n'a pas forcément accès à tout ce qui a servi à le fabriquer (données d'entraînement, code d'entraînement), et la licence peut imposer des conditions.

Pour voir où et comment ces modèles tournent, lisez [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md). Pour un premier essai concret d'un modèle ouvert sur votre machine, le wiki propose [Installer et utiliser Ollama pour exécuter des LLM en local](../../ia/installer-utiliser-ollama-llm-local.md).

## Ce que les LLM font bien… et moins bien

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 5 choses où l'IA vous fait gagner des heures. Et 3 où elle peut vous piéger. »
- « Une IA peut écrire un poème en 3 secondes… et rater un calcul de CM2. »
- « Avant de confier une tâche à une IA, posez-vous cette question. »
Message clé : Les LLM excellent pour écrire, résumer, reformuler et expliquer, mais restent fragiles sur les faits précis, les calculs sans outil et l'actualité sans recherche web.
-->

| Les LLM sont très bons pour… | Ils sont moins fiables pour… |
|---|---|
| Rédiger et reformuler (mails, courriers, posts) | Citer des faits précis sans source (dates, chiffres, lois) |
| Résumer un long document | Faire des calculs complexes « de tête » (sans outil de calcul) |
| Expliquer une notion simplement | Connaître l'actualité (sans recherche web) |
| Traduire | Savoir ce qu'ils ne savent pas (ils répondent même quand ils ignorent) |
| Trouver des idées, structurer un plan | Garder en tête une très longue conversation sans rien oublier |
| Écrire et corriger du code | Prendre des décisions à votre place sur des sujets sensibles |

La bonne nouvelle : la plupart des faiblesses de la colonne de droite se corrigent en **donnant des outils** au modèle (recherche web, calculatrice, accès à vos documents). C'est exactement ce que font les **agents**, présentés dans [Les agents IA avec harness](agents-ia-harness-claude-code-codex-antigravity.md).

## Du modèle à l'agent : ce qui change

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un chatbot vous dit comment faire. Un agent le fait. »
- « Donnez des mains à un cerveau, et vous obtenez un agent. »
- « La vraie révolution de l'IA en 2026, ce ne sont pas les chatbots. »
Message clé : Un agent IA, c'est un modèle à qui l'on donne des outils et le droit de les utiliser en boucle pour accomplir une tâche.
-->

Un modèle seul ne fait que **produire du texte**. Pour qu'il **agisse** (envoyer un mail, modifier un fichier, remplir un formulaire), il faut le placer dans un programme qui :

1. lui donne des **outils** (lire un fichier, chercher sur le web, cliquer dans un navigateur…) ;
2. exécute réellement les actions qu'il demande ;
3. lui renvoie le résultat, pour qu'il décide de la suite ;
4. recommence jusqu'à ce que la tâche soit terminée.

Ce programme s'appelle un **harness** (harnais) et l'ensemble forme un **agent IA**. C'est tout le sujet de la suite du parcours :

- [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md) : le modèle qui répond ;
- [Les agents IA avec harness](agents-ia-harness-claude-code-codex-antigravity.md) : le modèle qui agit quand on lui demande ;
- [Les agents autonomes et proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md) : le modèle qui prend l'initiative ;
- [Les équipes d'agents](equipes-agents-ia-multica-paperclip.md) : plusieurs agents qui se répartissent le travail.

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 7 mots pour enfin comprendre l'IA. Enregistrez cette vidéo. »
- « Le lexique de l'IA en 60 secondes. »
Message clé : Sept mots suffisent pour comprendre de quoi on parle : IA générative, LLM, prompt, token, contexte, hallucination, modèle/produit/interface.
-->

| Terme | En une phrase |
|---|---|
| **IA générative** | Une IA qui crée du contenu nouveau (texte, image, son, vidéo) |
| **LLM** | Grand modèle de langage : le « cerveau » qui comprend et produit du texte |
| **Prompt** | La consigne que vous donnez à l'IA |
| **Token** | Petit morceau de texte (≈ ¾ de mot en anglais, un peu moins en français) : l'unité de mesure des IA |
| **Fenêtre de contexte** | Tout ce que le modèle peut lire à un instant donné |
| **Hallucination** | Une information fausse mais crédible inventée par l'IA |
| **Modèle / produit / interface** | Le cerveau / le service autour / l'endroit où vous l'utilisez |
| **Modèle ouvert** | Un modèle téléchargeable que l'on peut faire tourner chez soi |

## Glossaire

IA générative
:   Famille d'intelligences artificielles capables de produire du contenu nouveau : texte, images, son, vidéo, code.

LLM (grand modèle de langage)
:   Programme entraîné sur d'immenses quantités de texte pour comprendre et produire du langage. C'est le « cerveau » des chatbots et des agents.

Paramètres
:   Les milliards de nombres qui constituent un modèle et qui sont réglés pendant son entraînement.

Date de coupure des connaissances
:   Date au-delà de laquelle le modèle n'a rien appris pendant son entraînement.

Prompt
:   Consigne ou question envoyée à l'IA.

Prompt système
:   Instructions cachées envoyées par le produit au modèle avant vos messages.

Token
:   Petit morceau de texte utilisé par les modèles pour lire et écrire ; sert à mesurer la taille d'un texte, le contexte et le prix.

Fenêtre de contexte
:   Quantité maximale de texte (en tokens) que le modèle peut prendre en compte à un instant donné.

Hallucination
:   Réponse fausse mais présentée de façon crédible par une IA.

Modèle ouvert (*open weight*)
:   Modèle dont le fichier peut être téléchargé et exécuté sur son propre matériel.

Retrouvez les principaux termes du parcours dans [le glossaire complet](glossaire-ia.md).

## Questions de révision

1. Quelle est la différence entre l'IA « classique » d'un filtre anti-spam et l'IA générative ?
2. Expliquez avec vos mots comment un LLM produit une réponse.
3. Vous discutez depuis deux heures avec un chatbot et il semble avoir oublié ce que vous lui avez dit au début. Quelle notion explique ce phénomène ?
4. Dans la phrase « j'utilise ChatGPT sur mon téléphone avec un modèle GPT », identifiez le modèle, le produit et l'interface.
5. Citez deux avantages et un inconvénient d'un modèle ouvert par rapport à un modèle fermé.

??? success "Corrigé"
    1. Le filtre anti-spam **classe** des messages (spam ou pas spam) ; l'IA générative **crée** du contenu nouveau (un texte, une image…).
    2. Le modèle lit tout le texte qu'il reçoit, calcule la probabilité de chaque suite possible, choisit un petit morceau de texte (un token), l'ajoute à la suite et recommence jusqu'à la fin de la réponse.
    3. La **fenêtre de contexte** : quand elle est pleine, les plus anciens messages en sortent ou sont résumés, et le modèle ne les « voit » plus.
    4. Modèle : **GPT** ; produit : **ChatGPT** ; interface : l'**application mobile** sur le téléphone.
    5. Avantages : confidentialité (les données peuvent rester chez soi), indépendance vis-à-vis du fabricant, pas d'abonnement obligatoire. Inconvénient : il faut du matériel puissant pour faire tourner les gros modèles, et ils sont souvent un peu moins performants que les meilleurs modèles fermés.

## Ressources

- [Anthropic — Présentation des modèles Claude](https://platform.claude.com/docs/fr/models/overview) — Les familles de modèles Claude et leurs fenêtres de contexte
- [OpenAI — Qu'est-ce qu'un token ?](https://help.openai.com/en/articles/4936856-understanding-and-counting-tokens) — Explication officielle des tokens (en anglais)
- [OpenAI Tokenizer](https://platform.openai.com/tokenizer) — Outil en ligne pour voir comment un texte est découpé en tokens
- [Google — Prompt design strategies](https://aistudio.google.com/docs/prompting-strategies) — Conseils pour rédiger de bons prompts (en anglais)
- [CNIL — Intelligence artificielle](https://www.cnil.fr/fr/intelligence-artificielle) — Ressources de la CNIL sur l'IA et les données personnelles
