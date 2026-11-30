---
title: "Gérer une crise : cellule de crise, communication, obligations réglementaires"
date: 2026-11-30
author: Nicolas BODAINE
tags:
  - cybersecurite
  - gestion-de-crise
  - cours
difficulty: intermédiaire
os: Debian 13
status: publié
---

# 10. Gérer une crise : cellule de crise, communication, obligations réglementaires

!!! abstract "Résumé"
    Le jour 3 quitte le lab : quand un incident dépasse les capacités de l'équipe technique (voir la définition de la partie 1), l'organisation bascule en mode crise. Cette partie décrit comment activer et faire fonctionner une **cellule de crise**, comment organiser sa **communication** vers des publics très différents, et quelles **obligations réglementaires** s'imposent en cas d'incident ou de violation de données.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 2 h |
| Version décrite | ANSSI-PA-089 v1.0 (décembre 2021), RGPD (règlement (UE) 2016/679), directive NIS2 (UE 2022/2555) |
| Place dans le parcours | Partie 10 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 3 |
| Dernière mise à jour | 2026-11-30 |

## 1. De l'incident à la crise

La partie 1 a posé la distinction : un incident se traite avec les procédures normales de l'équipe de sécurité ; une crise commence là où ces procédures ne suffisent plus. Le passage de l'un à l'autre se décide en général selon des critères fixés à l'avance — temps d'indisponibilité, nombre de systèmes touchés, exposition de données personnelles, impact financier, médiatisation potentielle — pour que la décision ne dépende pas de l'humeur de la personne de garde ce jour-là.

!!! question "Qui décide d'activer la cellule de crise ?"
    En général, le responsable de la réponse à incident (*incident manager*, voir la partie 2) propose l'activation, et une personne de la direction (ou son représentant désigné) la valide. Cette répartition évite deux écueils : qu'un incident grave reste traité en sous-régime faute d'alerte remontée, ou qu'une cellule de crise se déclenche sans l'aval de ceux qui devront ensuite en assumer les décisions (budget, communication publique).

## 2. La cellule de crise

### 2.1 Qui la compose

La cellule de crise réunit des rôles plus larges que l'équipe technique de la partie 2 : une **direction** qui arbitre, les **équipes techniques** qui remontent l'information et exécutent les décisions, un **référent juridique/DPO** qui évalue les obligations, une **communication** qui prépare les messages, et parfois un **prestataire externe qualifié** (PRIS) pour un regard extérieur ou un renfort de capacité.

### 2.2 Comment elle fonctionne

L'ANSSI, dans son guide *Crise d'origine cyber* (ANSSI-PA-089, décembre 2021, réalisé avec le Club des directeurs de sécurité des entreprises), structure la gestion de crise en 18 fiches pratiques : les sept premières couvrent la préparation (connaître ses systèmes, préparer ses capacités de réponse à incident…), les suivantes la conduite de la crise elle-même — activer le dispositif de crise cyber, conduire l'investigation numérique, jusqu'à organiser la sortie de crise et tirer les leçons.

Quelques principes qui reviennent dans ce type de guide :

- **Un rythme de points de situation réguliers** (par exemple toutes les deux heures au plus fort de la crise), plutôt qu'une réunion permanente qui épuise tout le monde.
- **Une main courante** : un journal chronologique de toutes les décisions prises et de leurs motifs, tenu en continu — le même principe que la fiche d'incident de la partie 4, mais à l'échelle de la crise entière.
- **Un lieu (physique ou virtuel) dédié**, pour que la cellule ne soit pas dispersée entre plusieurs canaux de discussion improvisés.

!!! question "Pourquoi une main courante, si la fiche d'incident existe déjà ?"
    La fiche d'incident (partie 4) documente un incident technique précis. La main courante de crise documente des **décisions**, souvent non techniques (prévenir tel client, communiquer ou non à la presse, solliciter l'assurance) prises par la cellule de crise, qui engagent l'organisation au-delà du seul aspect informatique. Les deux documents coexistent et se complètent au moment du retour d'expérience (partie 12).

## 3. La communication de crise

Une crise s'adresse à des publics très différents, qui n'ont pas besoin des mêmes informations, au même rythme, ni dans le même niveau de détail : la direction, les salariés, les clients, les autorités, parfois la presse.

