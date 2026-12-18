---
title: "Partie 5 — Durcir le réseau et l'authentification Active Directory"
date: 2026-12-17
author: Nicolas BODAINE
tags:
  - active-directory
  - gpo
  - llmnr
  - smb-signing
  - durcissement
  - travaux-pratiques
difficulty: intermédiaire
os: Windows Server 2025, Windows 11, Kali Linux 2025.3
status: publié
---

# Partie 5 — Durcir le réseau et l'authentification Active Directory

!!! abstract "Objectifs de la partie"
    À la fin de cette partie, il sera possible de :

    - désactiver les protocoles de résolution de noms par diffusion **LLMNR**, **mDNS** et **NBT-NS** sur l'ensemble du domaine ;
    - interdire **LM** et **NTLMv1** au profit de **NTLMv2 uniquement** (`LmCompatibilityLevel = 5`) via les paramètres de sécurité GPO ;
    - rendre la **signature SMB (SMB Signing)** et les **chemins UNC durcis** (`SYSVOL`, `NETLOGON`) obligatoires ;
    - désactiver le **Spouleur d'impression** sur le contrôleur de domaine `SRV-DC-01` ;
    - démontrer par un contre-test réseau qu'aucune trame LLMNR, mDNS ou NBT-NS ne quitte plus `PC01`.

    **Durée estimée :** 2 h · **Type :** TP · **Machines allumées :** `FW-BODAINE`, `SRV-DC-01`, `PC01`, `KALI-01`

---

## 1. Créer la GPO de durcissement réseau et authentification

🪟 **Sur `SRV-DC-01`**, créer une stratégie de groupe dédiée **`GPO-Durcissement-Reseau-Auth`** liée à la racine du domaine (`DC=ad,DC=bodaine,DC=fr`). Elle couvre quatre contre-mesures complémentaires :

| Mesure | Clé de registre / Paramètre | Valeur | Effet |
|---|---|---|---|
| **Désactiver LLMNR** | `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient\EnableMulticast` | `0` (`DWORD`) | Coupe les requêtes UDP 5355 |
| **Désactiver mDNS** | `HKLM\SYSTEM\CurrentControlSet\Services\Dnscache\Parameters\EnableMDNS` | `0` (`DWORD`) | Coupe les requêtes UDP 5353 |
| **Refuser LM / NTLMv1** | `HKLM\SYSTEM\CurrentControlSet\Control\Lsa\LmCompatibilityLevel` | `5` (`DWORD`) | Envoie NTLMv2 uniquement, refuse LM et NTLM |
| **SMB Signing obligatoire** | `LanmanWorkstation\Parameters\RequireSecuritySignature` & `LanmanServer\Parameters\RequireSecuritySignature` | `1` (`DWORD`) | Empêche le relais NTLM vers SMB |
| **Hardened UNC Paths** | `HKLM\SOFTWARE\Policies\Microsoft\Windows\NetworkProvider\HardenedPaths` (`\\*\SYSVOL` et `\\*\NETLOGON`) | `RequireMutualAuthentication=1,RequireIntegrity=1` | Protège le chargement des GPO contre les attaques *man-in-the-middle* (règle PingCastle `A-HardenedPaths`) |

Exécuter en PowerShell (administrateur) sur `SRV-DC-01` :

