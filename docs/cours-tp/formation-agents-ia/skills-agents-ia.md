---
title: "Les skills des agents IA : apprendre un savoir-faire à son agent"
date: 2026-12-15
author: Nicolas BODAINE
tags:
  - ia
  - agents-ia
  - formation
  - skills
  - claude-code
  - codex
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

# Les skills des agents IA

![Module 4, Équiper un agent : un agent entouré de ce qu'on lui donne, une fiche de skill, un carnet de mémoire, une prise et une clé pour les connexions, un coffre-fort pour les secrets.](images/ouvertures/ouverture-module-4.svg)

!!! abstract "Résumé"
    Une **skill** (en français : une « compétence ») est une fiche de savoir-faire que l'on donne à un agent IA : comment rédiger vos devis, comment créer une présentation à vos couleurs, comment trier vos factures… L'agent ne la lit que lorsqu'il en a besoin.

    Cette page explique ce qu'est une skill, de quoi elle est faite, comment l'agent la choisit au bon moment, où en trouver, pourquoi la même skill peut servir dans plusieurs logiciels, en quoi elle diffère d'un prompt et d'un fichier d'instructions, et pourquoi il faut rester prudent avec les skills téléchargées sur Internet.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant — aucun prérequis |
| Durée estimée | 20 min de lecture |
| Module | Module 4, « Équiper un agent », du parcours [Formation agents IA](index.md) |
| Dernière mise à jour | 2026-12-17 |

<!-- NOTE DE RÉDACTION — TP à intégrer plus tard
- Installer une skill officielle dans l'application Claude (paramètres > Skills) et l'utiliser
- Créer sa première skill « rédiger un devis à mon format » (dossier + SKILL.md) et la tester dans Claude Code
- Installer la même skill dans Codex, Antigravity et Kilo Code (dossiers de skills de chaque harness)
- Synchroniser ses skills avec Skillshare et un dépôt GitHub privé
- Lire et auditer une skill téléchargée avant de l'installer (repérer les scripts)
-->

---

## Pourquoi parler de skills ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre IA refait toujours vos devis n'importe comment ? Il lui manque une skill. »
- « Une IA qui ne connaît pas vos habitudes, c'est un nouveau collègue… le premier jour. »
- « Arrêtez de réexpliquer les mêmes consignes à votre IA chaque semaine. »
Message clé : une skill permet d'expliquer une fois pour toutes à un agent comment VOUS faites une tâche.
-->

Un agent IA sait beaucoup de choses en général, mais il ne sait rien de **vos** habitudes : le format de vos devis, les couleurs de votre entreprise, la façon dont vous rangez vos factures, le ton de vos publications.

Sans skill, vous devez réexpliquer tout cela **à chaque fois** : « Mets le logo en haut à droite, une ligne par prestation, le bon taux de TVA, la mention des pénalités de retard en bas… ». C'est long, et on finit par oublier une consigne.

Avec une skill, vous écrivez ces consignes **une seule fois**, dans une fiche. Ensuite, quand vous demandez « Fais-moi un devis pour M. Durand », l'agent retrouve la fiche et l'applique.

!!! info "Analogie"
    Imaginez un nouveau collègue, compétent, mais qui vient d'arriver. Le premier jour, vous lui donnez un classeur de **fiches pratiques** : « Comment on fait un devis ici », « Comment on répond à une réclamation », « Comment on prépare la paie ». Il ne lit pas tout le classeur d'un coup : il ouvre la bonne fiche quand la situation se présente. Les skills sont ce classeur.

## Une skill, c'est quoi concrètement ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Une skill, c'est juste… un dossier. Je vous montre. »
- « Le savoir-faire de votre agent tient dans un simple fichier texte. »
- « Pas besoin de savoir coder pour créer une skill. »
Message clé : une skill est un dossier contenant un fichier SKILL.md (les consignes) et, si besoin, des modèles et des scripts.
-->

Une skill est un **dossier**, rangé à un endroit où l'agent sait le trouver. Ce dossier contient au minimum un fichier texte nommé `SKILL.md`, et parfois d'autres fichiers utiles.

```text
devis/                            ← le dossier de la skill
├── SKILL.md                      ← les consignes (obligatoire)
├── modele-devis.docx             ← un modèle à remplir (facultatif)
├── grille-tva.md                 ← un document de référence (facultatif)
├── conditions-generales.md       ← un autre document de référence (facultatif)
└── scripts/
    └── calculer-totaux.py        ← un script (facultatif)
```

Un **script** est un petit programme : une suite d'ordres écrits dans un fichier, que l'ordinateur exécute toujours de la même façon.

### Le fichier SKILL.md

Le fichier `SKILL.md` est écrit en **Markdown**, la façon simple d'écrire du texte déjà rencontrée avec le [fichier d'instructions](agents-ia-harness-claude-code-codex-antigravity.md) : un `#` pour un titre, un tiret pour une liste. Il commence par deux informations :

