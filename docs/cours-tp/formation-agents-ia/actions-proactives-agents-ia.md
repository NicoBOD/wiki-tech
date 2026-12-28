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

![Module 5, Un agent au quotidien : une journée, du matin au soir, avec un message, une alerte, la voix et une horloge au centre.](images/ouvertures/ouverture-module-5.svg)

!!! abstract "Résumé"
    Un agent IA **proactif** prépare votre journée, rédige des brouillons de réponse, prépare les relances de factures en retard et vos réunions, surveille ce qui doit l'être et vous alerte quand il le faut. Cette page passe ces actions en revue une par une, avec des exemples concrets. Elle explique ensuite quand une simple **règle fixe** suffit et quand il faut un **agent**, puis **jusqu'où laisser l'agent agir seul**. À la fin, vous saurez imaginer les tâches à confier à un agent comme Hermes, ChatGPT Dots ou Claude Duet, et les garde-fous à poser.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 20 min de lecture |
| Module | Module 5, « Un agent au quotidien », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-17 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Programmer un briefing du matin avec Hermes (planificateur intégré) envoyé sur Telegram
- Créer un Dot dans ChatGPT qui résume l'agenda et la boîte mail chaque matin de semaine
- Programmer une surveillance de site web avec alerte sur Telegram
- Écrire une tâche planifiée « bilan du vendredi » et choisir son cran d'autonomie
-->

---

## Du mécanisme aux usages

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Et si votre IA vous écrivait AVANT que vous ouvriez votre boîte mail ? »
- « ChatGPT attend vos questions. Cet agent, lui, vous écrit le premier. »
- « 7 h du matin : votre résumé de la journée est déjà prêt. Voici comment. »
Message clé : un agent proactif est lancé par un déclencheur et vient vers vous ; cette page montre ce que cela donne concrètement, action par action.
-->

Avec un **chatbot**, c'est vous qui commencez : vous ouvrez l'application, vous posez une question, il répond. Un **agent proactif** fonctionne à l'inverse : il vous envoie un message sur votre téléphone, dépose un brouillon dans votre boîte mail, vous prévient qu'une facture n'est pas payée.

La page [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md) explique ce qui le rend possible. En bref, cinq éléments : un **déclencheur** (une heure ou un événement), une **instruction**, des **outils** (les actions que l'agent peut faire : lire vos mails, lire votre agenda…), un **moyen de vous écrire** et une **mémoire**. Ce n'est pas le modèle qui décide de se réveiller.

Ici, on regarde **ce que cela donne concrètement** dans vos journées.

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
- **les mails importants** reçus depuis la veille, résumés en une ligne, sans les publicités ni les lettres d'information ;
- **les tâches du jour** et celles qui sont en retard ;
- **les informations pratiques** : météo, temps de trajet vers le premier rendez-vous, grève annoncée, travaux ;
- **les décisions qui vous attendent** : un devis à valider, une question d'un client restée sans réponse.

!!! example "Exemple concret"
    *« Bonjour ! Aujourd'hui : 3 rendez-vous (9 h 30 chez Mme Lefèvre, 14 h appel fournisseur, 17 h dentiste). 2 mails importants : le cabinet comptable demande les relevés de novembre ; un client demande un devis pour vendredi. Pluie à partir de 16 h, prévoyez 25 minutes pour aller chez Mme Lefèvre. Une décision à prendre : valider la commande de matériel (brouillon prêt). »*

Le message arrive là où vous le lirez vraiment : une messagerie (Telegram, WhatsApp, Slack…), une notification de l'application, ou un mail.

!!! warning "Un résumé peut oublier"
    C'est l'agent qui juge qu'un mail est « important ». Il peut en écarter un qui comptait, ou le résumer de travers. Le briefing ne remplace pas la lecture des mails qui comptent.

!!! tip "Bon à savoir"
    OpenAI donne ce type d'exemple pour ses **ChatGPT Dots** : demander à son Dot de consulter chaque matin de semaine l'agenda et les messages récents, puis de résumer ce qui a changé et ce qui attend une décision.

## Proposer les actions à faire en début de journée

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre agent IA peut vous dire par quoi commencer ce matin. »
- « Trop de choses à faire ? Laissez l'IA proposer les 3 priorités. »
- « Il ne fait pas que résumer : il vous propose un plan. »
Message clé : au-delà du résumé, l'agent propose une liste d'actions classées, que vous acceptez, modifiez ou refusez d'un mot.
-->

Un briefing utile ne se contente pas de lister : il **propose**. À partir de vos mails, de votre agenda et de votre liste de tâches, l'agent suggère un ordre de priorité et des actions précises.

!!! example "Exemple concret"
    *« Je vous propose pour ce matin :*<br>
    *1. Répondre au client qui attend un devis (brouillon prêt, 2 minutes).*<br>
    *2. Envoyer les relevés au comptable (je peux les retrouver dans votre Drive).*<br>
    *3. Valider la commande de matériel (brouillon prêt, à relire).*<br>
    *Répondez « 1 », « 2 » ou « 3 » : je vous montre le brouillon avant tout envoi. »*

Vous gardez la décision : vous répondez en un mot, puis vous relisez le brouillon avant de dire oui. C'est le principe central de cette page, détaillé plus bas : **il propose, vous disposez**.

## Rédiger des brouillons de réponse aux mails

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « J'ouvre ma boîte mail : les réponses sont déjà écrites. »
- « Votre IA peut préparer vos mails… mais c'est vous qui cliquez sur Envoyer. Voici pourquoi. »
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
    Le brouillon est le bon réglage par défaut. Un mail envoyé ne se rattrape pas : une erreur, un ton mal choisi ou une information inventée (une **hallucination**, voir [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md)) partirait directement chez votre interlocuteur. Demander confirmation avant l'envoi est un réglage : vérifiez qu'il est en place, et écrivez-le dans l'instruction (« prépare le brouillon, n'envoie rien »).

