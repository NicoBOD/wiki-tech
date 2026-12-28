---
title: "Partie 8 — Déployer le bastion Apache Guacamole (Docker + HTTPS)"
date: 2026-12-17
author: Nicolas BODAINE
tags:
  - guacamole
  - docker
  - nginx
  - bastion
  - dmz
  - travaux-pratiques
difficulty: intermédiaire
os: Debian 13, Apache Guacamole 1.6.0, Docker Compose, Nginx
status: publié
---

# Partie 8 — Déployer le bastion Apache Guacamole (Docker + HTTPS)

!!! abstract "Objectifs de la partie"
    À la fin de cette partie, il sera possible de :

    - déployer la machine **`SRV-BASTION-01`** (Debian 13) dans la **DMZ isolée** (`172.16.20.10/24`) ;
    - installer **Docker Engine** et **Apache Guacamole 1.6.0** (`guacd`, `guacamole`, `mariadb:11`) via **Docker Compose** ;
    - exposer uniquement le port HTTPS (`443`) derrière un **reverse proxy Nginx** configuré pour les WebSockets et les en-têtes de sécurité ;
    - ouvrir uniquement les flux stricts **DMZ → LAN** sur `FW-BODAINE` (RDP `3389`, LDAPS `636`, SSH `22`) ;
    - créer les connexions **`SRV-DC-01 (RDP Admin)`** et **`SRV-METIER-01 (SSH Admin)`** avec **enregistrement vidéo et texte (typescript)**, puis automatiser leur purge à 30 jours.

    **Durée estimée :** 2 h 30 · **Type :** TP · **Machines allumées :** `FW-BODAINE`, `SRV-DC-01`, `SRV-METIER-01`, `SRV-BASTION-01`

---

## 1. Architecture du bastion en DMZ

Un **bastion d'administration** (*jump host* web sans client) centralise tous les accès RDP et SSH vers les serveurs internes. L'utilisateur ne se connecte jamais directement au LAN : son navigateur dialogue uniquement en **HTTPS / WebSocket** avec Nginx en DMZ (`172.16.20.10:443`), et c'est le démon **`guacd`** qui initie les sessions RDP/SSH vers le LAN tout en enregistrant l'intégralité des actions.

![Architecture du bastion Apache Guacamole en DMZ derrière pfSense](images/schema-bastion-guacamole-vpn.svg){ loading=lazy }
/// caption
Chaîne complète du bastion : Nginx termine le chiffrement TLS en DMZ, transmet les WebSockets à Guacamole 1.6.0 sur `127.0.0.1:8080`, et `guacd` ouvre les sessions RDP/SSH strictement autorisées par pfSense vers le LAN.
///

### Pourquoi Docker Compose plutôt qu'une compilation manuelle ?

- **Reproductibilité et mises à jour simples** : les images officielles `guacamole/guacamole:1.6.0` et `guacamole/guacd:1.6.0` embarquent Java, Tomcat et les bibliothèques RDP/SSH à jour sans mélanger de dépôts Debian.
- **Isolation réseau interne** : MariaDB (`3306`) et `guacd` (`4822`) vivent sur un réseau Docker interne (`guacnet`) inaccessible depuis la DMZ ; seul le conteneur `guacamole` écoute sur **`127.0.0.1:8080`** (boucle locale uniquement), servi exclusivement par **Nginx HTTPS**.

---

## 2. Préparer la VM `SRV-BASTION-01` en DMZ

🏰 **Sur l'hyperviseur**, créer la machine virtuelle **`SRV-BASTION-01`** :

- **Ressources** : `2 vCPU`, `4 Go RAM` (profil minimal 16 Go : `2 vCPU`, `2 Go RAM`), disque dynamique `30 Go` ;
- **Réseau** : **1 seule carte réseau** raccordée exclusivement sur **`SECUAD-DMZ`** (jamais de double patte DMZ + LAN !) ;
- **OS** : **Debian 13** minimal (SSH uniquement), compte **`adminlab`** (`TutoSecuAD-Lab!`), IP statique **`172.16.20.10/24`**, passerelle **`172.16.20.254`**, DNS **`172.16.20.254`**.

