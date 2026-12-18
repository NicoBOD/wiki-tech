---
title: "Partie 6 — Durcir les comptes, Windows LAPS et la journalisation"
date: 2026-12-17
author: Nicolas BODAINE
tags:
  - active-directory
  - laps
  - fgpp
  - pingcastle
  - audit
  - travaux-pratiques
difficulty: intermédiaire
os: Windows Server 2025, Windows 11, PingCastle 4.1.3
status: publié
---

# Partie 6 — Durcir les comptes, Windows LAPS et la journalisation

!!! abstract "Objectifs de la partie"
    À la fin de cette partie, il sera possible de :

    - bloquer la jonction de machines par des utilisateurs non privilégiés (`ms-DS-MachineAccountQuota = 0`) ;
    - déployer une politique de mots de passe conforme aux recommandations **ANSSI / NIST** (14 caractères sans expiration forcée) et une **FGPP (PSO)** renforcée à 16 caractères pour les administrateurs ;
    - activer la **Corbeille Active Directory**, déclarer le sous-réseau AD, vider `Administrateurs du schéma` et protéger les comptes privilégiés contre la délégation ;
    - déployer **Windows LAPS natif** sur `OU=Postes` et vérifier la rotation effective du mot de passe local `adminlab` sur `PC01` ;
    - activer l'**audit avancé** et la **journalisation PowerShell**, puis mesurer la chute du score global **PingCastle 4.1.3** avant/après.

    **Durée estimée :** 2 h · **Type :** TP · **Machines allumées :** `FW-BODAINE`, `SRV-DC-01`, `PC01`

---

## 1. Fermer `ms-DS-MachineAccountQuota` et nettoyer les privilèges

Par défaut dans Active Directory, tout utilisateur authentifié peut créer jusqu'à **10 comptes d'ordinateurs** (`ms-DS-MachineAccountQuota = 10`, règle PingCastle `S-ADRegistration +10`). Ce droit favorise des attaques par abus de délégation.

🪟 **Sur `SRV-DC-01`** (PowerShell administrateur) :

```powershell
Import-Module ActiveDirectory

$domain = 'ad.bodaine.fr'

# 1. Passer ms-DS-MachineAccountQuota à 0
Set-ADDomain -Identity $domain -Replace @{ 'ms-DS-MachineAccountQuota' = 0 }

# 2. Activer la Corbeille Active Directory (règle P-RecycleBin +10, action irréversible)
Enable-ADOptionalFeature -Identity 'Recycle Bin Feature' `
    -Scope ForestOrConfigurationSet -Target $domain -Confirm:$false

# 3. Déclarer le sous-réseau LAN dans Sites et services AD (règle S-DC-SubnetMissing +5)
New-ADReplicationSubnet -Name '192.168.20.0/24' `
    -Site 'Default-First-Site-Name' -Description 'LAN interne Ecole BODAINE'

# 4. Protéger Administrateur contre la délégation (P-Delegated +20) et vider Schema Admins (P-SchemaAdmin +10)
Set-ADUser -Identity 'Administrateur' -AccountNotDelegated $true
Remove-ADGroupMember -Identity 'Administrateurs du schéma' -Members 'Administrateur' -Confirm:$false
```

---

## 2. Politique de mots de passe (ANSSI / NIST), FGPP et rotation des secrets

Les référentiels actuels (**ANSSI**, **NIST SP 800-63B**) privilégient des **phrases de passe longues** plutôt que des changements périodiques forcés tous les 90 jours, qui conduisent les utilisateurs à des variantes prévisibles (`Soleil2025!`, `Soleil2026!`).

🪟 **Sur `SRV-DC-01`** :

