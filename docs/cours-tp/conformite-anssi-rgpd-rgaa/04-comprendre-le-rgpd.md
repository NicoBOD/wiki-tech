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

Le RGPD a trois objectifs : **renforcer les droits** des personnes, **responsabiliser** les organismes et **harmoniser** les règles en Europe. Il s'applique aux organismes établis dans l'Union, mais aussi à ceux du monde entier qui proposent des biens ou des services à des personnes qui s'y trouvent.

!!! info "Le texte peut évoluer"
    Une réforme européenne, l'« omnibus numérique », propose d'alléger certaines règles, dont le délai de notification des violations. Au 16 décembre 2026, elle est encore en **négociation** : les règles décrites ici restent celles qui s'appliquent.

---

## 2. Le vocabulaire indispensable

| Terme | Définition | Exemple chez Pédalune |
|---|---|---|
| **Donnée personnelle** | Toute information sur une personne physique identifiée ou **identifiable**, directement ou non | Nom, mail, **adresse IP**, numéro de client |
| **Donnée sensible** | Catégorie particulière, en principe interdite de traitement : santé, opinions, religion, biométrie… | Certificat médical joint à une demande |
| **Traitement** | Toute opération sur des données : collecter, consulter, stocker, **sauvegarder**, supprimer | La sauvegarde de nuit |
| **Responsable de traitement** | Celui qui décide **pourquoi** et **comment** | Pédalune, pour sa boutique |
| **Sous-traitant** | Celui qui traite les données **pour le compte** d'un autre | L'hébergeur de mails |
| **DPO** | Délégué à la protection des données : il conseille et contrôle | Un DPO externe, par exemple |

!!! question "Une adresse IP est-elle vraiment une donnée personnelle ?"
    Oui, dès qu'elle peut être rattachée à une personne, par exemple avec l'aide du fournisseur d'accès. Conséquence directe : les **journaux** d'un serveur web contiennent des données personnelles.

!!! warning "Pseudonymiser n'est pas anonymiser"
    - **Pseudonymiser**, c'est remplacer le nom par un code, avec une table de correspondance quelque part. Le RGPD s'applique **toujours**.
    - **Anonymiser**, c'est rendre le retour à la personne **impossible**, même par recoupement. Le RGPD ne s'applique plus, mais c'est difficile à obtenir.

---

## 3. Les sept principes

| Principe (article 5) | Question à se poser | Traduction pour un administrateur |
|---|---|---|
| **Licéité, loyauté, transparence** | A-t-on le droit, et les gens le savent-ils ? | Informer que les connexions sont journalisées |
| **Finalité** | Pour quel but précis ? | Ne pas utiliser les journaux de sécurité pour surveiller les pauses |
| **Minimisation** | En a-t-on vraiment besoin ? | Ne pas écrire de mots de passe ni de numéros de téléphone dans les logs |
| **Exactitude** | Est-ce à jour ? | Synchroniser les annuaires |
| **Limitation de la conservation** | Jusqu'à quand ? | Rotation et **purge automatique** |
| **Intégrité et confidentialité** | Est-ce protégé ? | Chiffrement, droits, sauvegardes |
| **Responsabilité** (*accountability*) | Peut-on le prouver ? | Procédures, registre, rapports de test |

### 3.1 Les six bases légales

Tout traitement repose sur **une** de ces bases (article 6) : le **consentement**, l'exécution d'un **contrat**, une **obligation légale**, la sauvegarde des **intérêts vitaux**, une **mission d'intérêt public** ou l'**intérêt légitime**.

!!! tip "Le consentement n'est pas la réponse à tout"
    Pour livrer un vélo, la base est le **contrat**. Pour garder une facture, c'est l'**obligation légale**. Pour journaliser les accès, c'est souvent l'**intérêt légitime** de protéger le système. Demander un consentement que l'on ne peut pas accepter de voir refusé n'a pas de sens.

### 3.2 Les droits des personnes

Accès, rectification, effacement, limitation, opposition, portabilité : la réponse est due en principe sous **un mois**. C'est souvent l'administrateur qui doit **retrouver** ou **effacer** les données. Il faut donc savoir où elles sont.

---

## 4. Ce que le RGPD change dans l'infrastructure

