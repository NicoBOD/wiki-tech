---
title: "Parcours Audit, durcissement Active Directory et bastion Apache Guacamole : cours et travaux pratiques"
date: 2026-12-17
author: Nicolas BODAINE
tags:
  - active-directory
  - cybersecurite
  - llmnr
  - pingcastle
  - tiering
  - guacamole
  - wireguard
  - pfsense
  - cours
  - travaux-pratiques
difficulty: intermédiaire
os: Windows Server 2025, Windows 11, Debian 13, pfSense CE 2.9.2, Kali Linux 2025.3, Apache Guacamole 1.6.0
status: publié
---

# Audit, durcissement Active Directory et bastion Apache Guacamole : cours et travaux pratiques

!!! abstract "Résumé"
    Ce parcours de **trois jours** (dix parties et une annexe) fait vivre de bout en bout la réponse technique à un incident de sécurité sur le domaine Active Directory de l'**École BODAINE** (`ad.bodaine.fr`) :

    - **Jour 1 — Comprendre, monter le lab, reproduire l'attaque et auditer (~7 h)** : scénario d'incident, déploiement d'un réseau segmenté (pfSense, Windows Server 2025, Debian 13, Windows 11, Kali Linux), démonstration complète de l'attaque **LLMNR / NetNTLMv2** (Responder, Hashcat, NetExec, Evil-WinRM) et premier audit **PingCastle**.
    - **Jour 2 — Durcir Active Directory, cloisonner les privilèges et sécuriser SSH (~6 h 30)** : neutralisation de LLMNR/NBT-NS/mDNS, blocage de NTLMv1, obligation de SMB Signing, arrêt du Spouleur d'impression sur le DC, `ms-DS-MachineAccountQuota = 0`, politique de mots de passe alignée ANSSI + FGPP, Corbeille AD, **Windows LAPS**, journalisation avancée, contre-audit PingCastle, **modèle de Tiering (Tier 0 / 1 / 2)** et durcissement SSH du serveur métier Linux.
    - **Jour 3 — Bastion Apache Guacamole en DMZ, VPN WireGuard et défi final (~7 h)** : déploiement de **Guacamole 1.6.0** avec Docker Compose et **Nginx HTTPS**, enregistrement vidéo et texte des sessions, liaison **LDAP/LDAPS Active Directory** avec compte de service lecture seule, **MFA TOTP**, tunnel **VPN WireGuard** sur pfSense avec filtrage strict, puis défi final autonome.

    Cette page rassemble tout ce qu'il faut garder ouvert pendant les TP : le plan, le schéma d'architecture, le plan d'adressage (pour quatre hyperviseurs), les comptes et mots de passe du lab, le dimensionnement des machines virtuelles (profil confortable 32 Go et profil minimal 16 Go) et les instantanés conseillés.

| Propriété | Valeur |
|-----------|--------|
| Public | Administrateurs et techniciens systèmes et réseaux disposant de bases Linux, Windows Server, Active Directory et TCP/IP |
| Durée totale | 3 jours (~20 h 30), questions de révision et défi final inclus |
| Version décrite | Windows Server **2025 Standard**, Windows **11 Professionnel**, Debian **13.7**, pfSense CE **2.9.2**, Kali Linux **2025.3**, PingCastle **4.1.3**, Apache Guacamole **1.6.0**, NetExec **1.5.1** |
| Dernière mise à jour | 2026-12-17 |

[:material-file-pdf-box: Télécharger le cours complet en PDF (93 pages · 2,5 Mo)](fichiers/securite-ad-bastion-guacamole.pdf){ .md-button .md-button--primary download="securite-ad-bastion-guacamole.pdf" }

*Support complet hors ligne : cours, travaux pratiques, schémas et corrigés regroupés à la fin.*