## Relancer les factures impayées

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Combien de factures oubliez-vous de relancer ? Votre agent, lui, a tout noté. »
- « Relancer un client, c'est pénible. Faites-le préparer par l'IA. »
- « Indépendants : cette tâche, faites-la préparer par un agent. »
Message clé : l'agent repère les factures arrivées à échéance et prépare des relances polies et graduées, à valider.
-->

Relancer un client qui n'a pas payé est une tâche simple mais désagréable, donc souvent repoussée. Un agent connecté à votre logiciel de facturation ou à un simple tableau peut :

1. repérer chaque jour les factures **arrivées à échéance** et non réglées ;
2. préparer une **relance adaptée** : courtoise après une semaine de retard, plus ferme après un mois ;
3. vous la **présenter pour validation**, puis l'envoyer quand vous dites oui ;
4. noter la date de chaque relance dans sa mémoire, pour ne pas relancer le même client trop souvent.

!!! example "Exemple concret"
    Un artisan reçoit chaque lundi : *« 2 factures en retard : Dupont (450 €, 12 jours) et SCI Les Tilleuls (1 200 €, 35 jours). Brouillons de relance prêts. Je les envoie ? »*

!!! tip "Logiciels similaires"
    Beaucoup de logiciels de facturation (Pennylane, Axonaut, Sellsy, QuickBooks…) proposent déjà des relances automatiques : ce sont des règles fixes, expliquées plus bas. L'intérêt d'un agent est de **relier plusieurs sources** (mails, tableau, banque) et d'adapter le ton au client.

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
- « Une offre d'emploi qui correspond à vos critères est publiée ? Vous le saurez vite. »
- « La veille, c'est chronophage. Sauf si un agent la fait pour vous. »
Message clé : l'agent surveille régulièrement des sources choisies (concurrents, actualités, annonces) et ne vous remonte que ce qui compte.
-->

La **veille**, c'est surveiller régulièrement des sources pour ne pas manquer ce qui est important. C'est long à faire soi-même, et bien adapté à un agent. Quelques exemples :

- **concurrents** : nouveaux tarifs, nouvelle offre, avis clients récents ;
- **actualités** de votre métier : nouvelle réglementation, salon professionnel, aide publique ;
- **offres d'emploi** ou **appels d'offres** correspondant à vos critères ;
- **petites annonces** : un modèle précis de vélo, un local commercial dans votre quartier ;
- **tarif** d'un produit que vous voulez acheter.

