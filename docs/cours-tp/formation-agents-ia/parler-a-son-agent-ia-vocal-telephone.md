---
title: "Parler à son agent IA : messages vocaux sur WhatsApp ou Telegram, mode vocal et agents téléphoniques"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - vocal
  - telegram
  - whatsapp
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

# Parler à son agent IA

!!! abstract "Résumé"
    Plus besoin de taper au clavier : on peut aujourd'hui **envoyer un message vocal** à son agent sur WhatsApp ou Telegram, **discuter de vive voix** avec une application d'IA en temps réel, comme au téléphone, ou encore confier le **standard téléphonique** d'une entreprise à un agent vocal. Ces trois usages sont souvent confondus. Cet article les distingue clairement, explique ce qui se passe techniquement (transcription, synthèse vocale), donne des exemples concrets et rappelle les règles de vie privée à respecter.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 25 min de lecture |
| Module | Un agent au quotidien, du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Relier Hermes à Telegram (bot BotFather) et lui envoyer un premier message vocal
- Activer la réponse vocale de Hermes (synthèse vocale)
- Utiliser le mode vocal de ChatGPT, Claude et Gemini Live sur smartphone
- Transcrire localement un message vocal avec Whisper
-->

---

## La voix, la façon la plus naturelle de parler à une IA

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous tapez encore vos demandes à l'IA ? Parlez-lui, tout simplement. »
- « J'ai dicté 5 tâches à mon agent IA pendant mon trajet en voiture. »
- « Votre IA comprend vos vocaux WhatsApp. Et elle agit. »
Message clé : parler à son agent est plus rapide que taper, et possible partout : en voiture, sur un chantier, en marchant.
-->

Nous parlons environ trois fois plus vite que nous ne tapons sur un téléphone. Et dans beaucoup de situations, taper est tout simplement impossible : au volant, sur un chantier avec des gants, les mains dans la farine, en marchant entre deux rendez-vous.

Les agents IA savent désormais **comprendre la voix** et, pour certains, **répondre à voix haute**. Mais derrière l'expression « parler à son IA », il y a **trois situations bien différentes**.

![Trois colonnes. Message vocal sur WhatsApp ou Telegram : vous enregistrez un vocal, l'agent le transcrit, agit, puis répond par écrit ou en vocal ; exemples Hermes, OpenClaw ; en différé comme un SMS. Mode vocal en direct dans l'application : vous parlez, il répond à voix haute, vous pouvez l'interrompre ; exemples ChatGPT (et ses Dots), Claude, Gemini Live ; en temps réel comme un appel, mais sans véritable appel téléphonique. Agent téléphonique pour une entreprise : un client appelle un vrai numéro, l'IA décroche, répond et peut prendre un rendez-vous ; exemples Vapi, Retell AI, ElevenLabs Agents ; un vrai appel téléphonique.](images/parler-a-son-agent-ia-vocal-telephone/schema-trois-facons-parler-agent.svg){ loading=lazy }
/// caption
Trois usages de la voix à ne pas confondre.
///

## Premier cas : le message vocal sur une messagerie

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « J'envoie un vocal WhatsApp… et c'est mon agent IA qui répond. »
- « Votre agent IA a un numéro Telegram. Et il écoute vos vocaux. »
- « Comme envoyer un vocal à un collègue. Sauf que le collègue, c'est une IA. »
Message clé : on peut envoyer un message vocal à son agent sur WhatsApp ou Telegram, exactement comme à un collègue ; il le comprend, agit, puis répond.
-->

Certains agents vivent **dans vos messageries**. C'est le cas de **Hermes Agent** (open source, à installer soi-même) : une fois relié à votre messagerie, il apparaît comme un contact dans **Telegram**, **WhatsApp**, Discord, Signal ou Slack. Vous lui écrivez… ou vous lui envoyez un **message vocal**, exactement comme à un ami.

C'est un échange **asynchrone** (en différé) : vous envoyez le vocal, vous rangez votre téléphone, et l'agent vous répond quand il a terminé, quelques secondes ou quelques minutes plus tard.

