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
    ChatGPT, Claude, Gemini, Codex, Antigravity, Hermes, Multica… Vous connaissez maintenant les quatre familles d'IA, les lieux où elles tournent et ce qu'elles coûtent. Cette page range les noms : qui fabrique quoi (Anthropic, OpenAI, Google, Mistral AI et quelques autres), et ce que veulent dire **open source**, **code public**, **modèle ouvert** et **gratuit**, quatre mots que l'on confond souvent.

    À la fin, vous saurez à qui appartient chaque logiciel cité dans ce parcours, lesquels peuvent être installés chez vous, et comment situer un nom que vous ne connaissez pas.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 20 min de lecture |
| Module | Module 3, « Le paysage : où, combien, qui », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-17 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Installer l'application Claude, l'application ChatGPT et l'application Gemini sur Windows et sur téléphone
- Installer Vibe (ex-Le Chat, de Mistral AI) et comparer les réponses des quatre chatbots à une même question
- Explorer un dépôt GitHub au code public (Hermes Agent, OpenClaw, Kilo Code) : lire le README et la licence
- Situer trois noms inconnus avec la grille « qui l'édite, modèle ou harness, quelle famille, quelle licence »
-->

---

## La carte des acteurs en un coup d'œil

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT, Claude, Gemini, Codex, Antigravity… Qui fabrique quoi ? Je vous fais la carte en 60 secondes. »
- « Trois géants américains, un acteur français, et de nombreux logiciels au code public. »
- « Vous pensez que Codex appartient à Google ? Perdu. »
Message clé : quatre grandes entreprises (Anthropic, OpenAI, Google, Mistral AI) et de nombreux logiciels au code public se partagent les produits présentés dans ce parcours ; on les range par famille.
-->

Les noms de produits changent souvent, mais les grands acteurs restent à peu près les mêmes. Le tableau ci-dessous range leurs principaux produits selon les quatre familles vues dans le module précédent : [chatbot](chatbots-ia-chatgpt-claude-gemini.md), [agent à la demande](agents-ia-harness-claude-code-codex-antigravity.md), [agent proactif](agents-ia-autonomes-proactifs-hermes-duet-dots.md) et [équipe d'agents](equipes-agents-ia-multica-paperclip.md).

| Acteur | Chatbot | Agent à la demande | Agent proactif | Équipe d'agents |
|---|---|---|---|---|
| **Anthropic** | Claude | Claude Code | Claude Duet | — |
| **OpenAI** | ChatGPT | Codex | ChatGPT Dots | — |
| **Google** | Gemini | Antigravity | Gemini agent | — |
| **Mistral AI** | Vibe (ex-Le Chat), mode Work | Vibe, mode Code | — | — |
| **Logiciels au code public** | Open WebUI, AnythingLLM | Kilo Code, Cline, OpenCode | Hermes Agent, OpenClaw | Multica, Paperclip, ruflo |

Trois remarques pour bien lire ce tableau :

- Dans les colonnes « agent », les noms cités sont des **harness** (le programme qui exécute ce que le modèle décide). Branché sur un modèle, un harness forme un agent : Claude Code avec un modèle Claude, Codex avec un modèle GPT.
- **Une case vide** ne veut pas dire que l'entreprise ne fait rien dans ce domaine. Certains harness de ces entreprises savent, par exemple, lancer des sous-agents (des agents que l'agent principal lance lui-même pour une sous-tâche). Ces entreprises proposent aussi des briques pour que les développeurs construisent leurs propres agents.
- La dernière ligne réunit des logiciels dont **le code est public**. La plupart sont open source ; quelques-uns ont une licence avec des restrictions. La différence est expliquée plus bas.

Tous ces produits ne sont pas proposés partout, ni dans toutes les formules. Les offres, les prix et les pays de disponibilité changent souvent : voir [Repères du moment](reperes-prix-disponibilites.md).

## Anthropic : Claude, Claude Code et Claude Duet

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Claude n'est pas un prénom. C'est le produit phare d'une entreprise que vous ne connaissez peut-être pas. »
- « Anthropic : l'entreprise fondée par d'anciens d'OpenAI, à l'origine de Claude Code. »
- « Trois produits, un seul cerveau : voici la famille Claude. »
Message clé : Anthropic est une entreprise américaine qui fabrique les modèles Claude et les produits Claude, Claude Code et Claude Duet.
-->

