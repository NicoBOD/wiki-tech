---
title: "Comprendre le cadre réglementaire"
date: 2026-12-16
author: Nicolas BODAINE
tags:
  - cours
  - conformite
  - securite
  - nis2
  - rgpd
difficulty: intermédiaire
os: Indépendant du système (RGAA 4.1.2, RGPD, guides ANSSI)
status: publié
---

<!-- ============================================================ -->
<!-- ⚠️ RAPPEL IMPORTANT :                                          -->
<!-- Pensez TOUJOURS à ajouter une entrée dans le fichier d'index  -->
<!-- (index.md) du dossier correspondant (ex: docs/cloud/index.md) -->
<!-- afin de référencer ce nouvel article et permettre aux         -->
<!-- visiteurs de le trouver et de cliquer dessus !                -->
<!-- ============================================================ -->

# Comprendre le cadre réglementaire

!!! abstract "Résumé"
    Cette partie pose le décor : pourquoi la sécurité et la protection des données sont devenues des **obligations**, quels textes s'appliquent, qui contrôle, et comment distinguer une **loi**, une **norme** et une **recommandation**. Elle présente aussi **Pédalune**, l'entreprise fictive suivie dans tout le parcours.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 45 min de cours et de questions |
| Version décrite | Textes en vigueur au 16 décembre 2026 |
| Place dans le parcours | Partie 1 sur 8 du parcours [Conformité : ANSSI, RGPD et RGAA](index.md) |
| Dernière mise à jour | 2026-12-16 |

---

!!! question "Avant de commencer : vrai ou faux ?"
    Répondre sans chercher, et noter ses réponses. Elles seront reprises à la fin de la [partie 8](08-defi-final.md).

    1. Les guides de l'ANSSI sont obligatoires pour toutes les entreprises.
    2. Une adresse IP peut être une donnée personnelle.
    3. Il faut garder les journaux le plus longtemps possible.
    4. Les week-ends ne comptent pas dans le délai de 72 heures.
    5. Un outil automatique suffit pour dire qu'un site est accessible.

## 1. Pourquoi un administrateur doit connaître le droit

Un administrateur d'infrastructure détient les clés de presque tout : comptes, sauvegardes, journaux, bases de données. Ses choix techniques ont donc des **conséquences juridiques**, souvent sans qu'il s'en rende compte :

- garder les journaux « pour toujours, au cas où » peut enfreindre le RGPD ;
- laisser un VPN mal protégé peut coûter des millions d'euros à l'entreprise ;
- choisir un outil interne inutilisable au clavier peut empêcher un collègue de travailler.

!!! example "Un cas réel : 42 millions d'euros"
    En octobre 2024, un attaquant s'introduit dans le système d'information de Free et de Free Mobile et accède aux données de **24 millions de contrats**. En janvier 2026, la CNIL prononce deux amendes : **27 millions d'euros** pour Free Mobile et **15 millions** pour Free. Parmi les reproches : une authentification au **VPN** pas assez robuste, une **détection** des comportements anormaux inefficace et, pour Free Mobile, des données d'anciens abonnés **jamais triées ni supprimées**.

    Ces trois reproches portent sur des sujets d'administration d'infrastructure.

### 1.1 Trois enjeux différents

| Enjeu | Question posée | Qui est protégé ? | Référence du parcours |
|---|---|---|---|
| **Sécurité du système d'information** | Le système résiste-t-il aux attaques et aux pannes ? | L'organisation et ceux qui en dépendent | ANSSI, NIS 2 |
| **Protection des données personnelles** | A-t-on le droit de faire cela avec ces données ? | Les personnes | RGPD, CNIL |
| **Accessibilité numérique** | Tout le monde peut-il utiliser le service ? | Les utilisateurs, dont les personnes handicapées | RGAA |

![Trois cercles qui se recoupent : sécurité, données personnelles et accessibilité. Au centre, la page de connexion](images/schema-trois-enjeux.svg){ loading=lazy }
/// caption
Les trois enjeux se recoupent. Au centre, la page de connexion : elle doit être sûre, respectueuse des données et utilisable par tous.
///