!!! info "Analogie"
    C'est comme laisser un **message vocal à un assistant** : vous n'attendez pas qu'il décroche, vous expliquez ce que vous voulez, et il vous rappelle (ou vous écrit) quand c'est fait.

!!! tip "Outils similaires"
    **OpenClaw**, l'autre grand agent personnel open source, se relie lui aussi aux messageries. Certaines applications grand public (ChatGPT, Claude, Gemini) acceptent aussi la dictée vocale dans leur propre application, mais pas forcément depuis WhatsApp ou Telegram.

## Le trajet d'un message vocal

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Que se passe-t-il quand vous envoyez un vocal à votre agent IA ? 5 étapes. »
- « Transcription, action, synthèse vocale : décryptage en 30 secondes. »
- « Votre voix devient du texte, puis une action. Voici comment. »
Message clé : le vocal est transcrit en texte, l'agent agit avec ses outils, puis il répond par écrit ou à voix haute grâce à la synthèse vocale.
-->

Entre le moment où vous parlez et celui où l'agent répond, il se passe cinq étapes :

1. **Vous parlez** : le vocal part sur la messagerie.
2. **La transcription** : un programme de reconnaissance vocale transforme votre voix en texte. Le plus connu s'appelle **Whisper** (créé par OpenAI, disponible en open source).
3. **L'agent agit** : il lit le texte, comprend la demande et utilise ses outils (agenda, mails, fichiers, navigateur…).
4. **Il prépare sa réponse** : un résumé de ce qu'il a fait, ou une question s'il lui manque une information.
5. **Vous recevez la réponse**, par écrit ou en **vocal** grâce à la **synthèse vocale** (un programme qui lit le texte à voix haute avec une voix naturelle, comme ceux d'OpenAI ou d'ElevenLabs).

![Cinq étapes reliées par des flèches : vous parlez (vocal WhatsApp ou Telegram, « Prépare le devis de M. Durand ») ; transcription (la voix devient du texte, par exemple avec Whisper) ; l'agent agit (comprend la demande et utilise ses outils : agenda, mails, fichiers, devis) ; réponse (résumé de ce qui a été fait ou question) ; vous recevez un texte ou un vocal grâce à la synthèse vocale.](images/parler-a-son-agent-ia-vocal-telephone/schema-parcours-message-vocal.svg){ loading=lazy }
/// caption
De votre voix à l'action.
///

Avec Hermes, la transcription et la synthèse vocale passent par des fournisseurs que vous choisissez (par exemple OpenAI pour la transcription et la voix, ElevenLabs pour des voix plus travaillées), chacun avec sa propre clé API. La transcription peut aussi se faire **sur votre propre machine**, sans envoyer l'audio à un service extérieur : voir [Transcrire de l'audio en texte localement avec Whisper](../../ia/transcrire-audio-texte-local-whisper.md).

## Des exemples de vocaux du quotidien

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 5 vocaux que j'envoie à mon agent IA chaque semaine. »
- « Artisans : dictez vos devis depuis le chantier. »
- « "Ajoute ça à ma liste" : la phrase qui change tout. »
Message clé : le vocal sert à capturer une idée ou déléguer une tâche en quelques secondes, au moment où elle vous vient.
-->

Le vocal est idéal pour **capturer une tâche à l'instant où elle vous vient**, sans attendre d'être devant un ordinateur.

!!! example "Exemples concrets"
    - **En voiture** : *« Rappelle-moi demain à 9 h d'appeler le garage pour le devis des pneus. »*
    - **Au supermarché** : *« Ajoute du café et des piles AA à la liste de courses. »*
    - **Sur un chantier** : *« Prépare le devis de M. Durand : remplacement de deux fenêtres PVC 120 par 140, pose comprise, même tarif que le chantier Lambert. »*
    - **En sortant d'un rendez-vous** : *« Note pour le dossier Martin : il veut une livraison avant le 15 janvier et un paiement en trois fois. Prépare-moi un mail de récapitulatif. »*
    - **En marchant** : *« Qu'est-ce que j'ai cet après-midi ? Décale mon rendez-vous de 16 h à jeudi si c'est possible. »*

