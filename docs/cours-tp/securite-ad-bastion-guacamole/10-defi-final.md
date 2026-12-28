---
title: "Défi final : diagnostiquer, durcir et contrôler l'infrastructure de l'École BODAINE"
date: 2026-12-17
author: Nicolas BODAINE
tags:
  - active-directory
  - cybersecurite
  - pingcastle
  - guacamole
  - wireguard
  - defi
  - travaux-pratiques
difficulty: intermédiaire
os: Windows Server 2025, Windows 11, Debian 13, pfSense CE 2.9.2, Kali Linux 2025.3, Apache Guacamole 1.6.0
status: publié
---

# 10. Défi final : diagnostiquer, durcir et contrôler l'infrastructure

!!! abstract "Résumé"
    Cette dernière partie place le lecteur en **autonomie complète**, sans pas-à-pas. Suite à une maintenance précipitée sur l'infrastructure de l'**École BODAINE**, plusieurs régressions de sécurité ont été introduites sur Active Directory, le serveur métier Linux et l'accès du prestataire externe. L'objectif est d'**identifier chaque anomalie**, de la **corriger proprement** et d'**apporter les preuves de conformité** (contre-test réseau, score PingCastle, audit SSH/UFW, accès tracé par WireGuard et Apache Guacamole).

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 2 h |
| Version décrite | Windows Server 2025, Windows 11, Debian 13.7, pfSense CE 2.9.2, PingCastle 4.1.3, Apache Guacamole 1.6.0 |
| Place dans le parcours | Partie 10 sur 10 du parcours [Audit, durcissement Active Directory et bastion Apache Guacamole](index.md) |
| Dernière mise à jour | 2026-12-17 |

---

## 1. Préparer l'environnement du défi

Avant de commencer, vérifier que les instantanés `06-lab-complet` sont bien présents afin de pouvoir revenir à un état propre à tout moment.

Allumer les machines nécessaires selon l'étape (voir le [dimensionnement des VM](index.md#dimensionnement-des-machines-virtuelles)) :

- `FW-BODAINE` (pfSense CE 2.9.2)
- `SRV-DC-01` (Windows Server 2025 — `192.168.20.10`)
- `SRV-METIER-01` (Debian 13 — `192.168.20.20`)
- `SRV-BASTION-01` (Debian 13 en DMZ — `172.16.20.10`)
- `PC01` (Windows 11 — DHCP) et `KALI-01` (`192.168.20.50` puis client WireGuard externe)

### 1.1 Injecter les régressions de l'exercice

Pour simuler la maintenance bâclée de la veille, exécuter les quatre blocs ci-dessous **sans lire le corrigé**.

🪟 **Sur `SRV-DC-01`** (PowerShell administrateur) :

```powershell
# Régression 1 : réouverture temporaire du quota machine et ajout d'un compte métier dans Admins du domaine
Set-ADDomain -Identity ad.bodaine.fr -Replace @{'ms-DS-MachineAccountQuota' = 5}
Add-ADGroupMember -Identity 'Admins du domaine' -Members 'lucas.martin'

# Régression 2 : réactivation du Spouleur d'impression sur le DC
Set-Service -Name Spooler -StartupType Automatic
Start-Service -Name Spooler

# Régression 3 : création d'un nouveau compte prestataire mal configuré (sans expiration, hors groupe)
$p = ConvertTo-SecureString 'TutoAudit-Lab!' -AsPlainText -Force
New-ADUser -Name 'Samir Haddad' -SamAccountName 'prestataire.audit' `
    -UserPrincipalName 'prestataire.audit@ad.bodaine.fr' `
    -Path 'OU=Prestataires,OU=Ecole_BODAINE,DC=ad,DC=bodaine,DC=fr' `
    -AccountPassword $p -Enabled $true -PasswordNeverExpires $true
