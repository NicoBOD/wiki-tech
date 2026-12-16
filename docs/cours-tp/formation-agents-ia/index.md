---
title: "Formation agents IA : des chatbots aux équipes d'agents autonomes"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - cours
difficulty: débutant
os: Indépendant du système (Windows, Mac, Linux, téléphone)
status: publié
---

<!-- ============================================================ -->
<!-- ⚠️ RAPPEL IMPORTANT :                                          -->
<!-- Pensez TOUJOURS à ajouter une entrée dans le fichier d'index  -->
<!-- (index.md) du dossier correspondant (ex: docs/cloud/index.md) -->
<!-- afin de référencer ce nouvel article et permettre aux         -->
<!-- visiteurs de le trouver et de cliquer dessus !                -->
<!-- ============================================================ -->

# Formation agents IA : des chatbots aux équipes d'agents autonomes

!!! abstract "Résumé"
    Cette formation explique, **sans aucun prérequis technique**, ce qui se cache derrière les mots que l'on entend partout : chatbot, agent IA, harness, agent autonome, MCP, skills, clé API… Elle part de ce que vous connaissez peut-être déjà (ChatGPT, Claude, Gemini) pour arriver aux **agents qui travaillent seuls** et aux **équipes d'agents** capables de développer une application ou d'administrer un système informatique.

    À chaque étape, vous saurez **à quelle entreprise appartient** chaque outil (Anthropic, OpenAI, Google, Mistral AI) ou s'il s'agit d'un logiciel **open source** que l'on peut installer chez soi, **où il tourne** (dans le cloud, sur votre PC Windows, sur votre propre serveur) et **ce qu'il peut faire concrètement** pour vous.

| Propriété | Valeur |
|-----------|--------|
| Public | Débutant total, grand public : aucune connaissance technique n'est demandée |
| Durée totale | Environ 6 à 7 h de lecture, questions de révision comprises ; chaque article se lit seul en 15 à 30 min |
| Outils présentés | ChatGPT, Claude, Gemini, Vibe (ex-Le Chat), Claude Code, Codex, Google Antigravity, Kilo Code, Hermes Agent, Claude Duet, ChatGPT Dots, OpenClaw, Multica, Paperclip, OpenBao, Infisical, Skillshare, Obsidian… |
| État des lieux | Décembre 2026 (les offres et les prix évoluent vite) |
| Dernière mise à jour | 2026-12-15 |

---

## Les quatre familles d'IA

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT, Claude Code, Hermes, Multica : ce ne sont pas les mêmes choses. Il existe quatre familles d'IA. »
- « Il y a l'IA qui vous répond, celle qui agit, celle qui prend l'initiative… et celles qui travaillent en équipe. »
- « 90 % des gens ne connaissent que la première marche de l'IA. »
Message clé : Les outils d'IA se rangent en quatre familles, du chatbot qui répond à l'équipe d'agents qui se répartit le travail, avec une autonomie croissante.
-->

Toute la formation s'organise autour d'une idée simple : les outils d'IA se rangent en **quatre familles**, de la moins autonome à la plus autonome.

![Quatre marches qui montent de gauche à droite avec une flèche « autonomie croissante ». Chatbot : il répond (ChatGPT, Claude, Gemini, Vibe). Agent avec harness : il agit sur demande (Claude Code, Codex, Antigravity, Kilo Code). Agent proactif : il prend l'initiative (Hermes, Claude Duet, ChatGPT Dots, OpenClaw). Équipe d'agents : ils se répartissent le travail (Multica, Paperclip).](images/accueil/schema-quatre-familles-ia.svg){ loading=lazy }
/// caption
Les quatre familles d'IA, de « je lui parle » à « ils travaillent en équipe ».
///

| Famille | Ce qu'elle fait | Exemples |
|---|---|---|
| **Chatbot** (agent conversationnel) | Vous lui parlez, il vous répond | ChatGPT, Claude, Gemini, Vibe |
| **Agent avec harness** | Vous lui confiez une tâche, il agit sur vos fichiers et vos outils jusqu'à la terminer | Claude Code, Codex, Google Antigravity, Kilo Code |
| **Agent autonome et proactif** | Il travaille en continu, prend l'initiative et vous propose des actions | Hermes Agent, Claude Duet, ChatGPT Dots, OpenClaw |
| **Équipe d'agents** | Plusieurs agents aux rôles différents se répartissent le travail | Multica, Paperclip |