<!-- NOTE DE RÉDACTION (non affichée) : Parcours entièrement refondu et modernisé à partir d'un projet d'audit AD + bastion Guacamole (scénario original remplacé par École BODAINE / ad.bodaine.fr). Corrections majeures apportées : Docker Compose Guacamole 1.6.0 sur Debian 13 + Nginx HTTPS au lieu de Tomcat 9 / FrankenDebian en HTTP clair ; filtrage pfSense strict VPN WireGuard → DMZ:443 (blocage VPN→LAN) ; remplacement de CrackMapExec par NetExec ; suppression de la rotation forcée de mot de passe à 90 jours (alignement ANSSI / NIST SP 800-63B) ; compte de service LDAP dédié en lecture seule (svc-guacamole) ; comptes Tiering dédiés et Protected Users. Toutes les parties pratiques (2 à 9) et toutes les captures ont été rejouées dans un lab KVM complet sur ad.bodaine.fr en décembre 2026. Les onglets VMware Workstation, VirtualBox et Proxmox VE sont rédigés d'après les documentations officielles (non exécutés sur ces trois hyperviseurs). -->

---

## Objectifs du parcours

À la fin du parcours, il est possible de :

- **expliquer et reproduire** une attaque réseau par empoisonnement **LLMNR / NBT-NS** avec capture NetNTLMv2, cassage hors ligne (**Hashcat**), validation (**NetExec**) et prise de contrôle (**Evil-WinRM**) ;
- **auditer** un domaine Active Directory avec **PingCastle**, interpréter ses quatre indicateurs et prioriser les actions correctives ;
- **durcir** un domaine Active Directory par GPO et PowerShell : désactivation de LLMNR/NBT-NS/mDNS, refus de LM/NTLMv1, SMB Signing obligatoire, arrêt du Spouleur sur le DC, `ms-DS-MachineAccountQuota = 0`, politiques de mots de passe et FGPP, Corbeille AD, **Windows LAPS** et audit avancé ;
- **mettre en œuvre le modèle de Tiering (Tier 0 / 1 / 2)** et **durcir un serveur Linux** (SSH par clé, `PermitRootLogin no`, pare-feu UFW) ;
- **déployer un bastion Apache Guacamole 1.6.0** conteneurisé en DMZ derrière **Nginx HTTPS**, relié à **Active Directory (LDAP/LDAPS)** avec **MFA TOTP** et **enregistrement vidéo/typescript** des sessions ;
- **sécuriser l'accès d'un prestataire externe** par un **tunnel VPN WireGuard** sur pfSense interdisant tout accès direct au réseau interne.

---

## Plan du parcours

### Jour 1 — Comprendre, monter le lab, attaquer et auditer

