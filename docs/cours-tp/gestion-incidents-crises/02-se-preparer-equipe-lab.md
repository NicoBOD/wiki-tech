---
title: "Se préparer : équipe, rôles, procédures, montage du lab"
date: 2026-11-30
author: Nicolas BODAINE
tags:
  - cybersecurite
  - gestion-des-incidents
  - cours
  - travaux-pratiques
difficulty: intermédiaire
os: Debian 13.7
status: publié
---

# 2. Se préparer : équipe, rôles, procédures, montage du lab

!!! abstract "Résumé"
    La préparation est la phase la plus longue et la moins visible de la réponse à incident : c'est elle qui décide si un incident se traite en deux heures ou en deux jours. Cette partie présente l'équipe type, les rôles et les documents qui se préparent **avant** qu'un incident survienne, puis bascule en pratique : on construit les deux machines virtuelles du lab qui serviront jusqu'à la fin du parcours.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 1 h 30 (dont environ 30 minutes d'installation des deux VM) |
| Version décrite | Debian 13.7 « trixie », OpenSSH 10.0, nginx 1.26, auditd (paquet `audit` 1:4.0.2-2+deb13u1), nmap 7.95, Hydra 9.5 |
| Place dans le parcours | Partie 2 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 1 |
| Dernière mise à jour | 2026-12-01 |

!!! info "Convention de lecture"
    🖥️ **PC hôte** · 1️⃣ **incidents-cible** · 2️⃣ **incidents-attaquante** · 🐧 commande Linux · 🛟 instantané. Les [comptes et mots de passe](index.md#comptes-et-mots-de-passe) sont rappelés sur la page d'accueil du parcours.

## 1. L'équipe de réponse à incident

### 1.1 CSIRT et CERT : de quoi parle-t-on ?

Une organisation qui veut traiter ses incidents de cybersécurité met en place une équipe dédiée, souvent appelée **CSIRT** (*Computer Security Incident Response Team*). Le terme **CERT** (*Computer Emergency Response Team*) désigne historiquement la même fonction ; en France, l'équipe gouvernementale s'appelle **CERT-FR**, rattachée à l'ANSSI. Une entreprise peut avoir son propre CSIRT interne, ou s'appuyer sur un prestataire externe qualifié **PRIS** (*prestataire de réponse aux incidents de sécurité*, qualification délivrée par l'ANSSI).

### 1.2 Qui fait quoi : un tableau de rôles

Une même personne peut tenir plusieurs rôles dans une petite structure ; dans une grande organisation, chaque ligne correspond souvent à une équipe entière.

| Rôle | Responsabilité pendant un incident |
|---|---|
| **Détecteur** | repère un événement anormal (supervision, alerte d'un outil, signalement d'un utilisateur) et le fait remonter |
| **Analyste / intervenant technique** | confirme qu'il s'agit d'un incident, l'analyse, propose et applique les mesures de confinement et d'éradication |
| **Responsable de la réponse à incident** (*incident manager*) | coordonne les actions, décide des priorités, décide quand escalader vers une cellule de crise |
| **RSSI** (responsable de la sécurité des systèmes d'information) | valide les décisions stratégiques, rend compte à la direction |
| **Référent juridique / DPO** | évalue les obligations réglementaires (RGPD, NIS2 — voir la partie 10) |
| **Communication** | prépare les messages internes et externes si besoin |
| **Direction** | décide des arbitrages qui dépassent le mandat de l'équipe technique (budget, communication publique, dépôt de plainte) |

!!! question "Pourquoi écrire ces rôles à l'avance ?"
    Parce qu'au moment où un incident est détecté, personne n'a le temps de se demander « qui décide ? » ou « qui a le droit de couper ce serveur de production ? ». Un rôle écrit à l'avance, avec un nom et un suppléant, fait gagner un temps précieux — souvent compté en minutes lors d'un incident actif.

### 1.3 Ce qui se prépare avant l'incident

- **Des procédures** (ou *playbooks*) : des déroulés écrits pour les scénarios les plus probables (compromission d'un compte, rançongiciel, déni de service, fuite de données), afin de ne pas improviser sous pression.
- **Un inventaire à jour** des systèmes, de leurs responsables et de leur criticité : impossible de confiner vite un serveur si l'on ne sait pas qui le gère.
- **Des moyens de collecte** : une journalisation activée *avant* l'incident — un journal qui n'existait pas au moment des faits ne se reconstitue jamais après coup.
- **Des contacts tenus à jour** : CERT-FR, CNIL, prestataire PRIS, assureur cyber, hébergeur.
- **Des exercices réguliers**, dont le jour 3 de ce parcours donne un exemple (partie 11).

Ce parcours ne peut pas restituer des mois de préparation réelle. Les parties 3 et 4 partent du principe qu'un minimum de préparation existe déjà (journalisation activée) pour se concentrer sur la détection et l'analyse ; la partie suivante construit ce minimum dans le lab.

## 2. Monter le lab

Le scénario du parcours oppose deux machines Debian 13 : **`incidents-cible`**, qui héberge un petit intranet et un accès SSH, et **`incidents-attaquante`**, qui joue le rôle de l'attaquant. Les deux VM sont créées de la même façon ; seuls le nom de machine, l'adresse IP et les logiciels installés ensuite changent.

### 2.1 Réglages communs aux deux VM

| Réglage | Valeur |
|---|---|
| Système invité | Debian 13.x 64 bits |
| Processeur | 2 vCPU (1 vCPU accepté, voir [dimensionnement](index.md#dimensionnement-des-vm)) |
| Mémoire | 2 Go (1 Go accepté) |
| Disque | 10 Go, dynamique |
| Image d'installation | `debian-13.7.0-amd64-netinst.iso`, ou la version 13.x la plus récente |

=== "VMware Workstation"

    1. 🖥️ **File > New Virtual Machine**, **Installer disc image file (iso)** avec l'image Debian, puis **Linux** / **Debian 13.x 64-bit**.
    2. 🖥️ Nommer la VM (`incidents-cible` ou `incidents-attaquante`), disque **10 Go**, puis **Customize Hardware** : **Memory** 2048 Mo, **Processors** 2.
    3. 🖥️ Avant le premier démarrage : **Edit > Virtual Network Editor**, sélectionner **VMnet8 (NAT)**, régler le sous-réseau sur **192.168.8.0 / 255.255.255.0** (la passerelle NAT devient automatiquement `.2`). Dans les réglages de la VM, laisser la carte réseau sur **VMnet8**.

=== "VirtualBox"

    1. 🖥️ **Fichier > Outils > Gestionnaire de réseau hôte > Réseaux NAT**, créer un réseau NAT sur **192.168.8.0/24**, puis désactiver son serveur DHCP (on fixera les adresses dans chaque VM).
    2. 🖥️ **Machine > Nouvelle…**, nommer la VM, image ISO de Debian, type **Linux** / **Debian (64-bit)**. Laisser l'**installation automatique** décochée.
    3. 🖥️ Mémoire **2048 Mo**, **2 processeurs**, disque **10 Go** dynamique.
    4. 🖥️ **Configuration > Réseau**, carte 1 en mode **Réseau NAT**, sélectionner le réseau créé à l'étape 1.

=== "Proxmox VE"

    1. 🖥️ Si ce n'est pas déjà fait : créer un bridge **`vmbr1`** (Système > Réseau) avec l'adresse **192.168.8.1/24**, cocher **Autostart** et **NAT/Masquerade**.
    2. 🖥️ **Créer VM**, système Linux, type de disque invité **Debian 13.x**, ISO de Debian.
    3. 🖥️ Processeur **2 vCPU**, mémoire **2048 Mo**, disque **10 Go** (stockage `local-lvm` ou équivalent).
    4. 🖥️ Réseau : bridge **`vmbr1`**.

=== "KVM / virt-manager"

    1. 🖥️ Le réseau NAT **`default`** de libvirt (192.168.8.0/24) est créé automatiquement à l'installation de KVM ; vérifier avec `virsh net-list --all`.
    2. 🖥️ **Nouvelle VM**, importer l'ISO Debian, mémoire **2048 Mio**, **2 vCPU**, disque **10 Go** (format qcow2), réseau **default**.

<!-- NOTE DE RÉDACTION (non affichée) : les captures du parcours viennent d'un lab KVM préparé avec une image cloud Debian 13 et cloud-init ; les réglages de l'installateur netinst décrits ci-dessus pour le lecteur suivent la documentation Debian et donnent le même résultat (système, comptes, services). -->

### 2.2 Installer Debian

🐧 Suivre l'installateur avec ces réponses (les mêmes pour les deux VM, à l'exception du nom de machine et de l'adresse IP) :

| Écran | `incidents-cible` | `incidents-attaquante` |
|---|---|---|
| Langue, pays, clavier | Français, France, Français | idem |
| Nom de machine | `incidents-cible` | `incidents-attaquante` |
| Domaine | laisser vide | laisser vide |
| Configuration réseau | IP statique **192.168.8.100/24**, passerelle selon l'hyperviseur (voir le [plan d'adressage](index.md#plan-dadressage)), DNS `1.1.1.1` | IP statique **192.168.8.200/24**, même passerelle et DNS |
| Mot de passe de `root` | `TutoIncidents-Lab1!` | idem |
| Utilisateur et mot de passe | `adminlab` / `TutoIncidents-Lab1!` | idem |
| Partitionnement | assisté, disque entier, une seule partition | idem |
| Sélection des logiciels | décocher les environnements de bureau ; cocher **serveur SSH** et **utilitaires usuels du système** | idem |
| GRUB | oui, sur le disque proposé | idem |

L'installation dure 10 à 15 minutes par VM.

### 2.3 Installer les services propres à chaque VM

1️⃣ Sur **`incidents-cible`**, installer le serveur web et la journalisation :

```text
adminlab@incidents-cible:~$ sudo apt update && sudo apt install -y nginx rsyslog auditd cron
[...]
adminlab@incidents-cible:~$ nginx -v
nginx version: nginx/1.26.3
adminlab@incidents-cible:~$ systemctl is-active nginx auditd rsyslog cron
active
active
active
active
```

!!! question "Pourquoi installer `cron` explicitement ?"
    Sur une installation Debian minimale (dont l'image utilisée pour ce lab), le paquet `cron` n'est pas toujours présent par défaut. Il est pourtant nécessaire pour la partie 3 : c'est par une tâche planifiée qu'un attaquant installe sa persistance.

Créer ensuite un compte supplémentaire **`support`**, avec un mot de passe volontairement faible — ce sera le point d'entrée du scénario des parties 3 et 4 :

```text
adminlab@incidents-cible:~$ sudo adduser support
Ajout de l'utilisateur « support »...
[...]
Entrez le nouveau mot de passe UNIX : soleil123
```

!!! warning "Pourquoi un mot de passe faible délibéré ?"
    En dehors de ce lab, ne jamais créer un compte avec un mot de passe aussi simple, même « pour tester » : un service exposé sur Internet avec un mot de passe de ce type est retrouvé et attaqué en quelques heures par des robots qui scannent en continu. Ici, l'objectif est pédagogique : observer, en environnement fermé, ce qu'un tel mot de passe permet à un attaquant, et surtout **comment on le détecte**.

1️⃣ Toujours sur `incidents-cible`, créer un petit fichier de données fictives — il servira d'enjeu dans les parties 10, 11 et 13 (jour 3) :

```text
adminlab@incidents-cible:~$ sudo mkdir -p /srv/donnees
adminlab@incidents-cible:~$ sudo tee /srv/donnees/clients.csv <<'EOF'
id;nom;prenom;email;telephone
1;Martin;Claire;claire.martin@exemple.invalid;0600000001
2;Bernard;Louis;louis.bernard@exemple.invalid;0600000002
3;Petit;Emma;emma.petit@exemple.invalid;0600000003
4;Durand;Hugo;hugo.durand@exemple.invalid;0600000004
5;Leroy;Lea;lea.leroy@exemple.invalid;0600000005
EOF
```

2️⃣ Sur **`incidents-attaquante`**, installer les outils d'attaque et d'analyse réseau :

```text
adminlab@incidents-attaquante:~$ sudo apt update && sudo apt install -y nmap hydra sshpass netcat-openbsd dnsutils
[...]
adminlab@incidents-attaquante:~$ nmap --version | head -1
Nmap version 7.95 ( https://nmap.org )
adminlab@incidents-attaquante:~$ hydra -h | head -1
Hydra v9.5 (c) 2023 by van Hauser/THC & David Maciejak
```

!!! danger "Un usage strictement limité à ce lab"
    `hydra` est un outil d'audit de mots de passe reconnu, utilisé par les professionnels de la sécurité dans le cadre de tests d'intrusion **autorisés**. L'utiliser contre un système sans l'autorisation explicite et écrite de son propriétaire est **un délit** en France (article 323-1 du code pénal, accès ou maintien frauduleux dans un système de traitement automatisé de données). Dans ce lab, il ne sert que contre `incidents-cible`, une machine que l'on a soi-même créée dans un réseau isolé.

Toujours sur `incidents-attaquante`, préparer la liste de mots de passe qui servira à la force brute de la partie 3 :

```text
adminlab@incidents-attaquante:~$ cat > /home/adminlab/mots-de-passe.txt <<'EOF'
123456
password
azerty
azerty123
qwerty
motdepasse
admin
bienvenue
soleil
soleil123
iloveyou
letmein
football
marseille
support123
EOF
```

### 2.4 Préparer la détection : les règles d'audit

La préparation ne s'arrête pas à installer des logiciels : sans configuration, `auditd` tourne mais ne surveille rien de précis. 1️⃣ Sur `incidents-cible`, définir des règles qui serviront à l'analyse de la partie 4 — en particulier, surveiller toute modification des tâches planifiées :

```text
adminlab@incidents-cible:~$ sudo tee /etc/audit/rules.d/50-lab-incident.rules <<'EOF'
## Lab incidents : journaliser les commandes lancées par les comptes utilisateurs, les changements de planification et l'accès au fichier de données clients
-a always,exit -F arch=b64 -S execve -F auid>=1000 -F auid!=unset -k cmd_utilisateur
-w /var/spool/cron/crontabs -p wa -k cron_modif
-w /etc/passwd -p wa -k comptes_modif
-w /etc/ssh/sshd_config -p wa -k ssh_conf
-w /srv/donnees/clients.csv -p r -k lecture_donnees_clients
EOF
adminlab@incidents-cible:~$ sudo augenrules --load
adminlab@incidents-cible:~$ sudo auditctl -l
-a always,exit -F arch=b64 -S execve -F auid>=1000 -F auid!=-1 -F key=cmd_utilisateur
-w /var/spool/cron/crontabs -p wa -k cron_modif
-w /etc/passwd -p wa -k comptes_modif
-w /etc/ssh/sshd_config -p wa -k ssh_conf
-w /srv/donnees/clients.csv -p r -k lecture_donnees_clients
```

La clé **`cron_modif`** est celle qu'utilisera la partie 4 pour retrouver qui a modifié une tâche planifiée ; **`lecture_donnees_clients`** servira à prouver, parties 7 et 10, qu'un compte a lu le fichier de données. Sans ces règles écrites maintenant, l'information n'existera tout simplement pas dans les journaux au moment de l'analyser.

!!! question "Ces règles couvrent-elles tout ce qu'un attaquant pourrait faire ?"
    Non — aucune liste de règles n'est jamais exhaustive. Le défi final (partie 13) fait découvrir, de façon volontaire, un moyen de persistance que ces règles précises ne couvrent pas.

### 2.5 Vérifier son lab

!!! success "Vérifier son lab"
    Depuis `incidents-attaquante`, vérifier que les deux machines se joignent et que le service web répond :

    ```text
    root@incidents-attaquante:~# ping -c1 192.168.8.100
    PING 192.168.8.100 (192.168.8.100) 56(84) bytes of data.
    64 bytes from 192.168.8.100: icmp_seq=1 ttl=64 time=0.175 ms

    root@incidents-attaquante:~# curl -s -o /dev/null -w "%{http_code}\n" http://192.168.8.100
    200
    ```

    Un code **200** confirme que nginx répond. Un `ping` qui échoue, à ce stade, vient presque toujours d'un réseau mal choisi dans l'hyperviseur (vérifier que les deux VM sont bien sur le même réseau NAT).

    🌐 Depuis un navigateur sur le PC hôte, ouvrir `http://192.168.8.100/` affiche la page de l'intranet :

    ![Page de l'intranet de la Société Lumière servie par nginx sur incidents-cible](images/02-001-nginx.png){ loading=lazy }
    /// caption
    La page d'accueil de l'intranet, servie par nginx sur la cible.
    ///

!!! success "Prendre l'instantané `00-systemes-prets`"
    🛟 Les deux VM sont prêtes, avant toute attaque, avec les règles d'audit en place. C'est le point de départ auquel revenir pour reprendre le scénario depuis zéro.

    ```bash
    virsh snapshot-create-as incidents-cible 00-systemes-prets "avant toute attaque, auditd configuré"
    virsh snapshot-create-as incidents-attaquante 00-systemes-prets "avant toute attaque"
    ```

    Sous VMware Workstation ou VirtualBox, l'équivalent est un instantané (*snapshot*) pris depuis l'interface graphique, sur chaque VM. Sous KVM, ces instantanés internes se recommencent avec `virsh snapshot-revert <vm> 00-systemes-prets`.

## 3. Questions de révision

1. Quelle est la différence entre un CSIRT et un CERT ?
2. Pourquoi faut-il désigner, à l'avance, qui a le droit de couper un serveur de production ?
3. Pourquoi active-t-on la journalisation (rsyslog, auditd) *avant* un incident plutôt qu'au moment où on le détecte ?
4. Dans le lab de ce parcours, pourquoi le compte `support` a-t-il un mot de passe aussi simple ?

??? success "Corrigé"
    1. Aucune différence de fonction : les deux termes désignent une équipe de réponse à incident de cybersécurité. « CERT » est l'appellation historique, née aux États-Unis à la fin des années 1980, encore utilisée par les équipes nationales comme CERT-FR ; « CSIRT » est le terme plus générique aujourd'hui répandu dans les entreprises et les normes.
    2. Parce que la décision doit être prise en quelques minutes pendant un incident actif : si personne ne sait qui a autorité pour agir, l'équipe perd un temps précieux à chercher un responsable au lieu de confiner l'incident, et le risque (propagation, perte de données) continue de grandir pendant ce temps.
    3. Parce qu'un journal ne peut enregistrer que ce qui se passe *après* son activation. Si l'on attend de détecter un incident pour allumer la journalisation, tout ce qui s'est passé avant — notamment les premières actions de l'attaquant — est définitivement perdu.
    4. Pour servir de point d'entrée volontaire au scénario pédagogique : il doit être assez faible pour être deviné rapidement par un outil de force brute (partie 3), afin d'observer ensuite, dans les journaux, les traces que laisse ce type d'attaque (partie 4). Ce choix n'est acceptable que dans un lab isolé, jamais sur un système réel exposé.

## Ressources

- ANSSI, qualification **PRIS** (prestataires de réponse aux incidents de sécurité) : [cyber.gouv.fr](https://cyber.gouv.fr/)
- Documentation Debian, installation du système : [debian.org/releases/stable/installmanual](https://www.debian.org/releases/stable/installmanual)

Partie précédente : [1. Comprendre incident, crise et cadres de référence](01-comprendre-incident-crise-cadres.md) · Partie suivante : [3. Détecter : journaux, indicateurs, MITRE ATT&CK](03-detecter-journaux-indicateurs.md)

*[CSIRT]: Computer Security Incident Response Team
*[CERT]: Computer Emergency Response Team
*[RSSI]: Responsable de la sécurité des systèmes d'information
*[DPO]: Data Protection Officer (délégué à la protection des données)
*[PRIS]: Prestataire de réponse aux incidents de sécurité