## Objectifs de la formation

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Ce que vous saurez faire à la fin de cette formation gratuite. »
- « Vous voulez enfin comprendre les agents IA ? Voici le programme. »
Message clé : À la fin du parcours, vous saurez distinguer les familles d'IA, savoir où elles tournent, ce qu'elles peuvent faire et comment les utiliser en sécurité.
-->

À la fin de la formation, vous serez capable de :

- expliquer ce qu'est un **modèle de langage** (LLM), un **prompt**, un **token** et la **fenêtre de contexte** ;
- distinguer un **chatbot**, un **agent avec harness**, un **agent autonome et proactif** et une **équipe d'agents**, et citer des exemples de chaque famille ;
- dire **à quelle entreprise** appartient chaque outil (Anthropic, OpenAI, Google, Mistral AI) ou s'il est **open source** et **auto-hébergeable** ;
- expliquer **où tourne** une IA (cloud du fournisseur, votre PC, votre serveur) et où vont vos données ;
- comprendre **combien coûte** une IA : gratuit, abonnement, paiement à l'usage via une **clé API**, exécution locale ;
- expliquer ce que sont les **skills**, la **mémoire partagée** entre agents et appareils, les connexions **MCP**, **API**, **OAuth** et **CLI** ;
- comprendre comment un agent peut utiliser des **secrets** (mots de passe, clés API) **sans les voir**, grâce à des outils comme **OpenBao** ou **Infisical** ;
- savoir ce qu'un agent peut faire dans un **navigateur web**, et comment il peut travailler **de façon proactive** (briefing du matin, brouillons de mails) ;
- parler à un agent par **message vocal** (WhatsApp, Telegram) ou **de vive voix** ;
- appliquer les **règles de sécurité** essentielles avant de confier une tâche à un agent.

## Le programme

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Cinq modules pour passer de "c'est quoi ChatGPT ?" à "mes agents travaillent pour moi". »
- « Le programme complet de la formation agents IA, en 45 secondes. »
Message clé : La formation est organisée en cinq modules, des bases de l'IA jusqu'à la sécurité, plus un glossaire.
-->

### Module « Les bases de l'IA »

Le vocabulaire et les notions indispensables avant de parler d'agents.

