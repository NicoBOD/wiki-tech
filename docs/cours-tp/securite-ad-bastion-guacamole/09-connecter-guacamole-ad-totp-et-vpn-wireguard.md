---
title: "Partie 9 — Connecter Guacamole à AD (LDAPS), MFA TOTP et VPN WireGuard"
date: 2026-12-17
author: Nicolas BODAINE
tags:
  - guacamole
  - ldaps
  - mfa
  - totp
  - wireguard
  - pfsense
  - travaux-pratiques
difficulty: intermédiaire
os: Windows Server 2025, Debian 13, pfSense CE 2.9.2, Kali Linux 2025.3, Apache Guacamole 1.6.0
status: publié
---

# Partie 9 — Connecter Guacamole à AD (LDAPS), MFA TOTP et VPN WireGuard

!!! abstract "Objectifs de la partie"
    À la fin de cette partie, il sera possible de :

    - activer **LDAPS chiffré (TCP 636, SHA-256)** sur Windows Server 2025 (`SRV-DC-01`) et importer le certificat dans le magasin de confiance Java de Guacamole ;
    - raccorder **Apache Guacamole 1.6.0** à Active Directory avec le compte lecture seule **`svc-guacamole`** et mapper automatiquement le groupe **`GG_Prestataires`** ;
    - imposer la **double authentification MFA TOTP** et vérifier le cloisonnement de la vue du compte **`prestataire.backup`** ;
    - déployer le paquet **WireGuard** sur `FW-BODAINE` (pfSense CE 2.9.2) avec des règles pare-feu strictes (`10.10.20.2 → 172.16.20.10:443` uniquement, blocage `VPN → LAN`) ;
    - valider l'accès complet de bout en bout depuis un poste externe en WAN et vérifier l'impossibilité de joindre le LAN en direct.

    **Durée estimée :** 2 h 30 · **Type :** TP · **Machines allumées :** `FW-BODAINE`, `SRV-DC-01`, `SRV-METIER-01`, `SRV-BASTION-01`, `KALI-01` (en mode poste externe WAN)

---

## 1. Activer LDAPS chiffré (TCP 636) sur Windows Server 2025

Par défaut, **Windows Server 2025 exige la signature ou le chiffrement TLS** pour les liaisons LDAP simples et rejette les connexions en clair sur le port `389` (`LdapErr: The server requires binds to turn on integrity checking if SSL\TLS are not already active`).

Plutôt que d'affaiblir le contrôleur de domaine, on active **LDAPS (TCP 636)** avec un certificat serveur **SHA-256** (indispensable : Java 21 dans Guacamole 1.6.0 rejette SHA-1 !).

🪟 **Sur `SRV-DC-01`** (PowerShell administrateur) :

```powershell
# 1. Générer un certificat Server Authentication SHA-256 pour LDAPS
$cert = New-SelfSignedCertificate `
    -DnsName 'srv-dc-01.ad.bodaine.fr', 'ad.bodaine.fr', '192.168.20.10' `
    -CertStoreLocation 'Cert:\LocalMachine\My' `
    -KeyExportPolicy Exportable -KeySpec KeyExchange -KeyLength 2048 `
    -HashAlgorithm SHA256 -NotAfter (Get-Date).AddYears(3) `
    -TextExtension @('2.5.29.37={text}1.3.6.1.5.5.7.3.1')

# 2. Exporter le certificat et l'importer dans LocalMachine\Root (indispensable pour que Schannel active le port 636)
Export-Certificate -Cert $cert -FilePath 'C:\Outils\dc01-ldaps.cer' -Force | Out-Null
Import-Certificate -FilePath 'C:\Outils\dc01-ldaps.cer' -CertStoreLocation 'Cert:\LocalMachine\Root' | Out-Null

# 3. Ouvrir le port TCP 636 uniquement pour SRV-BASTION-01 (172.16.20.10) et redémarrer NTDS
New-NetFirewallRule -DisplayName 'LDAPS-Bastion-DMZ' -Direction Inbound `
    -Protocol TCP -LocalPort 636 -RemoteAddress 172.16.20.10 -Action Allow | Out-Null
Restart-Service NTDS -Force

# 4. Vérifier que le port 636 écoute bien
Test-NetConnection 127.0.0.1 -Port 636 | Select-Object TcpTestSucceeded
```

!!! info "En production"
    Dans un environnement de production doté d'une autorité de certification interne (AD CS ou PKI d'entreprise), ce certificat est délivré automatiquement aux contrôleurs de domaine par modèle *Contrôleur de domaine / Authentification Kerberos*, et c'est le certificat racine de la PKI que l'on importe dans Guacamole.