```powershell
Import-Module ActiveDirectory, GroupPolicy

$domainDN = 'DC=ad,DC=bodaine,DC=fr'
$gpoName  = 'GPO-Durcissement-Reseau-Auth'

New-GPO -Name $gpoName | Out-Null
New-GPLink -Name $gpoName -Target $domainDN -LinkEnabled Yes | Out-Null

# 1. Désactiver LLMNR et mDNS
Set-GPRegistryValue -Name $gpoName `
    -Key 'HKLM\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient' `
    -ValueName 'EnableMulticast' -Type DWord -Value 0 | Out-Null
Set-GPRegistryValue -Name $gpoName `
    -Key 'HKLM\SYSTEM\CurrentControlSet\Services\Dnscache\Parameters' `
    -ValueName 'EnableMDNS' -Type DWord -Value 0 | Out-Null

# 2. Forcer NTLMv2 uniquement (niveau 5)
Set-GPRegistryValue -Name $gpoName `
    -Key 'HKLM\SYSTEM\CurrentControlSet\Control\Lsa' `
    -ValueName 'LmCompatibilityLevel' -Type DWord -Value 5 | Out-Null

# 3. SMB Signing obligatoire (client et serveur) + Hardened UNC Paths
Set-GPRegistryValue -Name $gpoName `
    -Key 'HKLM\SYSTEM\CurrentControlSet\Services\LanmanWorkstation\Parameters' `
    -ValueName 'RequireSecuritySignature' -Type DWord -Value 1 | Out-Null
Set-GPRegistryValue -Name $gpoName `
    -Key 'HKLM\SYSTEM\CurrentControlSet\Services\LanmanServer\Parameters' `
    -ValueName 'RequireSecuritySignature' -Type DWord -Value 1 | Out-Null
Set-GPRegistryValue -Name $gpoName `
    -Key 'HKLM\SOFTWARE\Policies\Microsoft\Windows\NetworkProvider\HardenedPaths' `
    -ValueName '\\*\SYSVOL' -Type String -Value 'RequireMutualAuthentication=1,RequireIntegrity=1' | Out-Null
Set-GPRegistryValue -Name $gpoName `
    -Key 'HKLM\SOFTWARE\Policies\Microsoft\Windows\NetworkProvider\HardenedPaths' `
    -ValueName '\\*\NETLOGON' -Type String -Value 'RequireMutualAuthentication=1,RequireIntegrity=1' | Out-Null

# Appliquer immédiatement SMB Signing sur SRV-DC-01
Set-SmbServerConfiguration -RequireSecuritySignature $true -Force
Set-SmbClientConfiguration -RequireSecuritySignature $true -Force
```

!!! warning "Point important pour PingCastle (`S-OldNtlm`)"
    Pour que la stratégie de sécurité soit également reconnue par l'analyseur de stratégies de sécurité de PingCastle (`GptTmpl.inf`), il faut définir le paramètre dans la console **Gestion des stratégies de groupe (`gpmc.msc`)** sur **`Default Domain Policy`** :

    *Configuration ordinateur > Stratégies > Paramètres Windows > Paramètres de sécurité > Stratégies locales > Options de sécurité* → **Sécurité réseau : niveau d'authentification LAN Manager** → **Envoyer uniquement la réponse NTLMv2. Refuser LM et NTLM**.

---

## 2. Désactiver NBT-NS (NetBIOS sur TCP/IP) par DHCP

Couper uniquement LLMNR et mDNS ne suffit pas : Windows bascule alors sur **NBT-NS (UDP 137)**, qui diffuse également en clair sur le LAN. Pour désactiver NetBIOS sur tous les postes en DHCP, Microsoft fournit l'**option vendeur `001`** (valeur `0x2` = *Désactiver NetBIOS sur TCP/IP*).

!!! warning "Piège classique sous Windows 10 / 11 : choisir la classe `MSFT 5.0`"
    Sur un serveur DHCP Windows Server en français, trois classes vendeur Microsoft existent (`Options Microsoft`, `Options Microsoft Windows 98`, `Options Microsoft Windows 2000`). Or les postes **Windows 10 et Windows 11** s'annoncent toujours avec l'identifiant vendeur **`MSFT 5.0`**, qui correspond à **`Options Microsoft Windows 2000`** (`Microsoft Windows 2000 Options` en anglais).

    Configurer l'option `001` uniquement sur `Options Microsoft` laisse NetBIOS **actif** sur Windows 11. Il faut l'appliquer sur **`Options Microsoft Windows 2000`** (et éventuellement sur `Options Microsoft` par précaution).

