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
    Tous les mots techniques de la [Formation agents IA](index.md), classés par ordre alphabétique. Chaque définition tient en une ou deux phrases et renvoie à la page qui explique la notion. Dans les pages du cours, les mots en pointillés affichent cette même définition au survol.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | Page de référence, à consulter au besoin |
| Module | Module 6, « Pour finir », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-24 |

<!-- NOTE DE RÉDACTION — Vidéo
Format série « Un mot d'IA par jour » : une vidéo de 20-30 s par terme du glossaire.
Accroches :
- « Le mot d'IA du jour : harness. Vous allez enfin comprendre. »
- « Vous entendez ce mot partout sans savoir ce qu'il veut dire ? »
- « 1 mot, 30 secondes, et vous savez de quoi on parle. »
Message clé : chaque terme technique de l'IA peut s'expliquer en une phrase simple.
-->

---

## Comment utiliser ce glossaire

- Pour trouver un mot, utilisez la recherche de votre navigateur (++ctrl+f++) ou la recherche du site.
- Chaque définition se termine par un lien vers la page qui présente la notion, avec des exemples.
- Ce glossaire définit surtout des **notions**. Il ne garde que les quelques logiciels qui servent de vocabulaire dans tout le cours (Git, GitHub, Docker, Obsidian, Skillshare). Les autres (Claude Code, Hermes Agent, OpenBao…) sont présentés dans [Qui fait quoi en IA ?](qui-fait-quoi-anthropic-openai-google-open-source.md) et dans [La carte de l'atelier](carte-atelier-agents-ia.md).

## Les dix mots à connaître d'abord

Si vous ne deviez en retenir que dix, ce seraient ceux-ci. Ils reviennent dans toutes les pages.

| Mot | En une phrase | Expliqué dans |
|---|---|---|
| **Modèle** | Le programme qui produit les réponses : le « cerveau », qui devine la suite d'un texte | [Comprendre l'IA générative](comprendre-ia-generative-llm.md) |
| **Prompt** | La demande que vous envoyez à l'IA | [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md) |
| **Token** | Petit morceau de texte : l'unité de mesure des IA | [Comprendre l'IA générative](comprendre-ia-generative-llm.md) |
| **Contexte** | Ce que le modèle lit à cet instant | [Comprendre l'IA générative](comprendre-ia-generative-llm.md) |
| **Hallucination** | Information fausse mais crédible, inventée par le modèle | [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md) |
| **Chatbot** | Programme avec lequel on discute : il répond | [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md) |
| **Agent IA** | IA qui agit : modèle (il décide) + harness (il exécute) | [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md) |
| **Harness** | Le programme qui exécute ce que le modèle décide | [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md) |
| **Outil** | Action que le harness met à la disposition du modèle | [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md) |
| **Clé API** | Code secret qui donne à un programme le droit d'utiliser un service | [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md) |

## A

Abonnement
:   Formule à prix fixe, payée chaque mois, qui donne le droit d'utiliser un produit d'IA dans la limite d'un **quota d'usage**. Voir [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md).

Agent à la demande
:   Agent qui se met au travail quand vous lui confiez une tâche, puis s'arrête et attend la suivante. Son nom d'usage est « agent de code ». Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

Agent chef
:   Agent comme les autres, chargé de découper une demande et de confier chaque morceau au bon agent de l'équipe. Il peut se tromper. Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

Agent IA
:   IA qui peut **agir** (modifier des fichiers, lancer des programmes, utiliser vos services en ligne) et pas seulement répondre. Il réunit un **modèle**, qui décide, et un **harness**, qui exécute. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

Agent proactif
:   Agent lancé par une heure ou par un événement, qui vient vers vous avec une information, un brouillon ou une alerte sans attendre votre demande. Voir [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md).

Agent Skills
:   Nom du format ouvert des **skills**, créé par Anthropic puis confié à une fondation indépendante. Voir [Les skills des agents IA](skills-agents-ia.md).

Agent vocal téléphonique
:   Agent relié à un numéro de téléphone, qui répond aux appels d'une entreprise ou en passe. Voir [Parler à son agent IA](parler-a-son-agent-ia-vocal-telephone.md).

Agent web
:   Agent qui pilote un navigateur : il lit la page, clique, tape du texte et fait défiler. Voir [Les agents IA et le navigateur web](agents-ia-navigateur-web.md).

AGENTS.md
:   Voir **Fichier d'instructions**.

API
:   Porte d'entrée d'un service réservée aux programmes : un programme y envoie des demandes dans un format convenu et reçoit des réponses dans le même format. Voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

Appel d'outil
:   Message par lequel le modèle écrit quel **outil** il veut utiliser et avec quelles informations. Le harness l'exécute et lui renvoie le résultat. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

Atelier
:   Dans ce cours, l'ensemble des machines, des logiciels et des réglages avec lesquels on fait travailler ses agents. Voir [La carte de l'atelier](carte-atelier-agents-ia.md).

