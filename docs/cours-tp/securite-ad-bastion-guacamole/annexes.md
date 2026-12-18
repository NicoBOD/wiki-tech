---
title: "Annexes : matrice des flux, aide-mémoire, dépannage et glossaire"
date: 2026-12-17
author: Nicolas BODAINE
tags:
  - active-directory
  - guacamole
  - pfsense
  - wireguard
  - cybersecurite
  - cours
difficulty: intermédiaire
os: Windows Server 2025, Windows 11, Debian 13, pfSense CE 2.9.2, Apache Guacamole 1.6.0
status: publié
---

# Annexes : matrice des flux, aide-mémoire, dépannage et glossaire

!!! abstract "Résumé"
    Cette page regroupe les références utiles tout au long du parcours : la **matrice complète des flux pare-feu** (`FW-BODAINE` et `UFW`), un **aide-mémoire des commandes** PowerShell, Linux et Docker utilisées dans les TP, les **pannes fréquentes** avec leur méthode de diagnostic, ainsi qu'un **glossaire** des notions de sécurité Active Directory et d'accès distant.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | Référence à consulter au besoin |
| Version décrite | Windows Server 2025, Debian 13.7, pfSense CE 2.9.2, Apache Guacamole 1.6.0 |
| Place dans le parcours | Annexes du parcours [Audit, durcissement Active Directory et bastion Apache Guacamole](index.md) |
| Dernière mise à jour | 2026-12-17 |

---

## 1. Matrice complète des flux pare-feu (`FW-BODAINE`)

Politique appliquée sur pfSense CE : **tout ce qui n'est pas explicitement autorisé est bloqué**.

| Interface pfSense | Action | Source | Destination | Protocole / Port | Justification |
|---|---|---|---|---|---|
| **WAN** | Autoriser | Any (ou IP publique prestataire) | `WAN address` | `UDP 51820` | Établissement du tunnel VPN WireGuard |
| **WAN** | Bloquer (implicite) | Any | Any | Any | Aucun port HTTP/HTTPS/RDP/SSH exposé sur Internet |
| **WireGuard (`WG_PRESTA`)** | Autoriser | `10.10.20.2/32` | `172.16.20.10` (`SRV-BASTION-01`) | `TCP 443` | Accès HTTPS au portail Apache Guacamole |
| **WireGuard (`WG_PRESTA`)** | Bloquer | `10.10.20.0/24` | `LAN net` (`192.168.20.0/24`) | Any | Interdiction absolue d'accès direct VPN → LAN |
| **DMZ** | Autoriser | `172.16.20.10` | `192.168.20.10` (`SRV-DC-01`) | `TCP 3389` | Session RDP relayée par `guacd` |
| **DMZ** | Autoriser | `172.16.20.10` | `192.168.20.10` (`SRV-DC-01`) | `TCP 636` | Authentification LDAPS chiffrée Active Directory |
| **DMZ** | Autoriser | `172.16.20.10` | `192.168.20.10` (`SRV-DC-01`) | `UDP/TCP 53` | Résolution DNS interne (`ad.bodaine.fr`) |
| **DMZ** | Autoriser | `172.16.20.10` | `192.168.20.20` (`SRV-METIER-01`) | `TCP 22` | Session SSH relayée par `guacd` |
| **DMZ** | Autoriser (maintenance) | `172.16.20.10` | Any (hors `LAN net`) | `TCP 80, 443` | Mises à jour de sécurité Debian et images Docker |
| **DMZ** | Bloquer | `172.16.20.0/24` | `LAN net` (`192.168.20.0/24`) | Any | Blocage de tout autre flux DMZ → LAN |
| **LAN** | Autoriser | `LAN net` | Any | Any | Accès des postes et serveurs internes (durcissable par VLAN) |

---

## 2. Aide-mémoire des commandes

### 2.1 Active Directory et durcissement (PowerShell sur `SRV-DC-01`)

