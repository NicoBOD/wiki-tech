---
title: "Glossaire de l'IA et des agents IA pour débutants"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - glossaire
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

# Glossaire de l'IA et des agents IA

!!! abstract "Résumé"
    Les principaux termes utilisés dans la [Formation agents IA](index.md), classés par ordre alphabétique et expliqués simplement, sans prérequis. Chaque définition renvoie, quand c'est utile, vers l'article qui détaille la notion. Utilisez la recherche de votre navigateur (++ctrl+f++) pour trouver un mot rapidement.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | Page de référence, à consulter au besoin |
| Module | Annexe du parcours [Formation agents IA](index.md) |
| État des lieux | Décembre 2026 |
| Dernière mise à jour | 2026-12-15 |

<!-- NOTE DE RÉDACTION — Vidéo
Format série « Un mot d'IA par jour » : une vidéo de 20-30 s par terme du glossaire.
Accroches :
- « Le mot d'IA du jour : harness. Vous allez enfin comprendre. »
- « Vous entendez ce mot partout sans savoir ce qu'il veut dire ? »
- « 1 mot, 30 secondes, et vous parlez IA couramment. »
Message clé : chaque terme technique de l'IA peut s'expliquer en une phrase simple et une analogie.
-->

---

## A

Abonnement
:   Formule payée chaque mois (par exemple Claude Pro, ChatGPT Plus, Google AI Pro) qui donne accès à une application d'IA avec des limites d'utilisation. S'oppose au **paiement à l'usage** via une **API**. Voir [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md).

Agent autonome
:   Agent IA capable d'enchaîner seul de nombreuses étapes pour atteindre un objectif, sur une longue durée, sans qu'on le guide à chaque étape. Voir [Les agents IA autonomes et proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md).

Agent avec harness
:   Agent IA qui agit sur demande : vous lui confiez une tâche, il utilise des outils (fichiers, commandes, navigateur) jusqu'à la terminer. Exemples : Claude Code, Codex, Antigravity, Kilo Code. Voir **Harness**.

Agent conversationnel (chatbot)
:   Programme avec lequel on discute par écrit ou à l'oral, qui **répond** à des questions mais n'agit pas de lui-même sur vos outils. Exemples : ChatGPT, Claude, Gemini, Vibe (ex-Le Chat) dans leur usage classique. Voir [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md).

Agent IA
:   Programme qui utilise un modèle d'IA pour **agir** : il reçoit un objectif, choisit des actions (lire un fichier, lancer une commande, ouvrir une page web, envoyer un message), observe le résultat et recommence jusqu'à ce que la tâche soit terminée. Voir [Les agents IA avec harness](agents-ia-harness-claude-code-codex-antigravity.md).

Agent proactif
:   Agent IA qui **prend l'initiative** : il vous informe, vous propose des actions ou prépare du travail sans attendre que vous lui posiez une question (briefing du matin, brouillons de mails, alertes). Exemples : Hermes, ChatGPT Dots, Claude Duet. Voir [Les actions proactives des agents IA](actions-proactives-agents-ia.md).

AGENTS.md
:   Fichier texte placé dans un dossier de projet, qui donne aux agents IA les consignes à suivre (règles, commandes, conventions). Standard ouvert lu par de nombreux agents (Codex, Copilot, Grok Build (ex-Cursor), Antigravity…). Claude Code utilise l'équivalent `CLAUDE.md`. Voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

AI Act
:   Règlement européen sur l'intelligence artificielle, qui fixe des règles selon le niveau de risque des usages, notamment des obligations de transparence. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

API
:   *Application Programming Interface* (interface de programmation). Une « porte d'entrée » qui permet à un programme de parler à un autre programme. Les fournisseurs d'IA proposent une API pour utiliser leurs modèles depuis n'importe quel logiciel, en payant à l'usage. Voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

Auto-hébergement
:   Le fait d'installer et de faire fonctionner un logiciel **sur votre propre matériel** (votre ordinateur, votre serveur, votre VPS) plutôt que d'utiliser le service en ligne d'une entreprise. Hermes, Multica ou Paperclip peuvent être auto-hébergés. Voir [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md).

