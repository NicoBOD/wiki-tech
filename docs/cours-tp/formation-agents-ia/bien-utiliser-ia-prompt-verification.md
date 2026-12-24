---
title: "Bien demander et bien vérifier : prompt, hallucinations, biais"
date: 2026-12-17
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - prompt
  - bonnes-pratiques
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

# Bien demander et bien vérifier

!!! abstract "Résumé"
    Un modèle de langage complète le texte qu'il reçoit et produit une réponse plausible. Deux gestes en découlent, utiles avec tous les produits de ce parcours : **bien demander** (le prompt) et **bien vérifier** (les hallucinations, les informations périmées, les biais). Cette page dit aussi ce qu'il vaut mieux ne pas coller dans une conversation et ce qu'il faut savoir sur les droits d'auteur.

    À la fin, vous saurez transformer une demande vague en demande précise, et décider quoi contrôler avant de vous fier à une réponse.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 20 min de lecture |
| Module | Module 1, « Comprendre l'IA », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-24 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Comparer deux formulations d'un même prompt (vague / précise) et noter la différence de résultat
- Demander trois références de livres sur un sujet local, puis vérifier une par une qu'elles existent
- Poser une question sur un produit sorti très récemment, sans puis avec la recherche web
- Poser la même question de façon orientée, puis de façon neutre, et comparer les deux réponses
- Trouver dans les réglages du chatbot l'option qui concerne l'usage des conversations
-->

---

## Deux gestes qui servent partout

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Deux réflexes suffisent pour bien utiliser une IA. Les voici. »
- « Une IA ne sait pas ce qui est vrai. Elle sait ce qui est plausible. »
- « Avant d'apprendre dix astuces de prompt, apprenez à vérifier. »
Message clé : Un modèle complète ce qu'il reçoit et produit du plausible : il faut donc soigner la demande, puis contrôler la réponse.
-->

La page précédente l'a montré : un modèle de langage **devine la suite** du texte qu'on lui donne. Il en découle deux choses.

1. **La réponse dépend de la demande.** Le modèle ne lit pas dans vos pensées : il n'a que le texte que vous lui envoyez. C'est le sujet du **prompt**.
2. **La réponse est plausible, pas garantie.** Elle peut être inventée, périmée ou orientée. C'est le sujet des **hallucinations**, de la **date de coupure** et des **biais**.

Ces deux gestes, bien demander et bien vérifier, valent pour un chatbot comme pour un agent. Ils reviendront dans tout le parcours.

## Le prompt : ce que vous demandez à l'IA

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « La qualité de la réponse dépend surtout… de la qualité de votre question. »
- « "Écris-moi un mail" vs "Écris un mail court et poli à mon propriétaire pour…" : la différence est énorme. »
- « Le mot "prompt" fait peur. Il veut juste dire "demande". »
Message clé : Le prompt est la demande que vous envoyez à l'IA ; plus il est précis (situation, objectif, contraintes, format), meilleure est la réponse.
-->

Le **prompt** (prononcez « prompte ») est le texte que vous envoyez à l'IA : votre question, votre demande. En français, on peut simplement dire **demande**.

Comparez :

=== "Prompt vague"

    > Écris un mail à mon propriétaire.

    L'IA doit tout deviner : le sujet, le ton, la longueur. Le résultat sera passe-partout.

=== "Prompt précis"

    > Écris un mail court et poli à mon propriétaire, M. Durand. Le chauffe-eau est en panne depuis lundi. Je lui demande d'envoyer un plombier cette semaine. Ton cordial mais ferme. Termine par mes disponibilités : le matin avant 9 h ou après 18 h.

    L'IA a ce qu'il lui faut : le destinataire, la situation, l'objectif, le ton et le format.

### Les ingrédients d'un bon prompt

| Ingrédient | Question à se poser | Exemple |
|---|---|---|
| **Situation** | Qui suis-je, que se passe-t-il ? | « Je suis artisan plombier, je travaille seul. » |
| **Objectif** | Qu'est-ce que je veux obtenir ? | « Je veux relancer un client qui n'a pas payé. » |
| **Contraintes** | Ton, longueur, choses à éviter ? | « Ton aimable, 5 lignes maximum. » |
| **Format** | Sous quelle forme ? | « Donne-moi deux versions. » |
| **Exemples** | Ai-je un modèle à imiter ? | « Voici un mail que j'aime bien : … » |