**Anthropic** est une entreprise américaine, fondée par d'anciens membres d'OpenAI. Elle met particulièrement en avant la **sécurité** de l'IA.

| Ce qu'elle fabrique | Nom | À ranger dans |
|---|---|---|
| Les **modèles** | Claude, en plusieurs tailles | Le « cerveau » : voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md) |
| Le **chatbot** | Claude (web, mobile, ordinateur) | [Chatbot](chatbots-ia-chatgpt-claude-gemini.md) |
| L'**agent à la demande** | Claude Code, un harness (terminal, éditeur de code, application, web) | [Agent à la demande](agents-ia-harness-claude-code-codex-antigravity.md) |
| L'**agent proactif** | Claude Duet, qui a sa propre application | [Agent proactif](agents-ia-autonomes-proactifs-hermes-duet-dots.md) |

Deux mots de ce tableau reviennent dans toute la page : le **terminal** est la fenêtre où l'on tape des commandes (des ordres écrits) au lieu de cliquer, et l'**éditeur de code** est un logiciel pour écrire des programmes.

Anthropic est aussi à l'origine de deux **standards ouverts**, c'est-à-dire de règles communes que tout éditeur peut reprendre. Ils ont depuis été confiés à une fondation indépendante, et de nombreux logiciels les utilisent, y compris ceux d'autres entreprises :

- le **MCP** (*Model Context Protocol*), qui permet de brancher un agent sur vos applications (voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md)) ;
- les **skills**, des fiches de savoir-faire que l'agent charge quand il en a besoin (voir [Les skills des agents IA](skills-agents-ia.md)).

## OpenAI : ChatGPT, Codex et les Dots

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT, c'est l'arbre. Voici la forêt qu'OpenAI a plantée derrière. »
- « OpenAI ne fait pas que ChatGPT. »
- « GPT, ChatGPT, Codex, Dots : on remet de l'ordre. »
Message clé : OpenAI est l'entreprise américaine derrière les modèles GPT et les produits ChatGPT, Codex et ChatGPT Dots.
-->

**OpenAI** est une entreprise américaine. C'est elle qui a fait connaître l'IA générative au grand public, avec **ChatGPT**. Elle reste étroitement liée à Microsoft, l'un de ses principaux partenaires pour le **cloud** (les serveurs, des ordinateurs allumés en permanence, sur lesquels tournent ses modèles).

| Ce qu'elle fabrique | Nom | À ranger dans |
|---|---|---|
| Les **modèles** | GPT (et des modèles ouverts, « gpt-oss ») | Le « cerveau » |
| Le **chatbot** | ChatGPT (web, mobile, ordinateur) | [Chatbot](chatbots-ia-chatgpt-claude-gemini.md) |
| L'**agent à la demande** | Codex, un harness (terminal, éditeur de code, application, cloud) | [Agent à la demande](agents-ia-harness-claude-code-codex-antigravity.md) |
| Les **agents proactifs** | ChatGPT Dots, logés dans l'application ChatGPT | [Agent proactif](agents-ia-autonomes-proactifs-hermes-duet-dots.md) |

Dans ce tableau, « cloud » veut dire que Codex peut aussi travailler à distance, sur les serveurs d'OpenAI, sans occuper votre ordinateur.

## Google : Gemini et Antigravity

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Google a un avantage que les autres n'ont pas : votre Gmail, votre Drive et votre Android. »
- « Antigravity : le nom étonnant du logiciel de Google pour faire travailler des agents à votre place. »
- « Gemini, c'est le nouveau nom de Bard. Et c'est devenu bien plus que ça. »
Message clé : Google fabrique les modèles Gemini, le chatbot Gemini intégré à ses services, et Antigravity, sa plateforme conçue pour faire travailler des agents.
-->

**Google** (groupe Alphabet) développe ses modèles d'IA au sein de **Google DeepMind**. Son atout : l'intégration avec des services déjà très utilisés (Gmail, Google Drive, Android, Chrome, YouTube).