Auto-hébergement
:   Fait d'installer et de faire tourner soi-même un logiciel, sur un serveur loué ou chez soi, au lieu d'utiliser le service **clés en main** d'une entreprise. Voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md).

Automatisation à règles fixes
:   Enchaînement du type « si ceci arrive, alors fais cela », exécuté à l'identique à chaque fois, sans modèle pour interpréter. Voir [Les actions proactives des agents IA](actions-proactives-agents-ia.md).

Automatisme
:   Petite action que le harness lance tout seul à certains moments de son travail (en anglais, *hook*). Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

## B

Bac à sable
:   Environnement isolé, où une erreur ne touche pas vos vrais fichiers ni vos vrais comptes : par exemple un ordinateur ou un serveur réservé aux essais. Un simple dossier de test sur votre ordinateur de tous les jours n'est pas un environnement isolé : l'agent peut en sortir. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

Base de données
:   Logiciel qui range des données de façon organisée. Voir [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).

Biais
:   Penchant systématique d'un modèle, hérité des textes sur lesquels il a appris : la réponse tire toujours un peu du même côté. Voir [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md).

Boucle
:   Cycle « réfléchir, agir, observer, recommencer » que l'agent répète jusqu'à la fin de la tâche. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

Briefing
:   Message envoyé à heure fixe par un agent proactif, qui regroupe les informations utiles de la journée. Voir [Les actions proactives des agents IA](actions-proactives-agents-ia.md).

Brouillon
:   Message préparé par l'agent mais non envoyé, qui attend votre relecture. Voir [Les actions proactives des agents IA](actions-proactives-agents-ia.md).

## C

CAPTCHA
:   Test du type « Je ne suis pas un robot », fait pour bloquer les programmes. Voir [Les agents IA et le navigateur web](agents-ia-navigateur-web.md).

Carte graphique
:   Composant d'ordinateur spécialisé, sur lequel se font les calculs d'un modèle. Voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md).

Catalogue
:   Liste où l'on choisit des skills ou des extensions à installer ; elle porte souvent le nom anglais de *marketplace*. Voir [Les skills des agents IA](skills-agents-ia.md).

Centre de données
:   Grand bâtiment qui regroupe des milliers de serveurs, alimentés et refroidis en permanence. Voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md).

Chatbot
:   Programme avec lequel on discute avec ses propres mots : vous envoyez une demande, il répond par un texte, une image ou un fichier. Voir [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md).

Chiffré
:   Rendu illisible sans la clé qui permet de le déchiffrer. Voir [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).

Clé API
:   Long code secret, remis par un service, qui donne à un programme le droit d'utiliser son **API** au nom d'un compte. À garder comme un mot de passe. Voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

Clés en main
:   Se dit d'un service prêt à l'emploi, sans rien à installer ni à entretenir. Voir [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md).

CLI
:   Voir **Ligne de commande**.

Cloud
:   Serveurs d'une entreprise, regroupés dans des centres de données, que l'on utilise à distance par Internet. Voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md).

CNIL
:   Commission nationale de l'informatique et des libertés : l'autorité française de protection des données. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

