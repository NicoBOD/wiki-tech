---
title: "Conformité : ANSSI, RGPD et RGAA"
date: 2026-12-16
author: Nicolas BODAINE
tags:
  - cours
  - travaux-pratiques
  - conformite
  - securite
  - anssi
  - rgpd
  - rgaa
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

# Conformité : ANSSI, RGPD et RGAA

!!! abstract "Résumé"
    Un parcours d'une journée pour comprendre trois cadres que l'on rencontre tous les jours en gérant une infrastructure, et savoir quoi en faire : les recommandations de l'**ANSSI** pour la sécurité, le **RGPD** pour les données personnelles et le **RGAA** pour l'accessibilité.

    Aucune machine virtuelle à installer. Les exercices suivent **Pédalune**, une entreprise fictive : corriger une configuration SSH, nettoyer des comptes d'administration, cloisonner un réseau, gérer une violation de données et rendre une page web utilisable par tous.

| Propriété | Valeur |
|-----------|--------|
| Public | Administrateurs et techniciens systèmes et réseaux |
| Durée totale | 7 h, dont environ 3 h 50 de pratique |
| Version décrite | RGAA 4.1.2, RGPD, guides de l'ANSSI, textes en vigueur au 16 décembre 2026 |
| Matériel | Un navigateur, un éditeur de texte, un accès à Internet |
| Dernière mise à jour | 2026-12-16 |

[:material-file-pdf-box: Télécharger le cours complet en PDF (90 pages · 1,3 Mo)](fichiers/conformite-anssi-rgpd-rgaa.pdf){ .md-button .md-button--primary download="conformite-anssi-rgpd-rgaa.pdf" }

*Support complet hors ligne : cours, exercices, corrigés dépliés, schémas et fichiers d'exercice en annexe.*

---

## Objectifs du parcours

À la fin du parcours, on sait :

- distinguer une **loi**, une **norme** et une **recommandation**, et savoir qui contrôle quoi ;
- présenter l'**ANSSI** et transformer ses guides en **plan d'action** ;
- appliquer le **RGPD** aux journaux, aux sauvegardes, aux accès et aux prestataires ;
- réagir à une **violation de données** dans les 72 heures ;
- expliquer le **RGAA**, repérer les défauts d'une page et commencer un audit ;
- rendre un avis clair à une direction avant une mise en ligne.

## Plan du parcours

| Partie | Type | Durée | Contenu |
|---|:---:|:---:|---|
| [1. Cadre réglementaire](01-comprendre-le-cadre-reglementaire.md) | Cours | 45 min | Enjeux, niveaux d'obligation, NIS 2, présentation de Pédalune |
| [2. Les guides de l'ANSSI](02-appliquer-les-guides-de-l-anssi.md) | Cours | 50 min | Missions, guide d'hygiène, administration sécurisée, méthode |
| [3. Études de cas ANSSI](03-corriger-une-infrastructure-anssi.md) | TP | 1 h | SSH, comptes d'administration, cloisonnement, plan d'action |
| [4. Comprendre le RGPD](04-comprendre-le-rgpd.md) | Cours | 50 min | Principes, journaux, sauvegardes, sous-traitants, sanctions |
| [5. Exercices RGPD](05-mettre-en-oeuvre-le-rgpd.md) | TP | 1 h 10 | Registre, durées, contrat, violation de données |
| [6. Comprendre le RGAA](06-comprendre-le-rgaa.md) | Cours | 45 min | Obligations, critères, taux, rôle de l'administrateur |
| [7. Exercices RGAA](07-auditer-l-accessibilite.md) | TP | 1 h 10 | Page piégée, correction, audit avec Ara |
| [8. Défi final](08-defi-final.md) | Défi | 30 min | Avis sur la mise en ligne d'un portail public |
| [Annexes](annexes.md) | Référence | – | Aide-mémoire, glossaire par thème, quiz, jeux pour s'entraîner |

!!! tip "Organiser la journée"
    Matin : parties 1 à 4 (3 h 25). Après-midi : parties 5 à 8 (3 h 35). Les pauses sont à ajouter aux durées indiquées.

??? tip "Si le temps manque"
    On peut passer, dans cet ordre :

    1. les flux 7 à 12 du cas 3 (partie 3) ;
    2. l'exercice 4 sur le contrat (partie 5) ;
    3. l'étape 5 de la correction de la page (partie 7) ;
    4. l'audit avec Ara (partie 7).

    À garder dans tous les cas : la **violation de données** (partie 5) et le **test au clavier** (partie 7).

## Carte mentale du parcours

![Carte mentale : au centre la conformité, autour le cadre réglementaire, l'ANSSI, le RGPD et le RGAA, avec leurs notions clés](images/carte-mentale-conformite.svg){ loading=lazy }
/// caption
Les quatre blocs du parcours et leurs notions clés.
///

## Fichiers d'exercice

| Fichier | Partie |
|---|:---:|
| [Configuration SSH à corriger](fichiers/sshd_config-srv-web.txt) | 3 |
| [Comptes d'administration](fichiers/comptes-privilegies.csv) | 3 |
| [Extrait de journal web](fichiers/journal-web.log) | 5 |
| [Fiche de registre vide](fichiers/registre-traitement.csv) | 5 |
| [Page de contact à auditer](fichiers/page-contact.html) et son [logo](fichiers/logo-pedalune.svg) | 7 |

Toutes les personnes, adresses et entreprises de ces fichiers sont **inventées**.

## Convention de lecture

| Repère | Signification |
|:---:|---|
| 📄 | Document à lire ou à remplir |
| 🌐 | Action dans un navigateur |
| 🐧 | Commande ou fichier d'un serveur Linux |
| 🪟 | Action sur un poste Windows |

Les corrigés sont **repliés** : chercher d'abord, ouvrir ensuite. Les encadrés « Pourquoi ? » expliquent les choix.

Un mot inconnu ? Le [glossaire](annexes.md#2-glossaire) est rangé par thème. Les sigles soulignés affichent leur signification au passage de la souris.

!!! warning "Un cours, pas un avis juridique"
    Les textes évoluent vite, en particulier NIS 2, le RGPD et le RGAA. Pour une décision réelle, vérifier la source officielle et consulter le DPO ou un juriste.

## Ressources

- [MesServicesCyber (ANSSI)](https://messervices.cyber.gouv.fr/) — tous les guides et outils de l'ANSSI.
- [CNIL](https://www.cnil.fr/) — fiches, modèles et textes sur les données personnelles.
- [RGAA](https://accessibilite.numerique.gouv.fr/) — le référentiel officiel.

*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[CNIL]: Commission nationale de l'informatique et des libertés
*[RGPD]: Règlement général sur la protection des données
*[RGAA]: Référentiel général d'amélioration de l'accessibilité
*[NIS 2]: Directive européenne 2022/2555 sur la cybersécurité des réseaux et des systèmes d’information
*[DPO]: Data Protection Officer, délégué à la protection des données
*[SSH]: Secure Shell
