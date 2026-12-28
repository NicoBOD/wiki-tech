---
title: "Formation agents IA : des chatbots aux équipes d'agents autonomes"
date: 2026-12-17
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
    Ce cours explique, **sans prérequis technique**, les mots que l'on entend partout : chatbot, agent IA, harness, skill, MCP, clé API… Il part de ce que vous connaissez peut-être déjà (ChatGPT, Claude, Gemini) et va jusqu'aux **agents qui agissent pour vous** et aux **équipes d'agents** qui se répartissent un travail.

    Il explique des **principes** : comment une IA fabrique une réponse, ce qui fait d'elle un agent, où elle tourne, ce qu'elle coûte, comment l'équiper, et comment s'en servir sans prendre de risque inutile. Ce qui change vite (les prix, les formules, les conditions d'accès) est rangé à part, dans une seule page datée.

| Propriété | Valeur |
|-----------|--------|
| Public | Débutant complet : aucune connaissance technique n'est demandée |
| Durée totale | Environ 7 h de lecture, questions de révision comprises : 20 pages de 15 à 35 min, plus un glossaire |
| Logiciels présentés | ChatGPT, Claude, Gemini, Vibe (ex-Le Chat, de Mistral AI), Claude Code, Codex, Antigravity, Kilo Code, Hermes Agent, OpenClaw, Claude Duet, ChatGPT Dots, Multica, Paperclip, ruflo, Skillshare, Obsidian, OpenBao, Infisical, n8n… |
| Dernière mise à jour | 2026-12-17 |

[:material-file-pdf-box: Télécharger le cours complet en PDF (223 pages · 1,7 Mo)](fichiers/formation-agents-ia.pdf){ .md-button .md-button--primary download="formation-agents-ia.pdf" }

*Support complet hors ligne : cours, travaux pratiques, schémas et corrigés regroupés à la fin.*

---

## À qui s'adresse ce cours

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous utilisez ChatGPT, mais le mot "agent" vous échappe encore ? Ce cours est fait pour vous. »
- « Pas besoin de savoir programmer pour comprendre les agents IA. »
Message clé : Le cours s'adresse à toute personne curieuse, sans connaissance technique ; il se lit seul, à son rythme, sur un téléphone ou un ordinateur.
-->

Ce cours s'adresse à toute personne qui veut comprendre les IA d'aujourd'hui **sans connaissance technique** : vous utilisez peut-être déjà un chatbot, vous entendez parler d'« agents », et vous voulez savoir ce que ces mots recouvrent avant de vous en servir.

Vous n'avez besoin ni de savoir programmer, ni d'installer quoi que ce soit. Chaque mot technique est expliqué à sa première apparition, puis repris dans le [glossaire](glossaire-ia.md). Le cours se lit seul, à votre rythme, sur un téléphone comme sur un ordinateur.

## Les quatre familles d'IA

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « ChatGPT, Claude Code, Hermes, Multica : ce ne sont pas les mêmes choses. Il existe quatre familles d'IA. »
- « Il y a l'IA qui vous répond, celle qui agit, celle qui vient vers vous… et celles qui travaillent en équipe. »
- « Beaucoup de gens ne connaissent que la première marche de l'IA. »
Message clé : Les IA du cours se rangent en quatre familles, du chatbot qui répond à l'équipe d'agents qui se répartit le travail ; elles ne s'opposent pas, elles s'empilent.
-->

Le cours s'organise autour d'une idée simple : les IA dont on parle aujourd'hui se rangent en **quatre familles**. Elles ne s'opposent pas : chacune ajoute quelque chose à la précédente.

[![Quatre marches qui montent de gauche à droite, avec une flèche « autonomie croissante ». Chatbot : il répond (ChatGPT, Claude, Gemini, Vibe). Agent à la demande : il agit sur demande (Claude Code, Codex, Antigravity, Kilo Code). Agent proactif : il vient vers vous (Hermes, OpenClaw, Claude Duet, ChatGPT Dots). Équipe d'agents : ils se répartissent le travail (Multica, Paperclip).](images/accueil/schema-quatre-familles-ia.svg){ loading=lazy }](images/accueil/schema-quatre-familles-ia.svg "Ouvrir le schéma en grand")
/// caption
Les quatre familles d'IA, de « je lui parle » à « ils travaillent en équipe ».
///

| Famille | Ce qu'elle fait | Exemples |
|---|---|---|
| **Chatbot** | Vous lui écrivez, il vous répond | ChatGPT, Claude, Gemini, Vibe |
| **Agent à la demande** | Vous lui confiez une tâche, il agit jusqu'à la terminer, puis il s'arrête | Claude Code, Codex, Antigravity, Kilo Code |
| **Agent proactif** | Lancé par une heure ou par un événement, il vient vers vous avec une information, un brouillon ou une alerte | Hermes Agent, OpenClaw, Claude Duet, ChatGPT Dots |
| **Équipe d'agents** | Plusieurs agents aux rôles différents se répartissent un travail et se relisent | Multica, Paperclip |

Un mot revient dans tout le cours : le **harness**. C'est le programme qui exécute ce que le modèle d'IA décide. L'équation à retenir tient en une ligne : **modèle (il décide) + harness (il exécute) = agent**.

## Ce que vous saurez faire à la fin

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Ce que vous saurez faire à la fin de cette formation gratuite. »
- « Vous voulez enfin comprendre les agents IA ? Voici le programme. »
Message clé : À la fin du parcours, vous saurez distinguer les familles d'IA, bien demander et bien vérifier, dire où une IA tourne et ce qu'elle coûte, l'équiper et l'utiliser avec prudence.
-->

À la fin du cours, vous saurez :

- expliquer ce qu'est un **modèle de langage**, un **token**, le **contexte** et la **fenêtre de contexte** ;
- écrire un **prompt** précis, et **vérifier** une réponse avant de vous y fier (hallucinations, informations périmées, biais) ;
- distinguer un **chatbot**, un **agent à la demande**, un **agent proactif** et une **équipe d'agents**, et choisir la famille qui convient à un besoin ;
- **confier une tâche** à un agent, régler son **degré d'autonomie** et contrôler ce qu'il a fait ;
- dire **où tourne** une IA (cloud, ordinateur, serveur loué), où vont vos données, et **comment elle se paie** ;
- situer un logiciel : **qui l'édite**, s'il est **open source**, s'il peut s'installer chez vous ;
- équiper un agent : lui donner des **skills**, une **mémoire**, des **connexions** à vos applications, et garder vos **secrets** hors de la conversation ;
- imaginer ce qu'un agent peut préparer pour vous au quotidien, et reconnaître ce qu'une simple règle fixe ferait aussi bien ;
- appliquer les **règles de sécurité** de base avant de laisser un agent agir.

## Le programme

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Six modules pour passer de "c'est quoi ChatGPT ?" à "je sais ce que je confie à un agent". »
- « Le programme complet de la formation agents IA, en 45 secondes. »
Message clé : Le cours compte six modules et 21 pages : comprendre l'IA, les agents, le paysage, équiper un agent, un agent au quotidien, puis la sécurité, la carte d'ensemble, les repères du moment et le glossaire.
-->

Le cours compte **six modules** et **21 pages**. Les durées comprennent les questions de révision.

### Module 1 — Comprendre l'IA

Les notions à connaître avant de parler d'agents. Environ 1 h 05.

| N° | Page | Ce que vous y apprenez | Durée |
|---|---|---|---|
| 1 | [Comprendre l'IA générative](comprendre-ia-generative-llm.md) | Ce qu'est un modèle de langage, comment il fabrique une réponse, ce que sont un token et le contexte, et pourquoi ne pas confondre modèle, produit et interface | 25 min |
| 2 | [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md) | Écrire un prompt précis, repérer les hallucinations, les informations périmées et les biais, savoir ce qu'il vaut mieux ne pas coller dans une conversation | 20 min |
| 3 | [Les chatbots IA](chatbots-ia-chatgpt-claude-gemini.md) | Ce que font ChatGPT, Claude, Gemini et Vibe (recherche web, mémoire, projets, connecteurs), et où s'arrête leur rôle | 20 min |

### Module 2 — Les agents

Les trois autres familles, puis la page qui aide à choisir. Environ 1 h 35.

| N° | Page | Ce que vous y apprenez | Durée |
|---|---|---|---|
| 4 | [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md) | L'équation modèle + harness = agent, l'appel d'outil et la boucle ; Claude Code, Codex, Antigravity et Kilo Code ; l'échelle d'autonomie, confier une tâche, vérifier le travail | 35 min |
| 5 | [Les agents proactifs](agents-ia-autonomes-proactifs-hermes-duet-dots.md) | Ce qui rend un agent proactif (un déclencheur, une instruction, des outils, un moyen de vous écrire, une mémoire) ; Hermes Agent, OpenClaw, Claude Duet, ChatGPT Dots | 20 min |
| 6 | [Les équipes d'agents IA](equipes-agents-ia-multica-paperclip.md) | Répartir un gros travail entre plusieurs agents : rôles, tickets, orchestration ; sous-agents, ruflo, Multica, Paperclip | 25 min |
| 7 | [Choisir son type d'IA](choisir-son-type-agent-ia.md) | Le comparatif des quatre familles, un arbre de décision et une progression pour débuter | 15 min |

### Module 3 — Le paysage : où, combien, qui

Trois questions à poser devant n'importe quelle IA. Environ 1 h.

| N° | Page | Ce que vous y apprenez | Durée |
|---|---|---|---|
| 8 | [Où tourne une IA ?](ou-tourne-une-ia-cloud-pc-serveur.md) | Cloud, ordinateur, serveur loué : où tournent le modèle et le harness, où vont vos données, et quoi regarder avant de choisir un hébergeur | 20 min |
| 9 | [Combien coûte une IA ?](combien-coute-une-ia-abonnements-api.md) | Gratuit, abonnement, paiement à l'usage, local : comment se calcule une facture au token, pourquoi un agent consomme beaucoup, les pièges, l'impact sur l'environnement | 20 min |
| 10 | [Qui fait quoi en IA ?](qui-fait-quoi-anthropic-openai-google-open-source.md) | Qui fabrique quoi (Anthropic, OpenAI, Google, Mistral AI et quelques autres), et ce que veulent dire open source, modèle ouvert et gratuit | 20 min |

### Module 4 — Équiper un agent

Ce que l'on ajoute à un agent pour qu'il travaille à votre façon, avec vos applications. Environ 1 h 50.

| N° | Page | Ce que vous y apprenez | Durée |
|---|---|---|---|
| 11 | [Les skills des agents IA](skills-agents-ia.md) | Donner un savoir-faire à un agent avec une fiche qu'il n'ouvre qu'au bon moment ; où en trouver, comment en écrire une, pourquoi la lire avant de l'installer | 20 min |
| 12 | [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md) | Pourquoi un agent oublie, ce que l'on range sous le mot « mémoire », et comment retrouver les mêmes instructions, les mêmes notes et les mêmes skills sur tous vos appareils | 25 min |
| 13 | [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md) | Deux questions pour chaque connexion : par où passe l'agent (connecteur MCP, ligne de commande, navigateur) et comment il prouve qu'il a le droit (clé API, OAuth) | 25 min |
| 14 | [Les agents IA et le navigateur web](agents-ia-navigateur-web.md) | Comment un agent lit et pilote un site web, ses limites, et ce qu'il faut savoir sur les paiements et les mots de passe | 20 min |
| 15 | [Les secrets et les agents IA](secrets-agents-ia-openbao-infisical.md) | Pourquoi ne pas coller un mot de passe dans une conversation, ce qu'est un coffre-fort de secrets (OpenBao, Infisical), et les limites de cette protection | 20 min |

### Module 5 — Un agent au quotidien

À quoi ressemblent les journées avec un agent proactif. Environ 35 min.

| N° | Page | Ce que vous y apprenez | Durée |
|---|---|---|---|
| 16 | [Les actions proactives des agents IA](actions-proactives-agents-ia.md) | Briefing du matin, brouillons de mails, relances, veille, surveillance ; quand une règle fixe suffit et quand il faut un agent | 20 min |
| 17 | [Parler à son agent IA](parler-a-son-agent-ia-vocal-telephone.md) | Message vocal, mode vocal en direct, agent vocal téléphonique : trois usages à distinguer, et les règles de vie privée | 15 min |

### Module 6 — Pour finir

La sécurité, la vue d'ensemble, puis deux pages de référence. Environ 1 h, hors glossaire.

| N° | Page | Ce que vous y apprenez | Durée |
|---|---|---|---|
| 18 | [Sécurité et limites des agents IA](securite-limites-agents-ia.md) | L'injection de prompt et le trio dangereux, le feu tricolore, le moindre privilège, vos données, l'usage au travail, et une checklist | 20 min |
| 19 | [La carte de l'atelier](carte-atelier-agents-ia.md) | Toutes les pièces du cours réunies sur une seule carte : poste de travail, mémoire commune, serveur loué et ses services, accès privé | 25 min |
| 20 | [Repères du moment](reperes-prix-disponibilites.md) | La seule page datée du cours : formules et ordres de prix, conditions d'accès, produits renommés ou arrêtés | 15 min |
| 21 | [Glossaire](glossaire-ia.md) | Tous les mots du cours, chacun en une ou deux phrases | À consulter au besoin |

## Par où commencer

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Deux heures devant vous ? Voici les cinq pages à lire en premier. »
- « Vingt minutes par jour, une page à la fois : le cours se termine en trois semaines. »
Message clé : Cinq pages donnent l'essentiel en deux heures ; le cours complet demande environ sept heures et se lit dans l'ordre, une page à la fois.
-->

### Le minimum en deux heures

Cinq pages donnent l'essentiel, en un peu moins de deux heures :

1. [Comprendre l'IA générative](comprendre-ia-generative-llm.md) (25 min) : ce qu'est un modèle, et ce qu'il n'est pas.
2. [Bien demander et bien vérifier](bien-utiliser-ia-prompt-verification.md) (20 min) : les deux gestes qui servent avec toutes les IA.
3. [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md) (35 min) : ce qu'est un agent, et comment travailler avec lui.
4. [Choisir son type d'IA](choisir-son-type-agent-ia.md) (15 min) : quelle famille pour quel besoin.
5. [Sécurité et limites des agents IA](securite-limites-agents-ia.md) (20 min) : les règles à connaître avant de laisser un agent agir.

### Tout le cours

Comptez environ **7 heures**. Lisez les pages dans l'ordre : chaque module s'appuie sur les mots du précédent. À raison d'une page par jour, soit une vingtaine de minutes, vous arrivez au bout en trois semaines.

### Selon votre besoin

| Vous voulez… | Lisez |
|---|---|
| Mieux vous servir de votre chatbot | Le module 1 (pages 1 à 3) |
| Confier une première tâche à un agent | Les pages 1, 2 et 4, puis la page 18 |
| Comprendre ce que vous payez | Les pages 1 et 9, puis [Repères du moment](reperes-prix-disponibilites.md) |
| Préparer une installation sur un serveur | Les modules 3 et 4, puis la page 19 |

## Comment lire ce cours

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Voici comment utiliser cette formation pour en retenir quelque chose. »
- « Un mot souligné en pointillés ? Passez dessus : la définition s'affiche. »
Message clé : Les pages se suivent dans un ordre conseillé ; les définitions au survol, les encadrés, les tableaux comparatifs et les questions de révision aident à retenir l'essentiel.
-->

- **Suivez l'ordre** si vous débutez. Chaque page indique la précédente et la suivante en bas de page.
- **Les mots en pointillés** affichent leur définition quand vous passez dessus (ou quand vous les touchez, sur un téléphone). Toutes les définitions sont réunies dans le [glossaire](glossaire-ia.md).
- **Lisez les encadrés** : « Analogie » pour comprendre avec une image de la vie courante, « Exemple concret » pour voir une situation réelle, « Logiciels similaires » et « Pour aller plus loin » pour découvrir d'autres solutions, « Au travail » pour ce qui change quand vous utilisez une IA dans votre métier.
- **Ouvrez les schémas en grand** : cliquez sur un schéma (ou touchez-le, sur un téléphone) pour l'afficher seul et l'agrandir.
- **Regardez les tableaux comparatifs** : chaque fois que deux notions proches peuvent être confondues, un tableau les met côte à côte.
- **Faites les questions de révision** à la fin de chaque page **avant** d'ouvrir le corrigé, qui est replié exprès.

!!! info "Rien à installer pour lire ce cours"
    Ce cours est **théorique** : il ne contient ni procédure d'installation, ni commande à taper. Vous pouvez tout lire depuis votre téléphone. Vous pouvez aussi ouvrir un chatbot à côté pour essayer ce que vous lisez.

## Et ensuite : les travaux pratiques

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Vous avez compris la théorie ? La suite se passe les mains sur le clavier. »
- « D'abord comprendre, ensuite installer : c'est l'ordre de cette formation. »
Message clé : Ce cours est la partie théorique ; des travaux pratiques viendront ensuite et montreront l'installation pas à pas.
-->

Ce cours pose les notions. Des **travaux pratiques** viendront ensuite : ils montreront, pas à pas, les installations et les commandes que ces pages laissent de côté. La page [La carte de l'atelier](carte-atelier-agents-ia.md) donne déjà une vue d'ensemble d'une installation complète.

## Ce qui change, et ce qui reste

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Les noms et les prix changent tous les mois. Les principes, eux, restent. »
- « Pourquoi ce cours ne donne aucun prix… sauf dans une page. »
Message clé : Les pages du cours expliquent des principes durables ; tout ce qui se périme (prix, formules, conditions d'accès, changements de nom) est réuni dans la page « Repères du moment ».
-->

Dans ce domaine, les produits changent de nom, de formule ou de conditions d'accès plusieurs fois par an. Les pages de ce cours ne donnent donc **ni prix, ni conditions d'accès** : elles expliquent des principes, qui changent peu.

Tout ce qui se périme est réuni dans une seule page, datée et mise à jour à part : [Repères du moment](reperes-prix-disponibilites.md). Avant de vous abonner ou d'installer un logiciel, lisez-la, puis vérifiez sur le site officiel de l'éditeur.

Les **notions** que vous allez apprendre (modèle, contexte, agent, harness, skill, mémoire, connecteur, secret) vous serviront à situer un logiciel que vous ne connaissez pas encore.

## Pour aller plus loin sur le wiki

Le wiki contient aussi des tutoriels pratiques sur l'IA, rangés dans la catégorie [IA](../../ia/index.md). Ils s'adressent à un public plus technique. Par exemple :

- [Installer et utiliser Ollama pour exécuter des LLM en local](../../ia/installer-utiliser-ollama-llm-local.md)
- [Connecter Open WebUI à Ollama (votre propre ChatGPT local)](../../ia/connecter-open-webui-ollama-chatgpt-local.md)
- [Créer une équipe d'agents IA autonomes avec CrewAI et Ollama](../../ia/creer-agents-autonomes-crewai-ollama.md)
- [Déploiement de Paperclip derrière Cosmos Server](../../ia/deploiement-paperclip-dans-cosmos-server.md)

---

Partie suivante : [Comprendre l'IA générative](comprendre-ia-generative-llm.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
