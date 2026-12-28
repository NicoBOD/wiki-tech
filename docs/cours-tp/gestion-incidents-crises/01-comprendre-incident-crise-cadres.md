---
title: "Comprendre incident, crise et cadres de référence"
date: 2026-11-30
author: Nicolas BODAINE
tags:
  - cybersecurite
  - gestion-des-incidents
  - cours
difficulty: intermédiaire
os: Debian 13
status: publié
---

# 1. Comprendre incident, crise et cadres de référence

!!! abstract "Résumé"
    Cette partie pose le vocabulaire commun du parcours : ce qu'est un événement, un incident, une crise, et comment deux grands cadres de référence (NIST et ISO) organisent la réponse à incident. À la fin, il est possible de ranger un fait observé (une connexion refusée, un service qui plante, un serveur chiffré par un rançongiciel) dans la bonne catégorie, et de savoir dans quelle phase du processus se trouve une organisation qui y fait face.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 1 h 30 |
| Version décrite | NIST SP 800-61 révision 3 (2025), ISO/IEC 27035-1/-2:2023 |
| Place dans le parcours | Partie 1 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 1 |
| Dernière mise à jour | 2026-12-01 |

## 1. Événement, incident, crise : trois mots, trois seuils

Ces trois mots s'utilisent souvent l'un pour l'autre dans le langage courant, mais ils désignent des réalités très différentes, et la différence a des conséquences concrètes : elle détermine qui agit, avec quel processus, et avec quels pouvoirs.

**Un événement de sécurité** est une occurrence constatée qui *pourrait* indiquer un problème : une tentative de connexion refusée, un antivirus qui détecte un fichier suspect, un pic de trafic réseau. La norme ISO/IEC 27035-1:2023 le définit comme une occurrence qui indique une possible atteinte à la sécurité de l'information ou une défaillance des mesures de sécurité. Un événement peut avoir une explication ordinaire, par exemple un mot de passe mal tapé, une sauvegarde qui échoue une fois, un scan automatique d'Internet qui teste des milliers de serveurs au hasard. Un événement ne veut pas dire qu'une attaque a réussi.

**Un incident de sécurité** peut correspondre à un événement ou à plusieurs événements liés qui nuisent à l'organisation ou risquent de lui nuire : un compte compromis, un service rendu indisponible, des données volées. Le NIST (SP 800-61 révision 3) le définit comme une occurrence qui compromet réellement ou de façon imminente, sans autorisation légale, l'intégrité, la confidentialité ou la disponibilité d'une information ou d'un système, ou qui constitue une violation des règles de sécurité. Les jours 1 et 2 montrent comment l'équipe de sécurité traite un incident avec ses procédures de réponse.

**Une crise** commence là où les procédures normales ne suffisent plus. L'ANSSI, dans son guide *Crise d'origine cyber*, la définit comme une déstabilisation immédiate et majeure du fonctionnement courant d'une organisation : arrêt d'activités, impossibilité de délivrer des services, pertes financières lourdes, perte d'intégrité majeure. Une crise exige une organisation à part — une cellule de crise — qui prend des décisions sous pression, avec une communication vers des publics très différents (direction, clients, autorités, parfois presse). C'est le sujet du jour 3.

!!! question "Pourquoi distinguer les trois ?"
    Parce qu'une mauvaise estimation du seuil a un coût des deux côtés. Traiter une crise comme un simple incident, c'est sous-réagir : la cellule de crise n'est pas activée, la direction découvre le problème par la presse, les obligations réglementaires (72 h pour le RGPD, voir la partie 10) sont dépassées sans que personne ne s'en soit inquiété. À l'inverse, déclencher une cellule de crise pour un événement mineur épuise une équipe et décrédibilise le dispositif pour la prochaine fois.

!!! note "Les trois propriétés à examiner"
    La **confidentialité** concerne qui peut accéder aux informations. L'**intégrité** concerne leur exactitude et leur protection contre les modifications non autorisées. La **disponibilité** concerne l'accès aux systèmes ou aux données au moment où ils sont nécessaires.

Le passage d'un incident à une crise n'est pas automatique ni toujours net. ISO/IEC 27035-1:2023 prévoit explicitement cette escalade : l'équipe de gestion d'incident peut transférer la responsabilité à une structure de gestion de crise si l'ampleur le justifie, puis la reprendre une fois la crise résolue.

## 2. Le cadre NIST : la réponse à incident dans la gestion du risque

Le document de référence américain sur la réponse à incident a changé de forme en 2025. La révision 2 du NIST SP 800-61 (2012), encore très citée, décrivait un cycle en quatre phases :

1. **Preparation** (préparation)
2. **Detection & Analysis** (détection et analyse)
3. **Containment, Eradication & Recovery** (confinement, éradication et reprise)
4. **Post-Incident Activity** (activités post-incident)