!!! tip "Résolution DNS interne depuis la DMZ sur `FW-BODAINE`"
    Dans **Services > DNS Resolver** sur `FW-BODAINE`, activer *Enable Forwarding Mode* (vers `1.1.1.1` / `9.9.9.9`) et ajouter un **Domain Override** pour `ad.bodaine.fr` pointant vers `192.168.20.10`. `SRV-BASTION-01` peut ainsi résoudre à la fois les dépôts Debian sur Internet et le contrôleur `srv-dc-01.ad.bodaine.fr`.

---

## 3. Installer Docker Engine et déployer Guacamole 1.6.0

🏰 **Sur `SRV-BASTION-01`** (en SSH comme `adminlab`), installer les prérequis, **Docker Engine** depuis le dépôt officiel Debian, préparer les dossiers d'enregistrements et générer le schéma SQL MariaDB :

```bash
# 1. Prérequis système + Nginx + OpenSSL
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg nginx openssl ufw

# 2. Dépôt officiel Docker pour Debian 13 (Trixie)
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo tee /etc/apt/keyrings/docker.asc >/dev/null
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list >/dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo systemctl enable --now docker
sudo usermod -aG docker adminlab

# 3. Arborescence Guacamole et permissions partagées entre guacd (UID 1000) et guacamole (GID 1001)
sudo mkdir -p /opt/guacamole/{init,db-data,recordings,drive,certs}
sudo chown -R 1000:1001 /opt/guacamole/recordings /opt/guacamole/drive
sudo chmod 2750 /opt/guacamole/recordings

# 4. Générer le script SQL d'initialisation MariaDB depuis l'image officielle 1.6.0
sudo docker run --rm guacamole/guacamole:1.6.0 /opt/guacamole/bin/initdb.sh --mysql \
    | sudo tee /opt/guacamole/init/initdb.sql >/dev/null
```

Créer le fichier `/opt/guacamole/docker-compose.yml` :

```yaml
networks:
  guacnet:
    driver: bridge

services:
  guacd:
    container_name: guacd
    image: guacamole/guacd:1.6.0
    restart: unless-stopped
    networks:
      - guacnet
    volumes:
      - ./drive:/drive:rw
      - ./recordings:/record:rw

  guacamole_db:
    container_name: guacamole_db
    image: mariadb:11
    restart: unless-stopped
    networks:
      - guacnet
    environment:
      MARIADB_ROOT_PASSWORD: 'TutoDbRoot-Lab!'
      MARIADB_DATABASE: 'guacamole_db'
      MARIADB_USER: 'guacamole_user'
      MARIADB_PASSWORD: 'TutoDbGuac-Lab!'
    volumes:
      - ./init:/docker-entrypoint-initdb.d:ro
      - ./db-data:/var/lib/mysql

  guacamole:
    container_name: guacamole
    image: guacamole/guacamole:1.6.0
    restart: unless-stopped
    depends_on:
      - guacd
      - guacamole_db
    networks:
      - guacnet
    ports:
      - '127.0.0.1:8080:8080'
    volumes:
      - ./recordings:/record:ro
    environment:
      GUACD_HOSTNAME: 'guacd'
      MYSQL_HOSTNAME: 'guacamole_db'
      MYSQL_DATABASE: 'guacamole_db'
      MYSQL_USER: 'guacamole_user'
      MYSQL_PASSWORD: 'TutoDbGuac-Lab!'
      RECORDING_SEARCH_PATH: '/record'
      REMOTE_IP_VALVE_ENABLED: 'true'
```

Démarrer la pile et vérifier que les trois conteneurs tournent :

```bash
cd /opt/guacamole
sudo docker compose up -d
sudo docker compose ps
```

Sortie attendue :

```text
NAME           IMAGE                       STATUS
guacamole      guacamole/guacamole:1.6.0   Up
guacamole_db   mariadb:11                  Up
guacd          guacamole/guacd:1.6.0       Up (healthy)
```

---

## 4. Configurer Nginx en reverse proxy HTTPS

