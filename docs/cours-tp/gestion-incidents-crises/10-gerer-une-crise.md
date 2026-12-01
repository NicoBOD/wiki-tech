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
    Lorsque le traitement d'un incident demande des décisions qui dépassent le mandat de l'équipe technique, l'organisation peut activer son dispositif de crise. Cette partie décrit comment activer et faire fonctionner une **cellule de crise**, comment organiser sa **communication** vers des publics très différents, et quelles **obligations réglementaires** s'imposent en cas d'incident ou de violation de données.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 2 h |
| Version décrite | ANSSI-PA-089 v1.0 (décembre 2021), RGPD (règlement (UE) 2016/679), directive NIS2 (UE 2022/2555) |
| Place dans le parcours | Partie 10 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 3 |
| Dernière mise à jour | 2026-12-01 |

## 1. De l'incident à la crise

La partie 1 a posé la distinction : un incident se traite avec les procédures normales de l'équipe de sécurité ; une crise commence là où ces procédures ne suffisent plus. Le passage de l'un à l'autre se décide en général selon des critères fixés à l'avance — temps d'indisponibilité, nombre de systèmes touchés, exposition de données personnelles, impact financier, médiatisation potentielle — pour donner à la personne de garde des critères qu'elle peut appliquer et expliquer.

!!! question "Qui décide d'activer la cellule de crise ?"
    En général, le responsable de la réponse à incident (*incident manager*, voir la partie 2) propose l'activation, et une personne de la direction (ou son représentant désigné) la valide. Cette répartition évite deux écueils : qu'un incident grave reste traité en sous-régime faute d'alerte remontée, ou qu'une cellule de crise se déclenche sans l'aval de ceux qui devront ensuite en assumer les décisions (budget, communication publique).

## 2. La cellule de crise

### 2.1 Qui la compose

La cellule de crise réunit des rôles plus larges que l'équipe technique de la partie 2 : une **direction** qui arbitre, les **équipes techniques** qui remontent l'information et exécutent les décisions, un **référent juridique/DPO** qui évalue les obligations, une **communication** qui prépare les messages, et parfois un **prestataire externe qualifié** (PRIS) pour un regard extérieur ou un renfort de capacité.

![Schéma des rôles : la direction arbitre avec l'appui de l'équipe technique, du juridique et de la communication. La main courante consigne les décisions.](images/schema-cellule-crise.svg){ loading=lazy }
/// caption
Exemple de cellule de crise. L'équipe technique présente les faits, le juridique évalue les obligations, la communication prépare les messages et la direction tranche.
///

Le **DPO** est le délégué à la protection des données. Dans la cellule, il conseille sur l'évaluation du risque pour les personnes et sur les notifications. Le **pilote de crise** organise les points de situation et suit les décisions. Selon la taille de l'organisation, une personne peut tenir plusieurs rôles.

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

Pour les informations qu'elle produit, la cellule peut utiliser le **Traffic Light Protocol** vu en partie 1. Pour une information reçue sous une mention TLP, conserver les restrictions fixées par la source. Une diffusion plus large exige son autorisation explicite.

!!! question "Que dire quand l'investigation est en cours ?"
    Dire ce qui est établi, les mesures déjà prises, ce que le destinataire doit faire et quand un nouveau point sera donné. Si l'étendue de l'accès reste en cours d'évaluation, l'indiquer explicitement. Les premiers messages servent aussi à donner un point de contact commun.

## 4. Les obligations réglementaires

### 4.1 RGPD : la notification d'une violation de données personnelles

Une **violation de données personnelles** peut affecter leur confidentialité, leur intégrité ou leur disponibilité. Le **responsable de traitement**, qui décide des finalités et des moyens de ce traitement, documente chaque violation. Un sous-traitant l'avertit dans les meilleurs délais dès qu'il en a connaissance.

