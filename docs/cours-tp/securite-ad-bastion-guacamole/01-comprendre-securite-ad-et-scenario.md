---
title: "Cours : comprendre la sécurité Active Directory, l'attaque LLMNR/NTLMv2 et le scénario École BODAINE"
date: 2026-12-17
author: Nicolas BODAINE
tags:
  - active-directory
  - cybersecurite
  - llmnr
  - ntlm
  - guacamole
  - cours
difficulty: intermédiaire
os: Windows Server 2025, Windows 11, Debian 13, pfSense CE 2.9.2, Kali Linux 2025.3
status: publié
---

# 1. Comprendre la sécurité Active Directory, l'attaque LLMNR/NTLMv2 et le scénario

!!! abstract "Résumé"
    Cette première partie pose le **scénario fil rouge** du parcours (un incident interne au sein de l'**École BODAINE**) et explique les mécanismes techniques qui permettent de compromettre un domaine Active Directory installé avec ses réglages par défaut : résolution de noms en multidiffusion (**LLMNR**, **NBT-NS**, **mDNS**), authentification **NetNTLMv2**, cassage hors ligne et failles de configuration récurrentes. Elle introduit aussi les trois grands axes de défense déployés dans les TP suivants : **durcissement AD**, **modèle de Tiering** et **bastion Apache Guacamole** isolé en DMZ derrière un **VPN WireGuard**.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 1 h 30 |
| Version décrite | Active Directory (Windows Server 2025), MITRE ATT&CK, référentiel ANSSI |
| Place dans le parcours | Partie 1 sur 10 du parcours [Audit, durcissement Active Directory et bastion Apache Guacamole](index.md) |
| Dernière mise à jour | 2026-12-17 |

---

## 1. Le scénario fil rouge : l'incident de l'École BODAINE

L'**École BODAINE** est une grande école d'ingénieurs proposant des cursus techniques (système, réseau, cybersécurité, intelligence artificielle). Son système d'information repose sur un annuaire **Active Directory** (`ad.bodaine.fr`, nom NetBIOS `BODAINE`) hébergé sur un contrôleur de domaine unique (`SRV-DC-01`) et sur un serveur métier Linux (`SRV-METIER-01`) qui stocke les dossiers de scolarité et de ressources humaines.

L'organisation s'articule autour de trois équipes internes et de deux profils externes ou temporaires :

| Service / Rôle | Unité d'organisation (OU) | Groupe global | Comptes du domaine |
|---|---|---|---|
| **DSI / IT** | `OU=IT,OU=Ecole_BODAINE` | `GG_IT` | `nicolas.bodaine`, `claire.moreau` |
| **Scolarité & RH** | `OU=RH,OU=Ecole_BODAINE` | `GG_RH` | `sophie.laurent`, `marc.dubois` |
| **Laboratoire R&D / Pédagogie** | `OU=RD,OU=Ecole_BODAINE` | `GG_RD` | `nadia.khelifi`, `julien.mercier` |
| **Collaborateur temporaire RH** | `OU=Temporaires,OU=Ecole_BODAINE` | `GG_Temporaires` | `lucas.martin` |
| **Prestataire de sauvegarde** | `OU=Prestataires,OU=Ecole_BODAINE` | `GG_Prestataires` | `prestataire.backup` |

### 1.1 Ce qui s'est produit

Lors d'un renfort ponctuel au service RH, un collaborateur temporaire (`lucas.martin`) s'est vu accorder par facilité un accès `root` sur le serveur métier `SRV-METIER-01`. Quelques jours plus tard, l'équipe informatique constate une exfiltration de fichiers sensibles de la scolarité et des anomalies sur le domaine : **le compte `Administrateur` du domaine a été compromis**.

Les premières constatations révèlent un enchaînement classique, sans aucune vulnérabilité logicielle (*zero-day*) :

1. Un poste non maîtrisé a été branché sur le réseau interne plat (`192.168.20.0/24`, sans contrôle d'accès réseau 802.1X ni segmentation par VLAN).
2. Un utilisateur standard a même pu joindre une machine au domaine sans aucun privilège d'administration (`ms-DS-MachineAccountQuota = 10` par défaut).
3. Une écoute réseau passive a exploité **LLMNR / NBT-NS** pour intercepter un hash d'authentification **NetNTLMv2** du compte `Administrateur`.
4. Le mot de passe étant faible, le hash a été cassé **hors ligne** en quelques secondes, sans déclencher d'alerte sur le contrôleur de domaine.
5. En parallèle, le prestataire externe de sauvegarde (`prestataire.backup`) accédait aux serveurs internes sans point de contrôle centralisé ni enregistrement des sessions.

### 1.2 La mission à accomplir dans ce parcours

![Architecture cible du laboratoire École BODAINE](images/schema-architecture-lab.svg){ loading=lazy }
/// caption
Architecture du laboratoire École BODAINE : réseau interne LAN (192.168.20.0/24), zone démilitarisée DMZ (172.16.20.0/24) et accès prestataire chiffré par WireGuard (10.10.20.0/24) vers le bastion Apache Guacamole.
///

Quatre objectifs structurent les travaux pratiques :

- **Reproduire l'attaque** (partie 3) pour prouver le risque à la direction technique et comprendre exactement ce qu'il faut bloquer.
- **Auditer Active Directory** avec **PingCastle** (partie 4), puis **durcir** les protocoles réseau, la gestion des comptes, les mots de passe locaux (**Windows LAPS**) et la journalisation (parties 5 et 6).
- **Cloisonner les privilèges** en déployant un **modèle de Tiering** (Tier 0, Tier 1, Tier 2) et en sécurisant l'accès SSH du serveur métier Linux (partie 7).
- **Encadrer l'accès prestataire** par un **bastion Apache Guacamole 1.6.0** en DMZ (Docker + Nginx HTTPS + LDAP AD + MFA TOTP + enregistrement vidéo) accessible uniquement à travers un **tunnel VPN WireGuard** (parties 8 et 9).

---

## 2. Pourquoi un Active Directory « par défaut » est vulnérable

À l'installation, Windows Server privilégie la **compatibilité ascendante** avec d'anciens postes, applications ou imprimantes réseau. Plusieurs réglages historiques restent donc ouverts par défaut tant qu'un administrateur ne les durcit pas explicitement :

| Réglage par défaut | Risque concret | Référence |
|---|---|---|
| **LLMNR** et **NBT-NS** actifs sur les postes Windows | Interception de requêtes de résolution de noms sur le LAN et vol de hashes NetNTLMv2 | MITRE ATT&CK `T1557.001` |
| **NTLMv1 / LM** tolérés par les contrôleurs de domaine | Authentification cryptographiquement cassée (tables arc-en-ciel, relais facilité) | ANSSI — Recommandation NTLM |
| **SMB Signing** non exigé sur les postes et serveurs membres | Relais NTLM (*NTLM Relay*) vers un autre serveur sans même casser le mot de passe | MITRE ATT&CK `T1557.001` |
| Service **Spouleur d'impression** (`Spooler`) actif sur le DC | Vecteur de coercition d'authentification (*PrinterBug* / `MS-RPRN`) vers une machine attaquante | MITRE ATT&CK `T1187` |
| **`ms-DS-MachineAccountQuota = 10`** | Tout utilisateur authentifié peut créer jusqu'à 10 comptes ordinateurs dans le domaine | PingCastle `S-ADRegistration` |
| **Aucun LAPS** déployé | Mot de passe du compte administrateur local souvent identique sur tout le parc (mouvement latéral *Pass-the-Hash*) | MITRE ATT&CK `T1078.003` |
| **Politique de mots de passe** minimale (7 caractères par défaut) | Mots de passe courts présents dans les dictionnaires publics, cassables hors ligne | ANSSI — Mots de passe |
| **Corbeille AD** désactivée et **audit avancé** minimal | Impossibilité de restaurer vite un objet supprimé ; attaques peu ou pas tracées | PingCastle `P-RecycleBin`, `A-AuditDC` |

!!! question "Pourquoi les attaques internes réussissent-elles si vite ?"
    Un attaquant qui obtient un accès physique ou réseau local (prise murale libre, Wi-Fi mal isolé, poste compromis par hameçonnage) n'a pas besoin de traverser le pare-feu périmétrique. Sur un réseau plat non durci, il enchaîne plusieurs faiblesses mineures — un protocole de repli + un mot de passe court + un compte trop privilégié — qui, combinées, livrent l'intégralité du domaine en quelques minutes.

---

## 3. Mécanisme de l'attaque LLMNR / NBT-NS et NetNTLMv2

### 3.1 L'ordre de résolution de noms sous Windows

Lorsqu'un poste Windows cherche à joindre un nom court (par exemple `\\SRV-COMPTA\partage` suite à une faute de frappe ou à un script obsolète), il interroge plusieurs mécanismes dans un ordre précis :

1. **Nom local** : la machine vérifie si le nom demandé est le sien.
2. **Cache DNS local et fichier `hosts`** (`C:\Windows\System32\drivers\etc\hosts`).
3. **Serveur DNS configuré** (ici `SRV-DC-01`, `192.168.20.10`). Si le nom existe dans la zone `ad.bodaine.fr`, la résolution s'arrête ici.
4. **Protocoles de repli locaux** en cas d'échec DNS (`NXDOMAIN`) :
    - **LLMNR** (*Link-Local Multicast Name Resolution*, **RFC 4795**, port **UDP 5355**, adresse multicast `224.0.0.252` en IPv4 et `ff02::1:3` en IPv6) ;
    - **mDNS** (*Multicast DNS*, port **UDP 5353**, `224.0.0.251`) ;
    - **NBT-NS** (*NetBIOS Name Service*, port **UDP 137**, diffusion *broadcast* sur le sous-réseau).

!!! warning "Un protocole sans authentification"
    LLMNR et NBT-NS reposent sur un principe de confiance aveugle : la machine crie sur tout le segment local *« Qui connaît `SRV-COMPTA` ? »* et **accepte la première réponse reçue**, sans vérifier l'identité de l'émetteur. Dans un domaine Active Directory où un serveur DNS fiable est obligatoire, ces protocoles de repli n'ont aucune utilité légitime.

### 3.2 NetNTLMv2 : pourquoi le mot de passe n'a pas besoin de circuler en clair

Une fois que le poste victime obtient l'adresse IP de l'attaquant (qui s'est fait passer pour `SRV-COMPTA` via **Responder**), Windows tente automatiquement de s'authentifier auprès du faux serveur SMB (port **TCP 445**) ou HTTP/WebDAV avec les identifiants de la session en cours.

Comme le serveur demandé n'est pas enregistré dans Active Directory (pas de *Service Principal Name* Kerberos valide), Windows bascule silencieusement de **Kerberos** vers **NTLMv2** :

1. Le faux serveur (**Responder**) envoie un défi aléatoire de 8 octets (*Server Challenge*).
2. Le poste Windows calcule une réponse cryptographique **HMAC-MD5** mêlant le défi, le nom d'utilisateur, le domaine, un horodatage et le **hash NT** du mot de passe de l'utilisateur.
3. Le poste renvoie ce bloc complet — appelé **hash NetNTLMv2** (ou *NTLMv2-SSP*) — à Responder.

!!! question "Quelle est la différence entre un hash NT (base SAM / NTDS) et un hash NetNTLMv2 ?"
    - Le **hash NT** (stocké dans `NTDS.dit` sur le DC ou en mémoire LSASS) peut être réutilisé directement sans connaître le mot de passe en clair (*Pass-the-Hash*).
    - Le **hash NetNTLMv2** capturé sur le réseau inclut un défi aléatoire : il **ne permet pas** un *Pass-the-Hash* direct. En revanche, l'attaquant peut soit le **casser hors ligne** avec **Hashcat** (mode `-m 5600`) contre un dictionnaire comme `rockyou.txt`, soit le **relayer en temps réel** (*NTLM Relay*) vers un serveur qui n'exige pas la signature SMB (*SMB Signing*).

![Chaîne d'attaque LLMNR et NetNTLMv2](images/schema-attaque-llmnr-ntlmv2.svg){ loading=lazy }
/// caption
Enchaînement complet de l'attaque reproduite en partie 3 : échec DNS, empoisonnement LLMNR/NBT-NS, capture NetNTLMv2 par Responder, cassage hors ligne avec Hashcat, puis validation NetExec et prise de contrôle par Evil-WinRM.
///

### 3.3 Pourquoi le cassage hors ligne est indétectable par le DC

Une fois la ligne NetNTLMv2 enregistrée dans les journaux de Responder, l'attaquant travaille localement sur sa propre machine (ou sur un serveur muni de GPU) avec **Hashcat**. Il teste des milliers ou des millions de mots de passe par seconde contre le hash capturé **sans envoyer le moindre paquet au contrôleur de domaine**.

Conséquence directe : **aucun échec de connexion** (événement Windows `4625`) n'apparaît dans les journaux de `SRV-DC-01`, et aucune stratégie de verrouillage de compte ne se déclenche. Seule la longueur et l'entropie du mot de passe — combinées à la suppression de LLMNR/NBT-NS — protègent efficacement contre cette étape.

---

## 4. Les trois piliers du durcissement déployés dans le parcours

Pour corriger durablement les failles révélées par l'incident, une seule action ne suffit pas : il faut appliquer une **défense en profondeur**.

### 4.1 Audit objectif et remédiation AD (parties 4 à 6)

Plutôt que de durcir à l'aveugle, on mesure d'abord la surface d'attaque avec **PingCastle**, un outil d'audit Active Directory reconnu (maintenu par Netwrix) qui produit un rapport HTML et un **score de risque sur 100** (le maximum de quatre axes : *Anomalies*, *Privileged Accounts*, *Stale Objects* et *Trusts* — **plus le score est bas, meilleur est le niveau de sécurité**). Un second audit en fin de durcissement prouve concrètement la baisse du risque.

Les corrections couvrent :

- **Réseau & authentification** : désactivation de LLMNR (GPO), NBT-NS (option DHCP Microsoft `001` et interface), mDNS, blocage de LM/NTLMv1, obligation de signature **SMB Signing**, arrêt du service **Spouleur d'impression** sur le DC.
- **Comptes & secrets** : mise à zéro de `ms-DS-MachineAccountQuota`, politique de mots de passe alignée sur les recommandations **ANSSI / NIST SP 800-63B** (longueur prioritaire, pas d'expiration périodique forcée sans compromission), politiques affinées (**FGPP / PSO**) pour les comptes privilégiés, activation de la **Corbeille AD**, déploiement de **Windows LAPS** (rotation automatique du mot de passe administrateur local de chaque poste) et journalisation avancée.

### 4.2 Le modèle de Tiering Active Directory (partie 7)

Un administrateur ne doit jamais utiliser un compte capable de gérer le contrôleur de domaine sur un poste utilisateur exposé au web et aux pièces jointes. Le **modèle de Tiering** (issu des travaux Microsoft ESAE et des guides de l'ANSSI) découpe l'infrastructure en **trois niveaux étanches** :

- **Tier 0** : tout ce qui contrôle les identités (contrôleurs de domaine, DNS intégré AD, PKI, bastion d'administration).
- **Tier 1** : les serveurs applicatifs et de données (`SRV-METIER-01`, bases de données, serveurs de fichiers).
- **Tier 2** : les postes de travail et imprimantes (`PC01`).

Des comptes distincts (`adm-t0-*`, `adm-t1-*`, `adm-t2-*`) et des GPO de refus d'ouverture de session garantissent qu'un secret Tier 0 n'est jamais exposé en mémoire sur une machine Tier 1 ou Tier 2.

![Modèle de Tiering Active Directory](images/schema-tiering-model.svg){ loading=lazy }
/// caption
Cloisonnement en trois niveaux (Tier 0, Tier 1, Tier 2) appliqué dans la partie 7 : chaque niveau possède ses unités d'organisation, ses comptes d'administration dédiés et ses barrières d'ouverture de session par GPO.
///

### 4.3 Bastion Apache Guacamole en DMZ et VPN WireGuard (parties 8 et 9)

Exposer directement RDP (`3389`) ou SSH (`22`) sur Internet, ou laisser un prestataire accéder librement au réseau interne depuis un VPN, rend l'audit impossible et élargit la surface d'attaque. La solution déployée combine deux couches complémentaires :

1. **Un tunnel VPN WireGuard sur pfSense** (UDP `51820`), qui authentifie le poste du prestataire par cryptographie asymétrique et n'autorise **qu'un seul flux** : vers l'interface HTTPS (`443`) du bastion en DMZ (`172.16.20.10`). Tout flux direct du VPN vers le LAN (`192.168.20.0/24`) est bloqué par le pare-feu.
2. **Un bastion Apache Guacamole 1.6.0** déployé avec **Docker Compose** derrière un reverse proxy **Nginx HTTPS** :
    - le prestataire s'authentifie avec son compte Active Directory (liaison LDAP via un compte de service dédié `svc-guacamole` en lecture seule) + un second facteur **MFA TOTP** ;
    - il ne voit que les deux connexions qui lui sont attribuées (`SRV-DC-01` en RDP et `SRV-METIER-01` en SSH) ;
    - chaque session est **enregistrée automatiquement** (vidéo graphique rejouable pour RDP et journal texte *typescript* pour SSH).

![Flux VPN WireGuard et bastion Apache Guacamole](images/schema-bastion-guacamole-vpn.svg){ loading=lazy }
/// caption
Double rupture protocolaire pour le prestataire externe : tunnel WireGuard vers la DMZ uniquement, puis relais RDP/SSH authentifié (AD + TOTP) et enregistré par Apache Guacamole.
///

---

## 5. Questions de révision

1. Pourquoi Windows envoie-t-il une requête LLMNR ou NBT-NS alors qu'un serveur DNS est déjà configuré sur le poste ?
2. Pourquoi l'attaque par cassage de hash NetNTLMv2 avec Hashcat ne déclenche-t-elle pas le verrouillage du compte dans Active Directory ?
3. Quelle différence existe-t-il entre un **hash NT** et un **hash NetNTLMv2** du point de vue de leur réutilisation directe ?
4. Pourquoi est-il dangereux de laisser `ms-DS-MachineAccountQuota` à sa valeur par défaut (`10`) ?
5. Quel est l'intérêt de combiner un **VPN WireGuard** et un **bastion Apache Guacamole en DMZ** au lieu de donner au prestataire un accès VPN direct au LAN interne ?

??? success "Corrigé"
    1. **LLMNR et NBT-NS servent de protocoles de repli.** Si le serveur DNS répond que le nom demandé n'existe pas (`NXDOMAIN`, par exemple après une faute de frappe dans un chemin UNC `\\SRV-COMPTA\partage`), Windows tente automatiquement de résoudre ce nom en multidiffusion (LLMNR, UDP 5355) puis en diffusion locale (NBT-NS, UDP 137) sur le segment réseau.
    2. **Le cassage s'effectue entièrement hors ligne.** Une fois le challenge-response NetNTLMv2 intercepté par Responder, Hashcat teste les candidats du dictionnaire localement sur la machine de l'attaquant, sans envoyer aucune requête d'authentification au contrôleur de domaine. Aucun événement `4625` n'est donc généré.
    3. **Le hash NT permet le *Pass-the-Hash* direct** (il représente directement le secret du mot de passe), alors que le **hash NetNTLMv2** est lié à un défi aléatoire (*challenge*) : il ne peut pas être rejoué tel quel dans une nouvelle session, mais peut être **cassé hors ligne** (pour retrouver le mot de passe en clair) ou **relayé en temps réel** (*NTLM Relay*) si la cible n'impose pas la signature SMB.
    4. **Avec `ms-DS-MachineAccountQuota = 10`, n'importe quel utilisateur standard peut créer jusqu'à 10 comptes ordinateurs dans le domaine.** Un attaquant disposant d'un simple compte non privilégié peut ainsi intégrer sa propre machine au domaine, contourner les inventaires et préparer des attaques avancées d'élévation de privilèges (comme la délégation contrainte basée sur les ressources, RBCD).
    5. **Le VPN sécurise le transport, mais ne trace pas les actions ni ne cloisonne les protocoles internes.** En forçant le passage par le bastion en DMZ (et en bloquant tout accès direct `VPN → LAN`), le prestataire ne peut ni scanner le LAN ni accéder à d'autres machines que celles autorisées, doit valider une authentification AD + MFA TOTP, et toutes ses actions RDP/SSH sont enregistrées pour l'audit.

---

## Ressources

- [ANSSI — Recommandations relatives à l'administration sécurisée des SI reposant sur Active Directory](https://cyber.gouv.fr/publications/recommandations-relatives-ladministration-securisee-des-si-reposant-sur-active) — référentiel complet sur le modèle en couches (Tiering) et le durcissement AD.
- [MITRE ATT&CK — T1557.001 : LLMNR/NBT-NS Poisoning and SMB Relay](https://attack.mitre.org/techniques/T1557/001/) — description officielle de la technique, détections et remédiations.
- [RFC 4795 — Link-Local Multicast Name Resolution (LLMNR)](https://datatracker.ietf.org/doc/html/rfc4795) — spécification du protocole LLMNR (UDP 5355).
- [Documentation officielle Apache Guacamole](https://guacamole.apache.org/doc/gug/) — architecture `guacd`, déploiement Docker, LDAP, TOTP et enregistrement de sessions.
- [PingCastle (Netwrix) — Dépôt officiel GitHub](https://github.com/netwrix/pingcastle) — outil d'audit de sécurité Active Directory.

Partie précédente : [Accueil du parcours](index.md) · Partie suivante : [2. Monter le lab et l'infrastructure initiale](02-monter-le-lab-infrastructure-initiale.md)

*[AD]: Active Directory
*[AD DS]: Active Directory Domain Services
*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[DC]: Domain Controller (contrôleur de domaine)
*[DMZ]: Demilitarized Zone (zone démilitarisée)
*[DNS]: Domain Name System
*[ESAE]: Enhanced Security Admin Environment
*[FGPP]: Fine-Grained Password Policy
*[GPO]: Group Policy Object (stratégie de groupe)
*[LAN]: Local Area Network
*[LAPS]: Local Administrator Password Solution
*[LDAP]: Lightweight Directory Access Protocol
*[LDAPS]: LDAP over TLS/SSL
*[LLMNR]: Link-Local Multicast Name Resolution
*[mDNS]: Multicast DNS
*[MFA]: Multi-Factor Authentication (authentification multifacteur)
*[NBT-NS]: NetBIOS Name Service
*[NTLM]: NT LAN Manager
*[OU]: Organizational Unit (unité d'organisation)
*[PSO]: Password Settings Object
*[RDP]: Remote Desktop Protocol
*[SMB]: Server Message Block
*[SSH]: Secure Shell
*[TOTP]: Time-based One-Time Password
*[UNC]: Universal Naming Convention
*[VPN]: Virtual Private Network