## B

Boucle agentique
:   Cycle « réfléchir, agir, observer, recommencer » que répète un agent jusqu'à la fin de sa tâche. Voir [Les agents IA avec harness](agents-ia-harness-claude-code-codex-antigravity.md).

Briefing
:   Résumé envoyé automatiquement à heure fixe (souvent le matin) qui regroupe l'agenda, les mails importants et les tâches du jour.

Brouillon
:   Message préparé par l'agent mais non envoyé, qui attend votre relecture. C'est le bon réglage par défaut pour les mails.

## C

Chatbot
:   Voir **Agent conversationnel**.

Clé API
:   Longue suite de caractères secrète qui sert de **badge d'accès** à une API : elle identifie qui fait la demande et à qui facturer. C'est un **secret** à protéger comme un mot de passe. Voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

CLI (ligne de commande)
:   *Command Line Interface*. Façon d'utiliser un logiciel en tapant des commandes texte dans un **terminal**, sans fenêtres ni boutons. De nombreux services (GitHub, AWS, Google Cloud, Azure…) ont un outil en ligne de commande que les agents IA savent utiliser.

Cloud
:   Ordinateurs et services situés dans les centres de données d'une entreprise (Anthropic, OpenAI, Google, Microsoft, Amazon…), auxquels on accède par Internet. « Utiliser une IA dans le cloud » signifie que le calcul se fait chez le fournisseur, pas sur votre machine. Voir [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md).

Coffre-fort de secrets
:   Logiciel qui stocke les mots de passe et clés API de façon chiffrée et contrôle qui peut les utiliser. OpenBao et Infisical sont des coffres-forts open source que les agents peuvent utiliser **sans lire** les secrets. Voir [Gérer les secrets avec un agent IA](secrets-agents-ia-openbao-infisical.md).

Connecteur
:   Module qui relie une application d'IA à un autre service (Gmail, Google Drive, Canva, GitHub…) pour qu'elle puisse y lire ou y faire des choses. Beaucoup de connecteurs reposent sur **MCP** et **OAuth**.

Contexte (fenêtre de contexte)
:   Quantité de texte qu'un modèle peut « avoir en tête » à un instant donné : votre conversation, les documents fournis, les consignes. Elle se mesure en **tokens**. Quand elle est pleine, le produit doit retirer ou résumer les plus anciens messages : le modèle « oublie » alors le début. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Cron (tâche planifiée)
:   Outil historique des systèmes Unix et Linux qui lance automatiquement une action à heure fixe (« tous les jours à 7 h »). Par extension, toute **tâche planifiée**. Les agents proactifs utilisent ce principe pour se réveiller. Voir [Planifier des tâches avec cron](../../automatisation/planifier-taches-recurrentes-linux-cron-crontab.md).

## D

Data center (centre de données)
:   Bâtiment qui regroupe des milliers de serveurs ; c'est là que tournent les modèles d'IA « dans le cloud ».

Date de coupure des connaissances
:   Date au-delà de laquelle le modèle n'a rien appris pendant son entraînement. Pour connaître l'actualité, il doit faire une recherche web. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Déclencheur
:   Ce qui réveille un agent : une heure (tâche planifiée) ou un événement (nouveau mail, site en panne, **webhook**).

Dépôt Git
:   Dossier dont toutes les versions successives sont enregistrées par le logiciel **Git**, ce qui permet de revenir en arrière et de synchroniser le dossier entre plusieurs machines (souvent via **GitHub**). Voir [Installer et configurer Git](../../logiciels/installer-configurer-git-versionner-projets.md).

## E

Éditeur de code
:   Voir **IDE**.

Équipe d'agents (système multi-agents)
:   Voir **Multi-agents**.

Exfiltration
:   Sortie non autorisée de données vers l'extérieur, par exemple quand un agent piégé envoie vos informations à un pirate. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## F

