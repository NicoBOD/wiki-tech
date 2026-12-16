---
title: "Comprendre le RGPD quand on administre des serveurs"
date: 2026-12-16
author: Nicolas BODAINE
tags:
  - cours
  - conformite
  - securite
  - rgpd
  - cnil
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

# Comprendre le RGPD quand on administre des serveurs

!!! abstract "Résumé"
    Cette partie explique le **RGPD** du point de vue de celui qui gère les serveurs : d'où il vient, ses **principes**, qui est **responsable** de quoi, et ce qu'il change pour les **journaux**, les **sauvegardes**, les **accès** et les **prestataires**. Elle se termine par les sanctions possibles.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 50 min de cours et de questions |
| Version décrite | RGPD (règlement 2016/679), recommandations de la CNIL consultées en décembre 2026 |
| Place dans le parcours | Partie 4 sur 8 du parcours [Conformité : ANSSI, RGPD et RGAA](index.md) |
| Dernière mise à jour | 2026-12-16 |

---

## 1. Origine et objectifs

| Date | Événement |
|---|---|
| 1974 | Le projet **SAFARI**, qui voulait relier les fichiers de l'administration par le numéro de sécurité sociale, fait scandale |
| 6 janvier 1978 | Loi **Informatique et Libertés**, création de la **CNIL** |
| 27 avril 2016 | Adoption du **RGPD** par l'Union européenne |
| **25 mai 2018** | Le RGPD **s'applique** |

Le RGPD a trois objectifs : **renforcer les droits** des personnes, **responsabiliser** les organismes et **harmoniser** les règles en Europe. Il s'applique aux organismes établis dans l'Union, mais aussi à ceux du monde entier qui proposent des biens ou des services à des personnes qui s'y trouvent.

!!! info "Le texte peut évoluer"
    Une réforme européenne, l'« omnibus numérique », propose d'alléger certaines règles, dont le délai de notification des violations. Au 16 décembre 2026, elle est encore en **négociation** : les règles décrites ici restent celles qui s'appliquent. Un autre règlement, signé le 16 décembre 2026, modifie seulement la règle sur le **registre** (voir le point 4.5).

---

## 2. Le vocabulaire indispensable

| Terme | Définition | Exemple chez Pédalune |
|---|---|---|
| **Donnée personnelle** | Toute information sur une personne physique identifiée ou **identifiable**, directement ou non | Nom, e-mail, **adresse IP**, numéro de client |
| **Donnée sensible** | Donnée très intime que l'on n'a pas le droit de traiter, sauf exception prévue par le texte : santé, opinions, religion, biométrie… | Certificat médical joint à une demande |
| **Traitement** | Toute opération sur des données : collecter, consulter, stocker, **sauvegarder**, supprimer | La sauvegarde de nuit |
| **Responsable de traitement** | Celui qui décide **pourquoi** et **comment** | Pédalune, pour sa boutique |
| **Sous-traitant** | Celui qui traite les données **pour le compte** d'un autre | L'hébergeur d'e-mails |
| **DPO** | Délégué à la protection des données : il conseille et contrôle | Un DPO externe, par exemple |

![La personne concernée confie ses données au responsable de traitement, qui signe un contrat avec un sous-traitant. Le DPO conseille le responsable et la CNIL le contrôle](images/schema-acteurs-rgpd.svg){ loading=lazy }
/// caption
Qui confie, qui décide, qui exécute, qui conseille, qui contrôle.
///

!!! example "L'image du déménagement"
    Le client décide quoi déplacer et où : c'est le **responsable de traitement**. Le déménageur exécute : c'est le **sous-traitant**. S'il ouvre les cartons pour son propre compte, il sort de son rôle.

!!! question "Une adresse IP est-elle vraiment une donnée personnelle ?"
    Oui, dès qu'elle peut être rattachée à une personne, par exemple avec l'aide du fournisseur d'accès. Conséquence directe : les **journaux** d'un serveur web contiennent des données personnelles.