Code public, licence avec restrictions
:   Se dit d'un logiciel dont le code se lit et s'installe, mais dont la licence interdit certains usages, par exemple le proposer à d'autres comme service payant. Voir [Qui fait quoi en IA ?](qui-fait-quoi-anthropic-openai-google-open-source.md).

Coffre-fort de secrets
:   Logiciel qui range chiffrés les secrets dont se servent des programmes et décide qui peut lire ou écrire chacun. Un agent peut l'utiliser sans avoir besoin de lire le secret, à condition que ses droits soient bien réglés. Voir [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).

Commande
:   Ordre écrit que l'on donne à l'ordinateur, une ligne à la fois. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

Compte développeur
:   Page d'un fournisseur, souvent appelée « console », où l'on crée ses clés API et où l'on suit et limite sa dépense. Voir [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md).

Connecteur
:   Petit programme qui relie un agent, ou un chatbot, à un service et lui présente des **outils** pour ce service. Voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

Conteneur
:   Boîte fermée qui contient une application et tout ce qu'il lui faut pour fonctionner. Plusieurs conteneurs tournent côte à côte sur un même serveur. Voir [La carte de l'atelier](carte-atelier-agents-ia.md).

Contexte
:   Ce que le modèle lit à cet instant : votre message, le début de la conversation, les documents joints et les instructions de l'application. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Conversation temporaire
:   Conversation d'un chatbot qui n'alimente pas sa mémoire et n'apparaît pas dans l'historique. Voir [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md).

Cran
:   Voir **Échelle d'autonomie**.

Crédit prépayé
:   Somme versée d'avance chez un fournisseur, dans laquelle on puise à chaque usage. Voir [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md).

CRM
:   Logiciel de fichier clients (de l'anglais *Customer Relationship Management*). Voir [Les agents IA et le navigateur web](agents-ia-navigateur-web.md).

## D

Date de coupure
:   Date où s'arrête ce que le modèle a appris. Ensuite il est figé : il peut ignorer, ou nier, ce qui est sorti depuis. Voir [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md).

Déclencheur
:   Ce qui lance un agent proactif ou une automatisation : une heure (tâche planifiée) ou un événement (un nouveau mail, par exemple). Voir [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md).

Dépôt
:   Dossier suivi par **Git**, avec tout son historique. Voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

Docker
:   Logiciel qui fait tourner des **conteneurs**. Voir [La carte de l'atelier](carte-atelier-agents-ia.md).

Données personnelles
:   Informations qui se rapportent à une personne identifiable : clients, salariés, adhérents. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

Dossier de notes
:   Dossier de fichiers Markdown où vous et vos agents rangez les notes et le journal (Obsidian l'appelle un « coffre »). À ne pas confondre avec le **coffre-fort de secrets**. Voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

Double authentification
:   Code demandé en plus du mot de passe pour se connecter à un compte. Voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

## E

Échelle d'autonomie
:   Les quatre crans de liberté laissés à un agent : il propose ; il prépare, vous validez ; il agit seul sur ce qui est réversible ; il agit seul sur tout. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

Éditeur de code
:   Logiciel qui affiche vos dossiers et vos fichiers et permet de les modifier. Un agent peut s'y ajouter sous la forme d'une **extension**. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

Enregistrer une version
:   Demander à Git de noter ce qui a changé dans un dossier, avec la date, l'auteur et un court message. Voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

Environnement isolé
:   Voir **Bac à sable**.

Équipe d'agents
:   Plusieurs agents aux rôles différents qui se répartissent un travail et se relisent. Un seul agent suffit le plus souvent. Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

Essaim
:   Groupe d'agents lancés ensemble sur une même tâche, à l'intérieur d'une session de harness (en anglais, *swarm*). Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

Extension
:   Module que l'on installe dans un logiciel, par exemple un éditeur de code ou un navigateur, pour lui donner une fonction de plus. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

## F

Fenêtre de contexte
:   Taille maximale du **contexte**, mesurée en tokens. Elle dépend du modèle. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Feu tricolore
:   Classement des actions d'un agent en trois groupes : celles qui s'annulent et que personne d'autre ne voit (vert), celles qui ne s'annulent pas mais dont les suites se réparent (orange), celles dont les suites ne se réparent pas ou qui vous engagent (rouge). Il indique le cran de l'échelle d'autonomie qui convient. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

Fichier d'instructions
:   Fichier texte (`AGENTS.md`, `CLAUDE.md`) placé dans un dossier, que le harness lit au début de chaque session. Vous y écrivez vos règles. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

Fournisseur
:   Entreprise qui fait tourner un modèle ou un service sur ses machines et vous y donne accès. Voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md).

## G

Garde-fou
:   Règle qui limite ce qu'un agent ou une équipe d'agents peut faire seul : budget, nombre d'essais, relecture, validation humaine. Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

Gestionnaire de mots de passe
:   Logiciel qui range vos mots de passe, en fabrique de solides et les saisit à votre place sur les sites. Voir [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).

Git
:   Logiciel qui garde l'historique d'un dossier, comme un cahier dont chaque page est datée et signée. Voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

GitHub
:   Site qui conserve en ligne une copie d'un dossier suivi par Git, publique ou privée. On y trouve la plupart des logiciels au code public. Voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

Gratuit
:   Se dit de ce que l'on utilise sans payer. Cela ne dit rien du code ni du lieu où vont les données. Voir [Qui fait quoi en IA ?](qui-fait-quoi-anthropic-openai-google-open-source.md).

## H

Hallucination
:   Information fausse mais crédible, inventée par le modèle et écrite sur le même ton qu'une réponse juste. Voir [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md).

Harness
:   Programme installé autour d'un modèle, qui exécute ce que le modèle décide : il lui offre des outils, fait tourner la boucle et applique les permissions. Modèle + harness = agent. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

Heartbeat
:   Réveil d'un agent par la plateforme d'équipe d'agents (une tâche lui arrive, un message, une heure prévue) : il consulte ses tâches, agit, puis s'arrête. Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

Hébergement
:   Le fait de faire tourner un logiciel sur une machine et de le rendre accessible. Voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md).

Hébergeur
:   Entreprise qui fournit la machine sur laquelle tourne un logiciel. Voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md).