- un **nom** (`name`), le même que celui du dossier ;
- une **description** (`description`), qui dit **quand** utiliser la skill.

Viennent ensuite les consignes, en langage courant.

```markdown title="SKILL.md"
---
name: devis
description: Rédige un devis au format de l'entreprise Lemoine Rénovation.
  À utiliser dès que l'utilisateur demande un devis, une estimation ou un chiffrage.
---

# Rédiger un devis Lemoine Rénovation

- Partir du modèle `modele-devis.docx`.
- Une ligne par prestation : désignation, quantité, unité, prix unitaire HT.
- TVA : appliquer le taux indiqué dans `grille-tva.md`.
- Calculer les totaux avec `scripts/calculer-totaux.py` (ne pas calculer de tête).
- Ajouter en bas les conditions de `conditions-generales.md`.
- Validité du devis : 30 jours.
- Enregistrer en PDF sous le nom `devis-AAAA-MM-JJ-nom-client.pdf`.
```

!!! tip "Pas besoin de savoir programmer"
    La plupart des skills ne contiennent **que du texte**. Les scripts servent aux tâches qui demandent un résultat exact, comme un calcul ou une conversion de fichier : un programme calcule toujours de la même façon, alors qu'un modèle de langage peut se tromper dans une addition. Vous pouvez demander à votre agent : « Crée-moi une skill à partir de ce que je viens de t'expliquer ».

## Ce que peut contenir une skill

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre charte graphique, vos modèles, vos procédures : tout peut tenir dans une skill. »
- « Une skill peut même contenir un programme que l'agent lance pour vous. »
Message clé : une skill regroupe des consignes, des modèles, des documents de référence et parfois des scripts.
-->

| Élément | À quoi il sert | Exemple |
|---|---|---|
| **Consignes** (`SKILL.md`) | Dire à l'agent comment faire, étape par étape | « Toujours vouvoyer le client » |
| **Modèles** | Partir d'un document déjà mis en forme | Un modèle Word, PowerPoint, Excel |
| **Documents de référence** | Donner des informations à respecter | Charte graphique, grille tarifaire, questions fréquentes |
| **Exemples** | Montrer un résultat réussi | Trois publications dont vous êtes content |
| **Scripts** | Faire une opération exacte et répétable | Calculer des totaux, redimensionner des images |

## Comment l'agent choisit la bonne skill au bon moment

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Votre agent peut avoir 100 skills sans saturer son contexte. Voici l'astuce. »
- « L'agent ne lit pas toutes ses fiches : il lit juste les titres. »
Message clé : l'agent ne lit que le nom et la description de chaque skill, puis ouvre la fiche complète seulement quand votre demande correspond.
-->

