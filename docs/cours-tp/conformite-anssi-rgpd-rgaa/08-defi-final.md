---
title: "Défi final : le portail vélo de Valombre"
date: 2026-12-16
author: Nicolas BODAINE
tags:
  - travaux-pratiques
  - conformite
  - securite
  - anssi
  - rgpd
  - rgaa
  - defi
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

# Défi final : le portail vélo de Valombre

!!! abstract "Résumé"
    Une mise en situation qui mélange les trois sujets. La métropole de Valombre ouvre un nouveau **portail de vélos en libre-service**, exploité par Pédalune. Dix problèmes se cachent dans le dossier de mise en ligne : les trouver, les classer et décider si l'on peut ouvrir.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 30 min de pratique |
| Version décrite | Textes en vigueur au 16 décembre 2026 |
| Place dans le parcours | Partie 8 sur 8 du parcours [Conformité : ANSSI, RGPD et RGAA](index.md) |
| Dernière mise à jour | 2026-12-16 |

---

## 1. La situation

Le portail `velos.pedalune.example` doit ouvrir **lundi à 8 h**. Nous sommes jeudi. La direction demande un avis écrit : **ouvrir**, **ouvrir sous conditions** ou **reporter**.

Voici le dossier remis par l'équipe projet :

> **Architecture.** Le portail tourne sur un nouveau serveur, dans le même réseau que les postes. La base de données est accessible depuis Internet « pour que l'agence web puisse travailler ».
>
> **Administration.** L'agence se connecte en SSH avec le compte `root`. Le mot de passe a été envoyé par mail à ses quatre développeurs.
>
> **Inscription.** Le formulaire demande : nom, e-mail, téléphone, IBAN, date de naissance, **numéro de sécurité sociale** et « problèmes de santé éventuels ».
>
> **Connexion.** Un CAPTCHA demande de recopier des lettres déformées. Il n'existe pas d'autre solution.
>
> **Trajets.** La position de chaque vélo est enregistrée toutes les dix secondes, avec l'identité de l'abonné, et conservée « sans limite, pour les statistiques ».
>
> **Hébergement des mails.** Un service en ligne envoie les confirmations. Aucun contrat n'a été signé : « on a juste créé un compte gratuit ».
>
> **Sauvegardes.** Une copie complète est faite chaque nuit, sur le même serveur.
>
> **Accessibilité.** La page d'accueil indique « Accessibilité : totalement conforme ». Aucun audit n'a été fait, mais « l'outil automatique n'affiche aucune erreur ».

---

## 2. Travail demandé (25 min)

1. Le dossier contient **10 problèmes**. En trouver au moins **sept**.
2. Pour chacun, indiquer le **sujet** (ANSSI, RGPD, RGAA), le **risque** et la **correction**.
3. Classer : **bloquant** avant l'ouverture, ou **à corriger sous un mois**.
4. Rédiger l'avis à la direction, en cinq lignes au plus.

| N° | Problème | Sujet | Risque | Correction | Bloquant ? |
|:---:|---|:---:|---|---|:---:|
| 1 | | | | | |

??? tip "Indice"
    Chaque paragraphe contient au moins un problème. « Architecture » et « Inscription » en contiennent deux.

---

## 3. Corrigé

??? success "Les 10 problèmes"
    | N° | Problème | Sujet | Risque | Correction | Bloquant ? |
    |:---:|---|:---:|---|---|:---:|
    | 1 | Serveur dans le réseau des postes | ANSSI (mesures 19 et 23) | Propagation d'une attaque | Le placer en DMZ | **Oui** |
    | 2 | Base accessible depuis Internet | ANSSI, RGPD art. 32 | Vol de toute la base | Fermer le port ; VPN avec MFA pour l'agence | **Oui** |
    | 3 | `root` partagé, mot de passe envoyé par mail | ANSSI (mesure 8, SSH R21) | Prise de contrôle, aucune imputabilité | Comptes nominatifs, clés, `PermitRootLogin no`, changer le mot de passe | **Oui** |
    | 4 | Numéro de sécurité sociale demandé | RGPD, minimisation | Usage très encadré, sans nécessité ici | Supprimer le champ et les données déjà saisies | **Oui** |
    | 5 | Question sur la santé | RGPD art. 9 | Donnée sensible sans justification | Supprimer le champ | **Oui** |
    | 6 | CAPTCHA visuel sans alternative | RGAA (thématique Images) | Des usagers ne peuvent pas se connecter | Protection invisible ou alternative non visuelle | **Oui** |
    | 7 | Trajets nominatifs gardés sans limite | RGPD, conservation et minimisation | Reconstitution de la vie privée : domicile, travail, habitudes | Durée courte, puis anonymisation ; **AIPD avant l'ouverture** : la CNIL la demande pour la géolocalisation de mobilité urbaine à grande échelle | **Oui** |
    | 8 | Service de mails sans contrat | RGPD art. 28 | Aucune garantie, transfert possible hors UE | Contrat de sous-traitance, ou autre prestataire | **Oui** |
    | 9 | Sauvegarde sur le même serveur | ANSSI (mesure 37) | Tout perdre en une fois | Copie externe, chiffrée, puis test de restauration | **Oui** pour une première copie externe |
    | 10 | « Totalement conforme » sans audit | RGAA | Mention fausse | Afficher « **non conforme** » tant qu'aucun audit n'est valable, et planifier l'audit | Mention : **oui**. Audit : sous un mois |