| Ce qu'elle fabrique | Nom | À ranger dans |
|---|---|---|
| Les **modèles** | Gemini (et les modèles ouverts Gemma) | Le « cerveau » |
| Le **chatbot** | Gemini (web, mobile, intégré à Android et à Google Workspace) | [Chatbot](chatbots-ia-chatgpt-claude-gemini.md) |
| L'**agent à la demande** | Google Antigravity, un harness (application de bureau, éditeur de code, et Antigravity CLI dans le terminal) | [Agent à la demande](agents-ia-harness-claude-code-codex-antigravity.md) |
| L'**agent proactif** | Gemini agent, logé dans l'application Gemini | [Agent proactif](agents-ia-autonomes-proactifs-hermes-duet-dots.md) |

**Antigravity** est une plateforme conçue pour faire travailler des agents : un éditeur de code, un navigateur que l'agent sait piloter, et une application pour lancer et surveiller plusieurs agents en même temps. Elle s'installe sur Windows, Mac et Linux.

!!! tip "Pour aller plus loin"
    Google propose aussi des produits de génération d'images (Nano Banana) et de vidéos (Veo), ainsi que **NotebookLM**, un assistant spécialisé dans l'étude de vos propres documents.

## Mistral AI : l'acteur français

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Il existe un ChatGPT français. Et il s'appelle… Vibe. »
- « Mistral AI : l'entreprise parisienne face aux géants américains. »
- « Vous cherchez une IA européenne ? Commencez par celle-ci. »
Message clé : Mistral AI est une entreprise française qui propose Vibe, une application à deux modes (Work et Code), et des modèles dont une partie est ouverte.
-->

**Mistral AI** est une entreprise française, installée à Paris. Elle est souvent mise en avant par les entreprises et les administrations européennes qui veulent moins dépendre des acteurs américains. La page [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md) explique pourquoi le pays de l'entreprise compte pour vos données.

| Ce qu'elle fabrique | Nom | À ranger dans |
|---|---|---|
| Les **modèles** | Mistral (une partie est ouverte et téléchargeable) | Le « cerveau » |
| Le **chatbot** | Vibe, mode Work | [Chatbot](chatbots-ia-chatgpt-claude-gemini.md) |
| L'**agent à la demande** | Vibe, mode Code | [Agent à la demande](agents-ia-harness-claude-code-codex-antigravity.md) |

**Vibe** est une seule application, avec deux modes :

- **Work** (la documentation française dit « Travail ») : pour discuter, et pour confier des tâches en plusieurs étapes ;
- **Code** : l'agent à la demande, pour travailler sur des fichiers et des programmes.

Vibe propose aussi une mémoire, que vous pouvez consulter, corriger ou désactiver, et des connecteurs : des liens que vous autorisez entre l'application et vos services en ligne (messagerie, agenda…).

## Les autres grands noms à connaître

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Copilot, Meta AI, Grok, DeepSeek, Perplexity : qui sont-ils et faut-il s'y intéresser ? »
- « Le Copilot de Microsoft… tourne en partie avec les modèles d'OpenAI. »
Message clé : d'autres acteurs (Microsoft, Meta, SpaceX, DeepSeek, Alibaba, Perplexity) proposent leurs propres chatbots, agents ou modèles, sur les mêmes principes.
-->

Ce parcours se concentre sur Anthropic, OpenAI, Google, Mistral AI et les logiciels au code public. Vous croiserez d'autres noms :

| Acteur | Pays de l'entreprise | Ce qu'il propose |
|---|---|---|
| **Microsoft** | États-Unis | Copilot (intégré à Windows et à Microsoft 365) et GitHub Copilot pour le code ; s'appuie notamment sur des modèles d'OpenAI |
| **Meta** | États-Unis | Meta AI (dans WhatsApp, Instagram, Facebook), les modèles ouverts Llama, et l'agent proactif Muse |
| **SpaceX** (sa branche IA, ex-xAI) | États-Unis | Le chatbot Grok, intégré au réseau social X, et l'agent à la demande Grok Build (ex-Cursor) |
| **Perplexity** | États-Unis | Un moteur de réponse qui cite ses sources |
| **DeepSeek** | Chine | Un chatbot et des modèles ouverts |
| **Alibaba** | Chine | Les modèles ouverts Qwen |

!!! tip "Pour aller plus loin"
    Pour comparer les modèles entre eux, des classements publics sont régulièrement mis à jour : **Arena** (ex-LMArena), où le public compare des réponses à l'aveugle et vote pour la meilleure, ou **Artificial Analysis**, qui publie des tests de performance et de prix.