Homelab
:   Un ou plusieurs ordinateurs installés chez soi et utilisés comme serveurs. Voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md).

## I

IA générative
:   Famille d'IA qui produit du contenu nouveau : texte, image, son, vidéo, code. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Identité
:   Dans un coffre-fort de secrets, le compte d'une personne ou d'un programme, avec ses propres droits. Voir [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).

Injection de prompt
:   Texte placé dans un mail, un fichier ou une page web, souvent caché, et écrit pour que le modèle le prenne pour un ordre. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

Instruction
:   Pour une tâche planifiée : le texte, écrit en français, que l'agent reçoit à chaque réveil et qui dit quoi faire. Voir [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md).

Instructions personnalisées
:   Texte que vous écrivez une fois (votre métier, le ton souhaité) et que le chatbot applique à toutes vos conversations. Voir [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md).

Interface
:   L'endroit où vous utilisez un produit : site web, application mobile ou de bureau, terminal. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Intermédiaire
:   Programme placé entre l'agent et Internet (en anglais, *proxy*), qui peut compléter une demande au passage, par exemple y ajouter une clé API. Voir [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).

## J

Journal
:   Fichier daté où chaque agent note ce qu'il a fait. Il le lit en arrivant et le complète en partant. Voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

## L

Laissez-passer (jeton d'accès)
:   Code remis par un service après une autorisation, limité à certains droits. Rien à voir avec les **tokens** qui mesurent le texte. Voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

Licence
:   Texte qui fixe ce que l'on a le droit de faire avec un logiciel ou un modèle. Voir [Qui fait quoi en IA ?](qui-fait-quoi-anthropic-openai-google-open-source.md).

Ligne de commande (CLI)
:   Façon d'utiliser un logiciel en lui donnant des ordres écrits, une ligne à la fois, dans un terminal. En anglais : *Command Line Interface*. Voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

Limite de dépense
:   Plafond réglé sur le compte développeur, au-delà duquel l'API s'arrête. Voir [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md).

LLM
:   Voir **Modèle de langage**.

Local
:   Qui tourne sur votre propre appareil. Voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md).

