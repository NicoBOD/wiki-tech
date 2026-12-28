---
title: "Parcours Veeam Backup & Replication 13.1 et Veeam ONE 13.2 : cours et travaux pratiques"
date: 2026-11-02
author: Nicolas BODAINE
tags:
  - sauvegarde
  - supervision
  - veeam
  - veeam-one
  - cours
  - travaux-pratiques
difficulty: débutant
os: Veeam Backup & Replication 13.1.2 (Veeam Software Appliance), Veeam ONE 13.2, Windows Server 2025, Debian 13
status: publié
---

# Veeam Backup & Replication 13.1 et Veeam ONE 13.2 : cours et travaux pratiques

!!! abstract "Résumé"
    Ce parcours en douze parties apprend à **protéger** puis à **superviser** une petite infrastructure avec **Veeam Data Platform** :

    - **Parties 1 à 7 (Veeam Backup & Replication 13.1, ~15 h)** : principes de la sauvegarde, offre Veeam, déploiement de la *Veeam Software Appliance*, dépôts immuables et Windows ReFS, sauvegarde d'un serveur de fichiers Windows, restauration *bare metal* d'un serveur Linux, puis copie hors site vers Azure Blob Storage.
    - **Parties 8 à 12 (Veeam ONE 13.2, ~7 h 30 — 1 journée complète)** : présentation et architecture de Veeam ONE 13.2, installation tout-en-un (*All-in-One*) sur Windows Server 2025, supervision d'une infrastructure virtualisée (**Hyper-V** en TP et correspondances **VMware vSphere**) et de VBR, suivi des performances, gestion des alarmes, création et planification de rapports standards, puis défi final.

    Cette page rassemble tout ce qu'il faut garder sous la main pendant le parcours : le plan, le schéma du lab, les adresses, les comptes et mots de passe, le dimensionnement des machines virtuelles (y compris le profil léger pour PC de 16 Go) et les instantanés conseillés.

| Propriété | Valeur |
|-----------|--------|
| Public | Débutants en administration système : aucune connaissance de Veeam n'est demandée |
| Durée totale | Environ 22 h 30 (15 h Veeam Backup & Replication + 7 h 30 Veeam ONE) |
| Version décrite | Veeam Backup & Replication **13.1.2.57** et Veeam ONE **13.2.0.8221** |
| Dernière mise à jour | 2026-12-02 |

[:material-file-pdf-box: Télécharger le cours complet en PDF (267 pages · 14,6 Mo)](fichiers/veeam.pdf){ .md-button .md-button--primary download="veeam.pdf" }

*Support complet hors ligne : cours, travaux pratiques, schémas et corrigés regroupés à la fin.*

<!-- NOTE DE RÉDACTION (non affichée) : Ce qui a changé par rapport à la version 1.5 du support (juin 2024)
- Le support décrivait **Veeam Backup & Replication 12** installé sur un **Windows Server**. Le parcours utilise désormais la **Veeam Software Appliance 13.1**, le serveur de sauvegarde Linux durci que Veeam livre prêt à installer. L'installation et le dépôt local ont été réécrits en conséquence.
- Toutes les parties pratiques ont été **rejouées dans un lab réel** en novembre 2026 ; les captures d'écran viennent de ce lab.
- L'adressage reprend celui du TP [cluster pfSense en haute disponibilité](../pfsense-ha/index.md) du wiki : les machines du lab Veeam s'y branchent directement.
- La partie sur **Veeam ONE** (supervision) a été ajoutée en décembre 2026 (parties 8 à 12, Veeam ONE 13.2 sur Windows Server 2025 + hôte Hyper-V imbriqué `srv-hyperv` + raccordement à `vbr`). La partie **Azure** n'a pas été rejouée et le signale clairement.
- Un **test de restauration d'un fichier** a été ajouté à la partie 5 : une sauvegarde jamais restaurée n'est pas une sauvegarde fiable.
-->

---

## Objectifs du parcours

À la fin du parcours, il est possible de :