| Action | Commande PowerShell |
|---|---|
| Vérifier `ms-DS-MachineAccountQuota` | `Get-ADObject (Get-ADDomain).DistinguishedName -Properties ms-DS-MachineAccountQuota` |
| Mettre `ms-DS-MachineAccountQuota` à `0` | `Set-ADDomain -Identity ad.bodaine.fr -Replace @{'ms-DS-MachineAccountQuota' = 0}` |
| Consulter la politique de mots de passe par défaut | `Get-ADDefaultDomainPasswordPolicy` |
| Lister les politiques affinées (FGPP / PSO) | `Get-ADFineGrainedPasswordPolicy -Filter *` |
| Vérifier l'état de la Corbeille AD | `Get-ADOptionalFeature -Filter "Name -like 'Recycle Bin*'"` |
| Vérifier l'état du service Spouleur d'impression | `Get-Service Spooler \| Select-Object Name, Status, StartType` |
| Lire le mot de passe LAPS d'un poste | `Get-LapsADPassword -Identity PC01 -AsPlainText` |
| Vérifier les membres de `Protected Users` | `Get-ADGroupMember -Identity 'Protected Users' \| Select-Object SamAccountName` |
| Vérifier les comptes admin sans flag non délégable | `Get-ADUser -Filter {AdminCount -eq 1} -Properties AccountNotDelegated \| Select-Object SamAccountName, AccountNotDelegated` |
| Forcer l'application des GPO | `gpupdate /force` |
| Vérifier les GPO appliquées sur un poste | `gpresult /r` ou `gpresult /h C:\Temp\gpo.html` |

### 2.2 Serveur Linux et pare-feu UFW (`SRV-METIER-01` et `SRV-BASTION-01`)

| Action | Commande Bash |
|---|---|
| Tester la syntaxe SSH avant redémarrage | `sudo sshd -t` |
| Redémarrer OpenSSH et vérifier son état | `sudo systemctl restart ssh && sudo systemctl status ssh` |
| Vérifier les ports TCP en écoute | `ss -tlnp` |
| Consulter l'état et les règles UFW | `sudo ufw status numbered` |
| Vérifier la syntaxe Nginx et recharger | `sudo nginx -t && sudo systemctl reload nginx` |
| Consulter les journaux d'accès Nginx Guacamole | `sudo tail -f /var/log/nginx/guacamole_access.log` |

### 2.3 Apache Guacamole sous Docker Compose (`SRV-BASTION-01`)

| Action | Commande Bash (dans `/opt/guacamole`) |
|---|---|
| Démarrer ou mettre à jour la pile | `docker compose up -d` |
| Vérifier l'état des conteneurs | `docker compose ps` |
| Lire les journaux de l'application web | `docker compose logs --tail=80 guacamole` |
| Lire les journaux du démon `guacd` | `docker compose logs --tail=80 guacd` |
| Lister les enregistrements de sessions | `ls -lh /opt/guacamole/recordings/` |
| Sauvegarder la base MariaDB | `docker exec guacamole_db mariadb-dump -u root -p'TutoDbRoot-Lab!' guacamole_db > /opt/guacamole/backup-$(date +%F).sql` |

---

## 3. Dépannage courant

| Symptôme | Cause probable | Vérification et solution |
|---|---|---|
| `PC01` ne résout pas `ad.bodaine.fr` lors de la jonction | Serveur DNS du poste mal configuré ou DHCP hyperviseur encore actif | Vérifier `ipconfig /all` : le serveur DNS doit être uniquement `192.168.20.10`. Désactiver le DHCP de l'hyperviseur sur le LAN. |
| Aucune trame observée en partie 3 depuis `KALI-01` | Mauvaise interface réseau (`-I`), pare-feu local ou `PC01` résout un nom existant | Vérifier l'interface avec `ip -br a` (`eth0` ou `enp1s0`) et tester un chemin UNC inexistant (`\\SRV-COMPTA\partage`). |
| Option DHCP 001 (désactivation NetBIOS) ignorée par Windows 11 | Option créée dans la classe `Options Microsoft` au lieu de `Options Microsoft Windows 2000` | Windows 11 envoie la classe vendeur `MSFT 5.0` : créer l'option `001` (valeur `0x2`) dans **Options Microsoft Windows 2000**, puis exécuter `ipconfig /renew` sur `PC01` et vérifier `NetBIOS sur Tcpip : Désactivé`. |
| `Windows LAPS` ne stocke pas le mot de passe ou journalise l'événement `10060` | `PC01` encore dans `CN=Computers` ou `BackupDirectory` réglé sur `1` (Entra ID) au lieu de `2` (Active Directory) | Déplacer `PC01` dans `OU=Postes`, vérifier que la GPO configure `BackupDirectory = 2` (Active Directory), lancer `gpupdate /force` sur `PC01` et vérifier le journal `Microsoft-Windows-LAPS/Operational`. |
| Échec d'authentification AD dans Guacamole (`Stronger authentication required` ou erreur SSL) | Windows Server 2025 impose LDAP signé/TLS (refuse le bind simple TCP 389) ou certificat LDAPS signé en SHA-1 / non présent dans `cacerts` Java | Activer **LDAPS sur TCP 636** avec un certificat **SHA-256** (importé dans `Cert:\LocalMachine\Root` sur le DC), ouvrir TCP 636 dans le pare-feu Windows pour `172.16.20.10` et importer ce certificat dans le *truststore* Java (`cacerts`) du conteneur Guacamole. |
| Erreur `502 Bad Gateway` sur `https://bastion.ad.bodaine.fr` | Conteneur `guacamole` encore en démarrage ou port `8080` non joint par Nginx | Vérifier `docker compose ps` et `curl -I http://127.0.0.1:8080/guacamole/`. Attendre 20–30 s au premier démarrage. |
| Session RDP refusée dans Guacamole (`SRV-DC-01`) | Certificat RDP auto-signé non ignoré ou mode de sécurité incompatible | Dans les paramètres de connexion RDP, sélectionner **NLA** et cocher **Ignorer le certificat du serveur** en environnement de lab (ou importer la CA interne). |
| Aucune vidéo consultable dans *Historique* | Dossier `/record` non monté dans les deux conteneurs (`guacd` et `guacamole`) ou droits d'écriture insuffisants | Vérifier le montage `./recordings:/record:rw` sur `guacd` **et** `./recordings:/record:ro` sur `guacamole` avec `RECORDING_SEARCH_PATH=/record` et `chown 1000:1001 /opt/guacamole/recordings`. |
| Tunnel WireGuard actif mais `https://172.16.20.10` inaccessible (ou pas de *handshake* sur WAN de lab) | Route `AllowedIPs` incomplète, règle pare-feu manquante sur `WG_PRESTA`, ou option `reply-to` active sur un WAN de lab dans le même sous-réseau | Vérifier `AllowedIPs = 172.16.20.10/32, 10.10.20.0/24` sur le client, la règle `Pass TCP 10.10.20.2/32 → 172.16.20.10:443` dans `FW-BODAINE`, et cocher **Disable reply-to** sur la règle WAN `UDP 51820` si le client externe est sur le même sous-réseau WAN que `FW-BODAINE`. |