## M

Markdown
:   Façon d'écrire du texte avec quelques signes de mise en forme : un `#` pour un titre, un tiret pour une liste. Ces fichiers portent l'extension `.md`. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

MCP
:   *Model Context Protocol*. Façon standard d'écrire les **connecteurs**, comprise par la plupart des logiciels d'IA. C'est un standard ouvert, confié à une fondation indépendante. Voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

Mémoire
:   Ce qui est écrit quelque part et replacé dans le contexte : des règles, des savoir-faire, des souvenirs. Le modèle, lui, n'apprend pas. Voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

Mémoire intégrée
:   Notes qu'une application de chatbot garde sur vous et replace dans le contexte des conversations suivantes. Voir [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md).

Message vocal
:   Enregistrement audio envoyé sur une messagerie, que l'agent traite en différé. Voir [Parler à son agent IA](parler-a-son-agent-ia-vocal-telephone.md).

Mode réflexion
:   Réglage par lequel le modèle rédige un raisonnement au brouillon avant de répondre : plus lent, il consomme plus, et sert pour un problème à étapes. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Mode sans confirmation
:   Réglage où le harness exécute tout sans rien demander : c'est le quatrième cran de l'échelle d'autonomie. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

Mode vocal
:   Conversation orale en direct avec une application d'IA, que l'on peut interrompre. Voir [Parler à son agent IA](parler-a-son-agent-ia-vocal-telephone.md).

Modèle
:   Le programme qui produit les réponses : dans l'image du cours, le « cerveau », qui devine la suite d'un texte. Il n'a ni compte ni historique ; c'est le **produit** qui les ajoute. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Modèle de langage (LLM)
:   Modèle qui a appris sur de très grandes quantités de textes et qui fabrique sa réponse en devinant la suite d'un texte. LLM vient de l'anglais *Large Language Model*. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Modèle fermé
:   Modèle dont le fichier reste chez son fabricant. On l'utilise par son application ou par une API. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Modèle ouvert
:   Modèle dont le fichier est téléchargeable et peut tourner sur votre propre matériel. Sa licence peut imposer des limites. Voir [Qui fait quoi en IA ?](qui-fait-quoi-anthropic-openai-google-open-source.md).

Moindre privilège
:   Principe de sécurité : chaque personne, et chaque agent, ne reçoit que les droits nécessaires à sa tâche. Voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

Multimodal
:   Se dit d'un modèle qui lit, en plus du texte, des images, des fichiers ou du son. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

## N

Navigateur dans le cloud
:   Navigateur qui tourne sur un ordinateur du fournisseur et que l'agent pilote à distance. Voir [Les agents IA et le navigateur web](agents-ia-navigateur-web.md).

## O

OAuth
:   Méthode d'autorisation : sur la page officielle d'un service, vous accordez à une application des droits limités sur votre compte, sans lui donner votre mot de passe. Vous pouvez retirer cet accord. Voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

Obsidian
:   Application de prise de notes en fichiers Markdown. Voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

Open source
:   Se dit d'un logiciel dont le code est public et dont la licence autorise chacun à l'utiliser, à le modifier et à le redistribuer. Voir [Qui fait quoi en IA ?](qui-fait-quoi-anthropic-openai-google-open-source.md).

Orchestration
:   Coordination d'une équipe d'agents : qui fait quoi, dans quel ordre, avec quelles règles. Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

Outil
:   Action précise que le harness, ou l'application, met à la disposition du modèle : lire un fichier, lancer une commande, chercher sur le web. Dans ce cours, le mot ne désigne pas un logiciel. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

## P

Paiement à l'usage
:   Façon de payer un modèle par son API, selon le nombre de tokens envoyés et produits. Voir [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md).

Passerelle de messagerie
:   Partie d'un agent proactif qui le relie à des messageries, pour que vous lui écriviez comme à un contact. Voir [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md).