Cette révision 2 est **retirée** depuis avril 2025, remplacée par la révision 3, qui change d'approche : ce n'est plus un guide de manipulation d'incident autonome, mais un **profil communautaire du Cybersecurity Framework (CSF) 2.0**. L'idée : la réponse à incident n'est pas une activité à part, elle s'intègre dans la gestion globale du risque cyber de l'organisation, structurée par les six fonctions du CSF 2.0.

| Fonction CSF 2.0 | Rôle dans la réponse à incident |
|---|---|
| **Govern** (gouverner) | politiques, rôles, obligations : la préparation organisationnelle |
| **Identify** (identifier) | connaître ses actifs et ses risques ; porte aussi l'amélioration continue (catégorie *Improvement*) |
| **Protect** (protéger) | mesures qui réduisent la probabilité ou l'impact d'un incident |
| **Detect** (détecter) | repérer qu'un incident est en cours |
| **Respond** (répondre) | agir pendant l'incident : analyser, contenir, communiquer |
| **Recover** (rétablir) | revenir à un fonctionnement normal |

Govern, Identify et Protect correspondent à la préparation au sens large ; Detect, Respond et Recover sont la réponse à incident proprement dite. Un changement important par rapport à la révision 2 : l'amélioration continue (les enseignements tirés) n'est plus une phase séparée à la fin, mais une activité continue (catégorie **ID.IM — Improvement**), alimentée en permanence par toutes les fonctions, pas seulement après la reprise.

!!! question "Pourquoi ce changement en 2025 ?"
    Le document explique que la révision 2 convenait à des incidents rares, limités, réglés en un jour ou deux. Aujourd'hui, les incidents sont plus fréquents, plus dommageables, et la reprise prend parfois des semaines ou des mois : une boucle en 4 phases isolée de la gestion du risque devenait trop étroite. Rien n'empêche une équipe d'utiliser quand même, en interne, un déroulé proche des 4 phases historiques — c'est d'ailleurs ce que ce parcours garde comme fil conducteur jours 1 et 2, par clarté pédagogique — mais il est utile de savoir que le document de référence actuel ne le présente plus ainsi.

## 3. Le cadre ISO/IEC 27035 : le processus en cinq phases

La norme internationale ISO/IEC 27035 (parties 1 et 2, édition 2023) décrit un processus de gestion des incidents en cinq phases, plus proche dans sa forme de l'ancien cycle NIST :

1. **Plan and prepare** (planifier et préparer) : politiques, équipe, procédures, outils.
2. **Detect and report** (détecter et signaler) : repérer un événement et le faire remonter.
3. **Assess and decide** (évaluer et décider) : qualifier l'événement — est-ce un incident ? de quelle gravité ?
4. **Respond** (répondre) : confiner, éradiquer, restaurer, communiquer.
5. **Learn lessons** (tirer les enseignements) : retour d'expérience, mise à jour des procédures.

La partie 2 de la norme (27035-2) détaille spécifiquement comment préparer la capacité de réponse à incident (phase 1) et comment organiser le retour d'expérience (phase 5).

Un parcours équivalent, plus ancien et très répandu dans la communauté (notamment nord-américaine), est le modèle **SANS PICERL**, en six étapes dont l'acronyme reprend les initiales : <strong>P</strong>reparation, <strong>I</strong>dentification, <strong>C</strong>ontainment, <strong>E</strong>radication, <strong>R</strong>ecovery, <strong>L</strong>essons Learned. Il n'a pas le statut d'une norme, mais sert souvent de repère mnémotechnique.

Ce parcours ne cherche pas à faire choisir entre ces cadres : ils décrivent la même réalité avec un découpage un peu différent. Le schéma et le tableau ci-dessous les font correspondre.

