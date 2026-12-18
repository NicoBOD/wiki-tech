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
    On peut **envoyer un message vocal** à son agent sur WhatsApp ou Telegram, **discuter à voix haute**, en direct, avec une application d'IA, ou confier le **standard téléphonique** d'une entreprise à un agent vocal. Ces trois usages sont souvent pris l'un pour l'autre. Cette page les distingue, explique ce qui se passe entre votre voix et l'action (transcription, synthèse vocale), donne des exemples concrets et rappelle les règles de vie privée à respecter.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 15 min de lecture |
| Module | Module 5, « Un agent au quotidien », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-17 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Relier Hermes à Telegram (bot BotFather) et lui envoyer un premier message vocal
- Activer la réponse vocale de Hermes (synthèse vocale)
- Utiliser le mode vocal de ChatGPT, Claude et Gemini Live sur smartphone
- Transcrire localement un message vocal avec Whisper
-->

---

## La voix, pour parler à une IA sans clavier

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous tapez encore vos demandes à l'IA ? Parlez-lui, tout simplement. »
- « J'ai dicté 5 tâches à mon agent IA en marchant jusqu'au bureau. »
- « Votre IA comprend vos vocaux WhatsApp. Et elle agit. »
Message clé : parler à son agent est plus rapide que taper, et possible là où le clavier est malcommode : sur un chantier, en cuisine, en marchant.
-->

Dicter va environ trois fois plus vite que taper sur un téléphone : c'est ce qu'a mesuré une étude de l'université Stanford sur des messages courts. Et dans beaucoup de situations, taper est malcommode : sur un chantier avec des gants, les mains dans la farine, en marchant entre deux rendez-vous.

Les agents IA savent **transformer la voix en texte** et, pour certains, **répondre à voix haute**. Mais derrière l'expression « parler à son IA », il y a **trois situations bien différentes**.