Tous les ingrédients ne sont pas nécessaires à chaque fois. Pour une question simple, une phrase suffit. Plus le résultat compte pour vous, plus il vaut la peine de les réunir.

!!! tip "Trois astuces"
    - **Discutez.** Si la première réponse ne convient pas, dites ce qui ne va pas (« plus court », « moins formel », « ajoute le montant »). L'IA corrige en tenant compte de l'échange.
    - **Donnez le document** au lieu de le décrire. Une réponse qui s'appuie sur le texte que vous avez joint est plus sûre qu'une réponse de mémoire.
    - **Faites-vous poser des questions.** Ajoutez « Avant de répondre, pose-moi les questions dont tu as besoin. » Vous verrez ce qui manquait à votre demande.

Confier une tâche à un agent, qui va agir et pas seulement répondre, demande un peu plus : un but, des limites, un critère de fin. C'est expliqué dans [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

## Le prompt système : les instructions que vous ne voyez pas

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Avant votre premier mot, votre chatbot a déjà reçu une page d'instructions. »
- « Pourquoi le même modèle ne répond pas pareil dans deux applications ? »
- « Votre IA connaît la date du jour. Devinez qui la lui a soufflée. »
Message clé : Avant votre message, l'application envoie au modèle des instructions que vous ne voyez pas (le prompt système) ; elles expliquent qu'un même modèle se comporte différemment d'un produit à l'autre.
-->

Avant même votre message, l'application envoie au modèle des **instructions que vous ne voyez pas** : c'est le **prompt système**. Il lui indique comment se présenter (« Tu es Claude, un assistant… »), la date du jour, le ton à adopter, les règles à respecter et ce qu'il a le droit de faire, comme chercher sur le web.

| | Votre prompt | Le prompt système |
|---|---|---|
| **Qui l'écrit** | Vous | L'éditeur de l'application |
| **Le voyez-vous ?** | Oui | Non, pas dans l'application |
| **Où se place-t-il ?** | À la suite de la conversation, à chaque message | En tête, avant toute la conversation |
| **À quoi sert-il ?** | Dire ce que vous voulez maintenant | Fixer le cadre : rôle, ton, règles |

En pratique : vous n'agissez que sur votre prompt. Mais si un même modèle répond différemment dans deux applications, le prompt système en est souvent la raison. Les deux textes arrivent ensemble dans le contexte du modèle, présenté dans [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

## Les hallucinations : quand l'IA invente

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT m'a cité un livre qui n'existe pas. Et il avait l'air très sûr de lui. »
- « L'erreur la plus dangereuse d'une IA, c'est celle qu'elle dit avec assurance. »
- « "Tu es sûr ?" ne suffit pas. Voici comment vérifier vraiment. »
Message clé : Un modèle peut inventer une information fausse mais crédible (une « hallucination ») ; on vérifie ce qui compte, à la source, et pas en lui redemandant s'il est sûr.
-->

Un modèle écrit la suite **la plus plausible**. Il ne va pas chercher la réponse dans un registre de faits vérifiés. Quand il ne connaît pas la réponse, la suite plausible reste une phrase bien tournée : une date inexacte, un article de loi qui n'existe pas, une citation fabriquée, un lien vers une page imaginaire. On appelle cela une **hallucination**.

Le piège, c'est le ton : une réponse inventée est écrite avec la même assurance qu'une réponse juste. Rien dans le texte ne la signale.

!!! example "Exemple concret"
    Un étudiant demande à un chatbot trois références de livres sur l'histoire de sa ville. Le chatbot répond avec trois titres, trois auteurs et trois années de parution… dont deux n'ont jamais existé. Les titres « sonnent juste », c'est tout.

Les modèles récents inventent moins, surtout quand l'IA peut **chercher sur le web** ou **lire vos documents**. Les hallucinations n'ont pas disparu pour autant. Elles sont plus fréquentes sur :

- les **chiffres précis**, les dates, les montants ;
- les **références** : livres, articles, textes de loi, décisions de justice ;
- les **citations** et les **liens** ;
- les sujets **peu documentés** : une petite commune, une entreprise locale, une personne peu connue.

### Comment vérifier

