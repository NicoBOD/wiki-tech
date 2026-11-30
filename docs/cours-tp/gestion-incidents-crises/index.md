---
title: "Parcours Gestion des incidents et des crises de cybersécurité : cours et travaux pratiques en 3 jours"
date: 2026-11-30
author: Nicolas BODAINE
tags:
  - cybersecurite
  - gestion-des-incidents
  - gestion-de-crise
  - forensique
  - cours
  - travaux-pratiques
difficulty: intermédiaire
os: Debian 13
status: publié
---

<!-- ============================================================ -->
<!-- ⚠️ RAPPEL IMPORTANT :                                          -->
<!-- Pensez TOUJOURS à ajouter une entrée dans le fichier d'index  -->
<!-- (index.md) du dossier correspondant (ex: docs/cloud/index.md) -->
<!-- afin de référencer ce nouvel article et permettre aux         -->
<!-- visiteurs de le trouver et de cliquer dessus !                -->
<!-- ============================================================ -->

# Gestion des incidents et des crises de cybersécurité : cours et travaux pratiques en 3 jours

!!! abstract "Résumé"
    Ce parcours de **trois jours** apprend à **détecter, analyser et traiter un incident de cybersécurité**, puis à **coordonner une crise** quand l'incident dépasse les capacités habituelles d'une organisation. Les deux premiers jours suivent le cycle de réponse à incident (préparation, détection, analyse, confinement, éradication, reprise, préservation des preuves) sur un **scénario d'intrusion mis en scène dans un laboratoire virtuel** : un compte à mot de passe faible est deviné par force brute, puis utilisé pour poser une tâche de persistance. Le troisième jour aborde la **gestion de crise** : cellule de crise, communication, obligations réglementaires (RGPD, NIS2), exercice sur table et rapport post-incident.

    Tout se passe dans deux machines virtuelles **Debian 13** en ligne de commande, créées avec **VMware Workstation**, **VirtualBox**, **Proxmox VE** ou **KVM/virt-manager**. Cette page rassemble ce qu'il faut garder sous la main pendant tout le parcours : le plan, le schéma du lab, les comptes et mots de passe, le dimensionnement des machines virtuelles et les instantanés conseillés.

| Propriété | Valeur |
|-----------|--------|
| Public | Personnes ayant des bases de cybersécurité, de gestion de projet et de gestion des risques informatiques |
| Durée totale | 3 jours de 7 h (21 h) ; chaque partie inclut ses questions de révision |
| Version décrite | Debian **13.7** « trixie », NIST SP 800-61 révision 3 (avril 2025), ISO/IEC 27035-1/-2:2023, MITRE ATT&CK v20.1, fail2ban 1.1, nftables 1.1.3 |
| Dernière mise à jour | 2026-11-30 |