!!! example "L'image de l'immeuble"
    La **sécurité**, c'est la serrure de la porte. La **protection des données**, c'est le gardien qui n'ouvre pas le courrier des habitants. L'**accessibilité**, c'est la rampe et l'ascenseur. Une bonne serrure ne remplace ni l'un ni l'autre.

Les trois se croisent, mais aucun ne remplace les autres. Un serveur parfaitement sécurisé peut héberger un fichier illégal, et un site conforme au RGPD peut être inutilisable avec un **lecteur d'écran**, le logiciel qui lit les pages à voix haute aux personnes aveugles.

### 1.2 Les quatre critères de la sécurité

| Critère | Signification | Exemple de perte |
|---|---|---|
| **Disponibilité** | Le service fonctionne quand on en a besoin | Un rançongiciel chiffre les serveurs |
| **Intégrité** | L'information n'est pas modifiée à tort | Un tarif changé en base sans autorisation |
| **Confidentialité** | Seules les personnes autorisées y accèdent | Une sauvegarde téléchargée par un inconnu |
| **Preuve** (traçabilité) | On peut établir qui a fait quoi, et quand | Un compte « admin » partagé par trois personnes |

---

## 2. Loi, norme, recommandation : ne pas tout confondre

![Quatre niveaux, du plus obligatoire au plus facultatif : textes européens, textes français, normes et contrats, guides et recommandations](images/schema-niveaux-obligation.svg){ loading=lazy }
/// caption
En haut, ce qui oblige. En bas, ce qui guide, et qui dit comment faire concrètement.
///

| Type de texte | Force | Exemple |
|---|---|---|
| **Règlement européen** | S'applique directement dans tous les pays de l'Union | RGPD |
| **Directive européenne** | Fixe un objectif ; chaque pays doit voter une loi pour l'appliquer (la **transposition**) | NIS 2 |
| **Loi, ordonnance, décret** | Obligatoire en France | Loi Informatique et Libertés, article 47 de la loi du 11 février 2005 |
| **Norme** | Volontaire, sauf si une loi ou un contrat l'impose | ISO/IEC 27001, EN 301 549 |
| **Guide, recommandation** | Non obligatoire par défaut | Guides de l'ANSSI, recommandations de la CNIL |

!!! question "Si un guide n'est pas obligatoire, pourquoi le suivre ?"
    Parce que l'article 32 du RGPD demande des mesures de sécurité **« appropriées »**, sans les lister. Pour juger si une mesure était appropriée, on regarde l'**état de l'art**, et les guides de l'ANSSI et de la CNIL le décrivent. S'en écarter est possible, à condition de pouvoir **expliquer et documenter** pourquoi.

    C'est comme le manuel d'un fabricant : personne n'oblige à le lire, mais en cas d'accident on demandera pourquoi il n'a pas été suivi.

---

## 3. Les textes à connaître

![Frise chronologique : loi Informatique et Libertés en 1978, loi handicap en 2005, ANSSI en 2009, RGPD en 2018, RGAA 4 en 2019, accessibilité du commerce en ligne en 2025, vote de la loi NIS 2 en 2026](images/frise-reglementaire.svg){ loading=lazy }
/// caption
Près de cinquante ans de textes. Le rythme s'accélère depuis 2018.
///

### 3.1 Qui fait quoi ?

| Autorité | Domaine | Ce qu'elle fait |
|---|---|---|
| **ANSSI** | Cybersécurité | Publie les guides, aide les victimes, contrôle certains organismes |
| **CNIL** | Données personnelles | Conseille, contrôle et sanctionne |
| **Arcom** | Accessibilité des services publics en ligne | Contrôle et sanctionne |
| **DGCCRF** | Accessibilité de services vendus aux consommateurs, dont le commerce en ligne | Contrôle et sanctionne |

### 3.2 NIS 2 : la cybersécurité devient une obligation pour des milliers d'organismes