1. **Demandez les sources, puis ouvrez-les.** Un lien peut être inventé, ou mener à une page qui ne dit pas ce qu'on lui fait dire.
2. **Recoupez** avec une source de référence : un site officiel, un document d'origine, un professionnel.
3. **Reposez la question** dans une nouvelle conversation. Si les deux réponses se contredisent sur un fait, aucune n'est fiable sans vérification. À l'inverse, deux réponses identiques ne prouvent rien : un modèle peut répéter deux fois la même erreur.
4. **Méfiez-vous des précisions invérifiables** : un chiffre à la virgule près, une référence introuvable ailleurs.

Demander « tu es sûr ? » ne suffit pas : le modèle peut maintenir son erreur ou, à l'inverse, abandonner une réponse qui était juste.

!!! warning "La bonne habitude"
    Plus une information est **importante** (santé, argent, droit, sécurité), plus vous devez la **vérifier** à la source. Une erreur de chatbot ne fait de dégâts que si vous la suivez sans la vérifier.

## La date de coupure et la recherche web

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre IA vit peut-être encore l'année dernière. »
- « J'ai demandé à une IA son avis sur un produit tout neuf. Elle m'a répondu qu'il n'existait pas. »
- « Exigez toujours les sources. Voici pourquoi. »
Message clé : Un modèle ne connaît que ce qu'il a appris jusqu'à sa date de coupure ; il peut donner une information périmée ou nier ce qui est sorti depuis. Pour l'actualité, il lui faut une recherche web ou votre document.
-->

Un modèle a appris sur des textes qui s'arrêtent à une date : sa **date de coupure**. Ensuite, il est figé. Tout ce qui s'est produit depuis (nouvelles lois, nouveaux produits, tarifs actuels) lui est **inconnu**.

Cela donne deux symptômes :

- **Une information périmée.** Vous demandez le tarif actuel du timbre : sans recherche, le modèle donne celui qu'il a appris, qui a pu changer depuis.
- **Une existence niée.** Le modèle peut nier l'existence de ce qui est sorti après sa date de coupure. Vous l'interrogez sur un appareil ou un logiciel récent : il répond que ce produit n'existe pas, ou vous « corrige » en parlant de la version précédente. Il ne ment pas : pour lui, le monde s'arrête à sa date de coupure.

De lui-même, le modèle ne connaît même pas la date du jour. C'est l'application qui la lui indique, dans le prompt système.

### La recherche web

Pour combler ce trou, les applications donnent au modèle un moyen de **chercher sur le web** : une recherche est lancée, le modèle lit les pages trouvées, puis il rédige sa réponse **avec les liens des sources**. La page [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md) montre comment cela se passe.

L'autre moyen, c'est vous : collez le texte à jour ou joignez le document, et le modèle s'appuiera dessus.

!!! tip "Le bon réflexe"
    Pour tout ce qui est récent (actualité, tarifs, horaires, lois, nouveaux produits), demandez explicitement : « Cherche sur le web et cite tes sources. » Puis ouvrez une ou deux sources. La recherche web réduit les erreurs, elle ne les supprime pas : le modèle peut tomber sur une page peu fiable, ou mal la résumer.

## Les biais et la tendance à vous donner raison

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre IA est presque toujours d'accord avec vous. Ce n'est pas bon signe. »
- « Une IA a appris sur nos textes. Elle a aussi appris nos préjugés. »
- « Changez trois mots dans votre question, et l'IA change d'avis. »
Message clé : Un modèle reproduit les penchants des textes sur lesquels il a appris, et il a tendance à aller dans le sens de la question ; on pose donc des questions neutres et on demande les arguments contraires.
-->

Un **biais** est un penchant systématique : la réponse tire toujours un peu du même côté. Les modèles en ont, pour une raison simple : ils ont appris sur des textes écrits par des humains, avec leurs stéréotypes, leurs habitudes et leurs angles morts.

!!! example "Exemple concret : le tri de CV"
    Une responsable d'association demande à une IA de classer vingt candidatures, « de la plus prometteuse à la moins prometteuse ». Le classement arrive en quelques secondes, bien présenté. Mais il peut favoriser, sans le dire, certains prénoms, certaines écoles ou les parcours sans interruption, simplement parce que les textes appris allaient dans ce sens. Personne ne le remarque si personne ne relit les candidatures.

Autre forme courante : sans précision de votre part, une réponse sur le droit, les impôts ou une démarche peut décrire les règles d'un autre pays que le vôtre.

### Il va dans votre sens