---

## 2. Lier Apache Guacamole 1.6.0 à AD (LDAPS) et activer MFA TOTP

### Créer le groupe miroir `GG_Prestataires` dans Guacamole

🌐 **Dans l'interface Guacamole (`https://172.16.20.10/`)** connecté en `guacadmin` :

1. Aller dans **Paramètres > Groupes > Nouveau groupe**.
2. Saisir exactement **`GG_Prestataires`** (même casse que le groupe Active Directory !).
3. Dans la section **Connexions**, cocher **`SRV-DC-01 (RDP Admin)`** et **`SRV-METIER-01 (SSH Admin)`**, ne cocher **aucun** privilège d'administration Guacamole, puis cliquer sur **Enregistrer**.

![Configuration du groupe miroir GG_Prestataires dans Apache Guacamole 1.6.0](images/p09-guacamole-groupes-ad.png){ loading=lazy }
/// caption
Groupe miroir `GG_Prestataires` dans Apache Guacamole 1.6.0 : nom identique au groupe Active Directory, MFA TOTP conservé actif et aucune permission d'administration cochée (seules les connexions autorisées sont cochées plus bas).
///

### Importer le certificat LDAPS dans le magasin Java et activer LDAP + TOTP

🏰 **Sur `SRV-BASTION-01`**, récupérer le certificat `dc01-ldaps.cer` (converti en PEM avec `openssl x509 -inform DER -in dc01-ldaps.cer -outform PEM -out /opt/guacamole/certs/dc01-ldaps.crt`), l'importer dans une copie du magasin `cacerts` Java de Guacamole :

```bash
sudo mkdir -p /opt/guacamole/certs
# Après avoir copié /opt/guacamole/certs/dc01-ldaps.crt (format PEM, SHA-256) :
sudo docker cp guacamole:/opt/java/openjdk/lib/security/cacerts /opt/guacamole/certs/cacerts
sudo docker run --rm --user 0 -v /opt/guacamole/certs:/certs guacamole/guacamole:1.6.0 \
    keytool -importcert -noprompt -trustcacerts -alias srv-dc-01-ldaps \
    -file /certs/dc01-ldaps.crt -keystore /certs/cacerts -storepass changeit
sudo chmod 644 /opt/guacamole/certs/cacerts
```

Mettre à jour `/opt/guacamole/docker-compose.yml` pour ajouter `extra_hosts`, le montage de `cacerts`, les variables **LDAPS 636** (`svc-guacamole`) et **MFA TOTP** :

```yaml
  guacamole:
    container_name: guacamole
    image: guacamole/guacamole:1.6.0
    restart: unless-stopped
    depends_on:
      - guacd
      - guacamole_db
    networks:
      - guacnet
    extra_hosts:
      - 'srv-dc-01.ad.bodaine.fr:192.168.20.10'
    ports:
      - '127.0.0.1:8080:8080'
    volumes:
      - ./recordings:/record:ro
      - ./certs/cacerts:/opt/java/openjdk/lib/security/cacerts:ro
    environment:
      GUACD_HOSTNAME: 'guacd'
      MYSQL_HOSTNAME: 'guacamole_db'
      MYSQL_DATABASE: 'guacamole_db'
      MYSQL_USER: 'guacamole_user'
      MYSQL_PASSWORD: 'TutoDbGuac-Lab!'
      MYSQL_AUTO_CREATE_ACCOUNTS: 'true'
      RECORDING_SEARCH_PATH: '/record'
      REMOTE_IP_VALVE_ENABLED: 'true'
      # Authentification LDAPS chiffrée (TCP 636) via le compte lecture seule svc-guacamole
      LDAP_HOSTNAME: 'srv-dc-01.ad.bodaine.fr'
      LDAP_PORT: '636'
      LDAP_ENCRYPTION_METHOD: 'ssl'
      LDAP_USER_BASE_DN: 'OU=Ecole_BODAINE,DC=ad,DC=bodaine,DC=fr'
      LDAP_USERNAME_ATTRIBUTE: 'sAMAccountName'
      LDAP_SEARCH_BIND_DN: 'CN=svc-guacamole,OU=Comptes_Service,OU=Ecole_BODAINE,DC=ad,DC=bodaine,DC=fr'
      LDAP_SEARCH_BIND_PASSWORD: 'TutoSvcGuac-Lab!'
      LDAP_GROUP_BASE_DN: 'OU=Ecole_BODAINE,DC=ad,DC=bodaine,DC=fr'
      LDAP_GROUP_NAME_ATTRIBUTE: 'cn'
      LDAP_MEMBER_ATTRIBUTE: 'member'
      # Double authentification MFA TOTP
      TOTP_ENABLED: 'true'
      TOTP_ISSUER: 'Bastion Ecole BODAINE'
```

