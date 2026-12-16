---
title: "Les actions proactives des agents IA : briefing du matin, brouillons de mails, relances et surveillance"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - agent-proactif
  - productivite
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

# Les actions proactives des agents IA

!!! abstract "Résumé"
    Un agent IA **proactif** n'attend pas vos questions : il prépare votre journée, rédige des brouillons de réponse, relance les factures en retard, prépare vos réunions, surveille ce qui doit l'être et vous alerte quand il le faut. Cet article passe en revue ces actions une par une, avec des exemples concrets, puis explique **comment on les programme** (tâches planifiées, déclencheurs, connexions aux outils) et **jusqu'où laisser l'agent agir seul**. À la fin, vous saurez imaginer les tâches que vous pourriez confier à un agent comme Hermes, ChatGPT Dots ou Claude Duet, et les garde-fous à poser.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 30 min de lecture |
| Module | Un agent au quotidien, du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Programmer un briefing du matin avec Hermes (planificateur intégré) envoyé sur Telegram
- Créer un Dot dans ChatGPT qui résume l'agenda et la boîte mail chaque matin de semaine
- Programmer une surveillance de site web avec alerte sur Telegram
- Écrire une tâche planifiée « récap du vendredi » et choisir son niveau d'autonomie
-->

---

## L'agent qui travaille avant que vous lui demandiez

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Et si votre IA vous écrivait AVANT que vous ouvriez votre boîte mail ? »
- « ChatGPT attend vos questions. Cet agent, lui, n'attend rien. »
- « 7 h du matin : votre résumé de la journée est déjà prêt. Voici comment. »
Message clé : un agent proactif prend l'initiative de vous informer et de préparer le travail, sans attendre que vous lui posiez une question.
-->

Avec un **chatbot** comme ChatGPT, Claude ou Gemini dans leur usage classique, c'est toujours vous qui commencez : vous ouvrez l'application, vous posez une question, il répond. Si vous ne lui écrivez pas, il ne se passe rien.

Un **agent proactif** fonctionne à l'inverse : il a une liste de choses à surveiller et à préparer, et il **se manifeste de lui-même** au bon moment. Il vous envoie un message sur votre téléphone, il dépose un brouillon dans votre boîte mail, il vous prévient qu'une facture n'est pas payée.

!!! info "Analogie"
    Un chatbot ressemble à un **conseiller au guichet** : il est compétent, mais il faut se déplacer et lui poser la question. Un agent proactif ressemble à un **bon assistant de direction** : le matin, il a déjà lu le courrier, préparé les dossiers et noté ce qui demande votre attention.

Les grandes familles d'agents proactifs sont présentées dans l'article [Les agents IA autonomes et proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md). Ici, on se concentre sur **ce qu'ils font concrètement** de vos journées.

