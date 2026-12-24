---
title: "Combien coûte une IA : gratuit, abonnements, paiement à l'usage (API) et local"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - prix
  - api
  - abonnement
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

# Combien coûte une IA ?

!!! abstract "Résumé"
    Gratuit, abonnement, « au token », « avec votre propre clé API », « en local »… Les façons de payer une IA sont nombreuses et souvent mal expliquées. Cette page présente les **quatre façons de payer** (gratuit, abonnement, paiement à l'usage par une API, exécution locale), explique comment se calcule une facture **au token**, pourquoi un agent consomme beaucoup plus qu'une simple question, ce que cette consommation représente pour l'**environnement**, et les **pièges** à éviter quand on débute.

    À la fin, vous saurez choisir une façon de payer adaptée à votre usage, estimer une facture à l'usage et éviter une dépense imprévue.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 20 min de lecture |
| Module | Module 3, « Le paysage : où, combien, qui », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-24 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Créer un compte développeur chez un fournisseur de modèles et générer une clé API
- Définir une limite de dépense mensuelle et une alerte de facturation sur la page du compte développeur
- Créer un compte chez un intermédiaire (OpenRouter), y déposer un petit crédit prépayé et suivre sa consommation
- Mesurer le nombre de tokens d'un texte avec un compteur de tokens en ligne
- Refaire le calcul d'une facture à partir du relevé de consommation d'une vraie session d'agent
-->

!!! info "Où sont les montants ?"
    Cette page explique des principes, qui changent peu. Elle ne donne aucun tarif. Les offres, les prix et les pays de disponibilité changent souvent : voir [Repères du moment](reperes-prix-disponibilites.md).

---

## Pourquoi les prix de l'IA sont si confus

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Gratuit, standard, intensif : laquelle de ces formules est faite pour vous ? »
- « Pourquoi certains paient leur IA "au token" ? Et c'est quoi un token ? »
- « Vous payez peut-être trop cher votre IA. »
Message clé : Il existe quatre façons de payer une IA ; bien les comprendre évite de payer trop cher ou de recevoir une facture surprise.
-->

Faire tourner un modèle d'IA coûte cher aux entreprises : des milliers de puces spécialisées, des centres de données (les bâtiments qui abritent ces machines), de l'électricité. Elles se rémunèrent de plusieurs façons, parfois en même temps, ce qui rend les offres difficiles à comparer.

Pour s'y retrouver, il suffit de connaître **quatre façons de payer** :

[![Quatre colonnes. Gratuit : rien à payer, avec des limites d'usage, des fonctions réduites et des modèles moins puissants ; les grands chatbots ont tous une offre gratuite ; pour découvrir. Abonnement : un prix fixe chaque mois, connu d'avance, avec un quota d'usage ; trois niveaux, entrée de gamme, standard et intensif ; le bon choix pour la plupart des gens. À l'usage (API) : au token, vous payez ce qui est consommé, avec une clé API ; presque rien pour une question, beaucoup plus pour un agent qui travaille longtemps ; la facture peut s'emballer. Local ou serveur : le logiciel et le modèle ouvert sont gratuits, mais il faut payer le matériel et l'électricité, ou le loyer d'un petit serveur pour un agent ; pour la confidentialité.](images/combien-coute-une-ia-abonnements-api/schema-quatre-facons-payer.svg){ loading=lazy }](images/combien-coute-une-ia-abonnements-api/schema-quatre-facons-payer.svg "Ouvrir le schéma en grand")
/// caption
Les quatre façons de payer une IA.
///

## L'offre gratuite : pour découvrir

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous pouvez utiliser Claude, ChatGPT et Gemini gratuitement. Mais il y a un "mais". »
- « Ce que la version gratuite d'un chatbot ne vous dit pas. »
Message clé : Les versions gratuites suffisent pour découvrir, mais elles limitent le nombre de messages, les fonctions et parfois la qualité du modèle.
-->

Les grands chatbots ont tous une **offre gratuite** : ChatGPT, Claude, Gemini, Vibe. Certains agents à la demande s'essaient aussi sans payer, avec des limites.

Ce que l'on perd en général avec le gratuit :

- un **nombre limité de messages** (au-delà, il faut attendre quelques heures) ;
- un accès réduit, ou pas d'accès, aux **modèles les plus puissants** ;
- des **fonctions avancées** absentes ou très limitées, comme la recherche approfondie, la génération de vidéos ou les agents ;
- parfois, l'utilisation de vos conversations pour **améliorer les modèles**, activée par défaut. Cette option se désactive dans les paramètres. Elle existe souvent aussi dans les abonnements individuels payants.

!!! tip "Conseil"
    Essayez les offres gratuites de **plusieurs** chatbots avant de payer quoi que ce soit. Vous verrez vite celui qui vous convient le mieux.

## Les abonnements : un prix fixe chaque mois

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un abonnement à une IA : est-ce que ça vaut le coup ? »
- « Entrée de gamme, standard, intensif : ce qui change vraiment entre les formules. »
- « L'abonnement le plus cher, c'est pour qui ? »
Message clé : L'abonnement donne un prix fixe et connu d'avance ; la formule standard suffit à la grande majorité des débutants.
-->

L'**abonnement** est la façon de payer la plus simple : un **prix fixe par mois**, et le droit d'utiliser le produit dans la limite d'un **quota d'usage** (une quantité maximale de messages ou de travail sur une période). C'est la formule la plus adaptée au grand public, car **le montant est connu d'avance**.

On trouve en général trois niveaux :

| Niveau | Ce qu'il apporte | Pour qui ? |
|---|---|---|
| **Entrée de gamme** | Un peu plus de messages que l'offre gratuite | Un usage régulier mais léger |
| **Standard** | Les modèles les plus capables, les fonctions avancées, un quota plus large | La plupart des utilisateurs, y compris pour débuter avec les agents |
| **Intensif** | Plusieurs fois le quota de la formule standard, pour un prix plusieurs fois plus élevé | Un usage professionnel quotidien, des agents qui travaillent des heures |

Tous les fournisseurs ne proposent pas les trois niveaux, et chacun leur donne ses propres noms.

Les offres **professionnelles**, destinées aux équipes et aux entreprises, sont facturées **par utilisateur**. Elles ajoutent la gestion des comptes par un administrateur et des engagements écrits sur la confidentialité des données.

### Que comprend un abonnement ?

Un abonnement ne donne pas seulement accès au chatbot. Le même compte sert souvent à l'**agent à la demande** du même fournisseur : Claude Code avec un compte Claude, Codex avec un compte ChatGPT, Antigravity avec un compte Google. Selon la formule, il peut aussi ouvrir l'**agent proactif clés en main** du fournisseur, comme les ChatGPT Dots ou Claude Duet.

Ce qui change d'un niveau à l'autre, c'est surtout **la quantité d'usage** : combien de messages, ou combien de travail d'agent, avant d'atteindre la limite.

## Le paiement à l'usage : payer « au token »

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Avec une API, vous ne payez pas un abonnement. Vous payez chaque morceau de texte. »
- « Résumer un mail avec une IA ne coûte presque rien. Faire travailler un agent une heure ? Beaucoup plus. »
- « API : le mot qui fait peur, expliqué en 30 secondes. »
Message clé : Avec une API, on paie ce que l'on consomme, en tokens : c'est souple et économique pour un petit usage, mais la facture peut grimper vite avec les agents.
-->

### L'API, c'est quoi ?

Une **API** (*Application Programming Interface*, interface de programmation) est une **porte d'entrée pour les programmes**. Au lieu de passer par l'application du chatbot, un **logiciel** envoie directement ses demandes au modèle et reçoit les réponses. Ce logiciel peut être un harness (le programme d'un agent, comme Hermes ou Kilo Code) ou un site web.

Pour utiliser une API, il faut une **clé API** : une longue suite de caractères, secrète, qui identifie votre compte et **sert à vous facturer**. On la crée sur la page de son compte développeur, chez le fournisseur du modèle. Cette page est souvent appelée la « console ».

!!! info "Analogie"
    L'abonnement, c'est un forfait téléphonique. L'API, c'est le paiement à la minute : économique si vous appelez peu, coûteux si vous laissez la ligne ouverte toute la nuit.

!!! warning "L'abonnement et l'API se paient séparément"
    Chez la plupart des fournisseurs, ce sont deux facturations distinctes : une formule standard ne paie pas l'usage de l'API, et un crédit d'API n'ouvre pas l'application du chatbot. Si vous branchez un logiciel sur un modèle avec une clé API (Hermes ou Kilo Code, par exemple), sa consommation s'ajoute donc au prix de votre abonnement.

    Il y a une exception : certaines formules plus chères comprennent un crédit d'API chaque mois, qu'il faut activer soi-même. Voir [Repères du moment](reperes-prix-disponibilites.md).

### Comment se calcule la facture

Avec une API, vous payez **le nombre de tokens**, les petits morceaux de texte expliqués dans [Comprendre l'IA générative](comprendre-ia-generative-llm.md) :

- les tokens **envoyés** au modèle (votre demande, l'historique de la conversation, les documents) : c'est le prix **d'entrée** ;
- les tokens **produits** par le modèle (sa réponse) : c'est le prix **de sortie**, en général plusieurs fois plus élevé.

Les prix sont affichés **par million de tokens**. Un petit modèle rapide peut coûter plusieurs dizaines de fois moins cher qu'un grand modèle.

Prenons un modèle **fictif**, facturé 3 dollars par million de tokens envoyés et 15 dollars par million de tokens produits.

[![Exemple avec un modèle fictif facturé 3 dollars par million de tokens envoyés et 15 dollars par million de tokens produits. Formule : prix égal tokens envoyés fois prix d'entrée, plus tokens produits fois prix de sortie. Résumer un mail : 2 000 tokens envoyés et 500 produits, environ 0,014 dollar. Une heure d'agent, qui relit tout le contexte à chaque étape : 2 millions de tokens envoyés et 100 000 produits, environ 7,50 dollars, plus de 500 fois plus cher que le mail.](images/combien-coute-une-ia-abonnements-api/schema-tokens-facture.svg){ loading=lazy }](images/combien-coute-une-ia-abonnements-api/schema-tokens-facture.svg "Ouvrir le schéma en grand")
/// caption
Une question isolée ne coûte presque rien ; un agent qui travaille longtemps consomme beaucoup plus.
///

Le calcul, pas à pas, pour le résumé d'un mail :

1. Tokens envoyés : 2 000, soit 0,002 million. 0,002 × 3 = 0,006 dollar.
2. Tokens produits : 500, soit 0,0005 million. 0,0005 × 15 = 0,0075 dollar.
3. Total : 0,006 + 0,0075 = 0,0135 dollar, soit un peu plus d'un centime.

Pour une heure de travail d'un agent, avec 2 millions de tokens envoyés et 100 000 produits : 2 × 3 = 6 dollars, plus 0,1 × 15 = 1,50 dollar, soit 7,50 dollars.

### Pourquoi les agents consomment autant

Un agent travaille **en boucle** : réfléchir, agir, observer, recommencer. À chaque tour, le harness **renvoie au modèle tout le contexte** accumulé (la demande, les fichiers déjà lus, les résultats des actions précédentes) pour que le modèle décide de la suite. Une tâche de 50 étapes peut donc faire relire 50 fois les mêmes milliers de tokens.

Les fournisseurs ont des mécanismes pour réduire ce coût, mais un agent reste **bien plus gourmand** qu'une simple question.

## Abonnement, paiement à l'usage ou local : que choisir ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Abonnement ou clé API ? La réponse dépend d'une seule question. »
- « Pour un débutant, l'API est rarement le bon premier choix. Voici pourquoi. »
- « Abonnement, API, local : le tableau qui évite de se tromper. »
Message clé : Pour un usage personnel, l'abonnement est plus simple et plus prévisible ; le paiement à l'usage sert à brancher un logiciel sur un modèle ou à automatiser une petite tâche ; le local se choisit pour la confidentialité.
-->

| | Abonnement | Paiement à l'usage (API) | Local |
|---|---|---|---|
| **Ce que vous payez** | Un prix fixe chaque mois | Les tokens consommés | Le matériel et l'électricité |
| **Le montant** | Connu d'avance | Variable : presque rien, ou beaucoup | Surtout au départ, à l'achat du matériel |
| **La limite** | Un quota d'usage par période | Aucune, sauf celle que vous fixez vous-même | La puissance de votre machine |
| **Le risque** | Payer pour un quota que vous n'utilisez pas | Une facture qui s'emballe | Un matériel coûteux pour des modèles moins capables |
| **Pour qui** | La plupart des gens | Les logiciels que l'on branche soi-même sur un modèle, les petites tâches automatisées | Ceux qui tiennent à garder leurs données chez eux |

En pratique : commencez par une offre gratuite, puis par **un seul** abonnement standard. Ne passez au paiement à l'usage que pour un besoin précis, avec une limite de dépense. Le local se choisit pour la confidentialité, rarement pour faire des économies.

Quelques situations courantes :

| Situation | Choix conseillé |
|---|---|
| Vous discutez avec un chatbot tous les jours | **Abonnement** standard |
| Vous voulez essayer un agent à la demande comme Claude Code, Codex ou Antigravity | **Abonnement** au chatbot du même fournisseur, ou offre gratuite quand elle existe |
| Vous installez un logiciel open source comme Hermes ou OpenClaw | **Paiement à l'usage**, avec une limite de dépense, ou modèle local |
| Vous automatisez une petite tâche (trier 20 mails par jour) | **Paiement à l'usage**, avec un petit modèle |
| Vous faites travailler des agents plusieurs heures chaque jour | **Abonnement intensif**, souvent plus avantageux que le paiement à l'usage |

### Les intermédiaires comme OpenRouter

Des services comme **OpenRouter** donnent accès, avec **une seule clé API** et un seul **crédit prépayé** (une somme versée d'avance, dans laquelle on puise), aux modèles de nombreux fournisseurs : Anthropic, OpenAI, Google, Mistral, modèles ouverts… L'intermédiaire se rémunère par une commission. C'est pratique pour essayer plusieurs modèles dans un même logiciel sans créer un compte chez chaque fournisseur.

On peut aussi installer soi-même un intermédiaire de ce genre sur son serveur : c'est la **passerelle de modèles** présentée dans [La carte de l'atelier](carte-atelier-agents-ia.md).

## Le local et le serveur : payer le matériel

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Une IA sans abonnement ? Oui… si vous avez le bon ordinateur. »
- « Ce que coûte vraiment un agent installé sur un petit serveur loué. »
Message clé : Les logiciels et modèles ouverts sont gratuits, mais il faut payer la machine qui les fait tourner : un petit serveur loué pour un agent, un ordinateur puissant pour un modèle local.
-->

### Faire tourner un modèle chez soi

Avec un logiciel comme **Ollama** ou **LM Studio** et un **modèle ouvert** (un modèle que l'on peut télécharger), il n'y a ni abonnement ni facture au token. Les coûts sont ailleurs :

- **le matériel** : un PC récent suffit pour de petits modèles ; les modèles plus capables demandent un ordinateur puissant, le plus souvent avec une carte graphique haut de gamme (le composant qui fait les calculs du modèle) ;
- **l'électricité** : une carte graphique qui calcule consomme de l'énergie ;
- **votre temps** : installation, mises à jour, réglages.

Pour un usage léger, c'est rarement plus économique qu'un abonnement. L'intérêt est ailleurs : la **confidentialité** et l'**indépendance**. Voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md).

### Louer un serveur pour un agent

Un agent proactif comme **Hermes** ou **OpenClaw** n'a pas besoin d'un serveur puissant s'il appelle un modèle **à distance**, par une API. Un **petit serveur loué** (un VPS), parmi les moins chers du catalogue d'un hébergeur, suffit pour qu'il tourne 24 h/24. Le budget total est alors :

> **le loyer du serveur** (fixe) **+ la consommation du modèle** (variable, selon ce que l'agent fait)

C'est la seconde ligne qu'il faut surveiller.

## L'impact sur l'environnement

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Chaque question posée à une IA consomme de l'électricité, et souvent de l'eau. »
- « Un agent qui tourne toute la nuit, ce n'est pas seulement une facture. »
- « Le geste le plus simple : choisir le plus petit moyen qui suffit. »
Message clé : L'IA consomme de l'électricité et de l'eau dans les centres de données ; un agent qui travaille des heures consomme bien plus qu'une question ; le bon réflexe est de choisir le plus petit moyen qui suffit.
-->

Le prix n'est pas le seul coût. Une réponse d'IA est calculée par des machines, dans un centre de données, et ce calcul a un coût pour l'environnement.

- **De l'électricité** : les machines qui font tourner les modèles en consomment beaucoup.
- **De l'eau** : ces machines chauffent. Il faut les refroidir, et beaucoup de centres de données utilisent de l'eau pour cela.
- **Du matériel** : fabriquer les puces et les serveurs demande de l'énergie, de l'eau et des métaux, et ce matériel est renouvelé régulièrement.

Les chiffres publiés varient beaucoup d'une source à l'autre, selon le modèle, le centre de données et la méthode de calcul. Cette page n'en donne donc aucun. Les ordres de grandeur, eux, sont clairs :

- une **question courte** à un petit modèle consomme peu ;
- un **grand modèle**, ou le **mode réflexion** (le modèle prend le temps de raisonner avant de répondre), consomme plus pour la même question ;
- produire une **image** ou une **vidéo** consomme en général plus que produire un texte ;
- un **agent qui travaille des heures** envoie des centaines de demandes au modèle, chacune avec tout son contexte : il consomme bien plus qu'une question.

Un modèle local ne supprime pas cette consommation : l'électricité est alors dépensée chez vous.

Le bon réflexe tient en une phrase : **choisir le plus petit moyen qui suffit**.

| Votre besoin | Le plus petit moyen qui suffit |
|---|---|
| Toujours la même opération, sans rien à interpréter | Une automatisation à règles fixes, sans modèle |
| Une question simple, une reformulation | Un petit modèle rapide |
| Un problème à plusieurs étapes | Un grand modèle, ou le mode réflexion |
| Une tâche à réaliser sur des fichiers | Un agent à la demande, avec une demande précise, le temps de la tâche |
| Un travail qui doit partir sans vous | Un agent proactif, déclenché seulement quand c'est utile |

En pratique : ce qui consomme, ce sont les tokens. Une demande claire dès le départ évite dix essais. Un agent que l'on ne laisse pas tourner en rond évite beaucoup de demandes inutiles. Ce qui allège la facture allège aussi la consommation. Et si vous louez un serveur, l'engagement environnemental de l'hébergeur fait partie des critères à regarder (voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md)).

## Les pièges à éviter

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Il s'est réveillé avec une facture imprévue à cause de son agent IA. Voici comment l'éviter. »
- « 5 erreurs qui coûtent cher quand on débute avec l'IA. »
- « Votre clé API permet de dépenser votre argent. Ne la montrez à personne. »
Message clé : Fixez une limite de dépense, protégez vos clés API, ne cumulez pas les abonnements inutiles et lisez le montant réellement facturé avant de payer.
-->

### La facture à l'usage qui s'emballe

Un agent mal réglé peut tourner en rond (répéter la même action en boucle) ou traiter beaucoup plus de données que prévu. Avec une API, **chaque tour de boucle se paie**.

!!! danger "Règle d'or"
    Sur la page de votre compte développeur, chez chaque fournisseur, **fixez une limite de dépense mensuelle** et une **alerte par mail**. Préférez les **crédits prépayés**, sans recharge automatique : quand ils sont épuisés, tout s'arrête, et la dépense reste, en principe, limitée à ce que vous avez versé.

### La clé API qui fuit

Une clé API permet de **consommer à vos frais**. Si elle est publiée par erreur (dans un fichier partagé, sur un site public, dans une capture d'écran), quelqu'un peut s'en servir et vider votre crédit. Ne la collez pas non plus dans une conversation avec un chatbot ou un agent.

Si une clé a fui, ou si vous avez un doute : supprimez-la tout de suite sur la page de votre compte développeur (on dit « révoquer » la clé : elle cesse aussitôt de fonctionner), créez-en une nouvelle, puis regardez la consommation des derniers jours.

La page [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md) explique comment la ranger, et comment un agent peut utiliser une clé sans avoir besoin de la lire, à condition que ses droits soient bien réglés.

### Les limites d'usage des abonnements

Un abonnement n'est pas illimité. La plupart des offres ont des **limites par période**, par exemple sur quelques heures et sur la semaine. Quand vous les atteignez, il faut attendre ou passer à la formule supérieure. Les agents, très gourmands, atteignent ces limites bien plus vite qu'une simple discussion.

### Le cumul d'abonnements

Il est tentant de s'abonner à plusieurs chatbots à la fois. Pour débuter, **un seul abonnement standard** suffit ; utilisez les offres gratuites des autres pour comparer.

### Le prix affiché n'est pas toujours le prix payé

Avant de valider, lisez le montant réellement facturé. Quatre choses peuvent le faire varier :

- **les taxes** : certains prix sont affichés hors taxes, et la taxe s'ajoute au moment de payer ;
- **la devise** : un prix affiché dans une monnaie étrangère dépend du taux de change le jour du prélèvement ;
- **le canal** : s'abonner depuis la boutique d'applications d'un téléphone peut coûter plus cher que sur le site web ;
- **l'engagement** : le prix « par mois » le plus bas correspond souvent à un paiement pour une année entière.

!!! tip "Pour débuter"
    L'ordre dans lequel essayer les quatre familles d'IA, de l'offre gratuite jusqu'à l'agent installé sur un serveur, est décrit dans [Choisir son type d'IA](choisir-son-type-agent-ia.md).

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le prix de l'IA résumé en un tableau. »
- « Gratuit, abonnement, API, local : la fiche à garder. »
Message clé : Gratuit pour découvrir, abonnement pour l'usage quotidien, paiement à l'usage pour brancher un logiciel sur un modèle (avec une limite de dépense), local pour la confidentialité.
-->

| Façon de payer | Ce que vous payez | Pour qui | Attention à |
|---|---|---|---|
| **Gratuit** | Rien | Découvrir | Les limites de messages et de fonctions |
| **Abonnement standard** | Un prix fixe par mois | La plupart des gens | Les limites d'usage par période |
| **Abonnement intensif** | Un prix fixe, plusieurs fois plus élevé | Usage professionnel quotidien, agents | Ne le prendre que si la formule standard ne suffit plus |
| **À l'usage (API)** | Les tokens consommés | Logiciels branchés sur un modèle, petites automatisations | Se paie le plus souvent à part de l'abonnement ; fixer une limite de dépense, protéger la clé |
| **Local** | Le matériel et l'électricité | Confidentialité, indépendance | Il faut un ordinateur puissant |
| **Serveur loué pour un agent** | Le loyer, plus l'usage du modèle | Un assistant permanent | Sécuriser le serveur, surveiller la consommation |

La formule à retenir pour une facture à l'usage :

> **prix = tokens envoyés × prix d'entrée + tokens produits × prix de sortie**

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Quelles sont les quatre façons de payer une IA ?
2. Un modèle fictif est facturé 2 dollars par million de tokens envoyés et 10 dollars par million de tokens produits. Pour une tâche, un agent envoie 500 000 tokens au modèle, et le modèle en produit 50 000. Combien coûte cette tâche ?
3. Pourquoi un agent consomme-t-il beaucoup plus de tokens qu'une simple question ?
4. Vous installez un agent proactif sur un petit serveur loué et vous le reliez à un modèle par une clé API. Que faites-vous avant de le laisser travailler toute une nuit ?
5. Repérez l'erreur : « J'ai pris un abonnement, donc mon agent peut travailler jour et nuit sans limite. »
6. Chaque jour, vous devez classer une vingtaine de mails courts dans trois catégories. Un ami vous conseille le plus grand modèle, avec le mode réflexion, « pour être sûr ». Que lui répondez-vous, en pensant au prix et à l'environnement ?

??? success "Corrigé"
    1. **Gratuit**, **abonnement**, **paiement à l'usage** par une API (au token), et **exécution locale** ou sur son propre serveur (on paie alors le matériel ou le loyer de la machine).
    2. Tokens envoyés : 500 000, soit 0,5 million ; 0,5 × 2 = 1 dollar. Tokens produits : 50 000, soit 0,05 million ; 0,05 × 10 = 0,50 dollar. Total : **1,50 dollar**. Remarquez que les tokens produits sont dix fois moins nombreux, mais pèsent un tiers de la facture.
    3. Parce qu'il travaille **en boucle** : à chaque tour, le harness **renvoie tout le contexte** au modèle. Les mêmes tokens sont donc relus et payés de nombreuses fois.
    4. Vous fixez une **limite de dépense** et une **alerte par mail** sur la page de votre compte développeur, ou vous utilisez un **crédit prépayé** sans recharge automatique. Vous rangez la clé en lieu sûr. Vous commencez par une tâche courte, de jour, pour voir ce qu'elle consomme, avant de le laisser travailler une nuit entière.
    5. Un abonnement a un **quota d'usage** par période. Un agent, très gourmand, l'atteint bien plus vite qu'une discussion : il sera alors arrêté ou ralenti jusqu'à la période suivante. « Prix fixe » ne veut pas dire « sans limite ».
    6. Que c'est disproportionné. Classer des mails courts est une tâche simple : un **petit modèle rapide** suffit. Un grand modèle avec le mode réflexion coûterait plus cher et consommerait plus d'électricité pour le même résultat. Si les catégories dépendent d'un simple mot dans le mail, une automatisation à règles fixes, sans modèle, peut même suffire. La règle : le plus petit moyen qui suffit.

## Ressources

- [Tarifs de ChatGPT](https://chatgpt.com/pricing) — Page officielle des offres ChatGPT
- [Tarifs de Claude](https://claude.com/pricing) — Page officielle des offres Claude et des prix de l'API d'Anthropic
- [Abonnements Google AI](https://gemini.google/fr/subscriptions/) — Page officielle des offres Gemini et Google AI
- [Tarifs de Mistral AI](https://mistral.ai/fr/pricing) — Offres Vibe et prix de l'API Mistral
- [Tarifs de l'API OpenAI](https://openai.com/api/pricing/) — Page officielle des prix à l'usage d'OpenAI
- [OpenRouter](https://openrouter.ai/models) — Catalogue de modèles, avec le prix par million de tokens de chacun
- [Arcep — L'empreinte environnementale du numérique](https://www.arcep.fr/la-regulation/grands-dossiers-thematiques-transverses/lempreinte-environnementale-du-numerique.html) — Le dossier du régulateur français sur le numérique et l'environnement
- [Agence internationale de l'énergie — Energy and AI](https://www.iea.org/reports/energy-and-ai) — Rapport sur l'électricité consommée par les centres de données (en anglais)

Partie précédente : [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md) · Partie suivante : [Qui fait quoi en IA ?](qui-fait-quoi-anthropic-openai-google-open-source.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
