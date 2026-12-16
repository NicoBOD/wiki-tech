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

Le portail `velos.pedalune.example` doit ouvrir **lundi à 8 h**. Nous sommes jeudi. La direction demande un avis écrit : **ouvrir**, **ouvrir sous conditions** ou **reporter**.

Voici le dossier remis par l'équipe projet :

> **Architecture.** Le portail tourne sur un nouveau serveur, dans le même réseau que les postes. La base de données est accessible depuis Internet « pour que l'agence web puisse travailler ».
>
> **Administration.** L'agence se connecte en SSH avec le compte `root`. Le mot de passe a été envoyé par e-mail à ses quatre développeurs.
>
> **Inscription.** Le formulaire demande : nom, e-mail, téléphone, IBAN, date de naissance, **numéro de sécurité sociale** et « problèmes de santé éventuels ».
>
> **Connexion.** Un CAPTCHA demande de recopier des lettres déformées. Il n'existe pas d'autre solution.
>
> **Trajets.** La position de chaque vélo est enregistrée toutes les dix secondes, avec l'identité de l'abonné, et conservée « sans limite, pour les statistiques ».
>
> **Hébergement des e-mails.** Un service en ligne envoie les confirmations. Aucun contrat n'a été signé : « on a juste créé un compte gratuit ».
>
> **Sauvegardes.** Une copie complète est faite chaque nuit, sur le même serveur.
>
> **Accessibilité.** La page d'accueil indique « Accessibilité : totalement conforme ». Aucun audit n'a été fait, mais « l'outil automatique n'affiche aucune erreur ».