![Frise d'une journée : à 7 h briefing du matin (agenda, mails importants, tâches du jour, météo et trajets) ; à 9 h brouillons de réponse aux mails jamais envoyés sans accord ; à 11 h relance rédigée pour une facture impayée depuis 30 jours ; à 14 h préparation de la réunion (dossier, ordre du jour, participants) ; à 18 h récapitulatif du soir ; la nuit, surveillance d'un site ou d'un serveur avec alerte sur le téléphone. En bas : il propose, vous disposez.](images/actions-proactives-agents-ia/schema-journee-agent-proactif.svg){ loading=lazy }
/// caption
Une journée type avec un agent proactif.
///

## Le briefing du matin

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Mon agent IA m'envoie ce message tous les matins à 7 h. »
- « Arrêtez d'ouvrir 5 applis le matin. Un seul message suffit. »
- « Le résumé de journée que tout le monde devrait recevoir. »
Message clé : chaque matin, l'agent regroupe agenda, mails importants, tâches et infos pratiques en un seul message court.
-->

C'est l'action proactive la plus répandue, et souvent la première que l'on met en place. Chaque matin, à l'heure que vous avez choisie, l'agent vous envoie **un seul message** qui résume ce qui compte pour la journée.

Un briefing typique contient :

- **l'agenda du jour** : rendez-vous, réunions, horaires, lieux ;
- **les mails importants** reçus depuis la veille, résumés en une ligne, en ignorant les publicités et les newsletters ;
- **les tâches du jour** et celles qui sont en retard ;
- **les informations pratiques** : météo, temps de trajet vers le premier rendez-vous, grève annoncée, travaux ;
- **les décisions qui vous attendent** : un devis à valider, une question d'un client restée sans réponse.

!!! example "Exemple concret"
    *« Bonjour ! Aujourd'hui : 3 rendez-vous (9 h 30 chez Mme Lefèvre, 14 h appel fournisseur, 17 h dentiste). 2 mails importants : le cabinet comptable demande les relevés de novembre ; un client demande un devis pour vendredi. Pluie à partir de 16 h, prévoyez 25 minutes pour aller chez Mme Lefèvre. Une décision à prendre : valider la commande de matériel (brouillon prêt). »*

Le message arrive là où vous le lirez vraiment : une messagerie (Telegram, WhatsApp, Slack…), une notification de l'application, ou un mail.

!!! tip "Bon à savoir"
    OpenAI donne lui-même cet exemple pour ses **ChatGPT Dots** : demander à un Dot de parcourir l'agenda chaque matin et d'annoncer ce qui arrive. Avec **Hermes**, l'agent open source que l'on installe soi-même, on programme ce briefing grâce à son planificateur intégré, et il l'envoie sur la messagerie de votre choix.

## Proposer les actions à faire en début de journée

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre agent IA peut vous dire par quoi commencer ce matin. »
- « Trop de choses à faire ? Laissez l'IA proposer les 3 priorités. »
- « Il ne fait pas que résumer : il vous propose un plan. »
Message clé : au-delà du résumé, l'agent propose une liste d'actions classées, que vous acceptez, modifiez ou refusez d'un mot.
-->

Un bon briefing ne se contente pas de lister : il **propose**. À partir de vos mails, de votre agenda et de votre liste de tâches, l'agent suggère un ordre de priorité et des actions précises.

!!! example "Exemple concret"
    *« Je vous propose pour ce matin :*
    *1. Répondre au client qui attend un devis (brouillon prêt, 2 minutes).*
    *2. Envoyer les relevés au comptable (je peux les retrouver dans votre Drive).*
    *3. Valider la commande de matériel (brouillon prêt, à relire).*
    *Répondez « 1 », « 2 », « 3 » ou « tout » pour que je m'en occupe. »*

Vous gardez la décision : il suffit de répondre en un mot. C'est le principe central de cet article, détaillé plus bas : **il propose, vous disposez**.

## Rédiger des brouillons de réponse aux mails

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « J'ouvre ma boîte mail : les réponses sont déjà écrites. »
- « Votre IA peut préparer vos mails… mais elle ne doit JAMAIS les envoyer seule. Voici pourquoi. »
- « Le brouillon, c'est le meilleur ami de l'agent IA. »
Message clé : l'agent prépare des brouillons de réponse dans votre boîte mail, et c'est vous qui relisez et cliquez sur « Envoyer ».
-->

L'agent lit les nouveaux mails, repère ceux qui demandent une réponse et **prépare un brouillon** directement dans votre messagerie (Gmail, Outlook…). Quand vous ouvrez votre boîte, la réponse est déjà rédigée : vous la relisez, vous l'ajustez si besoin, et vous l'envoyez.

Exemples de brouillons utiles :

- accuser réception d'une demande et annoncer un délai ;
- proposer trois créneaux de rendez-vous en tenant compte de votre agenda ;
- répondre à une question fréquente (horaires, tarifs, adresse) ;
- refuser poliment une sollicitation commerciale.

!!! warning "Attention"
    Le brouillon est le bon réglage par défaut. Un mail envoyé ne se rattrape pas : une erreur, un ton mal choisi ou une information inventée (une **hallucination**) partirait directement chez votre interlocuteur. Les agents sérieux sont d'ailleurs conçus pour **demander confirmation** avant un message sensible. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## Relancer les factures impayées

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Combien de factures oubliez-vous de relancer ? Votre agent, lui, n'oublie pas. »
- « Relancer un client, c'est pénible. Faites-le préparer par l'IA. »
- « Indépendants : cette tâche, déléguez-la à un agent. »
Message clé : l'agent repère les factures arrivées à échéance et prépare des relances polies et graduées, à valider.
-->

Relancer un client qui n'a pas payé est une tâche simple mais désagréable, donc souvent repoussée. Un agent connecté à votre outil de facturation ou à un simple tableau peut :

1. repérer chaque jour les factures **arrivées à échéance** et non réglées ;
2. préparer une **relance adaptée** : courtoise à J+7, plus ferme à J+30 ;
3. vous la **présenter pour validation**, puis l'envoyer quand vous dites oui ;
4. noter la date de chaque relance pour ne pas relancer le même client trop souvent.

!!! example "Exemple concret"
    Un artisan reçoit chaque lundi : *« 2 factures en retard : Dupont (450 €, 12 jours) et SCI Les Tilleuls (1 200 €, 35 jours). Brouillons de relance prêts. Je les envoie ? »*

!!! tip "Outils similaires"
    Beaucoup de logiciels de facturation (Pennylane, Axonaut, Sellsy, QuickBooks…) proposent déjà des relances automatiques. L'intérêt d'un agent est de **relier plusieurs sources** (mails, tableau, banque) et d'adapter le ton au client. Pour des automatisations plus classiques, voir aussi [Les bases de n8n](../../automatisation/bases-n8n.md).

## Préparer une réunion

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous arrivez en réunion sans avoir rien préparé ? Plus jamais. »
- « 30 minutes avant chaque rendez-vous, mon agent m'envoie une fiche. »
- « Qui sont les participants ? Que s'est-il dit la dernière fois ? L'IA a la réponse. »
Message clé : avant chaque réunion, l'agent rassemble les échanges, documents et informations utiles dans une fiche courte.
-->

L'agent voit dans votre agenda qu'une réunion approche. Un peu avant, il prépare une **fiche de réunion** :

- **qui sont les participants** : leur rôle, la dernière fois que vous avez échangé avec eux ;
- **l'historique** : les derniers mails sur le sujet, les décisions prises la fois précédente ;
- **les documents utiles** : le devis, le contrat, la présentation, retrouvés dans votre Drive ou votre OneDrive ;
- **un projet d'ordre du jour** et les questions à poser.

Après la réunion, il peut aussi proposer un **compte rendu** à partir de vos notes, et un brouillon de mail de suivi.

## Faire de la veille

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre agent IA peut surveiller vos concurrents pendant que vous dormez. »
- « Une offre d'emploi parfaite vient de sortir ? Vous le saurez en premier. »
- « La veille, c'est chronophage. Sauf si un agent la fait pour vous. »
Message clé : l'agent surveille régulièrement des sources choisies (concurrents, actualités, annonces) et ne vous remonte que ce qui compte.
-->

La **veille**, c'est surveiller régulièrement des sources pour ne rien rater d'important. C'est long à faire soi-même, et parfait pour un agent. Quelques exemples :

- **concurrents** : nouveaux tarifs, nouvelle offre, avis clients récents ;
- **actualités** de votre métier : nouvelle réglementation, salon professionnel, aide publique ;
- **offres d'emploi** ou **appels d'offres** correspondant à vos critères ;
- **petites annonces** : un modèle précis de vélo, un local commercial dans votre quartier ;
- **prix** d'un produit que vous voulez acheter.

L'agent consulte ces sources à intervalles réguliers (souvent grâce à un **navigateur piloté**, voir [Les agents IA et le navigateur web](agents-ia-navigateur-web.md)) et vous envoie **uniquement les nouveautés pertinentes**, pas cinquante liens par jour.

## Surveiller un site ou un serveur et alerter

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre site est tombé à 3 h du matin. Votre agent vous a prévenu à 3 h 01. »
- « Un agent IA de garde 24 h sur 24, sans heures sup. »
- « Il ne se contente pas d'alerter : il explique ce qui se passe. »
Message clé : l'agent vérifie régulièrement qu'un site ou un serveur fonctionne et vous alerte, avec une explication, s'il y a un problème.
-->

Si vous avez un site web, une boutique en ligne ou un petit serveur, un agent peut vérifier régulièrement que tout fonctionne : le site répond-il ? Le disque est-il presque plein ? Le certificat de sécurité expire-t-il bientôt ? Une sauvegarde a-t-elle échoué cette nuit ?

En cas de problème, il vous **alerte sur votre téléphone**. Contrairement à un outil de surveillance classique, il peut aussi **expliquer** ce qu'il observe en langage simple et **proposer une solution** : *« Le disque du serveur est plein à 95 % à cause des journaux. Je peux supprimer les journaux de plus de 30 jours, voulez-vous ? »*

!!! tip "Outils similaires"
    Pour une surveillance purement technique, des outils dédiés comme Uptime Kuma, Prometheus et Grafana restent les références (voir [Surveillance centralisée avec Prometheus et Grafana](../../cloud/mettre-en-place-surveillance-centralisee-prometheus-grafana-cloud-hybride.md)). L'agent vient **en plus**, pour interpréter les alertes et proposer des actions.

## Les rappels administratifs

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Contrôle technique, impôts, assurance : votre agent s'en souvient pour vous. »
- « La pénalité de retard que vous auriez pu éviter. »
- « Votre IA comme pense-bête intelligent. »
Message clé : l'agent repère les échéances dans vos mails et documents et vous les rappelle à temps, avec ce qu'il faut préparer.
-->

Déclaration d'impôts, renouvellement d'assurance, contrôle technique, fin d'une période d'essai, échéance de TVA, résiliation d'abonnement avant reconduction… Un agent qui a accès à vos mails et à vos documents peut **repérer ces échéances** et vous les rappeler **suffisamment tôt**, avec la liste de ce qu'il faut préparer.

!!! example "Exemple concret"
    *« Votre abonnement à la salle de sport se renouvelle automatiquement le 3 janvier. Pour le résilier, il faut envoyer un courrier avant le 20 décembre. Je prépare la lettre ? »*

## Le récap du soir et de la semaine

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Fermez votre ordinateur l'esprit tranquille : votre agent fait le bilan. »
- « Vendredi 17 h : le résumé de votre semaine arrive tout seul. »
- « Ce qui est fait, ce qui reste, ce qui vous attend. En 5 lignes. »
Message clé : en fin de journée ou de semaine, l'agent résume ce qui a été fait, ce qui reste à faire et ce qui attend votre décision.
-->

En miroir du briefing du matin, l'agent peut envoyer un **récapitulatif** :

- **le soir** : ce qui a été fait aujourd'hui, ce qui reste en suspens, ce qui attend votre décision demain ;
- **le vendredi** : le bilan de la semaine, les dossiers qui avancent, ceux qui sont bloqués, les priorités de la semaine suivante.

C'est aussi l'occasion pour l'agent de **rendre des comptes** : la liste de ce qu'il a fait seul (classer des mails, préparer des brouillons) vous permet de vérifier qu'il reste dans son rôle.

## Comment on programme un agent proactif

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un agent proactif, ce n'est pas magique : c'est un réveil et une liste de consignes. »
- « 3 ingrédients pour qu'une IA travaille toute seule. »
- « Vous savez régler un réveil ? Alors vous savez programmer un agent. »
Message clé : un agent proactif repose sur trois ingrédients : un moment de déclenchement, des consignes, et l'accès aux bons outils.
-->

Derrière l'effet « magique », un agent proactif repose sur **trois ingrédients** simples.

### Un moment de déclenchement

L'agent doit savoir **quand** se réveiller. Il existe deux grands types de déclencheurs :

- **l'heure** : *« tous les jours de semaine à 7 h »*, *« chaque vendredi à 17 h »*, *« toutes les 15 minutes »*. On parle de **tâche planifiée**. Dans le monde informatique, l'outil historique qui fait cela s'appelle **cron** (voir [Planifier des tâches récurrentes avec cron](../../automatisation/planifier-taches-recurrentes-linux-cron-crontab.md)) ;
- **un événement** : *« quand un nouveau mail arrive »*, *« quand une facture passe en retard »*, *« quand le site ne répond plus »*. L'événement est souvent signalé par un **webhook**, une sorte de sonnette qu'un service actionne pour prévenir un autre service.

!!! info "Analogie"
    La tâche planifiée, c'est le **réveil** qui sonne tous les matins à la même heure. Le webhook, c'est la **sonnette** de la porte d'entrée : elle sonne quand quelqu'un arrive, à n'importe quel moment.

### Des consignes claires

Au moment du réveil, l'agent reçoit une **consigne** écrite en français, comme un message que vous lui enverriez : *« Lis mes mails non lus depuis hier, ignore les newsletters, résume les importants en une ligne chacun, ajoute mon agenda du jour et la météo à Lyon, puis envoie-moi le tout sur Telegram. »* Plus la consigne est précise, meilleur est le résultat. Ces consignes peuvent être rangées dans des **skills** réutilisables (voir [Les skills des agents IA](skills-agents-ia.md)).

### L'accès aux bons outils

Pour lire vos mails ou votre agenda, l'agent doit y être **connecté** : connecteurs, serveurs MCP, connexions OAuth (« Se connecter avec Google »), clés API… Tout cela est expliqué dans [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md). Sans connexion, pas de proactivité : l'agent ne peut pas deviner ce qu'il y a dans votre boîte mail.

## Hermes : un planificateur dans votre propre agent

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Cet agent IA gratuit et open source vous écrit sur Telegram tous les matins. »
- « Hermes : l'agent proactif que vous hébergez vous-même. »
- « Pas besoin d'abonnement pour avoir un agent qui travaille la nuit. »
Message clé : Hermes, agent open source auto-hébergé, intègre un planificateur qui lance des tâches à heure fixe et envoie le résultat sur votre messagerie.
-->

**Hermes Agent**, publié en open source par Nous Research (licence MIT), s'installe sur **votre ordinateur ou votre propre serveur** (un VPS par exemple). Il comprend une **passerelle de messagerie** qui le relie à Telegram, WhatsApp, Discord, Slack, Signal, l'e-mail ou les SMS, et un **planificateur intégré**.

Concrètement, vous pouvez lui demander en langage naturel : *« Tous les matins de semaine à 7 h, envoie-moi sur Telegram un résumé de mon agenda et de mes mails importants »*. Il crée la tâche planifiée et, chaque matin, l'exécute et vous envoie le résultat. Sa documentation cite justement les **briefings du matin**, les **rapports quotidiens**, les **sauvegardes nocturnes** et les **audits hebdomadaires**.

Comme vous l'hébergez vous-même, vous choisissez le **modèle d'IA** qu'il utilise (OpenAI, Anthropic, OpenRouter, un modèle local…) et vos données restent sur votre machine, en dehors des appels au modèle. Le revers : c'est à vous de l'installer, de le maintenir à jour et de le sécuriser.

!!! tip "Outils similaires"
    **OpenClaw**, autre agent personnel open source très populaire, propose une approche comparable (messagerie, tâches planifiées, skills). Pour des automatisations plus « tuyauterie » sans agent, **n8n**, **Make** ou **Zapier** permettent aussi de programmer des envois à heure fixe.

## ChatGPT Dots et Claude Duet : la proactivité clés en main

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « OpenAI et Anthropic lancent leurs agents qui vous écrivent en premier. »
- « Les Dots de ChatGPT sont disponibles en France. Voici ce qu'ils font. »
- « Claude Duet : l'agent d'Anthropic qui prend des tâches en charge sans attendre. »
Message clé : OpenAI (Dots) et Anthropic (Duet) proposent des agents proactifs hébergés dans leur cloud, tous deux disponibles en France.
-->

Si vous ne voulez rien installer, les grands éditeurs proposent désormais des agents proactifs **hébergés chez eux**, inclus dans certains abonnements.

=== "ChatGPT Dots (OpenAI)"

    - Des agents **« toujours actifs »** qui continuent à travailler en arrière-plan une fois lancés.
    - Lancés le 29 septembre 2026, **disponibles en France** depuis le 2 décembre 2026 (vérifiez les offres concernées sur le site d'OpenAI).
    - Exemple typique : chaque matin de semaine, parcourir l'agenda et la boîte mail, puis signaler les décisions qui demandent votre attention.
    - Les étapes sensibles (virement, mot de passe) vous **rendent la main**. Le paiement automatisé n'est pas disponible en France pour l'instant.

=== "Claude Duet (Anthropic)"

    - Un agent proactif **pour le travail** : il consulte les outils connectés (mail, agenda, documents) et prend des tâches **sans attendre qu'on lui demande**.
    - Il travaille dans **son propre ordinateur dans le cloud** et vous rend le travail pour relecture ; il demande votre accord avant les actions importantes (message sensible, paiement).
    - Sorti de préversion le 10 décembre 2026 et **disponible en France** (vérifiez les offres concernées sur le site d'Anthropic).

!!! warning "État en décembre 2026"
    Ces produits sont très récents et évoluent chaque mois. Vérifiez les offres concernées et les fonctions disponibles dans votre pays sur les pages officielles avant de vous abonner.

## Il propose, vous disposez : les niveaux d'autonomie

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre agent IA doit-il envoyer vos mails tout seul ? Réponse : presque jamais. »
- « Les 5 niveaux d'autonomie d'un agent IA. Vous êtes à quel niveau ? »
- « Le bon réglage pour un agent IA, c'est celui-ci. »
Message clé : pour chaque tâche, on choisit un niveau d'autonomie : informer, proposer, préparer, agir après validation ou agir seul ; le niveau « agir après validation » est le bon réglage par défaut.
-->

Un agent proactif peut aller plus ou moins loin. Pour **chaque tâche**, il est utile de choisir un **niveau d'autonomie** :

| Niveau | Ce que fait l'agent | Exemple | Risque |
|---|---|---|---|
| **Informer** | Il vous signale quelque chose | « 3 mails urgents ce matin » | Aucun |
| **Proposer** | Il suggère une action | « Voulez-vous que je relance M. Martin ? » | Aucun |
| **Préparer** | Il fait le travail sans l'envoyer | Brouillon de mail prêt | Faible |
| **Agir après validation** | Il exécute quand vous dites oui | Vous répondez « oui », il envoie | Maîtrisé |
| **Agir seul** | Il exécute sans vous demander | Trier la boîte mail, classer des fichiers | À réserver aux tâches sans conséquence grave |

![Échelle de cinq marches montantes : Informer (aucun risque), Proposer (aucun risque), Préparer (risque faible), Agir après validation (le bon réglage par défaut, vous gardez la main), Agir seul (à réserver aux tâches sans conséquence grave comme trier, classer, archiver, surveiller). Une flèche indique que la confiance et les garde-fous nécessaires augmentent avec l'autonomie.](images/actions-proactives-agents-ia/schema-niveaux-autonomie.svg){ loading=lazy }
/// caption
Plus l'agent agit seul, plus il faut de confiance et de garde-fous.
///

La règle d'or : **commencez bas** (informer, proposer, préparer), observez l'agent pendant quelques semaines, puis montez d'un niveau uniquement pour les tâches où il ne s'est jamais trompé. Tout ce qui est **irréversible** (envoyer, payer, supprimer) reste au niveau « agir après validation ». Le détail est dans [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## À quoi faire attention

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un agent proactif mal réglé, c'est 40 notifications par jour. »
- « 3 pièges avant d'activer un agent qui travaille tout seul. »
- « Votre agent travaille la nuit… et votre facture aussi. »
Message clé : avant d'activer un agent proactif, surveillez trois choses : le bruit des notifications, l'accès à vos données et les coûts.
-->

### Le bruit

Un agent trop zélé peut vite devenir **pénible** : une notification pour chaque mail, une alerte pour chaque détail. Demandez-lui explicitement de **regrouper** (un message le matin, un le soir) et de ne vous déranger en dehors que pour les **vraies urgences**, que vous définissez vous-même.

### L'accès à vos données

Pour être proactif, l'agent doit lire vos mails, votre agenda, vos documents. Posez-vous la question : **qui d'autre** y accède ? Où sont traitées ces données ? Donnez-lui **le minimum** nécessaire (lecture seule de l'agenda plutôt que modification, par exemple) et préférez un compte ou une boîte mail dédiés pour les tests.

### Les coûts

Un agent qui se réveille toutes les 5 minutes consomme de l'IA à chaque réveil. Avec un abonnement, cela entame vos limites d'utilisation ; avec un paiement à l'usage (clé API), cela peut faire grimper la facture. Commencez par des fréquences raisonnables (une fois par jour, une fois par heure) et surveillez votre consommation. Pour une surveillance très fréquente (toutes les 5 minutes), confiez le simple contrôle à un outil classique et ne faites intervenir l'agent qu'en cas d'anomalie. Voir [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md).

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 9 tâches à confier dès demain à un agent IA proactif. »
- « Enregistrez cette liste : tout ce qu'un agent peut faire sans que vous demandiez. »
- « Le récap en une image. »
Message clé : neuf tâches proactives courantes, avec leur déclencheur et le niveau d'autonomie conseillé.
-->

| Action proactive | Déclencheur typique | Niveau d'autonomie conseillé |
|---|---|---|
| Briefing du matin | Tous les jours à 7 h | Informer |
| Actions proposées pour la journée | Avec le briefing | Proposer |
| Brouillons de réponse aux mails | Nouveau mail important | Préparer |
| Relance de factures | Facture en retard | Agir après validation |
| Préparation de réunion | 30 min avant un rendez-vous | Préparer |
| Veille (concurrents, annonces, actus) | Tous les jours ou toutes les heures | Informer |
| Surveillance de site ou serveur | Toutes les 5 à 15 min | Informer (alerte) |
| Rappels administratifs | Échéance repérée dans un mail | Proposer |
| Récap du soir / de la semaine | 18 h / vendredi 17 h | Informer |

## Glossaire

Agent proactif
:   Agent IA qui prend l'initiative de vous informer ou d'agir, sans attendre que vous lui posiez une question.

Briefing
:   Résumé envoyé à heure fixe qui regroupe les informations utiles de la journée.

Tâche planifiée (cron)
:   Action programmée pour se lancer automatiquement à une heure ou une fréquence donnée. Cron est l'outil historique qui fait cela sur Linux.

Déclencheur
:   Ce qui réveille l'agent : une heure précise ou un événement (nouveau mail, facture en retard, site en panne).

Webhook
:   Signal envoyé automatiquement par un service à un autre quand un événement se produit, comme une sonnette.

Brouillon
:   Message préparé mais non envoyé, qui attend votre relecture.

Niveau d'autonomie
:   Degré de liberté laissé à l'agent pour une tâche : informer, proposer, préparer, agir après validation ou agir seul.

Les principaux termes de la formation sont réunis dans [le glossaire complet](glossaire-ia.md).

## Questions de révision

1. Quelle est la différence entre un chatbot et un agent proactif ?
2. Citez les trois ingrédients nécessaires pour qu'un agent soit proactif.
3. Pourquoi est-il recommandé que l'agent prépare des **brouillons** de mails plutôt que de les envoyer lui-même ?
4. Un artisan veut que son agent relance automatiquement les factures impayées. Quel niveau d'autonomie lui conseillez-vous, et pourquoi ?
5. Vous habitez en France et ne voulez rien installer. Quels agents proactifs « clés en main » pouvez-vous utiliser, et que faut-il vérifier avant de vous abonner ? (état en décembre 2026)

??? success "Corrigé"
    1. Le chatbot **attend vos questions** et répond ; l'agent proactif **se manifeste de lui-même** au bon moment (briefing, alerte, brouillon) selon les consignes qu'on lui a données.
    2. Un **déclencheur** (une heure ou un événement), des **consignes** claires et l'**accès aux outils** (mail, agenda, documents) grâce à des connexions.
    3. Parce qu'un mail envoyé ne se rattrape pas : l'agent peut se tromper, inventer une information ou choisir un mauvais ton. Le brouillon vous laisse relire et décider.
    4. **Agir après validation** : l'agent repère les retards et prépare la relance, mais l'envoi attend votre accord. Une relance touche directement la relation avec un client, une erreur (facture déjà payée, mauvais montant) serait gênante.
    5. **ChatGPT Dots** (OpenAI) et **Claude Duet** (Anthropic) : tous deux sont disponibles en France. Avant de vous abonner, vérifiez sur les sites officiels quelles offres y donnent accès et quelles fonctions sont proposées en France (par exemple, le paiement automatisé de ChatGPT n'y est pas disponible).

## Ressources

- [Documentation de Hermes Agent](https://hermes-agent.nousresearch.com/docs/index) — Nous Research, passerelle de messagerie et planificateur
- [Présentation des Dots](https://openai.com/fr-FR/index/introducing-dots/) — OpenAI
- [Claude](https://claude.com/) — Anthropic, page officielle (Claude Duet et offres)
- [OpenClaw](https://openclaw.ai/) — agent personnel open source
- [n8n](https://n8n.io/) — outil d'automatisation open source, alternative sans agent pour les tâches planifiées
