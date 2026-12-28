---
title: "Partie 2 — Monter le lab et l'infrastructure initiale"
date: 2026-12-17
author: Nicolas BODAINE
tags:
  - active-directory
  - pfsense
  - windows-server
  - debian
  - kali-linux
  - travaux-pratiques
difficulty: intermédiaire
os: Windows Server 2025, Windows 11, Debian 13, pfSense CE 2.9.2, Kali Linux 2025.3
status: publié
---

# Partie 2 — Monter le lab et l'infrastructure initiale

!!! abstract "Objectifs de la partie"
    À la fin de cette partie, il sera possible de :

    - créer les réseaux virtuels segmentés (**WAN**, **LAN** interne et **DMZ**) sans conflit DHCP ;
    - installer et configurer le pare-feu **pfSense CE 2.9.2** (`FW-BODAINE`) en tant que passerelle inter-zones ;
    - promouvoir le contrôleur de domaine **`SRV-DC-01`** (`ad.bodaine.fr`) avec **AD DS**, **DNS** et **DHCP**, puis peupler l'arborescence d'unités d'organisation, groupes et comptes de l'**École BODAINE** ;
    - déployer le serveur métier Linux **`SRV-METIER-01`**, joindre le poste **`PC01`** au domaine et préparer la machine d'audit **`KALI-01`** ;
    - figer un premier instantané de référence (`01-lab-initial`) avant l'attaque et l'audit.

    **Durée estimée :** 2 h 30 · **Type :** TP · **Machines allumées :** `FW-BODAINE`, `SRV-DC-01`, `SRV-METIER-01`, `PC01` (puis `KALI-01`)

<!-- NOTE DE RÉDACTION (non affichée) : Parties KVM rejouées en décembre 2026 sur pfSense CE 2.9.2 (Netgate Installer v1.2-RELEASE), Windows Server 2025 Standard FR, Windows 11 Pro 23H2 FR, Debian 13.7 et Kali Linux 2025.3. Les onglets VMware Workstation, VirtualBox et Proxmox VE sont rédigés d'après les documentations officielles. -->

---

## 1. Préparer les réseaux virtuels