## Open source, code public, modèle ouvert, gratuit : quatre mots à ne pas confondre

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Open source ne veut pas dire gratuit. Ni forcément "fait par des bénévoles". »
- « Modèle ouvert, logiciel open source, version gratuite : trois promesses différentes. »
- « Hermes, OpenClaw, Multica, Paperclip : aucun ne vient d'un géant de l'IA. »
Message clé : un logiciel open source a un code public et une licence qui laisse chacun l'utiliser et le modifier ; un code public peut aussi venir avec une licence à restrictions ; un modèle ouvert est un modèle téléchargeable ; gratuit dit seulement que l'on ne paie pas. Aucun de ces mots n'implique les autres.
-->

Un logiciel est **open source** (« à code source ouvert ») quand deux conditions sont réunies :

- son **code** (la recette qui le fait fonctionner) est **public** : chacun peut le lire et le vérifier ;
- sa **licence** (le texte qui fixe ce que l'on a le droit d'en faire) autorise chacun à l'utiliser, à le modifier, à l'installer chez soi et à le redistribuer.

La plupart de ces logiciels sont publiés sur **GitHub**, un site qui héberge du code. Dans le monde des agents IA, les licences les plus courantes sont très permissives : vous pouvez utiliser le logiciel librement, y compris pour un usage commercial.

!!! info "Analogie"
    Un logiciel fermé, c'est un plat acheté chez le traiteur : vous le mangez, mais la recette reste secrète. Un logiciel open source, c'est une recette publiée dans un livre : vous pouvez la suivre chez vous, l'adapter, la partager.

Quatre mots circulent, que l'on prend souvent l'un pour l'autre :

| Le mot | Ce qu'il veut dire | Ce qu'il ne promet pas | Exemples |
|---|---|---|---|
| **Logiciel open source** | Le code est public, et la licence laisse chacun l'utiliser, le modifier et le redistribuer | Que l'usage ne coûte rien : il faut une machine, et souvent payer un modèle | Hermes Agent, OpenClaw, Kilo Code, Paperclip, ruflo |
| **Code public, licence avec restrictions** | Le code se lit et s'installe, mais la licence interdit certains usages : souvent, le proposer à d'autres comme service payant, ou en retirer le nom et le logo | Toutes les libertés de l'open source | Multica, Open WebUI, n8n |
| **Modèle ouvert** | Le fichier du modèle est téléchargeable : il peut tourner sur votre matériel | Que l'on sait tout de sa fabrication, ni que sa licence autorise tous les usages | Llama, Gemma, Qwen, une partie des modèles Mistral |
| **Gratuit** | Vous ne payez pas pour l'utiliser, au moins jusqu'à une certaine limite | Que le code est public, ni que vos données restent chez vous | La version gratuite d'un chatbot |

En pratique : devant un de ces mots, posez deux questions. Qu'est-ce qui est ouvert : le modèle, ou le logiciel ? Et que dit la licence sur l'usage que vous voulez en faire ?

### Pourquoi « modèle ouvert » et pas « modèle open source »

Pour un logiciel, la « source » est le code que l'on peut lire. Pour un modèle, ce que l'on télécharge est le résultat de l'entraînement : un très gros fichier de nombres. On peut s'en servir, mais on n'a pas forcément accès à ce qui a servi à le fabriquer, et sa licence peut limiter certains usages. C'est pourquoi ce cours dit **modèle ouvert**, même si vous lirez souvent « modèle open source » ailleurs.

### Open source ne veut pas dire gratuit à l'usage

Le **logiciel** ne coûte rien, mais son **utilisation** peut coûter de l'argent :

- il faut une **machine** pour le faire tourner : votre ordinateur, ou un serveur loué chez un hébergeur ;
- s'il utilise un modèle fermé (Claude, GPT, Gemini), il faut payer ce modèle, souvent à l'usage, avec une **clé API** (un code secret qui identifie votre compte chez le fabricant du modèle et sert à vous facturer).

Voir [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md) et [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md).

### Open source ne veut pas dire « fait par des bénévoles »

Derrière un logiciel au code public, on trouve parfois une fondation (OpenClaw) ou un laboratoire de recherche (Hermes Agent). On trouve souvent aussi une entreprise, qui vend ou prépare une version en ligne, ou des services autour du logiciel : c'est le cas de Kilo Code, de Multica et de Paperclip. C'est ce qui finance le développement, et cela explique que certaines licences protègent l'activité de l'éditeur.