<!-- NOTE DE RÉDACTION (non affichée) : Parcours construit en novembre 2026 à partir d'une fiche de programme (Ycode A2627_0247, Mastère 2 Cybersécurité) qui ne contenait ni cours ni TP, seulement des objectifs pédagogiques et des volumes horaires (28 h dont 7 h d'e-learning hors parcours, 21 h en classe réparties ici sur 3 jours). Contenu et scénario construits de toutes pièces, vérifiés contre les sources officielles (NIST, ISO, CNIL, EUR-Lex, ANSSI, FIRST, MITRE) le 30 novembre 2026 - voir le résumé des écarts livré avec la PR. Jours 1 et 2 rejoués intégralement dans un lab KVM (Debian 13.7, image cloud) le 30 novembre 2026 : scan nmap, force brute hydra, persistance par tâche cron, analyse auth.log/audit, confinement (verrouillage de compte, nftables), préservation de preuves (sha256sum, export, vérification), éradication, restauration, surveillance (fail2ban, testé en conditions réelles). Le défi final (partie 13) introduit une variante de persistance (clé SSH autorisée, T1098.004) elle aussi rejouée et vérifiée, y compris l'angle mort des règles d'audit de la partie 2 et sa correction. Jour 3 (parties 10 à 12) : contenu de cours/exercice, pas de lab (pas de VM à l'appui) ; faits réglementaires (RGPD, NIS2) vérifiés par agent dédié, état de la transposition française de NIS2 à vérifier de nouveau avant le cours si la date a changé. Public déduit des seuls prérequis du document source, jamais la classe ou le niveau. -->

---

## Objectifs du parcours

À la fin du parcours, il est possible de :

- **situer** la réponse à incident dans le cadre NIST (SP 800-61 r3, profil du CSF 2.0) et le processus ISO/IEC 27035, et distinguer événement, incident et crise ;
- **détecter** un incident à partir de journaux système et réseau, et le qualifier (gravité, type, étendue) avec une fiche d'incident ;
- **confiner, éradiquer et restaurer** un système compromis sans perdre les preuves ;
- **préserver la chaîne de conservation** des preuves numériques en vue d'une investigation ou d'une procédure ;
- **activer et faire fonctionner une cellule de crise** : rôles, décisions, communication interne et externe ;
- **respecter les obligations réglementaires** d'un incident ou d'une violation de données (RGPD, NIS2) et savoir qui prévenir (CNIL, ANSSI/CERT-FR) ;
- **conduire un retour d'expérience** et rédiger un rapport post-incident exploitable.

## Plan du parcours

Chaque partie mêle explications et pratique ; les durées sont indicatives. « TP » utilise les VM du lab, « cours » n'en a pas besoin, « mixte » alterne les deux.

### Jour 1 — Comprendre et détecter

| # | Partie | Type | Durée | Machines allumées |
|---|--------|------|-------|---|
| 1 | [Comprendre incident, crise et cadres de référence](01-comprendre-incident-crise-cadres.md) | cours | 1 h 30 | aucune |
| 2 | [Se préparer : équipe, rôles, procédures, montage du lab](02-se-preparer-equipe-lab.md) | mixte | 1 h 30 | incidents-cible, incidents-attaquante |
| 3 | [Détecter : journaux, indicateurs, MITRE ATT&CK](03-detecter-journaux-indicateurs.md) | TP | 1 h 45 | incidents-cible, incidents-attaquante |
| 4 | [Analyser et qualifier un incident](04-analyser-qualifier-incident.md) | TP | 1 h 30 | incidents-cible |
| 5 | [Défi du jour 1](05-defi-jour-1.md) | mise en situation | 45 min | incidents-cible |

### Jour 2 — Traiter l'incident

| # | Partie | Type | Durée | Machines allumées |
|---|--------|------|-------|---|
| 6 | [Contenir et éradiquer](06-contenir-et-eradiquer.md) | mixte | 2 h | incidents-cible, incidents-attaquante |
| 7 | [Préserver les preuves (chaîne de conservation, collecte)](07-preserver-les-preuves.md) | TP | 2 h | incidents-cible |
| 8 | [Restaurer et surveiller](08-restaurer-et-surveiller.md) | TP | 1 h 30 | incidents-cible |
| 9 | [Défi du jour 2](09-defi-jour-2.md) | mise en situation | 1 h 30 | incidents-cible, incidents-attaquante |

### Jour 3 — Gérer la crise

| # | Partie | Type | Durée |
|---|--------|------|-------|
| 10 | [Gérer une crise : cellule de crise, communication, obligations réglementaires](10-gerer-une-crise.md) | cours | 2 h |
| 11 | [Exercice de crise sur table](11-exercice-de-crise-sur-table.md) | exercice | 2 h |
| 12 | [Retour d'expérience et rapport post-incident](12-retour-experience-rapport.md) | mixte | 1 h 30 |
| 13 | [Défi final](13-defi-final.md) | mise en situation | 1 h 30 |

Le jour 3 n'utilise plus les VM du lab : il se joue sur table (exercice) ou par écrit (rapport).

## Schéma du lab

![Schéma du lab : deux VM Debian reliées par un réseau NAT 192.168.8.0/24](images/schema-lab.svg){ loading=lazy }
///caption
incidents-attaquante mène le scénario, incidents-cible est la machine à surveiller et à investiguer.
///

## Plan d'adressage

Les deux machines sont reliées à un même réseau NAT. Un réseau NAT équivalent se recrée dans n'importe quel hyperviseur ; seule l'adresse de la passerelle change.

=== "KVM / virt-manager (ce lab)"

    | Machine | IP | Passerelle |
    |---|---|---|
    | incidents-cible | 192.168.8.100/24 | 192.168.8.1 |
    | incidents-attaquante | 192.168.8.200/24 | 192.168.8.1 |

    Réseau NAT par défaut de libvirt (`default`), créé automatiquement à l'installation de KVM.

=== "VMware Workstation"

    | Machine | IP | Passerelle |
    |---|---|---|
    | incidents-cible | 192.168.8.100/24 | 192.168.8.2 |
    | incidents-attaquante | 192.168.8.200/24 | 192.168.8.2 |

    Utiliser le réseau **VMnet8 (NAT)** par défaut, ou créer un réseau NAT dédié dans **Edit > Virtual Network Editor**. VMware place sa passerelle NAT sur `.2` du sous-réseau choisi.

=== "VirtualBox"

    | Machine | IP | Passerelle |
    |---|---|---|
    | incidents-cible | adresse attribuée par le NAT Network | — |
    | incidents-attaquante | adresse attribuée par le NAT Network | — |

    Créer un **réseau NAT** (pas le simple mode « NAT » par machine, qui isole les VM entre elles) dans **Fichier > Outils > Gestionnaire de réseau hôte**, puis attacher les deux VM à ce réseau NAT. Fixer les adresses dans la configuration de l'interface de chaque VM si l'on veut retrouver `.100` et `.200`.

=== "Proxmox VE"

    | Machine | IP | Passerelle |
    |---|---|---|
    | incidents-cible | 192.168.8.100/24 | 192.168.8.1 |
    | incidents-attaquante | 192.168.8.200/24 | 192.168.8.1 |

    Créer un bridge Linux dédié (`vmbr1`) avec une adresse `192.168.8.1/24` côté hôte Proxmox, cocher **NAT/Masquerade** dans les options réseau du nœud, puis brancher les deux VM sur ce bridge.

## Comptes et mots de passe

!!! warning "Lab pédagogique"
    En production, chaque mot de passe serait unique, complexe, et jamais partagé entre plusieurs comptes ou plusieurs machines. Ici, un seul mot de passe sert aux deux machines pour simplifier le suivi du lab ; le compte `support` a volontairement un mot de passe faible, c'est le point d'entrée du scénario.

| Machine | Compte | Mot de passe | Droits |
|---|---|---|---|
| incidents-cible, incidents-attaquante | `root` | `TutoIncidents-Lab1!` | superutilisateur |
| incidents-cible, incidents-attaquante | `adminlab` | `TutoIncidents-Lab1!` | `sudo` |
| incidents-cible | `support` | `soleil123` jusqu'à la partie 7, puis `Sup-P0rt-Secur!se` à partir de la partie 8 | utilisateur standard (**mot de passe faible, volontaire**, puis corrigé une fois l'incident traité) |

## Dimensionnement des VM

| Configuration | vCPU | RAM | Disque | Remarque |
|---|---|---|---|---|
| Recommandée | 2 | 2 Go | 10 Go | confort pour compiler/chercher dans les journaux sans ralentir |
| Minimale (testée) | 1 | 1 Go | 10 Go | tient sur un PC de 16 Go avec les deux VM démarrées en même temps et l'hyperviseur ouvert |

Avec la configuration minimale (1 vCPU / 1 Go), un scan nmap et une force brute hydra de 15 mots de passe s'exécutent sans ralentissement perceptible ; seule l'installation initiale des paquets est un peu plus lente.

## Instantanés conseillés

!!! info "Un instantané n'est pas une sauvegarde"
    Un instantané dépend du disque de la VM au moment où il a été pris : il ne protège pas d'une panne de disque et ne remplace pas une sauvegarde externe. Il sert ici à revenir rapidement à un point précis du scénario.

| Machine | Instantané | Permet de reprendre |
|---|---|---|
| incidents-cible, incidents-attaquante | `00-systemes-prets` | avant toute attaque (fin de la partie 2) |
| incidents-cible, incidents-attaquante | `01-attaque-simulee` | juste après l'attaque, avant l'analyse (fin de la partie 3, avant la partie 4) |
| incidents-cible | `02-confinement` | compte verrouillé, attaquant bloqué, persistance encore présente (fin de la partie 6) |
| incidents-cible | `03-preuves-et-eradication` | preuves collectées et vérifiées, persistance supprimée (fin de la partie 7) |
| incidents-cible | `04-restaure-surveille` | compte restauré avec un mot de passe conforme, fail2ban vérifié (fin de la partie 8) |

## Logiciels à télécharger

| Logiciel | Lien officiel | Taille approx. | Compte requis |
|---|---|---|---|
| Image cloud Debian 13 (« genericcloud », amd64) | [cloud.debian.org/images/cloud](https://cloud.debian.org/images/cloud/) | 350 Mo | non |
| VMware Workstation Pro | [broadcom.com](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion) | 700 Mo | oui (compte Broadcom) |
| VirtualBox | [virtualbox.org](https://www.virtualbox.org/) | 120 Mo | non |
| Proxmox VE | [proxmox.com](https://www.proxmox.com/en/downloads) | 1,2 Go (ISO) | non |

## Convention de lecture

- 🖥️ action sur le **PC hôte** (en dehors des VM)
- 1️⃣ action sur **incidents-cible**
- 2️⃣ action sur **incidents-attaquante**
- 🐧 commande à taper dans un terminal Linux
- 🌐 action dans un navigateur web
- 🛟 instantané conseillé à cet endroit du TP

## Ressources

- NIST SP 800-61 révision 3 : [csrc.nist.gov/pubs/sp/800/61/r3/final](https://csrc.nist.gov/pubs/sp/800/61/r3/final)
- ISO/IEC 27035-1:2023 (sommaire et avant-propos) : [webstore.iec.ch/publication/83157](https://webstore.iec.ch/publication/83157)
- ANSSI, *Crise d'origine cyber* (ANSSI-PA-089) : [messervices.cyber.gouv.fr](https://messervices.cyber.gouv.fr/documents-guides/anssi-guide-gestion_crise_cyber.pdf)
- MITRE ATT&CK : [attack.mitre.org](https://attack.mitre.org/)
