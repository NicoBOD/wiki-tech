---
title: "Installer et configurer Veeam ONE 13.2 (Hyper-V et VBR)"
date: 2026-12-02
author: Nicolas BODAINE
tags:
  - sauvegarde
  - supervision
  - veeam
  - veeam-one
  - hyper-v
  - travaux-pratiques
difficulty: débutant
os: Veeam ONE 13.2, Windows Server 2025, Veeam Backup & Replication 13.1
status: publié
---

# Installer et configurer Veeam ONE 13.2

!!! abstract "Résumé"
    Ce travail pratique prépare les deux machines virtuelles dédiées à la supervision (**`veeam-one`** en `.56` et l'hôte Hyper-V **`srv-hyperv`** en `.57`, hébergeant deux mini-VM Linux), installe **Veeam ONE 13.2** en déploiement tout-en-un (*All-in-One*) avec SQL Server Express et PostgreSQL, puis raccorde l'hôte **Microsoft Hyper-V** et l'appliance **Veeam Backup & Replication 13.1** (y compris la validation par le *Security Officer*).

    À la fin de la partie, l'interface web **Veeam ONE Web Client** (en français) et le client Windows **Veeam ONE Client** supervisent l'hôte Hyper-V et ses deux machines virtuelles en temps réel.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant |
| Durée estimée | 2 h 00 (dont ~20 à 25 min d'installation automatisée) |
| Version décrite | Veeam ONE **13.2** (build 13.2.0.8221) sur Windows Server 2025 |
| Place dans le parcours | Partie 9 sur 12 du parcours [Veeam Backup & Replication et Veeam ONE](index.md) |
| Machines allumées (PC 16 Go) | `pfsense-19`, `veeam-one`, puis `srv-hyperv` (et `vbr` séparément pour l'étape 5) |
| Dernière mise à jour | 2026-12-02 |

---

## 1. Configuration système requise et stratégie pour un PC de 16 Go

Avant de créer les machines virtuelles, il faut distinguer les **prérequis officiels de production** (publiés par Veeam) du **dimensionnement léger** adapté à un PC portable de 16 Go de mémoire vive.

### 1.1 Prérequis officiels de Veeam ONE 13.2 (déploiement All-in-One)

| Ressource | Minimum officiel Veeam | Recommandé (production) | Profil lab confortable | Profil lab léger (PC 16 Go) |
|---|---|---|---|---|
| **Système d'exploitation** | Windows Server 2019 / 2022 / 2025 (64 bits), Windows 10 (21H2/22H2) ou Windows 11 (23H2+) | Windows Server 2022 ou 2025 | Windows Server 2025 FR | Windows Server 2025 FR |
| **Processeur** | 4 cœurs x86-64 | 4 à 8 cœurs | 4 vCPU | 2 vCPU |
| **Mémoire vive (RAM)** | **8 Go** | **16 Go** | **8 Go** | **6 Go** |
| **Disque dur** | 50 Go libres (hors bases volumineuses) | SSD dédié + espace bases | 80 Go dynamiques (SSD) | 80 Go dynamiques (SSD) |
| **Bases de données** | SQL Server 2017–2025 + PostgreSQL (tous deux inclus dans l'ISO) | SQL Server Standard + PostgreSQL dédié | SQL Express 2017 + PostgreSQL 17.12 (inclus) | SQL Express 2017 + PostgreSQL 17.12 (inclus) |

![Topologie du lab Veeam étendu avec veeam-one en .56 et srv-hyperv en .57 hébergeant vm-app et vm-web](images/08-veeam-one/schema-topologie-lab-veeam-one.svg){ loading=lazy }
/// caption
Les deux nouvelles VM se branchent sur le même LAN 192.168.19.0/24 que l'appliance VBR.
///

### 1.2 Organiser la mémoire sur un PC de 16 Go

Pour travailler confortablement sur un PC disposant de **16 Go de RAM maximum**, il est inutile d'allumer toutes les machines en même temps :

- **Supervision Hyper-V (parties 9 à 12)** : allumer uniquement `pfsense-19` (1 Go) + `veeam-one` (6 Go) + `srv-hyperv` (3 Go, hébergeant une ou deux mini-VM Alpine de 512 Mo), soit **10 Go au total**.
- **Raccordement de l'appliance `vbr` (section 5)** : éteindre temporairement `srv-hyperv` (qui libère 3 Go) avant de démarrer `vbr` (8 Go en profil minimal), ou ne garder que `pfsense-19` + `veeam-one` + `vbr`. Les autres VM (`srv-fichiers`, `srv-debian`) restent éteintes.

---

## 2. Préparer les machines virtuelles du lab

### 2.1 Créer la VM `veeam-one` (`192.168.19.56`)

🖥️ **Sur le PC hôte**, créer une machine virtuelle Windows Server 2025 Standard (Expérience de bureau, français) nommée `veeam-one`, branchée sur le réseau LAN `192.168.19.0/24` :

=== "VMware Workstation"

    1. **File > New Virtual Machine > Custom**.
    2. Choisir l'ISO **Windows Server 2025** en français, nom `veeam-one`, firmware **UEFI**.
    3. Ressources : **4 vCPU / 8 Go de RAM** (ou **2 vCPU / 6 Go** sur un PC de 16 Go), disque **80 Go** (dynamique, NVMe ou SATA).
    4. Carte réseau : **Custom > VMnet19** (Host-only, `192.168.19.0/24`).

=== "VirtualBox"

    1. **Nouvelle** : nom `veeam-one`, type *Microsoft Windows*, version *Windows 2025 (64-bit)*.
    2. **Système** : cocher **Activer EFI**, mémoire **8192 Mo** (ou **6144 Mo** sur PC 16 Go), **4 processeurs** (ou **2**).
    3. Disque dur VDI dynamique de **80 Go**.
    4. **Réseau** : **Réseau privé hôte** (*Host-only*, `192.168.19.0/24`).

=== "Proxmox VE"

    1. **Create VM** : nom `veeam-one`, OS *Microsoft Windows 11/2022/2025*, machine **q35**, BIOS **OVMF (UEFI)** avec disque EFI.
    2. Disque : **80 Go** (SATA ou VirtIO SCSI avec l'ISO `virtio-win`), CPU **4 cœurs** (type `host`), RAM **8192 MiB** (ou **6144 MiB**).
    3. Réseau : pont **`vmbr19`**, modèle Intel E1000E (ou VirtIO).

=== "KVM / virt-manager"

    1. Nouvelle VM depuis l'ISO **Windows Server 2025 FR**, OS `win2k25`, firmware **UEFI**, CPU **`host-passthrough`**.
    2. **4 vCPU / 8192 MiB** (ou **2 vCPU / 6144 MiB**), disque `qcow2` de **80 Go** sur bus SATA.
    3. Réseau : **`PFSENSE-LAN-19`**, modèle **`e1000e`**.

🪟 **Sur `veeam-one`**, une fois Windows Server 2025 installé avec le mot de passe `Popopo222@@@` pour `Administrateur`, ouvrir **Windows PowerShell** en administrateur et configurer le nom, l'adresse IP, la résolution locale (`hosts`) et le profil réseau privé :

```powershell title="Configuration initiale de veeam-one (PowerShell Administrateur)"
# 1. Renommer la machine
Rename-Computer -NewName "VEEAM-ONE" -ErrorAction SilentlyContinue

# 2. Configurer l'adresse IP fixe 192.168.19.56/24
$nic = Get-NetAdapter | Where-Object Status -eq 'Up' | Select-Object -First 1
New-NetIPAddress -InterfaceIndex $nic.ifIndex -IPAddress 192.168.19.56 -PrefixLength 24 -DefaultGateway 192.168.19.21
Set-DnsClientServerAddress -InterfaceIndex $nic.ifIndex -ServerAddresses 192.168.19.21,1.1.1.1
Get-NetConnectionProfile | Set-NetConnectionProfile -NetworkCategory Private
Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In

# 3. Déclarer les machines du lab dans le fichier hosts
@"
192.168.19.55 vbr veeam-vbr
192.168.19.56 veeam-one
192.168.19.57 srv-hyperv veeam-hyperv
192.168.19.22 srv-fichiers
192.168.19.170 srv-debian
"@ | Add-Content -Path C:\Windows\System32\drivers\etc\hosts -Encoding ASCII

# 4. Redémarrer impérativement pour appliquer le nom VEEAM-ONE avant d'installer SQL Server et Veeam ONE
Restart-Computer
```

### 2.2 Créer l'hôte Hyper-V imbriqué `srv-hyperv` (`192.168.19.57`)

Pour pratiquer réellement la supervision d'un hyperviseur, on crée une seconde VM Windows Server 2025 sur laquelle on active le rôle **Hyper-V** (en **virtualisation imbriquée**).

🖥️ **Sur le PC hôte**, créer `srv-hyperv` (Windows Server 2025 FR, **2 à 4 vCPU**, **4 Go de RAM** — ou **3 Go** sur un PC de 16 Go — disque **60 Go**, réseau `192.168.19.0/24`) en activant impérativement la **virtualisation imbriquée** (*Nested Virtualization*) :

=== "VMware Workstation"

    Dans **VM Settings > Processors**, cocher **Virtualize Intel VT-x/EPT or AMD-V/RVI** avant le premier démarrage.

=== "VirtualBox"

    Dans **Configuration > Système > Processeur**, cocher **Activer VT-x/AMD-V imbriqué**. (Si la case est grisée, activer depuis un terminal : `VBoxManage modifyvm "srv-hyperv" --nested-hw-virt on`.)

=== "Proxmox VE"

    Dans **Hardware > Processors**, choisir le type de CPU **`host`** (qui expose les instructions VT-x/AMD-V à la VM invitée ; la virtualisation imbriquée doit être active sur le nœud Proxmox).

=== "KVM / virt-manager"

    Dans **CPUs**, sélectionner **`host-passthrough`** (ou cocher *Copy host CPU configuration* avec les drapeaux `vmx`/`svm`). Vérifier sur l'hôte Linux que `/sys/module/kvm_intel/parameters/nested` (ou `kvm_amd`) contient `Y` ou `1`.

🪟 **Sur `srv-hyperv`**, une fois Windows Server 2025 installé (mot de passe `Administrateur` : `Popopo222@@@`), exécuter dans PowerShell Administrateur :

```powershell title="Réseau, pare-feu WMI/Perf et installation du rôle Hyper-V sur srv-hyperv"
# 1. Nom, IP fixe 192.168.19.57/24 et profil privé
Rename-Computer -NewName "SRV-HYPERV" -ErrorAction SilentlyContinue
$nic = Get-NetAdapter | Where-Object Status -eq 'Up' | Select-Object -First 1
New-NetIPAddress -InterfaceIndex $nic.ifIndex -IPAddress 192.168.19.57 -PrefixLength 24 -DefaultGateway 192.168.19.21
Set-DnsClientServerAddress -InterfaceIndex $nic.ifIndex -ServerAddresses 192.168.19.21,1.1.1.1
Get-NetConnectionProfile | Set-NetConnectionProfile -NetworkCategory Private
Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In

# 2. Prérequis indispensables pour la supervision à distance par Veeam ONE (WMI, Perf, EventLog)
Set-ItemProperty -Path 'HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System' -Name LocalAccountTokenFilterPolicy -Value 1 -Type DWord
Set-Service RemoteRegistry -StartupType Automatic
Start-Service RemoteRegistry
Get-NetFirewallRule | Where-Object {
  $_.Name -match "PerfLogsAlerts|RemoteEventLog|WMI|FPS-SMB|RemoteSvcAdmin"
} | Enable-NetFirewallRule -ErrorAction SilentlyContinue

# 3. Vérifier que la virtualisation imbriquée est bien exposée (doit retourner True pour chaque cœur)
(Get-CimInstance Win32_Processor).VirtualizationFirmwareEnabled
```

Si la commande retourne bien **`True`**, lancer l'installation du rôle Hyper-V et de ses outils (la machine redémarre automatiquement deux fois pour activer l'hyperviseur) :

```powershell title="Installer le rôle Hyper-V sur srv-hyperv"
Install-WindowsFeature -Name Hyper-V -IncludeManagementTools -Restart
```

!!! warning "Pourquoi activer `RemoteRegistry`, `LocalAccountTokenFilterPolicy` et les règles WMI ?"
    Sur un hôte Windows Server autonome (hors domaine Active Directory), deux blocages surviennent systématiquement si l'on saute ces commandes :

    - Sans `LocalAccountTokenFilterPolicy = 1`, Windows filtre le jeton administrateur du compte local à distance et refuse la connexion WMI.
    - Sans le service **`RemoteRegistry`** démarré ni les règles de pare-feu **Journaux et alertes de performance** (`PerfLogsAlerts`) et **Gestion à distance des journaux d'événements** (`RemoteEventLog`), Veeam ONE ajoute bien l'hôte, mais déclenche aussitôt deux erreurs : *Performance data collection failure* et *Events data collection failure*.

### 2.3 Créer deux mini-VM imbriquées (`vm-app` et `vm-web`) dans Hyper-V

🪟 **Sur `srv-hyperv`**, après les redémarrages, créer d'abord les dossiers `C:\HyperV\ISO` et `C:\HyperV\VMs`, puis télécharger l'ISO légère **Alpine Linux Virt** (~60 Mo, sur [alpinelinux.org](https://alpinelinux.org/downloads/) depuis Edge sur `srv-hyperv` ou en la copiant depuis le PC hôte) et la placer sous le nom **`C:\HyperV\ISO\alpine-virt.iso`** :

```powershell title="Préparer les dossiers Hyper-V"
New-Item -ItemType Directory -Force -Path C:\HyperV\ISO,C:\HyperV\VMs | Out-Null
```

Une fois `C:\HyperV\ISO\alpine-virt.iso` présent, créer le commutateur virtuel interne et les deux mini-VM de 512 Mo chacune (elles démarrent directement sur l'ISO en mémoire, sans installation sur disque) :

```powershell title="Créer le commutateur Hyper-V et deux mini-VM supervisées"
New-VMSwitch -Name "vSwitch-LAN" -SwitchType Internal

foreach ($vm in @("vm-app", "vm-web")) {
  New-VM -Name $vm -MemoryStartupBytes 512MB -Generation 2 `
    -NewVHDPath "C:\HyperV\VMs\$vm.vhdx" -NewVHDSizeBytes 2GB `
    -Path "C:\HyperV\VMs" -SwitchName "vSwitch-LAN"
  Set-VMProcessor -VMName $vm -Count 1
  Set-VMMemory -VMName $vm -DynamicMemoryEnabled $false
  Set-VMFirmware -VMName $vm -EnableSecureBoot Off
  Add-VMDvdDrive -VMName $vm -Path "C:\HyperV\ISO\alpine-virt.iso"
  Set-VMFirmware -VMName $vm -FirstBootDevice (Get-VMDvdDrive -VMName $vm)
  Start-VM -Name $vm
}

# Vérifier que les deux VM tournent
Get-VM | Format-Table Name,State,ProcessorCount,MemoryAssigned,Uptime -AutoSize
```

Sortie attendue sur `srv-hyperv` :

```text
Name   State   ProcessorCount MemoryAssigned Uptime
----   -----   -------------- -------------- ------
vm-app Running              1      536870912 00:00:15.4120000
vm-web Running              1      536870912 00:00:03.3120000
```

!!! success "Prendre l'instantané `01-windows-pret` (🛟)"
    Prendre dès maintenant un instantané **`01-windows-pret`** sur `veeam-one` (avant l'installation de Veeam ONE) et **`01-hyperv-pret`** sur `srv-hyperv`.

---

## 3. Installer Veeam ONE 13.2 (installation rapide + mode de collecte)

🖥️ **Sur le PC hôte**, monter l'image ISO **`VeeamONE_13.2.0.8221_20261126.iso`** (4,9 Go) dans le lecteur DVD virtuel de `veeam-one`.

🪟 **Sur `veeam-one`**, ouvrir l'Explorateur de fichiers, accéder au lecteur `D:` et lancer **`Setup.exe`**.

### 3.1 Écran d'accueil, licence et compte de service

1. Sur l'écran de bienvenue **Veeam ONE — Version: 13**, cliquer sur **INSTALL**.

    ![Écran d'accueil du programme d'installation de Veeam ONE 13 avec le bouton vert INSTALL](images/09-installation/01-lanceur-veeam-one.png){ loading=lazy }
    /// caption
    Lanceur principal de Veeam ONE 13.2.
    ///

2. Choisir **Install Veeam ONE** (la seconde option *Install Veeam ONE Client* sert uniquement à déployer le client lourd sur un autre poste administrateur).

    ![Choix entre Install Veeam ONE et Install Veeam ONE Client](images/09-installation/02-choix-composant.png){ loading=lazy }
    /// caption
    Sélectionner Install Veeam ONE pour installer la plateforme complète sur le serveur.
    ///

3. Lire le contrat de licence (**License Agreement**) puis cliquer sur **I Accept**.

    ![Écran License Agreement de Veeam ONE avec le bouton I Accept](images/09-installation/03-contrat-licence.png){ loading=lazy }
    /// caption
    Acceptation des accords de licence Veeam et des composants tiers.
    ///

4. À l'étape **License**, ne fournir aucun fichier `.lic` : l'assistant indique automatiquement **`Community edition, 10 instances, limited functionality & personal use only`**. Cliquer sur **Next**. (Si une licence d'évaluation 30 jours est disponible, il est possible de la charger ici via **Browse to local license file**.)

    ![Écran License montrant le mode Community edition par défaut sans fichier de licence](images/09-installation/04-licence-community.png){ loading=lazy }
    /// caption
    Sans fichier de licence, Veeam ONE démarre automatiquement en Community Edition (10 instances).
    ///

5. À l'étape **Service Account**, conserver le compte administrateur local `VEEAM-ONE\Administrateur`, saisir le mot de passe `Popopo222@@@`, puis cliquer sur **Next**.

    ![Écran Service Account avec VEEAM-ONE\Administrateur et le champ mot de passe](images/09-installation/05-compte-service.png){ loading=lazy }
    /// caption
    Compte de service utilisé par les services Windows de Veeam ONE et pour l'accès aux bases de données locales.
    ///

6. L'étape **System Configuration Check** vérifie les prérequis système et **active automatiquement** les fonctionnalités Windows manquantes (IIS, modules .NET 10, *Application Request Routing*, *URL Rewrite*). Patienter 2 à 4 minutes jusqu'à l'écran **Ready to Install**.

### 3.2 Attention au piège du mode de collecte par défaut !

Une fois arrivé sur **Ready to Install**, **ne pas cliquer tout de suite sur Install** : observer attentivement la ligne **`Data collection mode`** !

![Écran Ready to Install par défaut montrant Data collection mode réglé sur Backup data only](images/09-installation/06-ready-defaut-piege.png){ loading=lazy }
/// caption
Par défaut en version 13.2, l'installation rapide choisit « Backup data only », qui désactive la collecte de performance des hyperviseurs.
///

!!! warning "Point critique : changer le mode de collecte avant d'installer"
    Par défaut, l'installation rapide de Veeam ONE 13.2 active le mode **`Backup data only`** (collecte des serveurs VBR uniquement). Avec ce réglage, impossible de collecter les courbes de performance de l'hôte Hyper-V ou VMware.

Cliquer sur **Customize Settings** en bas à gauche pour vérifier les bases de données, les ports et surtout corriger le mode de collecte :

1. **Components** : laisser les trois composants cochés (*Veeam ONE Server*, *Veeam ONE Web Services*, *Veeam ONE Client*) → **Next**.
2. **Monitoring Database** : laisser **Install new instance of SQL Server (`localhost\VEEAMSQL2017`)**, base `VeeamONE` → **Next**.

    ![Écran Monitoring Database proposant l'installation locale de SQL Server Express VEEAMSQL2017](images/09-installation/07-base-sql-server.png){ loading=lazy }
    /// caption
    Base principale Microsoft SQL Server (configuration, alarmes et métriques).
    ///

3. **Reporting Database** : laisser **Install new instance** de **PostgreSQL** (`VEEAM-ONE:5432`, base `VeeamONEWarehouse`) → **Next**.

    ![Écran Reporting Database proposant l'installation locale de PostgreSQL sur le port 5432](images/09-installation/08-base-postgresql.png){ loading=lazy }
    /// caption
    Base PostgreSQL 17 dédiée au moteur de rapports HTML5 de la version 13.
    ///

4. **Data Locations** : conserver les chemins par défaut (`C:\Program Files\Veeam\Veeam ONE` et `C:\PerfCache`) → **Next**.
5. **Data Collection Mode** : sélectionner la **deuxième option**, **`Veeam backup data and virtual infrastructure performance monitoring`**, puis cliquer sur **Next**.

    ![Écran Data Collection Mode avec la deuxième option sélectionnée pour la supervision virtuelle et sauvegarde](images/09-installation/09-mode-collecte-donnees.png){ loading=lazy }
    /// caption
    Sélection indispensable pour superviser les performances d'Hyper-V et de VMware en plus de VBR.
    ///

6. **Port Configuration** : vérifier les ports par défaut (**2714** Monitoring, **2742** Reporting, **2741** Web API, **1239** Website HTTPS, **2805** Analytics, **2743** Caching) et le certificat autosigné → **Next**.

    ![Écran Port Configuration listant les six ports TCP et la génération du certificat autosigné](images/09-installation/10-configuration-ports.png){ loading=lazy }
    /// caption
    Les ports par défaut et le certificat autosigné conviennent pour le lab.
    ///

7. De retour sur **Ready to Install**, vérifier que la ligne affiche bien **`Data collection mode: Backup data and virtual infrastructure performance`**, puis cliquer sur **Install**.

![Écran Ready to Install corrigé avec Data collection mode sur Backup data and virtual infrastructure performance](images/09-installation/11-ready-virtual-infra.png){ loading=lazy }
/// caption
Récapitulatif vérifié : on peut lancer l'installation.
///

### 3.3 Suivi de l'installation et vérification des services

L'installation déroule **6 étapes** (installation de SQL Server Express 2017, PostgreSQL 17.12, Veeam ONE Client, Veeam ONE Server, Veeam ONE Web Services et finalisation). Compter **environ 20 à 25 minutes** sur un SSD.

À la fin, l'écran affiche **Successfully installed** et deux icônes apparaissent sur le bureau : **Veeam ONE Client** et **Veeam ONE Web Client**. Cliquer sur **FINISH**.

![Écran de fin d'installation Successfully installed et icônes Veeam ONE Client et Web Client sur le bureau](images/09-installation/12-installation-terminee.png){ loading=lazy }
/// caption
Installation terminée avec succès ; les deux interfaces (client lourd et client web) sont prêtes.
///

!!! success "Prendre l'instantané `02-veeam-one-installe` (🛟)"
    Éjecter l'ISO de Veeam ONE et prendre l'instantané **`02-veeam-one-installe`** sur `veeam-one`.

---

## 4. Configuration initiale : Web Client en français et ajout d'Hyper-V

### 4.1 Se connecter au Veeam ONE Web Client en français

🌐 **Dans un navigateur** (Edge sur `veeam-one` ou le navigateur du PC hôte), ouvrir **`https://veeam-one:1239`** (ou `https://192.168.19.56:1239`) et accepter l'avertissement de certificat autosigné.

!!! tip "Nom d'hôte recommandé pour l'aperçu des rapports"
    Pour que l'aperçu HTML5 des rapports fonctionne depuis le PC hôte sans erreur DNS, ajouter `192.168.19.56 veeam-one` dans le fichier `hosts` du PC hôte (ou utiliser directement Microsoft Edge à l'intérieur de `veeam-one`).

1. En bas de la page de connexion, cliquer sur **English** et choisir **Français** : toute l'interface web passe en français.
2. Saisir **`VEEAM-ONE\Administrateur`** et **`Popopo222@@@`**, puis cliquer sur **Se connecter**.

    ![Page de connexion du Veeam ONE Web Client passée en français](images/09-installation/13-web-client-connexion-fr.png){ loading=lazy }
    /// caption
    Le Veeam ONE Web Client 13.2 propose nativement le français dès l'écran de connexion.
    ///

3. Valider la fenêtre *Proactive Support* (**OK**) et passer le tour de bienvenue (**Ignorer**).
4. L'écran d'accueil indique *L'infrastructure est manquante* : cliquer sur **Ajouter des sources de données**.

![Fenêtre Ajouter un serveur listant Veeam Backup & Replication, M365, VMware vSphere, Cloud Director et Microsoft Hyper-V](images/09-installation/14-ajouter-un-serveur.png){ loading=lazy }
/// caption
Assistant d'ajout de sources de données dans Configuration > Collecte de données.
///

### 4.2 Connecter l'hôte Microsoft Hyper-V (`srv-hyperv`)

1. Dans la fenêtre **Ajouter un serveur**, cliquer sur **Microsoft Hyper-V**.
2. À l'étape **Connexion** :
    - **Nom DNS ou adresse IP du serveur** : `srv-hyperv` (ou `192.168.19.57`) ;
    - **Type de serveur** : sélectionner **`Hôte Hyper-V`** (ne pas laisser *Serveur SCVMM* par défaut !).
    - Cliquer sur **Suivant**.

     ![Étape Connexion de l'ajout Microsoft Hyper-V avec srv-hyperv et Hôte Hyper-V sélectionnés](images/09-installation/15-ajout-hyperv-connexion.png){ loading=lazy }
     /// caption
     Sélectionner impérativement « Hôte Hyper-V » pour un serveur autonome.
     ///

3. À l'étape **Informations d'identification**, cliquer sur **+ Ajouter des informations d'identification** → **Compte standard** → **Suivant**, puis saisir :
    - **Nom d'utilisateur** : `SRV-HYPERV\Administrateur` ;
    - **Mot de passe** : `Popopo222@@@` ;
    - Cliquer sur **Terminer**, vérifier que le compte est sélectionné dans la liste déroulante, puis cliquer sur **Suivant**.

     ![Étape Informations d'identification avec le compte local SRV-HYPERV\Administrateur sélectionné](images/09-installation/16-ajout-hyperv-identifiants.png){ loading=lazy }
     /// caption
     En hors-domaine, toujours préfixer le compte local par le nom de la machine distante (HÔTE\UTILISATEUR).
     ///

4. À l'étape **Récapitulatif**, cliquer sur **Terminer**.
5. Ouvrir l'onglet **Infrastructure virtuelle** : après quelques secondes de traitement, `srv-hyperv` passe au statut vert **Sain**.

![Onglet Infrastructure virtuelle affichant srv-hyperv (Hôte Hyper-V) au statut vert Sain](images/09-installation/17-hyperv-sain.png){ loading=lazy }
/// caption
L'hôte Hyper-V est connecté et sain : Veeam ONE collecte son inventaire et ses performances.
///

---

## 5. Connecter l'appliance Veeam Backup & Replication 13.1 (`vbr`)

Si le lab des parties 3 à 6 est disponible, raccorder maintenant l'appliance **`vbr`** (`192.168.19.55`). Sur un PC de 16 Go, éteindre temporairement `srv-hyperv` avant de démarrer `vbr`.

### 5.1 Lancer l'ajout dans Veeam ONE

1. 🌐 **Dans le Veeam ONE Web Client**, ouvrir **Configuration** (icône engrenage en haut à droite) → **Collecte de données > Veeam Backup & Replication**, puis cliquer sur **Source de données > Ajouter un serveur > Veeam Backup & Replication**.
2. Saisir **`192.168.19.55`**, laisser **Serveur Veeam Backup & Replication**, **Installer Veeam Analytics Service**, **Autoriser Veeam Backup & Replication à afficher les données analytiques** et le port **443** cochés, puis cliquer sur **Suivant**.

    ![Étape Connexion de l'ajout VBR avec 192.168.19.55 et le port 443](images/09-installation/18-ajout-vbr-connexion.png){ loading=lazy }
    /// caption
    Veeam ONE 13.2 se connecte à l'appliance VBR 13.1 sur le port HTTPS 443.
    ///

3. À l'étape **Déploiement de Veeam Analytics Service**, ajouter les identifiants `veeamadmin` / `PoPoPo000@@@Lab`, cliquer sur **Suivant**, puis approuver le certificat autosigné (**Approuver et continuer**).

### 5.2 Autoriser le déploiement côté Security Officer (principe des quatre yeux)

Parce que la **Veeam Software Appliance 13.1** est durcie, elle refuse par défaut qu'un serveur externe installe des composants d'intégration et renvoie ce message :

![Message demandant de soumettre une demande dans la console Veeam Host Management Console](images/09-installation/19-vbr-erreur-host-management.png){ loading=lazy }
/// caption
Protection intégrée de l'appliance Linux : l'installation du Veeam Analytics Service exige une approbation dans Host Management.
///

C'est exactement le mécanisme des **quatre yeux** vu en partie 2 et en partie 3 :

1. 🌐 Ouvrir **Host Management** sur **`https://192.168.19.55:10443/`** et se connecter avec **`veeamadmin`** (`PoPoPo000@@@Lab` + code MFA).
2. Dans le menu de gauche, ouvrir **Integration > Backup Infrastructure**.
3. Dans la carte **Data Collection** (*Accept remote connections for the next 60 minutes*), cliquer sur **Submit Request** puis **OK** : le statut passe à **`Waiting for approval`**.

    ![Console Host Management de vbr avec la demande Data Collection en attente d'approbation](images/09-installation/20-vbr-hm-demande-data-collection.png){ loading=lazy }
    /// caption
    Demande d'autorisation temporaire (60 minutes) soumise par veeamadmin.
    ///

4. 🌐 Toujours dans **Host Management** (`https://192.168.19.55:10443/`), se déconnecter puis se connecter avec le compte **Security Officer** **`veeamso`** (`PoPoPo555@@@Lab` + code MFA).
5. Dans **Overview**, sélectionner la ligne *User veeamadmin requests integration components installation.* et cliquer sur **Approve**.

    ![Console Host Management sous le compte Security Officer veeamso prêt à approuver la demande](images/09-installation/21-vbr-hm-approbation-so.png){ loading=lazy }
    /// caption
    Approbation de la demande par le Security Officer (veeamso).
    ///

6. 🌐 Revenir dans l'assistant du **Veeam ONE Web Client** et cliquer sur **Suivant** puis **Terminer** : l'appliance `192.168.19.55` apparaît dans la liste et Veeam ONE téléverse le paquet *Veeam Analytics Service*.

![Onglet Veeam Backup & Replication montrant l'appliance Linux 192.168.19.55 en cours de déploiement du service Analytics](images/09-installation/22-vbr-ajoute-collecte.png){ loading=lazy }
/// caption
Déploiement du Veeam Analytics Service sur l'appliance Linux 192.168.19.55.
///

!!! warning "Deux points d'attention en production et en lab"
    - **Redémarrage des services VBR** : l'assistant prévient que le déploiement du *Veeam Analytics Service* sur une appliance VBR Linux peut redémarrer les services principaux de sauvegarde. En entreprise, réaliser cette opération en dehors des fenêtres de sauvegarde.
    - **Licence VBR active requise** : sur l'appliance Linux, l'installation du paquet *Veeam Analytics Service* passe par le composant *Veeam Updater*, qui exige une **licence d'essai ou commerciale active** sur VBR. Si la clé d'essai de 30 jours sur `vbr` est expirée, la tâche échoue avec le code `HTTP 403 : Product updates require an active maintenance contract` (et Veeam ONE génère aussitôt une alarme). Dès qu'une licence valide est réinstallée sur `vbr`, il suffit de relancer **Service Veeam Analytics > Installer**.

---

## 6. Vérifier son lab

!!! success "Vérifier son lab"
    🪟 **Sur `veeam-one`** (PowerShell Administrateur), vérifier que tous les services et ports de Veeam ONE 13.2 sont actifs :

    ```powershell
    Get-Service VeeamDCS,VeeamRSS,VeeamCHS,VeeamOAS,postgresql-x64-17,"MSSQL`$VEEAMSQL2017" |
      Format-Table Name,Status -AutoSize
    Get-NetTCPConnection -LocalPort 1239,2714,2741,2742,2743,2805 -State Listen |
      Sort-Object LocalPort | Format-Table LocalAddress,LocalPort,State -AutoSize
    ```

    Résultat attendu :

    ```text
    Name               Status
    ----               ------
    MSSQL$VEEAMSQL2017 Running
    postgresql-x64-17  Running
    VeeamCHS           Running
    VeeamDCS           Running
    VeeamOAS           Running
    VeeamRSS           Running

    LocalAddress LocalPort  State
    ------------ ---------  -----
    ::                1239 Listen
    ::                2714 Listen
    ::                2741 Listen
    ::                2742 Listen
    0.0.0.0           2743 Listen
    ::                2805 Listen
    ```

    🌐 Dans le Web Client (`https://veeam-one:1239`), vérifier sous **Configuration > Collecte de données > Infrastructure virtuelle** que `srv-hyperv` est au statut vert **Sain**.

!!! success "Prendre l'instantané `03-sources-connectees` (🛟)"
    Prendre l'instantané **`03-sources-connectees`** sur `veeam-one` et sur `srv-hyperv` : il permettra de recommencer toutes les manipulations de supervision, d'alarmes et de rapports des parties 10 à 12.

---

## 7. Questions de révision

1. Pourquoi ne faut-il **pas** cliquer immédiatement sur **Install** lors de l'écran *Ready to Install* de Veeam ONE 13.2 si l'on veut superviser Hyper-V ou VMware ?
2. Quels sont les deux moteurs de base de données installés automatiquement par l'assistant *All-in-One* ?
3. Pourquoi un hôte Windows Server autonome hors domaine renvoie-t-il les erreurs *Performance data collection failure* et *Events data collection failure* tant que l'on n'a pas préparé le système ?
4. Pourquoi l'ajout de l'appliance Linux `vbr` échoue-t-il au premier essai dans Veeam ONE, et quels deux comptes interviennent pour autoriser la connexion ?
5. Sur un PC portable de 16 Go de RAM, quelle combinaison de VM garder allumée pendant les TP de supervision Hyper-V ?

??? success "Corrigé"
    1. Parce que le réglage par défaut de la version 13.2 est **`Backup data only`**, qui désactive la collecte des performances des hyperviseurs. Il faut passer par **Customize Settings > Data Collection Mode** pour activer **`Veeam backup data and virtual infrastructure performance monitoring`**.
    2. **Microsoft SQL Server Express** (`localhost\VEEAMSQL2017`, base `VeeamONE`) pour le monitoring et la configuration, et **PostgreSQL 17** (`VEEAM-ONE:5432`, base `VeeamONEWarehouse`) pour le moteur de rapports HTML5.
    3. Parce que Veeam ONE interroge Hyper-V via WMI, les compteurs de performance distants et les journaux d'événements distants : il faut démarrer le service **`RemoteRegistry`**, activer les règles de pare-feu **PerfLogsAlerts / RemoteEventLog / WMI** et autoriser les jetons locaux distants (`LocalAccountTokenFilterPolicy = 1`).
    4. La **Veeam Software Appliance** durcie interdit l'installation de composants externes sans validation aux **quatre yeux** : `veeamadmin` soumet la demande *Data Collection* (60 minutes) dans **Host Management (`:10443`)**, puis le *Security Officer* **`veeamso`** l'approuve.
    5. `pfsense-19` (1 Go) + `veeam-one` (6 Go) + `srv-hyperv` (3 Go), soit **10 Go de RAM** alloués au total, en laissant `vbr`, `srv-fichiers` et `srv-debian` éteintes.

---

## Ressources

- [Installation de Veeam ONE 13.2 (Deployment Guide)](https://helpcenter.veeam.com/docs/one/deployment/install_typical.html) — étapes officielles et modes de collecte de données.
- [Prérequis pour ajouter un hôte Microsoft Hyper-V](https://helpcenter.veeam.com/docs/one/deployment/hyperv_permissions.html) — droits WMI, groupes locaux et pare-feu.
- [Connecter un serveur Veeam Backup & Replication](https://helpcenter.veeam.com/docs/one/deployment/connect_vbr.html) — déploiement du *Veeam Analytics Service*.

---

Partie précédente : [8. Découvrir Veeam ONE 13.2](08-decouvrir-veeam-one.md) · Partie suivante : [10. Superviser l'infrastructure, les performances et les alertes](10-superviser-performances-et-alertes.md)

*[IIS]: Internet Information Services
*[MFA]: Multi-Factor Authentication (authentification multifacteur)
*[SCVMM]: System Center Virtual Machine Manager
*[VBR]: Veeam Backup & Replication
*[WMI]: Windows Management Instrumentation