L'agent répond par exemple : *« Devis Durand préparé à partir du modèle Lambert : 2 fenêtres PVC 120 × 140, total 1 840 € TTC. Je vous l'ai mis dans le dossier Devis. Je l'envoie au client ? »*

Notez la dernière question : l'agent **prépare**, mais attend votre accord pour **envoyer**. C'est le principe expliqué dans [Les actions proactives des agents IA](actions-proactives-agents-ia.md).

## L'agent peut aussi vous répondre en vocal

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Mon agent IA m'envoie des vocaux. Avec une voix très naturelle. »
- « Écoutez votre briefing du matin au lieu de le lire. »
- « Synthèse vocale : la voix des agents IA expliquée simplement. »
Message clé : grâce à la synthèse vocale, l'agent peut répondre par un message audio, pratique quand on conduit ou qu'on ne peut pas lire.
-->

L'échange peut aller dans les deux sens. Grâce à la **synthèse vocale** (en anglais *text-to-speech*, TTS), l'agent transforme sa réponse écrite en **message audio**. C'est pratique pour :

- **écouter le briefing du matin** en préparant le café ou en conduisant ;
- garder les **mains libres** sur un chantier ou en cuisine ;
- les personnes qui ont du mal à lire sur un petit écran.

Les voix de synthèse actuelles sont très naturelles, au point qu'on peut les confondre avec une vraie personne. D'où l'importance des règles de transparence vues plus bas.

## Deuxième cas : le mode vocal en direct

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous pouvez appeler ChatGPT. Enfin, presque. »
- « Discuter avec une IA comme au téléphone : le mode vocal expliqué. »
- « Vous pouvez même couper la parole à l'IA. Essayez. »
Message clé : le mode vocal des applications permet une vraie conversation orale en temps réel avec l'IA, qu'on peut interrompre comme une personne.
-->

Le **mode vocal** des applications d'IA permet une **conversation orale en temps réel** : vous parlez, l'IA vous répond à voix haute presque instantanément, vous pouvez la **couper** pour préciser votre demande, comme au téléphone.

On le trouve notamment dans :

- **ChatGPT** (OpenAI) : le mode vocal de l'application mobile, web et ordinateur ;
- **Claude** (Anthropic) : le mode vocal de l'application ;
- **Gemini Live** (Google) : la conversation vocale de Gemini sur téléphone ;
- **Google Antigravity** : la plateforme de développement de Google a reçu un **mode vocal** en novembre 2026, pour piloter ses agents de code à la voix ;
- **Vibe (ex-Le Chat)** (Mistral AI) permet aussi de lui parler au lieu de taper (dictée vocale), ce qui n'est pas tout à fait une conversation orale en temps réel.

### Les « appels » avec un Dot de ChatGPT