!!! warning "Pseudonymiser n'est pas anonymiser"
    - **Pseudonymiser**, c'est remplacer le nom par un code, avec une table de correspondance quelque part. Pour l'organisme qui détient la table, le RGPD s'applique **toujours**. Pour un tiers qui n'a aucun moyen raisonnable de retrouver la personne, cela se juge au cas par cas.
    - **Anonymiser**, c'est rendre le retour à la personne **impossible**, même par recoupement. Le RGPD ne s'applique plus, mais c'est difficile à obtenir.

---

### 2.1 Mini-exercice : trier des données (5 min)

Pour chaque information, répondre : donnée **personnelle**, donnée **sensible**, ou **ni l'une ni l'autre**.

1. `j.bastien` dans un journal SSH
2. L'adresse IP de `srv-bdd`
3. « Absent : opération du genou » dans un agenda partagé
4. Le nombre de vélos loués en septembre
5. `contact@pedalune.example`
6. L'empreinte digitale qui ouvre la salle serveur
7. Le numéro de client 58213
8. Les positions GPS d'un vélo loué

??? success "Réponse"
    | N° | Réponse | Pourquoi |
    |:---:|---|---|
    | 1 | Personnelle | L'identifiant désigne une personne |
    | 2 | Ni l'une ni l'autre | C'est l'adresse d'une machine, pas d'une personne |
    | 3 | **Sensible** | Information de santé |
    | 4 | Ni l'une ni l'autre | C'est un total |
    | 5 | Ni l'une ni l'autre | Adresse de service, qui ne désigne personne |
    | 6 | **Sensible** | Donnée biométrique |
    | 7 | Personnelle | La base permet de retrouver le client |
    | 8 | Personnelle | Reliées à un abonnement, elles révèlent ses trajets |

---

## 3. Les sept principes

| Principe (article 5) | Question à se poser | Traduction pour un administrateur |
|---|---|---|
| **Licéité, loyauté, transparence** | A-t-on le droit, et les gens le savent-ils ? | Informer que les connexions sont journalisées |
| **Finalité** | Pour quel but précis ? | Ne pas utiliser les journaux de sécurité pour surveiller les pauses |
| **Minimisation** | En a-t-on vraiment besoin ? | Ne pas écrire de mots de passe ni de numéros de téléphone dans les logs |
| **Exactitude** | Est-ce à jour ? | Synchroniser les annuaires |
| **Limitation de la conservation** | Jusqu'à quand ? | Rotation et **purge automatique** |
| **Intégrité et confidentialité** | Est-ce protégé ? | Chiffrement, droits, sauvegardes |
| **Responsabilité** (*accountability*) | Peut-on le prouver ? | Procédures, registre, rapports de test |

### 3.1 Les six bases légales

Une **base légale** est la raison, prévue par l'article 6, qui autorise un traitement. Sans elle, le traitement est interdit.

| Base légale | En clair | Exemple chez Pédalune |
|---|---|---|
| **Consentement** | La personne dit oui, et peut changer d'avis | Lettre d'information envoyée à un simple visiteur |
| **Contrat** | Il le faut pour rendre le service demandé | Adresse de livraison |
| **Obligation légale** | Une loi l'exige | Garder les factures |
| **Intérêts vitaux** | Une vie est en jeu | Prévenir les secours pour un client blessé |
| **Mission d'intérêt public** | Un service public en a besoin | Gestion des vélos de la métropole |
| **Intérêt légitime** | L'organisme en a besoin, sans léser les personnes | Journaux de sécurité |

!!! tip "Le consentement n'est pas la réponse à tout"
    Pour livrer un vélo, la base est le **contrat**. Pour garder une facture, c'est l'**obligation légale**. Pour journaliser les accès, c'est souvent l'**intérêt légitime** de protéger le système. Le test est simple : si l'on ne peut pas accepter un « non », le consentement n'est pas la bonne base.

### 3.2 Les droits des personnes

La réponse est due en principe sous **un mois**. Derrière chaque droit, il y a un geste technique :