```powershell
# 1. Politique par défaut du domaine : 14 caractères min., pas d'expiration forcée, verrouillage après 5 échecs
Set-ADDefaultDomainPasswordPolicy -Identity 'ad.bodaine.fr' `
    -MinPasswordLength 14 `
    -ComplexityEnabled $true `
    -PasswordHistoryCount 10 `
    -MinPasswordAge (New-TimeSpan -Days 1) `
    -MaxPasswordAge (New-TimeSpan -Days 0) `
    -LockoutThreshold 5 `
    -LockoutDuration (New-TimeSpan -Minutes 30) `
    -LockoutObservationWindow (New-TimeSpan -Minutes 30)

# 2. Stratégie affinée FGPP (PSO) pour les comptes privilégiés : 16 caractères min., verrouillage après 3 échecs
# ATTENTION : toujours préciser -ReversibleEncryptionEnabled $false explicitement !
New-ADFineGrainedPasswordPolicy -Name 'PSO-Admins-Privilegies' `
    -Precedence 10 `
    -MinPasswordLength 16 `
    -ComplexityEnabled $true `
    -PasswordHistoryCount 24 `
    -MinPasswordAge (New-TimeSpan -Days 1) `
    -MaxPasswordAge (New-TimeSpan -Days 0) `
    -LockoutThreshold 3 `
    -LockoutDuration (New-TimeSpan -Minutes 30) `
    -LockoutObservationWindow (New-TimeSpan -Minutes 30) `
    -ReversibleEncryptionEnabled $false

Add-ADFineGrainedPasswordPolicySubject -Identity 'PSO-Admins-Privilegies' -Subjects 'Admins du domaine'

# 3. Remplacer tous les mots de passe faibles initiaux (P@ssword1 et Soleil123!)
$newAdm = ConvertTo-SecureString 'TutoSecuAD-Admin!' -AsPlainText -Force
Set-ADAccountPassword -Identity 'Administrateur' -Reset -NewPassword $newAdm

$newUsr = ConvertTo-SecureString 'TutoUsers-Lab!' -AsPlainText -Force
foreach ($u in @('nicolas.bodaine','claire.moreau','sophie.laurent','marc.dubois','nadia.khelifi','julien.mercier','lucas.martin')) {
    Set-ADAccountPassword -Identity $u -Reset -NewPassword $newUsr
    Set-ADUser -Identity $u -PasswordNeverExpires $false
}

# Fixer une date d'expiration sur le compte temporaire (30 jours)
Set-ADAccountExpiration -Identity 'lucas.martin' -DateTime (Get-Date).AddDays(30)
```

!!! tip "Piège PowerShell avec `New-ADFineGrainedPasswordPolicy`"
    Omettre `-ReversibleEncryptionEnabled $false` lors de la création d'une PSO peut laisser le chiffrement réversible actif, ce que PingCastle sanctionne immédiatement par la règle `A-ReversiblePwd (+10)`. Le spécifier explicitement évite cette régression.

---

## 3. Déployer Windows LAPS natif sur `OU=Postes`

**Windows LAPS** (intégré nativement à Windows Server 2025 et Windows 11, sans MSI tiers) génère et fait tourner automatiquement un mot de passe unique et aléatoire pour le compte administrateur local (`adminlab`) de chaque poste, puis le stocke dans un attribut protégé de l'objet ordinateur dans Active Directory.

🪟 **Sur `SRV-DC-01`** :

```powershell
Import-Module ActiveDirectory, GroupPolicy, LAPS

$rootOU = 'OU=Ecole_BODAINE,DC=ad,DC=bodaine,DC=fr'

# 1. Déplacer PC01 du conteneur par défaut Computers vers OU=Postes
Move-ADObject -Identity (Get-ADComputer 'PC01').DistinguishedName -TargetPath "OU=Postes,$rootOU"

# 2. Étendre le schéma AD pour Windows LAPS (nécessite temporairement Schema Admins si déjà vidé)
Update-LapsADSchema -Confirm:$false

# 3. Autoriser les postes de OU=Postes à enregistrer leur propre mot de passe LAPS dans AD
Set-LapsADComputerSelfPermission -Identity "OU=Postes,$rootOU"

# 4. Créer la GPO Windows LAPS liée à OU=Postes
$gpoLaps = 'GPO-Windows-LAPS'
New-GPO -Name $gpoLaps | Out-Null
New-GPLink -Name $gpoLaps -Target "OU=Postes,$rootOU" -LinkEnabled Yes | Out-Null

# IMPORTANT : BackupDirectory = 2 pour Active Directory (1 = Microsoft Entra ID / Azure AD !)
Set-GPRegistryValue -Name $gpoLaps -Key 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\LAPS' -ValueName 'BackupDirectory' -Type DWord -Value 2 | Out-Null
Set-GPRegistryValue -Name $gpoLaps -Key 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\LAPS' -ValueName 'PasswordLength' -Type DWord -Value 16 | Out-Null
Set-GPRegistryValue -Name $gpoLaps -Key 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\LAPS' -ValueName 'PasswordAgeDays' -Type DWord -Value 30 | Out-Null
Set-GPRegistryValue -Name $gpoLaps -Key 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\LAPS' -ValueName 'PasswordComplexity' -Type DWord -Value 4 | Out-Null
Set-GPRegistryValue -Name $gpoLaps -Key 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\LAPS' -ValueName 'AdministratorAccountName' -Type String -Value 'adminlab' | Out-Null
```

!!! warning "Erreur fréquente sur `BackupDirectory`"
    Dans le modèle ADMX de Windows LAPS, la valeur **`1`** cible **Microsoft Entra ID (Azure AD)** et déclenche l'événement `10060` sur un poste joint uniquement à un domaine AD local. La valeur attendue pour Active Directory est bien **`2`**.