```

🐧 **Sur `SRV-METIER-01`** (en `sudo`) :

```bash
# Régression 4 : réactivation temporaire du login root par mot de passe sur SSH
sudo sed -i 's/^PermitRootLogin.*/PermitRootLogin yes/' /etc/ssh/sshd_config.d/01-durcissement.conf
sudo sed -i 's/^PasswordAuthentication.*/PasswordAuthentication yes/' /etc/ssh/sshd_config.d/01-durcissement.conf
sudo sshd -t && sudo systemctl restart ssh
```

---

## 2. Mise en situation et consignes

La direction informatique de l'**École BODAINE** demande un contrôle complet de remise en conformité avant l'ouverture de la session d'audit annuel. Il faut réaliser les **cinq missions** suivantes en autonomie et consigner chaque preuve.

### Mission 1 — Audit et remédiation Active Directory

1. Identifier par commandes PowerShell et par un rapport **PingCastle** toutes les régressions introduites sur le domaine `ad.bodaine.fr` (privilèges excessifs, quota machine, service dangereux sur le DC, conformité du compte `prestataire.audit`).
2. Corriger chaque écart identifié :
    - retirer tout compte non autorisé du groupe `Admins du domaine` et vérifier l'application du modèle de Tiering ;
    - remettre `ms-DS-MachineAccountQuota` à `0` ;
    - arrêter et désactiver le service `Spooler` sur `SRV-DC-01` (et vérifier que la GPO `GPO-Durcissement-DC` le verrouille) ;
    - borner le compte `prestataire.audit` avec une date d'expiration à **15 jours**, désactiver *PasswordNeverExpires* et l'ajouter au groupe `GG_Prestataires`.
3. Relancer **PingCastle** et vérifier que le score global revient à son niveau durci.

### Mission 2 — Contre-test réseau LLMNR et SMB Signing

1. Depuis `KALI-01` (sur le LAN), vérifier avec **NetExec (`nxc`)** que la signature **SMB Signing** est bien exigée sur `SRV-DC-01` et `PC01`.
2. Lancer **Responder** et tenter d'accéder à un partage inexistant (`\\SRV-AUDIT-TEST\partage`) depuis `PC01` : démontrer qu'aucun hash NetNTLMv2 n'est capturé.

### Mission 3 — Audit et remise en conformité SSH de `SRV-METIER-01`

1. Détecter l'anomalie de configuration dans `/etc/ssh/sshd_config.d/01-durcissement.conf` (`sshd -T`).
2. Restaurer le durcissement SSH (`PermitRootLogin no`, `PasswordAuthentication no`, `PubkeyAuthentication yes`, `AllowUsers adminlab`) et vérifier que le pare-feu **UFW** n'autorise le port `22/tcp` que depuis les sources légitimes (LAN / bastion).
3. Prouver qu'une tentative de connexion `ssh root@192.168.20.20` échoue.

### Mission 4 — Intégration du nouveau prestataire dans le bastion Guacamole

1. Vérifier que le compte `prestataire.audit` (membre de `GG_Prestataires`) peut s'authentifier sur `https://bastion.ad.bodaine.fr` via **LDAPS (TCP 636)** avec enrôlement **MFA TOTP**.
2. Vérifier que ce compte ne voit **que** les connexions autorisées pour les prestataires (aucun menu *Paramètres* ni accès administrateur Guacamole).
3. Ouvrir une session SSH sur `SRV-METIER-01`, taper `id && hostname`, fermer la session et vérifier que l'enregistrement est présent dans `/opt/guacamole/recordings/` et visible dans **Paramètres > Historique** côté `guacadmin`.

### Mission 5 — Contrôle de l'isolation VPN WireGuard

1. Depuis le poste externe connecté en WireGuard (`10.10.20.2/32`), prouver :
    - que `https://172.16.20.10` répond bien (`HTTP 200 / 302`) ;
    - qu'un accès direct au LAN (`192.168.20.10:3389` ou `192.168.20.20:22`) est **bloqué** par `FW-BODAINE` ;
    - que la coupure du tunnel WireGuard rend le bastion totalement injoignable depuis le WAN.

---

## 3. Grille d'auto-évaluation

Avant d'ouvrir le corrigé, cocher chaque preuve obtenue :

- [ ] `Get-ADGroupMember 'Admins du domaine'` ne contient plus que `Administrateur` et `GG_Admins_T0`.
- [ ] `ms-DS-MachineAccountQuota` vaut `0` et `Spooler` est `Stopped` / `Disabled` sur `SRV-DC-01`.
- [ ] `prestataire.audit` expire dans 15 jours, n'a plus `PasswordNeverExpires` et appartient à `GG_Prestataires`.
- [ ] NetExec affiche `signing:True` et Responder ne capture aucun hash lors du test depuis `PC01`.
- [ ] `sshd -T` sur `SRV-METIER-01` retourne `permitrootlogin no` et `passwordauthentication no`.
- [ ] `prestataire.audit` s'est connecté en HTTPS + TOTP sur Guacamole et sa session figure dans l'historique avec son enregistrement.
- [ ] Les connexions directes `VPN → LAN` et `WAN → DMZ` sont toutes bloquées par `FW-BODAINE`.

---

## 4. Corrigé détaillé

