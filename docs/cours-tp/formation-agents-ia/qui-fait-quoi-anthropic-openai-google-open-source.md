---
title: "Qui fait quoi en IA : Anthropic, OpenAI, Google, Mistral et l'open source"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - anthropic
  - openai
  - google
  - open-source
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

# Qui fait quoi en IA ?

!!! abstract "Résumé"
    ChatGPT, Claude, Gemini, Codex, Antigravity, Hermes, Multica… Derrière ces noms se cachent quelques grandes entreprises et une multitude de projets **open source**. Cet article présente les principaux acteurs (Anthropic, OpenAI, Google, Mistral AI), leurs produits rangés par famille d'IA, et ce que veut dire « open source » quand on parle d'IA.

    À la fin, vous saurez à qui appartient chaque outil cité dans ce parcours, et lesquels peuvent être installés et hébergés chez vous.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 20 min de lecture |
| Module | Les bases de l'IA du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Installer l'application Claude, l'application ChatGPT et l'application Gemini sur Windows et sur téléphone
- Installer Vibe (ex-Le Chat, de Mistral AI) et comparer les réponses des quatre chatbots à une même question
- Explorer un dépôt GitHub open source (Hermes Agent, OpenClaw, Kilo Code) : lire le README, la licence, les étoiles
-->

---

## La carte des acteurs en un coup d'œil

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT, Claude, Gemini, Codex, Antigravity… Qui fabrique quoi ? Je vous fais la carte en 60 secondes. »
- « Trois géants américains, un champion français, et une armée de projets open source. »
- « Vous pensez que Codex appartient à Google ? Perdu. »
Message clé : Quatre grandes entreprises (Anthropic, OpenAI, Google, Mistral AI) et une communauté open source se partagent les outils d'IA présentés dans ce parcours.
-->

Le monde de l'IA générative évolue chaque semaine, mais les grands acteurs sont assez stables. Le tableau ci-dessous range leurs produits phares selon les quatre familles d'IA présentées dans ce parcours.

![Tableau croisé : en colonnes les quatre familles d'IA (chatbot, agent avec harness, agent proactif, équipe d'agents), en lignes les acteurs. Anthropic : Claude, Claude Code, Claude Duet. OpenAI : ChatGPT, Codex, ChatGPT Dots. Google : Gemini, Antigravity et Antigravity CLI. Mistral AI : Vibe (mode Chat), Vibe (mode Code). Open source : Open WebUI et AnythingLLM, Kilo Code, Cline et OpenCode, Hermes et OpenClaw, Multica et Paperclip.](images/qui-fait-quoi-anthropic-openai-google-open-source/schema-carte-acteurs.svg){ loading=lazy }
/// caption
Les principaux produits de chaque acteur, rangés par famille d'IA (décembre 2026).
///

| Famille | Anthropic | OpenAI | Google | Mistral AI | Open source |
|---|---|---|---|---|---|
| **Chatbot** | Claude | ChatGPT | Gemini | Vibe (mode Chat) | Open WebUI, AnythingLLM |
| **Agent avec harness** | Claude Code | Codex | Antigravity (et Antigravity CLI) | Vibe (mode Code) | Kilo Code, Cline, OpenCode |
| **Agent proactif** | Claude Duet | ChatGPT Dots | — | — | Hermes Agent, OpenClaw |
| **Équipe d'agents** | — | — | — | — | Multica, Paperclip |

!!! info "« Open source » au sens large"
    Dans ce tableau, la colonne « Open source » regroupe les logiciels dont le **code est public** et gratuit à installer. Deux d'entre eux ont toutefois une licence avec des restrictions : **Open WebUI** (au-delà de 50 utilisateurs, interdiction de retirer son nom et son logo sans licence entreprise) et **Multica** (interdiction de le proposer comme service en ligne à d'autres sans licence commerciale). Ce ne sont donc pas des logiciels open source au sens strict, même s'ils restent gratuits pour un usage personnel ou pour votre propre organisation.