Passerelle de modèles
:   Service placé entre les agents et les fournisseurs de modèles : les agents ne connaissent qu'une adresse et qu'une clé, et la passerelle répartit les demandes. Voir [La carte de l'atelier](carte-atelier-agents-ia.md).

Permissions
:   Réglage qui fixe ce que le harness exécute sans vous demander et ce qu'il vous soumet d'abord. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

Planificateur
:   Partie d'un agent proactif qui lance les tâches planifiées à l'heure prévue. Voir [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md).

Plateforme d'équipe d'agents
:   Logiciel sans modèle qui fournit le bureau et ses règles (tableau de tickets, réveils, budgets, historique) et fait travailler des agents existants. Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

Préversion
:   Version d'essai d'un logiciel, proposée avant sa version définitive : ses fonctions et ses conditions peuvent changer. Voir [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).

Prix d'entrée, prix de sortie
:   Prix des tokens envoyés au modèle et prix des tokens qu'il produit, affichés par million de tokens. Voir [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md).

Production
:   « En production » se dit d'un service dont on se sert réellement, par opposition à un service de test. Voir [La carte de l'atelier](carte-atelier-agents-ia.md).

Produit
:   Le service construit autour d'un modèle, le plus souvent une application : il ajoute le compte, l'historique, les fichiers et les outils. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Profil de navigateur
:   Espace séparé dans un navigateur, avec ses propres comptes connectés et son propre historique. Voir [Les agents IA et le navigateur web](agents-ia-navigateur-web.md).

Projet
:   Dossier d'un chatbot qui regroupe les conversations, les documents de référence et les instructions d'un même sujet. Voir [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md).

Prompt
:   La demande que vous envoyez à l'IA : votre question, vos explications, vos documents. Voir [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md).

Prompt système
:   Instructions que l'application envoie au modèle avant votre message, sans vous les montrer. Voir [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md).

## Q

Quota d'usage
:   Quantité maximale de messages ou de travail qu'un abonnement autorise sur une période. Voir [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md).

## R

Recherche approfondie
:   Recherche web répétée pendant plusieurs minutes sur des dizaines de pages, pour aboutir à un rapport. Voir [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md).

Recherche web
:   Outil qui permet au modèle de lire des pages récentes et de répondre avec les liens de ses sources. Voir [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md).

Règle permanente
:   Autorisation donnée une fois à un agent (« ceci, tu peux le faire sans me demander »), qui vaut pour les fois suivantes. Voir [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md).

Règlement européen sur l'IA
:   Texte européen, souvent appelé *AI Act*, qui fixe des règles selon le niveau de risque des usages de l'IA, dont des obligations de transparence. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

Relecture croisée
:   Vérification du travail d'un agent par un autre agent. Elle ne remplace pas la relecture humaine. Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

Réseau privé virtuel (VPN)
:   Liaisons chiffrées qui relient vos appareils comme s'ils étaient sur le même réseau. Dans ce cours, il sert à réserver l'administration d'un serveur à vos seuls appareils. Voir [La carte de l'atelier](carte-atelier-agents-ia.md).

Réversible
:   Se dit d'une action que l'on peut annuler. Modifier un fichier dont on a une copie est réversible ; envoyer un mail ne l'est pas. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

Révoquer
:   Annuler un secret (clé API, laissez-passer) chez le service qui l'a délivré, pour qu'il ne fonctionne plus. C'est le premier geste quand un secret a fuité. Voir [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).

RGPD
:   Règlement général sur la protection des données : le texte européen qui encadre l'usage des **données personnelles**. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

Rôle
:   Agent à qui l'on a donné des instructions propres, et parfois un modèle et des outils différents. Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

## S

Script
:   Petit programme : une suite d'ordres écrits dans un fichier, que l'ordinateur exécute toujours de la même façon. Voir [Les skills des agents IA](skills-agents-ia.md).

Secret
:   Information qui donne un accès : mot de passe, clé API, laissez-passer. Voir [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).