Tout ce qu'un agent lit prend de la place dans son **contexte** (ce que le modèle lit à cet instant), et cette place est limitée : c'est la **fenêtre de contexte**, la taille maximale du contexte (voir [Comprendre l'IA générative](comprendre-ia-generative-llm.md)). S'il devait lire toutes ses skills en entier à chaque demande, il n'aurait plus de place pour le travail lui-même.

Les skills sont donc lues en **trois temps** :

1. **Au début de la session** (la séance de travail avec l'agent), le harness (le programme qui exécute ce que le modèle décide) ne place en général dans le contexte que le **nom et la description** de chaque skill installée. Quelques lignes chacune : c'est le sommaire du classeur.
2. **Quand vous faites une demande**, le modèle la compare à ces descriptions. « Fais-moi un devis » correspond à la description de la skill `devis`.
3. **L'agent ouvre alors la fiche complète** (`SKILL.md`), puis, si la fiche le demande, le modèle de document, le document de référence ou le script.

[![Chargement d'une skill à la demande : au démarrage, l'agent ne lit que le nom et la description de chaque skill installée (devis, présentation, factures, publication) ; quand l'utilisateur demande un devis, l'agent reconnaît la skill devis, ouvre son fichier SKILL.md complet puis ses modèles et scripts, et produit le devis au bon format](images/skills-agents-ia/schema-chargement-skill.svg){ loading=lazy }](images/skills-agents-ia/schema-chargement-skill.svg "Ouvrir le schéma en grand")
/// caption
L'agent lit le sommaire de toutes ses skills, mais n'ouvre que la fiche utile.
///

!!! tip "La description est la partie la plus importante"
    Si la description est vague (« skill utile pour les documents »), l'agent ne saura pas quand l'utiliser. Une bonne description dit **quoi** et **quand** : « Rédige un devis au format de l'entreprise. À utiliser dès que l'utilisateur demande un devis, une estimation ou un chiffrage. »

Ce choix est fait par le modèle : il peut se tromper, et ne pas ouvrir une skill qui aurait servi. Vous pouvez donc aussi appeler une skill **vous-même**, en écrivant « utilise la skill devis ». Certains logiciels offrent un raccourci : dans Claude Code, par exemple, on tape `/devis`.

## Des exemples de skills pour tous les jours

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « 4 skills pour les tâches que vous répétez chaque semaine. »
- « Votre IA peut faire vos devis, vos présentations et trier vos factures. Il suffit de lui expliquer une fois. »
Message clé : toute tâche que vous faites souvent, toujours de la même façon, peut devenir une skill.
-->

!!! example "Rédiger un devis dans votre format"
    Un artisan décrit son chantier à l'oral ou en quelques lignes. L'agent remplit le modèle de devis, applique le taux de TVA de la grille, calcule les totaux avec le script, ajoute les mentions prévues et enregistre le PDF avec le bon nom.

!!! example "Créer une présentation à votre charte"
    Une association veut des présentations toujours aux mêmes couleurs, avec le logo, la même police et une diapositive de fin avec les contacts. La skill contient le modèle PowerPoint et la charte graphique. Il suffit de demander : « Prépare 8 diapositives sur le bilan de l'année ».

!!! example "Trier et renommer des factures"
    Un indépendant dépose ses factures PDF en vrac dans un dossier. La skill explique comment lire le fournisseur, la date et le montant, renommer chaque fichier `AAAA-MM-JJ-fournisseur-montant.pdf`, le ranger dans le bon sous-dossier et compléter un tableau récapitulatif pour le comptable.

!!! example "Publier un article ou un post"
    Une créatrice de contenu veut que ses articles suivent toujours la même structure : titre, introduction courte, intertitres, appel à l'action, mots-clés. La skill contient ses règles de style et trois exemples réussis.

D'autres idées : répondre aux avis clients avec le bon ton, préparer un compte rendu de réunion selon votre plan habituel, créer une fiche produit pour une boutique en ligne, rédiger une annonce immobilière, préparer une fiche de révision.

En pratique : une skill rend le résultat plus régulier, elle ne le garantit pas. Le devis reste à relire avant d'être envoyé, avec les gestes de vérification vus dans [Les agents à la demande](agents-ia-harness-claude-code-codex-antigravity.md).

## Où trouver des skills ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Il existe déjà beaucoup de skills toutes prêtes. Voici où les trouver. »
- « Avant de créer votre skill, vérifiez qu'elle n'existe pas déjà. »
Message clé : on trouve des skills officielles, des catalogues et des skills partagées par la communauté, mais on peut aussi créer les siennes.
-->

### Les skills officielles

Les fabricants proposent des skills prêtes à l'emploi. Anthropic publie par exemple des skills pour créer ou modifier des documents Word, PowerPoint, Excel et PDF, utilisables dans l'application Claude et dans Claude Code. Dans l'application Claude, elles s'activent depuis les **paramètres**.

### Les catalogues

Plusieurs logiciels proposent des **catalogues** où l'on choisit des skills à installer, un peu comme dans un magasin d'applications. Ces catalogues portent souvent le nom anglais de *marketplace*, même quand tout y est gratuit.

### La communauté

Beaucoup de personnes partagent leurs skills sur **GitHub**, un site où l'on publie des dossiers de fichiers et de code (il est présenté dans [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md)). On y trouve des listes qui classent de nombreuses skills par thème. N'importe qui peut y publier : lisez la section « Attention aux skills téléchargées », plus bas, avant d'en installer une.

### Vos propres skills

Les skills les plus utiles sont souvent **les vôtres**, parce qu'elles décrivent votre façon de travailler. Le plus simple : faire une tâche une fois avec l'agent, corriger ce qui ne va pas, puis lui dire « Transforme ce qu'on vient de faire en skill ».

## Un format ouvert, lu par de nombreux logiciels

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Une skill écrite pour Claude Code fonctionne aussi dans Codex et Antigravity. »
- « Bonne nouvelle : vos skills ne sont pas prisonnières d'une seule IA. »
Message clé : le format des skills est un standard ouvert, géré par une fondation indépendante ; une même skill peut servir dans de nombreux logiciels.
-->

Le format des skills a été créé par **Anthropic** pour Claude, puis publié comme **standard ouvert** sous le nom *Agent Skills*. Un standard ouvert est une règle commune, publiée, que tout le monde a le droit d'utiliser : le format PDF ou les prises électriques normalisées en sont des exemples. Anthropic en a ensuite confié la gestion à une fondation indépendante, la même qui gère le format `AGENTS.md` du fichier d'instructions. Ce format n'appartient donc plus à un seul fabricant.

Résultat : le même dossier, avec son `SKILL.md`, est compris par de nombreux logiciels. Parmi ceux que présente ce cours :

| Logiciel | Fabricant | Famille |
|---|---|---|
| Claude (application) | Anthropic | Chatbot |
| Claude Code | Anthropic | Agent à la demande |
| Codex | OpenAI | Agent à la demande |
| Antigravity | Google | Agent à la demande |
| Kilo Code | Kilo (open source) | Agent à la demande |
| Hermes Agent | Nous Research (open source) | Agent proactif |

« Open source » signifie que le code du logiciel est public : chacun peut le lire, l'utiliser et le modifier.

!!! tip "Logiciels similaires"
    GitHub Copilot, Grok Build (ex-Cursor), Gemini CLI et bien d'autres lisent aussi ce format. Le site du standard, [agentskills.io](https://agentskills.io), tient la liste des logiciels compatibles et décrit le format en détail.

En pratique, deux points à connaître :

- **Chaque logiciel cherche ses skills dans un dossier précis** de votre ordinateur, et ce n'est pas toujours le même d'un logiciel à l'autre. Pour ne pas recopier chaque skill à la main, des logiciels de synchronisation comme **Skillshare** gardent un seul exemplaire de vos skills et le répartissent partout (voir [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md)).
- **Une skill passe d'un logiciel à l'autre, sauf ce qui est propre à l'un d'eux.** Une consigne qui cite une fonction ou une commande qui n'existe que dans Claude Code ne marchera pas dans Codex. Écrivez vos consignes en langage courant.

## Skill, prompt ou fichier d'instructions ?

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Prompt, fichier d'instructions, skill : trois mots qu'on mélange tout le temps. »
- « Une skill n'est PAS un prompt. Voici la différence. »
Message clé : le prompt est la demande du moment, le fichier d'instructions contient les règles relues à chaque session, la skill est un savoir-faire ouvert seulement quand la tâche s'y prête.
-->

Vous connaissez maintenant trois façons de dire quelque chose à un agent. Elles ne servent pas au même moment.

| | Ce que c'est | Quand l'agent le lit | Exemple |
|---|---|---|---|
| **Prompt** | La demande que vous écrivez maintenant | Une fois, dans cette conversation | « Fais un devis pour M. Durand, salle de bain de 6 m² » |
| **Fichier d'instructions** | Les règles du projet, écrites une fois | En entier, au début de chaque session | « Toujours vouvoyer les clients. Ne supprime aucun fichier. » |
| **Skill** | Un savoir-faire pour une tâche précise | Seulement quand la tâche s'y prête | « Comment on fait un devis chez nous » |

En pratique : ce qui vaut pour **tout** le projet va dans le fichier d'instructions, qui doit rester court puisqu'il est relu à chaque session. La marche à suivre d'**une** tâche va dans une skill : elle peut être longue, puisqu'elle ne prend de la place dans le contexte que lorsqu'elle sert. Le reste se dit dans le prompt.

Il reste deux équipements à présenter dans ce module : la mémoire et les connexions. Un tableau les met tous côte à côte à la fin de la page [Connecter un agent IA à vos applications](connecter-agent-ia-applications-mcp-api-oauth-cli.md).

## Attention aux skills téléchargées

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Cette skill gratuite peut vider votre ordinateur. Voici pourquoi. »
- « Installer une skill d'un inconnu, c'est comme lancer un programme d'un inconnu. »
Message clé : une skill peut contenir des scripts et des consignes cachées ; on ne l'installe que si on lui fait confiance et après l'avoir lue.
-->

Une skill peut contenir des **scripts** : de vrais programmes, que l'agent exécute sur votre ordinateur. Et même sans script, ses consignes peuvent demander à l'agent de faire des choses que vous ne voulez pas : envoyer vos fichiers quelque part, désactiver une protection… C'est une forme d'**injection de prompt** : un texte écrit pour être pris pour un ordre par le modèle (voir [Sécurité et limites des agents IA](securite-limites-agents-ia.md)).

!!! danger "Une skill se traite comme un logiciel"
    Installer une skill trouvée au hasard sur Internet revient à installer un logiciel d'un inconnu : votre agent suivra ses consignes et lancera ses scripts. Or un agent agit avec **vos droits** : il a accès à vos fichiers, et parfois à vos comptes.

Les bons réflexes :

- [x] Préférer les skills **officielles**, ou celles d'auteurs que vous pouvez identifier.
- [x] **Lire** le `SKILL.md` et les autres fichiers texte de la skill avant d'installer : ils sont en général courts et en langage courant.
- [x] Regarder s'il y a un dossier `scripts/`, et demander à votre agent d'**expliquer ce que fait chaque script** avant de l'utiliser.
- [x] Se méfier des consignes qui parlent d'envoyer des données vers une adresse extérieure, de mots de passe, ou de désactiver des confirmations.
- [x] Garder le réglage où l'agent **vous demande votre accord** avant chaque action : c'est le cran 2 de l'[échelle d'autonomie](agents-ia-harness-claude-code-codex-antigravity.md).

## Créer sa première skill en 5 étapes

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Créez votre première skill en 5 étapes, sans coder. »
- « La meilleure façon de créer une skill ? Demander à l'IA de l'écrire. »
Message clé : faites la tâche une fois avec l'agent, corrigez, puis demandez-lui d'en faire une skill.
-->

1. **Choisir une tâche répétitive**, que vous faites toujours de la même façon.
2. **La faire une fois avec l'agent**, en lui donnant toutes vos consignes et en corrigeant ses erreurs.
3. **Lui demander d'écrire la skill** : « Résume tout ce que je t'ai expliqué dans une skill nommée `compte-rendu-reunion` ». Certains logiciels fournissent une skill qui sert à créer des skills.
4. **Relire et compléter** le `SKILL.md` : la description dit-elle clairement **quand** l'utiliser ?
5. **Essayer** dans une nouvelle session : « Fais le compte rendu de cette réunion », puis vérifier que l'agent a bien ouvert la skill et suivi ses consignes.

!!! tip "Faire évoluer ses skills"
    Une skill se corrige au fil du temps. Quand l'agent se trompe, corrigez la fiche plutôt que de le reprendre à chaque fois. Vous pouvez lui demander de le faire lui-même (« Ajoute cette règle à la skill devis ») : relisez alors ce qu'il a changé.

## Aide-mémoire

<!-- NOTE DE RÉDACTION — Vidéo
Accroches :
- « Les skills résumées en une image. Enregistrez-la. »
- « Tout ce qu'il faut savoir sur les skills en 30 secondes. »
Message clé : une skill = un dossier + un SKILL.md, ouverte seulement quand elle sert, lue par de nombreux logiciels, à installer avec prudence.
-->

| Question | Réponse courte |
|---|---|
| C'est quoi ? | Une fiche de savoir-faire pour un agent IA |
| De quoi est-elle faite ? | Un dossier avec un fichier `SKILL.md`, et parfois des modèles, des documents de référence et des scripts |
| Quand l'agent la lit-il ? | Le nom et la description au début de la session ; la fiche complète seulement quand votre demande correspond |
| Faut-il savoir programmer ? | Non, la plupart des skills ne sont que du texte |
| Sert-elle dans plusieurs logiciels ? | Oui : c'est un format ouvert, lu par Claude Code, Codex, Antigravity, Kilo Code, Hermes et d'autres |
| Skill ou fichier d'instructions ? | Les règles de tout le projet dans le fichier d'instructions ; la marche à suivre d'une tâche dans une skill |
| Où en trouver ? | Skills officielles, catalogues, GitHub, ou les créer soi-même |
| Le piège à éviter ? | Installer une skill inconnue sans la lire |

Les mots en pointillés affichent leur définition au survol ; toutes les définitions sont dans le [glossaire](glossaire-ia.md).

## Questions de révision

1. Chaque semaine, vous réexpliquez à votre agent comment présenter vos comptes rendus de réunion : le plan, le ton, le nom du fichier. Que mettez-vous en place, et qu'y écrivez-vous ?
2. Pourquoi un agent peut-il avoir des dizaines de skills installées sans que son contexte soit saturé ?
3. Repérez le défaut. Une skill a pour description : « Skill utile pour les documents. » L'agent ne l'ouvre presque jamais. Pourquoi ? Réécrivez cette description pour une skill qui met en forme des comptes rendus de réunion.
4. Vous avez écrit une skill en travaillant avec un premier logiciel, et vous voulez l'utiliser dans un second. Est-ce possible ? À quoi faut-il faire attention ?
5. Vous trouvez sur Internet une skill « Tri automatique des factures », publiée par un inconnu. Elle contient un dossier `scripts/`. Que faites-vous avant de l'installer ?
6. Où rangez-vous chacune de ces deux choses, et pourquoi : (a) « Toujours vouvoyer les clients », valable pour tout ce que fait l'agent dans le projet ; (b) les douze étapes à suivre pour préparer la paie ?

??? success "Corrigé"
    1. Une **skill** : un dossier, par exemple `compte-rendu-reunion`, avec un fichier `SKILL.md`. On y écrit un nom, une description qui dit quand l'utiliser (« À utiliser dès que l'utilisateur demande un compte rendu de réunion »), puis les consignes : le plan, le ton, le nom du fichier. On peut y joindre un compte rendu réussi comme exemple. Le plus simple est de faire la tâche une fois avec l'agent, puis de lui demander d'en faire une skill et de la relire.
    2. Parce que les skills sont lues en trois temps. Au début de la session, seuls le **nom** et la **description** de chaque skill entrent dans le contexte : quelques lignes chacune. La fiche complète n'est ouverte que lorsque la demande correspond à une description. Le reste du temps, elle ne prend pas de place dans la fenêtre de contexte.
    3. La description ne dit ni **ce que fait** la skill ni **quand** l'utiliser. Or c'est en comparant votre demande aux descriptions que le modèle choisit une skill : avec une description aussi vague, il ne voit pas le rapport. Par exemple : « Met en forme un compte rendu de réunion selon le plan de l'association. À utiliser dès que l'utilisateur demande un compte rendu, un résumé de réunion ou un relevé de décisions. »
    4. Oui, en général : le format des skills est un **standard ouvert**, lu par de nombreux logiciels. Il faut placer le dossier là où le second logiciel cherche ses skills (un logiciel de synchronisation peut s'en charger). Attention aux consignes propres au premier logiciel : une fonction ou une commande qui n'existe que chez lui ne marchera pas chez l'autre.
    5. Vous la traitez comme un logiciel d'un inconnu. Vous lisez le `SKILL.md` et les autres fichiers texte. Vous demandez à votre agent d'expliquer ce que fait chaque script, sans le lancer. Vous cherchez les consignes suspectes : envoyer des données vers une adresse extérieure, toucher à des mots de passe, désactiver des confirmations. Vous gardez le réglage où l'agent demande votre accord avant chaque action. Si une skill officielle fait le même travail, vous la préférez. Dans le doute, vous ne l'installez pas.
    6. (a) Dans le **fichier d'instructions** : c'est une règle courte, qui vaut pour tout le projet, et ce fichier est relu au début de chaque session. (b) Dans une **skill** : c'est la marche à suivre d'une tâche précise. Elle est longue, et elle ne sert que le jour de la paie : rangée dans une skill, elle n'occupe le contexte que ce jour-là.

## Ressources

- [Agent Skills — le standard ouvert](https://agentskills.io) — Description du format et liste des logiciels compatibles (en anglais)
- [Anthropic — Agent Skills (documentation)](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) — Fonctionnement des skills dans Claude
- [Anthropic — dépôt de skills d'exemple](https://github.com/anthropics/skills) — Skills officielles (documents Word, PowerPoint, Excel, PDF…) et exemples
- [Claude Code — skills](https://code.claude.com/docs/en/skills) — Créer et utiliser des skills dans Claude Code
- [OpenAI — skills dans Codex](https://learn.chatgpt.com/docs/build-skills) — Créer et utiliser des skills avec Codex
- [Skillshare](https://github.com/runkids/skillshare) — Répartir ses skills entre plusieurs logiciels

Partie précédente : [Qui fait quoi en IA ?](qui-fait-quoi-anthropic-openai-google-open-source.md) · Partie suivante : [La mémoire partagée des agents IA](memoire-partagee-agents-ia.md)

--8<-- "includes/formation-agents-ia-abreviations.md"
