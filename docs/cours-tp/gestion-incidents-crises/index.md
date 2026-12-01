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
    Ce parcours de **trois jours** apprend à **détecter, analyser et traiter un incident de cybersécurité**, puis à **coordonner une crise** quand l'incident dépasse les capacités habituelles d'une organisation. Les deux premiers jours suivent le cycle de réponse à incident (préparation, détection, analyse, confinement, éradication, reprise, préservation des preuves) sur un **scénario d'intrusion dans un laboratoire virtuel**. Le scénario commence avec un compte compromis et une tâche planifiée inconnue. Les parties d'analyse utilisent l'état préparé du lab ou les extraits de journaux fournis. Le troisième jour aborde la **gestion de crise** : cellule de crise, communication, obligations réglementaires (RGPD, NIS2), exercice sur table et rapport post-incident.

    Tout se passe dans deux machines virtuelles **Debian 13** en ligne de commande, créées avec **VMware Workstation**, **VirtualBox**, **Proxmox VE** ou **KVM/virt-manager**. Cette page rassemble ce qu'il faut garder sous la main pendant tout le parcours : le plan, le schéma du lab, les accès, le dimensionnement des machines virtuelles et les instantanés conseillés.

| Propriété | Valeur |
|-----------|--------|
| Public | Personnes ayant des bases de cybersécurité, de gestion de projet et de gestion des risques informatiques |
| Durée totale | 3 jours de 7 h (21 h), questions de révision incluses |
| Version décrite | Debian **13.7** « trixie », NIST SP 800-61 révision 3 (avril 2025), ISO/IEC 27035-1/-2:2023, MITRE ATT&CK v20.1, fail2ban 1.1, nftables 1.1.3 |
| Dernière mise à jour | 2026-12-01 |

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