---

## 4. Glossaire

Bastion d'administration
:   Serveur durci servant de point de passage unique et contrôlé entre les administrateurs ou prestataires et les serveurs internes. Il assure l'authentification forte, le cloisonnement protocolaire et l'enregistrement des sessions.

DMZ (*Demilitarized Zone*)
:   Sous-réseau tampon isolé par le pare-feu entre les réseaux externes (ou VPN) et le réseau interne (LAN), permettant de limiter l'impact d'une compromission d'un service exposé.

FGPP (*Fine-Grained Password Policy*) / PSO
:   Mécanisme Active Directory permettant d'appliquer des règles de mots de passe plus strictes (longueur, verrouillage) à un groupe ou à des comptes spécifiques (par exemple les comptes d'administration) sans modifier la stratégie globale du domaine.

LAPS (*Local Administrator Password Solution*)
:   Fonctionnalité native de Windows Server et Windows 11 qui génère un mot de passe unique et aléatoire pour le compte administrateur local de chaque machine, le stocke chiffré dans Active Directory et le renouvelle automatiquement.

LLMNR (*Link-Local Multicast Name Resolution*)
:   Protocole de résolution de noms local en multidiffusion (UDP 5355) utilisé par Windows lorsque le DNS échoue. Non authentifié, il doit être désactivé dans tout domaine Active Directory.

NetNTLMv2
:   Mécanisme d'authentification défi-réponse (*challenge-response*) de Windows. Le hash capturé sur le réseau ne permet pas un *Pass-the-Hash* direct mais peut être cassé hors ligne ou relayé.

Protected Users
:   Groupe de sécurité intégré d'Active Directory qui interdit l'authentification NTLM, désactive la mise en cache locale des identifiants, impose Kerberos AES et limite la durée de vie des tickets TGT à 4 heures pour ses membres.

SMB Signing
:   Signature cryptographique de chaque paquet SMB afin d'empêcher son altération ou son relais (*NTLM Relay*) par un intermédiaire réseau.

Tiering Model
:   Architecture d'administration en couches (Tier 0 : annuaire et identités ; Tier 1 : serveurs métiers ; Tier 2 : postes utilisateurs) empêchant la fuite des secrets d'un niveau supérieur vers un niveau moins fiable.

TOTP (*Time-based One-Time Password*)
:   Code à usage unique à 6 chiffres renouvelé toutes les 30 secondes, utilisé comme second facteur d'authentification (MFA) en complément du mot de passe.

---

Retour à l'[Accueil du parcours](index.md) · Partie précédente : [10. Défi final](10-defi-final.md)