- [Comprendre l'IA générative : modèle, LLM, prompt, token et contexte](comprendre-ia-generative-llm.md)
- [Qui fait quoi en IA : Anthropic, OpenAI, Google, Mistral et l'open source](qui-fait-quoi-anthropic-openai-google-open-source.md)
- [Où tourne une IA : cloud du fournisseur, votre PC Windows ou votre propre serveur](ou-tourne-une-ia-cloud-pc-serveur.md)
- [Combien coûte une IA : gratuit, abonnements, paiement à l'usage (API) et local](combien-coute-une-ia-abonnements-api.md)

### Module « Les familles d'IA »

Les quatre familles, présentées une par une, puis comparées.

- [Les chatbots IA : ChatGPT, Claude, Gemini](chatbots-ia-chatgpt-claude-gemini.md)
- [Les agents IA avec harness : Claude Code, Codex, Antigravity](agents-ia-harness-claude-code-codex-antigravity.md)
- [Les agents autonomes et proactifs : Hermes, Claude Duet, ChatGPT Dots](agents-ia-autonomes-proactifs-hermes-duet-dots.md)
- [Les équipes d'agents IA : Multica, Paperclip](equipes-agents-ia-multica-paperclip.md)
- [Choisir son type d'agent IA](choisir-son-type-agent-ia.md)

### Module « Les super-pouvoirs des agents »

Ce qui permet à un agent de faire réellement des choses pour vous.

- [Les skills des agents IA](skills-agents-ia.md)
- [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md)
- [Connecter un agent à vos applications : MCP, API, OAuth, CLI](connecter-agent-ia-applications-mcp-api-oauth-cli.md)
- [Les secrets et les agents IA : OpenBao, Infisical](secrets-agents-ia-openbao-infisical.md)
- [Les agents IA dans le navigateur web](agents-ia-navigateur-web.md)

### Module « Un agent au quotidien »

À quoi ressemble la vie avec un agent qui travaille pour vous.

- [Les actions proactives des agents IA](actions-proactives-agents-ia.md)
- [Parler à son agent IA : messages vocaux et téléphone](parler-a-son-agent-ia-vocal-telephone.md)

### Module « Sécurité et limites »

Les règles à connaître avant de confier quoi que ce soit à un agent.

- [Sécurité et limites des agents IA](securite-limites-agents-ia.md)

### Annexe

- [Glossaire de l'IA et des agents](glossaire-ia.md) : les principaux termes de la formation, expliqués simplement.

## Comment suivre cette formation

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Pas besoin de tout lire dans l'ordre. Voici comment utiliser cette formation. »
- « 20 minutes par jour, et dans trois semaines vous parlez agents IA comme un pro. »
Message clé : Les articles se suivent dans un ordre conseillé, mais chacun peut se lire seul ; les encadrés et les questions de révision aident à retenir l'essentiel.
-->

- **Suivez l'ordre conseillé** si vous débutez : chaque module s'appuie sur le vocabulaire des précédents. Le module « Les bases de l'IA » est particulièrement utile pour ne pas se perdre ensuite.
- **Chaque article se lit aussi seul** : si un mot vous échappe, un lien vous renvoie vers l'article qui l'explique, et le [glossaire](glossaire-ia.md) rassemble les principales définitions.
- **Lisez les encadrés** : « Analogie » pour comprendre avec des images de la vie courante, « Exemple concret » pour voir l'outil en situation, « Pour aller plus loin » et « Outils similaires » pour découvrir d'autres solutions.
- **Faites les questions de révision** à la fin de chaque article **avant** d'ouvrir le corrigé, qui est replié exprès.
- **Les schémas** résument chaque notion importante : prenez le temps de les regarder.

!!! info "Aucune installation nécessaire"
    Cette formation est **théorique** : vous pouvez tout lire depuis votre téléphone. Rien ne vous empêche, bien sûr, de créer un compte gratuit sur un chatbot pour tester ce que vous découvrez.

## Un domaine qui évolue très vite

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Ce que vous apprenez sur l'IA aujourd'hui sera peut-être faux dans six mois. Sauf l'essentiel. »
- « Les noms changent tous les mois. Les principes, eux, restent. »
Message clé : Les produits, les noms et les prix changent sans cesse, mais les notions de cette formation (modèle, agent, harness, MCP, skills, mémoire, secrets) restent valables.
-->

L'IA évolue plus vite que n'importe quel autre domaine informatique : de nouveaux outils apparaissent chaque mois, d'autres changent de nom, de prix ou disparaissent. Par exemple, en décembre 2026 :

- les **ChatGPT Dots** d'OpenAI, lancés le 29 septembre 2026, sont arrivés en France le 2 décembre 2026 ;
- **Claude Duet** d'Anthropic vient de sortir de préversion (10 décembre 2026) ;
- ces deux agents proactifs sont déjà disponibles en France, mais les offres qui y donnent accès peuvent changer d'un mois à l'autre : vérifiez-les sur les sites officiels.

!!! warning "Vérifiez toujours les informations récentes"
    Cette formation décrit l'état des lieux de **décembre 2026**. Les prix, les disponibilités par pays et les fonctions peuvent avoir changé depuis : vérifiez toujours sur les **sites officiels** des outils avant de souscrire ou d'installer quoi que ce soit.

La bonne nouvelle : les **notions** que vous allez apprendre (modèle, agent, harness, skills, mémoire, MCP, clé API, secrets) sont, elles, **durables**. Une fois comprises, elles vous permettront de comprendre en quelques minutes n'importe quel nouvel outil.

## Pour aller plus loin sur le wiki

Le wiki contient aussi des tutoriels pratiques sur l'IA, rangés dans la catégorie [IA](../../ia/index.md), par exemple :

- [Installer et utiliser Ollama pour exécuter des LLM en local](../../ia/installer-utiliser-ollama-llm-local.md)
- [Connecter Open WebUI à Ollama (votre propre ChatGPT local)](../../ia/connecter-open-webui-ollama-chatgpt-local.md)
- [Créer une équipe d'agents IA autonomes avec CrewAI et Ollama](../../ia/creer-agents-autonomes-crewai-ollama.md)
- [Déploiement de Paperclip derrière Cosmos Server](../../ia/deploiement-paperclip-dans-cosmos-server.md)