## Le code public en IA : trois sortes de logiciels

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Quand on dit "IA open source", on peut parler de trois choses complètement différentes. »
- « Un harness open source peut utiliser Claude ou ChatGPT. Si si. »
Message clé : le code public en IA regroupe des modèles téléchargeables, des harness et des plateformes d'équipes d'agents, que l'on peut combiner ; un harness open source branché sur un modèle fermé envoie quand même vos demandes au fabricant du modèle.
-->

[![Trois colonnes. Modèles ouverts, le cerveau téléchargeable : Llama (Meta), Mistral (Mistral AI), Qwen (Alibaba), DeepSeek, Gemma (Google), gpt-oss (OpenAI). Harness open source, le logiciel qui agit : Hermes Agent (Nous Research), OpenClaw (fondation), Kilo Code, Cline, OpenCode. Plateformes d'équipes d'agents, le bureau où le travail se répartit : Multica, Paperclip, qui font travailler des agents existants. En bas : pour faire tourner un modèle ouvert chez vous, Ollama, LM Studio, Open WebUI ; un harness open source peut utiliser un modèle fermé grâce à une clé API.](images/qui-fait-quoi-anthropic-openai-google-open-source/schema-paysage-open-source.svg){ loading=lazy }](images/qui-fait-quoi-anthropic-openai-google-open-source/schema-paysage-open-source.svg "Ouvrir le schéma en grand")
/// caption
Modèles, harness, plateformes : trois couches que l'on peut combiner.
///

### Les modèles ouverts

Ce sont des **modèles téléchargeables**. On peut les faire tourner sur son propre ordinateur ou sur son serveur, sans envoyer ses données à une entreprise. Exemples : **Llama** (Meta), une partie des modèles **Mistral** (Mistral AI), **Qwen** (Alibaba), **DeepSeek**, **Gemma** (Google), **gpt-oss** (OpenAI).