- **En interne** : informer sans semer la panique, donner des consignes claires (par exemple, ne pas éteindre une machine sans consigne).
- **Vers les clients ou partenaires** : un message transparent sur l'impact qui les concerne, sans détail technique qui faciliterait une attaque similaire ailleurs.
- **Vers la presse** : un point de contact unique, des messages validés par la direction et le juridique avant diffusion.

Le **Traffic Light Protocol** vu en partie 1 structure ce partage : avant de transmettre une information sensible (indicateurs de compromission, détails techniques), la cellule de crise décide du niveau TLP adapté à chaque destinataire — un indicateur technique partagé en TLP:AMBER avec un partenaire de confiance n'a pas vocation à se retrouver dans un communiqué TLP:CLEAR destiné à la presse.

## 4. Les obligations réglementaires

### 4.1 RGPD : la notification d'une violation de données personnelles

Si l'incident expose des données à caractère personnel, le règlement général sur la protection des données (règlement (UE) 2016/679) impose des délais précis :

- **Article 33** : notifier la violation à l'autorité de contrôle compétente (la CNIL, en France) **dans les meilleurs délais et, si possible, 72 heures au plus tard** après en avoir pris connaissance — sauf si la violation n'est pas susceptible d'engendrer un risque pour les droits et libertés des personnes. Au-delà de 72 heures, la notification doit préciser les motifs du retard. Le contenu minimal : la nature de la violation, les catégories et le nombre approximatif de personnes et de données concernées, un point de contact (souvent le DPO), les conséquences probables, et les mesures prises ou proposées.
- **Article 34** : si le risque est **élevé** pour les droits et libertés des personnes concernées, celles-ci doivent en plus être informées directement, dans les meilleurs délais, en termes clairs et simples.

!!! question "Le fichier `clients.csv` du lab, et le RGPD ?"
    Le fichier `/srv/donnees/clients.csv`, créé sur `incidents-cible` à la préparation du lab (partie 2), contient des données fictives qui ressemblent à des données personnelles (noms, e-mails, téléphones) — et la partie 4 a confirmé, preuve `auditd` à l'appui, que le compte compromis l'a bien lu. Dans un incident réel, une telle lecture confirmée déclencherait les deux articles ci-dessus : notification à la CNIL sous 72 heures si possible, et information des personnes concernées si le risque est élevé. Ce fichier sert de point d'ancrage à l'exercice de la partie 11.

### 4.2 NIS2 : les délais européens, et leur état en France

La directive (UE) 2022/2555, dite NIS2, impose aux entités qui entrent dans son champ (opérateurs de secteurs critiques et importants) des délais de notification d'un **incident important** à l'autorité compétente :