[![Trois colonnes. Message vocal sur WhatsApp ou Telegram : vous enregistrez un vocal, l'agent le transcrit, agit, puis répond par écrit ou en vocal ; exemples Hermes, OpenClaw ; en différé, comme un SMS. Mode vocal en direct dans l'application : vous parlez, il répond à voix haute, vous pouvez l'interrompre ; exemples ChatGPT (et ses Dots), Claude, Gemini Live ; en direct, dans l'application. Agent téléphonique pour une entreprise : un client appelle un numéro de téléphone, l'IA décroche, répond et peut prendre un rendez-vous ; exemples Vapi, Retell AI, ElevenLabs ; un appel téléphonique.](images/parler-a-son-agent-ia-vocal-telephone/schema-trois-facons-parler-agent.svg){ loading=lazy }](images/parler-a-son-agent-ia-vocal-telephone/schema-trois-facons-parler-agent.svg "Ouvrir le schéma en grand")
/// caption
Trois usages de la voix à ne pas confondre.
///

## Premier cas : le message vocal sur une messagerie

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « J'envoie un vocal WhatsApp… et c'est mon agent IA qui répond. »
- « Votre agent IA a un numéro Telegram. Et il écoute vos vocaux. »
- « Comme envoyer un vocal à un collègue. Sauf que le collègue, c'est une IA. »
Message clé : on peut envoyer un message vocal à son agent sur WhatsApp ou Telegram, comme à un collègue ; il le transcrit, agit, puis répond.
-->

Certains agents sont joignables **dans vos messageries**. C'est le cas de **Hermes Agent**, un logiciel open source (au code public) à installer soi-même, présenté dans [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md) : une fois relié à votre messagerie, il apparaît comme un contact dans **Telegram**, **WhatsApp**, Discord, Signal ou Slack. Vous lui écrivez, ou vous lui envoyez un **message vocal**, comme à un ami.

C'est un échange **en différé** : vous envoyez le vocal, vous rangez votre téléphone, et l'agent vous répond quand il a terminé, quelques secondes ou quelques minutes plus tard.

!!! info "Analogie"
    C'est comme laisser un **message à un assistant** : vous n'attendez pas qu'il décroche, vous expliquez ce que vous voulez, et il vous écrit quand c'est fait.

!!! tip "Logiciels similaires"
    **OpenClaw**, l'autre agent personnel open source, se relie lui aussi aux messageries. Les applications grand public (ChatGPT, Claude, Gemini) acceptent la dictée vocale dans leur propre application, mais pas forcément depuis WhatsApp ou Telegram.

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
2. **La transcription** : un programme de reconnaissance vocale transforme votre voix en texte. Le plus connu s'appelle **Whisper** (créé par OpenAI, et que chacun peut installer sur sa propre machine).
3. **L'agent agit** : il lit le texte, puis agit avec ses outils, c'est-à-dire les actions dont il dispose (lire l'agenda, lire les mails, écrire un fichier, piloter un navigateur…).
4. **Il prépare sa réponse** : un résumé de ce qu'il a fait, ou une question s'il lui manque une information.
5. **Vous recevez la réponse**, par écrit ou en **vocal** grâce à la **synthèse vocale** : un programme qui lit le texte à voix haute.

[![Cinq étapes reliées par des flèches : vous parlez (vocal WhatsApp ou Telegram, « Prépare le devis de M. Durand ») ; transcription (la voix devient du texte, par exemple avec Whisper) ; l'agent agit (il lit la demande et utilise ses outils : agenda, mails, fichiers, devis) ; réponse (résumé de ce qui a été fait, ou question) ; vous recevez un texte ou un vocal grâce à la synthèse vocale. En bas : vous n'avez pas besoin d'attendre, vous envoyez le vocal et vous passez à autre chose.](images/parler-a-son-agent-ia-vocal-telephone/schema-parcours-message-vocal.svg){ loading=lazy }](images/parler-a-son-agent-ia-vocal-telephone/schema-parcours-message-vocal.svg "Ouvrir le schéma en grand")
/// caption
De votre voix à l'action.
///

Avec Hermes, vous choisissez qui fait la transcription et la synthèse vocale : un programme installé sur votre propre machine, ou un service en ligne comme ceux d'OpenAI ou d'ElevenLabs. Un service en ligne demande une **clé API** : un code secret qui identifie votre compte chez ce fournisseur et sert à vous facturer. Quand la transcription se fait sur votre machine, l'audio n'est envoyé à aucun service de transcription extérieur : voir [Transcrire de l'audio en texte localement avec Whisper](../../ia/transcrire-audio-texte-local-whisper.md).

!!! warning "Une transcription peut mal entendre"
    Un nom propre, une date ou un chiffre peuvent être mal transcrits : « le 13 » devient « le 16 », « Durand » devient « Duran ». Relisez ce que l'agent a compris avant de valider une action.

## Des exemples de vocaux du quotidien

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 5 vocaux que j'envoie à mon agent IA chaque semaine. »
- « Artisans : dictez vos devis depuis le chantier. »
- « "Ajoute ça à ma liste" : la phrase qui change tout. »
Message clé : le vocal sert à capturer une idée ou confier une tâche en quelques secondes, au moment où elle vous vient.
-->

Le vocal est bien adapté pour **capturer une tâche à l'instant où elle vous vient**, sans attendre d'être devant un ordinateur.

!!! example "Exemples concrets"
    - **En fermant l'atelier** : *« Rappelle-moi demain à 9 h d'appeler le garage pour le devis des pneus. »*
    - **Au supermarché** : *« Ajoute du café et des piles AA à la liste de courses. »*
    - **Sur un chantier** : *« Prépare le devis de M. Durand : remplacement de deux fenêtres PVC 120 par 140, pose comprise, même tarif que le chantier Lambert. »*
    - **En sortant d'un rendez-vous** : *« Note pour le dossier Martin : il veut une livraison avant le 15 janvier et un paiement en trois fois. Prépare-moi un mail de récapitulatif. »*
    - **En marchant** : *« Qu'est-ce que j'ai cet après-midi ? Décale mon rendez-vous de 16 h à jeudi si c'est possible. »*

L'agent répond par exemple : *« Devis Durand préparé à partir du modèle Lambert : 2 fenêtres PVC 120 × 140, total 1 840 € TTC. Je vous l'ai mis dans le dossier Devis. Je l'envoie au client ? »*

Notez la dernière question : l'agent **prépare**, mais attend votre accord pour **envoyer**. C'est le cran « il prépare, vous validez » de l'échelle d'autonomie, rappelée dans [Les actions proactives des agents IA](actions-proactives-agents-ia.md). Avant de répondre oui, ouvrez le devis : une dimension mal entendue ou un total faux partirait chez le client.

## L'agent peut aussi vous répondre en vocal

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Mon agent IA m'envoie des vocaux. Avec une voix très naturelle. »
- « Écoutez votre briefing du matin au lieu de le lire. »
- « Synthèse vocale : la voix des agents IA expliquée simplement. »
Message clé : grâce à la synthèse vocale, l'agent peut répondre par un message audio, pratique quand on a les mains prises ou qu'on ne peut pas lire.
-->

L'échange peut aller dans les deux sens. Grâce à la **synthèse vocale**, l'agent transforme sa réponse écrite en **message audio**. C'est pratique pour :

- **écouter le briefing du matin** en préparant le café ;
- garder les **mains libres** sur un chantier ou en cuisine ;
- les personnes qui ont du mal à lire sur un petit écran.

Les voix de synthèse actuelles sont très naturelles, au point qu'on peut les confondre avec une vraie personne. D'où les règles de transparence vues plus bas.

!!! warning "Une voix peut être imitée"
    Les mêmes techniques permettent d'imiter la voix d'une personne précise à partir d'un court enregistrement, et des escrocs s'en servent. Si un « proche » vous appelle en urgence pour réclamer de l'argent ou un code, raccrochez et rappelez-le vous-même à son numéro habituel.

## Deuxième cas : le mode vocal en direct

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Discuter avec une IA à voix haute : le mode vocal expliqué. »
- « Vous pouvez même couper la parole à l'IA. Essayez. »
- « Message vocal ou mode vocal ? La différence en un tableau. »
Message clé : le mode vocal des applications permet une conversation orale en direct avec l'IA, qu'on peut interrompre ; le message vocal, lui, sert à confier une tâche en différé.
-->

Le **mode vocal** des applications d'IA permet une **conversation orale en direct** : vous parlez, l'IA vous répond à voix haute presque aussitôt, et vous pouvez la **couper** pour préciser votre demande.

On le trouve notamment dans :

- **ChatGPT** (OpenAI) : le mode vocal de l'application, sur téléphone, sur le web et sur ordinateur ;
- **Claude** (Anthropic) : le mode vocal de l'application ;
- **Gemini Live** (Google) : la conversation vocale de Gemini sur téléphone ;
- **Google Antigravity** : son mode vocal sert à piloter ses agents à la voix ;
- **Vibe (ex-Le Chat)** (Mistral AI) : d'après sa documentation, son mode vocal sert d'abord à dicter. Vous parlez, votre demande est transcrite en texte puis envoyée : c'est plus proche d'un message dicté que d'une conversation orale en direct.

Avec un **Dot de ChatGPT** (voir [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md)), le bouton d'appel de la conversation ouvre ce même mode vocal : l'échange se passe en direct dans l'application, et non par le réseau téléphonique.

Message vocal et mode vocal ne servent pas au même usage :

| | Message vocal | Mode vocal en direct |
|---|---|---|
| **Où** | Dans une messagerie (Telegram, WhatsApp…) | Dans l'application de l'IA |
| **Quand il répond** | En différé : quelques secondes ou quelques minutes plus tard | En direct : presque aussitôt, à voix haute |
| **Pendant ce temps** | Vous passez à autre chose | Vous restez dans la conversation |
| **Bien adapté pour** | Confier une tâche en quelques secondes | Réfléchir à voix haute, s'entraîner, pratiquer une langue |

**En pratique.** Vous avez une tâche à confier : envoyez un message vocal. Vous voulez échanger, être relancé ou corrigé : ouvrez le mode vocal.

!!! example "Exemples concrets"
    - Répéter un entretien d'embauche : *« Joue le rôle d'un recruteur pour un poste de vendeur et pose-moi des questions. »*
    - Pratiquer l'anglais avant un voyage.
    - Faire le point sur une idée de projet en marchant, puis demander un résumé écrit à la fin.

## Troisième cas : les agents vocaux téléphoniques des entreprises

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le standard téléphonique de votre entreprise pourrait être une IA. »
- « Une IA qui répond au téléphone jour et nuit : bonne ou mauvaise idée ? »
- « Avant d'installer un standardiste IA, lisez ceci. »
Message clé : des plateformes permettent de créer des agents vocaux qui répondent ou appellent au téléphone pour une entreprise, à utiliser avec prudence et transparence.
-->

Ici, il s'agit d'**appels téléphoniques**, avec un numéro. Des plateformes spécialisées permettent à une entreprise de créer un **agent vocal téléphonique** : un numéro de téléphone relié à une IA qui **répond aux appels** (prise de rendez-vous, questions fréquentes, horaires) ou qui **appelle** (rappel de rendez-vous, confirmation de commande).

!!! tip "Logiciels similaires"
    Parmi les plateformes connues : **Vapi**, **Retell AI**, la plateforme d'agents d'**ElevenLabs**, ou encore les services vocaux des grands fournisseurs de cloud (les entreprises qui louent leurs ordinateurs par Internet). Elles demandent un minimum de configuration technique et se paient en général à l'usage, à la minute d'appel.

!!! warning "Prudence"
    Un agent téléphonique parle **au nom de votre entreprise** à de vrais clients. Testez-le longuement, prévoyez un moyen de **joindre un humain**, annoncez clairement que l'interlocuteur est une IA, et vérifiez les règles applicables au démarchage téléphonique et à l'enregistrement des appels.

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

Quand vous envoyez un vocal à un agent, l'audio passe en général par **plusieurs services** : la messagerie (WhatsApp, Telegram…), le service de transcription, puis le fournisseur du modèle d'IA. Chacun a ses règles de conservation. Lisez les réglages de confidentialité. Pour les sujets sensibles (santé, juridique, données de clients), préférez une **transcription sur votre propre machine**.

### Prévenir les personnes concernées

Si votre agent **enregistre ou transcrit une conversation** avec d'autres personnes (une réunion, un appel), prévenez-les avant de commencer et recueillez leur accord. Le **RGPD**, le règlement européen sur la protection des données, demande d'informer les personnes de l'usage qui est fait de leurs données. En France, enregistrer sans son accord les paroles qu'une personne prononce à titre privé ou confidentiel est un délit d'atteinte à la vie privée (article 226-1 du Code pénal). En cas de doute sur votre situation, le site de la CNIL (l'autorité française de protection des données) détaille les règles.

De même, un agent qui parle au téléphone avec des clients doit **dire qu'il est une IA** : le règlement européen sur l'IA demande qu'une personne soit informée qu'elle échange avec une IA, sauf si c'est évident.

### Ne pas tout dicter à voix haute

Ne dictez pas un **mot de passe**, un code de carte bancaire ou un numéro de sécurité sociale dans un vocal ou en mode vocal, encore moins dans un lieu public. Pour les secrets, voir [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vocal, mode vocal, agent téléphonique : le tableau qui résume tout. »
- « Enregistrez ce récap avant de parler à votre IA. »
- « Les 3 façons de parler à une IA en une image. »
Message clé : message vocal (différé, pour confier une tâche), mode vocal (en direct, pour échanger), agent téléphonique d'entreprise (un numéro de téléphone qui répond aux clients).
-->

| Usage | Qui parle à qui | Quand | Exemples | Bien adapté pour |
|---|---|---|---|---|
| **Message vocal** sur messagerie | Vous → l'agent | En différé | Hermes, OpenClaw (Telegram, WhatsApp…) | Confier une tâche en quelques secondes |
| **Mode vocal** en direct | Vous ↔ l'IA | En direct | ChatGPT (et ses Dots), Claude, Gemini Live, Antigravity | Réfléchir à voix haute, s'entraîner |
| **Agent téléphonique d'entreprise** | Les clients ↔ l'agent | À toute heure | Vapi, Retell AI, ElevenLabs | Standard, prise de rendez-vous |

| À retenir | En une ligne |
|---|---|
| Transcription | La voix devient du texte ; elle peut mal entendre un nom ou un chiffre |
| Synthèse vocale | Le texte devient une voix ; une voix peut aussi être imitée |
| Avant de valider | Relire ce que l'agent a compris, ouvrir ce qu'il a préparé |
| Vie privée | Savoir où part l'audio, prévenir les personnes enregistrées, ne pas dicter de secret |

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Quelle est la différence entre envoyer un message vocal à un agent sur une messagerie et utiliser le mode vocal d'une application d'IA ?
2. Quelles sont les deux étapes techniques qui permettent à un agent de traiter un vocal, puis de répondre à voix haute ?
3. Vous êtes sur un chantier, les mains prises, et vous pensez à un devis à préparer pour un client. Quel usage de la voix choisissez-vous ? L'agent vous répond : « Devis prêt, je l'envoie ? » Que faites-vous ?
4. Pourquoi peut-il être intéressant de transcrire ses vocaux sur sa propre machine ?
5. Votre agent va enregistrer et transcrire une réunion avec deux clients. Que devez-vous faire avant de commencer ?
6. Vous dictez : « Décale le rendez-vous de mardi à jeudi, 16 h. » L'agent répond : « C'est fait. » Que faites-vous avant de le croire ?

??? success "Corrigé"
    1. Le **message vocal** fonctionne **en différé** : vous l'envoyez dans une messagerie, l'agent le traite et répond plus tard. Il est bien adapté pour confier une tâche. Le **mode vocal** est une conversation **en direct** dans l'application de l'IA : elle répond aussitôt à voix haute et vous pouvez l'interrompre.
    2. La **transcription** (reconnaissance vocale), qui transforme la voix en texte, et la **synthèse vocale**, qui transforme la réponse écrite en voix. Entre les deux, l'agent travaille sur du texte, comme d'habitude.
    3. Le **message vocal** : vous dictez la demande en quelques secondes et vous reprenez votre travail. Avant de répondre oui, vous **ouvrez le devis** : la transcription a pu mal entendre une dimension ou un nom, et l'agent a pu se tromper dans le total. Une fois le devis envoyé, il est trop tard pour le corriger.
    4. Parce que l'audio n'est envoyé à aucun service de transcription extérieur : c'est préférable pour les sujets sensibles (santé, juridique, données de clients), et cela ne dépend d'aucun fournisseur.
    5. **Prévenir les participants** que la réunion sera enregistrée et transcrite, leur dire à quoi cela servira, et **recueillir leur accord**. Le RGPD demande cette information, et en France enregistrer sans leur accord des paroles prononcées à titre privé ou confidentiel est un délit.
    6. Vous **ouvrez votre agenda** et vous regardez le résultat : est-ce le bon rendez-vous, le bon jour, la bonne heure ? La transcription a pu entendre autre chose, et « c'est fait » ne prouve rien. Si le rendez-vous concerne d'autres personnes, vérifiez aussi ce qui leur a été envoyé.

## Ressources

- [Hermes Agent — documentation](https://hermesagent.com/docs) — Passerelle de messagerie, messages vocaux et réponse vocale
- [Premiers pas avec votre dot — aide d'OpenAI](https://help.openai.com/fr-fr/articles/20001530) — Dont la conversation vocale avec un Dot dans l'application
- [OpenAI Whisper](https://github.com/openai/whisper) — Programme de transcription open source
- [ElevenLabs](https://elevenlabs.io/) — Synthèse vocale et agents vocaux
- [Comparing Speech and Keyboard Text Entry for Short Messages](https://arxiv.org/abs/1608.07323) — L'étude de l'université Stanford sur la vitesse de la dictée (en anglais)
- [Article 226-1 du Code pénal — Légifrance](https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000049312755) — Le texte sur l'enregistrement de paroles privées sans accord
- [CNIL](https://www.cnil.fr/) — Commission nationale de l'informatique et des libertés, règles sur les données personnelles

Partie précédente : [Les actions proactives des agents IA](actions-proactives-agents-ia.md) · Partie suivante : [Sécurité et limites des agents IA](securite-limites-agents-ia.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