Les durées sont indicatives. Le lab préparé sert aux manipulations. Les extraits des parties 3 et 4 permettent de mener l'analyse du jour 1 sur dossier. Au jour 2, ils permettent de préparer les décisions et de lire les résultats attendus. Pour intervenir sur l'état compromis, utiliser la copie de travail décrite à la section [Instantanés conseillés](#instantanes-conseilles).

### Jour 1 — Comprendre et détecter

| # | Partie | Type | Durée | Contenu | Machines allumées |
|---|--------|------|-------|---------|--------------------|
| 1 | [Comprendre incident, crise et cadres de référence](01-comprendre-incident-crise-cadres.md) | cours | 1 h 30 | Seuils, NIST, ISO et partage d'information | aucune |
| 2 | [Se préparer : équipe, rôles, procédures, montage du lab](02-se-preparer-equipe-lab.md) | mixte | 1 h 30 | Rôles, réseau, services et règles d'audit | incidents-cible, incidents-attaquante |
| 3 | [Détecter : journaux, indicateurs, MITRE ATT&CK](03-detecter-journaux-indicateurs.md) | TP | 1 h 45 | Journaux et techniques ATT&CK | incidents-cible, ou extraits |
| 4 | [Analyser et qualifier un incident](04-analyser-qualifier-incident.md) | TP | 1 h 30 | Qualification et chronologie | incidents-cible, ou extraits |
| 5 | [Défi du jour 1](05-defi-jour-1.md) | mise en situation | 45 min | Fiche d’incident | incidents-cible, ou extraits |

### Jour 2 — Traiter l'incident

| # | Partie | Type | Durée | Contenu | Machines allumées |
|---|--------|------|-------|---------|--------------------|
| 6 | [Contenir et éradiquer](06-contenir-et-eradiquer.md) | mixte | 2 h | Mot de passe et filtrage réseau | incidents-cible, incidents-attaquante |
| 7 | [Préserver les preuves (chaîne de conservation, collecte)](07-preserver-les-preuves.md) | TP | 2 h | Collecte, transfert et retrait de la tâche | incidents-cible |
| 8 | [Restaurer et surveiller](08-restaurer-et-surveiller.md) | TP | 1 h 30 | Remise en service et surveillance SSH | incidents-cible |
| 9 | [Défi du jour 2](09-defi-jour-2.md) | mise en situation | 1 h 30 | Cycle de traitement complet | incidents-cible, incidents-attaquante |

### Jour 3 — Gérer la crise

| # | Partie | Type | Durée | Contenu | Machines allumées |
|---|--------|------|-------|---------|--------------------|
| 10 | [Gérer une crise : cellule de crise, communication, obligations réglementaires](10-gerer-une-crise.md) | cours | 2 h | Rôles, communication et notifications | aucune |
| 11 | [Exercice de crise sur table](11-exercice-de-crise-sur-table.md) | exercice | 2 h | Décisions sur événements simulés | aucune |
| 12 | [Retour d'expérience et rapport post-incident](12-retour-experience-rapport.md) | exercice | 1 h 30 | Rapport et suivi des actions | aucune |
| 13 | [Défi final](13-defi-final.md) | mise en situation | 1 h 30 | Investigation et décisions sur dossier | aucune |

Le jour 3 se joue sur table ou par écrit. Le défi final comporte une analyse technique sur dossier.

## Schéma du lab

![Schéma du lab : deux VM Debian reliées par un réseau NAT 192.168.8.0/24](images/schema-lab.svg){ loading=lazy }
/// caption
La VM incidents-cible héberge l'intranet et les journaux à analyser. La seconde VM représente la source réseau du scénario.
///

## Plan d'adressage

Brancher les machines sur un même **réseau virtuel privé**. Le **NAT** permet aux VM de joindre Internet pour installer les paquets en passant par l'hôte. La **passerelle** est l'adresse utilisée par les VM pour atteindre les autres réseaux. Dans `192.168.8.100/24`, le suffixe `/24` correspond au masque `255.255.255.0`.

!!! note "Choisir un réseau qui ne chevauche pas un réseau existant"
    Les adresses du tableau correspondent au réseau utilisé dans ce parcours. Si l'hyperviseur utilise un autre sous-réseau ou si `192.168.8.0/24` est déjà utilisé par le réseau du PC, choisir un sous-réseau privé libre. Choisir les adresses fixes hors de la plage DHCP ou les réserver. Reporter les adresses choisies dans les vérifications, les redirections, les commandes de transfert et la règle de confinement. Les extraits historiques gardent leurs propres adresses.

=== "KVM / virt-manager (ce lab)"

    | Machine | IP | Passerelle |
    |---|---|---|
    | incidents-cible | 192.168.8.100/24 | 192.168.8.1 |
    | incidents-attaquante | 192.168.8.200/24 | 192.168.8.1 |

    Sur le poste du lab, le réseau libvirt `default` utilise `192.168.8.0/24`. Le [réseau d'exemple de libvirt](https://www.libvirt.org/formatnetwork.html#nat-based-network) utilise `192.168.122.0/24`. Vérifier l'adresse du réseau disponible avec `virsh -c qemu:///system net-dumpxml default` avant de configurer les VM.

=== "VMware Workstation"

    | Machine | IP | Passerelle |
    |---|---|---|
    | incidents-cible | 192.168.8.100/24 | 192.168.8.2 |
    | incidents-attaquante | 192.168.8.200/24 | 192.168.8.2 |

    Dans **Edit > Virtual Network Editor**, relever le sous-réseau de **VMnet8 (NAT)** et la passerelle indiquée dans **NAT Settings**. Si les valeurs diffèrent de l'exemple ci-dessus, utiliser celles de l'éditeur et choisir des adresses libres hors de la plage DHCP. Pour joindre les VM depuis le PC, vérifier que l'adaptateur virtuel hôte est connecté à ce réseau. Voir la [documentation VMware Workstation](https://knowledge.broadcom.com/external/article/339371/using-the-virtual-network-editor-in-vmwa.html).

=== "VirtualBox"

    | Machine | IP | Passerelle |
    |---|---|---|
    | incidents-cible | 192.168.8.100/24 | 192.168.8.1 |
    | incidents-attaquante | 192.168.8.200/24 | 192.168.8.1 |

    Créer un **réseau NAT** commun dans **Fichier > Outils > Gestionnaire de réseau** et y raccorder les deux VM. Pour atteindre la cible depuis l'hôte, ajouter dans les paramètres du réseau NAT deux redirections TCP limitées à l'adresse hôte `127.0.0.1` :

    | Usage | Port hôte | Adresse VM | Port VM |
    |---|---|---|---|
    | SSH et SCP | 2222 | 192.168.8.100 | 22 |
    | Intranet | 8080 | 192.168.8.100 | 80 |

    Depuis les VM, utiliser l'adresse privée de la cible. Depuis le PC hôte, utiliser `127.0.0.1` avec le port correspondant. Voir la [documentation réseau VirtualBox](https://docs.oracle.com/en/virtualization/virtualbox/7.2/user/networkingdetails.html#network_nat_service).

=== "Proxmox VE"

    | Machine | IP | Passerelle |
    |---|---|---|
    | incidents-cible | 192.168.8.100/24 | 192.168.8.1 |
    | incidents-attaquante | 192.168.8.200/24 | 192.168.8.1 |

    Raccorder les deux VM à un réseau privé avec sortie NAT. Le [guide réseau Proxmox VE](https://pve.proxmox.com/pve-docs/pve-admin-guide.html#sysadmin_network_masquerading) décrit la configuration du pont Linux et du masquerading. Pour ouvrir l'intranet et transférer les preuves depuis ce réseau, utiliser un poste d'administration qui peut joindre l'adresse privée de la cible, par exemple le nœud Proxmox lui-même pour SCP.

## Comptes et mots de passe

!!! warning "Lab pédagogique"
    Ces mots de passe sont réservés au lab. En production, utiliser des mots de passe uniques pour chaque compte. Le compte `support` représente le compte compromis dans le scénario. L'accès d'administration se fait avec `adminlab` et `sudo`.

| Machine | Compte | Mot de passe | Droits |
|---|---|---|---|
| Lab préparé | `root` | `TutoIncidents-Lab1!` | console locale. Avec l'installation manuelle de la partie 2, utiliser `sudo -i` depuis `adminlab` |
| incidents-cible, incidents-attaquante | `adminlab` | `TutoIncidents-Lab1!` | `sudo` |
| incidents-cible | `support` | `soleil123` jusqu'à la partie 7, puis `Sup-P0rt-Secur!se` à partir de la partie 8 | utilisateur standard (**mot de passe faible, volontaire**, puis corrigé une fois l'incident traité) |

## Dimensionnement des VM

| Configuration | vCPU | RAM | Disque | Remarque |
|---|---|---|---|---|
| Recommandée | 2 | 2 Go | 10 Go | marge pour l'installation et les services du lab |
| Minimale (testée) | 1 | 1 Go | 10 Go | 1 Go de RAM par VM |

## Instantanés conseillés

!!! info "Un instantané n'est pas une sauvegarde"
    Un **instantané** conserve un point de reprise lié aux disques de la VM. Pour récupérer d'une perte des disques, il faut une sauvegarde indépendante. Prendre les instantanés depuis le PC hôte. Sur les hyperviseurs à interface graphique, utiliser la commande d'instantané de la VM concernée et reprendre les mêmes noms.

!!! warning "Reprendre le lab KVM préparé"
    L'instantané `00-systemes-prets` est interne et les suivants sont des instantanés disque externes. Utiliser une copie de travail préparée dans l'état voulu. Éviter la restauration directe de `00` depuis la chaîne externe : la cohérence des fichiers de la chaîne dépend de la procédure de reprise. Un instantané disque seul conserve les données du disque, sans le contenu de la mémoire vive.

| Machine | Instantané | Permet de reprendre |
|---|---|---|
| incidents-cible, incidents-attaquante | `00-systemes-prets` | avant toute attaque (fin de la partie 2) |
| incidents-cible, incidents-attaquante | `01-attaque-simulee` | scénario déjà en place, avant l'analyse et le confinement (parties 3 à 6) |
| incidents-cible | `02-confinement` | compte verrouillé, trafic bloqué en entrée et en sortie, tâche cron encore présente (fin de la partie 6) |
| incidents-cible | `03-preuves-et-eradication` | preuves collectées et vérifiées, persistance supprimée (fin de la partie 7) |
| incidents-cible | `04-restaure-surveille` | compte restauré avec un mot de passe conforme, fail2ban vérifié (fin de la partie 8) |

!!! note "Démarrer la copie de travail KVM"
    Dans le dossier local du lab préparé, le disque privé `reprise/01-attaque-simulee-cible.qcow2` contient l'état de départ. Conserver ce fichier comme référence. En faire une copie distincte et, dans virt-manager, créer une VM avec **Importer une image disque existante**. Choisir la copie du disque, Debian 13, 2 Go de RAM et 2 vCPU. Attacher la VM au réseau NAT du lab. Laisser la cible d'origine éteinte pendant l'utilisation de cette copie : elles ont la même adresse. Ouvrir la console de la VM de travail avec `adminlab`, puis vérifier les traces de la [partie 3](03-detecter-journaux-indicateurs.md).

    Dans un terminal Bash sur l'hôte, renseigner le **nom libvirt de la copie**. Il peut différer du nom affiché dans la console Debian. Remplacer le nom d'exemple par celui indiqué dans virt-manager.

    ```bash
    vm_cible='incidents-cible-travail'
    virsh -c qemu:///system domblklist "$vm_cible"
    ```

    Lire la colonne `Source` pour `vda`. Elle doit désigner le disque de la copie ou le fichier d'instantané externe devenu actif pour cette copie. Utiliser ce terminal hôte pour les instantanés des parties 6 à 8. Si un autre terminal est ouvert, y redéfinir `vm_cible` et vérifier son disque.

## Logiciels à télécharger

| Logiciel | Lien officiel | Taille approx. | Compte requis |
|---|---|---|---|
| Debian 13, image d'installation réseau (`netinst`, amd64) | [Téléchargements Debian](https://www.debian.org/distrib/netinst) | selon la version | non |
| VMware Workstation Pro | [broadcom.com](https://www.vmware.com/products/desktop-hypervisor/workstation-and-fusion) | 700 Mo | oui (compte Broadcom) |
| VirtualBox | [virtualbox.org](https://www.virtualbox.org/) | 120 Mo | non |
| KVM / virt-manager | [virt-manager.org](https://virt-manager.org/) | selon la distribution | non |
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