Secret professionnel
:   Obligation de ne pas divulguer ce que l'on apprend dans l'exercice de certains métiers (santé, droit, comptabilité, travail social). Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

Serveur
:   Ordinateur allumé en permanence, qui rend un service à d'autres appareils. Voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md).

Serveur MCP
:   Nom technique d'un connecteur MCP. Ici, « serveur » désigne un petit programme connecteur, pas une machine. Voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

Service en ligne
:   Logiciel que l'on utilise par Internet, sans l'installer. Vos données y sont conservées, chez le service. Voir [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

Session
:   Séance de travail avec un agent, de son lancement à sa fermeture. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

Skill
:   Fiche de savoir-faire : un dossier avec un fichier `SKILL.md`, que l'agent ouvre seulement quand la tâche s'y prête. Le cours dit « une skill ». Voir [Les skills des agents IA](skills-agents-ia.md).

Skillshare
:   Logiciel open source en ligne de commande, qui garde un dossier central de skills et le répartit entre les harness d'un appareil. Voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

Sous-agent
:   Second agent que l'agent principal lance pour une partie du travail. Il travaille avec son propre contexte et ne lui rend qu'un résumé. Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

Souveraineté numérique
:   Le fait de garder le contrôle de ses données et de ses logiciels, sans dépendre des lois ou des décisions d'un autre pays. Voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md).

Spécification
:   Description précise de ce qu'il faut faire et de la façon de vérifier que c'est réussi. Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

Standard ouvert
:   Règle commune, publiée, que tout le monde a le droit d'utiliser. Le format des skills et le MCP en sont deux exemples. Voir [Les skills des agents IA](skills-agents-ia.md).

Surcouche
:   Programme qui s'ajoute à un harness déjà installé, sans le remplacer, pour lui apporter des fonctions de plus. Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

Synchroniser
:   Faire en sorte que chaque appareil ait la même version d'un dossier : on envoie ses nouvelles versions, on récupère celles des autres appareils. Voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md).

Synthèse vocale
:   Transformation d'un texte en voix. Voir [Parler à son agent IA](parler-a-son-agent-ia-vocal-telephone.md).

## T

Tâche planifiée
:   Action lancée automatiquement à une heure ou à une fréquence donnée. Voir [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md).

Terminal
:   Fenêtre dans laquelle on tape des commandes au lieu de cliquer. Voir [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

Ticket
:   Fiche qui décrit une tâche, son responsable, son statut et l'historique de ce qui a été fait. Voir [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md).

Token
:   Petit morceau de texte, souvent une partie de mot : l'unité dans laquelle se mesurent le contexte et le paiement à l'usage. À ne pas confondre avec un **laissez-passer (jeton d'accès)**. Voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md).

Transcription
:   Transformation de la parole en texte (reconnaissance vocale). Voir [Parler à son agent IA](parler-a-son-agent-ia-vocal-telephone.md).

Trio dangereux
:   Réunion, chez un même agent, de trois capacités : lire des contenus venus de l'extérieur, accéder à vos données privées, envoyer vers l'extérieur. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

## V

Validation humaine
:   Étape où une personne approuve ou refuse ce que l'agent a préparé, avant que ce soit exécuté. Voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md).

Variable d'environnement
:   Valeur remise à un programme quand il démarre, souvent utilisée pour lui fournir un secret. Un agent qui exécute des commandes sur la même machine peut parfois la lire. Voir [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md).

Veille
:   Surveillance régulière de sources choisies, pour ne pas manquer ce qui compte. Voir [Les actions proactives des agents IA](actions-proactives-agents-ia.md).

VPN
:   Voir **Réseau privé virtuel**.

VPS
:   Petit serveur loué chez un hébergeur, allumé en permanence. Le sigle vient de l'anglais *Virtual Private Server*. Voir [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md).

## W

Webhook
:   Signal qu'un service envoie à un autre quand quelque chose se produit, comme une sonnette. Voir [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md).

---

Partie précédente : [Repères du moment](reperes-prix-disponibilites.md) · Retour à l'[accueil de la formation](index.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