![Les quatre étapes de vie d'une donnée : collecte, base active, archivage, suppression ou anonymisation, avec les copies à ne pas oublier](images/schema-cycle-de-vie-donnees.svg){ loading=lazy }
/// caption
Supprimer une ligne en base ne suffit pas : les copies vivent ailleurs.
///

### 4.1 Les journaux

La CNIL recommande de garder les journaux sur une période glissante de **six mois à un an**, sauf cas particulier justifié (obligation légale, contentieux, besoin d'analyse après incident). Elle demande aussi :

- d'enregistrer les accès, les opérations sur les données et les actions des **administrateurs** ;
- d'**informer** les utilisateurs ;
- de **protéger** les journaux contre ceux qu'ils surveillent ;
- d'en **vérifier** régulièrement le bon fonctionnement.

Trop peu de journaux, et on ne peut rien prouver. Trop longtemps, et on garde des données sans raison.

### 4.2 Les sauvegardes

Le droit à l'effacement se heurte à la technique : on ne retire pas facilement une personne d'une sauvegarde. La pratique courante :

1. supprimer la donnée en **production** ;
2. laisser les sauvegardes **expirer** selon une durée courte et écrite ;
3. tenir une **liste des effacements** à rejouer en cas de restauration ;
4. chiffrer les sauvegardes et en limiter l'accès.

### 4.3 Les accès

- Donner à chacun le **minimum** nécessaire, et revoir les droits régulièrement.
- Mettre le **multifacteur** au moins sur les accès distants et les comptes puissants.
- Ne jamais copier la production en **environnement de test** sans l'anonymiser, ou à défaut utiliser des données fictives.

!!! example "Un cas réel : France Travail, 5 millions d'euros"
    En janvier 2026, la CNIL sanctionne France Travail après une violation de données. Elle relève des modalités d'**authentification** pas assez robustes, une **journalisation** insuffisante pour repérer les comportements anormaux et des **habilitations** trop larges. Trois sujets d'administration, là encore.

### 4.4 Les sous-traitants et les transferts

Hébergeur, infogérant, service de mails : l'article 28 impose un **contrat** qui précise au moins l'objet, la durée, les données, la confidentialité, la sécurité, les sous-traitants suivants, l'aide en cas de violation, le sort des données à la fin et le droit d'audit.

Si les données partent **hors de l'Union européenne** (et de l'Espace économique européen), il faut une garantie : pays reconnu « adéquat » par la Commission ou clauses contractuelles types, par exemple. Un simple **accès à distance** depuis un autre pays compte comme un transfert.

!!! warning "Le cas des États-Unis"
    Deux accords ont déjà été annulés par la Cour de justice de l'Union européenne : le *Safe Harbor* en 2015 et le *Privacy Shield* en 2020 (arrêts **Schrems I** et **Schrems II**). L'accord suivant, le *Data Privacy Framework*, date de 2023 et ne couvre que les entreprises **inscrites**. Vérifier son état et la présence du prestataire sur la liste au moment de signer.

### 4.5 Les documents à tenir

| Document | À quoi il sert | Rôle de l'administrateur |
|---|---|---|
| **Registre des traitements** (article 30) | Recenser les usages de données | Fournir durées, lieux, accès, mesures |
| **AIPD** (article 35) | Étudier les risques d'un traitement à **risque élevé**, avant de le lancer | Décrire l'architecture et les mesures |
| **Registre des violations** (article 33) | Noter **toutes** les violations, même non notifiées | Dates, faits, preuves |

!!! info "Moins de 250 salariés : dispensé de registre ?"
    Presque jamais. L'exception ne vaut pas pour les traitements **réguliers**, comme la paie ou la gestion des clients. Pédalune tient donc un registre.

---

## 5. La violation de données

Une violation n'est pas seulement un vol. C'est une atteinte, accidentelle ou non, à la **confidentialité** (fuite), à l'**intégrité** (modification) ou à la **disponibilité** (perte).

![Frise : constater à H0, contenir et évaluer, notifier la CNIL avant 72 heures, compléter et corriger ensuite](images/schema-violation-72-heures.svg){ loading=lazy }
/// caption
Le délai de 72 heures part du moment où l'on a connaissance de la violation.
///

| Risque pour les personnes | Registre interne | Notifier la CNIL (72 h) | Informer les personnes |
|---|:---:|:---:|:---:|
| Aucun | ✅ Oui | ❌ Non | ❌ Non |
| Un risque | ✅ Oui | ✅ Oui | ❌ Non |
| Un risque **élevé** | ✅ Oui | ✅ Oui | ✅ Oui |

Un sous-traitant, lui, prévient son client **dans les meilleurs délais**. C'est le responsable de traitement qui notifie.

---

## 6. Les sanctions

| Manquement | Plafond (le montant le plus élevé des deux) |
|---|---|
| Obligations de sécurité, registre, sous-traitance, notification | **10 millions d'euros** ou **2 %** du chiffre d'affaires mondial |
| Principes, bases légales, droits des personnes, transferts | **20 millions d'euros** ou **4 %** du chiffre d'affaires mondial |

La CNIL peut aussi adresser un rappel, mettre en demeure, imposer une **astreinte** par jour de retard, limiter un traitement et **rendre la décision publique**. En 2025, elle a prononcé **83 sanctions**, pour près de **487 millions d'euros**, dont 475 millions pour deux entreprises seulement.

!!! question "L'administrateur risque-t-il une amende ?"
    Les amendes de la CNIL visent l'**organisme**. Mais une personne qui dépasse ses droits, par exemple en lisant les mails d'un collègue par curiosité, risque une sanction disciplinaire et des poursuites pénales. L'administrateur a un accès **technique** large ; il n'a pas le **droit** de tout regarder.

---

## 7. Questions de révision

1. Un journal nginx contient des adresses IP, sans aucun nom. Le RGPD s'applique-t-il ?
2. Combien de temps garder les journaux d'accès, en général ?
3. Un client demande l'effacement de son compte. Que faire de ses factures et des sauvegardes ?
4. L'hébergeur de Pédalune est piraté. Qui notifie la CNIL ?
5. Un développeur demande une copie de la base clients pour tester. Que répondre ?

??? success "Corrigé"
    1. **Oui.** L'adresse IP se rapporte à une personne identifiable.
    2. **Six mois à un an**, sauf justification particulière.
    3. Les **factures** restent, car la loi impose de garder les pièces comptables **dix ans** ; on en restreint l'accès. Les sauvegardes expirent selon leur durée normale, et l'effacement est rejoué en cas de restauration.
    4. **Pédalune**, responsable de traitement. L'hébergeur doit l'avertir au plus vite et l'aider.
    5. **Non** pour la copie brute. Proposer un jeu de données **fictif** ou réellement anonymisé.

## Ressources

- [Le texte du RGPD (CNIL)](https://www.cnil.fr/fr/reglement-europeen-protection-donnees) — tous les articles en français.
- [Guide de la sécurité des données personnelles (CNIL)](https://www.cnil.fr/fr/guide-de-la-securite-des-donnees-personnelles) — les fiches techniques, à lire en priorité.
- [Tracer les opérations (CNIL)](https://www.cnil.fr/fr/securite-tracer-les-operations) — la fiche sur la journalisation.
- [Le registre des traitements (CNIL)](https://www.cnil.fr/fr/RGPD-le-registre-des-activites-de-traitement) — explications et modèle à télécharger.
- [Violations de données : les règles (CNIL)](https://www.cnil.fr/fr/violations-de-donnees-personnelles-les-regles-suivre) — qui prévenir, et quand.
- [Sanction de France Travail (CNIL)](https://www.cnil.fr/fr/violation-de-donnees-sanction-5millions-france-travail) — le résumé officiel.
- [Bilan 2025 des sanctions (CNIL)](https://www.cnil.fr/fr/bilan-sanctions-2025) — les chiffres cités.

Partie précédente : [Études de cas : corriger une infrastructure avec l'ANSSI](03-corriger-une-infrastructure-anssi.md) · Partie suivante : [Exercices : mettre en œuvre le RGPD](05-mettre-en-oeuvre-le-rgpd.md)

*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[CNIL]: Commission nationale de l'informatique et des libertés
*[RGPD]: Règlement général sur la protection des données
*[RGAA]: Référentiel général d'amélioration de l'accessibilité
*[DPO]: Data Protection Officer, délégué à la protection des données
*[AIPD]: Analyse d'impact relative à la protection des données