| # | Partie | Type | Durée | Contenu principal | Machines allumées (profil 16 Go) |
|:-:|--------|------|------:|-------------------|----------------------------------|
| 1 | [Comprendre la sécurité AD et le scénario](01-comprendre-securite-ad-et-scenario.md) | Cours | 1 h 30 | Incident École BODAINE, résolution de noms, LLMNR/NetNTLMv2, piliers du durcissement | Aucune |
| 2 | [Monter le lab et l'infrastructure initiale](02-monter-le-lab-infrastructure-initiale.md) | TP | 2 h 30 | Réseaux LAN/DMZ, pfSense, `SRV-DC-01` (AD DS, DNS, DHCP, OU/groupes/utilisateurs), `SRV-METIER-01`, `PC01` et `KALI-01` | `FW-BODAINE`, `SRV-DC-01`, `SRV-METIER-01`, `PC01` |
| 3 | [Reproduire l'attaque LLMNR / NetNTLMv2](03-reproduire-attaque-llmnr-ntlmv2.md) | TP | 1 h 30 | Responder, déclenchement UNC sur `PC01`, capture NetNTLMv2, Hashcat (`-m 5600`), NetExec (`nxc`), Evil-WinRM sur le DC | `FW-BODAINE`, `SRV-DC-01`, `PC01`, `KALI-01` |
| 4 | [Auditer Active Directory avec PingCastle](04-auditer-active-directory-pingcastle.md) | TP | 1 h 30 | Exécution de PingCastle, lecture du score global et des 4 axes, analyse des failles et plan de remédiation | `FW-BODAINE`, `SRV-DC-01` |

### Jour 2 — Durcir Active Directory, le Tiering Model et SSH

| # | Partie | Type | Durée | Contenu principal | Machines allumées (profil 16 Go) |
|:-:|--------|------|------:|-------------------|----------------------------------|
| 5 | [Durcir le réseau et l'authentification AD](05-durcir-reseau-authentification-ad.md) | TP | 2 h | Désactivation LLMNR/NBT-NS/mDNS, refus NTLMv1/LM, SMB Signing, arrêt Spouleur sur le DC, contre-test Responder | `FW-BODAINE`, `SRV-DC-01`, `PC01`, `KALI-01` |
| 6 | [Durcir les comptes, LAPS et la journalisation](06-durcir-comptes-laps-et-journalisation.md) | TP | 2 h | `MachineAccountQuota = 0`, politique mots de passe + FGPP, Corbeille AD, Windows LAPS, audit avancé et contre-audit PingCastle | `FW-BODAINE`, `SRV-DC-01`, `PC01` |
| 7 | [Implémenter le Tiering Model et durcir SSH](07-implementer-tiering-model-et-durcir-ssh.md) | TP | 2 h 30 | OU et comptes Tier 0/1/2, `Protected Users`, flag non délégable, GPO de refus de session, durcissement SSH + UFW de `SRV-METIER-01` | `FW-BODAINE`, `SRV-DC-01`, `PC01`, `SRV-METIER-01` |

### Jour 3 — Bastion Apache Guacamole, VPN WireGuard et défi final

| # | Partie | Type | Durée | Contenu principal | Machines allumées (profil 16 Go) |
|:-:|--------|------|------:|-------------------|----------------------------------|
| 8 | [Déployer le bastion Guacamole (Docker + HTTPS)](08-deployer-bastion-guacamole-docker-https.md) | TP | 2 h 30 | VM `SRV-BASTION-01` en DMZ, Docker Compose (Guacamole 1.6.0, `guacd`, MariaDB), Nginx HTTPS, connexions RDP/SSH, enregistrements et purge | `FW-BODAINE`, `SRV-DC-01`, `SRV-METIER-01`, `SRV-BASTION-01` |
| 9 | [Connecter AD, MFA TOTP et VPN WireGuard](09-connecter-guacamole-ad-totp-et-vpn-wireguard.md) | TP | 2 h 30 | Authentification LDAP/LDAPS (`svc-guacamole`), mappage `GG_Prestataires`, MFA TOTP, tunnel WireGuard, règles pfSense strictes et test externe | `FW-BODAINE`, `SRV-DC-01`, `SRV-METIER-01`, `SRV-BASTION-01`, poste externe |
| 10 | [Défi final : audit, remédiation et contrôle du bastion](10-defi-final.md) | Défi | 2 h | Mise en situation autonome de synthèse couvrant AD, PingCastle, SSH et bastion Guacamole/WireGuard, avec corrigé replié | Selon l'étape |
| — | [Annexes : flux, aide-mémoire, dépannage et glossaire](annexes.md) | Référence | — | Matrice complète des flux pare-feu, commandes PowerShell/Linux/Docker, dépannage courant, glossaire | — |

---

## Schéma du lab

![Topologie réseau du laboratoire École BODAINE](images/schema-architecture-lab.svg){ loading=lazy }
/// caption
Architecture complète du lab : pare-feu pfSense (FW-BODAINE) reliant le WAN (192.168.8.0/24), la DMZ isolée (172.16.20.0/24, bastion Apache Guacamole) et le LAN interne (192.168.20.0/24, domaine ad.bodaine.fr).
///

---

## Plan d'adressage

| Machine | Nom d'hôte | Rôle | Réseau | Adresse IP | Passerelle / DNS | Système |
|---|---|---|---|---|---|---|
| Pare-feu | `FW-BODAINE` | Routage, NAT, pare-feu, VPN WireGuard | WAN / LAN / DMZ / WG | WAN `192.168.8.250/24` · LAN `192.168.20.254/24` · DMZ `172.16.20.254/24` · WG `10.10.20.1/24` | Passerelle WAN de l'hyperviseur | pfSense CE 2.9.2 |
| Contrôleur de domaine | `SRV-DC-01` | AD DS (`ad.bodaine.fr`), DNS, DHCP, LAPS | LAN | `192.168.20.10/24` | `192.168.20.254` / `127.0.0.1` | Windows Server 2025 Standard |
| Serveur métier | `SRV-METIER-01` | Données Scolarité/RH, SSH | LAN | `192.168.20.20/24` | `192.168.20.254` / `192.168.20.10` | Debian 13.7 |
| Poste utilisateur | `PC01` | Poste membre du domaine | LAN | DHCP (`192.168.20.100–199`) | `192.168.20.254` / `192.168.20.10` | Windows 11 Professionnel |
| Poste offensif | `KALI-01` | Audit LLMNR/NetNTLMv2 puis simulation client VPN | LAN (P3–P5), WAN (P9) | `192.168.20.50/24` (LAN) · `10.10.20.2/32` (VPN) | `192.168.20.254` / `192.168.20.10` | Kali Linux 2025.3 |
| Bastion | `SRV-BASTION-01` | Apache Guacamole 1.6.0 (Docker) + Nginx HTTPS | DMZ | `172.16.20.10/24` | `172.16.20.254` / `172.16.20.254` (relais DNS pfSense) | Debian 13.7 |

!!! warning "Désactiver le DHCP de l'hyperviseur sur le LAN et la DMZ"
    Sur le réseau **LAN** (`192.168.20.0/24`), seul **`SRV-DC-01`** doit distribuer des adresses DHCP. Si l'hyperviseur garde un serveur DHCP actif sur ce réseau virtuel, les postes risquent de recevoir une mauvaise passerelle ou un mauvais serveur DNS et ne pourront pas joindre le domaine `ad.bodaine.fr`.

    **Attention sous VMware Workstation** : par convention, le serveur DHCP intégré de VMware (activé par défaut) s'attribue automatiquement la **dernière adresse IP du sous-réseau (`.254`)**. S'il reste actif sur le LAN ou la DMZ, il provoquera un **conflit d'adresse IP** avec les interfaces de `FW-BODAINE` (`192.168.20.254` et `172.16.20.254`). Voir la [documentation officielle Broadcom / VMware Workstation sur les conventions DHCP et NAT](https://techdocs.broadcom.com/fr/fr/vmware-cis/desktop-hypervisors/workstation-pro/25H2/using-vmware-workstation-pro/configuring-network-connections/assigning-ip-addresses-in-host-only-networks-and-nat-configurations/dhcp-conventions-for-assigning-ip-addresses-in-host-only-and-nat-networks.html).

=== "VMware Workstation"

    Créer deux réseaux dédiés dans **Edit > Virtual Network Editor** (en tant qu'administrateur) :

    - **WAN** : **VMnet8 (NAT)** existant. Sous VMware Workstation, l'interface virtuelle de la machine hôte reçoit **`.1`** et la **passerelle NAT est en `.2`** (par exemple `192.168.8.2`, contrairement à `.1` sous VirtualBox et QEMU/KVM) ; adapter l'IP WAN et la passerelle de `FW-BODAINE` si le sous-réseau diffère de `192.168.8.0/24`.
    - **LAN** : **VMnet12**, type **Host-only**, sous-réseau `192.168.20.0/24`, **décocher impérativement** *Use local DHCP service* (évite à la fois un DHCP concurrent de `SRV-DC-01` et le conflit d'IP `.254` avec `FW-BODAINE`).
    - **DMZ** : **VMnet13**, type **Host-only** (ou *LAN Segment*), sous-réseau `172.16.20.0/24`, **décocher impérativement** *Use local DHCP service* (évite le conflit d'IP `.254` avec `FW-BODAINE`).

=== "VirtualBox"

    Dans **Fichier > Outils > Gestionnaire de réseau** :

    - **WAN** : créer un **Réseau NAT** (`NAT-WAN`, `192.168.8.0/24`, passerelle `192.168.8.1`).
    - **LAN** : utiliser un **Réseau interne** nommé `SECUAD-LAN` (aucun DHCP VirtualBox, isolation totale).
    - **DMZ** : utiliser un **Réseau interne** nommé `SECUAD-DMZ` (ou un réseau privé hôte sans DHCP pour accéder au bastion depuis l'hôte en phase de configuration).

=== "Proxmox VE"

    Dans **Datacenter > nœud > System > Network**, créer deux ponts Linux (**Linux Bridge**) **sans port physique** (*Bridge ports* vide) :

    - **WAN** : pont connecté à votre réseau de sortie Internet (ex. `vmbr0` ou pont NAT dédié).
    - **LAN** : `vmbr20` (sans adresse IP sur l'hôte Proxmox).
    - **DMZ** : `vmbr21` (sans adresse IP sur l'hôte Proxmox).

    Penser à cliquer sur **Apply Configuration** après création des ponts.

=== "KVM / virt-manager"

    Créer deux réseaux virtuels isolés dans **Édition > Détails de la connexion > Réseaux virtuels** (ou via `virsh net-define`) :

    - **WAN** : réseau `default` (`192.168.8.0/24`, NAT via `192.168.8.1`).
    - **LAN** : `SECUAD-LAN` (pont isolé pur niveau 2, sans serveur DHCP libvirt).
    - **DMZ** : `SECUAD-DMZ` (pont isolé `172.16.20.0/24`, sans DHCP).

    Sur `FW-BODAINE` (pfSense), choisir le modèle de carte réseau **`e1000`** plutôt que `virtio` pour éviter les problèmes de somme de contrôle UDP/DHCP sous FreeBSD en KVM.

---

## Comptes et mots de passe

!!! warning "Lab pédagogique uniquement"
    Ces identifiants sont publiés volontairement pour faciliter le suivi des TP dans un laboratoire isolé. En production, chaque compte et chaque service doit disposer d'un mot de passe unique, long et conservé dans un gestionnaire de secrets.

| Machine / Périmètre | Compte | Mot de passe | Usage / Remarque |
|---|---|---|---|
| `FW-BODAINE` (pfSense) | `admin` | `TutoSecuAD-Lab!` | Remplace le mot de passe par défaut `pfsense` dès la partie 2 |
| `SRV-METIER-01`, `SRV-BASTION-01`, `KALI-01` | `adminlab` | `TutoSecuAD-Lab!` | Compte d'administration Linux (`sudo`) |
| `SRV-METIER-01` (initial, parties 2 à 6) | `root` | `soleil123` | **Volontairement faible et exposé en SSH** avant le durcissement de la partie 7 |
| `SRV-DC-01` (`ad.bodaine.fr`) | `BODAINE\Administrateur` | `P@ssword1` (parties 2 à 5), puis `TutoSecuAD-Admin!` (partie 6+) | **Volontairement présent dans `rockyou.txt`** pour la démo LLMNR (partie 3), puis durci (17 car., conforme PSO) |
| `SRV-DC-01` (DSRM) | Administrateur DSRM | `TutoSecuAD-Lab!` | Mot de passe du mode restauration des services d'annuaire |
| Comptes utilisateurs AD initiaux (`nicolas.bodaine`, `sophie.laurent`, `lucas.martin`…) | `<prenom>.<nom>` | `Soleil123!` (initial), puis `TutoUsers-Lab!` (partie 6+) | Comptes standards des équipes IT, RH, R&D et Temporaires |
| Tiering Model (partie 7) | `adm-t0-nicolas` | `TutoTier0-Admin!` | Administration **Tier 0** (contrôleur de domaine, membre `Protected Users`) |
| Tiering Model (partie 7) | `adm-t1-nicolas` | `TutoTier1-Admin!` | Administration **Tier 1** (serveurs métiers) |
| Tiering Model (partie 7) | `adm-t2-claire` | `TutoTier2-Admin!` | Administration **Tier 2** (postes utilisateurs) |
| `PC01` (local) | `adminlab` | `TutoSecuAD-Lab!` | Compte administrateur local avant prise en charge par Windows LAPS |
| Guacamole + AD (parties 8 et 9) | `guacadmin` | `TutoGuacAdm-Lab!` | Admin local Guacamole (remplace `guacadmin` dès la 1re connexion) |
| MariaDB Guacamole (partie 8) | `root` / `guacamole_user` | `TutoDbRoot-Lab!` / `TutoDbGuac-Lab!` | Base `guacamole_db` isolée sur le réseau interne Docker |
| Liaison LDAP AD (partie 9) | `svc-guacamole` | `TutoSvcGuac-Lab!` | Compte de service lecture seule (aucun privilège admin) |
| Prestataire externe (parties 8 et 9) | `prestataire.backup` | `TutoPresta-Lab!` | Compte AD membre de `GG_Prestataires` + MFA TOTP |

---

## Dimensionnement des machines virtuelles

| Machine | Confortable (PC 32 Go) | Minimal testé (PC 16 Go) | Disque (dynamique) | Firmware |
|---|---|---|---|---|
| `FW-BODAINE` (pfSense CE) | 2 vCPU, 2 Go | 1 vCPU, 1 Go | 20 Go | BIOS |
| `SRV-DC-01` (Windows Server 2025) | 2 vCPU, 4 Go | 2 vCPU, 3 Go | 60 Go | UEFI |
| `SRV-METIER-01` (Debian 13) | 2 vCPU, 2 Go | 1 vCPU, 1 Go | 20 Go | BIOS / UEFI |
| `PC01` (Windows 11 Pro) | 2 vCPU, 4 Go | 2 vCPU, 3 Go | 50 Go | UEFI + TPM 2.0 |
| `KALI-01` (Kali Linux 2025.3) | 2 vCPU, 4 Go | 2 vCPU, 2 Go | 25 Go | BIOS / UEFI |
| `SRV-BASTION-01` (Debian 13 + Docker) | 2 vCPU, 4 Go | 2 vCPU, 2 Go | 30 Go | BIOS / UEFI |

- **PC de 32 Go de RAM** : toutes les machines du jour en cours tournent aisément en profil confortable.
- **PC de 16 Go de RAM** : appliquer le profil minimal et **n'allumer que les machines listées** dans la colonne « Machines allumées » du [plan du parcours](#plan-du-parcours). À aucun moment plus de **9 à 10 Go de RAM** ne sont alloués simultanément (par exemple en partie 3 : `1 + 3 + 3 + 2 = 9 Go` ; en partie 9 : `1 + 3 + 1 + 2 + 2 = 9 Go`).
- **Espace disque libre** : prévoir environ **90 Go libres sur un SSD** (disques dynamiques + instantanés).

---

## Instantanés conseillés

Un **instantané** (*snapshot*) fige l'état d'une VM à un instant donné. Prendre les instantanés aux étapes marquées 🛟 (de préférence VM éteintes sur les machines Windows UEFI) permet de revenir en arrière en quelques secondes en cas de mauvaise manipulation de GPO ou de règle pare-feu.

| Instantané | Fin de partie | Permet de recommencer |
|---|---|---|
| `01-lab-initial` | Partie 2 | L'attaque LLMNR (partie 3) et l'audit initial (partie 4) sur un AD neuf et vulnérable |
| `02-reseau-durci` | Partie 5 | Le durcissement des comptes et LAPS (partie 6) |
| `03-ad-durci` | Partie 6 | La mise en place du Tiering Model et le durcissement SSH (partie 7) |
| `04-tiering-ssh` | Partie 7 | Le déploiement du bastion Apache Guacamole en DMZ (partie 8) |
| `05-bastion-pret` | Partie 8 | L'intégration LDAP/TOTP et le tunnel VPN WireGuard (partie 9) |
| `06-lab-complet` | Partie 9 | Le défi final (partie 10) sur une infrastructure complète et propre |

!!! warning "Un instantané n'est pas une sauvegarde"
    Les fichiers d'instantanés résident sur le même disque que la machine virtuelle : ils servent uniquement de point de retour rapide pendant les manipulations de laboratoire et ne protègent ni contre une panne matérielle ni contre un rançongiciel.

---

## Logiciels à télécharger

| Logiciel | Lien officiel | Taille approx. | Compte requis |
|---|---|---|---|
| Windows Server 2025 (ISO d'évaluation 180 j, FR) | [Microsoft Evaluation Center](https://www.microsoft.com/fr-fr/evalcenter/download-windows-server-2025) | ~6 Go | Formulaire gratuit |
| Windows 11 (ISO FR x64) | [Téléchargement Windows 11](https://www.microsoft.com/fr-fr/software-download/windows11) | ~6 Go | Non |
| Debian 13 (image `netinst` amd64) | [debian.org](https://www.debian.org/distrib/netinst) | ~760 Mo | Non |
| pfSense CE (Netgate Installer amd64) | [pfSense Download](https://www.pfsense.org/download/) | ~950 Mo | Compte Netgate gratuit |
| Kali Linux (Installer amd64) | [kali.org](https://www.kali.org/get-kali/#kali-installer-images) | ~4,4 Go | Non |
| PingCastle (archive ZIP) | [GitHub netwrix/pingcastle](https://github.com/netwrix/pingcastle/releases) | ~120 Mo | Non |
| Application MFA TOTP (sur téléphone) | FreeOTP, Aegis, Microsoft Authenticator ou Google Authenticator | — | Non |

---

## Convention de lecture

Dans les TP, chaque étape précise la machine concernée grâce à un repère :

| Repère | Machine / Interface |
|---|---|
| 🖥️ | **PC hôte** (hyperviseur) |
| 🛡️ | **`FW-BODAINE`** (console ou interface web pfSense CE) |
| 🪟 | **`SRV-DC-01`** (Windows Server 2025 — contrôleur de domaine) |
| 💻 | **`PC01`** (Windows 11 Professionnel — poste utilisateur) |
| 🐉 | **`KALI-01`** (Kali Linux 2025.3 — poste d'audit offensif, puis client VPN externe en partie 9) |
| 🐧 | **`SRV-METIER-01`** (Debian 13 — serveur métier Linux) |
| 🏰 | **`SRV-BASTION-01`** (Debian 13 en DMZ — bastion Apache Guacamole) |
| 🌐 | **Navigateur web** (pfSense, PingCastle ou Apache Guacamole) |
| 🛟 | **Instantané conseillé** à prendre à ce jalon |

---

## Ressources

- [ANSSI — Administration sécurisée des SI reposant sur Active Directory](https://cyber.gouv.fr/publications/recommandations-relatives-ladministration-securisee-des-si-reposant-sur-active) — référence française sur le durcissement AD et le modèle en couches.
- [Microsoft Learn — Windows LAPS](https://learn.microsoft.com/fr-fr/windows-server/identity/laps/laps-overview) — documentation officielle du déploiement Windows LAPS natif.
- [Documentation officielle Apache Guacamole](https://guacamole.apache.org/doc/gug/) — déploiement Docker, base de données, LDAP, TOTP et enregistrement de sessions.
- [Documentation officielle Netgate pfSense — WireGuard](https://docs.netgate.com/pfsense/en/latest/vpn/wireguard/index.html) — configuration du paquet WireGuard et des règles pare-feu.
- [NetExec Documentation](https://www.netexec.wiki/) — successeur maintenu de CrackMapExec pour la validation de sécurité AD.
