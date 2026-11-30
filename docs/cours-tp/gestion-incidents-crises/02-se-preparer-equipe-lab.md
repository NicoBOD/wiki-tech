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
    Préparer les rôles, les accès et les journaux permet de commencer l'analyse dès les premiers signalements. Cette partie présente l'équipe type, les rôles et les documents qui se préparent **avant** qu'un incident survienne, puis bascule en pratique : on construit les deux machines virtuelles du lab qui serviront jusqu'à la fin du parcours.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 1 h 30 (installation des deux VM comprise) |
| Version décrite | Debian 13.7 « trixie », OpenSSH 10.0, nginx 1.26, auditd (paquet `audit` 1:4.0.2-2+deb13u1) |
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

Le scénario du parcours oppose deux machines Debian 13 : **`incidents-cible`**, qui héberge un petit intranet et un accès SSH, et **`incidents-attaquante`**, qui joue le rôle de l'attaquant. Pour monter le lab depuis zéro, créer les deux VM ci-dessous. Si les VM et l'état `01-attaque-simulee` sont déjà fournis, passer à [la lecture des journaux](03-detecter-journaux-indicateurs.md).

### 2.1 Réglages communs aux deux VM

| Réglage | Valeur |
|---|---|
| Système invité | Debian 13.x 64 bits |
| Processeur | 2 vCPU (1 vCPU accepté, voir [dimensionnement](index.md#dimensionnement-des-vm)) |
| Mémoire | 2 Go (1 Go accepté) |
| Disque | 10 Go, dynamique |
| Image d'installation | [ISO `netinst` Debian 13 pour amd64](https://www.debian.org/distrib/netinst) |

=== "VMware Workstation"

    1. 🖥️ **File > New Virtual Machine**, **Installer disc image file (iso)** avec l'image Debian, puis **Linux** / **Debian 13.x 64-bit**.
    2. 🖥️ Nommer la VM (`incidents-cible` ou `incidents-attaquante`), disque **10 Go**, puis **Customize Hardware** : **Memory** 2048 Mo, **Processors** 2.
    3. 🖥️ Avant le démarrage, relever le [sous-réseau et la passerelle de VMnet8](index.md#plan-dadressage). Raccorder les deux VM à ce même réseau NAT et choisir deux adresses libres.

=== "VirtualBox"

    1. 🖥️ **Fichier > Outils > Gestionnaire de réseau > Réseaux NAT**, créer un réseau NAT sur **192.168.8.0/24** si ce sous-réseau est libre, puis désactiver son serveur DHCP pour saisir les adresses à l'installation.
    2. 🖥️ **Machine > Nouvelle…**, nommer la VM, image ISO de Debian, type **Linux** / **Debian (64-bit)**. Laisser l'**installation automatique** décochée.
    3. 🖥️ Mémoire **2048 Mo**, **2 processeurs**, disque **10 Go** dynamique.
    4. 🖥️ **Configuration > Réseau**, carte 1 en mode **Réseau NAT**, sélectionner le réseau créé à l'étape 1.

=== "Proxmox VE"

    1. 🖥️ Préparer un pont Linux dédié avec sortie NAT selon le [plan d'adressage Proxmox](index.md#plan-dadressage). Dans l'exemple, le pont `vmbr1` a l'adresse `192.168.8.1/24`.
    2. 🖥️ **Créer VM**, système Linux, type de disque invité **Debian 13.x**, ISO de Debian.
    3. 🖥️ Processeur **2 vCPU**, mémoire **2048 Mo**, disque **10 Go** (stockage `local-lvm` ou équivalent).
    4. 🖥️ Réseau : bridge **`vmbr1`**.

=== "KVM / virt-manager"

    1. 🖥️ Relever les réseaux disponibles avec `virsh -c qemu:///system net-list --all`, puis vérifier le sous-réseau du réseau NAT choisi comme indiqué dans le [plan d'adressage](index.md#plan-dadressage).
    2. 🖥️ **Nouvelle VM**, choisir le média d'installation ISO, mémoire **2048 Mio**, **2 vCPU**, disque **10 Go** (format qcow2). Attacher les deux VM au même réseau NAT.

<!-- NOTE DE RÉDACTION (non affichée) : le lab préparé utilise l'image cloud Debian 13 et cloud-init. Les réglages de l'installateur netinst suivent la documentation Debian. -->

### 2.2 Installer Debian

🐧 Suivre l'installateur avec ces réponses (les mêmes pour les deux VM, à l'exception du nom de machine et de l'adresse IP) :

| Écran | `incidents-cible` | `incidents-attaquante` |
|---|---|---|
| Langue, pays, clavier | Français, France, Français | idem |
| Nom de machine | `incidents-cible` | `incidents-attaquante` |
| Domaine | laisser vide | laisser vide |
| Configuration réseau | IP statique **192.168.8.100/24**, passerelle selon le [réseau du lab](index.md#plan-dadressage), serveur DNS `1.1.1.1` si accessible | IP statique **192.168.8.200/24**, même passerelle et DNS |
| Mot de passe de `root` | laisser les deux champs vides pour que Debian configure `sudo` pour `adminlab` | idem |
| Utilisateur et mot de passe | `adminlab` / `TutoIncidents-Lab1!` | idem |
| Partitionnement | assisté, disque entier, une seule partition | idem |
| Sélection des logiciels | décocher les environnements de bureau ; cocher **serveur SSH** et **utilitaires usuels du système** | idem |
| GRUB | oui, sur le disque proposé | idem |

Si la configuration automatique du réseau est proposée, revenir au menu de configuration réseau de l'installateur et choisir la configuration manuelle pour saisir les valeurs du tableau. Si le réseau utilise un autre sous-réseau, remplacer les deux adresses d'exemple par celles relevées. Voir le [guide d'installation Debian 13](https://www.debian.org/releases/trixie/amd64/ch06s03.fr.html).

!!! question "Que fait `sudo` ?"
    Il exécute une commande avec les droits d'administration quand le compte y est autorisé. Après l'installation manuelle, ouvrir une console avec `adminlab` et exécuter `sudo -v`. Saisir le mot de passe d'`adminlab` si Debian le demande. Le terminal masque les caractères pendant la saisie.

### 2.3 Installer les services propres à chaque VM

1️⃣ Sur **`incidents-cible`**, vérifier la résolution du dépôt avec `getent ahostsv4 deb.debian.org`. Une ou plusieurs lignes d'adresse indiquent que le nom a été résolu. Installer ensuite le serveur web et la journalisation :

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

!!! note "À quoi servent les paquets installés ?"
    `nginx` sert la page web. `rsyslog` écrit notamment les événements d'authentification dans un fichier. `auditd` conserve les événements signalés par les règles d'audit Linux. `cron` exécute les tâches planifiées et permet de consulter leur configuration avec `crontab`.

Sur la cible, créer le compte `support` avec le mot de passe indiqué dans le [tableau des comptes](index.md#comptes-et-mots-de-passe). Il sera le compte examiné pendant l'investigation.

```bash
sudo adduser support
```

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

2️⃣ Sur **`incidents-attaquante`**, installer les clients nécessaires aux contrôles de connectivité :

```bash
sudo apt update
sudo apt install -y curl openssh-client iputils-ping
```

### 2.4 Préparer la détection : les règles d'audit

La préparation ne s'arrête pas à installer des logiciels : les règles indiquent quels événements Linux doit transmettre à `auditd` pour ce scénario. 1️⃣ Sur `incidents-cible`, définir des règles qui serviront à l'analyse de la partie 4 — en particulier, surveiller toute modification des tâches planifiées :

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
adminlab@incidents-cible:~$ sudo systemctl restart auditd
adminlab@incidents-cible:~$ sudo auditctl -l
-a always,exit -F arch=b64 -S execve -F auid>=1000 -F auid!=-1 -F key=cmd_utilisateur
-w /var/spool/cron/crontabs -p wa -k cron_modif
-w /etc/passwd -p wa -k comptes_modif
-w /etc/ssh/sshd_config -p wa -k ssh_conf
-w /srv/donnees/clients.csv -p r -k lecture_donnees_clients
```

La clé **`cron_modif`** est celle qu'utilisera la partie 4 pour retrouver qui a modifié une tâche planifiée ; **`lecture_donnees_clients`** sert à repérer les ouvertures en lecture du fichier de données aux parties 4 et 7. Sans ces règles écrites maintenant, l'information n'existera tout simplement pas dans les journaux au moment de l'analyser.

!!! question "Ces règles couvrent-elles tout ce qu'un attaquant pourrait faire ?"
    Les règles correspondent à des opérations et à des chemins précis. Le défi final fait examiner ce que le journal permet d'établir à propos d'un fichier qui n'est pas surveillé.

### 2.5 Vérifier son lab

!!! success "Vérifier son lab"
    Depuis `incidents-attaquante`, vérifier que les deux machines se joignent et que le service web répond :

    ```text
    adminlab@incidents-attaquante:~$ ping -c1 192.168.8.100
    PING 192.168.8.100 (192.168.8.100) 56(84) bytes of data.
    64 bytes from 192.168.8.100: icmp_seq=1 ttl=64 time=0.175 ms

    adminlab@incidents-attaquante:~$ curl -s -o /dev/null -w "%{http_code}\n" http://192.168.8.100
    200
    ```

    Un code HTTP **200** indique que le serveur a traité la requête avec succès. Si le contrôle échoue, vérifier l'adresse avec `ip -4 -br addr`, le réseau sélectionné pour chaque VM, puis l'état du service sur la cible avec `systemctl is-active nginx`.

🌐 Sur un poste qui peut joindre le réseau du lab, ouvrir `http://192.168.8.100/`. Avec les redirections VirtualBox du [plan d'adressage](index.md#plan-dadressage), ouvrir `http://127.0.0.1:8080/` depuis le PC hôte. Sur une installation manuelle, la page d'accueil de nginx peut différer de l'intranet de l'état préparé.

![Page de l'intranet de la Société Lumière servie par nginx sur incidents-cible](images/02-001-nginx.png){ loading=lazy }
/// caption
La page de l'état fourni confirme que le navigateur atteint la cible en HTTP.
///

!!! success "Prendre l'instantané `00-systemes-prets`"
    🛟 Les deux VM sont prêtes, avant toute attaque, avec les règles d'audit en place. Cet état sert de point de reprise de la configuration initiale. À partir de ces VM neuves, suivre l'analyse sur extraits. Pour réaliser la suite sur l'état préparé, ouvrir la [copie de travail KVM](index.md#instantanes-conseilles).

    ```bash
    virsh -c qemu:///system snapshot-create-as incidents-cible 00-systemes-prets --disk-only --atomic "avant toute attaque, auditd configuré"
    virsh -c qemu:///system snapshot-create-as incidents-attaquante 00-systemes-prets --disk-only --atomic "avant toute attaque"
    ```

    Sous VMware Workstation ou VirtualBox, l'équivalent est un instantané (*snapshot*) pris depuis l'interface graphique, sur chaque VM.

## 3. Questions de révision

1. Quelle est la différence entre un CSIRT et un CERT ?
2. Pourquoi faut-il désigner, à l'avance, qui a le droit de couper un serveur de production ?
3. Pourquoi active-t-on la journalisation (rsyslog, auditd) *avant* un incident plutôt qu'au moment où on le détecte ?
4. Dans le lab de ce parcours, pourquoi le compte `support` a-t-il un mot de passe aussi simple ?

??? success "Corrigé"
    1. Aucune différence de fonction : les deux termes désignent une équipe de réponse à incident de cybersécurité. « CERT » est l'appellation historique, née aux États-Unis à la fin des années 1980, encore utilisée par les équipes nationales comme CERT-FR ; « CSIRT » est le terme plus générique aujourd'hui répandu dans les entreprises et les normes.
    2. Parce que la décision doit être prise en quelques minutes pendant un incident actif : si personne ne sait qui a autorité pour agir, l'équipe perd un temps précieux à chercher un responsable au lieu de confiner l'incident, et le risque (propagation, perte de données) continue de grandir pendant ce temps.
    3. Parce qu'un journal ne peut enregistrer que ce qui se passe *après* son activation. Si l'on attend de détecter un incident pour allumer la journalisation, tout ce qui s'est passé avant — notamment les premières actions de l'attaquant — est définitivement perdu.
    4. Pour servir de point d'entrée volontaire au scénario pédagogique : il représente un compte insuffisamment protégé dans l'incident étudié. Les parties 3 et 4 montrent les indices que l'équipe de réponse retrouve dans les journaux.

## Ressources

- ANSSI, qualification **PRIS** (prestataires de réponse aux incidents de sécurité) : [cyber.gouv.fr](https://cyber.gouv.fr/)
- [Adresses du résolveur Cloudflare](https://developers.cloudflare.com/1.1.1.1/ip-addresses/) — serveur DNS de l'exemple. Si ce serveur est inaccessible, utiliser le DNS fourni par le réseau.
- Documentation Debian, installation du système : [debian.org/releases/stable/installmanual](https://www.debian.org/releases/stable/installmanual)

Partie précédente : [1. Comprendre incident, crise et cadres de référence](01-comprendre-incident-crise-cadres.md) · Partie suivante : [3. Détecter : journaux, indicateurs, MITRE ATT&CK](03-detecter-journaux-indicateurs.md)

*[CSIRT]: Computer Security Incident Response Team
*[CERT]: Computer Emergency Response Team
*[RSSI]: Responsable de la sécurité des systèmes d'information
*[DPO]: Data Protection Officer (délégué à la protection des données)
*[PRIS]: Prestataire de réponse aux incidents de sécurité
