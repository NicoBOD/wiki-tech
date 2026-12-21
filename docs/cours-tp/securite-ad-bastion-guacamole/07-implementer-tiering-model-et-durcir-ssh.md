---
title: "Partie 7 — Implémenter le Tiering Model et durcir SSH"
date: 2026-12-17
author: Nicolas BODAINE
tags:
  - active-directory
  - tiering
  - protected-users
  - ssh
  - ufw
  - travaux-pratiques
difficulty: intermédiaire
os: Windows Server 2025, Windows 11, Debian 13
status: publié
---

# Partie 7 — Implémenter le Tiering Model et durcir SSH

!!! abstract "Objectifs de la partie"
    À la fin de cette partie, il sera possible de :

    - structurer les unités d'organisation, groupes et comptes dédiés du **modèle en couches (Tier 0 / Tier 1 / Tier 2)** ;
    - protéger les comptes privilégiés dans le groupe **`Protected Users`** et avec l'attribut **`AccountNotDelegated`** ;
    - déployer la stratégie **`GPO-Tier2-Restrictions`** interdisant toute ouverture de session Tier 0 ou Tier 1 sur les postes utilisateurs (`OU=Postes`) ;
    - durcir **OpenSSH** et activer le pare-feu **UFW** sur le serveur métier **`SRV-METIER-01`** afin d'éliminer l'accès `root` par mot de passe.

    **Durée estimée :** 2 h 30 · **Type :** TP · **Machines allumées :** `FW-BODAINE`, `SRV-DC-01`, `PC01`, `SRV-METIER-01`

---

## 1. Le modèle en couches (*Tiering Model*)

En partie 3, la compromission de l'ensemble du domaine a été rendue possible par une seule erreur d'exploitation : l'ouverture d'une session `Admins du domaine` sur un poste utilisateur ordinaire (`PC01`).