🏰 **Sur `SRV-BASTION-01`**, générer un certificat TLS (auto-signé pour le lab, remplacé par Let's Encrypt ou une PKI interne en production) et configurer Nginx avec prise en charge **WebSocket** (`Upgrade` / `Connection`), désactivation du tampon (`proxy_buffering off`) et redirection HTTP → HTTPS :

```bash
sudo mkdir -p /etc/ssl/guacamole
sudo openssl req -x509 -nodes -days 825 -newkey rsa:4096 \
    -keyout /etc/ssl/guacamole/bastion.key \
    -out /etc/ssl/guacamole/bastion.crt \
    -subj '/C=FR/ST=IDF/O=Ecole BODAINE/CN=bastion.ad.bodaine.fr' \
    -addext 'subjectAltName=DNS:bastion.ad.bodaine.fr,IP:172.16.20.10'
sudo chmod 600 /etc/ssl/guacamole/bastion.key

sudo tee /etc/nginx/sites-available/guacamole >/dev/null << 'EOF'
server {
    listen 80;
    server_name bastion.ad.bodaine.fr 172.16.20.10;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name bastion.ad.bodaine.fr 172.16.20.10;

    ssl_certificate     /etc/ssl/guacamole/bastion.crt;
    ssl_certificate_key /etc/ssl/guacamole/bastion.key;
    ssl_protocols       TLSv1.2 TLSv1.3;
    ssl_prefer_server_ciphers on;

    add_header X-Frame-Options SAMEORIGIN;
    add_header X-Content-Type-Options nosniff;
    add_header Strict-Transport-Security "max-age=31536000" always;

    client_max_body_size 100M;

    location / {
        proxy_pass http://127.0.0.1:8080/guacamole/;
        proxy_buffering off;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $http_connection;
        proxy_cookie_path /guacamole/ /;
        access_log /var/log/nginx/guacamole_access.log;
        error_log  /var/log/nginx/guacamole_error.log;
    }
}
EOF

sudo rm -f /etc/nginx/sites-enabled/default
sudo ln -sf /etc/nginx/sites-available/guacamole /etc/nginx/sites-enabled/guacamole
sudo nginx -t
sudo systemctl enable --now nginx
sudo systemctl reload nginx
```

Vérifier l'accès HTTPS localement :

```bash
curl -skI https://172.16.20.10/ | head -n 4
```

Sortie attendue : `HTTP/2 200` servi par `nginx`.

---

## 5. Ouvrir les flux stricts DMZ → LAN sur `FW-BODAINE`

🛡️ **Sur `FW-BODAINE`** (**Firewall > Rules > DMZ**), placer en tête de liste les quatre règles explicites strictement nécessaires au bastion, suivies d'une règle de blocage vers le reste du LAN :

| Ordre | Action | Protocole | Source | Destination | Port | Description |
|:-:|---|---|---|---|---|---|
| 1 | Pass | TCP | `172.16.20.10` | `192.168.20.10` | `3389` | Bastion DMZ vers `SRV-DC-01` RDP |
| 2 | Pass | TCP | `172.16.20.10` | `192.168.20.10` | `636` | Bastion DMZ vers `SRV-DC-01` LDAPS |
| 3 | Pass | TCP | `172.16.20.10` | `192.168.20.20` | `22` | Bastion DMZ vers `SRV-METIER-01` SSH |
| 4 | **Block** (Log) | Any | `DMZ subnets` | `LAN subnets` | `*` | Bloquer tout autre flux DMZ → LAN |

![Règles pare-feu strictes sur l'interface DMZ dans pfSense CE 2.9.2](images/p08-pfsense-regles-dmz.png){ loading=lazy }
/// caption
Règles pare-feu DMZ sur `FW-BODAINE` : seuls les flux explicites depuis `172.16.20.10` vers `SRV-DC-01` (RDP/LDAPS) et `SRV-METIER-01` (SSH) sont autorisés avant la règle de blocage vers le LAN.
///

!!! tip "Vérifier les ports autorisés et bloqués depuis `SRV-BASTION-01`"
    Depuis `SRV-BASTION-01`, tester que `192.168.20.10:3389` et `192.168.20.20:22` répondent, tandis que `192.168.20.10:445` (SMB) est bien bloqué par pfSense.

---

## 6. Configurer Guacamole, les connexions RDP/SSH et les enregistrements

🌐 **Ouvrir `https://172.16.20.10/`** dans un navigateur web (accepter l'avertissement du certificat auto-signé de lab) :

1. Se connecter avec les identifiants par défaut **`guacadmin`** / **`guacadmin`**.
2. **Changer immédiatement le mot de passe** : menu **guacadmin (en haut à droite) > Paramètres > Préférences > Changer le mot de passe** → saisir **`TutoGuacAdm-Lab!`**.
3. Créer les deux connexions dans **Paramètres > Connexions > Nouvelle connexion** :

### Connexion 1 — `SRV-DC-01 (RDP Admin)`

- **Protocole** : `RDP` ;
- **Nom d'hôte** : `192.168.20.10`, **Port** : `3389` ;
- **Mode de sécurité** : `NLA (Network Level Authentication)`, cocher **Ignorer le certificat serveur** (certificat RDP auto-signé du DC) ;
- **Méthode de redimensionnement** : `Mise à jour de l'affichage (display-update)` ;
- **Enregistrement d'écran** :
    - Chemin d'enregistrement : **`/record/${HISTORY_UUID}`** ;
    - Nom d'enregistrement : **`${GUAC_USERNAME}-${GUAC_DATE}-${GUAC_TIME}`** ;
    - Cocher **Créer automatiquement le chemin d'enregistrement** et **Inclure les événements clés**.

![Paramètres réseau et sécurité NLA de la connexion RDP SRV-DC-01 dans Guacamole](images/p08-guacamole-connexion-rdp.png){ loading=lazy }
/// caption
Configuration réseau et sécurité RDP dans Apache Guacamole 1.6.0 : adresse `192.168.20.10:3389`, mode `NLA (Network Level Authentication)` et case *Ignorer le certificat du serveur* cochée en environnement de laboratoire.
///

![Paramètres d'enregistrement d'écran avec /record/${HISTORY_UUID} dans Guacamole](images/p08-guacamole-enregistrement-params.png){ loading=lazy }
/// caption
Paramétrage de l'enregistrement d'écran dans Guacamole : chemin `/record/${HISTORY_UUID}`, création automatique du dossier et capture des événements clavier.
///

### Connexion 2 — `SRV-METIER-01 (SSH Admin)`

- **Protocole** : `SSH` ;
- **Nom d'hôte** : `192.168.20.20`, **Port** : `22` ;
- **Nom d'utilisateur** : `adminlab`, **Clé privée** : coller le contenu complet de la clé privée SSH autorisée sur `SRV-METIER-01` en partie 7 ;
- **Enregistrement d'écran** : mêmes paramètres `/record/${HISTORY_UUID}` et `${GUAC_USERNAME}-${GUAC_DATE}-${GUAC_TIME}` ;
- **Typescript (enregistrement texte)** :
    - Chemin Typescript : **`/record/${HISTORY_UUID}`** ;
    - Nom Typescript : **`${GUAC_USERNAME}-${GUAC_DATE}-${GUAC_TIME}.txt`** ;
    - Cocher **Créer automatiquement le chemin Typescript**.

![Accueil Apache Guacamole 1.6.0 avec les deux connexions configurées](images/p08-guacamole-accueil.png){ loading=lazy }
/// caption
Portail web Apache Guacamole 1.6.0 en HTTPS affichant les deux connexions administrateur : `SRV-DC-01 (RDP Admin)` et `SRV-METIER-01 (SSH Admin)`.
///

### Tester une session SSH enregistrée et vérifier l'historique

1. Cliquer sur **`SRV-METIER-01 (SSH Admin)`** : le terminal SSH s'ouvre dans le navigateur grâce à la clé privée Ed25519 (sans mot de passe).
2. Exécuter `hostname; id; ls -la /srv/scolarite-rh`, puis quitter proprement avec `exit`.

    ![Session SSH en direct sur SRV-METIER-01 dans le navigateur Apache Guacamole](images/p08-guacamole-ssh-session.png){ loading=lazy }
    /// caption
    Session SSH en direct sur `SRV-METIER-01` authentifiée par clé via Apache Guacamole 1.6.0.
    ///

3. Ouvrir **Paramètres > Historique** : la session apparaît avec sa durée, l'adresse IP distante (transmise par Nginx grâce à `REMOTE_IP_VALVE_ENABLED=true`) et le bouton bleu **`Voir ▶`** permettant de rejouer la vidéo de la session directement dans le navigateur !

![Historique des sessions enregistrées dans Apache Guacamole 1.6.0](images/p08-guacamole-historique.png){ loading=lazy }
/// caption
Historique Guacamole 1.6.0 : la session SSH est tracée avec son horodatage, sa durée, l'IP source et le lecteur vidéo intégré (`Voir ▶`).
///

🏰 **Sur `SRV-BASTION-01`**, vérifier les fichiers générés dans `/opt/guacamole/recordings/` :

```bash
ls -laR /opt/guacamole/recordings/
```

On observe un dossier nommé selon l'UUID de session contenant le flux graphique, le fichier texte `.txt` (rejouable ou auditable au `grep`) et le fichier `.txt.timing`.

---

## 7. Automatiser la purge des enregistrements au-delà de 30 jours

Les enregistrements vidéo peuvent vite saturer le disque du bastion si aucune politique de rétention n'est prévue.

🏰 **Sur `SRV-BASTION-01`**, déployer un script de purge quotidien via `cron` :

```bash
sudo tee /usr/local/bin/purge-guacamole-recordings.sh >/dev/null << 'EOF'
#!/usr/bin/env bash
set -euo pipefail
RECORDINGS_DIR="/opt/guacamole/recordings"
LOG_FILE="/var/log/guacamole-purge.log"
DATE=$(date '+%Y-%m-%d %H:%M:%S')
COUNT=$(find "$RECORDINGS_DIR" -type f -mtime +30 | wc -l)
find "$RECORDINGS_DIR" -type f -mtime +30 -delete
find "$RECORDINGS_DIR" -mindepth 1 -type d -empty -delete
echo "[$DATE] Purge : $COUNT fichier(s) supprimé(s) — Espace occupé : $(du -sh "$RECORDINGS_DIR" | cut -f1)" >> "$LOG_FILE"
EOF

sudo chmod +x /usr/local/bin/purge-guacamole-recordings.sh
echo "0 2 * * * root /usr/local/bin/purge-guacamole-recordings.sh" | sudo tee /etc/cron.d/guacamole-purge >/dev/null

# Test immédiat du script
sudo /usr/local/bin/purge-guacamole-recordings.sh
cat /var/log/guacamole-purge.log
```

---

## 8. Vérification de fin de partie

| Contrôle | Résultat attendu |
|---|---|
| Conteneurs Docker (`docker compose ps`) | `guacd`, `guacamole_db`, `guacamole` tous `Up` |
| Port `8080` non exposé sur la DMZ | Écoute uniquement sur `127.0.0.1:8080` (`ss -tlnp`) |
| Reverse proxy Nginx HTTPS | `https://172.16.20.10/` renvoie `HTTP/2 200` ; HTTP `80` redirige en `301` vers HTTPS |
| Connexion SSH vers `SRV-METIER-01` | Ouverte par clé sans mot de passe ; enregistrement graphique + `.txt` présents dans `/opt/guacamole/recordings/` |
| Lecture dans Guacamole | Bouton **`Voir ▶`** visible dans **Paramètres > Historique** |

🛟 **Instantané conseillé — `05-bastion-pret`** : prendre l'instantané **`05-bastion-pret`** sur `SRV-BASTION-01` et `FW-BODAINE`.

---

## Questions de révision

1. **Pourquoi lier le port `8080` de Guacamole sur `127.0.0.1:8080:8080` plutôt que `8080:8080` dans `docker-compose.yml` ?**

    ??? success "Réponse"
        Sans le préfixe `127.0.0.1:`, Docker expose le port `8080` sur toutes les interfaces (y compris la DMZ) et contourne souvent les règles UFW par défaut via `iptables`. Le lier à `127.0.0.1` garantit que tout le trafic passe obligatoirement par Nginx en HTTPS (`443`).

2. **Pourquoi monter `./recordings` en lecture-écriture (`:rw`) dans `guacd` et en lecture seule (`:ro`) dans `guacamole` ?**

    ??? success "Réponse"
        C'est `guacd` qui capture et écrit les fichiers d'enregistrement pendant la session RDP/SSH. L'application web `guacamole` n'a besoin que de les lire pour proposer le bouton `Voir ▶` dans l'historique : le montage `:ro` applique le principe du moindre privilège.

3. **À quoi sert la directive `proxy_buffering off;` dans la configuration Nginx de Guacamole ?**

    ??? success "Réponse"
        Guacamole transmet un flux graphique et clavier temps réel via WebSockets. Si Nginx met les réponses en mémoire tampon (*buffering*), la session RDP ou SSH subit une forte latence ou se fige.

---

[← Partie 7 : Implémenter le Tiering Model et durcir SSH](07-implementer-tiering-model-et-durcir-ssh.md) · [Accueil du parcours](index.md) · [Partie 9 : Connecter AD, MFA TOTP et VPN WireGuard →](09-connecter-guacamole-ad-totp-et-vpn-wireguard.md)