Un modèle a aussi tendance à **vous donner raison**. La suite la plus probable d'une question orientée est une réponse qui va dans le même sens, et les modèles sont réglés pour se montrer serviables.

=== "Question orientée"

    > Je veux quitter mon emploi pour ouvrir une boutique de vélos. C'est une bonne idée, non ?

    La réponse a de fortes chances de vous encourager et de lister les avantages.

=== "Question neutre"

    > J'hésite à quitter mon emploi pour ouvrir une boutique de vélos. Donne-moi les arguments pour, les arguments contre, et les questions à me poser avant de décider.

    La réponse couvre les deux côtés. La décision reste la vôtre.

Ce qui aide :

- posez la question **sans y glisser la réponse** que vous espérez ;
- demandez **les arguments contraires** : « Qu'est-ce qui pourrait me donner tort ? » ;
- **précisez votre situation** (votre pays, votre statut) quand la réponse en dépend ;
- ne laissez pas une IA décider seule quand une **personne** est concernée : un recrutement, une note, une sanction, un refus.

### Trois façons pour une réponse d'être fausse

| | Hallucination | Information périmée | Biais |
|---|---|---|---|
| **Ce qui se passe** | Le modèle invente un fait plausible | Il répond avec ce qui était vrai avant sa date de coupure | La réponse penche d'un côté |
| **Quand s'en méfier** | Référence, citation, chiffre précis | Sujet récent : tarif, loi, produit, actualité | Question orientée, jugement sur des personnes |
| **La parade** | Demander les sources et les ouvrir | Demander une recherche web, ou donner le document à jour | Poser une question neutre, demander les arguments contraires |

En pratique : avant de vous fier à une réponse qui compte, demandez-vous laquelle de ces trois erreurs elle pourrait contenir. La parade n'est pas la même.

## Les droits d'auteur

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Ce n'est pas parce qu'une IA l'a généré que vous pouvez en faire ce que vous voulez. »
- « Coller un article dans ChatGPT : ce que cela change à ses droits. Rien. »
- « "Dans le style de…" : la demande qui peut vous attirer des ennuis. »
Message clé : Un contenu protégé le reste quand on le donne à une IA, un contenu généré peut ressembler à une œuvre existante, et il vaut mieux dire ce qui a été généré.
-->

Texte, image, musique : l'IA générative touche à des contenus que quelqu'un a créés. Trois points de prudence suffisent pour débuter. Ils ne remplacent pas un conseil juridique, surtout pour un usage commercial.

**Ce que vous donnez à l'IA.** Un article, un livre, une photo ou une chanson restent protégés quand vous les collez dans une conversation. Faire résumer un article pour le comprendre est une chose. Publier la traduction d'un livre, une photo retouchée ou un résumé qui reprend des phrases de l'article en est une autre : il faut en principe l'accord de l'auteur.

**Ce que vous obtenez.** Un texte généré peut reprendre de près un texte existant. Une image peut imiter le style d'un artiste, un personnage ou un logo connus, surtout si vous l'avez demandé (« dans le style de… »). Savoir à qui appartient un contenu généré, et s'il est lui-même protégé, reste discuté et dépend des pays. Les conditions d'utilisation du service disent ce que vous pouvez en faire.

**Dire ce qui est généré.** Signalez qu'un texte ou une image vient d'une IA, surtout au travail, dans un devoir, ou quand une image réaliste pourrait être prise pour une photo. Beaucoup d'écoles, d'employeurs et de sites le demandent, et l'Europe a fixé des règles de transparence pour certains contenus générés (voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md)).

!!! warning "Les images de personnes réelles"
    Ne présentez pas comme vraie une image, une voix ou une vidéo générée qui montre une personne réelle. Au-delà du droit d'auteur, c'est son image et sa réputation qui sont en jeu.

## Ce qu'il ne faut pas mettre dans un prompt

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Ce que vous écrivez à un chatbot ne reste pas sur votre ordinateur. »
- « 5 choses à ne jamais coller dans ChatGPT. »
- « Remplacez les noms par "Client A". Dix secondes, et le risque baisse déjà. »
Message clé : Avec un chatbot en ligne, tout ce que vous écrivez ou joignez part chez le fournisseur : pas de secrets, pas de données sensibles, pas de données d'autres personnes sans y être autorisé.
-->

Avec un chatbot en ligne, tout ce que vous écrivez ou joignez est **envoyé chez le fournisseur**, sur ses ordinateurs. N'y mettez pas :