🖥️ **Sur le PC hôte**, avant de créer la moindre machine virtuelle, il faut préparer trois réseaux virtuels distincts correspondant au [schéma d'architecture](index.md#schema-du-lab) :

| Zone | Nom logique | Sous-réseau | Passerelle | DHCP hyperviseur |
|---|---|---|---|---|
| **WAN** | Réseau NAT de sortie | `192.168.8.0/24` *(ou NAT de votre hyperviseur)* | `192.168.8.1` *(VirtualBox, QEMU/KVM)* · `192.168.8.2` *(VMware Workstation)* | Facultatif (IP statique sur `FW-BODAINE`) |
| **LAN** | `SECUAD-LAN` | `192.168.20.0/24` | `192.168.20.254` (`FW-BODAINE`) | **Désactivé** (assuré par `SRV-DC-01`) |
| **DMZ** | `SECUAD-DMZ` | `172.16.20.0/24` | `172.16.20.254` (`FW-BODAINE`) | **Désactivé** (IP statiques) |

=== "VMware Workstation"

    1. Ouvrir **Edit > Virtual Network Editor** puis cliquer sur **Change Settings** (droits administrateur).
    2. Vérifier le sous-réseau et la passerelle du réseau **VMnet8 (NAT)** (bouton **NAT Settings**) : sous VMware Workstation, la machine hôte occupe la première adresse **`.1`** et la **passerelle NAT se trouve en `.2`** par défaut (par exemple `192.168.8.2`, contrairement à `.1` sous VirtualBox et QEMU/KVM).
    3. Cliquer sur **Add Network**, choisir **VMnet12** :
        - Type : **Host-only** ;
        - Cocher *Connect a host virtual adapter* uniquement si besoin, **décocher impérativement** *Use local DHCP service* : par défaut, le serveur DHCP de VMware prend la dernière adresse du réseau (**`.254`**), ce qui entrerait en conflit direct avec l'IP LAN de `FW-BODAINE` (`192.168.20.254`) en plus de concurrencer le DHCP de `SRV-DC-01` ;
        - Subnet IP : `192.168.20.0`, masque `255.255.255.0`.
    4. Répéter l'opération pour **VMnet13** (DMZ) : type **Host-only**, **décocher impérativement** *Use local DHCP service* (pour éviter le conflit sur `172.16.20.254`), Subnet IP `172.16.20.0`, masque `255.255.255.0`.

    Référence : [Broadcom / VMware Workstation — Conventions DHCP et NAT pour l'attribution des adresses IP](https://techdocs.broadcom.com/fr/fr/vmware-cis/desktop-hypervisors/workstation-pro/25H2/using-vmware-workstation-pro/configuring-network-connections/assigning-ip-addresses-in-host-only-networks-and-nat-configurations/dhcp-conventions-for-assigning-ip-addresses-in-host-only-and-nat-networks.html).

=== "VirtualBox"

    1. Ouvrir **Fichier > Outils > Gestionnaire de réseau > Réseaux NAT**, créer un réseau `NAT-WAN` avec le préfixe `192.168.8.0/24`.
    2. Pour le **LAN** et la **DMZ**, aucune création préalable n'est nécessaire : il suffit de sélectionner le mode **Réseau interne** sur chaque VM et de saisir exactement `SECUAD-LAN` ou `SECUAD-DMZ` dans le champ **Nom**.
    3. Pour accéder à l'interface web de pfSense ou du bastion depuis le PC hôte en phase de configuration, il est aussi possible d'utiliser un **Réseau privé hôte** (sans DHCP VirtualBox) pour la DMZ.

=== "Proxmox VE"

    Dans **Datacenter > *nœud* > System > Network > Create > Linux Bridge** :

    1. Créer **`vmbr20`** (*LAN interne*) : laisser *IPv4/CIDR*, *Gateway* et *Bridge ports* vides ; commentaire `SECUAD-LAN 192.168.20.0/24`.
    2. Créer **`vmbr21`** (*DMZ bastion*) : mêmes champs vides ; commentaire `SECUAD-DMZ 172.16.20.0/24`.
    3. Cliquer sur **Apply Configuration**. L'interface WAN de `FW-BODAINE` sera reliée au pont de sortie Internet du nœud (par exemple `vmbr0`).

=== "KVM / virt-manager"

    Créer deux réseaux isolés via `virsh` (ou dans **virt-manager > Détails de la connexion > Réseaux virtuels**) :

    ```bash
    # Réseau LAN : pont isolé pur niveau 2, sans DHCP ni IP sur l'hôte
    cat << 'XML' > /tmp/secuad-lan.xml
    <network>
      <name>SECUAD-LAN</name>
      <bridge name='virbr-secuad-l' stp='on' delay='0'/>
    </network>
    XML
    virsh -c qemu:///system net-define /tmp/secuad-lan.xml
    virsh -c qemu:///system net-start SECUAD-LAN
    virsh -c qemu:///system net-autostart SECUAD-LAN

    # Réseau DMZ : pont isolé avec IP hôte 172.16.20.1/24 (administration du lab), sans DHCP
    cat << 'XML' > /tmp/secuad-dmz.xml
    <network>
      <name>SECUAD-DMZ</name>
      <bridge name='virbr-secuad-d' stp='on' delay='0'/>
      <ip address='172.16.20.1' netmask='255.255.255.0'/>
    </network>
    XML
    virsh -c qemu:///system net-define /tmp/secuad-dmz.xml
    virsh -c qemu:///system net-start SECUAD-DMZ
    virsh -c qemu:///system net-autostart SECUAD-DMZ
    ```

---

## 2. Installer et configurer le pare-feu `FW-BODAINE` (pfSense CE 2.9.2)

🛡️ **`FW-BODAINE`** assure le routage NAT vers Internet, le cloisonnement LAN / DMZ et, en partie 9, la terminaison du tunnel VPN WireGuard.

### Création de la VM

- **Ressources** : `2 vCPU`, `2 Go RAM` (profil minimal 16 Go : `1 vCPU`, `1 Go RAM`), disque dynamique `20 Go`, firmware **BIOS**.
- **Trois cartes réseau** (dans cet ordre exact) :
    1. Carte 1 (`em0`) → **WAN** (`NAT`)
    2. Carte 2 (`em1`) → **LAN** (`SECUAD-LAN`)
    3. Carte 3 (`em2`) → **DMZ** (`SECUAD-DMZ`)
- **Modèle de carte réseau** : choisir **Intel e1000** sous KVM/VirtualBox/Proxmox (évite les défauts de somme de contrôle matériel FreeBSD avec `virtio`).
- Monter l'ISO **Netgate Installer** (`netgate-installer-v1.2-RELEASE-amd64.iso` ou version plus récente).

### Installation pas à pas

1. Accepter la licence (**Accept**), puis sélectionner **Install** (*Install pfSense*).
2. **WAN (`em0`)** : passer *Interface Mode* sur **STATIC**, saisir `192.168.8.250/24` (adapter au sous-réseau NAT de l'hyperviseur), passerelle **`192.168.8.1`** sous VirtualBox / QEMU-KVM ou **`192.168.8.2`** sous VMware Workstation (où `.1` appartient à la machine hôte), DNS `1.1.1.1`, puis **Continue**.
3. **LAN (`em1`)** : *Interface Mode* **STATIC**, adresse `192.168.20.254/24`, passer **DHCPD Enabled** sur **`false`** (le DHCP du LAN sera porté par `SRV-DC-01`), puis **Continue**.
4. À l'écran *Active Subscription Validation*, choisir **Install CE**, valider **ZFS (GPT)** sur le disque `vtbd0` (`da0` / `ada0` selon l'hyperviseur), confirmer l'effacement, puis sélectionner **pfSense CE 2.9.2 (current)**.
5. À la fin du téléchargement et de l'installation des paquets, **éjecter l'ISO** et redémarrer la VM.

### Attribution de la DMZ et premiers réglages

Au menu console de pfSense :

1. Taper **`1`** (*Assign Interfaces*) :
    - VLANs : `n` ;
    - WAN : `em0` ;
    - LAN : `em1` ;
    - Optional 1 (DMZ) : `em2` ;
    - Confirmer (`y`).
2. Taper **`2`** (*Set interface(s) IP address*), sélectionner **`3`** (`OPT1`), répondre `n` au DHCP, saisir **`172.16.20.254`** et le masque **`24`**, laisser la passerelle amont vide, `n` pour IPv6, `n` pour DHCP sur OPT1.
3. Taper **`14`** (*Enable Secure Shell (sshd)*) si l'administration en ligne de commande est souhaitée.
4. 🌐 Depuis le navigateur d'un poste relié au LAN ou à la DMZ (ou depuis le PC hôte si un adaptateur virtuel existe sur la DMZ), ouvrir `https://192.168.20.254` (identifiants initiaux : `admin` / `pfsense`), parcourir l'assistant :
    - **Hostname** : `FW-BODAINE`, **Domain** : `ad.bodaine.fr` ;
    - **Primary DNS** : `1.1.1.1`, **Secondary DNS** : `9.9.9.9` *(ne jamais pointer le DNS amont de pfSense vers `192.168.20.10` car `SRV-DC-01` redirige déjà ses requêtes externes vers pfSense : cela créerait une boucle DNS)* ;
    - **Time Zone** : `Europe/Paris` ;
    - **WAN** : décocher *Block private networks and loopback addresses* (indispensable dans un lab où le WAN est en `192.168.8.0/24` !) ;
    - **Admin Password** : remplacer `pfsense` par **`TutoSecuAD-Lab!`**.
5. Dans **Interfaces > OPT1**, cocher *Enable interface*, renommer la description en **`DMZ`**, puis cliquer sur **Save** et **Apply Changes**.
6. Dans **Firewall > Rules > DMZ**, ajouter provisoirement une règle autorisant la DMZ à sortir vers Internet (pour l'installation de Docker en partie 8) :
    - Action : **Pass**, Protocol : **Any**, Source : **DMZ subnets**, Destination : **Invert match** `LAN subnets` (autorise Internet tout en empêchant déjà la DMZ d'atteindre librement le LAN).

![Console pfSense CE 2.9.2 sur FW-BODAINE](images/p02-pfsense-console.png){ loading=lazy }
/// caption
Console pfSense CE 2.9.2 opérationnelle avec les trois interfaces WAN (192.168.8.250), LAN (192.168.20.254) et DMZ (172.16.20.254).
///

---

## 3. Déployer le contrôleur de domaine `SRV-DC-01` (`ad.bodaine.fr`)

🪟 **`SRV-DC-01`** héberge l'annuaire Active Directory, le DNS interne et le serveur DHCP du LAN.

### Installation de Windows Server 2025

1. Créer la VM : `2 vCPU`, `4 Go RAM` (minimal : `3 Go`), disque `60 Go`, firmware **UEFI**, **1 carte réseau** sur **`SECUAD-LAN`**.
2. Installer **Windows Server 2025 Standard (Expérience utilisateur)** en français.
3. Définir le mot de passe initial de `Administrateur` à **`P@ssword1`**.

!!! warning "Mot de passe volontairement faible en phase initiale"
    Le mot de passe `P@ssword1` est délibérément présent dans le dictionnaire `rockyou.txt` afin de reproduire de façon réaliste la compromission par LLMNR/NetNTLMv2 en partie 3. Il sera remplacé par un mot de passe robuste conforme à la stratégie FGPP en partie 6.

### Configuration réseau, renommage et promotion AD DS

Ouvrir **PowerShell en tant qu'administrateur** sur `SRV-DC-01` :

```powershell
# 1. Configurer l'adresse IP statique (adapter InterfaceAlias si nécessaire)
$if = (Get-NetAdapter | Where-Object Status -eq 'Up' | Select-Object -First 1).Name
New-NetIPAddress -InterfaceAlias $if -IPAddress 192.168.20.10 -PrefixLength 24 -DefaultGateway 192.168.20.254
Set-DnsClientServerAddress -InterfaceAlias $if -ServerAddresses 127.0.0.1

# 2. Renommer le serveur et redémarrer
Rename-Computer -NewName 'SRV-DC-01' -Restart
```

Après redémarrage, installer les rôles **AD DS**, **DNS**, **DHCP** et les consoles d'administration (RSAT/GPMC), puis promouvoir la nouvelle forêt **`ad.bodaine.fr`** :

```powershell
Install-WindowsFeature -Name AD-Domain-Services, DNS, DHCP, GPMC, RSAT-AD-Tools, RSAT-DNS-Server, RSAT-DHCP -IncludeManagementTools

$dsrm = ConvertTo-SecureString 'TutoSecuAD-Lab!' -AsPlainText -Force
Install-ADDSForest `
    -DomainName 'ad.bodaine.fr' `
    -DomainNetbiosName 'BODAINE' `
    -ForestMode 'WinThreshold' `
    -DomainMode 'WinThreshold' `
    -InstallDns:$true `
    -SafeModeAdministratorPassword $dsrm `
    -Force:$true
```

Le serveur redémarre automatiquement. Se connecter ensuite avec **`BODAINE\Administrateur`** / **`P@ssword1`**.

### Configurer DNS, DHCP et l'arborescence de l'École BODAINE

Dans PowerShell (administrateur) sur `SRV-DC-01`, configurer le redirecteur DNS vers `FW-BODAINE`, autoriser et activer l'étendue DHCP (`192.168.20.100` à `192.168.20.199`), puis créer les unités d'organisation, les groupes et les comptes réalistes :

```powershell
Import-Module ActiveDirectory, DhcpServer, DnsServer

# 1. Redirecteur DNS vers pfSense
Add-DnsServerForwarder -IPAddress 192.168.20.254 -ErrorAction SilentlyContinue

# 2. Autoriser le serveur DHCP dans AD et créer l'étendue LAN
Add-DhcpServerInDC -DnsName 'SRV-DC-01.ad.bodaine.fr' -IPAddress 192.168.20.10
Add-DhcpServerv4Scope -Name 'LAN-Ecole-BODAINE' `
    -StartRange 192.168.20.100 -EndRange 192.168.20.199 `
    -SubnetMask 255.255.255.0 -State Active
Set-DhcpServerv4OptionValue -ScopeId 192.168.20.0 `
    -Router 192.168.20.254 -DnsServer 192.168.20.10 -DnsDomain 'ad.bodaine.fr'
Restart-Service DHCPServer

# 3. Arborescence OU Ecole_BODAINE
$baseDN = 'DC=ad,DC=bodaine,DC=fr'
$rootOU = "OU=Ecole_BODAINE,$baseDN"
New-ADOrganizationalUnit -Name 'Ecole_BODAINE' -Path $baseDN -ProtectedFromAccidentalDeletion $true
foreach ($ou in @('IT','RH','RD','Temporaires','Prestataires','Comptes_Service','Postes','Serveurs')) {
    New-ADOrganizationalUnit -Name $ou -Path $rootOU -ProtectedFromAccidentalDeletion $true
}

# 4. Groupes globaux de sécurité
$groups = @{
    'GG_IT'           = "OU=IT,$rootOU"
    'GG_RH'           = "OU=RH,$rootOU"
    'GG_RD'           = "OU=RD,$rootOU"
    'GG_Temporaires'  = "OU=Temporaires,$rootOU"
    'GG_Prestataires' = "OU=Prestataires,$rootOU"
}
foreach ($g in $groups.GetEnumerator()) {
    New-ADGroup -Name $g.Key -GroupScope Global -GroupCategory Security -Path $g.Value
}

# 5. Utilisateurs de l'École BODAINE
$pwdFaible = ConvertTo-SecureString 'Soleil123!' -AsPlainText -Force
$pwdPresta = ConvertTo-SecureString 'TutoPresta-Lab!' -AsPlainText -Force
$pwdSvc    = ConvertTo-SecureString 'TutoSvcGuac-Lab!' -AsPlainText -Force

$users = @(
    @{Sam='nicolas.bodaine';    First='Nicolas'; Last='Bodaine'; Dept='IT';           OU="OU=IT,$rootOU";           Grp='GG_IT';           Pwd=$pwdFaible; Desc='Responsable DSI'},
    @{Sam='claire.moreau';      First='Claire';  Last='Moreau';  Dept='IT';           OU="OU=IT,$rootOU";           Grp='GG_IT';           Pwd=$pwdFaible; Desc='Ingenieure systemes et reseaux'},
    @{Sam='sophie.laurent';     First='Sophie';  Last='Laurent'; Dept='RH';           OU="OU=RH,$rootOU";           Grp='GG_RH';           Pwd=$pwdFaible; Desc='Responsable Scolarite et RH'},
    @{Sam='marc.dubois';        First='Marc';    Last='Dubois';  Dept='RH';           OU="OU=RH,$rootOU";           Grp='GG_RH';           Pwd=$pwdFaible; Desc='Gestionnaire administratif'},
    @{Sam='nadia.khelifi';      First='Nadia';   Last='Khelifi'; Dept='RD';           OU="OU=RD,$rootOU";           Grp='GG_RD';           Pwd=$pwdFaible; Desc='Enseignante-chercheuse IA'},
    @{Sam='julien.mercier';     First='Julien';  Last='Mercier'; Dept='RD';           OU="OU=RD,$rootOU";           Grp='GG_RD';           Pwd=$pwdFaible; Desc='Ingenieur laboratoire cybersecurite'},
    @{Sam='lucas.martin';       First='Lucas';   Last='Martin';  Dept='Temporaires';  OU="OU=Temporaires,$rootOU";  Grp='GG_Temporaires';  Pwd=$pwdFaible; Desc='Collaborateur temporaire RH'},
    @{Sam='prestataire.backup'; First='Camille'; Last='Petit';   Dept='Prestataires'; OU="OU=Prestataires,$rootOU"; Grp='GG_Prestataires'; Pwd=$pwdPresta; Desc='Prestataire externe sauvegarde'}
)

foreach ($u in $users) {
    New-ADUser -Name "$($u.First) $($u.Last)" -GivenName $u.First -Surname $u.Last `
        -SamAccountName $u.Sam -UserPrincipalName "$($u.Sam)@ad.bodaine.fr" `
        -Department $u.Dept -Description $u.Desc -Path $u.OU `
        -AccountPassword $u.Pwd -Enabled $true -PasswordNeverExpires $true
    Add-ADGroupMember -Identity $u.Grp -Members $u.Sam
}

# 6. Compte de service LDAP en lecture seule pour Guacamole (partie 9)
New-ADUser -Name 'svc-guacamole' -SamAccountName 'svc-guacamole' `
    -UserPrincipalName 'svc-guacamole@ad.bodaine.fr' `
    -Description 'Compte de service LDAP lecture seule pour Apache Guacamole' `
    -Path "OU=Comptes_Service,$rootOU" -AccountPassword $pwdSvc `
    -Enabled $true -PasswordNeverExpires $true -CannotChangePassword $true

# 7. Activer le Bureau à distance (RDP) pour l'administration ultérieure via le bastion
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -Name 'fDenyTSConnections' -Value 0
Enable-NetFirewallRule -Name 'RemoteDesktop-UserMode-In-TCP'
```

![Console Utilisateurs et ordinateurs Active Directory de l'École BODAINE](images/p02-aduc-arborescence.png){ loading=lazy }
/// caption
Arborescence Active Directory `ad.bodaine.fr` dans la console `dsa.msc` : unité d'organisation `Ecole_BODAINE`, ses huit sous-OU et les comptes initiaux du service IT.
///

---

## 4. Déployer le serveur métier Linux `SRV-METIER-01`

🐧 **`SRV-METIER-01`** simule le serveur Debian interne hébergeant les fichiers sensibles de la Scolarité et des RH, avec une configuration SSH volontairement vulnérable avant la partie 7.

1. Créer la VM : `2 vCPU`, `2 Go RAM` (minimal : `1 vCPU`, `1 Go`), disque `20 Go`, **1 carte réseau** sur **`SECUAD-LAN`**.
2. Installer **Debian 13** (`netinst`, sans environnement graphique, cocher uniquement **Serveur SSH** et **Utilitaires usuels du système**), nom d'hôte **`SRV-METIER-01`**, utilisateur **`adminlab`** (`TutoSecuAD-Lab!`), mot de passe `root` volontairement faible : **`soleil123`**.
3. Configurer l'adresse IP statique **`192.168.20.20/24`**, passerelle **`192.168.20.254`**, DNS **`192.168.20.10`** dans `/etc/network/interfaces` (ou `systemd-networkd` selon votre installation), puis préparer le jeu de données métier et exposer volontairement SSH en `root` :

```bash
# Ajouter adminlab au groupe sudo
su -c "apt-get update && apt-get install -y sudo && usermod -aG sudo adminlab"

# Autoriser temporairement la connexion SSH root par mot de passe (sera corrigé en partie 7)
sudo tee /etc/ssh/sshd_config.d/00-initial-lab.conf >/dev/null << 'EOF'
PermitRootLogin yes
PasswordAuthentication yes
EOF
sudo systemctl restart ssh

# Créer un jeu de données fictives Scolarité / RH
sudo mkdir -p /srv/scolarite-rh
sudo tee /srv/scolarite-rh/personnel_confidentiel.csv >/dev/null << 'EOF'
matricule;nom;prenom;service;statut
EB-001;Bodaine;Nicolas;IT;Titulaire
EB-002;Moreau;Claire;IT;Titulaire
EB-003;Laurent;Sophie;RH;Titulaire
EB-004;Dubois;Marc;RH;Titulaire
EB-005;Khelifi;Nadia;RD;Titulaire
EB-006;Mercier;Julien;RD;Titulaire
EB-007;Martin;Lucas;Temporaires;Contrat court
EOF
```

---

## 5. Installer `PC01` et le joindre au domaine `ad.bodaine.fr`

💻 **`PC01`** représente un poste de travail classique sous Windows 11 Professionnel.

1. Créer la VM : `2 vCPU`, `4 Go RAM` (minimal : `3 Go`), disque `50 Go`, firmware **UEFI + TPM 2.0**, **1 carte réseau** sur **`SECUAD-LAN`** (DHCP).
2. Installer **Windows 11 Professionnel** en français avec un compte local initial **`adminlab`** (`TutoSecuAD-Lab!`) et le nom d'ordinateur **`PC01`**.
3. Ouvrir PowerShell en tant qu'administrateur, vérifier le bail DHCP attribué par `SRV-DC-01`, puis joindre le domaine :

```powershell
# Vérifier le bail DHCP (192.168.20.100-199) et le DNS 192.168.20.10
ipconfig /renew
ipconfig /all

# Joindre le domaine ad.bodaine.fr et redémarrer
$cred = Get-Credential 'BODAINE\Administrateur'   # Mot de passe : P@ssword1
Add-Computer -DomainName 'ad.bodaine.fr' -Credential $cred -Restart -Force
```

!!! tip "Vérifier le résultat sur le contrôleur de domaine"
    Sur `SRV-DC-01`, la commande `Get-ADComputer -Filter * | Format-Table Name, DNSHostName, DistinguishedName -AutoSize` doit désormais lister **`SRV-DC-01`** et **`PC01`** (`CN=PC01,CN=Computers,DC=ad,DC=bodaine,DC=fr`).

---

## 6. Préparer le poste d'audit `KALI-01`

🐉 **`KALI-01`** simule un poste connecté au réseau interne (parties 3 à 5), puis le poste externe du prestataire (partie 9).

1. Créer la VM : `2 vCPU`, `4 Go RAM` (minimal : `2 Go`), disque `25 Go`, **1 carte réseau** initialement en NAT pour installer/mettre à jour les paquets, puis basculée sur **`SECUAD-LAN`** avec l'IP statique **`192.168.20.50/24`** (passerelle `192.168.20.254`, DNS `192.168.20.10`).
2. Compte utilisateur : **`adminlab`** / **`TutoSecuAD-Lab!`**.
3. Vérifier la présence des outils nécessaires et décompresser la liste de mots de passe `rockyou.txt` :

```bash
sudo apt-get update
sudo apt-get install -y responder hashcat netexec evil-winrm wordlists smbclient ldap-utils wireguard-tools
sudo gzip -dkf /usr/share/wordlists/rockyou.txt.gz

# Vérifier les versions installées
responder --version
hashcat --version
nxc --version
```

---

## 7. Vérification globale de fin de partie

Avant de passer à la partie 3, contrôler les cinq points suivants :

| Test | Machine source | Commande | Résultat attendu |
|---|---|---|---|
| Connectivité interne vers le DC | `PC01` et `KALI-01` | `ping 192.168.20.10` | Réponses ICMP sans perte |
| Résolution DNS interne | `PC01` | `nslookup srv-dc-01.ad.bodaine.fr` | Retourne `192.168.20.10` |
| Sortie Internet via `FW-BODAINE` | `SRV-DC-01` | `ping 1.1.1.1` | Réponses ICMP (NAT actif) |
| Connexion SSH initiale | `KALI-01` | `ssh root@192.168.20.20` | Accès autorisé avec `soleil123` (faille volontaire) |
| Appartenance au domaine | `PC01` | `(Get-CimInstance Win32_ComputerSystem).Domain` | Affiche `ad.bodaine.fr` |

🛟 **Instantané conseillé — `01-lab-initial`** : éteindre proprement les machines Windows UEFI (`SRV-DC-01`, `PC01`) et prendre un instantané nommé **`01-lab-initial`** sur `FW-BODAINE`, `SRV-DC-01`, `SRV-METIER-01`, `PC01` et `KALI-01`.

---

## Questions de révision

1. **Pourquoi faut-il impérativement désactiver le serveur DHCP de l'hyperviseur et de pfSense sur le réseau `SECUAD-LAN` ?**

    ??? success "Réponse"
        Pour deux raisons : d'abord, dans un domaine Active Directory, les postes doivent recevoir **`192.168.20.10`** (`SRV-DC-01`) comme serveur DNS afin de résoudre les enregistrements SRV (`_ldap._tcp`, `_kerberos._tcp`) indispensables à la jonction et à l'authentification ; un second serveur DHCP distribuerait une mauvaise configuration DNS ou passerelle. Ensuite, sous **VMware Workstation**, le serveur DHCP virtuel s'attribue automatiquement la dernière adresse du réseau (`.254`), ce qui provoque un **conflit d'adresse IP** avec la passerelle LAN (`192.168.20.254`) et la passerelle DMZ (`172.16.20.254`) de `FW-BODAINE`.

2. **Pourquoi décocher *Block private networks and loopback addresses* sur l'interface WAN de pfSense dans ce laboratoire ?**

    ??? success "Réponse"
        En laboratoire, l'interface WAN de `FW-BODAINE` se trouve dans un réseau privé RFC 1918 (`192.168.8.0/24`). Si cette case reste cochée, pfSense bloque le trafic entrant provenant du réseau WAN privé, ce qui empêchera notamment le poste externe d'établir le tunnel VPN WireGuard en partie 9.

3. **Quel est l'intérêt de créer dès cette partie le compte `svc-guacamole` sans aucun privilège d'administration ?**

    ??? success "Réponse"
        Le principe du moindre privilège interdit de renseigner un compte `Admins du domaine` dans la configuration d'un service exposé en DMZ. Un compte dédié en lecture seule suffit pour interroger l'annuaire LDAP et vérifier les mots de passe des utilisateurs lors de leur connexion au bastion.

---

[← Partie 1 : Comprendre la sécurité AD et le scénario](01-comprendre-securite-ad-et-scenario.md) · [Accueil du parcours](index.md) · [Partie 3 : Reproduire l'attaque LLMNR / NetNTLMv2 →](03-reproduire-attaque-llmnr-ntlmv2.md)