| Droit | Ce que la personne demande | Ce que fait l'administrateur |
|---|---|---|
| **Accès** | « Que savez-vous sur moi ? » | Retrouver ses données dans toutes les bases |
| **Rectification** | « Corrigez mon adresse » | Corriger partout, copies comprises |
| **Effacement** | « Supprimez mon compte » | Supprimer en production, noter l'effacement pour les restaurations |
| **Limitation** | « N'y touchez plus en attendant » | Geler les données sans les effacer |
| **Opposition** | « Arrêtez de vous en servir pour cela » | Sortir la personne du traitement |
| **Portabilité** | « Donnez-moi mes données pour partir ailleurs » | Exporter dans un format courant, comme CSV ou JSON |

Ces droits ont des limites : on ne supprime pas une facture que la loi oblige à garder. Mais pour répondre, il faut d'abord savoir **où sont les données**.

---

## 4. Ce que le RGPD change dans l'infrastructure

![Les quatre étapes de vie d'une donnée : collecte, base active, archivage, suppression ou anonymisation, avec les copies à ne pas oublier](images/schema-cycle-de-vie-donnees.svg){ loading=lazy }
/// caption
Supprimer une ligne en base ne suffit pas : les copies vivent ailleurs.
///

### 4.1 Les journaux

La CNIL recommande de garder les journaux sur une période glissante de **six mois à un an**, sauf cas particulier justifié (obligation légale, contentieux, besoin d'analyse après incident). Elle demande aussi :

- d'enregistrer les accès, les opérations sur les données et les actions des **administrateurs** ;
- d'**informer** les utilisateurs ;
- de **protéger** les journaux contre ceux qu'ils surveillent ;
- d'en **vérifier** régulièrement le bon fonctionnement.

Pas assez de journaux : on ne peut rien prouver. Des journaux gardés trop longtemps : on conserve des données sans raison.

**Le piège des adresses web.** Un journal garde aussi ce qui suit le `?` dans une adresse :

![Une adresse web découpée en trois : le site, le chemin, puis les paramètres après le point d'interrogation. Le journal garde le chemin et les paramètres](images/schema-anatomie-adresse.svg){ loading=lazy }
/// caption
Ce qui est écrit après le point d'interrogation finit dans les journaux.
///

### 4.2 Les sauvegardes

Le droit à l'effacement se heurte à la technique : on ne retire pas facilement une personne d'une sauvegarde. La pratique courante :

1. supprimer la donnée en **production** ;
2. laisser les sauvegardes **expirer** selon une durée courte et écrite ;
3. tenir une **liste des effacements** à rejouer en cas de restauration ;
4. chiffrer les sauvegardes et en limiter l'accès.

### 4.3 Les accès

- Donner à chacun le **minimum** nécessaire, et revoir les droits régulièrement.
- Mettre le **multifacteur** au moins sur les accès distants et les comptes puissants.
- Ne jamais copier la base de production telle quelle en **environnement de test**. Utiliser des données **fictives**, ou réellement anonymisées.

!!! example "Un cas réel : France Travail, 5 millions d'euros"
    En janvier 2026, la CNIL sanctionne France Travail après une violation de données. Elle relève des modalités d'**authentification** pas assez robustes, une **journalisation** insuffisante pour repérer les comportements anormaux et des **habilitations** (droits d'accès) trop larges. Là encore, trois sujets d'administration.

### 4.4 Les sous-traitants et les transferts

Hébergeur, infogérant, service d'e-mails : l'article 28 impose un **contrat** qui précise au moins l'objet, la durée, les données, les **instructions** du client, la confidentialité, la sécurité, les sous-traitants suivants, l'aide en cas de violation, le sort des données à la fin et le droit d'audit.

Si les données partent **hors de l'Union européenne** (et de l'Espace économique européen), il faut une garantie : pays reconnu « adéquat » par la Commission ou clauses contractuelles types, par exemple. Un **accès à distance** par un prestataire situé hors de cet espace, même pour du simple support, est un transfert. Un salarié en déplacement qui consulte la base de son employeur, non.

!!! warning "Le cas des États-Unis"
    Pour envoyer des données aux États-Unis, l'Europe a signé des accords successifs. La Cour de justice de l'Union européenne en a annulé deux, car les services de renseignement américains avaient un accès trop large aux données : le *Safe Harbor* en 2015 et le *Privacy Shield* en 2020 (arrêts **Schrems I** et **Schrems II**). L'accord suivant, le *Data Privacy Framework*, date de 2023 et ne couvre que les entreprises **inscrites**. Il est toujours valable au 16 décembre 2026 : un premier recours a été rejeté le 3 septembre 2025, et un **pourvoi** a été formé devant la Cour de justice. Vérifier son état et la présence du prestataire sur la liste au moment de signer.

### 4.5 Les documents à tenir

| Document | À quoi il sert | Rôle de l'administrateur |
|---|---|---|
| **Registre des traitements** (article 30) | Recenser les usages de données | Fournir durées, lieux, accès, mesures |
| **AIPD** (article 35) | Étudier les risques d'un traitement à **risque élevé**, avant de le lancer | Décrire l'architecture et les mesures |
| **Registre des violations** (article 33) | Noter **toutes** les violations, même non notifiées | Dates, faits, preuves |

!!! info "Moins de 250 salariés : dispensé de registre ?"
    Presque jamais. L'exception ne vaut pas pour les traitements **réguliers**, comme la paie ou la gestion des clients. Pédalune tient donc un registre.

    **Cela va changer.** Un règlement européen signé le **16 décembre 2026** dispensera de registre les entreprises et organisations de moins de **1 000 personnes**, sauf pour leurs traitements à **risque élevé** ou si leur activité de base impose un DPO. Il entrera en vigueur vingt jours après sa publication au Journal officiel de l'Union européenne, pas encore parue à cette date. Même sans obligation, une liste à jour des traitements reste le meilleur moyen de savoir où sont les données.

---

## 5. La violation de données

Une violation n'est pas seulement un vol. C'est une atteinte, accidentelle ou non, à la **confidentialité** (fuite), à l'**intégrité** (modification) ou à la **disponibilité** (perte).

![Frise : constater à H0, contenir et évaluer, notifier la CNIL avant 72 heures, compléter et corriger ensuite](images/schema-violation-72-heures.svg){ loading=lazy }
/// caption
Le délai de 72 heures part du moment où l'on a connaissance de la violation.
///

| Risque pour les personnes | Registre interne | Notifier la CNIL (72 h) | Informer les personnes |
|---|:---:|:---:|:---:|
| Aucun | ✅ Oui | ❌ Non | ❌ Non |
| Un risque | ✅ Oui | ✅ Oui | ❌ Non |
| Un risque **élevé** | ✅ Oui | ✅ Oui | ✅ Oui |

![Arbre de décision : des données personnelles sont-elles touchées ? Y a-t-il un risque pour les personnes ? Ce risque est-il élevé ? Chaque réponse mène à une action](images/schema-decision-violation.svg){ loading=lazy }
/// caption
Le même raisonnement sous forme de questions. La réponse « non » se justifie par écrit.
///

Un sous-traitant, lui, prévient son client **dans les meilleurs délais**. C'est le responsable de traitement qui notifie.

---

## 6. Les sanctions

| Manquement | Plafond (le montant le plus élevé des deux) |
|---|---|
| Obligations de sécurité, registre, sous-traitance, notification | **10 millions d'euros** ou **2 %** du chiffre d'affaires mondial |
| Principes, bases légales, droits des personnes, transferts | **20 millions d'euros** ou **4 %** du chiffre d'affaires mondial |

La CNIL peut aussi adresser un rappel, mettre en demeure, imposer une **astreinte** par jour de retard, limiter un traitement et **rendre la décision publique**. En 2025, elle a prononcé **83 sanctions**, pour près de **487 millions d'euros**, dont 475 millions pour deux entreprises seulement, pour des manquements aux règles sur les **cookies**.

!!! question "L'administrateur risque-t-il une amende ?"
    Les amendes de la CNIL visent le responsable de traitement ou le sous-traitant, pas le salarié qui exécute. Mais une personne qui dépasse ses droits, par exemple en lisant les e-mails d'un collègue par curiosité, risque une sanction disciplinaire et des poursuites pénales. L'administrateur a un accès **technique** large ; il n'a pas le **droit** de tout regarder.

---

## 7. Le RGPD en une image

![Carte mentale du RGPD : vocabulaire, sept principes, rôles, effets sur l'infrastructure, violation de données et documents à tenir](images/carte-mentale-rgpd.svg){ loading=lazy }
/// caption
Le bloc « Dans l'infrastructure » est celui de l'administrateur.
///

!!! note "À retenir"
    - Les **journaux** et les **sauvegardes** contiennent des données personnelles.
    - Chaque donnée a un **but** et une **date de fin**.
    - Un fichier illégal bien protégé reste un fichier illégal.

---

## 8. Questions de révision

1. Un journal nginx contient des adresses IP, sans aucun nom. Le RGPD s'applique-t-il ?
2. Combien de temps garder les journaux d'accès, en général ?
3. Un client demande l'effacement de son compte. Que faire de ses factures et des sauvegardes ?
4. L'hébergeur de Pédalune est piraté. Qui notifie la CNIL ?
5. Un développeur demande une copie de la base clients pour tester. Que répondre ?

??? success "Corrigé"
    1. **Oui.** L'adresse IP se rapporte à une personne identifiable.
    2. **Six mois à un an**, sauf justification particulière.
    3. Les **factures** restent, car la loi impose de garder les pièces comptables **dix ans** ; on en restreint l'accès. Les sauvegardes expirent selon leur durée normale, et l'effacement est rejoué en cas de restauration.
    4. **Pédalune**, responsable de traitement. L'hébergeur doit l'avertir au plus vite et l'aider.
    5. **Non** pour la copie brute. Proposer un jeu de données **fictif** ou réellement anonymisé.

## Ressources

- [Le texte du RGPD (CNIL)](https://www.cnil.fr/fr/reglement-europeen-protection-donnees) — tous les articles en français.
- [Guide de la sécurité des données personnelles (CNIL)](https://www.cnil.fr/fr/guide-de-la-securite-des-donnees-personnelles) — les fiches techniques, à lire en priorité.
- [Tracer les opérations (CNIL)](https://www.cnil.fr/fr/securite-tracer-les-operations) — la fiche sur la journalisation.
- [Le registre des traitements (CNIL)](https://www.cnil.fr/fr/RGPD-le-registre-des-activites-de-traitement) — explications et modèle à télécharger.
- [Violations de données : les règles (CNIL)](https://www.cnil.fr/fr/violations-de-donnees-personnelles-les-regles-suivre) — qui prévenir, et quand.
- [Sanction de France Travail (CNIL)](https://www.cnil.fr/fr/violation-de-donnees-sanction-5millions-france-travail) — le résumé officiel.
- [Règlement qui modifie la règle du registre (Parlement européen)](https://oeil.europarl.europa.eu/oeil/fr/procedure-file?reference=2025/0130(COD)) — l'état du texte signé le 16 décembre 2026.
- [Bilan 2025 des sanctions (CNIL)](https://www.cnil.fr/fr/bilan-sanctions-2025) — les chiffres cités.

Partie précédente : [Études de cas : corriger une infrastructure avec l'ANSSI](03-corriger-une-infrastructure-anssi.md) · Partie suivante : [Exercices : mettre en œuvre le RGPD](05-mettre-en-oeuvre-le-rgpd.md)

*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[CNIL]: Commission nationale de l'informatique et des libertés
*[RGPD]: Règlement général sur la protection des données
*[RGAA]: Référentiel général d'amélioration de l'accessibilité
*[DPO]: Data Protection Officer, délégué à la protection des données
*[AIPD]: Analyse d'impact relative à la protection des données
*[SSH]: Secure Shell