Pour les utiliser chez vous, il faut un logiciel qui les fait tourner, comme Ollama ou LM Studio : voir [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md). La différence entre modèle ouvert et modèle fermé est détaillée dans [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

### Les harness open source

Ce sont des harness que vous installez vous-même, et que vous branchez sur le modèle de votre choix :

- **Hermes Agent**, créé par **Nous Research**, un laboratoire de recherche en IA. Il s'installe sur votre ordinateur ou sur un serveur, se pilote depuis une messagerie (Telegram, WhatsApp, Discord…) et sert de base à un agent proactif.
- **OpenClaw**, un autre harness d'agent proactif, géré par une fondation à but non lucratif, l'**OpenClaw Foundation**.
- **Kilo Code**, **Cline**, **OpenCode** : des harness d'agent à la demande, que l'on installe dans un éditeur de code ou dans un terminal, et qui acceptent de nombreux modèles.

!!! note "Hermes, l'agent et les modèles"
    « Hermes » est aussi le nom de modèles ouverts publiés par le même laboratoire. Dans ce cours, Hermes désigne le harness, pas ces modèles.

Un harness open source peut utiliser un modèle fermé (Claude, GPT, Gemini), grâce à une clé API. Dans ce cas, le logiciel tourne chez vous, mais vos demandes partent chez le fabricant du modèle.

### Les plateformes d'équipes d'agents

Elles ne contiennent pas d'agent. Elles fournissent le bureau et ses règles (le tableau de tickets, les réveils, les budgets) et font travailler des agents existants : Claude Code, Codex, Hermes, OpenClaw…

- **Multica** (code public, licence avec restrictions) : on assigne des tickets, c'est-à-dire des fiches de travail, à des agents comme à des collègues. Il existe en version en ligne, ou à installer soi-même.
- **Paperclip** (open source) : on organise des agents en « entreprise », avec un organigramme, des postes, des budgets et des objectifs. On l'installe soi-même.

Dans la même famille, **ruflo** est d'une autre nature : c'est une surcouche open source, qui s'ajoute à un harness comme Claude Code et lui permet de lancer plusieurs agents sur une tâche.

Ces trois logiciels sont présentés dans [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md). Le wiki propose aussi un tutoriel [Déploiement de Paperclip derrière Cosmos Server](../../ia/deploiement-paperclip-dans-cosmos-server.md).

## Produit d'une grande entreprise ou logiciel à installer : comment choisir ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT ou un agent open source auto-hébergé ? Voici la vraie question à vous poser. »
- « Le confort d'un côté, le contrôle de l'autre. »
Message clé : les produits des grandes entreprises sont plus simples à utiliser ; les logiciels à installer soi-même donnent plus de contrôle sur les données et les coûts, en échange d'un peu de technique.
-->

| Critère | Produits des grandes entreprises | Logiciels à installer soi-même (open source ou code public) |
|---|---|---|
| **Installation** | Aucune : on crée un compte | Il faut installer et entretenir le logiciel |
| **Facilité** | Simple, pensé pour le grand public | Plus technique, surtout au début |
| **Données** | Stockées chez l'entreprise | Peuvent rester chez vous, si le modèle tourne aussi chez vous |
| **Coût** | Version gratuite limitée, puis abonnement | Logiciel sans frais, mais machine et modèle à payer |
| **Liberté** | Vous utilisez ce que l'entreprise propose | Vous choisissez le modèle, l'hébergement, les règles |
| **Disponibilité** | Peut dépendre du pays où vous vivez et de votre formule | Fonctionne là où vous l'installez |

En pratique : il n'y a pas de bon ou de mauvais choix, et beaucoup de gens combinent les deux. Par exemple un abonnement à un chatbot pour discuter, et un harness open source comme Hermes, sur un petit serveur, pour les tâches automatiques.

## Situer un nom que vous ne connaissez pas

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Un nouveau nom d'IA chaque semaine ? Quatre questions pour ne plus être perdu. »
- « Les noms changent. La grille reste. »
- « Avant de demander "c'est bien ?", demandez "c'est quoi ?". »
Message clé : les produits sont renommés, rachetés ou arrêtés ; quatre questions (qui l'édite, modèle ou harness, quelle famille, quelle licence et où il tourne) suffisent à situer n'importe quel nom.
-->

Dans ce domaine, un produit peut être renommé, racheté ou arrêté en quelques mois. Les noms de cette page vieilliront ; la façon de les ranger, non. Devant un nom inconnu, posez quatre questions :

1. **Qui l'édite ?** Une des grandes entreprises, un autre éditeur, une fondation ?
2. **Qu'est-ce que c'est ?** Un modèle, un harness, ou une plateforme qui fait travailler des agents ?
3. **À quelle famille appartient-il ?** Chatbot, agent à la demande, agent proactif, équipe d'agents ?
4. **Quelle est sa licence, et où tourne-t-il ?** Fermé, open source, ou code public avec restrictions ; chez vous, ou dans le cloud de l'éditeur. La réponse dit où vont vos données.

!!! example "Exemple concret"
    On vous parle de Kilo Code. Qui l'édite ? Une entreprise, Kilo. Qu'est-ce que c'est ? Un harness. Quelle famille ? Les agents à la demande. Sa licence ? Open source. Où tourne-t-il ? Sur votre ordinateur ; vos demandes partent vers le modèle que vous avez choisi.

Quand un produit a changé de nom, ce cours rappelle l'ancien entre parenthèses, une fois par page, précédé de « ex- » : vous le croiserez encore souvent ailleurs.

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Qui fait quoi en IA : la fiche à enregistrer. »
- « Anthropic, OpenAI, Google, Mistral, code public : le récap en 30 secondes. »
Message clé : chaque grand acteur a ses modèles, son chatbot et son agent à la demande ; les logiciels au code public couvrent toutes les familles, jusqu'aux équipes d'agents.
-->

| Acteur | Type | Modèles | Produits principaux |
|---|---|---|---|
| Anthropic | Entreprise américaine | Claude | Claude, Claude Code, Claude Duet |
| OpenAI | Entreprise américaine | GPT, gpt-oss | ChatGPT, Codex, ChatGPT Dots |
| Google | Entreprise américaine | Gemini, Gemma | Gemini, Antigravity |
| Mistral AI | Entreprise française | Mistral | Vibe, avec ses modes Work et Code |
| Nous Research | Laboratoire de recherche | Hermes (modèles ouverts) | Hermes Agent (open source) |
| OpenClaw Foundation | Fondation à but non lucratif | — | OpenClaw (open source) |
| Autres éditeurs et projets (code public) | Entreprises, projets | — | Kilo Code, Cline, OpenCode, Multica, Paperclip, ruflo |

| Le mot | À retenir |
|---|---|
| Open source | Code public, et licence qui laisse chacun l'utiliser et le modifier |
| Code public, licence avec restrictions | Code lisible et installable, mais certains usages sont interdits |
| Modèle ouvert | Modèle téléchargeable, qui peut tourner chez vous |
| Gratuit | On ne paie pas ; cela ne dit rien du code ni des données |

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Un logiciel open source est-il forcément gratuit à utiliser ? Expliquez.
2. Repérez l'erreur : « J'ai installé un harness open source sur mon ordinateur. Mes données ne sortent donc plus de chez moi. »
3. Quelle différence y a-t-il entre un modèle ouvert et un harness open source ? Peut-on utiliser l'un sans l'autre ?
4. Une petite entreprise veut proposer à ses clients, comme service en ligne payant, un logiciel « au code public » trouvé sur GitHub. Que doit-elle vérifier avant, et pourquoi ?
5. Vous voulez un agent proactif. Vous hésitez entre le produit d'une grande entreprise et un harness open source à installer sur un serveur. Donnez deux critères qui font pencher d'un côté, et deux qui font pencher de l'autre.
6. Un ami vous recommande un logiciel d'IA dont vous n'avez jamais entendu le nom. Quelles questions posez-vous pour le situer ?

??? success "Corrigé"
    1. Non. Le **logiciel** ne coûte rien, mais il faut une **machine** pour le faire tourner et, souvent, payer le **modèle** qu'il utilise, avec une clé API.
    2. Tout dépend du modèle. Si le harness est branché sur un modèle fermé, avec une clé API, vos demandes et les fichiers que l'agent lit partent chez le fabricant du modèle. Les données ne restent chez vous que si le modèle tourne aussi chez vous : un modèle ouvert, sur votre ordinateur ou votre serveur.
    3. Un modèle ouvert est un **modèle** : le « cerveau », un fichier téléchargeable qui produit des réponses. Un harness open source est un **logiciel** : le programme qui exécute ce que le modèle décide. Ce sont deux pièces différentes, et on peut les combiner comme on veut : un harness open source avec un modèle fermé, ou un modèle ouvert dans un logiciel qui ne l'est pas.
    4. La **licence**. « Code public » ne veut pas dire open source : certaines licences interdisent justement de proposer le logiciel à d'autres comme service payant, ou d'en retirer le nom et le logo, sans accord de l'éditeur. Elle doit lire la licence, ou la faire lire, avant de bâtir son offre dessus.
    5. Pour le produit d'une grande entreprise : rien à installer ni à entretenir, et une prise en main simple. Pour le harness à installer : vous choisissez le modèle et l'hébergement, et vos données peuvent rester chez vous si le modèle y tourne aussi. D'autres réponses sont justes : le coût (abonnement d'un côté, serveur et modèle à payer de l'autre), ou la disponibilité selon le pays.
    6. Qui l'édite ? Est-ce un modèle, un harness ou une plateforme ? À quelle famille appartient-il (chatbot, agent à la demande, agent proactif, équipe d'agents) ? Quelle est sa licence, où tourne-t-il, et donc où vont vos données ?

## Ressources

- [Anthropic](https://www.anthropic.com/) — Site officiel d'Anthropic
- [OpenAI](https://openai.com/fr-FR/) — Site officiel d'OpenAI
- [Google DeepMind — Gemini](https://deepmind.google/models/gemini/) — Présentation des modèles Gemini
- [Google Antigravity](https://antigravity.google/) — Site officiel d'Antigravity
- [Mistral AI](https://mistral.ai/fr) — Site officiel de Mistral AI
- [Hermes Agent](https://hermesagent.com/) — Site officiel d'Hermes Agent (Nous Research)
- [OpenClaw](https://openclaw.ai/) — Site officiel d'OpenClaw
- [Multica sur GitHub](https://github.com/multica-ai/multica) — Code public de Multica
- [Kilo Code](https://kilo.ai/) — Site officiel de Kilo Code
- [Open Source Initiative](https://opensource.org/licenses) — Liste officielle des licences open source

Partie précédente : [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md) · Partie suivante : [Les skills des agents IA](skills-agents-ia.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