![Quatre colonnes alignées sur la même échelle de temps : ce parcours, ISO/IEC 27035, SANS PICERL, et le NIST SP 800-61 révision 2 historique, de la préparation jusqu'aux enseignements tirés](images/schema-cadres-correspondance.svg){ loading=lazy }
/// caption
Un même déroulé, découpé différemment selon le cadre de référence.
///

| Jours de ce parcours | ISO/IEC 27035 | SANS PICERL | NIST SP 800-61 r2 (historique) |
|---|---|---|---|
| Jour 1 — comprendre, préparer, détecter | Plan and prepare · Detect and report | Preparation · Identification | Preparation |
| Jour 1-2 — analyser, qualifier | Assess and decide | Identification | Detection & Analysis |
| Jour 2 — contenir, éradiquer, restaurer, preuves | Respond | Containment · Eradication · Recovery | Containment, Eradication & Recovery |
| Jour 3 — retour d'expérience | Learn lessons | Lessons Learned | Post-Incident Activity |

## 4. Le partage d'information : le Traffic Light Protocol (TLP)

Au fil d'un incident, de nombreuses informations sensibles circulent (indicateurs de compromission, détails techniques, parfois des informations sur des personnes). Le **Traffic Light Protocol**, maintenu par le FIRST (Forum of Incident Response and Security Teams), fixe un code simple pour indiquer jusqu'où une information peut être partagée. C'est la version **TLP 2.0** qui fait référence depuis août 2022.

| Niveau | Partage autorisé |
|---|---|
| **TLP:RED** | aux seuls destinataires nommément désignés, aucune divulgation ultérieure |
| **TLP:AMBER+STRICT** | à l'intérieur de l'organisation du destinataire uniquement, pas à ses clients |
| **TLP:AMBER** | dans l'organisation du destinataire et auprès de ses clients, selon le besoin d'en connaître |
| **TLP:GREEN** | au sein d'une communauté de confiance (pairs, partenaires), jamais par un canal public |
| **TLP:CLEAR** | sans limite de divulgation |

Ce code reviendra dans les parties sur la communication de crise (jour 3) : une cellule de crise doit décider quel niveau TLP donner à chaque information avant de la transmettre, y compris en interne.

## 5. Questions de révision

1. Un pare-feu bloque automatiquement 200 tentatives de connexion par jour venant d'adresses IP inconnues : s'agit-il d'un événement, d'un incident, ou d'une crise ?
2. Pourquoi la révision 3 du NIST SP 800-61 ne présente-t-elle plus la réponse à incident comme un cycle à 4 phases isolé ?
3. Dans quelle fonction du CSF 2.0 se range l'amélioration continue selon la révision 3 du NIST SP 800-61, et pourquoi n'est-ce plus une phase séparée à la fin ?
4. Citer les cinq phases du processus ISO/IEC 27035, dans l'ordre.
5. Une analyste reçoit un rapport d'incident marqué TLP:AMBER. Peut-elle le transmettre telle quelle à un journaliste qui enquête sur le sujet ?

??? success "Corrigé"
    1. **Un événement.** Un blocage automatique par un pare-feu, sans signe que l'une de ces tentatives ait réussi, reste une occurrence qui *pourrait* indiquer un problème — pas une atteinte avérée. Si l'une de ces tentatives aboutissait à une connexion réussie sur un compte non autorisé, on basculerait vers un incident.
    2. Parce que les incidents sont aujourd'hui plus fréquents et plus dommageables, avec des reprises qui durent parfois des semaines ou des mois : un cycle fermé en 4 phases, pensé pour des incidents rares et réglés en un jour ou deux, ne reflétait plus la réalité. La révision 3 intègre donc la réponse à incident dans la gestion continue du risque (CSF 2.0), plutôt que de la traiter comme une boucle à part.
    3. Dans **Identify (Identifier)**, catégorie **Improvement**. Ce n'est plus une phase séparée parce que les enseignements doivent remonter en continu, au fur et à mesure qu'ils sont identifiés par n'importe quelle fonction (Govern, Detect, Respond…), pas seulement une fois la reprise terminée.
    4. Plan and prepare · Detect and report · Assess and decide · Respond · Learn lessons.
    5. **Non.** TLP:AMBER limite le partage à l'organisation du destinataire et à ses clients, selon le besoin d'en connaître — un journaliste extérieur n'entre dans aucune de ces catégories. Le destinataire doit obtenir l'autorisation explicite de la source avant d'élargir la diffusion.

## Ressources

- NIST SP 800-61 révision 3, *Incident Response Recommendations and Considerations for Cybersecurity Risk Management: A CSF 2.0 Community Profile* : structure complète du profil, tableaux de correspondance avec les fonctions du CSF 2.0. [csrc.nist.gov/pubs/sp/800/61/r3/final](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- ISO/IEC 27035-1:2023, sommaire et avant-propos (clause 5, les cinq phases du processus). [webstore.iec.ch/publication/83157](https://webstore.iec.ch/publication/83157)
- FIRST, *Traffic Light Protocol (TLP)* : définition des cinq niveaux. [first.org/tlp](https://www.first.org/tlp/)

Partie suivante : [2. Se préparer : équipe, rôles, procédures, montage du lab](02-se-preparer-equipe-lab.md)

*[CSF]: Cybersecurity Framework (cadre de cybersécurité du NIST)
*[NIST]: National Institute of Standards and Technology
*[ISO]: International Organization for Standardization
*[FIRST]: Forum of Incident Response and Security Teams
*[TLP]: Traffic Light Protocol
*[PICERL]: Preparation, Identification, Containment, Eradication, Recovery, Lessons Learned