Avec les **ChatGPT Dots** (les agents proactifs d'OpenAI, présentés dans [Les agents autonomes et proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md)), on peut aussi **discuter de vive voix avec son Dot**, en temps réel, comme si on lui passait un coup de téléphone : on lui parle, il répond à voix haute, on peut lui couper la parole.

!!! warning "Ce n'est pas un véritable appel téléphonique"
    Malgré la ressemblance, aucun numéro n'est composé : la conversation se fait **dans l'application ChatGPT**, pas sur le réseau téléphonique. C'est donc une conversation vocale en temps réel, de la même famille que le mode vocal décrit ci-dessus, et non un appel passé par l'agent à quelqu'un d'autre.

!!! info "Différence avec le message vocal"
    Le mode vocal est **synchrone** : vous restez dans l'application pendant toute la conversation, comme lors d'un appel. Le message vocal est **asynchrone** : vous l'envoyez et vous passez à autre chose. Le premier est idéal pour **réfléchir à voix haute**, s'entraîner à un entretien d'embauche ou pratiquer une langue étrangère ; le second pour **déléguer une tâche** rapidement.

!!! example "Exemples concrets"
    - Répéter un entretien d'embauche : *« Joue le rôle d'un recruteur pour un poste de vendeur et pose-moi des questions. »*
    - Pratiquer l'anglais avant un voyage.
    - Faire le point sur une idée de projet en marchant, puis demander un résumé écrit à la fin.

## Troisième cas : les agents vocaux téléphoniques des entreprises

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le standard téléphonique de votre entreprise pourrait être une IA. »
- « Une IA qui répond au téléphone 24 h sur 24 : bonne ou mauvaise idée ? »
- « Avant d'installer un standardiste IA, lisez ceci. »
Message clé : des plateformes permettent de créer des agents vocaux qui répondent ou appellent au téléphone pour une entreprise, à utiliser avec prudence et transparence.
-->

Ici, il s'agit cette fois de **vrais appels téléphoniques**. Côté entreprises, il existe des plateformes spécialisées pour créer des **agents vocaux téléphoniques** : un numéro de téléphone relié à une IA qui **répond aux appels** (prise de rendez-vous, questions fréquentes, horaires) ou qui **appelle** (rappel de rendez-vous, confirmation de commande).

!!! tip "Outils similaires"
    Parmi les plateformes connues : **Vapi**, **Retell AI**, **ElevenLabs Agents**, ou encore les briques vocales des grands fournisseurs de cloud. Elles demandent un minimum de configuration technique et se paient généralement à la minute.

!!! warning "Prudence"
    Un agent téléphonique parle **au nom de votre entreprise** à de vrais clients. Testez-le longuement, prévoyez toujours un moyen de **joindre un humain**, annoncez clairement que l'interlocuteur est une IA, et vérifiez les règles applicables au démarchage téléphonique et à l'enregistrement des appels.

## Vie privée : ce qu'il faut savoir

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vos vocaux envoyés à une IA : où vont-ils ? »
- « Une IA qui parle à vos clients doit-elle le dire ? Oui. »
- « 3 règles de vie privée avant de parler à votre agent IA. »
Message clé : la voix est une donnée personnelle ; il faut savoir où elle est traitée, prévenir les personnes concernées et préférer les traitements locaux pour les sujets sensibles.
-->

La voix est une **donnée personnelle**, et elle en dit long : votre identité, votre état de santé parfois, ce dont vous parlez, les personnes qui sont autour de vous.

### Savoir où partent vos vocaux

Quand vous envoyez un vocal à un agent, l'audio passe généralement par **plusieurs services** : la messagerie (WhatsApp, Telegram…), le service de transcription, puis le fournisseur du modèle d'IA. Chacun a sa politique de conservation. Lisez les réglages de confidentialité, et pour les sujets sensibles (santé, juridique, données de clients), préférez une **transcription locale** sur votre propre machine.

### Prévenir les personnes concernées

Si votre agent **enregistre ou transcrit une conversation** avec d'autres personnes (une réunion, un appel), elles doivent en être **informées**, et il faut leur **demander leur accord**. Le **RGPD** (le règlement européen sur la protection des données) impose de la transparence sur l'utilisation des données personnelles, et en France, enregistrer les paroles d'une personne à son insu dans un cadre privé est même un **délit**.

De même, un agent qui parle au téléphone avec des clients doit **dire qu'il est une IA** : le règlement européen sur l'IA (*AI Act*) impose d'informer une personne qu'elle échange avec une IA, sauf si c'est évident.

### Ne pas tout dicter à voix haute

Évitez de dicter un **mot de passe**, un code de carte bancaire ou un numéro de sécurité sociale dans un vocal ou en mode vocal, surtout dans un lieu public. Pour les secrets, voir [Gérer les secrets avec un agent IA](secrets-agents-ia-openbao-infisical.md).

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vocal, mode vocal, agent téléphonique : le tableau qui résume tout. »
- « Enregistrez ce récap avant de parler à votre IA. »
- « Les 3 façons de parler à une IA en une image. »
Message clé : message vocal (différé, pour déléguer), mode vocal (temps réel, pour échanger, y compris les « appels » avec un Dot), agent téléphonique d'entreprise (un vrai numéro qui répond aux clients).
-->

| Usage | Qui parle à qui | Quand | Exemples d'outils | Idéal pour |
|---|---|---|---|---|
| **Message vocal** sur messagerie | Vous → l'agent | En différé | Hermes, OpenClaw (Telegram, WhatsApp…) | Déléguer une tâche en 10 secondes |
| **Mode vocal** en direct | Vous ↔ l'IA | En temps réel | ChatGPT (et ses Dots), Claude, Gemini Live, Antigravity | Réfléchir à voix haute, s'entraîner |
| **Agent téléphonique d'entreprise** (vrai appel) | Les clients ↔ l'agent | 24 h sur 24 | Vapi, Retell AI, ElevenLabs Agents | Standard, prise de rendez-vous |

## Glossaire

Message vocal
:   Enregistrement audio envoyé sur une messagerie, écouté et traité plus tard (en différé).

Transcription (reconnaissance vocale)
:   Transformation de la parole en texte écrit. Whisper est un outil de transcription très utilisé.

Synthèse vocale (TTS)
:   Transformation d'un texte en voix, pour que l'agent puisse répondre à l'oral.

Mode vocal
:   Conversation orale en temps réel avec une application d'IA, que l'on peut interrompre comme une personne. Les « appels » avec un Dot de ChatGPT en font partie : ce ne sont pas de vrais appels téléphoniques.

Synchrone / asynchrone
:   Synchrone : les deux interlocuteurs sont présents en même temps (un appel). Asynchrone : chacun répond quand il peut (un SMS, un vocal).

Agent vocal téléphonique
:   Agent IA relié à un numéro de téléphone, qui répond aux appels ou en passe.

Les principaux termes de la formation sont réunis dans [le glossaire complet](glossaire-ia.md).

## Questions de révision

1. Quelle est la différence entre envoyer un message vocal à Hermes sur Telegram et utiliser le mode vocal de ChatGPT ?
2. Quelles sont les deux technologies qui permettent à un agent de comprendre un vocal puis de répondre à voix haute ?
3. Une amie vous dit : « Avec mon Dot, je passe un vrai coup de téléphone à ChatGPT, comme à n'importe quel numéro. » Qu'est-ce qui est inexact dans cette phrase ?
4. Pourquoi peut-il être intéressant de transcrire ses vocaux localement ?
5. Votre agent enregistre une réunion avec deux clients. Que devez-vous faire ?

??? success "Corrigé"
    1. Le **message vocal** est **asynchrone** : vous l'envoyez, l'agent le traite et répond plus tard, idéal pour déléguer une tâche. Le **mode vocal** est une conversation **en temps réel** dans l'application, comme un appel.
    2. La **transcription** (reconnaissance vocale, par exemple Whisper) pour transformer la voix en texte, et la **synthèse vocale** pour transformer la réponse écrite en voix.
    3. Ce n'est **pas un véritable appel téléphonique** : aucun numéro n'est composé. Votre amie discute avec son Dot **de vive voix et en temps réel, dans l'application ChatGPT**, ce qui ressemble à un appel, mais passe par l'application et non par le réseau téléphonique.
    4. Parce que l'audio ne quitte pas votre machine : c'est préférable pour les sujets sensibles (santé, juridique, données de clients), et cela ne dépend d'aucun service extérieur.
    5. **Informer les participants** que la réunion est enregistrée et transcrite, et **obtenir leur accord** avant de commencer, conformément aux exigences de transparence du RGPD (en France, enregistrer quelqu'un à son insu peut même constituer un délit).

## Ressources

- [Documentation de Hermes Agent](https://hermes-agent.nousresearch.com/docs/index) — passerelle de messagerie, messages vocaux et mode vocal
- [Présentation des Dots](https://openai.com/fr-FR/index/introducing-dots/) — OpenAI
- [OpenAI Whisper](https://github.com/openai/whisper) — outil de transcription open source
- [ElevenLabs](https://elevenlabs.io/) — synthèse vocale et agents vocaux
- [CNIL](https://www.cnil.fr/) — Commission nationale de l'informatique et des libertés, règles sur les données personnelles