L'agent consulte ces sources à intervalles réguliers, souvent grâce à un **navigateur piloté** (voir [Les agents IA et le navigateur web](agents-ia-navigateur-web.md)). Il vous envoie **les nouveautés qui correspondent à vos critères**, pas cinquante liens par jour.

## Surveiller un site ou un serveur et alerter

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre site est tombé à 3 h du matin. Votre agent vous a prévenu dans les minutes qui suivent. »
- « Un agent IA de garde la nuit, sans heures sup. »
- « Il ne se contente pas d'alerter : il explique ce qui se passe. »
Message clé : l'agent vérifie régulièrement qu'un site ou un serveur fonctionne et vous alerte, avec une explication, s'il y a un problème.
-->

Si vous avez un site web, une boutique en ligne ou un petit serveur (un ordinateur allumé en permanence, qui héberge par exemple votre site), un agent peut vérifier régulièrement que tout fonctionne : le site répond-il ? Le disque est-il presque plein ? Le certificat de sécurité du site (ce qui permet l'adresse en https) expire-t-il bientôt ? Une sauvegarde a-t-elle échoué cette nuit ?

En cas de problème, il vous **alerte sur votre téléphone**. Contrairement à un logiciel de surveillance classique, il peut aussi **expliquer** ce qu'il observe en langage simple et **proposer une solution** : *« Le disque du serveur est plein à 95 % à cause des journaux (les fichiers où le serveur note son activité). Je peux supprimer ceux de plus de 30 jours, voulez-vous ? »*

!!! tip "Logiciels similaires"
    Pour une surveillance purement technique, des logiciels dédiés comme Uptime Kuma, Prometheus et Grafana restent les références (voir [Surveillance centralisée avec Prometheus et Grafana](../../cloud/mettre-en-place-surveillance-centralisee-prometheus-grafana-cloud-hybride.md)). L'agent vient **en plus**, pour interpréter les alertes et proposer des actions.

## Les rappels administratifs

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Contrôle technique, impôts, assurance : votre agent vous les rappelle à temps. »
- « La pénalité de retard que vous auriez pu éviter. »
- « Votre IA comme pense-bête. »
Message clé : l'agent repère les échéances dans vos mails et documents et vous les rappelle à temps, avec ce qu'il faut préparer.
-->

Déclaration d'impôts, renouvellement d'assurance, contrôle technique, fin d'une période d'essai, échéance de TVA, résiliation d'abonnement avant reconduction… Un agent qui a accès à vos mails et à vos documents peut **repérer ces échéances** et vous les rappeler **suffisamment tôt**, avec la liste de ce qu'il faut préparer.

!!! example "Exemple concret"
    *« Votre abonnement à la salle de sport se renouvelle automatiquement le 3 janvier. Pour le résilier, il faut envoyer un courrier avant le 20 décembre. Je prépare la lettre ? »*

Vérifiez vous-même la date dans le document d'origine avant de vous y fier : une échéance mal lue coûte cher.

## Le bilan du soir et de la semaine

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Fermez votre ordinateur l'esprit tranquille : votre agent fait le bilan. »
- « Vendredi 17 h : le résumé de votre semaine arrive tout seul. »
- « Ce qui est fait, ce qui reste, ce qui vous attend. En 5 lignes. »
Message clé : en fin de journée ou de semaine, l'agent résume ce qui a été fait, ce qui reste à faire et ce qui attend votre décision.
-->

En miroir du briefing du matin, l'agent peut envoyer un **bilan** :

- **le soir** : ce qui a été fait aujourd'hui, ce qui reste en suspens, ce qui attend votre décision demain ;
- **le vendredi** : le bilan de la semaine, les dossiers qui avancent, ceux qui sont bloqués, les priorités de la semaine suivante.

C'est aussi l'occasion pour l'agent de **rendre des comptes** : la liste de ce qu'il a fait seul (classer des mails, préparer des brouillons) vous permet de vérifier qu'il reste dans son rôle.

## Règle fixe ou agent : lequel choisir ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous n'avez pas besoin d'une IA pour ranger vos factures. »
- « Règle fixe ou agent IA : la question à se poser avant d'automatiser. »
- « n8n ou agent IA ? La différence en un exemple. »
Message clé : une règle fixe fait toujours la même chose, pour un coût très faible ; un agent interprète et s'adapte, coûte plus cher et peut se tromper. Si la règle peut s'écrire à l'avance, la règle fixe suffit.
-->

Tout ce qui se répète n'a pas besoin d'un agent. Depuis longtemps, des logiciels d'**automatisation à règles fixes** exécutent des enchaînements du type « **si** ceci arrive, **alors** fais cela ». Le plus cité dans ce cours est **n8n**, un logiciel d'automatisation au code public (licence avec restrictions), présenté dans [Les bases de n8n](../../automatisation/bases-n8n.md).

La différence tient en une phrase : une **règle fixe** fait toujours la même chose ; un **agent** lit la situation et décide quoi faire.

- **Règle fixe** : *« Si un mail contient le mot "facture", le ranger dans le dossier Factures. »* Elle le fera mille fois de la même façon, pour un coût presque nul. Mais elle rangera aussi le mail « Je conteste votre facture », sans signaler qu'il attendait une réponse.
- **Agent** : *« Lis le mail et décide quoi en faire. »* Il traite le second mail comme une réclamation et prépare une réponse. En échange, il coûte plus cher à chaque exécution, il est plus lent, et il peut se tromper.

[![Deux colonnes. À gauche, la règle fixe : « si un mail contient le mot facture, le ranger dans le dossier Factures » ; elle fait toujours la même chose, coûte très peu et ne voit pas le cas imprévu. À droite, l'agent : « lire le mail et décider quoi en faire » ; il interprète et s'adapte, coûte plus cher à chaque exécution et peut se tromper. En bas, les deux se combinent : la règle fixe surveille et ne réveille l'agent que lorsqu'il faut interpréter.](images/actions-proactives-agents-ia/schema-regle-fixe-ou-agent.svg){ loading=lazy }](images/actions-proactives-agents-ia/schema-regle-fixe-ou-agent.svg "Ouvrir le schéma en grand")
/// caption
La règle fixe répète, l'agent interprète.
///

Voici les trois solutions côte à côte :

| | Chatbot | Agent | Automatisation à règles fixes |
|---|---|---|---|
| **Qui le lance** | Vous, à chaque question | Vous (agent à la demande) ou un déclencheur (agent proactif) | Un déclencheur : une heure ou un événement |
| **Ce qu'il fait** | Il répond | Il interprète la situation, puis agit avec ses outils | Il exécute les étapes prévues, les mêmes à chaque fois |
| **Face à un cas imprévu** | Il répond à ce que vous lui décrivez | Il s'adapte, et peut se tromper | Il applique la règle telle quelle, ou s'arrête |
| **Deux fois la même situation** | La réponse peut varier | Le résultat peut varier | Le résultat est identique |
| **Coût de chaque exécution** | Compris dans l'abonnement, dans ses limites | Le plus élevé : le modèle travaille à chaque étape | Très faible : pas de modèle d'IA à faire travailler |
| **Exemple** | « Aide-moi à répondre à ce client » | « Prépare une réponse adaptée à chaque réclamation » | « Range chaque mail qui contient le mot facture » |

**En pratique.** Posez-vous une question : *puis-je écrire la règle à l'avance ?* Si oui, choisissez la règle fixe : elle est plus fiable et moins chère. S'il faut lire, interpréter, choisir un ton, prenez un agent. Souvent, on combine les deux : la règle fixe surveille (« toutes les cinq minutes, le site répond-il ? ») et ne réveille l'agent qu'en cas d'anomalie à interpréter.

!!! tip "Logiciels similaires"
    **Make** et **Zapier** sont des services en ligne d'automatisation à règles fixes, comparables à n8n. Ces logiciels savent aussi appeler un modèle d'IA à l'une de leurs étapes : la frontière entre règle fixe et agent n'est pas étanche.

## Avec quel agent programmer ces actions ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Cet agent IA open source vous écrit sur Telegram tous les matins. »
- « Hermes : l'agent proactif que vous hébergez vous-même. »
- « Rien à installer : les agents proactifs clés en main. »
Message clé : Hermes, open source et à héberger soi-même, intègre un planificateur qui lance des tâches à heure fixe ; ChatGPT Dots et Claude Duet offrent la même chose clés en main, dans le cloud de leur entreprise.
-->

**Si vous hébergez votre agent.** [Hermes Agent](agents-ia-autonomes-proactifs-hermes-duet-dots.md), logiciel open source (son code est public), s'installe sur votre ordinateur ou sur votre serveur. Il comprend un **planificateur** et une **passerelle de messagerie**, la partie qui le relie à Telegram, WhatsApp ou au mail. Vous lui demandez en langage courant : *« Tous les matins de semaine à 7 h, envoie-moi sur Telegram un résumé de mon agenda et de mes mails importants »*. Il crée la **tâche planifiée** (une action lancée automatiquement à heure fixe) et, chaque matin, l'exécute et vous envoie le résultat.

**Si vous ne voulez rien installer.** Les **ChatGPT Dots** (OpenAI) et **Claude Duet** (Anthropic) sont des agents proactifs **clés en main** : ils tournent dans le cloud de leur entreprise, c'est-à-dire sur ses ordinateurs, accessibles par Internet. Vous leur confiez une tâche récurrente en langage courant, dans leur application.

Ces agents sont présentés et comparés dans [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md). Les offres, les prix et les pays de disponibilité changent souvent : voir [Repères du moment](reperes-prix-disponibilites.md).

## Il propose, vous disposez : l'échelle d'autonomie

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre agent IA doit-il envoyer vos mails tout seul ? Réponse : presque jamais. »
- « Les 4 crans d'autonomie d'un agent IA. Vous êtes à quel cran ? »
- « Le bon réglage pour débuter avec un agent IA, c'est celui-ci. »
Message clé : pour chaque tâche, on choisit un cran sur l'échelle d'autonomie : il propose ; il prépare, vous validez ; il agit seul sur le réversible ; il agit seul sur tout. Le cran « il prépare, vous validez » est le bon réglage pour débuter.
-->

Un agent proactif peut aller plus ou moins loin. Pour **chaque tâche**, vous choisissez un cran sur l'**échelle d'autonomie**, présentée dans [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md). Rappel de ses quatre crans :

1. **Il propose** : il lit, il informe, il annonce un plan ; il ne modifie rien.
2. **Il prépare, vous validez** chaque action (le bon réglage pour débuter).
3. **Il agit seul sur ce qui est réversible**, dans un périmètre limité (un dossier, un bac à sable : un environnement isolé où une erreur ne touche pas vos vrais fichiers).
4. **Il agit seul sur tout** : réservé à un environnement de test isolé.

Appliquée aux actions de cette page, l'échelle donne ceci :

| Cran | Exemple avec un agent proactif |
|---|---|
| **1. Il propose** | « 3 mails urgents ce matin » ; « Voulez-vous que je relance M. Martin ? » |
| **2. Il prépare, vous validez** | Le brouillon de relance est prêt ; vous répondez « oui », il l'envoie |
| **3. Il agit seul sur ce qui est réversible** | Classer les mails d'un dossier que vous lui avez désigné, archiver des fichiers |
| **4. Il agit seul sur tout** | À ne pas utiliser sur vos vrais mails, vos vrais fichiers ou votre argent |

Même au premier cran, le risque n'est pas nul : l'agent lit vos données, et son résumé peut oublier ou déformer une information.

La règle : **commencez bas** (crans 1 et 2), observez l'agent pendant quelques semaines, puis ne montez au cran 3 que pour des tâches réversibles où vous n'avez relevé aucune erreur. Ce qui est **irréversible** (envoyer, payer, supprimer) reste au cran 2.

!!! warning "Une tâche planifiée ne redemande pas toujours votre accord"
    Sur un agent proactif, une tâche planifiée ou une règle permanente (« ceci, tu peux le faire sans me demander ») peut s'exécuter sans nouvelle demande de confirmation. Écrivez le cran voulu dans l'instruction elle-même (« prépare les relances et attends mon accord »), puis contrôlez les premières exécutions dans l'historique de l'agent.

**Sachez arrêter l'agent.** Deux gestes, à repérer dès la première tâche. D'abord, **désactiver ou supprimer la tâche planifiée** : dans l'application de l'agent, ou en le lui demandant, puis en vérifiant dans la liste des tâches qu'elle n'y est plus. Ensuite, s'il fait autre chose que prévu, **retirer l'accès** que vous lui avez accordé, dans les réglages du service concerné (messagerie, agenda, stockage) : voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md). Ce second geste vaut même si l'agent ne répond plus.