Appliquer et vérifier dans les journaux que les extensions `ban`, `mysql`, `ldap`, `totp` et `recording-storage` sont toutes chargées :

```bash
cd /opt/guacamole
sudo docker compose up -d --force-recreate guacamole
sudo docker logs --tail 25 guacamole | grep -i Extension
```

### Enrôler et vérifier le compte `prestataire.backup`

🌐 **Ouvrir `https://172.16.20.10/`** dans une fenêtre privée et se connecter avec **`prestataire.backup`** / **`TutoPresta-Lab!`** :

1. Guacamole vérifie le mot de passe en **LDAPS 636** auprès de `SRV-DC-01`, puis affiche immédiatement l'écran d'**enrôlement MFA TOTP**.
2. Scanner le QR code avec une application TOTP (Aegis, FreeOTP, Microsoft/Google Authenticator) et saisir le code à 6 chiffres.

    ![Enrôlement MFA TOTP lors de la première connexion de prestataire.backup](images/p09-guacamole-totp-enrolement.png){ loading=lazy }
    /// caption
    Enrôlement MFA TOTP imposé par Guacamole 1.6.0 dès la première connexion AD de `prestataire.backup` (QR code volontairement flouté).
    ///

3. Une fois le code validé, le prestataire accède **uniquement** aux deux connexions attribuées au groupe `GG_Prestataires`, sans accès aux paramètres d'administration du bastion :

![Vue cloisonnée du compte AD prestataire.backup dans Apache Guacamole](images/p09-guacamole-prestataire-vue.png){ loading=lazy }
/// caption
Portail cloisonné pour `prestataire.backup` : authentification AD + MFA TOTP réussie, accès limité aux deux connexions héritées de `GG_Prestataires`.
///

---

## 3. Déployer le tunnel VPN WireGuard sur `FW-BODAINE`

Pour éviter d'exposer le port HTTPS du bastion directement sur Internet, le prestataire doit d'abord monter un **tunnel VPN WireGuard** chiffré vers `FW-BODAINE` (`192.168.8.250:51820`), qui ne l'autorise ensuite **que** vers `172.16.20.10:443`.

### Installer le paquet et créer le tunnel sur pfSense CE 2.9.2

🛡️ **Dans l'interface web de `FW-BODAINE`** (`https://172.16.20.254` ou `https://192.168.20.254`) :