💻 **Sur `PC01`** (PowerShell administrateur), appliquer la GPO et déclencher immédiatement le traitement LAPS :

```powershell
gpupdate /force
Invoke-LapsPolicyProcessing
Get-WinEvent -LogName 'Microsoft-Windows-LAPS/Operational' -MaxEvents 5 | Format-Table TimeCreated, Id, Message -Wrap
```

🪟 **Sur `SRV-DC-01`**, vérifier que le compte local `adminlab` de `PC01` a bien été tourné et sauvegardé dans AD (ainsi que le quota machine, la politique de domaine et la FGPP) :

```powershell
Get-ADDomain | Select-Object DNSRoot, @{N='MachineAccountQuota';E={(Get-ADObject (Get-ADDomain).DistinguishedName -Properties ms-DS-MachineAccountQuota).'ms-DS-MachineAccountQuota'}}
Get-ADDefaultDomainPasswordPolicy | Select-Object MinPasswordLength, MaxPasswordAge, LockoutThreshold
Get-ADFineGrainedPasswordPolicy 'PSO-Admins-Privilegies' | Select-Object Name, MinPasswordLength, LockoutThreshold, ReversibleEncryptionEnabled
Get-LapsADPassword -Identity 'PC01' -AsPlainText | Format-List Account, PasswordUpdateTime, PasswordExpirationTime
```

![Vérification de MachineAccountQuota, FGPP et Windows LAPS sur SRV-DC-01](images/p06-windows-laps-verif.png){ loading=lazy }
/// caption
Contrôle sur `SRV-DC-01` : `MachineAccountQuota = 0`, politique domaine 14 car. sans expiration, `PSO-Admins-Privilegies` 16 car. sans chiffrement réversible, et mot de passe LAPS actif pour le compte local `adminlab` de `PC01`.
///

---

## 4. Activer l'audit avancé, la journalisation PowerShell et Kerberos FAST

🪟 **Sur `SRV-DC-01`**, activer la journalisation PowerShell (*Script Block Logging* + *Module Logging*), Kerberos Armoring (**FAST**) et les sous-catégories d'audit critiques (identifiées par GUID universel indépendant de la langue) :

```powershell
# 1. Audit avancé sur SRV-DC-01 (GUID universels FR/EN)
$guids = @(
    '{0cce923f-69ae-11d9-bed3-505054503030}', # Validation des informations d'identification
    '{0cce9242-69ae-11d9-bed3-505054503030}', # Authentification du service Kerberos
    '{0cce9240-69ae-11d9-bed3-505054503030}', # Opérations de ticket du service Kerberos
    '{0cce9215-69ae-11d9-bed3-505054503030}', # Ouverture de session
    '{0cce9217-69ae-11d9-bed3-505054503030}', # Verrouillage de compte
    '{0cce921b-69ae-11d9-bed3-505054503030}', # Ouverture de session spéciale
    '{0cce9235-69ae-11d9-bed3-505054503030}', # Gestion des comptes d'utilisateur
    '{0cce9237-69ae-11d9-bed3-505054503030}', # Gestion des groupes de sécurité
    '{0cce9236-69ae-11d9-bed3-505054503030}', # Gestion des comptes d'ordinateur
    '{0cce922f-69ae-11d9-bed3-505054503030}', # Modification de la stratégie d'audit
    '{0cce923b-69ae-11d9-bed3-505054503030}', # Accès au service d'annuaire
    '{0cce923c-69ae-11d9-bed3-505054503030}'  # Modifications du service d'annuaire
)
foreach ($g in $guids) { auditpol /set /subcategory:$g /success:enable /failure:enable | Out-Null }

# 2. Journalisation PowerShell (ScriptBlockLogging + ModuleLogging) et Kerberos FAST par GPO
Set-GPRegistryValue -Name 'GPO-Durcissement-Reseau-Auth' -Key 'HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ScriptBlockLogging' -ValueName 'EnableScriptBlockLogging' -Type DWord -Value 1 | Out-Null
Set-GPRegistryValue -Name 'GPO-Durcissement-Reseau-Auth' -Key 'HKLM\SOFTWARE\Policies\Microsoft\Windows\PowerShell\ModuleLogging' -ValueName 'EnableModuleLogging' -Type DWord -Value 1 | Out-Null
Set-GPRegistryValue -Name 'GPO-Durcissement-DC' -Key 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\KDC\Parameters' -ValueName 'EnableCbacAndArmor' -Type DWord -Value 1 | Out-Null
Set-GPRegistryValue -Name 'GPO-Durcissement-DC' -Key 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\KDC\Parameters' -ValueName 'CbacAndArmorLevel' -Type DWord -Value 1 | Out-Null
Set-GPRegistryValue -Name 'GPO-Durcissement-Reseau-Auth' -Key 'HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion\Policies\System\Kerberos\Parameters' -ValueName 'EnableCbacAndArmor' -Type DWord -Value 1 | Out-Null

gpupdate /force
```