- expliquer la différence entre sauvegarde, synchronisation, réplication et RAID, et appliquer la règle **3-2-1-1-0** ;
- installer et sécuriser une **Veeam Software Appliance** (MFA, compte *Security Officer*, dépôt immuable) ;
- créer des **dépôts de sauvegarde** sur l'appliance et sur un serveur Windows ;
- protéger la **configuration** du serveur de sauvegarde lui-même ;
- sauvegarder un serveur Windows au niveau des fichiers et **restaurer un fichier supprimé** ;
- sauvegarder un serveur Linux entier et le **restaurer sur un disque vierge** (*bare metal*) ;
- comprendre comment envoyer une copie des sauvegardes **hors site**, dans un stockage objet ;
- installer et configurer **Veeam ONE 13.2** (SQL Server + PostgreSQL) et y raccorder un hôte **Hyper-V** ainsi qu'une appliance **VBR** ;
- superviser une infrastructure virtualisée (**Hyper-V** et **VMware vSphere**), suivre les performances (CPU, RAM, stockage, réseau) et traiter ou créer des **alarmes** ;
- générer, exporter (PDF, Word, Excel) et **planifier** des rapports standards d'audit et de conformité.

## Plan du parcours

| Partie | Type | Durée | Contenu | Machines allumées |
|:---:|---|---|---|---|
| [1. Comprendre la sauvegarde](01-comprendre-la-sauvegarde.md) | Cours | 2 h 30 | Sauvegarde, synchronisation, réplication, RAID, règles 3-2-1 et 3-2-1-1-0, types de sauvegarde, PCA et PRA, RPO et RTO | Aucune |
| [2. Découvrir Veeam Data Platform 13](02-decouvrir-veeam-data-platform.md) | Cours | 1 h 30 | Produits Veeam, nouveautés de la version 13, licences, composants d'une infrastructure Veeam | Aucune |
| [3. Préparer le lab et installer l'appliance](03-preparer-le-lab-installer-appliance.md) | TP | 4 h | Réseau, machines virtuelles, installation de l'appliance, interface web, licence, *Security Officer*, console Windows | Toutes (lab VBR) |
| [4. Ajouter des dépôts de sauvegarde](04-ajouter-des-depots-de-sauvegarde.md) | TP | 1 h 30 | Dépôt immuable de l'appliance, serveur Windows géré, dépôt ReFS | pfSense, `vbr`, `srv-fichiers` |
| [5. Sauvegarder la configuration et le serveur de fichiers](05-sauvegarder-configuration-et-serveur-de-fichiers.md) | TP | 2 h | Sauvegarde de configuration chiffrée, agent Veeam pour Windows, restauration d'un fichier | pfSense, `vbr`, `srv-fichiers` |
| [6. Sauvegarder et restaurer un serveur Linux](06-sauvegarder-restaurer-serveur-linux.md) | TP | 2 h 30 | Agent Veeam pour Linux, panne totale, restauration *bare metal* avec le support de récupération | pfSense, `vbr`, `srv-debian` (+ `srv-fichiers` pour le navigateur) |
| [7. Sauvegarder vers Azure Blob Storage](07-sauvegarder-vers-azure-blob.md) | Cours illustré | 1 h | Dépôt objet dans Azure, job vers le cloud, dépannage `libfuse` | Aucune |
| [8. Découvrir Veeam ONE 13.2](08-decouvrir-veeam-one.md) | Cours | 1 h 15 | Présentation, avantages de la supervision, architecture SQL + PostgreSQL, licences, comparatif VMware vSphere / Hyper-V / VBR | Aucune |
| [9. Installer et configurer Veeam ONE 13.2](09-installer-configurer-veeam-one.md) | TP | 2 h | Prérequis, VM `veeam-one` et `srv-hyperv` (+ 2 mini-VM imbriquées), installation *All-in-One*, mode de collecte virtuelle, connexion Hyper-V et `vbr` (*Security Officer*) | pfSense, `veeam-one`, puis `srv-hyperv` (et `vbr` séparément sur 16 Go) |
| [10. Superviser l'infrastructure, les performances et les alertes](10-superviser-performances-et-alertes.md) | TP | 2 h | Web Client FR et Veeam ONE Client, tableaux de bord Hyper-V, correspondances VMware, tests de charge CPU/RAM, alarmes actives, acquittement et alarme personnalisée | pfSense, `veeam-one`, `srv-hyperv` |
| [11. Créer et planifier des rapports](11-creer-et-planifier-des-rapports.md) | TP | 1 h 15 | Catalogue HTML5, rapports *Active Checkpoints*, *Configuration Assessment* et *Host Configuration*, exports PDF/Word/Excel, planification vers dossier et limite Community | pfSense, `veeam-one`, `srv-hyperv` |
| [12. Défi final : diagnostiquer un incident et livrer un rapport](12-defi-final-veeam-one.md) | Défi | 1 h | Mise en situation autonome : incident multi-symptômes sur Hyper-V, diagnostic, alarme sur mesure, rapports d'audit et planification mensuelle | pfSense, `veeam-one`, `srv-hyperv` |

Les durées sont indicatives : la première installation de l'appliance prend à elle seule environ une heure, dont une bonne partie d'attente.

!!! tip "Suivre l'ordre"
    Chaque TP s'appuie sur le précédent : la partie 5 utilise le dépôt créé en partie 4, la partie 6 la console et l'appliance installées en partie 3, et les parties 9 à 12 ajoutent la supervision Veeam ONE sur le même réseau. Les cours théoriques peuvent se lire avant ou pendant les longues attentes d'installation (parties 3 et 9).

## Schéma du lab

<figure markdown="span">
  ![Topologie du lab : Internet, WAN 192.168.8.0/24, cluster pfSense avec la VIP LAN 192.168.19.21, LAN 192.168.19.0/24 avec le PC hôte en .1, l'appliance vbr en .55, srv-fichiers en .22 et srv-debian en .170](images/schema-topologie-lab-veeam.svg){ loading=lazy }
  <figcaption>Topologie initiale du lab Veeam Backup &amp; Replication (parties 3 à 6). Les parties 9 à 12 ajoutent <code>veeam-one</code> (.56) et <code>srv-hyperv</code> (.57) sur ce même LAN (schéma détaillé en partie 9).</figcaption>
</figure>

Le rôle de chaque composant Veeam dans ce lab est détaillé dans la [partie 2](02-decouvrir-veeam-data-platform.md#48-les-composants-dans-le-lab-des-tp).

## Plan d'adressage

| Machine | Rôle | Adresse IP | Passerelle et DNS | Système |
|---|---|---|---|---|
| `pfsense-19` (+ `pfsense-20`, facultatif) | Pare-feu, routeur NAT et DNS du LAN | VIP LAN `192.168.19.21` | — | pfSense CE |
| `vbr` | Serveur de sauvegarde : Veeam Software Appliance 13.1 | `192.168.19.55/24` | `192.168.19.21` | Rocky Linux 9 durci (fourni par Veeam) |
| `srv-fichiers` | Serveur de fichiers à protéger, dépôt n° 2, console Veeam | `192.168.19.22/24` | `192.168.19.21` | Windows Server 2025 Standard |
| `srv-debian` | Serveur Linux à protéger | `192.168.19.170/24` | `192.168.19.21` | Debian 13 |
| `veeam-one` | Serveur de supervision Veeam ONE 13.2 (parties 9 à 12) | `192.168.19.56/24` | `192.168.19.21` | Windows Server 2025 Standard |
| `srv-hyperv` | Hôte Hyper-V imbriqué supervisé (+ `vm-app` et `vm-web`, parties 9 à 12) | `192.168.19.57/24` | `192.168.19.21` | Windows Server 2025 Standard + Hyper-V |
| PC hôte | Navigateur web (variante) | `192.168.19.1` | — | Celui du PC |

Les derniers octets sont faciles à retenir : `.55` pour VBR, `.56` pour Veeam ONE, `.57` pour l'hôte Hyper-V, `.22` pour le serveur de fichiers et `.170` pour Debian. L'adressage est celui du [parcours pfSense](../pfsense-ha/index.md), sur lequel les machines du lab se branchent directement. Toutes les machines du lab sont branchées sur le **même réseau LAN**, dont le nom dépend de l'hyperviseur :

=== "VMware Workstation"

    Réseau **VMnet19** en mode **Host-only**, sous-réseau `192.168.19.0/24`, créé dans l'éditeur de réseaux virtuels pendant le TP pfSense. Le PC hôte y reçoit l'adresse `192.168.19.1`.

=== "VirtualBox"

    **Réseau privé hôte** (*host-only*) `192.168.19.0/24`, créé pendant le TP pfSense. Le PC hôte y a l'adresse `192.168.19.1`.

=== "Proxmox VE"

    **Pont Linux** (par exemple `vmbr19`) **sans port physique**, créé dans *Datacenter > nœud > System > Network*. Un pfSense (ou un autre routeur) relie ce pont au réseau qui sort sur Internet. Le PC de l'administrateur n'est pas sur ce réseau : le navigateur du lab est celui d'une VM Windows (`srv-fichiers` ou `veeam-one`).

=== "KVM / virt-manager"

    Réseau virtuel libvirt **`PFSENSE-LAN-19`** (pont isolé `192.168.19.0/24`), où le PC hôte porte l'adresse `192.168.19.1` et `pfsense-19` assure le routage NAT et le DNS sur la VIP `192.168.19.21`.

!!! info "Sans le lab pfSense"
    Le cluster pfSense n'est pas indispensable : un seul pfSense suffit, ou n'importe quel routeur qui offre la passerelle et le DNS en `192.168.19.21`. À défaut, brancher les VM du lab sur le **réseau NAT** de l'hyperviseur et garder les mêmes derniers octets dans le sous-réseau de ce NAT, avec la passerelle propre à l'hyperviseur (par exemple `.2` pour le NAT de VMware). Il faut alors remplacer partout `192.168.19.x` par les adresses de ce sous-réseau.

## Comptes et mots de passe

Ce lab est **pédagogique** : les mots de passe sont écrits ici volontairement pour que chacun puisse suivre à l'identique. En production, chaque mot de passe serait unique, long et rangé dans un gestionnaire de mots de passe.

| Où | Compte | Mot de passe | Créé en |
|---|---|---|---|
| Appliance `vbr` : interface web, Host Management, console Windows | `veeamadmin` (nom imposé) | `PoPoPo000@@@Lab` + code MFA | Partie 3 |
| Appliance `vbr` : Host Management | `veeamso` (*Security Officer*) | `PoPoPo111@@@Lab` à l'installation, puis `PoPoPo555@@@Lab` dès la première connexion + code MFA | Partie 3 |
| Phrase secrète de sauvegarde de configuration (*Security Officer*) | — | `PoPoPo666@@@Lab` | Partie 3 |
| `srv-fichiers` (Windows Server 2025) | `Administrateur` | `Popopo222@@@` | Partie 3 |
| `srv-debian` (Debian 13) | `user` (membre du groupe `sudo`) | `Popopo333@@@` | Partie 3 |
| Chiffrement de la sauvegarde de configuration | — | `Popopo444@@@` | Partie 5 |
| `veeam-one` (Windows Server 2025, Web Client, services Veeam ONE) | `VEEAM-ONE\Administrateur` | `Popopo222@@@` | Partie 9 |
| `srv-hyperv` (Windows Server 2025 + Hyper-V) | `SRV-HYPERV\Administrateur` | `Popopo222@@@` | Partie 9 |

!!! question "Pourquoi `PoPoPo000@@@Lab` et pas `Popopo000@@@` sur l'appliance ?"
    L'appliance applique la politique de mots de passe du référentiel de sécurité **DISA STIG** : au moins **15 caractères**, des majuscules, des minuscules, des chiffres et des caractères spéciaux, **jamais plus de 4 caractères de la même catégorie à la suite**, et un contrôle par dictionnaire. `Popopo000@@@` est refusé (« opopo » = 5 minuscules de suite, et 12 caractères seulement). `PoPoPo000@@@Lab` respecte toutes les règles. La [partie 3](03-preparer-le-lab-installer-appliance.md) montre les messages de refus.

Les **codes MFA** sont générés par une application d'authentification installée sur un téléphone (Microsoft Authenticator, Google Authenticator, FreeOTP…). Chaque appliance a sa propre clé secrète : les QR codes des captures sont floutés exprès.

## Dimensionnement des machines virtuelles

| Machine | Confortable (conseillé) | Minimal | Disques |
|---|---|---|---|
| `vbr` | 6 vCPU, 16 Go | 4 vCPU, 8 Go | 2 disques de 240 Go, dynamiques, UEFI |
| `srv-fichiers` | 2 vCPU, 4 Go | 2 vCPU, 4 Go | 60 Go (C:) + 40 Go (E:) + 40 Go (F:, partie 4) |
| `srv-debian` | 2 vCPU, 2 Go | 2 vCPU, 2 Go | 20 Go (+ un disque vierge de 20 Go en partie 6) |
| `veeam-one` | 4 vCPU, 8 Go | 2 vCPU, 6 Go | 80 Go, dynamique, UEFI (SQL Express + PostgreSQL) |
| `srv-hyperv` | 4 vCPU, 4 Go | 2 vCPU, 3 Go | 60 Go, dynamique, UEFI (virtualisation imbriquée + 2 mini-VM 512 Mo) |
| `pfsense-19` | 1 vCPU, 2 Go | 1 vCPU, 1 Go | 20 Go |

- Pour l'appliance, Veeam demande au minimum **8 cœurs et 16 Go de RAM** (plus 500 Mo par job simultané), et accepte **6 vCPU et 16 Go** pour une petite infrastructure de 5 machines protégées au plus : c'est le profil **confortable**, conseillé pour ce parcours. Le profil **minimal** (8 Go, 4 vCPU) est **en dessous du minimum pris en charge par Veeam** : il ne convient pas à la production, mais il suffit pour ce lab : l'appliance démarre, l'interface web reste utilisable et les deux jobs du parcours réussissent (environ 3 minutes chacun).
- Pour **Veeam ONE 13.2**, le minimum officiel est **4 cœurs et 8 Go de RAM** (16 Go recommandés). En profil **minimal** (2 vCPU, **6 Go de RAM** pour `veeam-one` et 2 vCPU, **3 Go de RAM** pour `srv-hyperv` avec ses deux mini-VM Alpine), l'ensemble démarre en moins d'une minute avec `pfsense-19` (1 Go) — soit **10 Go de RAM alloués**, ce qui fonctionne sur un **PC de 16 Go**. Pour raccorder `vbr` en partie 9, éteindre temporairement `srv-hyperv` avant de démarrer `vbr`.
- **Mémoire du PC hôte** : 32 Go permettent de tout allumer en profil confortable. Avec **16 à 24 Go**, prendre le profil minimal et n'allumer que les machines de la partie en cours (colonne « Machines allumées » du [plan](#plan-du-parcours)), en fermant les applications inutiles du PC.
- **Disque du PC hôte** : prévoir environ **150 Go libres**, de préférence sur un **SSD**. Les disques sont dynamiques : les 2 × 240 Go de l'appliance n'occupent au départ qu'une trentaine de gigaoctets ; l'espace occupé grandit ensuite avec les sauvegardes.
- La **virtualisation matérielle** (Intel VT-x ou AMD-V) doit être activée dans le BIOS/UEFI du PC.

## Instantanés conseillés

Un **instantané** (*snapshot*) fige l'état d'une machine virtuelle. En cas d'erreur, on y revient en quelques secondes au lieu de tout recommencer. Prendre les instantanés **VM éteintes** de préférence, sur **toutes les machines du lab** en même temps, aux étapes marquées 🛟 :

| Instantané | Moment | Permet de recommencer |
|---|---|---|
| `01-lab-pret` | Fin de la partie 3 | Les parties 4, 5 et 6 avec un lab propre |
| `02-depots` | Fin de la partie 4 | La partie 5 |
| `03-fichiers-sauvegardes` | Fin de la partie 5 | La partie 6 |
| `04-avant-panne` | Partie 6, juste avant de simuler la panne | La restauration *bare metal* autant de fois que nécessaire |
| `01-windows-pret` / `01-hyperv-pret` | Partie 9, avant installation de Veeam ONE | L'installation de Veeam ONE 13.2 ou l'ajout de `srv-hyperv` |
| `02-veeam-one-installe` | Partie 9, juste après installation de Veeam ONE | La configuration initiale et le raccordement des serveurs |
| `03-sources-connectees` | Fin de la partie 9 | Les parties 10, 11 et 12 |
| `04-lab-complet` | Fin de la partie 11 | Le défi final (partie 12) |

!!! warning "Un instantané n'est pas une sauvegarde"
    L'instantané reste **sur le même disque** que la machine virtuelle : si le disque du PC hôte tombe en panne, les instantanés disparaissent avec lui. C'est exactement la différence entre une copie de confort et une vraie sauvegarde, expliquée dans la [partie 1](01-comprendre-la-sauvegarde.md).

## Logiciels à télécharger

| Logiciel | Où le trouver | Remarque |
|---|---|---|
| Veeam Software Appliance 13.1 (ISO d'environ 16,7 Go, soit 15,6 Gio) | [Téléchargements Veeam](https://www.veeam.com/products/downloads.html) | Compte Veeam gratuit obligatoire ; la clé d'essai de 30 jours se demande au même endroit |
| Veeam ONE 13.2 (ISO d'environ 4,9 Go) | [Téléchargements Veeam (dernière version)](https://www.veeam.com/fr/products/downloads/latest-version.html?tab=current) | Compte Veeam gratuit obligatoire ; fonctionne sans clé en Community Edition (10 instances) |
| Windows Server 2025 (ISO d'évaluation) | [Microsoft Evaluation Center](https://www.microsoft.com/fr-fr/evalcenter/download-windows-server-2025) | Évaluation gratuite de 180 jours, en français |
| Debian 13 (image *netinst*) | [debian.org](https://www.debian.org/distrib/netinst) | Image d'installation par le réseau, environ 800 Mo |
| Alpine Linux Virt (~60 Mo, parties 9 à 12) | [alpinelinux.org](https://alpinelinux.org/downloads/) | Image ISO ultra-légère pour les deux mini-VM imbriquées dans Hyper-V |
| Support de récupération Veeam pour Linux | Lien donné dans la [partie 6](06-sauvegarder-restaurer-serveur-linux.md) | Téléchargement public, sans compte |
| Application d'authentification (MFA) | Magasin d'applications du téléphone | Microsoft Authenticator, Google Authenticator, FreeOTP… |

## Convention de lecture

Dans les TP, chaque action précise la machine sur laquelle elle se fait :

| Repère | Machine |
|---|---|
| 🖥️ | PC hôte (hyperviseur) |
| 📦 | Console de l'appliance `vbr` (écran de la VM) |
| 🌐 | Navigateur web connecté à `vbr` (Veeam Web UI / Host Management) ou au **Veeam ONE Web Client** (`https://veeam-one:1239`) |
| 🪟 | Serveur Windows du lab (`srv-fichiers` en parties 3–6, `veeam-one` ou `srv-hyperv` en parties 9–12, précisé devant chaque action) |
| 🐧 | `srv-debian` (Debian 13) |

Les menus et les boutons sont écrits exactement tels qu'ils s'affichent à l'écran : en **français** dans le **Veeam ONE Web Client** et Windows Server, et en **anglais** (avec traduction si utile) dans la console VBR, Host Management et le Veeam ONE Client. Les encadrés « Pourquoi ? » expliquent ce que fait chaque réglage : comprendre vaut mieux que recopier.

## Ressources

- [Documentation de Veeam Backup & Replication 13](https://helpcenter.veeam.com/docs/vbr/userguide/overview.html) — guide officiel de l'utilisateur.
- [Documentation de Veeam ONE 13.2](https://helpcenter.veeam.com/docs/one/monitor/overview.html) — supervision, alarmes et déploiement.
- [Veeam University](https://www.veeam.com/support/training/veeam-university-free.html) — formations gratuites en ligne.
- [Parcours : cluster de pare-feux pfSense en haute disponibilité](../pfsense-ha/index.md) — le réseau sur lequel s'appuie ce parcours.