1. **System > Package Manager > Available Packages** : rechercher et installer **`WireGuard`** (`pfSense-pkg-WireGuard`).
2. **VPN > WireGuard > Settings** : cocher **Enable WireGuard**, puis **Save**.
3. **VPN > WireGuard > Tunnels > Add Tunnel** :
    - **Description** : `VPN Prestataires Bastion` ;
    - **Listen Port** : **`51820`** ;
    - **Interface Keys** : cliquer sur **Generate** (copier la **clé publique** de `FW-BODAINE` pour le client) ;
    - Cliquer sur **Save Tunnel** (crée l'interface **`tun_wg0`**).
4. **Interfaces > Assignments** : assigner `tun_wg0`, cliquer sur la nouvelle interface (`OPT2`), cocher **Enable interface**, renseigner :
    - **Description** : **`WG_PRESTA`** ;
    - **IPv4 Configuration Type** : `Static IPv4` ;
    - **IPv4 Address** : **`10.10.20.1 / 24`** ;
    - **Save** puis **Apply Changes**.
5. **VPN > WireGuard > Peers > Add Peer** :
    - **Tunnel** : `tun_wg0` ;
    - **Description** : `Poste externe prestataire.backup` ;
    - **Public Key** : coller la clé publique générée sur le poste externe (`wg genkey | tee private.key | wg pubkey`) ;
    - **Allowed IPs** : **`10.10.20.2 / 32`** ;
    - **Save Peer**, puis **Apply Changes**.

![Tunnel WireGuard tun_wg0 configuré sur pfSense CE 2.9.2](images/p09-pfsense-wireguard-tunnel.png){ loading=lazy }
/// caption
Vue `VPN > WireGuard > Tunnels` sur `FW-BODAINE` : le tunnel `tun_wg0` écoute sur `UDP 51820`, est rattaché à l'interface `WG_PRESTA (opt2)` et référence un pair autorisé.
///

![Assignation des quatre interfaces WAN, LAN, DMZ et WG_PRESTA dans pfSense](images/p02-pfsense-interfaces.png){ loading=lazy }
/// caption
Vue `Interfaces > Assignments` sur `FW-BODAINE` une fois l'interface `WG_PRESTA` assignée au tunnel `tun_wg0` aux côtés de `WAN`, `LAN` et `DMZ`.
///

### Appliquer les règles pare-feu strictes (WAN et `WG_PRESTA`)

🛡️ **Dans Firewall > Rules > WAN**, ajouter :

- **Action** : `Pass`, **Protocol** : `UDP`, **Source** : `Any`, **Destination** : `WAN address`, **Port** : **`51820`**, Description : `WG_PRESTA Entrant UDP 51820`.

!!! warning "Point important en laboratoire (client sur le même sous-réseau WAN)"
    Si votre poste externe de test partage le même sous-réseau NAT que l'interface WAN de pfSense (`192.168.8.0/24`), cliquer sur **Display Advanced** dans cette règle WAN et cocher **Disable reply-to**. Sans cette option, pfSense renvoie les paquets de réponse WireGuard à la passerelle WAN (`192.168.8.1` sous VirtualBox / QEMU-KVM, ou `192.168.8.2` sous VMware Workstation) au lieu de répondre directement au poste client (`192.168.8.50`).

🛡️ **Dans Firewall > Rules > `WG_PRESTA`**, créer les **trois règles** dans cet ordre exact :

| Ordre | Action | Protocole | Source | Destination | Port | Description |
|:-:|---|---|---|---|---|---|
| 1 | **Pass** | TCP | `10.10.20.2` | `172.16.20.10` | `443` (HTTPS) | `WG_PRESTA vers Bastion HTTPS 443` |
| 2 | **Block** (Log) | Any | `WG_PRESTA subnets` | `LAN subnets` | `*` | `WG_PRESTA Bloquer acces LAN interne` |
| 3 | **Block** (Log) | Any | `WG_PRESTA subnets` | `Any` | `*` | `WG_PRESTA Bloquer tout autre flux` |

![Règles pare-feu strictes sur l'interface WG_PRESTA dans pfSense CE 2.9.2](images/p09-pfsense-regles-wireguard.png){ loading=lazy }
/// caption
Règles pare-feu de l'interface `WG_PRESTA` sur `FW-BODAINE` : seul le port HTTPS 443 du bastion DMZ est autorisé (33 KiB passés) ; les tentatives directes vers le LAN sont bloquées et journalisées (960 B bloqués).
///

---

## 4. Valider l'accès complet depuis un poste externe

🐉 **Basculer la carte réseau de `KALI-01`** sur le réseau **WAN** (`NAT` / `default`) avec l'adresse **`192.168.8.50/24`** (passerelle **`192.168.8.1`** sous VirtualBox / QEMU-KVM, ou **`192.168.8.2`** sous VMware Workstation), afin de simuler le PC du prestataire à l'extérieur de l'école.

### Créer la configuration cliente `/etc/wireguard/wg0.conf`

```bash
# Générer la paire de clés du poste externe (ne jamais partager la clé privée)
wg genkey | sudo tee /etc/wireguard/client.key | wg pubkey
sudo chmod 600 /etc/wireguard/client.key

# Créer /etc/wireguard/wg0.conf (remplacer les clés par vos valeurs réelles)
sudo tee /etc/wireguard/wg0.conf >/dev/null << 'EOF'
[Interface]
PrivateKey = <CLE_PRIVEE_DU_CLIENT>
Address = 10.10.20.2/32

[Peer]
PublicKey = <CLE_PUBLIQUE_DE_FW_BODAINE>
Endpoint = 192.168.8.250:51820
AllowedIPs = 172.16.20.10/32, 10.10.20.0/24
PersistentKeepalive = 25
EOF
sudo chmod 600 /etc/wireguard/wg0.conf
```

### Exécuter les quatre tests de validation

```bash
# 1. SANS tunnel WireGuard : le bastion en DMZ est injoignable
curl -skI --max-time 3 https://172.16.20.10/
# Résultat attendu : échec / timeout

# 2. Monter le tunnel WireGuard et vérifier le handshake
sudo wg-quick up wg0
sudo wg show wg0

# 3. AVEC tunnel WireGuard : le bastion HTTPS répond en HTTP/2 200
curl -skI --max-time 5 https://172.16.20.10/ | head -n 4

# 4. Même en forçant une route vers 192.168.20.0/24 dans le tunnel, le LAN reste BLOQUÉ par pfSense
nc -zv -w 2 192.168.20.10 3389
nc -zv -w 2 192.168.20.20 22
# Résultat attendu : Connection timed out sur les deux ports !
```

Sortie vérifiée sur `KALI-01` :

```text
HTTP/2 200
server: nginx
interface: wg0
  endpoint: 192.168.8.250:51820
  latest handshake: Now
  transfer: 6.11 KiB received, 11.01 KiB sent
(UNKNOWN) [192.168.20.10] 3389 (ms-wbt-server) : Connection timed out
(UNKNOWN) [192.168.20.20] 22 (ssh) : Connection timed out
```

Sur `FW-BODAINE`, l'onglet **VPN > WireGuard > Status** confirme le tunnel actif (`↑ tun_wg0`, 1 pair connecté, compteurs RX/TX incrémentés) :

![Statut du tunnel WireGuard actif sur pfSense CE 2.9.2](images/p09-pfsense-wireguard-status.png){ loading=lazy }
/// caption
Statut WireGuard sur `FW-BODAINE` : le tunnel `tun_wg0` (`WG_PRESTA`, port UDP 51820) est actif avec un trafic bidirectionnel confirmé.
///

Enfin, couper le tunnel avec `sudo wg-quick down wg0` et confirmer que `https://172.16.20.10/` redevient immédiatement inaccessible.

---

## 5. Vérification de fin de partie

| Test de bout en bout | Résultat attendu |
|---|---|
| Liaison LDAPS `SRV-BASTION-01 → SRV-DC-01:636` | Certificat SHA-256 validé, `svc-guacamole` lie sans erreur |
| Authentification AD + MFA TOTP (`prestataire.backup`) | QR code enrôlé, 6 chiffres validés, 2 connexions visibles sans menu Admin |
| Tunnel WireGuard actif (`10.10.20.2 → 192.168.8.250:51820`) | `https://172.16.20.10/` renvoie `HTTP/2 200` |
| Accès direct `VPN → LAN` (`192.168.20.10:3389`, `192.168.20.20:22`) | **Bloqué** et journalisé sur `FW-BODAINE` |
| Coupure du tunnel (`wg-quick down wg0`) | `https://172.16.20.10/` injoignable |

🛟 **Instantané conseillé — `06-lab-complet`** : prendre l'instantané **`06-lab-complet`** sur toutes les machines virtuelles (`FW-BODAINE`, `SRV-DC-01`, `SRV-METIER-01`, `PC01`, `SRV-BASTION-01`, `KALI-01`).

---

## Questions de révision

1. **Pourquoi Windows Server 2025 refuse-t-il une authentification LDAP simple sur le port `389` depuis Guacamole ?**

    ??? success "Réponse"
        Windows Server 2025 impose par défaut la signature ou le chiffrement TLS des liaisons LDAP afin d'empêcher la transmission en clair des mots de passe sur le réseau. Il faut donc activer LDAPS (TCP 636) avec un certificat SHA-256 et importer ce certificat dans le magasin de confiance Java de Guacamole.

2. **Comment Apache Guacamole sait-il quelles connexions afficher à `prestataire.backup` sans devoir le recréer manuellement dans MariaDB ?**

    ??? success "Réponse"
        Guacamole fait correspondre le nom du groupe Active Directory retourné par LDAPS (`GG_Prestataires`) avec le groupe portant **exactement le même nom** dans MariaDB. De plus, l'option `MYSQL_AUTO_CREATE_ACCOUNTS=true` crée automatiquement l'entrée utilisateur en base lors de la première connexion afin d'y stocker sa clé secrète TOTP.

3. **Un prestataire modifie localement son fichier `wg0.conf` pour ajouter `192.168.20.0/24` dans `AllowedIPs` : peut-il contourner le bastion ?**

    ??? success "Réponse"
        Non. `AllowedIPs` côté client ne contrôle que la table de routage locale du client. Dès que les paquets à destination du LAN atteignent `tun_wg0` sur `FW-BODAINE`, la règle pare-feu **`Block WG_PRESTA → LAN`** les rejette et les journalise immédiatement.

---

[← Partie 8 : Déployer le bastion Guacamole (Docker + HTTPS)](08-deployer-bastion-guacamole-docker-https.md) · [Accueil du parcours](index.md) · [Partie 10 : Défi final →](10-defi-final.md)