??? success "Exemple d'avis à la direction"
    > **Avis : reporter l'ouverture.**
    >
    > Le portail expose les données de tous les abonnés : base de données ouverte sur Internet, compte administrateur partagé. Une fuite est possible dès le premier jour. Elle devrait être notifiée à la CNIL sous 72 heures si elle présente un risque pour les personnes.
    >
    > Le formulaire demande des données que nous n'avons pas à collecter : numéro de sécurité sociale et santé. Le suivi des trajets doit être limité et faire l'objet d'une **analyse d'impact** avant l'ouverture.
    >
    > Enfin, une partie des usagers ne peut pas se connecter à ce service public à cause du CAPTCHA.
    >
    > Nous proposons : fermeture de la base et changement des accès **aujourd'hui** ; correction du formulaire, du CAPTCHA et des sauvegardes **en une semaine** ; signature du contrat de messagerie et analyse d'impact sur les trajets **avant l'ouverture** ; audit d'accessibilité **dans le mois**.

    « Ouvrir sous conditions » se défend si toutes les conditions bloquantes peuvent vraiment être levées et **vérifiées** avant lundi. En un jour ouvré, c'est peu réaliste, surtout pour le contrat et les trajets.

!!! question "Qui est responsable : Pédalune ou la métropole ?"
    Cela dépend de qui décide des finalités et des moyens. La métropole peut être responsable de traitement, et Pédalune son sous-traitant, ou bien les deux peuvent être **responsables conjoints**. Le contrat de délégation doit le préciser. C'est la première question à poser au DPO.

---

## 4. Faire le bilan

![Carte mentale : au centre la conformité, autour le cadre réglementaire, l'ANSSI, le RGPD et le RGAA](images/carte-mentale-conformite.svg){ loading=lazy }
/// caption
Les trois sujets se rejoignent : protéger le système, protéger les personnes, n'exclure personne.
///

- [ ] Je sais distinguer une obligation d'une recommandation.
- [ ] Je sais transformer un guide de l'ANSSI en plan d'action.
- [ ] Je sais fixer et automatiser une durée de conservation.
- [ ] Je sais quoi faire dans les 72 heures qui suivent une violation.
- [ ] Je sais tester une page au clavier et lire un critère du RGAA.

## Ressources

- [Guide de la sécurité des données personnelles (CNIL)](https://www.cnil.fr/fr/guide-de-la-securite-des-donnees-personnelles) — il relie les deux premiers sujets du parcours.
- [L'analyse d'impact (CNIL)](https://www.cnil.fr/fr/RGPD-analyse-impact-protection-des-donnees-aipd) — quand et comment mener une AIPD.
- [Obligations d'accessibilité (RGAA)](https://accessibilite.numerique.gouv.fr/obligations/declaration-accessibilite/) — ce que la déclaration doit contenir.

Partie précédente : [Exercices : auditer et corriger une page web](07-auditer-l-accessibilite.md) · Partie suivante : [Annexes](annexes.md)

*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[CNIL]: Commission nationale de l'informatique et des libertés
*[RGPD]: Règlement général sur la protection des données
*[RGAA]: Référentiel général d'amélioration de l'accessibilité
*[DPO]: Data Protection Officer, délégué à la protection des données
*[AIPD]: Analyse d'impact relative à la protection des données
*[MFA]: Multi-Factor Authentication, authentification multifacteur
*[DMZ]: Demilitarized Zone, zone réseau intermédiaire exposée à Internet
*[SSH]: Secure Shell
*[VPN]: Virtual Private Network, réseau privé virtuel
*[IBAN]: International Bank Account Number, identifiant international de compte bancaire