??? success "Afficher le corrigé complet du défi final"

    ### Mission 1 — Audit et correction Active Directory

    🪟 **Diagnostic sur `SRV-DC-01` (PowerShell administrateur) :**

    ```powershell
    # 1. Contrôler le quota machine
    Get-ADObject (Get-ADDomain).DistinguishedName -Properties ms-DS-MachineAccountQuota |
        Select-Object ms-DS-MachineAccountQuota

    # 2. Contrôler les membres d'Admins du domaine
    Get-ADGroupMember -Identity 'Admins du domaine' | Select-Object Name, SamAccountName, ObjectClass

    # 3. Contrôler le service Spouleur
    Get-Service -Name Spooler | Select-Object Name, Status, StartType

    # 4. Contrôler le nouveau compte prestataire
    Get-ADUser -Identity 'prestataire.audit' -Properties AccountExpirationDate, PasswordNeverExpires, MemberOf |
        Select-Object SamAccountName, AccountExpirationDate, PasswordNeverExpires, MemberOf
    ```

    🪟 **Remédiation sur `SRV-DC-01` :**

    ```powershell
    # Retirer lucas.martin d'Admins du domaine
    Remove-ADGroupMember -Identity 'Admins du domaine' -Members 'lucas.martin' -Confirm:$false

    # Remettre le quota de jonction à 0
    Set-ADDomain -Identity ad.bodaine.fr -Replace @{'ms-DS-MachineAccountQuota' = 0}

    # Arrêter et désactiver le Spouleur d'impression
    Stop-Service -Name Spooler -Force
    Set-Service -Name Spooler -StartupType Disabled
    gpupdate /force

    # Encadrer le compte prestataire.audit
    Set-ADUser -Identity 'prestataire.audit' -PasswordNeverExpires $false
    Set-ADAccountExpiration -Identity 'prestataire.audit' -DateTime (Get-Date).AddDays(15)
    Add-ADGroupMember -Identity 'GG_Prestataires' -Members 'prestataire.audit'
    ```

    Relancer ensuite `C:\Outils\PingCastle\PingCastle.exe --healthcheck --server ad.bodaine.fr` et vérifier la disparition des alertes `S-ADRegistration` et `A-DC-Spooler`.

    ---

    ### Mission 2 — Contre-test réseau LLMNR et SMB Signing

    🐉 **Sur `KALI-01` :**

    ```bash
    nxc smb 192.168.20.10
    # Résultat attendu : (signing:True)

    sudo responder -I eth0 -v
    ```

    💻 **Sur `PC01`** (Explorateur de fichiers ou PowerShell) :

    ```powershell
    Test-Path \\SRV-AUDIT-TEST\partage
    ```

    Résultat attendu : `False` côté `PC01` et **aucune ligne `Poisoned answer` ni `NTLMv2`** côté `KALI-01`.

    ---

    ### Mission 3 — Remise en conformité SSH sur `SRV-METIER-01`

    🐧 **Sur `SRV-METIER-01` :**

    ```bash
    # Constater la régression
    sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|allowusers)'

    # Corriger
    sudo sed -i 's/^PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config.d/01-durcissement.conf
    sudo sed -i 's/^PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config.d/01-durcissement.conf
    sudo sshd -t && sudo systemctl restart ssh

    # Vérifier le résultat effectif et UFW
    sudo sshd -T | grep -E '^(permitrootlogin|passwordauthentication|pubkeyauthentication|allowusers)'
    sudo ufw status verbose
    ```

    🐉 **Test négatif depuis `KALI-01` :**

    ```bash
    ssh -o PubkeyAuthentication=no root@192.168.20.20
    # Attendu : Permission denied (publickey).
    ```

    ---

    ### Mission 4 — Accès Guacamole, TOTP et enregistrement

    1. 🌐 Se connecter à `https://172.16.20.10` (ou `https://bastion.ad.bodaine.fr`) depuis le poste externe connecté en WireGuard avec `prestataire.audit` / `TutoAudit-Lab!`.
    2. Scanner le QR code TOTP avec l'application d'authentification et saisir le code à 6 chiffres.
    3. Constater que seules les connexions attribuées au groupe `GG_Prestataires` apparaissent (aucun accès aux paramètres).
    4. Lancer la session SSH `SRV-METIER-01`, exécuter `id && hostname`, puis fermer la session.
    5. 🏰 Sur `SRV-BASTION-01`, vérifier la présence du fichier d'enregistrement :

        ```bash
        ls -lth /opt/guacamole/recordings/ | head -n 5
        ```

    6. 🌐 En tant que `guacadmin`, ouvrir **Paramètres > Historique** et vérifier la ligne correspondant à `prestataire.audit` ainsi que le lien de lecture (*Voir*).

    ---

    ### Mission 5 — Contrôle de l'isolation VPN WireGuard

    🐉 **Sur le poste externe (VPN actif) :**

    ```bash
    # 1. Bastion HTTPS joignable
    curl -k -s -o /dev/null -w '%{http_code}\n' https://172.16.20.10/
    # Attendu : 200 ou 302

    # 2. Accès direct au LAN bloqué par pfSense
    nc -zv -w 3 192.168.20.10 3389
    nc -zv -w 3 192.168.20.20 22
    # Attendu : Operation timed out (aucun flux direct VPN -> LAN)
    ```

    Couper ensuite le tunnel (`sudo wg-quick down wg0`) et retester `curl -k -m 3 https://172.16.20.10/` : le bastion ne répond plus.

    **Nettoyage post-défi** : supprimer le compte `prestataire.audit` (`Remove-ADUser -Identity 'prestataire.audit' -Confirm:$false`) ou revenir à l'instantané `06-lab-complet`.

---

## Ressources

- [ANSSI — Points de contrôle Active Directory](https://cyber.gouv.fr/publications/recommandations-relatives-ladministration-securisee-des-si-reposant-sur-active) — synthèse des points d'audit et de durcissement.
- [Documentation Apache Guacamole — Enregistrement et historique](https://guacamole.apache.org/doc/gug/recording-playback.html) — relecture des sessions dans l'interface web.

Partie précédente : [9. Connecter AD, MFA TOTP et VPN WireGuard](09-connecter-guacamole-ad-totp-et-vpn-wireguard.md) · Suite : [Annexes](annexes.md)