Les familles elles-mêmes sont expliquées dans [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md), [Les agents IA avec harness](agents-ia-harness-claude-code-codex-antigravity.md), [Les agents autonomes et proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md) et [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

!!! note "Un tableau qui bouge"
    Une case vide ne veut pas dire que l'entreprise ne fait rien dans ce domaine : elle n'a simplement pas de produit grand public phare dans cette famille en décembre 2026. Les grandes entreprises proposent aussi des outils pour que les développeurs construisent leurs propres agents.

## Anthropic : Claude, Claude Code et Claude Duet

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Claude n'est pas un prénom. C'est le produit phare d'une entreprise que vous ne connaissez peut-être pas. »
- « Anthropic : l'entreprise fondée par d'anciens d'OpenAI qui a inventé Claude Code. »
- « Trois produits, un seul cerveau : voici la famille Claude. »
Message clé : Anthropic est une entreprise américaine qui fabrique les modèles Claude et les produits Claude, Claude Code et Claude Duet.
-->

**Anthropic** est une entreprise américaine fondée en 2021 par d'anciens membres d'OpenAI. Elle met particulièrement en avant la **sécurité** de l'IA.

| Ce qu'elle fabrique | Nom | Famille |
|---|---|---|
| Les **modèles** | Claude (gammes Opus, Sonnet, Haiku) | Le « cerveau » |
| Le **chatbot** | Claude (web, mobile, Windows, Mac) | [Chatbot](chatbots-ia-chatgpt-claude-gemini.md) |
| L'**agent de code** | Claude Code (terminal, VS Code, application, web) | [Agent avec harness](agents-ia-harness-claude-code-codex-antigravity.md) |
| L'**agent proactif** | Claude Duet | [Agent proactif](agents-ia-autonomes-proactifs-hermes-duet-dots.md) |

Anthropic est aussi à l'origine de deux standards ouverts, aujourd'hui repris par de nombreux agents, y compris ceux d'autres entreprises :

- le **MCP** (*Model Context Protocol*), qui permet de brancher un agent sur vos applications (voir [Connecter un agent à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md)) ;
- les **skills** (compétences), des fiches de savoir-faire que l'agent charge quand il en a besoin (voir [Les skills des agents IA](skills-agents-ia.md)).

!!! note "Claude Duet en France"
    **Claude Duet** est sorti de préversion le 10 décembre 2026 et il est **disponible en France**. Les abonnements qui y donnent accès peuvent évoluer : vérifiez-les sur le [site officiel de Claude](https://claude.com/).

## OpenAI : ChatGPT, Codex et les Dots

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT, c'est l'arbre. Voici la forêt qu'OpenAI a plantée derrière. »
- « OpenAI ne fait pas que ChatGPT. Et ses autres produits sont peut-être plus impressionnants. »
- « GPT, ChatGPT, Codex, Dots : on remet de l'ordre. »
Message clé : OpenAI est l'entreprise américaine derrière les modèles GPT et les produits ChatGPT, Codex et ChatGPT Dots.
-->

**OpenAI** est une entreprise américaine fondée en 2015. C'est elle qui a fait connaître l'IA générative au grand public avec **ChatGPT**, lancé fin 2022. Elle travaille en partenariat étroit avec Microsoft.

| Ce qu'elle fabrique | Nom | Famille |
|---|---|---|
| Les **modèles** | GPT (et des modèles ouverts « gpt-oss ») | Le « cerveau » |
| Le **chatbot** | ChatGPT (web, mobile, Windows, Mac) | [Chatbot](chatbots-ia-chatgpt-claude-gemini.md) |
| L'**agent de code** | Codex (terminal, extension d'éditeur, application, cloud) | [Agent avec harness](agents-ia-harness-claude-code-codex-antigravity.md) |
| Les **agents proactifs** | ChatGPT Dots | [Agent proactif](agents-ia-autonomes-proactifs-hermes-duet-dots.md) |

!!! note "Les Dots en France"
    Les **ChatGPT Dots**, lancés le 29 septembre 2026, sont **disponibles en France** depuis le 2 décembre 2026. Vérifiez sur le [site officiel de ChatGPT](https://chatgpt.com/) quelles offres y donnent accès. Certaines fonctions restent pour l'instant réservées aux États-Unis, comme le paiement automatisé. Les « appels » avec un Dot sont des **conversations vocales en temps réel**, comme au téléphone, mais ce ne sont pas de vrais appels téléphoniques.

## Google : Gemini et Antigravity

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Google a un avantage que personne d'autre n'a : votre Gmail, votre Drive et votre Android. »
- « Antigravity : le nom bizarre de l'outil de Google pour faire coder des agents à votre place. »
- « Gemini, c'est le nouveau nom de Bard. Et c'est devenu bien plus que ça. »
Message clé : Google fabrique les modèles Gemini, le chatbot Gemini intégré à tout son écosystème, et Antigravity, sa plateforme d'agents de développement.
-->

**Google** (groupe Alphabet) développe ses modèles d'IA principalement au sein de **Google DeepMind**. Son atout : l'intégration avec les services que des milliards de personnes utilisent déjà (Gmail, Google Drive, Android, Chrome, YouTube).

| Ce qu'elle fabrique | Nom | Famille |
|---|---|---|
| Les **modèles** | Gemini (et les modèles ouverts Gemma) | Le « cerveau » |
| Le **chatbot** | Gemini (web, mobile, intégré à Android et Google Workspace) | [Chatbot](chatbots-ia-chatgpt-claude-gemini.md) |
| Les **agents de code** | Google Antigravity (application de bureau, et Antigravity CLI dans le terminal, qui remplace Gemini CLI pour les particuliers depuis juin 2026) | [Agent avec harness](agents-ia-harness-claude-code-codex-antigravity.md) |

**Antigravity** est une plateforme de développement pensée « agents d'abord » : un éditeur de code, un navigateur que l'agent sait piloter, et un gestionnaire pour lancer et surveiller plusieurs agents en parallèle. Elle s'installe sur Windows, Mac et Linux.

!!! tip "Pour aller plus loin"
    Google propose aussi des outils de génération d'images (Nano Banana) et de vidéos (Veo), ainsi que **NotebookLM**, un assistant spécialisé dans l'étude de vos propres documents.

## Mistral AI : le champion français

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Il existe un ChatGPT français. Et il s'appelle… Vibe. »
- « Mistral AI : la start-up parisienne qui tient tête aux géants américains. »
- « Vous cherchez une IA européenne ? Commencez par celle-ci. »
Message clé : Mistral AI est une entreprise française qui propose le chatbot Vibe et des modèles, dont beaucoup sont ouverts.
-->

**Mistral AI** est une entreprise française fondée en 2023 à Paris. Elle est souvent mise en avant par les entreprises et administrations européennes qui veulent limiter leur dépendance aux acteurs américains.

| Ce qu'elle fabrique | Nom | Famille |
|---|---|---|
| Les **modèles** | Mistral (beaucoup sont ouverts et téléchargeables) | Le « cerveau » |
| Le **chatbot** | Vibe (web, mobile), mode Chat, avec mémoire, connecteurs et un mode Work pour les tâches en plusieurs étapes | [Chatbot](chatbots-ia-chatgpt-claude-gemini.md) |
| L'**agent de code** | Vibe (mode Code) | [Agent avec harness](agents-ia-harness-claude-code-codex-antigravity.md) |

Le chatbot de Mistral s'appelait **Le Chat** jusqu'au 28 mai 2026, date à laquelle il est devenu **Vibe** : une seule application avec trois modes, **Chat** (l'ancien Le Chat), **Work** (des tâches en plusieurs étapes dans vos applications) et **Code** (l'agent de code). Il dispose d'une **mémoire** et de plus d'une centaine de **connecteurs** vers des outils professionnels (basés sur le protocole MCP), et ses agents de code peuvent travailler **à distance**, dans le cloud de Mistral.

## Les autres grands noms à connaître

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Copilot, Meta AI, Grok, DeepSeek, Perplexity : qui sont-ils et faut-il s'y intéresser ? »
- « Le Copilot de Microsoft… tourne en partie avec les modèles d'OpenAI. »
Message clé : D'autres acteurs (Microsoft, Meta, xAI, DeepSeek, Alibaba, Perplexity) proposent leurs propres chatbots ou modèles, souvent en s'appuyant sur les mêmes principes.
-->

Ce parcours se concentre sur Anthropic, OpenAI, Google, Mistral et l'open source, mais vous croiserez d'autres noms :

| Acteur | Pays | Ce qu'il propose |
|---|---|---|
| **Microsoft** | États-Unis | Copilot (intégré à Windows et Microsoft 365), GitHub Copilot pour le code ; utilise notamment des modèles d'OpenAI |
| **Meta** | États-Unis | Meta AI (dans WhatsApp, Instagram, Facebook) et les modèles ouverts Llama |
| **xAI** | États-Unis | Le chatbot Grok, intégré au réseau X |
| **Perplexity** | États-Unis | Un moteur de réponse qui cite ses sources |
| **DeepSeek** | Chine | Des modèles ouverts très performants et peu coûteux |
| **Alibaba** | Chine | Les modèles ouverts Qwen |

!!! tip "Pour aller plus loin"
    Pour comparer les modèles entre eux, des classements publics comme **Arena** (anciennement LMArena, votes des internautes) ou **Artificial Analysis** (tests de performance et de prix) sont régulièrement mis à jour.

## Open source : de quoi parle-t-on ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Open source ne veut pas dire gratuit. Ni forcément "fait par des amateurs". »
- « Certains des meilleurs agents IA de 2026 ne viennent d'aucune grande entreprise. »
- « Hermes, OpenClaw, Multica, Paperclip : ces noms ne vous disent rien ? Ils devraient. »
Message clé : Un logiciel open source a un code public, que chacun peut lire, modifier, installer et héberger chez soi.
-->

Un logiciel est **open source** (« à code source ouvert ») quand son **code** (la recette qui le fait fonctionner) est **public** : n'importe qui peut le lire, le vérifier, le modifier, l'installer et l'héberger sur sa propre machine, en respectant sa **licence**.

La plupart des projets open source sont publiés sur **GitHub**, un site qui héberge du code. Les licences les plus courantes dans le monde des agents IA sont la licence **MIT** et la licence **Apache 2.0**, très permissives : vous pouvez utiliser le logiciel librement, y compris pour un usage commercial.

!!! info "Analogie"
    Un logiciel fermé, c'est un plat acheté chez le traiteur : vous le mangez, mais la recette reste secrète. Un logiciel open source, c'est une recette publiée dans un livre : vous pouvez la suivre chez vous, l'adapter, la partager.

### Open source ne veut pas dire gratuit à l'usage

Le **logiciel** est en général gratuit, mais son **utilisation** peut coûter de l'argent :

- il faut une **machine** pour le faire tourner (votre PC ou un serveur loué) ;
- s'il utilise un modèle fermé (Claude, GPT, Gemini), il faut payer ce modèle, souvent à l'usage via une **clé API**.

Voir [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md) et [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md).

## L'open source en IA : trois choses différentes

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Quand on dit "IA open source", on peut parler de trois choses complètement différentes. »
- « Un agent open source peut utiliser Claude ou ChatGPT. Si si. »
Message clé : L'open source en IA regroupe des modèles téléchargeables, des logiciels d'agents et des orchestrateurs d'équipes d'agents, que l'on peut combiner librement.
-->

![Trois colonnes. Modèles ouverts, le cerveau téléchargeable : Llama (Meta), Mistral (Mistral AI), Qwen (Alibaba), DeepSeek, Gemma (Google), gpt-oss (OpenAI). Agents open source, le logiciel qui agit : Hermes Agent (Nous Research), OpenClaw (fondation), Kilo Code, Cline, OpenCode. Orchestrateurs, le chef d'équipe des agents : Multica, Paperclip, qui pilotent des agents existants. En bas : pour faire tourner un modèle ouvert chez vous, Ollama, LM Studio, Open WebUI ; un agent open source peut utiliser un modèle fermé via une clé API.](images/qui-fait-quoi-anthropic-openai-google-open-source/schema-paysage-open-source.svg){ loading=lazy }
/// caption
Modèles, agents, orchestrateurs : trois couches open source que l'on peut combiner.
///

### Les modèles ouverts

Ce sont des **cerveaux téléchargeables**. On peut les faire tourner sur son propre ordinateur ou son serveur, sans envoyer ses données à une entreprise. Exemples : **Llama** (Meta), une partie des modèles **Mistral** (Mistral AI), **Qwen** (Alibaba), **DeepSeek**, **Gemma** (Google), **gpt-oss** (OpenAI).

La différence entre modèle ouvert et modèle fermé est détaillée dans [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

### Les agents open source

Ce sont des **logiciels d'agents** que vous installez vous-même :

- **Hermes Agent**, créé par **Nous Research** (un laboratoire de recherche en IA connu pour ses modèles ouverts « Hermes »), publié en février 2026 sous licence MIT. Il s'installe sur votre PC ou sur un serveur, se pilote depuis Telegram, WhatsApp, Discord, etc., et travaille de façon proactive.
- **OpenClaw**, un agent personnel très populaire (licence MIT), géré par une fondation à but non lucratif, l'**OpenClaw Foundation**, soutenue entre autres par OpenAI, GitHub et Nvidia.
- **Kilo Code**, **Cline**, **OpenCode** : des agents de code que l'on installe dans un éditeur comme VS Code ou dans un terminal, et qui acceptent des centaines de modèles différents.

### Les orchestrateurs open source

Ce sont des **chefs d'équipe pour agents** : ils ne contiennent pas d'agent eux-mêmes, mais distribuent le travail à des agents existants (Claude Code, Codex, Hermes, OpenClaw…), suivent leur avancement et demandent votre validation.

- **Multica** : on assigne des tickets à des agents comme à des collègues ; disponible en version hébergée ou à installer soi-même.
- **Paperclip** : on organise des agents en « entreprise » avec un organigramme, des postes, des budgets et des objectifs ; à installer soi-même.

Ils sont présentés dans [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md). Le wiki propose aussi un tutoriel [Déploiement de Paperclip derrière Cosmos Server](../../ia/deploiement-paperclip-dans-cosmos-server.md).

## Fermé ou open source : comment choisir ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT ou un agent open source auto-hébergé ? Voici la vraie question à vous poser. »
- « Le confort d'un côté, le contrôle de l'autre. »
Message clé : Les produits des grandes entreprises sont plus simples à utiliser ; les solutions open source donnent plus de contrôle sur les données et les coûts, en échange d'un peu de technique.
-->

| Critère | Produits des grandes entreprises | Solutions open source |
|---|---|---|
| **Installation** | Aucune : on crée un compte | Il faut installer et entretenir le logiciel |
| **Facilité** | Très simple, pensé pour le grand public | Plus technique, surtout au début |
| **Données** | Stockées chez l'entreprise | Peuvent rester chez vous |
| **Coût** | Version gratuite limitée, puis abonnement mensuel | Logiciel gratuit, mais machine et modèle à payer |
| **Liberté** | Vous utilisez ce que l'entreprise propose | Vous choisissez le modèle, l'hébergement, les règles |
| **Disponibilité** | Parfois limitée selon les pays (certaines fonctions sortent d'abord aux États-Unis) | Fonctionne partout où vous l'installez |

Il n'y a pas de bon ou de mauvais choix : beaucoup de gens combinent les deux, par exemple un abonnement à Claude ou ChatGPT pour discuter, et un agent open source comme Hermes sur un petit serveur pour les tâches automatiques.

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Qui fait quoi en IA : la fiche à enregistrer. »
- « Anthropic, OpenAI, Google, Mistral, open source : le récap en 30 secondes. »
Message clé : Chaque grand acteur a son modèle, son chatbot et son agent de code ; l'open source couvre toutes les familles, jusqu'aux équipes d'agents.
-->

| Acteur | Type | Modèles | Produits phares |
|---|---|---|---|
| Anthropic | Entreprise (États-Unis) | Claude | Claude, Claude Code, Claude Duet |
| OpenAI | Entreprise (États-Unis) | GPT, gpt-oss | ChatGPT, Codex, ChatGPT Dots |
| Google | Entreprise (États-Unis) | Gemini, Gemma | Gemini, Antigravity |
| Mistral AI | Entreprise (France) | Mistral | Vibe (ex-Le Chat), avec ses modes Chat, Work et Code |
| Nous Research | Laboratoire de recherche | Hermes | Hermes Agent (open source) |
| OpenClaw Foundation | Fondation à but non lucratif | — | OpenClaw (open source) |
| Communautés | Open source | — | Kilo Code, Cline, OpenCode, Multica, Paperclip |

## Glossaire

Anthropic
:   Entreprise américaine qui fabrique les modèles et produits Claude.

OpenAI
:   Entreprise américaine qui fabrique les modèles GPT et les produits ChatGPT, Codex et Dots.

Google DeepMind
:   Laboratoire d'IA de Google, qui développe les modèles Gemini.

Mistral AI
:   Entreprise française qui fabrique des modèles d'IA et le chatbot Vibe.

Open source
:   Se dit d'un logiciel dont le code est public et peut être lu, modifié, installé et redistribué selon sa licence.

Licence
:   Contrat qui fixe ce que l'on a le droit de faire avec un logiciel (MIT et Apache 2.0 sont très permissives).

GitHub
:   Site qui héberge le code de millions de projets, dont la plupart des projets open source.

Orchestrateur
:   Logiciel qui distribue le travail entre plusieurs agents, suit leur avancement et centralise les validations.

Retrouvez les principaux termes du parcours dans [le glossaire complet](glossaire-ia.md).

## Questions de révision

1. À quelle entreprise appartiennent Codex, Antigravity et Claude Code ?
2. Claude Duet et ChatGPT Dots appartiennent-ils à la même entreprise ? Dans quelle famille d'IA les range-t-on ?
3. Un logiciel open source est-il forcément gratuit à utiliser ? Expliquez.
4. Quelle est la différence entre un modèle ouvert comme Llama et un agent open source comme Hermes ?
5. Multica et Paperclip contiennent-ils leur propre agent ?

??? success "Corrigé"
    1. Codex : **OpenAI** ; Antigravity : **Google** ; Claude Code : **Anthropic**.
    2. Non : Claude Duet appartient à **Anthropic** et ChatGPT Dots à **OpenAI**. Tous deux sont des **agents proactifs** (agents autonomes qui prennent l'initiative).
    3. Non : le **logiciel** est gratuit, mais il faut une **machine** pour le faire tourner et, souvent, payer le **modèle** qu'il utilise (via une clé API).
    4. Llama est un **modèle** (un cerveau téléchargeable qui produit du texte) ; Hermes est un **logiciel d'agent** qui utilise un modèle (ouvert ou fermé) et lui donne des outils pour agir.
    5. Non : ce sont des **orchestrateurs**. Ils pilotent des agents existants (Claude Code, Codex, Hermes, OpenClaw…).

## Ressources

- [Anthropic](https://www.anthropic.com/) — Site officiel d'Anthropic
- [OpenAI](https://openai.com/fr-FR/) — Site officiel d'OpenAI
- [Google DeepMind — Gemini](https://deepmind.google/models/gemini/) — Présentation des modèles Gemini
- [Google Antigravity](https://antigravity.google/) — Site officiel d'Antigravity
- [Mistral AI](https://mistral.ai/fr) — Site officiel de Mistral AI
- [Hermes Agent](https://hermes-agent.nousresearch.com/) — Site officiel d'Hermes Agent (Nous Research)
- [OpenClaw](https://openclaw.ai/) — Site officiel d'OpenClaw
- [Multica sur GitHub](https://github.com/multica-ai/multica) — Code source de Multica
- [Kilo Code](https://kilo.ai/) — Site officiel de Kilo Code
- [Open Source Initiative](https://opensource.org/licenses) — Liste officielle des licences open source