Fournisseur (de modèle)
:   Entreprise ou service qui fait tourner un modèle d'IA et le met à disposition : Anthropic (Claude), OpenAI (GPT), Google (Gemini), Mistral AI, ou des intermédiaires comme OpenRouter. Voir [Qui fait quoi](qui-fait-quoi-anthropic-openai-google-open-source.md).

## G

GitHub
:   Site web (propriété de Microsoft) qui héberge des **dépôts Git** en ligne, publics ou privés. Très utilisé pour partager du code, mais aussi pour synchroniser des notes, des skills ou la mémoire des agents entre plusieurs appareils. Voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

## H

Hallucination
:   Information **inventée** par une IA (chiffre, date, citation, loi) et présentée avec assurance comme vraie. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md) et [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

Harness
:   Mot anglais qui signifie « harnais ». C'est le **programme qui entoure le modèle d'IA** et lui donne des outils (lire et écrire des fichiers, lancer des commandes, naviguer sur le web), de la mémoire et des règles. Claude Code, Codex, Antigravity ou Kilo Code sont des harness. Voir [Les agents IA avec harness](agents-ia-harness-claude-code-codex-antigravity.md).

Hébergement
:   L'endroit où un logiciel ou un service **fonctionne** : chez le fournisseur (cloud), sur votre ordinateur (local) ou sur votre serveur (auto-hébergement). Voir [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md).

Homelab
:   « Laboratoire maison » : un ou plusieurs ordinateurs installés chez soi pour héberger ses propres services (serveur de fichiers, agent IA, domotique…).

## I

IA générative
:   Intelligence artificielle capable de **produire** du contenu nouveau (texte, image, son, vidéo, code) à partir d'une demande. ChatGPT, Claude et Gemini sont des IA génératives. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

IDE (éditeur de code)
:   *Integrated Development Environment*. Logiciel dans lequel on écrit et organise du code, comme **VS Code**. Beaucoup d'agents de code s'y intègrent (Kilo Code, Claude Code, Codex) ou en sont un (Antigravity, Cursor).

Injection de prompt
:   Attaque qui consiste à **cacher des instructions** dans un contenu lu par un agent (mail, page web, document) pour le détourner. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

Interface
:   L'endroit où vous utilisez un produit d'IA : site web, application mobile ou de bureau, terminal, messagerie. À distinguer du **modèle** et du **produit**. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

## J

Journal d'audit
:   Registre qui note chaque accès aux secrets ou chaque action sensible : qui, quoi, quand. Voir [Gérer les secrets avec un agent IA](secrets-agents-ia-openbao-infisical.md).

## L

LLM
:   *Large Language Model* (grand modèle de langage). Modèle d'IA entraîné sur d'énormes quantités de textes, qui sait comprendre et produire du langage. C'est le « cerveau » des chatbots et des agents. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Local
:   Qui fonctionne **sur votre propre machine**, sans passer par Internet. Un « modèle local » tourne sur votre ordinateur (par exemple avec Ollama). Voir [Installer et utiliser Ollama](../../ia/installer-utiliser-ollama-llm-local.md).

## M

MCP
:   *Model Context Protocol*. Protocole ouvert, lancé par Anthropic fin 2024 puis confié à la Linux Foundation, qui standardise la façon dont un agent IA se branche à des outils et services. On le compare souvent à la **prise USB-C des IA** : un même branchement pour tout. Adopté par OpenAI, Google, Microsoft, Mistral… Voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

Mémoire
:   Ce qu'un agent retient d'une conversation à l'autre : vos préférences, vos projets, ce qui a déjà été fait. Elle peut être stockée par l'application ou dans des fichiers que vous contrôlez (AGENTS.md, notes Obsidian synchronisées avec GitHub). Voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

Mode vocal
:   Conversation orale en temps réel avec une application d'IA. Certains produits la présentent comme un « appel » (par exemple avec les ChatGPT Dots) : on parle comme au téléphone, mais ce n'est pas un vrai appel téléphonique. Voir [Parler à son agent IA](parler-a-son-agent-ia-vocal-telephone.md).

Modèle
:   Le programme d'IA lui-même, issu d'un entraînement, qui produit les réponses (par exemple les modèles Claude, GPT ou Gemini). À distinguer du **produit** (l'application) et de l'**interface** (web, mobile, terminal). Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Modèle fermé (propriétaire)
:   Modèle qui reste chez son fabricant : on ne peut l'utiliser qu'à travers ses produits ou son API (par exemple Claude, GPT, Gemini). S'oppose au **modèle ouvert**.

Modèle ouvert (open weights)
:   Modèle dont les « poids » (le résultat de l'entraînement) sont publiés et téléchargeables : on peut le faire tourner chez soi. Exemples : Llama, Qwen, Gemma, gpt-oss ou une partie des modèles Mistral. Ce n'est pas toujours de l'**open source** au sens strict.

Moindre privilège
:   Principe de sécurité : ne donner à un agent (ou à une personne) que les droits strictement nécessaires à sa tâche. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

Multi-agents
:   Organisation où **plusieurs agents IA** aux rôles différents (chef de projet, développeur, relecteur…) se répartissent le travail et se coordonnent. Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

## N

Navigateur piloté
:   Navigateur web (Chrome, Edge…) contrôlé par un agent IA, qui peut cliquer, remplir des formulaires et lire les pages comme un humain. Voir [Les agents IA et le navigateur web](agents-ia-navigateur-web.md).

## O

OAuth
:   Méthode de connexion sécurisée derrière les boutons « Se connecter avec Google » ou « Autoriser l'accès » : vous autorisez une application à accéder à **une partie** de votre compte **sans lui donner votre mot de passe**, et vous pouvez retirer cet accès à tout moment. Voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

Obsidian
:   Application de prise de notes qui enregistre tout dans de simples fichiers texte (Markdown) sur votre ordinateur. Synchronisé avec GitHub, un dossier Obsidian peut servir de **mémoire commune** à plusieurs agents. Voir [Obsidian : créer sa base de connaissances](../../logiciels/obsidian-base-connaissances-technique-markdown.md).

Open source
:   Logiciel dont le **code source est public** : tout le monde peut le lire, le modifier et le redistribuer selon une licence (MIT, Apache, MPL…). Hermes, OpenClaw, Paperclip, Kilo Code, OpenBao et Infisical sont open source. Certains logiciels au code public, comme Multica ou Open WebUI, ont une licence avec des restrictions : ils ne sont pas open source au sens strict. Voir [Qui fait quoi](qui-fait-quoi-anthropic-openai-google-open-source.md).

Orchestration
:   Coordination de plusieurs agents ou tâches : qui fait quoi, dans quel ordre, avec quelles validations. Multica et Paperclip sont des outils d'orchestration d'agents (des **orchestrateurs**) : ils ne contiennent pas d'agent eux-mêmes, mais pilotent des agents existants. Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

## P

Paiement à l'usage
:   Mode de facturation où l'on paie selon la quantité réellement consommée (en **tokens** pour l'IA), typiquement via une **API**. Voir [Combien coûte une IA](combien-coute-une-ia-abonnements-api.md).

Paramètres
:   Les milliards de nombres qui constituent un modèle et qui sont réglés pendant son entraînement. On parle aussi de « poids ».

Permissions
:   Règles qui fixent ce qu'un agent peut faire seul et ce pour quoi il doit vous demander votre accord. Voir [Les agents IA avec harness](agents-ia-harness-claude-code-codex-antigravity.md).

Proactif
:   Qui agit par anticipation, sans attendre qu'on le lui demande. Voir **Agent proactif**.

Produit
:   Le service construit autour d'un modèle (application ChatGPT, Claude, Vibe, Claude Code…) : il ajoute le compte, l'historique, la mémoire, les fichiers et les outils. À distinguer du **modèle** et de l'**interface**. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Prompt
:   La demande ou la consigne que l'on écrit (ou dit) à une IA. « Bien écrire son prompt » signifie formuler une demande claire, précise et avec le bon contexte.

Prompt système
:   Instructions cachées que le produit envoie au modèle avant vos messages (qui il est, quelle date on est, quels outils il peut utiliser, quelles règles respecter).

## R

RGPD
:   Règlement général sur la protection des données. Règlement européen qui encadre la collecte et l'utilisation des données personnelles : transparence, minimisation, sécurité, droits des personnes. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## S

SaaS
:   *Software as a Service* (logiciel en tant que service). Logiciel que l'on utilise **en ligne** via un navigateur ou une application, sans l'installer, généralement avec un abonnement : Gmail, Google Drive, Canva, Microsoft 365, Notion… Les agents IA peuvent agir sur ces services grâce aux connecteurs.

Secret
:   Information confidentielle qui donne un accès : mot de passe, clé API, jeton, certificat. Voir [Gérer les secrets avec un agent IA](secrets-agents-ia-openbao-infisical.md).

Serveur
:   Ordinateur qui fonctionne en permanence pour rendre des services à d'autres machines (site web, stockage, agent IA…). Il peut être chez vous (**homelab**), dans une entreprise ou loué en ligne (**VPS**).

Serveur MCP
:   Programme, local ou distant, qui présente à l'agent les outils d'un service (créer un événement, lire un fichier…) selon le protocole **MCP**. Voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

Skill
:   « Compétence » : un dossier contenant un fichier `SKILL.md` (des instructions en langage courant) et parfois des scripts ou modèles, que l'agent charge automatiquement quand la tâche s'y prête. Format lancé par Anthropic puis devenu un standard ouvert repris par de nombreux agents. Voir [Les skills des agents IA](skills-agents-ia.md).

Skillshare
:   Outil open source en ligne de commande qui garde un dossier central de skills et le synchronise vers tous les agents installés. Voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

Synthèse vocale (TTS)
:   *Text-to-speech*. Technologie qui transforme un texte en voix, pour qu'un agent réponde à l'oral. Voir [Parler à son agent IA](parler-a-son-agent-ia-vocal-telephone.md).

## T

Tâche planifiée
:   Voir **Cron**.

Terminal
:   Fenêtre dans laquelle on tape des commandes texte pour piloter un ordinateur (PowerShell ou Windows Terminal sous Windows, Terminal sous macOS et Linux). Claude Code ou Codex CLI s'utilisent dans un terminal. Voir [Installer et configurer Windows Terminal](../../logiciels/installer-configurer-windows-terminal.md).

Token
:   Petit morceau de texte (souvent une partie de mot) que manipule un modèle d'IA. Les longueurs de contexte et les prix des API se comptent en tokens : en français, 1 000 tokens représentent grossièrement 600 à 700 mots. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Transcription
:   Transformation de la parole en texte écrit (reconnaissance vocale), par exemple avec Whisper. Voir [Transcrire de l'audio en texte avec Whisper](../../ia/transcrire-audio-texte-local-whisper.md).

## V

Validation humaine
:   Étape où une personne approuve (ou refuse) le travail ou l'action proposée par un agent, avant qu'elle soit exécutée. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

Variable d'environnement
:   Valeur transmise à un programme au moment de son lancement, sans être écrite dans un fichier. Souvent utilisée pour fournir une clé API à un agent. Voir [Gérer les secrets avec un agent IA](secrets-agents-ia-openbao-infisical.md).

VPS
:   *Virtual Private Server* (serveur privé virtuel). Serveur loué chez un hébergeur (OVHcloud, Hetzner, Scaleway, IONOS…) pour quelques euros par mois, allumé en permanence et accessible par Internet. Idéal pour héberger un agent comme Hermes qui doit tourner 24 h sur 24. Voir [Où tourne une IA](ou-tourne-une-ia-cloud-pc-serveur.md).

## W

Webhook
:   Signal envoyé automatiquement par un service à une adresse web quand un événement se produit (nouveau paiement, nouveau ticket…). Il sert de **sonnette** pour réveiller un agent ou une automatisation.

WSL
:   *Windows Subsystem for Linux*. Fonction de Windows qui permet de faire tourner Linux à l'intérieur de Windows. Certains agents et outils en ligne de commande s'installent plus facilement via WSL.