🪟 **Sur `SRV-DC-01`** en PowerShell (administrateur) :

```powershell
Import-Module DhcpServer

# Lister les classes vendeur disponibles (vérifier 0x4d53465420352e30 = "MSFT 5.0")
Get-DhcpServerv4Class | Where-Object Type -eq 'Vendor' | Format-Table Name, Data -AutoSize

# Activer l'option 001 = 2 (Désactiver NetBIOS) sur l'étendue 192.168.20.0
Set-DhcpServerv4OptionValue -ScopeId 192.168.20.0 `
    -VendorClass 'Options Microsoft Windows 2000' -OptionId 1 -Value 2

# Désactiver aussi NetBIOS directement sur l'interface statique de SRV-DC-01
Get-CimInstance -ClassName Win32_NetworkAdapterConfiguration -Filter 'IPEnabled=True' |
    ForEach-Object { Invoke-CimMethod -InputObject $_ -MethodName SetTcpipNetbios -Arguments @{ TcpipNetbiosOptions = [uint32]2 } | Out-Null }
```

---

## 3. Désactiver le Spouleur d'impression sur `SRV-DC-01`

Un contrôleur de domaine n'a jamais vocation à héberger des imprimantes. Le service **Spouleur d'impression (`Spooler`)** expose une surface d'attaque connue (coercition d'authentification du compte machine DC via RPC *PrinterBug* / *PrintNightmare*).

🪟 **Sur `SRV-DC-01`** :

```powershell
# Arrêter et désactiver immédiatement le service sur le DC
Stop-Service -Name Spooler -Force
Set-Service -Name Spooler -StartupType Disabled

# Verrouiller la désactivation par GPO sur l'OU Domain Controllers
$gpoDc = 'GPO-Durcissement-DC'
New-GPO -Name $gpoDc | Out-Null
New-GPLink -Name $gpoDc -Target "OU=Domain Controllers,DC=ad,DC=bodaine,DC=fr" -LinkEnabled Yes | Out-Null
Set-GPRegistryValue -Name $gpoDc `
    -Key 'HKLM\SYSTEM\CurrentControlSet\Services\Spooler' `
    -ValueName 'Start' -Type DWord -Value 4 | Out-Null

gpupdate /force
Get-Service Spooler | Format-Table Name, Status, StartType -AutoSize
```

![Vérification de la désactivation du Spouleur et de l'option DHCP NetBIOS sur SRV-DC-01](images/p05-durcissement-reseau-gpo.png){ loading=lazy }
/// caption
Résultat sur `SRV-DC-01` : service `Spooler` arrêté et désactivé (`Disabled`), option DHCP `001` de désactivation NetBIOS configurée à `{2}`.
///

---

## 4. Contre-test complet sur `PC01` et `KALI-01`

💻 **Sur `PC01`** (PowerShell administrateur), forcer la mise à jour des GPO et **libérer puis renouveler** le bail DHCP (`ipconfig /release` suivi de `ipconfig /renew`, nécessaire pour récupérer l'option vendeur 43) :

```powershell
gpupdate /force
ipconfig /release
ipconfig /renew