- **Article 33**. Si la violation est susceptible de présenter un risque pour les personnes, le responsable de traitement la signale à l'autorité compétente (la CNIL en France) dès que possible, si possible dans les **72 heures** suivant le moment où il en a pris connaissance. Il motive un éventuel retard et peut transmettre les compléments au fur et à mesure. La notification indique la nature de la violation, les catégories et nombres approximatifs de personnes et d'enregistrements, le point de contact, les conséquences probables et les mesures prises ou prévues.
- **Article 34**. En cas de risque élevé pour les personnes, le responsable de traitement les informe dans les meilleurs délais, en termes clairs. Le paragraphe 3 prévoit des exceptions, notamment si les données concernées étaient rendues incompréhensibles aux personnes non autorisées.

!!! question "À quel moment commence le délai ?"
    Au moment où l'organisation a une certitude raisonnable qu'un incident a compromis des données personnelles. Le risque pour les personnes détermine ensuite s'il faut notifier. Noter l'heure du constat et les éléments qui le justifient dans la main courante.

!!! note "Le fichier clients du lab"
    Le fichier contient des données fictives. L'audit établit qu'un processus de la session compromise a ouvert ce fichier en lecture. Dans un cas comparable avec de vraies données, l'accès non autorisé peut constituer une violation. Évaluer le risque pour les personnes et documenter la décision de notification. L'ouverture du fichier et son éventuelle sortie du système sont deux faits à établir séparément.

### 4.2 NIS2 : les délais européens et la transposition française

La directive (UE) 2022/2555, dite NIS2, prévoit que les entités couvertes notifient au CSIRT ou à l'autorité compétente les **incidents importants**. L'article 23 vise notamment une perturbation opérationnelle grave, des pertes financières pour l'entité ou des dommages considérables pour d'autres personnes, que ces effets soient constatés ou possibles.

- **Sans retard injustifié, au plus tard dans les 24 heures** suivant la prise de connaissance : envoyer une alerte précoce. Indiquer, le cas échéant, le soupçon d'un acte illicite ou malveillant et la possibilité d'un impact transfrontière.
- **Sans retard injustifié, au plus tard dans les 72 heures** suivant la prise de connaissance : envoyer la notification avec une première évaluation de la gravité et de l'impact et les indicateurs disponibles.
- **Dans le mois qui suit la notification d'incident** : envoyer le rapport final. Si l'incident est toujours en cours, transmettre à cette échéance un rapport d'avancement. Le rapport final suit dans le mois qui suit le traitement de l'incident.

L'article 23 prévoit aussi un rapport intermédiaire sur demande. Pour un prestataire de services de confiance, la notification d'un incident important affectant la fourniture de ces services intervient dans les **24 heures**.