![Le serveur du portail, dans le réseau des postes, contient le site, la base, les positions et la sauvegarde. Internet, l'agence web et les abonnés y accèdent](images/schema-defi-architecture.svg){ loading=lazy }
/// caption
Le portail tel que le dossier le décrit. Le schéma ne montre pas tout : lire aussi le texte.
///

---

## 2. Travail demandé (25 min)

1. Le dossier contient **10 problèmes**. En trouver au moins **sept**.
2. Pour chacun, indiquer le **sujet** (ANSSI, RGPD, RGAA), le **risque** et la **correction**.
3. Dire **quand** corriger chaque problème : **aujourd'hui** (le danger existe déjà), **avant l'ouverture** ou **dans le mois**.
4. Rédiger l'avis à la direction, en dix lignes au plus : la décision, les deux ou trois raisons principales, puis ce qu'il faut faire et quand.

| N° | Problème | Sujet | Risque | Correction | Quand ? |
|:---:|---|:---:|---|---|:---:|
| 1 | | | | | |

??? tip "Indice"
    Chaque paragraphe contient au moins un problème. « Architecture » et « Inscription » en contiennent deux.

---

## 3. Corrigé

??? success "Les 10 problèmes"
    | N° | Problème | Sujet | Risque | Correction | Quand ? |
    |:---:|---|:---:|---|---|:---:|
    | 1 | Serveur dans le réseau des postes | ANSSI (mesures 19 et 23) | Propagation d'une attaque | Le placer en DMZ | Avant l'ouverture |
    | 2 | Base accessible depuis Internet | ANSSI, RGPD art. 32 | Vol de toute la base | Fermer le port ; VPN avec MFA pour l'agence | **Aujourd'hui** |
    | 3 | `root` partagé, mot de passe envoyé par e-mail | ANSSI (mesure 8, SSH R21) | Prise de contrôle, aucune imputabilité | Comptes nominatifs, clés, `PermitRootLogin no`, changer le mot de passe | **Aujourd'hui** |
    | 4 | Numéro de sécurité sociale demandé | RGPD, minimisation | Usage très encadré, sans nécessité ici | Supprimer le champ et les données déjà saisies | Avant l'ouverture |
    | 5 | Question sur la santé | RGPD art. 9 | Donnée sensible sans justification | Supprimer le champ | Avant l'ouverture |
    | 6 | CAPTCHA visuel sans alternative | RGAA (thématique Images) | Des usagers ne peuvent pas se connecter | Protection invisible ou alternative non visuelle | Avant l'ouverture |
    | 7 | Trajets nominatifs gardés sans limite | RGPD, conservation et minimisation | Reconstitution de la vie privée : domicile, travail, habitudes | Durée courte, puis anonymisation ; **AIPD avant l'ouverture** : la CNIL la demande pour la géolocalisation de mobilité urbaine à grande échelle | Avant l'ouverture |
    | 8 | Service d'e-mails sans contrat | RGPD art. 28 | Aucune garantie, transfert possible hors UE | Contrat de sous-traitance, ou autre prestataire | Avant l'ouverture |
    | 9 | Sauvegarde sur le même serveur | ANSSI (mesure 37) | Tout perdre en une fois | Copie externe, chiffrée, puis test de restauration | Copie externe : avant l'ouverture. Test de restauration : dans le mois |
    | 10 | « Totalement conforme » sans audit | RGAA | Mention fausse | Afficher « **non conforme** » tant qu'aucun audit n'est valable, et planifier l'audit | Mention : avant l'ouverture. Audit : dans le mois |

??? info "Un dossier presque réel"
    En juin 2026, l'Arcom a mis en demeure un ministère pour des défauts voisins : service impossible à utiliser au clavier, et « conformité totale » annoncée à tort. Voir la [partie 6](06-comprendre-le-rgaa.md#32-les-sanctions).

!!! question "Et la date de naissance, et l'IBAN ?"
    La **date de naissance** se discute : si un âge minimal est exigé, une case « J'ai plus de … ans » suffit souvent. L'**IBAN** se justifie par le prélèvement de l'abonnement. Ce n'est pas la donnée qui est interdite, c'est la donnée **inutile**.

??? success "Exemple d'avis à la direction"
    > **Avis : reporter l'ouverture.**
    >
    > Le portail expose les données de tous les abonnés : base de données ouverte sur Internet, compte administrateur partagé. Une fuite est possible dès le premier jour. Il faudrait alors prévenir la CNIL sous 72 heures, et sans doute tous les abonnés.
    >
    > Le formulaire demande des données que nous n'avons pas à collecter : numéro de sécurité sociale et santé. Le suivi des trajets doit être limité et faire l'objet d'une **analyse d'impact** avant l'ouverture.
    >
    > Enfin, une partie des usagers ne peut pas se connecter à ce service public à cause du CAPTCHA.
    >
    > Nous proposons : fermeture de la base et changement des accès **aujourd'hui** ; correction du formulaire, du CAPTCHA et des sauvegardes **en une semaine** ; signature du contrat de messagerie et analyse d'impact sur les trajets **avant l'ouverture** ; audit d'accessibilité **dans le mois**. Nouvelle date proposée : **dans deux semaines**, après contrôle de chaque point.

    « Ouvrir sous conditions » se défend si toutes les conditions bloquantes peuvent vraiment être levées et **vérifiées** avant lundi. En un jour ouvré, c'est peu réaliste, surtout pour le contrat et les trajets.

!!! question "Qui est responsable : Pédalune ou la métropole ?"
    Cela dépend de qui décide des finalités et des moyens. La métropole peut être responsable de traitement, et Pédalune son sous-traitant, ou bien les deux peuvent être **responsables conjoints**. Le contrat de délégation doit le préciser. C'est la première question à poser au DPO.

---

## 4. Faire le bilan

![Carte mentale : au centre la conformité, autour le cadre réglementaire, l'ANSSI, le RGPD et le RGAA](images/carte-mentale-conformite.svg){ loading=lazy }
/// caption
Les trois sujets se rejoignent : protéger le système, protéger les personnes, n'exclure personne.
///

- [ ] Je sais distinguer une obligation d'une recommandation.
- [ ] Je sais transformer un guide de l'ANSSI en plan d'action.
- [ ] Je sais fixer et automatiser une durée de conservation.
- [ ] Je sais quoi faire dans les 72 heures qui suivent une violation.
- [ ] Je sais tester une page au clavier et lire un critère du RGAA.

### 4.1 Retour sur le « vrai ou faux » du début

Reprendre les réponses notées en [partie 1](01-comprendre-le-cadre-reglementaire.md), puis comparer.

??? success "Réponses"
    1. **Faux.** Un guide recommande. Il ne devient obligatoire que si une loi ou un contrat y renvoie.
    2. **Vrai.** Elle l'est dès qu'on peut la rattacher à une personne.
    3. **Faux.** Six mois à un an en général, sauf raison particulière.
    4. **Faux.** Les 72 heures courent aussi le samedi et le dimanche.
    5. **Faux.** L'outil a trouvé 4 défauts sur 13 dans la page d'exercice.

Pour aller plus loin, un [quiz de 12 questions](annexes.md#4-quiz-final) attend dans les annexes.

!!! note "À retenir"
    Dire « non » ne suffit pas. Un bon avis propose aussi un **plan** et une **date**.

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
*[Arcom]: Autorité de régulation de la communication audiovisuelle et numérique
*[DMZ]: Demilitarized Zone, zone réseau intermédiaire exposée à Internet
*[SSH]: Secure Shell
*[VPN]: Virtual Private Network, réseau privé virtuel
*[IBAN]: International Bank Account Number, identifiant international de compte bancaire
*[CAPTCHA]: Test destiné à distinguer un humain d’un robot
