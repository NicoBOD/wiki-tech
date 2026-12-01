---
title: "Exercice de crise sur table"
date: 2026-11-30
author: Nicolas BODAINE
tags:
  - cybersecurite
  - gestion-de-crise
  - exercice
difficulty: intermédiaire
os: Debian 13
status: publié
---

# 11. Exercice de crise sur table

!!! abstract "Résumé"
    Un **exercice de crise sur table** (*tabletop exercise*) fait vivre une crise sans toucher à aucun système réel : un scénario se déroule en plusieurs temps, et à chaque étape, il faut décider — sans filet, sans pas-à-pas, et souvent sans toute l'information qu'on voudrait avoir. Cet exercice part d'un fichier de données clients exposé sur `incidents-cible` (le même que celui évoqué en partie 10) et escalade jusqu'à une véritable crise.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 2 h |
| Place dans le parcours | Partie 11 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 3 |
| Dernière mise à jour | 2026-12-01 |

## 1. Comment se déroule l'exercice

Un exercice sur table se joue à plusieurs (un animateur qui distribue les **injects** — les événements du scénario — et des participants qui tiennent chacun un rôle), ou seul en jouant successivement chaque rôle. Chaque événement est communiqué uniquement au moment prévu. Les rôles à distribuer reprennent ceux des parties 2 et 10 : responsable de la réponse à incident, RSSI, référent juridique/DPO, communication, direction.

Chaque inject arrive à un moment donné (noté **T+…**, le temps écoulé dans le scénario) et demande une décision avant de passer au suivant. Pour une séance de 2 h, prévoir par exemple 15 min de préparation, 15 min par inject et 30 min de débriefing. Il n'y a pas de bonne réponse unique : le but est de s'exercer à décider vite, avec une information incomplète, comme en situation réelle.

!!! question "Pourquoi un exercice sur table plutôt qu'un exercice technique ?"
    L'ANSSI distingue les deux dans sa collection *Gestion de crise cyber* : un exercice technique (comme le lab des jours 1 et 2) entraîne les gestes de détection et de traitement ; un exercice sur table entraîne la **décision**, la **coordination** et la **communication** — des compétences qui ne s'exercent pas dans un terminal. Les deux sont complémentaires, et une organisation mature pratique régulièrement les deux.

!!! note "Garder une trace de chaque décision"
    Pour chaque inject, noter l'heure, les faits connus, la décision, la personne chargée de l'exécuter et l'heure du prochain point. En cas de doute sur une information, noter ce qu'il reste à vérifier et qui s'en charge.

## 2. Le scénario

**Contexte** : une organisation fictive, la « Société Lumière », héberge un serveur intranet sur une machine équivalente à `incidents-cible`, avec un fichier `clients.csv` contenant des données de 5 clients (nom, prénom, e-mail, téléphone).

### Inject 1 — T+0 min

> Un message anonyme est reçu sur l'adresse de contact de l'entreprise : « Votre serveur `192.168.8.100` est mal protégé. On a eu accès au compte `support`. Payez, ou vos données clients seront publiées demain. »

**À décider** : qui informer en premier ? Cet inject est-il un incident ou déjà une crise ? Quelles actions techniques immédiates lancer (voir les parties 6 et 7) ?

### Inject 2 — T+20 min

> L'équipe technique confirme : le compte `support` a bien été compromis (traces identiques à celles des parties 3 et 4), et le fichier `clients.csv` a été consulté par ce compte peu avant le message.

**À décider** : la cellule de crise doit-elle être activée ? Qui en informer en interne ? Quelles obligations réglementaires commencent à courir (partie 10) ?

### Inject 3 — T+45 min

> Une cliente appelle : elle a reçu un e-mail suspect qui cite son numéro de téléphone exact, qui figure aussi dans `clients.csv`. L'origine du numéro dans ce message reste à confirmer. Elle demande si ses données ont fuité.

**À décider** : que répondre à cette cliente, à ce stade de l'investigation ? Qui est habilité à lui répondre ? Faut-il déjà informer l'ensemble des clients du fichier ?

### Inject 4 — T+1 h 30

> Un journaliste spécialisé contacte l'entreprise : il a eu connaissance du message de rançon (par une fuite ou par la cliente elle-même) et demande une réaction avant publication d'un article, dans les deux heures.

**À décider** : qui répond au journaliste, et avec quel message ? Quel niveau de détail technique donner (revoir le TLP, partie 1 et 10) ? Faut-il publier un communiqué avant que l'article ne sorte ?

### Inject 5 — T+2 h

> L'investigation confirme que seules les données du fichier `clients.csv` ont été consultées (aucune autre base) et la direction décide de ne pas donner suite à la demande de rançon.

**À décider** : la notification à la CNIL (72 heures, partie 10) — le délai a-t-il commencé à courir à l'inject 1 ou à l'inject 2 ? Informer individuellement les 5 clients concernés ? Rédiger un communiqué public ?

## 3. Débriefing

Une fois les cinq injects joués, reprendre à froid :

1. À quel moment la cellule de crise aurait-elle dû être activée, et pourquoi pas plus tôt ou plus tard ?
2. À quel moment l'équipe a-t-elle établi la violation avec une certitude raisonnable ? Quel risque pour les clients justifiait une notification à la CNIL, et à quelle échéance ?
3. Les messages donnés à la cliente (inject 3) et au journaliste (inject 4) étaient-ils cohérents entre eux ?
4. Qu'est-ce qui aurait été plus facile si la cellule de crise avait eu, à l'avance, des messages types déjà préparés (partie 10, section 3) ?

??? success "Points de repère pour le débriefing"
    - L'inject 1 justifie une vérification rapide. À l'inject 2, l'accès au compte et au fichier est établi. En cas de notification requise, compter les 72 heures à partir de cette prise de connaissance. Les éléments manquants peuvent être transmis ensuite (article 33, paragraphe 4). Évaluer à part si le risque est assez élevé pour informer directement les clients. Les délais de NIS2 dépendent du champ applicable à l'organisation et du caractère important de l'incident.
    - L'inject 3 arrive **avant** que l'organisation ait elle-même décidé de communiquer : c'est une situation fréquente en crise réelle. Une réponse honnête mais prudente (« nous investiguons, nous reviendrons vers vous ») vaut mieux qu'une promesse qui pourrait être démentie plus tard par les faits.
    - Le message au journaliste (inject 4) et celui à la cliente (inject 3) doivent rester cohérents : des détails contradictoires entre les deux nuiraient à la crédibilité de l'organisation bien plus que l'incident lui-même.
    - Un message type préparé à l'avance (partie 10) ne se rédige pas sous pression : il structure la réponse (ce qui s'est passé, ce qui est fait, ce que le destinataire doit faire) et se personnalise rapidement selon le destinataire.

## Ressources

- [ANSSI, organiser un exercice de gestion de crise cyber](https://messervices.cyber.gouv.fr/guides/organiser-un-exercice-de-gestion-de-crise-cyber) — préparation, animation et débriefing.
- CNIL, délai de notification d'une violation de données : [téléservice de la CNIL](https://cnil.fr/fr/services-en-ligne/notifier-une-violation-de-donnees-personnelles)

Partie précédente : [10. Gérer une crise](10-gerer-une-crise.md) · Partie suivante : [12. Retour d'expérience et rapport post-incident](12-retour-experience-rapport.md)

*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[CNIL]: Commission nationale de l'informatique et des libertés
*[RGPD]: Règlement général sur la protection des données
*[TLP]: Traffic Light Protocol