La directive européenne **NIS 2** (2022/2555) impose des mesures de cybersécurité à de nombreuses entités publiques et privées, dans des secteurs comme l'énergie, la santé, les transports, l'eau, les administrations ou le numérique. Elle distingue les **entités essentielles** et les **entités importantes**, surtout selon leur secteur et leur taille. En règle générale, elle vise les organismes d'au moins **50 salariés**, ou dont le chiffre d'affaires **et** le bilan dépassent **10 millions d'euros**. Certaines entités sont visées quelle que soit leur taille.

Elle prévoit notamment :

- une gestion des risques : sauvegardes, contrôle d'accès, gestion des vulnérabilités, sécurité des fournisseurs ;
- la **responsabilité des dirigeants**, qui approuvent et supervisent les mesures ;
- le signalement des incidents importants : alerte précoce sous **24 heures**, notification sous **72 heures**, rapport final sous **un mois**.

!!! warning "Où en est la France au 16 décembre 2026 ?"
    La loi qui transpose NIS 2 (loi « Résilience ») a été **adoptée définitivement par le Parlement le 15 décembre 2026**. À cette date, elle n'est pas encore promulguée, et ses décrets d'application restent à publier. Les obligations détaillées ne sont donc **pas encore applicables**, mais elles arrivent : c'est le moment de se préparer.

    L'ANSSI a publié en mars 2026 un document de travail, le **ReCyF** (Référentiel Cyber France), qui liste des mesures pour atteindre les objectifs de NIS 2. Vérifier l'état du texte sur [le dossier du Sénat](https://www.senat.fr/dossier-legislatif/pjl24-033.html) avant toute décision.

### 3.3 RGPD et accessibilité, en deux lignes

- Le **RGPD** s'applique depuis le **25 mai 2018** à tout organisme qui traite des données personnelles, quelle que soit sa taille ([partie 4](04-comprendre-le-rgpd.md)).
- L'**accessibilité numérique** est obligatoire pour le secteur public, pour les entreprises qui gèrent un service public à sa place (les **délégataires**) et pour les très grandes entreprises. Depuis le **28 juin 2025**, elle l'est aussi pour des services comme le commerce en ligne, sauf dans les très petites entreprises de moins de 10 salariés ([partie 6](06-comprendre-le-rgaa.md)).

---

## 4. Le fil rouge : l'entreprise Pédalune

**Pédalune** est une entreprise fictive, utilisée dans tous les exercices.

| Caractéristique | Valeur |
|---|---|
| Activité | Vente de vélos en ligne et en atelier |
| Service public délégué | Vélos en libre-service, confiés par la métropole (fictive) de **Valombre** |
| Effectif et chiffre d'affaires | 45 salariés, 9 millions d'euros par an (bilan : 6 millions) |
| Données | 8 400 clients, dont 1 150 abonnés avec leur IBAN |
| Équipe informatique | Claire Morel (administratrice) et un technicien ; un autre technicien, Jules Bastien, est parti le 30 avril 2026 |
| Protection des données | Un DPO externe, présent quelques jours par an |

Son infrastructure, au départ, tient dans un seul réseau `192.168.50.0/24` :

| Machine | Adresse | Rôle |
|---|---|---|
| `srv-web` | 192.168.50.10 | Site de vente et espace client (Debian, nginx) |
| `srv-bdd` | 192.168.50.11 | Base de données des clients |
| `srv-ad` | 192.168.50.12 | Annuaire Active Directory et fichiers |
| `srv-sauv` | 192.168.50.13 | Sauvegardes |
| Postes | 192.168.50.100 à .160 | Utilisateurs |
| Wi-Fi visiteurs | même réseau | Clients et fournisseurs de passage |

### 4.1 Mini-exercice : quels textes s'appliquent à Pédalune ?

Pour chaque texte, répondre **oui**, **non** ou **à vérifier**, et justifier en une phrase : RGPD, NIS 2, obligation d'accessibilité, guides de l'ANSSI.

??? success "Réponse"
    | Texte | Réponse | Justification |
    |---|---|---|
    | RGPD | **Oui** | Pédalune traite des données de clients et de salariés ; la taille ne compte pas |
    | NIS 2 | **A priori non, à vérifier** | La vente de vélos n'est pas un secteur listé, et Pédalune est sous les seuils. Mais la loi votée vise aussi les **métropoles** : Valombre pourra exiger des garanties par contrat. Le texte publié sera à relire |
    | Accessibilité | **Oui, à deux titres** | Délégataire d'un **service public** (vélos en libre-service), et **commerce en ligne** avec plus de 10 salariés |
    | Guides ANSSI | **Pas obligatoires, mais utiles** | Ils servent de référence pour prouver que la sécurité est « appropriée » |

---

!!! note "À retenir"
    - Une **loi** oblige, une **norme** engage ceux qui la choisissent, un **guide** montre le chemin.
    - Un guide n'est pas obligatoire, mais il sert de repère le jour d'un contrôle.
    - Sécurité, données personnelles et accessibilité se complètent. Aucune ne remplace les autres.

---

## 5. Questions de révision

1. Quelle est la différence entre un règlement et une directive de l'Union européenne ?
2. Un guide de l'ANSSI est-il obligatoire ? Pourquoi le suivre malgré tout ?
3. Le serveur de fichiers est bien sécurisé, mais il contient un tableau des maladies des salariés créé par un chef d'équipe. Le problème relève-t-il de la sécurité ou du RGPD ?
4. Dans l'affaire Free, citer deux défauts qui relèvent du travail d'un administrateur.
5. Pourquoi un compte « admin » partagé pose-t-il un problème de **preuve** ?

??? success "Corrigé"
    1. Un **règlement** s'applique directement dans tous les États (RGPD). Une **directive** doit être **transposée** par une loi nationale (NIS 2), d'où les délais et les différences entre pays.
    2. Non, sauf si une loi ou un contrat y renvoie. Mais il décrit l'état de l'art : il aide à choisir des mesures et à **justifier** ses choix en cas de contrôle.
    3. Du **RGPD** d'abord : une donnée de santé n'a pas à être collectée ainsi, même bien protégée. La sécurité ne rend pas un traitement légal.
    4. Par exemple : authentification VPN trop faible, détection inefficace des comportements anormaux, absence de purge des anciennes données.
    5. Les journaux montrent que « admin » a agi, mais pas **quelle personne**. On ne peut plus attribuer l'action à quelqu'un : elle n'est plus **imputable**.

## Ressources

- [Directive NIS 2 (texte officiel, EUR-Lex)](https://eur-lex.europa.eu/eli/dir/2022/2555/oj/fra) — les articles 21 (mesures) et 23 (signalement des incidents).
- [Dossier législatif de la loi Résilience (Sénat)](https://www.senat.fr/dossier-legislatif/pjl24-033.html) — toutes les étapes du texte français.
- [MesServicesCyber (ANSSI)](https://messervices.cyber.gouv.fr/) — guides, outils et accompagnement NIS 2.
- [Sanction de Free Mobile et Free (CNIL)](https://www.cnil.fr/fr/sanction-free-2026) — le résumé officiel des manquements.

Partie précédente : [accueil du parcours](index.md) · Partie suivante : [Appliquer les guides de l'ANSSI](02-appliquer-les-guides-de-l-anssi.md)

*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[CNIL]: Commission nationale de l'informatique et des libertés
*[RGPD]: Règlement général sur la protection des données
*[RGAA]: Référentiel général d'amélioration de l'accessibilité
*[NIS 2]: Directive européenne 2022/2555 sur la cybersécurité des réseaux et des systèmes d’information
*[DPO]: Data Protection Officer, délégué à la protection des données
*[Arcom]: Autorité de régulation de la communication audiovisuelle et numérique
*[DGCCRF]: Direction générale de la concurrence, de la consommation et de la répression des fraudes
*[VPN]: Virtual Private Network, réseau privé virtuel
*[IBAN]: International Bank Account Number, identifiant international de compte bancaire
*[ReCyF]: Référentiel Cyber France