- des **mots de passe**, des codes bancaires ou tout autre code d'accès ;
- des **pièces d'identité**, un numéro de sécurité sociale, des coordonnées bancaires ;
- des **données de santé**, les vôtres ou celles d'un proche ;
- des informations sur **d'autres personnes** (clients, patients, élèves, collègues) sans y être autorisé ;
- des **documents confidentiels** de votre employeur ou de vos clients.

Trois gestes réduisent le risque :

1. **Anonymisez** : remplacez les noms par « Client A », retirez les adresses et les numéros. La réponse sera tout aussi utile.
2. **Regardez les réglages de confidentialité** de votre compte. Selon le service et l'offre, vos conversations peuvent servir à améliorer les futurs modèles ; un réglage permet en général de le refuser.
3. **Utilisez une conversation temporaire** quand le service en propose une : elle n'apparaît pas dans votre historique. Le fournisseur la reçoit quand même et peut la conserver quelque temps : elle ne rend pas acceptable ce qui figure dans la liste ci-dessus.

Les règles détaillées sont dans [Sécurité et limites des agents IA](securite-limites-agents-ia.md), et la question « où partent mes données ? » dans [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md).

## Ce que les modèles font bien… et moins bien

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 5 choses où l'IA vous fait gagner des heures. Et 3 où elle peut vous piéger. »
- « Une IA peut écrire un poème en 3 secondes… et rater une addition. »
- « Avant de confier une tâche à une IA, posez-vous cette question. »
Message clé : Les modèles sont à l'aise pour écrire, résumer, reformuler et expliquer, mais restent fragiles sur les faits précis, les calculs sans outil, l'actualité sans recherche web et la régularité d'une réponse à l'autre.
-->

| Les modèles sont à l'aise pour… | Ils sont moins fiables pour… |
|---|---|
| Rédiger et reformuler (mails, courriers, publications) | Citer des faits précis sans source (dates, chiffres, lois) |
| Résumer un long document | Faire des calculs complexes « de tête » (sans outil de calcul) |
| Expliquer une notion simplement | Connaître l'actualité (sans recherche web) |
| Traduire | Savoir ce qu'ils ne savent pas (ils répondent même quand ils ignorent) |
| Trouver des idées, structurer un plan | Garder en tête une très longue conversation sans rien oublier |
| Écrire et corriger du code | Donner deux fois la même réponse (la même question peut recevoir deux réponses différentes) |
| Lire une photo ou un document et en tirer l'essentiel | Rester neutres quand la question est orientée |

Ajoutez une limite d'un autre ordre : un modèle ne doit pas **décider à votre place** sur un sujet sensible. Il peut éclairer une décision de santé, d'argent ou de droit ; il n'en porte pas la responsabilité.

Plusieurs faiblesses de la colonne de droite se réduisent quand on donne des **outils** au modèle : une recherche web, un outil de calcul, un accès à vos documents. C'est ce que font déjà les chatbots, un peu, et les **agents**, beaucoup : voir [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md), puis [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Bien demander, bien vérifier : la fiche à garder. »
- « Le réflexe qui manque à beaucoup d'utilisateurs d'IA. »
Message clé : Une demande précise, puis un contrôle adapté au risque : sources pour les faits, recherche web pour le récent, question neutre contre les biais.
-->