Quelles actions relèvent de quel cran, et lesquelles ne se délèguent pas : c'est l'objet de [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## À quoi faire attention

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un agent proactif mal réglé, c'est 40 notifications par jour. »
- « 4 pièges avant d'activer un agent qui travaille sans vous. »
- « Votre agent travaille la nuit… et votre facture aussi. »
Message clé : avant d'activer un agent proactif, surveillez quatre choses : le bruit des notifications, l'accès à vos données, les mails et les pages piégés (injection de prompt) et les coûts.
-->

### Le bruit

Un agent mal réglé devient vite **pénible** : une notification pour chaque mail, une alerte pour chaque détail. Demandez-lui explicitement de **regrouper** (un message le matin, un le soir) et de ne vous déranger en dehors que pour les **vraies urgences**, que vous définissez vous-même.

### L'accès à vos données

Pour être proactif, l'agent doit lire vos mails, votre agenda, vos documents. Posez-vous la question : **qui d'autre** y accède ? Où ces données sont-elles traitées ? Donnez-lui **le minimum** nécessaire (lecture seule de l'agenda plutôt que modification, par exemple) et préférez un compte ou une boîte mail dédiés pour les essais.

### Les mails et les pages piégés

Un agent proactif qui lit vos mails chaque matin lit aussi des contenus écrits par des inconnus : mails entrants, pages web. L'un d'eux peut contenir un texte écrit pour l'agent, que le modèle risque de prendre pour un ordre : c'est l'**injection de prompt**. Un agent qui lit vos mails, accède à vos documents et peut envoyer des messages réunit le **trio dangereux** décrit dans [Sécurité et limites des agents IA](securite-limites-agents-ia.md). Tant qu'il lit des contenus extérieurs, ne le laissez pas envoyer seul : il prépare, vous validez chaque envoi. Et refusez une action sans rapport avec la tâche demandée.

### Les coûts

Un agent qui se réveille toutes les cinq minutes fait travailler le modèle à chaque réveil. Avec un abonnement, cela entame vos limites d'utilisation. Avec un paiement à l'usage, par une clé API (le code secret qui identifie votre compte chez le fournisseur du modèle et sert à vous facturer), la facture grimpe. Commencez par des fréquences raisonnables : une fois par jour, une fois par heure. Pour une surveillance très fréquente, confiez le contrôle à une règle fixe et ne faites intervenir l'agent qu'en cas d'anomalie. Voir [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md).

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 9 tâches à confier dès demain à un agent IA proactif. »
- « Enregistrez cette liste : ce qu'un agent peut préparer sans que vous demandiez. »
- « Le récap en une image. »
Message clé : neuf tâches proactives courantes, avec leur déclencheur et le cran d'autonomie conseillé.
-->

| Action proactive | Déclencheur typique | Cran d'autonomie conseillé |
|---|---|---|
| Briefing du matin | Tous les jours à 7 h | 1. Il propose |
| Actions proposées pour la journée | Avec le briefing | 1. Il propose |
| Brouillons de réponse aux mails | Nouveau mail important | 2. Il prépare, vous validez l'envoi |
| Relance de factures | Facture en retard | 2. Il prépare, vous validez l'envoi |
| Préparation de réunion | 30 min avant un rendez-vous | 1. Il propose |
| Veille (concurrents, annonces, actualités) | Tous les jours ou toutes les heures | 1. Il propose |
| Surveillance de site ou de serveur | Toutes les 5 à 15 min, par une règle fixe | 1. Il propose (alerte) ; 2 pour une réparation |
| Rappels administratifs | Échéance repérée dans un mail | 1. Il propose |
| Bilan du soir ou de la semaine | 18 h, ou le vendredi à 17 h | 1. Il propose |

| À retenir | En une ligne |
|---|---|
| Règle fixe | Toujours la même chose, coût très faible ; à choisir si la règle s'écrit à l'avance |
| Agent | Interprète et s'adapte, coûte plus cher, peut se tromper |
| Brouillon | Le bon réglage par défaut pour tout ce qui s'envoie |
| Tâche planifiée | Peut s'exécuter sans vous redemander : écrivez le cran dans l'instruction |
| Mail ou page piégés | L'agent lit des contenus écrits par des inconnus : il prépare, vous validez chaque envoi |
| Arrêter l'agent | Désactiver la tâche planifiée, puis retirer l'accès accordé |

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Pourquoi est-il recommandé que l'agent prépare des **brouillons** de mails plutôt que de les envoyer lui-même ?
2. Un artisan veut que son agent s'occupe des factures impayées. Quel cran de l'échelle d'autonomie lui conseillez-vous, et pourquoi ?
3. Règle fixe ou agent ? Classez ces trois besoins et justifiez : (a) ranger dans un dossier chaque mail qui contient le mot « facture » ; (b) répondre à un client mécontent sur le ton qui convient ; (c) vérifier toutes les cinq minutes qu'un site web répond.
4. Votre briefing du matin annonce : « Aucun mail important depuis hier. » Que faites-vous avant de le croire ?
5. Vous programmez la tâche : « Chaque lundi à 9 h, relance les clients dont la facture est en retard. » Qu'est-ce qui risque de se passer, et comment réécrivez-vous l'instruction ?
6. Votre agent vous envoie quarante notifications par jour et votre consommation a doublé. Citez deux réglages à changer.

??? success "Corrigé"
    1. Parce qu'un mail envoyé ne se rattrape pas : l'agent peut se tromper, inventer une information ou choisir un mauvais ton. Le brouillon vous laisse relire et décider. C'est le cran 2 de l'échelle : il prépare, vous validez.
    2. Le **cran 2** : l'agent repère les retards et prépare la relance, mais l'envoi attend son accord. Une relance touche la relation avec un client, et un envoi est irréversible : une erreur (facture déjà payée, mauvais montant) serait gênante.
    3. (a) **Règle fixe** : la règle s'écrit à l'avance et se répète à l'identique. (b) **Agent** : il faut lire le message, interpréter la situation et choisir un ton. (c) **Règle fixe** pour le contrôle, très fréquent et identique à chaque fois ; l'agent n'intervient qu'en cas d'anomalie, pour l'expliquer et proposer une solution.
    4. Vous **parcourez vous-même** la boîte de réception, au moins les expéditeurs qui comptent. C'est l'agent qui a jugé ce qui était « important » : il peut avoir écarté un mail à tort, ou ne pas avoir eu accès à la boîte ce matin-là. Si un mail a été oublié, précisez l'instruction (« les mails de mon comptable sont importants »).
    5. Une tâche planifiée peut s'exécuter **sans nouvelle demande de confirmation** : l'agent risque d'envoyer les relances seul, y compris à un client qui vient de payer. Instruction réécrite : « Chaque lundi à 9 h, prépare un brouillon de relance pour chaque facture en retard, envoie-moi la liste et attends mon accord avant tout envoi. » Vous contrôlez ensuite les premières exécutions.
    6. Par exemple : **regrouper** les messages (un le matin, un le soir, et les seules vraies urgences entre les deux) ; **espacer les réveils** (une fois par heure ou par jour au lieu de toutes les cinq minutes) ; confier la surveillance fréquente à une **règle fixe** qui ne réveille l'agent qu'en cas d'anomalie.

## Ressources

- [Hermes Agent — documentation](https://hermesagent.com/docs) — Nous Research : passerelle de messagerie, planificateur, tutoriel du briefing quotidien
- [Les dots arrivent dans ChatGPT pour un public élargi — OpenAI](https://openai.com/fr-FR/index/bringing-dots-to-more-people-in-chatgpt/) — Billet officiel, avec des exemples de tâches à confier à un Dot
- [Get started with Claude Duet — aide d'Anthropic](https://support.claude.com/en/articles/17631495-get-started-with-claude-duet) — Tâches récurrentes, validations et règles permanentes (en anglais)
- [OpenClaw](https://openclaw.ai/) — Agent personnel open source
- [n8n](https://n8n.io/) — Logiciel d'automatisation à règles fixes, au code public (licence avec restrictions)

Partie précédente : [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md) · Partie suivante : [Parler à son agent IA](parler-a-son-agent-ia-vocal-telephone.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