- **24 heures** : une alerte précoce, sans attendre d'avoir tout compris.
- **72 heures** : une notification d'incident, avec une première évaluation (gravité, impact, indicateurs de compromission disponibles).
- **1 mois après la notification des 72 heures** (pas après l'incident lui-même) : un rapport final détaillé.

!!! danger "Ces délais ne sont pas encore applicables en France"
    À la date de rédaction de ce parcours (30 novembre 2026), la loi française qui transpose NIS2 n'est **adoptée qu'en première lecture** par l'Assemblée nationale (17 novembre 2026) ; aucune date de commission mixte paritaire, de promulgation ni de décret d'application n'est connue. **Les délais 24 h / 72 h / 1 mois ci-dessus ne sont donc pas, à ce jour, des obligations légales en vigueur en France** : ils décrivent ce que prévoit la directive européenne, que la loi française reprendra une fois promulguée. Vérifier l'état de la transposition (Légifrance, cyber.gouv.fr) avant d'affirmer qu'une obligation est en vigueur. Le projet de loi désigne l'ANSSI comme autorité nationale compétente.

### 4.3 Qui prévenir

| Situation | Qui prévenir |
|---|---|
| Violation de données personnelles | CNIL (notification en ligne), et les personnes concernées si le risque est élevé |
| Incident de cybersécurité touchant une administration, un OIV ou un OSE | CERT-FR (ANSSI) |
| Particulier, petite entreprise ou association victime | 17Cyber ou cybermalveillance.gouv.fr |
| Besoin d'un appui technique qualifié | un prestataire PRIS (réponse à incident) |
| Infraction pénale (accès frauduleux, extorsion…) | dépôt de plainte (service-public.fr donne la marche à suivre) |

Le **CERT-FR**, rattaché à la sous-direction Opérations de l'ANSSI, sert en priorité les administrations, les opérateurs d'importance vitale (OIV) et les opérateurs de services essentiels (OSE). **17Cyber**, porté conjointement par la police nationale, la gendarmerie nationale et cybermalveillance.gouv.fr, oriente les particuliers et petites structures via un questionnaire de diagnostic, puis vers le dépôt de plainte si besoin — il ne dépose pas la plainte à la place de la victime.

## 5. Questions de révision

1. Qui, en général, propose puis valide l'activation d'une cellule de crise ?
2. Quelle est la différence entre la fiche d'incident (partie 4) et la main courante de crise ?
3. Une entreprise découvre qu'un attaquant a exfiltré un fichier contenant des données de clients. Quels délais réglementaires s'appliquent, et envers qui ?
4. Pourquoi ce parcours ne présente-t-il pas les délais NIS2 comme déjà obligatoires en France ?
5. Un particulier victime d'un rançongiciel sur son ordinateur personnel : vers quel service l'orienter ?

??? success "Corrigé"
    1. Le responsable de la réponse à incident propose l'activation (il perçoit l'ampleur dépasser les procédures normales), et une personne de la direction la valide — pour que la décision engage ceux qui en assumeront les conséquences.
    2. La fiche d'incident documente un incident technique précis (systèmes concernés, IOC, gravité). La main courante de crise documente les décisions prises par la cellule de crise, souvent non techniques, à l'échelle de toute la crise.
    3. L'article 33 du RGPD impose de notifier la CNIL dans les meilleurs délais, si possible sous 72 heures ; l'article 34 impose d'informer directement les clients concernés si le risque pour eux est élevé.
    4. Parce qu'à la date de rédaction, la loi française de transposition de NIS2 n'est encore adoptée qu'en première lecture par l'Assemblée, sans promulgation ni décret : la directive européenne fixe ces délais, mais ils ne sont pas encore une obligation légale française en vigueur.
    5. Vers **17Cyber** ou **cybermalveillance.gouv.fr** : le CERT-FR sert en priorité les administrations et les grands opérateurs, pas les particuliers.

## Ressources

- ANSSI, *Crise d'origine cyber, les clés d'une gestion opérationnelle et stratégique* (ANSSI-PA-089) : [messervices.cyber.gouv.fr](https://messervices.cyber.gouv.fr/documents-guides/anssi-guide-gestion_crise_cyber.pdf)
- CNIL, notifier une violation de données personnelles : [cnil.fr/fr/notifier-une-violation-de-donnees-personnelles](https://www.cnil.fr/fr/notifier-une-violation-de-donnees-personnelles)
- Directive (UE) 2022/2555 (NIS2), article 23 : [eur-lex.europa.eu/eli/dir/2022/2555/oj/fra](https://eur-lex.europa.eu/eli/dir/2022/2555/oj/fra)
- 17Cyber : [17cyber.gouv.fr](https://17cyber.gouv.fr/) · Cybermalveillance.gouv.fr : [cybermalveillance.gouv.fr](https://www.cybermalveillance.gouv.fr/)

Partie précédente : [9. Défi du jour 2](09-defi-jour-2.md) · Partie suivante : [11. Exercice de crise sur table](11-exercice-de-crise-sur-table.md)

*[OIV]: Opérateur d'importance vitale
*[OSE]: Opérateur de services essentiels
*[DPO]: Data Protection Officer (délégué à la protection des données)
*[IOC]: Indicator of Compromise (indicateur de compromission)
*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[CNIL]: Commission nationale de l'informatique et des libertés
*[NIS2]: Network and Information Security 2 (directive européenne de cybersécurité)
*[RGPD]: Règlement général sur la protection des données
*[PRIS]: Prestataire de réponse aux incidents de sécurité
*[CERT-FR]: Computer Emergency Response Team français, rattaché à l'ANSSI
*[TLP]: Traffic Light Protocol