---

## 5. Contre-audit PingCastle 4.1.3 et comparatif avant / après

🪟 **Sur `SRV-DC-01`**, relancer PingCastle 4.1.3 pour mesurer objectivement le gain de sécurité :

```powershell
Set-Location 'C:\Outils\PingCastle'
.\PingCastle.exe --healthcheck --server ad.bodaine.fr
Copy-Item 'ad_hc_ad.bodaine.fr.html' 'ad_hc_apres.html' -Force
Copy-Item 'ad_hc_ad.bodaine.fr.xml'  'ad_hc_apres.xml'  -Force
```

![Rapport PingCastle 4.1.3 après durcissement sur ad.bodaine.fr](images/p06-pingcastle-apres.png){ loading=lazy }
/// caption
Tableau de bord PingCastle 4.1.3 après durcissement (parties 5 et 6) : le score global passe en zone verte à 15 / 100, avec Privileged Accounts à 0 / 100 et Stale Objects à 5 / 100.
///

### Tableau comparatif avant / après

| Indicateur PingCastle | Avant (partie 4) | Après (partie 6) | Évolution |
|---|---:|---:|---|
| **Score global (*Domain Risk Level*)** | **45 / 100** (jaune) | **15 / 100** (vert) | **−30 points (−67 %)** |
| **Privileged Accounts** | 40 / 100 | **0 / 100** | `P-Delegated`, `P-RecycleBin`, `P-SchemaAdmin` résolus |
| **Stale Objects** | 35 / 100 | **5 / 100** | `S-OldNtlm`, `S-ADRegistration`, `S-DC-SubnetMissing` résolus |
| **Anomalies** | 45 / 100 | **15 / 100** | `A-LAPS-Not-Installed`, `A-MinPwdLen`, `A-HardenedPaths` résolus |
| **Trusts** | 0 / 100 | **0 / 100** | Aucune approbation externe |

Les seuls points résiduels sont structurels au laboratoire : `A-NotEnoughDC (+5)` (un seul DC dans le lab), `S-OS-W10 (+5)` (branche d'évaluation cliente) et `A-AuditDC (+10)` (catégories d'audit avancées déployées par `audit.csv` dans la console GPMC en production).

---

## 6. Vérification de fin de partie

- `Get-LapsADPassword -Identity PC01` retourne bien une date `PasswordUpdateTime` récente pour `adminlab`.
- Le compte `BODAINE\Administrateur` n'accepte plus `P@ssword1` et exige `TutoSecuAD-Admin!`.
- Le rapport `ad_hc_apres.html` affiche un score global en **zone verte** (`≤ 25`).

🛟 **Instantané conseillé — `03-ad-durci`** : prendre l'instantané **`03-ad-durci`** sur `SRV-DC-01` et `PC01`.

---

## Questions de révision

1. **Pourquoi l'ANSSI et le NIST déconseillent-ils désormais l'expiration forcée des mots de passe tous les 90 jours ?**

    ??? success "Réponse"
        La rotation périodique imposée pousse les utilisateurs à choisir des motifs prévisibles incrémentés (`Printemps1`, `Printemps2`…) et réduit l'entropie réelle sans bloquer un attaquant qui possède déjà un mot de passe. Un mot de passe long (14+ caractères), unique et couplé au verrouillage de compte + MFA (ou rotation immédiate en cas de suspicion de compromission) est nettement plus efficace.

2. **Quelle faille précise Windows LAPS élimine-t-il sur un parc de postes Windows ?**

    ??? success "Réponse"
        Sans LAPS, les postes clonés ou déployés par image partagent souvent le même mot de passe administrateur local. Un attaquant qui compromet un seul poste peut réutiliser ce condensat local pour se déplacer latéralement sur l'ensemble du parc (*Pass-the-Hash* sur le compte local). LAPS garantit un mot de passe aléatoire unique et tourné régulièrement sur chaque poste.

3. **Que permet un `ms-DS-MachineAccountQuota` laissé à sa valeur par défaut de `10` ?**

    ??? success "Réponse"
        Il autorise n'importe quel compte utilisateur standard du domaine à joindre jusqu'à 10 machines et à contrôler l'objet ordinateur créé, ce qui sert de point d'appui à plusieurs techniques d'élévation de privilèges dans Active Directory (dont l'abus de délégation contrainte basée sur les ressources).

---

[← Partie 5 : Durcir le réseau et l'authentification AD](05-durcir-reseau-authentification-ad.md) · [Accueil du parcours](index.md) · [Partie 7 : Implémenter le Tiering Model et durcir SSH →](07-implementer-tiering-model-et-durcir-ssh.md)