Le **modèle de Tiering** (recommandé par l'ANSSI et Microsoft) cloisonne strictement le système d'information en **trois niveaux étanches** :

![Modèle de Tiering Active Directory en trois couches](images/schema-tiering-model.svg){ loading=lazy }
/// caption
Principe du Tiering Model : chaque couche possède ses comptes dédiés ; un compte d'administration d'un niveau supérieur ne s'authentifie jamais sur une machine de niveau inférieur.
///

| Couche | Actifs couverts | Groupe AD | Compte dédié | Règle d'étanchéité |
|---|---|---|---|---|
| **Tier 0** | Contrôleurs de domaine (`SRV-DC-01`), AD DS, PKI, bastion | `GG_Admins_T0` (membre de `Admins du domaine`) | `adm-t0-nicolas` | Connexion **uniquement** sur les machines Tier 0 ; membre de `Protected Users` |
| **Tier 1** | Serveurs applicatifs et métiers (`SRV-METIER-01`…) | `GG_Admins_T1` | `adm-t1-nicolas` | Connexion **uniquement** sur les serveurs Tier 1 ; membre de `Protected Users` |
| **Tier 2** | Postes de travail (`PC01`) et support utilisateurs | `GG_Admins_T2` | `adm-t2-claire` | Administration des postes ; aucun privilège sur Tier 0 ni Tier 1 |
| **Usage courant** | Messagerie, web, bureautique | `GG_IT`, `GG_RH`… | `nicolas.bodaine`, `claire.moreau`… | Aucun droit administrateur |

---

## 2. Déployer les OU, groupes et comptes Tier 0 / 1 / 2 dans AD

🪟 **Sur `SRV-DC-01`** (PowerShell administrateur), créer l'arborescence `OU=Admin`, les trois groupes de sécurité, les comptes dédiés (mots de passe conformes à la PSO 16 caractères), puis activer `Protected Users`, le drapeau *non délégable* et la FGPP :

```powershell
Import-Module ActiveDirectory

$domainDN = 'DC=ad,DC=bodaine,DC=fr'
$adminOU  = "OU=Admin,$domainDN"

# 1. Créer OU=Admin et les sous-OU Tier0, Tier1, Tier2
New-ADOrganizationalUnit -Name 'Admin' -Path $domainDN -ProtectedFromAccidentalDeletion $true
foreach ($t in @('Tier0','Tier1','Tier2')) {
    New-ADOrganizationalUnit -Name $t -Path $adminOU -ProtectedFromAccidentalDeletion $true
}

# 2. Créer les groupes globaux de Tiering
New-ADGroup -Name 'GG_Admins_T0' -GroupScope Global -GroupCategory Security -Path "OU=Tier0,$adminOU"
New-ADGroup -Name 'GG_Admins_T1' -GroupScope Global -GroupCategory Security -Path "OU=Tier1,$adminOU"
New-ADGroup -Name 'GG_Admins_T2' -GroupScope Global -GroupCategory Security -Path "OU=Tier2,$adminOU"

# 3. Créer les comptes d'administration dédiés (mots de passe >= 16 car. conformes PSO)
$tUsers = @(
    @{Sam='adm-t0-nicolas'; Name='Admin T0 Nicolas Bodaine'; OU="OU=Tier0,$adminOU"; Grp='GG_Admins_T0'; Pwd='TutoTier0-Admin!'; Desc='Administration Tier 0 (DC / AD)'},
    @{Sam='adm-t1-nicolas'; Name='Admin T1 Nicolas Bodaine'; OU="OU=Tier1,$adminOU"; Grp='GG_Admins_T1'; Pwd='TutoTier1-Admin!'; Desc='Administration Tier 1 (Serveurs metiers)'},
    @{Sam='adm-t2-claire';  Name='Admin T2 Claire Moreau';   OU="OU=Tier2,$adminOU"; Grp='GG_Admins_T2'; Pwd='TutoTier2-Admin!'; Desc='Administration Tier 2 (Postes de travail)'}
)

foreach ($u in $tUsers) {
    $sec = ConvertTo-SecureString $u.Pwd -AsPlainText -Force
    New-ADUser -Name $u.Name -SamAccountName $u.Sam -UserPrincipalName "$($u.Sam)@ad.bodaine.fr" `
        -Description $u.Desc -Path $u.OU -AccountPassword $sec -Enabled $true `
        -AccountNotDelegated $true
    Add-ADGroupMember -Identity $u.Grp -Members $u.Sam
}

# 4. Attribuer les privilèges T0, Protected Users et la stratégie de mots de passe FGPP
Add-ADGroupMember -Identity 'Admins du domaine' -Members 'GG_Admins_T0'
Add-ADGroupMember -Identity 'Protected Users' -Members 'adm-t0-nicolas', 'adm-t1-nicolas'
Add-ADFineGrainedPasswordPolicySubject -Identity 'PSO-Admins-Privilegies' -Subjects 'GG_Admins_T0', 'GG_Admins_T1', 'GG_Admins_T2'
```

### Que protège le groupe intégré `Protected Users` ?

Tout membre du groupe **`Protected Users`** bénéficie automatiquement de quatre garde-fous imposés par le contrôleur de domaine :

- **NTLM refusé** : seule l'authentification **Kerberos AES** est autorisée (un compte `Protected Users` ne génère plus de condensat NTLM exploitable) ;
- **aucun cache local** d'identifiants sur les machines membres ;
- **délégation Kerberos interdite** ;
- **durée de vie des tickets TGT réduite** à 4 heures (non renouvelables).

### Vérifier les objets Tiering dans AD

```powershell
Get-ADUser -SearchBase 'OU=Admin,DC=ad,DC=bodaine,DC=fr' -Filter * -Properties AccountNotDelegated |
    Format-Table SamAccountName, AccountNotDelegated, Enabled -AutoSize
Get-ADGroupMember 'Protected Users' | Format-Table Name, SamAccountName -AutoSize
```

![Vérification des comptes Tier 0/1/2 et du groupe Protected Users sur SRV-DC-01](images/p07-tiering-ad-verif.png){ loading=lazy }
/// caption
Comptes dédiés `adm-t0-nicolas`, `adm-t1-nicolas` et `adm-t2-claire` protégés par `AccountNotDelegated = True`, avec `adm-t0-nicolas` et `adm-t1-nicolas` membres de `Protected Users`.
///

---

## 3. Verrouiller techniquement le Tier 2 par GPO (`GPO-Tier2-Restrictions`)

La discipline humaine ne suffit jamais : le cloisonnement doit être **imposé techniquement** par stratégie de groupe sur `OU=Postes`.

🪟 **Sur `SRV-DC-01`**, ouvrir **Gestion des stratégies de groupe (`gpmc.msc`)** :

1. Créer une GPO nommée **`GPO-Tier2-Restrictions`** et la lier à **`OU=Postes,OU=Ecole_BODAINE,DC=ad,DC=bodaine,DC=fr`**.
2. Éditer la GPO et naviguer vers :
   *Configuration ordinateur > Stratégies > Paramètres Windows > Paramètres de sécurité > Stratégies locales > Attribution des droits utilisateur*.
3. Ajouter les trois groupes **`BODAINE\GG_Admins_T0`**, **`BODAINE\GG_Admins_T1`** et **`BODAINE\Admins du domaine`** dans les **cinq** paramètres d'interdiction suivants :
    - **Interdire l'ouverture d'une session locale** (`SeDenyInteractiveLogonRight`) ;
    - **Interdire l'ouverture de session par les services Bureau à distance** (`SeDenyRemoteInteractiveLogonRight`) ;
    - **Interdire l'accès à cet ordinateur à partir du réseau** (`SeDenyNetworkLogonRight`) ;
    - **Interdire l'ouverture de session en tant que tâche** (`SeDenyBatchLogonRight`) ;
    - **Interdire l'ouverture de session en tant que service** (`SeDenyServiceLogonRight`).

### Vérifier l'application sur `PC01`

💻 **Sur `PC01`** (PowerShell administrateur) :

```powershell
gpupdate /force
secedit /export /cfg C:\Windows\Temp\sec.inf /areas USER_RIGHTS
Select-String 'SeDeny' C:\Windows\Temp\sec.inf
```

Les cinq droits `SeDeny*LogonRight` doivent lister les SID de `GG_Admins_T0`, `GG_Admins_T1` et `Admins du domaine` (`*-512`) :

```text
SeDenyNetworkLogonRight = *S-1-5-21-...-1118,*S-1-5-21-...-1119,*S-1-5-21-...-512
SeDenyBatchLogonRight = *S-1-5-21-...-1118,*S-1-5-21-...-1119,*S-1-5-21-...-512
SeDenyServiceLogonRight = *S-1-5-21-...-1118,*S-1-5-21-...-1119,*S-1-5-21-...-512
SeDenyInteractiveLogonRight = *S-1-5-21-...-1118,*S-1-5-21-...-1119,*S-1-5-21-...-512
SeDenyRemoteInteractiveLogonRight = *S-1-5-21-...-1118,*S-1-5-21-...-1119,*S-1-5-21-...-512
```

!!! tip "Test négatif à réaliser"
    Se déconnecter de `PC01` puis tenter d'ouvrir une session avec `BODAINE\adm-t0-nicolas` : Windows refuse immédiatement l'ouverture de session (*« La méthode de connexion que vous essayez d'utiliser n'est pas autorisée »*). En revanche, `BODAINE\adm-t2-claire` et `BODAINE\sophie.laurent` se connectent normalement.

---

## 4. Durcir OpenSSH et le pare-feu UFW sur `SRV-METIER-01`

En partie 2, le serveur métier Debian **`SRV-METIER-01`** (`192.168.20.20`) exposait un accès `root` SSH avec le mot de passe `soleil123`. Il faut maintenant le durcir avant de le raccorder au bastion Guacamole en partie 8.

### Préparer la clé SSH d'administration

Avant de couper l'authentification par mot de passe, vérifier qu'une **clé publique Ed25519** est bien présente dans `/home/adminlab/.ssh/authorized_keys` sur `SRV-METIER-01` (générée par `ssh-keygen -t ed25519` puis copiée avec `ssh-copy-id adminlab@192.168.20.20`). La clé privée correspondante sera importée dans Apache Guacamole en partie 8.

### Durcir la configuration OpenSSH

🐧 **Sur `SRV-METIER-01`** :

```bash
# 1. Remplacer le mot de passe root faible
echo 'root:TutoSecuAD-Lab!' | sudo chpasswd

# 2. Supprimer le fichier de configuration initial vulnérable
# IMPORTANT : OpenSSH applique la règle "first-match-wins" sur /etc/ssh/sshd_config.d/*.conf !
sudo rm -f /etc/ssh/sshd_config.d/00-initial-lab.conf /etc/ssh/sshd_config.d/50-cloud-init.conf

# 3. Écrire la configuration durcie prioritaire (01-durcissement.conf)
sudo tee /etc/ssh/sshd_config.d/01-durcissement.conf >/dev/null << 'EOF'
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers adminlab
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
AllowTcpForwarding no
ClientAliveInterval 300
ClientAliveCountMax 2
EOF

# 4. Tester la syntaxe avant de redémarrer le démon SSH
sudo sshd -t
sudo systemctl restart ssh

# 5. Vérifier les directives effectivement actives
sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|allowusers|maxauthtries) '
```

Sortie attendue :

```text
maxauthtries 3
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
allowusers adminlab
```

### Activer le pare-feu local UFW

🐧 **Sur `SRV-METIER-01`**, limiter le port TCP `22` au seul LAN d'administration et à l'adresse IP du futur bastion DMZ (`172.16.20.10`) :

```bash
sudo apt-get update
sudo apt-get install -y ufw
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow from 192.168.20.0/24 to any port 22 proto tcp comment 'SSH LAN interne'
sudo ufw allow from 172.16.20.10 to any port 22 proto tcp comment 'SSH Bastion Guacamole DMZ'
sudo ufw --force enable
sudo ufw status numbered
```

Sortie attendue :

```text
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 22/tcp                     ALLOW IN    192.168.20.0/24            # SSH LAN interne
[ 2] 22/tcp                     ALLOW IN    172.16.20.10               # SSH Bastion Guacamole DMZ
```

### Contre-test négatif depuis `KALI-01`

🐉 **Sur `KALI-01`**, tenter une connexion SSH `root` vers `SRV-METIER-01` :

```bash
ssh root@192.168.20.20
```

Résultat attendu :

```text
root@192.168.20.20: Permission denied (publickey).
```

---

## 5. Vérification de fin de partie

| Contrôle | Machine | Résultat attendu |
|---|---|---|
| Comptes Tier 0 / 1 / 2 créés et non délégables | `SRV-DC-01` | `AccountNotDelegated = True` sur `adm-t0-nicolas`, `adm-t1-nicolas`, `adm-t2-claire` |
| `Protected Users` peuplé | `SRV-DC-01` | Contient `adm-t0-nicolas` et `adm-t1-nicolas` |
| GPO `GPO-Tier2-Restrictions` active | `PC01` | Les 5 droits `SeDeny*LogonRight` bloquent T0, T1 et `Admins du domaine` |
| OpenSSH durci (`first-match-wins` vérifié) | `SRV-METIER-01` | `permitrootlogin no`, `passwordauthentication no`, `allowusers adminlab` |
| UFW actif et filtré | `SRV-METIER-01` | Seules les sources `192.168.20.0/24` et `172.16.20.10` autorisées en TCP 22 |

🛟 **Instantané conseillé — `04-tiering-ssh`** : prendre l'instantané **`04-tiering-ssh`** sur `SRV-DC-01`, `PC01` et `SRV-METIER-01`.

---

## Questions de révision

1. **Pourquoi faut-il supprimer les fichiers `00-*.conf` ou `50-cloud-init.conf` lors du durcissement d'OpenSSH dans `/etc/ssh/sshd_config.d/` ?**

    ??? success "Réponse"
        OpenSSH évalue les directives selon la règle du **premier mot-clé rencontré** (*first-match-wins*), par ordre lexicographique. Un fichier `00-initial-lab.conf` ou `50-cloud-init.conf` contenant `PasswordAuthentication yes` prend donc le pas sur un fichier `99-durcissement.conf` placé après lui. La commande `sshd -T` permet toujours de vérifier la valeur réellement appliquée.

2. **Pourquoi ne pas ajouter le compte de service `svc-guacamole` ni `adm-t2-claire` au groupe `Protected Users` ?**

    ??? success "Réponse"
        `Protected Users` interdit totalement NTLM et la mise en cache d'identifiants. Il est conçu pour les comptes humains hautement privilégiés (Tier 0 et Tier 1) ; un compte de service utilisant une liaison LDAP simple (LDAPS) ou un compte support pouvant intervenir hors ligne risquerait des dysfonctionnements s'il était placé dans `Protected Users`.

3. **Quel est l'intérêt de bloquer `SeDenyNetworkLogonRight` en plus de `SeDenyInteractiveLogonRight` sur `OU=Postes` ?**

    ??? success "Réponse"
        `SeDenyInteractiveLogonRight` n'empêche que l'ouverture de session clavier/console. Sans `SeDenyNetworkLogonRight` et `SeDenyRemoteInteractiveLogonRight`, un administrateur Tier 0 pourrait encore accéder aux partages administratifs (`C$`), utiliser WinRM ou ouvrir une session RDP sur un poste Tier 2 compromis et y exposer ses jetons.

---

[← Partie 6 : Durcir les comptes, LAPS et la journalisation](06-durcir-comptes-laps-et-journalisation.md) · [Accueil du parcours](index.md) · [Partie 8 : Déployer le bastion Guacamole (Docker + HTTPS) →](08-deployer-bastion-guacamole-docker-https.md)