![Deux frises distinctes : le RGPD part de la connaissance de la violation et prévoit une notification si possible dans les 72 heures. NIS2 part de la connaissance de l'incident important et prévoit une alerte sous 24 heures, une notification sous 72 heures et un rapport dans le mois qui suit cette notification.](images/schema-delais-rgpd-nis2.svg){ loading=lazy }
/// caption
Les deux délais partent de constats différents. Dans le régime général de NIS2, le délai du rapport final part de l'envoi de la notification d'incident.
///

!!! danger "Ces délais ne sont pas encore applicables en France"
    À la date de rédaction de ce parcours, la loi française qui transpose NIS2 — le projet de loi **relatif à la résilience des infrastructures critiques et au renforcement de la cybersécurité** (dit « loi Résilience », qui transpose aussi les directives CER et DORA) — n'est **pas encore promulguée**. Déposé au Sénat le 15 octobre 2024 en procédure accélérée, le texte a été adopté par le Sénat en première lecture le 12 mars 2025, puis adopté avec modifications par l'Assemblée nationale le 17 novembre 2026 ; la procédure parlementaire se poursuit (une commission mixte paritaire doit encore établir un texte commun). **Les délais 24 h / 72 h / 1 mois ci-dessus ne sont donc pas, à ce jour, des obligations légales en vigueur en France** : ils décrivent ce que prévoit la directive européenne, que la loi française reprendra une fois promulguée. Avant d'affirmer qu'une obligation est en vigueur, vérifier l'état de la transposition dans le [dossier législatif du Sénat](https://www.senat.fr/dossier-legislatif/pjl24-033.html), sur Légifrance ou sur [cyber.gouv.fr](https://cyber.gouv.fr/). Le projet de loi désigne l'ANSSI comme autorité nationale compétente.

### 4.3 Qui prévenir

| Situation | Qui prévenir |
|---|---|
| Violation de données personnelles | CNIL si la violation présente un risque pour les personnes. Informer aussi les personnes si le risque est élevé, sous réserve des exceptions de l'article 34. |
| Incident de cybersécurité touchant une administration, un OIV ou un OSE | CERT-FR (ANSSI) |
| Particulier, petite entreprise ou association victime | 17Cyber ou cybermalveillance.gouv.fr |
| Besoin d'un appui technique qualifié | un prestataire PRIS (réponse à incident) |
| Infraction pénale (accès frauduleux, extorsion…) | dépôt de plainte (service-public.fr donne la marche à suivre) |

Le **CERT-FR**, rattaché à la sous-direction Opérations de l'ANSSI, sert en priorité les administrations, les opérateurs d'importance vitale (OIV) et les opérateurs de services essentiels (OSE). **17Cyber**, porté conjointement par la police nationale, la gendarmerie nationale et cybermalveillance.gouv.fr, oriente les particuliers et petites structures via un questionnaire de diagnostic, puis vers le dépôt de plainte si besoin — il ne dépose pas la plainte à la place de la victime.

## 5. Questions de révision

1. Qui, en général, propose puis valide l'activation d'une cellule de crise ?
2. Quelle est la différence entre la fiche d'incident (partie 4) et la main courante de crise ?
3. Une entreprise constate un accès non autorisé à un fichier de données clients. De quels éléments a-t-elle besoin pour décider qui prévenir et à quel moment ?
4. À partir de quel événement court le délai du rapport final prévu par NIS2 ? Où vérifier l'état de sa transposition en France ?
5. Un particulier victime d'un rançongiciel sur son ordinateur personnel : vers quel service l'orienter ?

??? success "Corrigé"
    1. Le responsable de la réponse à incident propose l'activation (il perçoit l'ampleur dépasser les procédures normales), et une personne de la direction la valide — pour que la décision engage ceux qui en assumeront les conséquences.
    2. La fiche d'incident documente un incident technique précis (systèmes concernés, IOC, gravité). La main courante de crise documente les décisions prises par la cellule de crise, souvent non techniques, à l'échelle de toute la crise.
    3. Relever l'heure où la violation a été établie avec une certitude raisonnable et évaluer le risque pour les personnes. Si la notification est requise, prévenir la CNIL dès que possible, si possible dans les 72 heures. En cas de risque élevé, informer aussi les personnes dans les meilleurs délais, sous réserve des exceptions de l'article 34.
    4. En principe, le mois part de l'envoi de la notification d'incident. Si l'incident se poursuit, un rapport d'avancement est dû à cette échéance. Le dossier du Sénat permet de suivre le projet de loi et Légifrance de vérifier les textes publiés.
    5. Vers **17Cyber** ou **cybermalveillance.gouv.fr** : le CERT-FR sert en priorité les administrations et les grands opérateurs, pas les particuliers.

## Ressources

- ANSSI, *Crise d'origine cyber, les clés d'une gestion opérationnelle et stratégique* (ANSSI-PA-089) : [messervices.cyber.gouv.fr](https://messervices.cyber.gouv.fr/documents-guides/anssi-guide-gestion_crise_cyber.pdf)
- [CNIL, notifier une violation de données personnelles](https://cnil.fr/fr/services-en-ligne/notifier-une-violation-de-donnees-personnelles) — téléservice et seuils de notification.
- [Comité européen de la protection des données, lignes directrices 9/2022](https://www.edpb.europa.eu/documents/guideline/guidelines-92022-on-personal-data-breach-notification-under-gdpr_en) — prise de connaissance et évaluation du risque.
- [ANSSI, anticiper et gérer sa communication de crise cyber](https://messervices.cyber.gouv.fr/guides/anticiper-et-gerer-sa-communication-de-crise-cyber) — validation et contenu des messages.
- Directive (UE) 2022/2555 (NIS2), article 23 : [texte officiel de la directive](https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX%3A32022L2555)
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
