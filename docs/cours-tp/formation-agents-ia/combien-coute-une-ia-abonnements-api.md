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
    Gratuit, 8 €, 23 €, 100 € ou 200 € par mois, « au token », « avec votre propre clé API »… Les façons de payer une IA sont nombreuses et souvent mal expliquées. Cet article présente les **quatre modèles de paiement** (gratuit, abonnement, paiement à l'usage via une API, exécution locale), donne des **fourchettes de prix** pour les principaux outils, explique comment se calcule une facture **au token**, et liste les **pièges** à éviter quand on débute.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 25 min de lecture |
| Module | Les bases de l'IA du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Créer un compte développeur (console Anthropic, plateforme OpenAI ou Google AI Studio) et générer une clé API
- Définir une limite de dépense mensuelle et une alerte de facturation sur la console du fournisseur
- Créer un compte OpenRouter, y déposer quelques euros de crédit et suivre sa consommation
- Mesurer le nombre de tokens d'un texte avec un outil de comptage en ligne
-->

!!! warning "Des prix qui changent souvent"
    Les prix cités dans cet article sont **indicatifs**, relevés en **décembre 2026**. Ils changent régulièrement, diffèrent parfois selon le pays, la TVA, le mode de paiement (site web ou boutique d'applications) et la période d'engagement (mensuelle ou annuelle). **Vérifiez toujours la page officielle** avant de souscrire.

---

## Pourquoi les prix de l'IA sont si confus

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT coûte 0 €, 8 €, 23 € ou 200 € par mois. Lequel est fait pour vous ? »
- « Pourquoi certains paient leur IA "au token" ? Et c'est quoi un token ? »
- « Vous payez peut-être trop cher votre IA. »
Message clé : Il existe quatre façons de payer une IA ; bien les comprendre évite de payer trop cher ou de recevoir une facture surprise.
-->

Faire tourner un modèle d'IA coûte cher aux entreprises : des milliers de puces spécialisées, des centres de données, de l'électricité. Elles se rémunèrent de plusieurs façons, parfois en même temps, ce qui rend les offres difficiles à comparer.

Pour s'y retrouver, il suffit de connaître **quatre façons de payer** :

![Quatre colonnes. Gratuit : 0 €, avec des limites d'usage, des fonctions réduites et des modèles moins puissants ; ChatGPT, Claude, Gemini, Vibe (ex-Le Chat), Antigravity (limité) ; idéal pour découvrir. Abonnement : 8 à 25 € par mois, prix fixe et prévisible, offres intensives d'environ 100 à 220 € par mois, voire 500 $ ; Claude Pro ou Max, ChatGPT Go, Plus ou Pro, Google AI Pro ; le bon choix pour la plupart. À l'usage (API) : au token, vous payez ce qui est consommé, de quelques centimes à plusieurs euros ; Hermes, OpenClaw, Kilo Code, Paperclip avec une clé API ; peut s'emballer. Local ou serveur : le matériel, logiciel et modèle ouvert gratuits mais PC, carte graphique et électricité à payer ; un VPS pour un agent coûte quelques euros par mois ; Ollama, LM Studio ; confidentialité maximale.](images/combien-coute-une-ia-abonnements-api/schema-quatre-facons-payer.svg){ loading=lazy }
/// caption
Les quatre façons de payer une IA (prix indicatifs, décembre 2026).
///

## L'offre gratuite : idéale pour découvrir

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous pouvez utiliser Claude, ChatGPT et Gemini gratuitement. Mais il y a un "mais". »
- « Ce que la version gratuite de ChatGPT ne vous dit pas. »
Message clé : Les versions gratuites suffisent pour découvrir, mais elles limitent le nombre de messages, les fonctions et parfois la qualité du modèle.
-->

Tous les grands chatbots ont une **offre gratuite** : ChatGPT, Claude, Gemini, Vibe. Certains agents aussi : **Google Antigravity** est utilisable gratuitement avec des limites hebdomadaires, et **Codex** est inclus, avec des limites, jusque dans l'offre gratuite de ChatGPT.

Ce que l'on perd en général avec le gratuit :

- un **nombre limité de messages** (au-delà, il faut attendre quelques heures) ;
- l'accès aux **modèles les plus puissants** réduit ou absent ;
- des **fonctions avancées** absentes ou très limitées (agents, recherche approfondie, génération de vidéos, connecteurs) ;
- parfois, l'utilisation de vos conversations pour **améliorer les modèles** par défaut (option désactivable dans les paramètres ; c'est souvent aussi le cas des abonnements individuels payants).

!!! tip "Conseil"
    Testez les offres gratuites de **plusieurs** chatbots avant de payer quoi que ce soit. Vous verrez vite celui dont le style vous convient le mieux.

## Les abonnements : un prix fixe chaque mois

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 20 € par mois pour une IA : est-ce que ça vaut le coup ? »
- « Plus, Pro, Max, Ultra : ce qui change vraiment entre les offres. »
- « L'abonnement à 200 € par mois, c'est pour qui ? »
Message clé : L'abonnement donne un prix fixe et prévisible ; l'offre à environ 20 €/mois suffit à la grande majorité des débutants.
-->

L'**abonnement** est le modèle le plus simple : un **prix fixe par mois**, et le droit d'utiliser le produit dans la limite d'un **quota d'usage**. C'est la formule la plus adaptée au grand public, car **la facture ne peut pas s'envoler**.

On trouve en général trois niveaux :

| Niveau | Prix indicatif | Pour qui ? |
|---|---|---|
| **Entrée de gamme** | environ 8 à 15 €/mois | Usage régulier mais léger |
| **Standard** | environ 20 à 25 €/mois | La plupart des utilisateurs, y compris pour débuter avec les agents |
| **Intensif** | environ 100 à 220 €/mois (jusqu'à 500 $ pour le palier le plus élevé de ChatGPT Pro) | Usage professionnel quotidien, agents qui travaillent des heures |

Les offres **professionnelles** (Team, Business, Enterprise) sont facturées **par utilisateur** et ajoutent des garanties : gestion des comptes, confidentialité contractuelle, administration centralisée.

### Que comprennent les abonnements ?

Point important : un abonnement à un chatbot donne souvent accès, **sans surcoût**, aux agents du même fournisseur :

- un abonnement **Claude** (Pro, Max…) inclut **Claude Code** et donne accès à **Claude Duet**, disponible en France (consultez le site officiel pour les offres concernées) ;
- un abonnement **ChatGPT** inclut **Codex** et donne accès aux **ChatGPT Dots**, disponibles en France (consultez le site officiel pour les offres concernées) ;
- un abonnement **Google AI Pro** augmente les limites dans **Antigravity**.

Ce qui change d'un niveau à l'autre, c'est surtout **la quantité d'usage** (combien de messages ou de travail d'agent avant d'atteindre la limite) et l'accès aux fonctions les plus récentes.

## Les prix des principaux outils (décembre 2026)

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Claude, ChatGPT, Gemini, Vibe : combien ça coûte vraiment ? Le comparatif. »
- « Le tableau des prix de l'IA à enregistrer. »
Message clé : Les offres standard des grands chatbots tournent toutes autour de 20 €/mois, avec des paliers intensifs d'environ 100 à 220 €/mois, voire 500 $.
-->

!!! warning "Prix indicatifs"
    Relevés en décembre 2026, souvent par des sources tierces. Les prix en dollars s'entendent en général **hors taxes** : en France, la TVA s'ajoute. Les prix en euros affichés pour la France sont en général **TTC** (TVA comprise). S'abonner depuis la boutique d'applications d'un téléphone peut coûter **plus cher** que sur le site web.

=== "ChatGPT (OpenAI)"

    | Offre | Prix indicatif | À retenir |
    |---|---|---|
    | Gratuit | 0 € | Limité, inclut un accès limité à Codex |
    | Go | environ 8 €/mois | Limites plus hautes que le gratuit |
    | Plus | environ 23 €/mois | L'offre standard, avec Codex Cloud |
    | Pro | à partir d'environ 100 €/mois, puis paliers à 200 et 500 $ | Trois paliers, pour un usage intensif |
    | Business | environ 25 $ par utilisateur et par mois (20 $ en annuel) | Pour les équipes |

=== "Claude (Anthropic)"

    | Offre | Prix indicatif | À retenir |
    |---|---|---|
    | Gratuit | 0 € | Limité |
    | Pro | environ 20 $/mois (moins cher en annuel) | L'offre standard, avec Claude Code |
    | Max | environ 100 $/mois | Environ 5 fois l'usage de Pro |
    | Ultra | environ 200 $/mois | Usage très intensif, au-delà de Max |
    | Team / Enterprise | par utilisateur | Pour les équipes et les entreprises |

=== "Gemini (Google)"

    | Offre | Prix indicatif | À retenir |
    |---|---|---|
    | Gratuit | 0 € | Limité ; Antigravity utilisable avec des limites hebdomadaires |
    | Google AI Plus | 4,99 €/mois | Entrée de gamme |
    | Google AI Pro | 21,99 €/mois | L'offre standard ; limites plus hautes dans Antigravity ; stockage Google One inclus |
    | Google AI Ultra | 99,99 € ou 219,99 €/mois (deux paliers) | Usage intensif |

=== "Vibe, ex-Le Chat (Mistral AI)"

    | Offre | Prix indicatif | À retenir |
    |---|---|---|
    | Gratuit | 0 € | Déjà généreux |
    | Pro | environ 15 €/mois hors taxes (17,99 € TTC en France) | L'offre standard, moins chère que chez les concurrents ; limites plus hautes, fonctions avancées |
    | Team / Enterprise | par utilisateur | Pour les équipes |

=== "Outils open source"

    | Outil | Prix du logiciel | Ce qu'il faut payer à côté |
    |---|---|---|
    | Hermes Agent, OpenClaw | Gratuit | Un serveur (ou votre PC) + le modèle (API ou local) |
    | Kilo Code, Cline, OpenCode | Gratuit | Le modèle (API, crédits ou local) |
    | Multica, Paperclip | Gratuit en auto-hébergement | Un serveur + les agents qu'ils pilotent |
    | Ollama, LM Studio | Gratuit | Le matériel et l'électricité |

## Le paiement à l'usage : payer « au token »

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Avec une API, vous ne payez pas un abonnement. Vous payez chaque mot. Littéralement. »
- « Résumer un mail avec une IA coûte… un centime. Faire travailler un agent une heure ? Beaucoup plus. »
- « API : le mot qui fait peur, expliqué en 30 secondes. »
Message clé : Avec une API, on paie exactement ce que l'on consomme, en tokens : c'est souple et économique pour un petit usage, mais la facture peut grimper vite avec les agents.
-->

### L'API, c'est quoi ?

Une **API** (*Application Programming Interface*, interface de programmation) est une **porte d'entrée pour les programmes**. Au lieu de taper dans l'application ChatGPT, un **logiciel** (un agent comme Hermes, un outil comme Kilo Code, un site web…) envoie directement ses demandes au modèle, et reçoit les réponses.

Pour utiliser une API, il faut une **clé API** : une longue suite de caractères secrète, qui identifie votre compte et **sert à vous facturer**. On la crée sur la console du fournisseur (Anthropic, OpenAI, Google AI Studio, Mistral…) ou d'un intermédiaire.

!!! info "Analogie"
    L'abonnement, c'est un forfait téléphonique « illimité » (avec une limite raisonnable). L'API, c'est le paiement à la minute : idéal si vous appelez peu, ruineux si vous laissez la ligne ouverte toute la nuit.

### Comment se calcule la facture

Avec une API, vous payez **le nombre de tokens** (les petits morceaux de texte expliqués dans [Comprendre l'IA générative](comprendre-ia-generative-llm.md)) :

- les tokens **envoyés** au modèle (votre demande, l'historique, les documents) : le prix **d'entrée** ;
- les tokens **produits** par le modèle (sa réponse) : le prix **de sortie**, en général plusieurs fois plus cher.

Les prix sont affichés **par million de tokens**. Selon les modèles, ils vont de **quelques centimes** (petits modèles rapides) à **plusieurs dizaines de dollars** par million (modèles les plus puissants).

![Exemple avec un modèle fictif facturé 3 dollars par million de tokens envoyés et 15 dollars par million de tokens produits. Formule : prix égal tokens envoyés fois prix d'entrée plus tokens produits fois prix de sortie. Résumer un mail : 2 000 tokens envoyés et 500 produits, environ 0,014 dollar. Une heure d'agent, qui relit tout le contexte à chaque étape : 2 millions de tokens envoyés et 100 000 produits, environ 7,50 dollars, plus de 500 fois plus cher que le mail.](images/combien-coute-une-ia-abonnements-api/schema-tokens-facture.svg){ loading=lazy }
/// caption
Une question isolée ne coûte presque rien ; un agent qui travaille longtemps consomme beaucoup plus.
///

### Pourquoi les agents consomment autant

Un agent travaille **en boucle** : à chaque étape (lire un fichier, lancer une commande, vérifier le résultat), il **renvoie au modèle tout le contexte** accumulé pour décider de la suite. Une tâche de 50 étapes peut donc faire relire 50 fois les mêmes milliers de tokens.

Les fournisseurs ont mis en place des mécanismes pour réduire ce coût (la **mise en cache** des textes déjà envoyés, facturée beaucoup moins cher), mais un agent reste **bien plus gourmand** qu'une simple question.

## Abonnement ou API : que choisir ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Abonnement ou clé API ? La réponse dépend d'une seule question. »
- « Pour un débutant, l'API est presque toujours le mauvais choix. Voici pourquoi. »
Message clé : Pour un usage personnel, l'abonnement est plus simple et plus sûr ; l'API est utile pour brancher des outils open source ou pour des usages ponctuels et automatisés.
-->

| Situation | Choix conseillé |
|---|---|
| Vous discutez avec une IA tous les jours | **Abonnement** standard |
| Vous voulez essayer Claude Code, Codex ou Antigravity | **Abonnement** (ou offre gratuite pour Antigravity) |
| Vous installez un agent open source (Hermes, OpenClaw, Kilo Code) | **API** avec limite de dépense, ou modèle local |
| Vous automatisez une petite tâche (trier 20 mails par jour) | **API** : quelques centimes par jour avec un petit modèle |
| Vous faites travailler des agents des heures chaque jour | **Abonnement intensif** (souvent plus rentable que l'API) |

!!! note "Les abonnements utilisables dans d'autres outils"
    Certains outils tiers permettent de se connecter avec un abonnement existant plutôt qu'avec une clé API. Les règles varient selon les fournisseurs et changent souvent : vérifiez les conditions d'utilisation avant de le faire.

### Les intermédiaires : OpenRouter et compagnie

Des services comme **OpenRouter** donnent accès, avec **une seule clé API** et un seul crédit prépayé, à des centaines de modèles de fournisseurs différents (Anthropic, OpenAI, Google, Mistral, modèles ouverts…), moyennant une petite commission sur les crédits achetés. C'est pratique pour tester plusieurs modèles dans un agent open source sans créer dix comptes. Le wiki présente aussi une solution auto-hébergée du même genre : [Déployer un proxy IA unifié avec LiteLLM](../../ia/deployer-proxy-ia-unifie-litellm-docker.md).

## Le local et le serveur : payer le matériel

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Une IA gratuite à vie ? Oui… si vous avez le bon ordinateur. »
- « Mon agent IA me coûte 5 € par mois. Voilà comment. »
Message clé : Les logiciels et modèles ouverts sont gratuits, mais il faut payer la machine qui les fait tourner : un petit VPS pour un agent, un PC puissant pour un modèle local.
-->

### Faire tourner un modèle chez soi

Avec **Ollama** ou **LM Studio** et un **modèle ouvert**, il n'y a ni abonnement ni facture au token. Les coûts sont ailleurs :

- **le matériel** : un PC récent suffit pour de petits modèles ; pour des modèles plus capables, il faut une **carte graphique** avec beaucoup de mémoire vidéo, ou un ordinateur avec beaucoup de mémoire unifiée (comme certains Mac) ;
- **l'électricité** : une carte graphique qui calcule consomme de l'énergie ;
- **votre temps** : installation, mises à jour, réglages.

Pour un usage léger, c'est rarement plus économique qu'un abonnement. C'est surtout intéressant pour la **confidentialité** et l'**indépendance**. Voir [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md).

### Louer un serveur pour un agent

Un agent comme **Hermes** ou **OpenClaw** n'a pas besoin d'un serveur puissant s'il utilise un modèle **à distance** (via une API) : un **petit VPS à quelques euros par mois** suffit pour qu'il tourne 24 h/24. Le budget total est alors :

> **prix du VPS** (quelques €/mois) **+ consommation du modèle** (API, de quelques euros à beaucoup plus selon l'usage)

## Les pièges à éviter

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Il s'est réveillé avec une facture de 300 € à cause de son agent IA. Voici comment l'éviter. »
- « 5 erreurs qui coûtent cher quand on débute avec l'IA. »
- « Votre clé API, c'est votre carte bancaire. Ne la montrez à personne. »
Message clé : Fixez toujours une limite de dépense, protégez vos clés API et ne cumulez pas les abonnements inutiles.
-->

### La facture API qui s'emballe

Un agent mal réglé peut tourner en rond (répéter la même action en boucle) ou traiter beaucoup plus de données que prévu. Avec une API, **chaque tour de boucle se paie**.

!!! danger "Règle d'or"
    Sur la console de chaque fournisseur d'API, **définissez une limite de dépense mensuelle** et une **alerte par e-mail**. Préférez les **crédits prépayés**, sans recharge automatique : quand ils sont épuisés, tout s'arrête, sans mauvaise surprise.

### La clé API qui fuit

Une clé API permet de **consommer à vos frais**. Si elle est publiée par erreur (dans un fichier partagé, sur GitHub, dans une capture d'écran), quelqu'un peut l'utiliser et vider votre crédit. Les bonnes pratiques, y compris la possibilité de laisser un agent utiliser une clé **sans jamais la voir**, sont expliquées dans [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).

### Les limites d'usage des abonnements

Un abonnement n'est jamais vraiment illimité. La plupart des offres ont des **limites par période** (par exemple sur quelques heures, et sur la semaine). Quand vous les atteignez, il faut attendre ou passer à l'offre supérieure. Les agents, très gourmands, atteignent ces limites bien plus vite qu'une simple discussion.

### Le cumul d'abonnements

Il est tentant de s'abonner à ChatGPT, Claude, Gemini et Vibe à la fois. Pour débuter, **un seul abonnement standard** suffit largement ; utilisez les offres gratuites des autres pour comparer.

### Les prix en dollars et la TVA

Beaucoup de prix sont affichés **en dollars et hors taxes**. En France, la TVA (20 %) s'ajoute (un abonnement à 20 $ HT revient donc à 24 $ TTC), et, si vous payez en dollars, le taux de change fait varier le montant prélevé.

## Débuter sans se ruiner

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le plan pour débuter en IA avec 0 €, puis 20 € par mois. »
- « Vous n'avez pas besoin de payer 200 € par mois pour apprendre l'IA. »
Message clé : On peut apprendre l'essentiel gratuitement, puis passer à un seul abonnement standard quand on utilise l'IA tous les jours.
-->

Une progression raisonnable :

1. **0 €** : testez les offres gratuites de ChatGPT, Claude, Gemini et Vibe. Installez **Antigravity** (gratuit avec limites) pour découvrir les agents.
2. **Environ 20 €/mois** : choisissez **un** abonnement standard (Claude Pro, ChatGPT Plus ou Google AI Pro). Il inclut un agent de code (Claude Code, Codex ou des limites plus hautes dans Antigravity).
3. **Quelques euros de plus** : si vous voulez un assistant permanent, louez un petit VPS pour **Hermes** ou **OpenClaw**, avec une clé API plafonnée à quelques euros par mois pour commencer.
4. **Plus tard** : passez à une offre intensive seulement si vous atteignez **régulièrement** les limites de l'offre standard.

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Le prix de l'IA résumé en un tableau. »
- « Gratuit, abonnement, API, local : la fiche à garder. »
Message clé : Gratuit pour découvrir, abonnement pour l'usage quotidien, API pour brancher des outils (avec une limite de dépense), local pour la confidentialité.
-->

| Façon de payer | Combien (indicatif, décembre 2026) | Pour qui | Attention à |
|---|---|---|---|
| **Gratuit** | 0 € | Découvrir | Limites de messages et de fonctions |
| **Abonnement standard** | environ 20 à 25 €/mois | La plupart des gens | Limites d'usage par période |
| **Abonnement intensif** | environ 100 à 220 €/mois (jusqu'à 500 $) | Usage pro quotidien, agents | Ne le prendre que si nécessaire |
| **API (au token)** | quelques centimes à beaucoup plus | Agents open source, automatisations | Fixer une limite de dépense, protéger la clé |
| **Local** | Matériel + électricité | Confidentialité, indépendance | PC puissant pour les bons modèles |
| **VPS pour un agent** | quelques €/mois + modèle | Assistant permanent | Sécuriser le serveur |

## Glossaire

Abonnement
:   Paiement d'un prix fixe chaque mois pour utiliser un service dans la limite d'un quota d'usage.

API (interface de programmation)
:   Porte d'entrée qui permet à un programme d'utiliser un service (ici, un modèle d'IA) sans passer par l'application.

Clé API
:   Code secret qui identifie votre compte auprès d'une API et sert à vous facturer.

Paiement à l'usage
:   Facturation selon la consommation réelle (ici, le nombre de tokens).

Tokens d'entrée / de sortie
:   Tokens envoyés au modèle (entrée) et tokens produits par le modèle (sortie), facturés à des prix différents.

Mise en cache
:   Mécanisme qui évite de refacturer au prix fort un texte déjà envoyé au modèle.

Limite de dépense
:   Plafond de consommation fixé sur la console d'un fournisseur d'API pour éviter les mauvaises surprises.

OpenRouter
:   Service intermédiaire qui donne accès à des centaines de modèles avec une seule clé API.

Retrouvez les principaux termes du parcours dans [le glossaire complet](glossaire-ia.md).

## Questions de révision

1. Quelles sont les quatre façons de payer une IA ?
2. Pourquoi un agent coûte-t-il beaucoup plus cher en API qu'une simple question ?
3. Vous débutez et voulez essayer un agent de code sans rien payer. Quelle solution est citée dans cet article ?
4. Quelle est la première chose à faire après avoir créé une clé API ?
5. Un abonnement Claude Pro donne-t-il accès à Claude Code ?

??? success "Corrigé"
    1. **Gratuit**, **abonnement**, **paiement à l'usage via une API** (au token), et **exécution locale** ou sur son propre serveur (on paie alors le matériel).
    2. Parce qu'il travaille **en boucle** et **renvoie tout le contexte** au modèle à chaque étape : les tokens consommés s'additionnent très vite.
    3. **Google Antigravity**, utilisable gratuitement avec des limites hebdomadaires (Codex est aussi inclus, avec des limites, dans l'offre gratuite de ChatGPT).
    4. **Définir une limite de dépense** (et une alerte) sur la console du fournisseur, et ranger la clé en lieu sûr.
    5. **Oui** : Claude Code est inclus dans les abonnements payants Claude (Pro, Max…), dans la limite des quotas d'usage.

## Ressources

- [Tarifs de ChatGPT](https://chatgpt.com/pricing) — Page officielle des offres ChatGPT
- [Tarifs de Claude](https://claude.com/pricing) — Page officielle des offres Claude
- [Abonnements Google AI](https://gemini.google/fr/subscriptions/) — Page officielle des offres Gemini et Google AI
- [Tarifs de Mistral AI](https://mistral.ai/fr/pricing) — Offres Vibe et prix de l'API Mistral
- [Tarifs de l'API Anthropic](https://claude.com/pricing#api) — Prix par million de tokens des modèles Claude
- [Tarifs de l'API OpenAI](https://openai.com/api/pricing/) — Prix par million de tokens des modèles d'OpenAI
- [OpenRouter](https://openrouter.ai/models) — Catalogue de modèles et prix comparés