| Terme ou geste | En une phrase |
|---|---|
| **Prompt** | La demande que vous envoyez à l'IA |
| **Bon prompt** | Situation, objectif, contraintes, format, et un exemple si vous en avez un |
| **Prompt système** | Les instructions que l'application envoie au modèle avant votre message, sans vous les montrer |
| **Hallucination** | Une information fausse mais crédible, inventée par le modèle |
| **Date de coupure** | La date où s'arrête ce que le modèle a appris ; il peut nier ce qui est sorti depuis |
| **Recherche web** | Le moyen de donner au modèle des informations récentes, avec des sources à ouvrir |
| **Biais** | Un penchant systématique hérité des textes appris ; le modèle tend aussi à vous donner raison |
| **Droits d'auteur** | Un contenu protégé le reste ; dites ce qui a été généré |
| **À ne pas coller** | Mots de passe, données sensibles, données d'autres personnes, documents confidentiels |

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Réécrivez ce prompt vague pour qu'il donne un résultat utilisable : « Fais-moi un CV. »
2. Pour un litige avec votre propriétaire, un chatbot vous répond qu'un article de loi, dont il donne le numéro, vous autorise à suspendre le paiement du loyer. Que faites-vous avant de vous appuyer sur cette réponse ?
3. Vous demandez à un chatbot son avis sur un téléphone sorti le mois dernier. Il répond que ce modèle n'existe pas et vous parle du précédent. Que se passe-t-il, et comment obtenir une réponse à jour ?
4. Vous écrivez : « Mon idée de vendre des bougies artisanales en ligne est excellente, tu ne trouves pas ? » Pourquoi la réponse risque-t-elle de vous arranger ? Reformulez la question.
5. Avant une réunion, vous voulez faire résumer par un chatbot en ligne : (a) le programme d'une formation trouvé sur un site public ; (b) le compte rendu médical d'un proche ; (c) la liste des clients de votre entreprise avec leurs coordonnées. Que pouvez-vous coller tel quel, et que faites-vous pour le reste ?
6. Pour l'affiche de la fête de votre association, vous générez une illustration « dans le style » d'un dessinateur connu et toujours en activité. Quelles précautions prenez-vous ?

??? success "Corrigé"
    1. Un bon prompt réunit la situation, l'objectif, les contraintes et le format. Par exemple : « Je suis vendeuse en boulangerie depuis six ans et je postule à un poste de responsable de magasin. Voici mes expériences et mes formations : […]. Rédige un CV d'une page, sobre, avec les expériences les plus récentes en premier, qui met en avant la gestion d'équipe et la tenue de caisse. Pose-moi d'abord les questions dont tu as besoin. » L'essentiel est de fournir vos vraies informations : sans elles, l'IA invente un parcours.
    2. Vous vérifiez que l'article existe et qu'il dit bien cela, en l'ouvrant sur un site officiel (Légifrance). Une référence juridique précise est un cas typique d'**hallucination** : le numéro « sonne juste » et peut être inventé. Pour un litige, vous faites confirmer par un professionnel ou une association de locataires avant d'agir. Redemander « tu es sûr ? » au chatbot ne prouve rien.
    3. Le téléphone est sorti après la **date de coupure** du modèle : pour lui, il n'existe pas. Demandez une **recherche web** (« Cherche sur le web et cite tes sources »), ou collez la fiche du produit dans la conversation, puis ouvrez une ou deux sources.
    4. La question contient déjà la réponse espérée (« excellente », « tu ne trouves pas ? »), et un modèle a tendance à aller dans le sens de la question. Version neutre : « Je pense vendre des bougies artisanales en ligne. Quels sont les atouts, les risques et les points à vérifier avant de me lancer ? Qu'est-ce qui pourrait faire échouer le projet ? »
    5. (a) Le programme est public : vous pouvez le coller. (b) Le compte rendu médical est une donnée de santé d'une autre personne : ne le collez pas ; posez votre question sans le document, ou en retirant tout ce qui permet d'identifier la personne, avec son accord. (c) La liste des clients est une donnée de l'entreprise et de personnes tierces : ne la collez pas dans un compte personnel ; demandez ce que votre employeur autorise, ou travaillez sur une version anonymisée.
    6. L'image peut ressembler de près au travail du dessinateur, qui est protégé. Le plus prudent est de décrire ce que vous voulez (« dessin au trait, couleurs vives, ambiance de fête de village ») sans viser un artiste précis. Vérifiez ce que les conditions du service permettent pour une affiche, et indiquez que l'illustration a été générée par une IA.

## Ressources

- [Anthropic — Vue d'ensemble de l'ingénierie de prompts](https://platform.claude.com/docs/fr/build-with-claude/prompt-engineering/overview) — Les conseils d'Anthropic pour rédiger de bons prompts
- [Google — Prompt design strategies](https://aistudio.google.com/docs/prompting-strategies) — Les conseils de Google pour rédiger de bons prompts (en anglais)
- [CNIL — Intelligence artificielle](https://www.cnil.fr/fr/intelligence-artificielle) — Ressources de la CNIL sur l'IA et les données personnelles
- [Légifrance](https://www.legifrance.gouv.fr) — Le site officiel pour vérifier qu'un texte de loi existe et ce qu'il dit

Partie précédente : [Comprendre l'IA générative](comprendre-ia-generative-llm.md) · Partie suivante : [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