# Vérifier les 3 protections sur PC01
(Get-ItemProperty 'HKLM:\SOFTWARE\Policies\Microsoft\Windows NT\DNSClient').EnableMulticast
(Get-ItemProperty 'HKLM:\SYSTEM\CurrentControlSet\Control\Lsa').LmCompatibilityLevel
ipconfig /all | findstr NetBIOS
```

Résultat attendu sur `PC01` :

- `EnableMulticast` = **`0`** ;
- `LmCompatibilityLevel` = **`5`** ;
- `NetBIOS sur TCPIP` = **`Désactivé`**.

![Vérification sur PC01 : NetBIOS sur TCPIP désactivé après renouvellement DHCP](images/p05-pc01-verif-durcissement.png){ loading=lazy }
/// caption
Avant/après sur `PC01` : dès que l'option DHCP 001 est appliquée sur la classe `Options Microsoft Windows 2000` (`MSFT 5.0`), `ipconfig /all` passe de `NetBIOS sur Tcpip : Activé` à `Désactivé`.
///

🐉 **Sur `KALI-01`**, lancer une écoute réseau ciblant simultanément **LLMNR** (UDP 5355), **mDNS** (UDP 5353) et **NBT-NS** (UDP 137) — ou relancer `sudo responder -I eth0 -v` :

```bash
sudo tcpdump -i eth0 -nn 'udp port 5355 or udp port 5353 or udp port 137'
```

💻 **Sur `PC01`**, déclencher à nouveau une résolution vers un serveur inexistant :

```powershell
Test-Path \\SRV-INEXISTANT\partage
```

Résultat observé sur `KALI-01` (interrompre avec ++ctrl+c++) :

```text
0 packets captured
0 packets received by filter
0 packets dropped by kernel
```

Aucune trame LLMNR, mDNS ou NBT-NS ne quitte plus `PC01`, et Responder ne capture plus aucun condensat NetNTLMv2 : le vecteur d'attaque initial de l'incident est **définitivement neutralisé**.

---

## 5. Vérification de fin de partie

| Contrôle | Machine | Résultat attendu |
|---|---|---|
| GPO `GPO-Durcissement-Reseau-Auth` appliquée | `PC01` | `EnableMulticast = 0`, `LmCompatibilityLevel = 5` |
| NetBIOS sur TCP/IP coupé par DHCP | `PC01` | `NetBIOS sur TCPIP : Désactivé` |
| Service Spouleur sur le DC | `SRV-DC-01` | `Spooler  Stopped  Disabled` |
| Signature SMB obligatoire | `SRV-DC-01` / `KALI-01` | `(signing:True)` sur `nxc smb 192.168.20.10` |
| Contre-test `tcpdump` / Responder | `KALI-01` | **0 paquet** capturé sur UDP 5355 / 5353 / 137 |

🛟 **Instantané conseillé — `02-reseau-durci`** : prendre l'instantané **`02-reseau-durci`** sur `SRV-DC-01` et `PC01`.

---

## Questions de révision

1. **Pourquoi faut-il désactiver à la fois LLMNR, mDNS et NBT-NS plutôt que le seul protocole LLMNR ?**

    ??? success "Réponse"
        Lorsque le DNS échoue, Windows enchaîne les protocoles de secours dans l'ordre : LLMNR, puis mDNS, puis NBT-NS. Si seul LLMNR est désactivé, Windows bascule immédiatement sur NBT-NS (UDP 137) et Responder continue d'empoisonner la résolution et de capturer les condensats NetNTLMv2.

2. **Quelle est la différence entre `Options Microsoft` et `Options Microsoft Windows 2000` dans le serveur DHCP Windows ?**

    ??? success "Réponse"
        Les postes Windows 10 et Windows 11 envoient l'identifiant vendeur `MSFT 5.0`, qui correspond historiquement à `Options Microsoft Windows 2000`. Une option 001 placée uniquement dans `Options Microsoft` (`MSFT`) n'est pas consommée par ces postes.

3. **Que prévient l'activation de *SMB Signing obligatoire* (`RequireSecuritySignature = 1`) ?**

    ??? success "Réponse"
        Elle impose la signature cryptographique de chaque paquet SMB par une clé de session dérivée du secret partagé. Même si un attaquant intercepte une authentification NTLMv2, il ne peut plus la relayer vers un autre serveur SMB pour exécuter des commandes à distance sans connaître le mot de passe.

---

[← Partie 4 : Auditer Active Directory avec PingCastle](04-auditer-active-directory-pingcastle.md) · [Accueil du parcours](index.md) · [Partie 6 : Durcir les comptes, LAPS et la journalisation →](06-durcir-comptes-laps-et-journalisation.md)
