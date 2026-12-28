---
title: "TP : switch de niveau 3, routage entre VLAN et relais DHCP (Cisco 3560)"
description: "Router entre VLAN directement dans un switch Cisco 3560 : interfaces SVI, ip routing, port routé vers un routeur, serveur DHCP central et relais ip helper-address."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - switch
  - switch-l3
  - svi
  - dhcp
  - relais-dhcp
  - cisco-ios
  - packet-tracer
  - travaux-pratiques
difficulty: intermédiaire
os: Cisco Packet Tracer 9.0, switch Catalyst 3560
status: publié
---

# TP : router avec un switch de niveau 3

!!! abstract "Résumé"
    Dans la [partie 9](09-routage-inter-vlan.md), chaque message entre deux VLAN faisait l'aller-retour jusqu'au routeur, par un seul câble. Un **switch de niveau 3** supprime ce détour : il route lui-même.

    Ce TP installe un switch 3560 au centre du réseau, lui donne les passerelles des VLAN, le relie à un routeur, puis utilise un **serveur DHCP unique** pour tous les VLAN grâce au **relais DHCP**.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Type | Travaux pratiques |
| Version décrite | Cisco Packet Tracer 9.0, switchs Catalyst 3560 et 2960, routeur 2911 |
| Place dans le parcours | Partie 10 sur 15 du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

## 1. Routeur ou switch de niveau 3 ?

| | Routeur et sous-interfaces (partie 9) | Switch de niveau 3 (ce TP) |
|---|---|---|
| Où se trouve la passerelle ? | Sur le routeur, `Gi0/0.10` | Sur le switch, `interface vlan 10` |
| Chemin entre deux VLAN | Aller-retour sur un seul câble | À l'intérieur du switch |
| Débit entre VLAN | Limité par le câble | Très élevé, traité par des puces dédiées |
| NAT, VPN, liaisons opérateur | Oui | Rarement |
| Coût et usage | Petit réseau | Cœur d'un réseau d'entreprise |

En entreprise, les deux cohabitent : le switch de niveau 3 route **à l'intérieur**, le routeur ou le pare-feu s'occupe de **l'extérieur**. C'est la maquette de ce TP.

Une **SVI** (*Switched Virtual Interface*) est l'interface IP d'un switch dans un VLAN. `interface vlan 10` avec l'adresse `192.168.10.254` devient la passerelle du VLAN 10. La [partie 5](05-configurer-un-switch.md) en a déjà utilisé une, seulement pour l'administration.

## 2. La maquette

Télécharger [`10-switch-l3-depart.pkt`](fichiers/10-switch-l3-depart.pkt).

![Un switch de niveau 3 au centre, deux switchs d'accès, un serveur DHCP et un routeur vers l'extérieur](images/topologie-10.svg){ loading=lazy }
/// caption
MLS1 est au centre : toutes les passerelles sont sur lui
///

**Déjà fait** : `SW1` et `SW2` (VLAN, ports d'accès, trunks avec VLAN natif 999), les adresses fixes des PC et des serveurs, et l'interface de `R1` vers `SRVEXT`.

**À faire** : tout `MLS1`, la liaison avec `R1` et le service DHCP.

| Port de `MLS1` | Relié à | Rôle |
|---|---|---|
| Gi0/1 | `SW1` Gi0/1 (croisé) | Trunk |
| Gi0/2 | `SW2` Gi0/1 (croisé) | Trunk |
| Fa0/1 | `SRV1` (droit) | Accès, VLAN 30 |
| Fa0/24 | `R1` Gi0/0 (droit) | Port routé, `10.0.0.1/30` |

Les autres câbles : `PC1` sur `SW1` Fa0/1, `PC2` sur `SW1` Fa0/11, `PC3` sur `SW2` Fa0/1, `PC4` sur `SW2` Fa0/11 (droits), et `R1` Gi0/1 vers `SRVEXT` (croisé).

| VLAN | Nom | Passerelle sur `MLS1` |
|---|---|---|
| 10 | COMPTA | `192.168.10.254` |
| 20 | TECHNIQUE | `192.168.20.254` |
| 30 | SERVEURS | `192.168.30.254` |
| 99 | ADMIN | `192.168.99.254` |

| Machine | Adresse | Passerelle |
|---|---|---|
| `PC1`, `PC3` | `192.168.10.11`, `192.168.10.13` | `192.168.10.254` |
| `PC2`, `PC4` | `192.168.20.12`, `192.168.20.14` | `192.168.20.254` |
| `SRV1` | `192.168.30.20` | `192.168.30.254` |
| `SRVEXT` | `172.16.0.20` | `172.16.0.254` (`R1` Gi0/1) |

## 3. La partie « switch » de `MLS1`

!!! warning "Une question au démarrage"
    Comme un routeur, `MLS1` peut demander `Would you like to enter the initial configuration dialog? [yes/no]`. Répondre **`no`**.

🔀 Sur `MLS1` :

```text
enable
configure terminal
hostname MLS1
vlan 10
name COMPTA
vlan 20
name TECHNIQUE
vlan 30
name SERVEURS
vlan 99
name ADMIN
vlan 999
name NATIF
exit
interface range gigabitEthernet 0/1 - 2
switchport trunk encapsulation dot1q
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,30,99,999
exit
interface fastEthernet 0/1
switchport mode access
switchport access vlan 30
exit
```

!!! info "Une ligne de plus que sur un 2960"
    Le 3560 connaît deux façons d'étiqueter : la norme 802.1Q et l'ancien format Cisco, ISL. Il faut donc choisir **avant** de passer en trunk. Sinon, il refuse :

    ```text
    Command rejected: An interface whose trunk encapsulation is "Auto" can not be configured to "trunk" mode.
    ```

    Le 2960 ne connaît que 802.1Q : la commande n'y existe pas.

## 4. Les passerelles : les SVI

🔀 Toujours en configuration globale :

```text
interface vlan 10
ip address 192.168.10.254 255.255.255.0
interface vlan 20
ip address 192.168.20.254 255.255.255.0
interface vlan 30
ip address 192.168.30.254 255.255.255.0
interface vlan 99
ip address 192.168.99.254 255.255.255.0
end
```

🖥️ Sur `PC1` :

| Test | Résultat |
|---|---|
| `ping 192.168.10.254` (sa passerelle) | ✅ |
| `ping 192.168.20.12` (autre VLAN) | ❌ |

Les passerelles existent, mais `MLS1` se comporte encore comme un simple switch.

!!! info "Pas de `no shutdown`, pas de `exit` ?"
    Seule `Vlan1` est éteinte au départ. Les autres SVI s'allument seules, dès que leur VLAN existe et qu'un port actif le transporte. Et taper `interface vlan 20` depuis l'interface précédente suffit : `exit` n'est pas obligatoire entre deux interfaces.

## 5. Activer le routage

🔀 Une seule ligne :

```text
configure terminal
ip routing
end
show ip route
```

```text
Gateway of last resort is not set

C    192.168.10.0/24 is directly connected, Vlan10
C    192.168.20.0/24 is directly connected, Vlan20
C    192.168.30.0/24 is directly connected, Vlan30
C    192.168.99.0/24 is directly connected, Vlan99
```

🖥️ Sur `PC1` :

```text
C:\>ping 192.168.20.12
Request timed out.
Reply from 192.168.20.12: bytes=32 time<1ms TTL=127
Reply from 192.168.20.12: bytes=32 time<1ms TTL=127

C:\>tracert 192.168.20.14
  1   0 ms      0 ms      0 ms      192.168.10.254
  2   *         0 ms      0 ms      192.168.20.14
```

`TTL=127` : le message a bien traversé un équipement de niveau 3. Mais cette fois, il n'est allé que jusqu'à `MLS1`.

!!! danger "`ip routing` : l'oubli numéro un"
    Sans cette ligne, tout semble juste : adresses, VLAN, trunks. Et rien ne passe entre les VLAN. Sur un switch de niveau 3 qui « ne route pas », c'est la **première** chose à vérifier, avec `show running-config | include ip routing`.

Maquette à ce stade : [`10-switch-l3-etape-routage.pkt`](fichiers/10-switch-l3-etape-routage.pkt).

## 6. Relier le routeur avec un port routé

`no switchport` transforme un port de switch en port de routeur : il quitte les VLAN et reçoit sa propre adresse.

🔀 Sur `MLS1` :

```text
configure terminal
interface fastEthernet 0/24
no switchport
ip address 10.0.0.1 255.255.255.252
no shutdown
exit
ip route 0.0.0.0 0.0.0.0 10.0.0.2
end
```

🌐 Sur `R1`, l'adresse et la route de **retour** vers tous les VLAN :

```text
enable
configure terminal
interface gigabitEthernet 0/0
ip address 10.0.0.2 255.255.255.252
no shutdown
exit
ip route 192.168.0.0 255.255.0.0 10.0.0.1
end
copy running-config startup-config
```

!!! tip "Une seule route pour quatre réseaux"
    `192.168.0.0 255.255.0.0` couvre tout ce qui commence par `192.168`. C'est une **route résumée** : elle remplace quatre lignes, et couvrira aussi les futurs VLAN.

🖥️ Sur `PC1` :

```text
C:\>tracert 172.16.0.20
  1   0 ms      0 ms      0 ms      192.168.10.254
  2   0 ms      0 ms      0 ms      10.0.0.2
  3   1 ms      0 ms      0 ms      172.16.0.20
```

## 7. Un seul serveur DHCP pour tous les VLAN

### 7.1 Préparer le serveur

🗄️ Sur `SRV1`, onglet **Services > DHCP** :

1. Cocher **Service : On**.
2. Remplir le premier pool, puis cliquer sur **Add** :

    | Champ | Pool `COMPTA` | Pool `TECHNIQUE` |
    |---|---|---|
    | Pool Name | `COMPTA` | `TECHNIQUE` |
    | Default Gateway | `192.168.10.254` | `192.168.20.254` |
    | DNS Server | `192.168.30.20` | `192.168.30.20` |
    | Start IP Address | `192.168.10.100` | `192.168.20.100` |
    | Subnet Mask | `255.255.255.0` | `255.255.255.0` |
    | Maximum Number of Users | `50` | `50` |

3. Recommencer pour le second pool, avec **Add** aussi. Le pool `serverPool` existe d'office et ne se supprime pas : le laisser.

![Onglet Services > DHCP du serveur avec les deux pools](images/10-serveur-dhcp.png){ loading=lazy }
/// caption
Un pool par VLAN, chacun avec sa passerelle
///

### 7.2 Constater l'échec

🖥️ Sur `PC1`, **IP Configuration**, cocher **DHCP** :

```text
C:\>ipconfig /renew
DHCP request failed.
```

La demande DHCP est une **diffusion**. Elle atteint `MLS1`, qui, comme tout équipement de niveau 3, **ne transmet pas les diffusions**. `SRV1`, dans le VLAN 30, n'entend rien.

### 7.3 Le relais

`MLS1` peut recevoir la demande et la **transmettre directement** au serveur. La commande se place sur l'interface **du VLAN des clients** :

![MLS1 reçoit la diffusion du PC et l'envoie directement au serveur DHCP d'un autre VLAN](images/schema-relais-dhcp.svg){ loading=lazy }
/// caption
Le relais transforme une diffusion en message adressé au serveur
///

🔀 Sur `MLS1` :

```text
configure terminal
interface vlan 10
ip helper-address 192.168.30.20
interface vlan 20
ip helper-address 192.168.30.20
end
copy running-config startup-config
```

🖥️ Sur `PC1`. La **première** demande échoue souvent, car `MLS1` doit d'abord trouver l'adresse MAC du serveur : relancer alors la commande.

```text
C:\>ipconfig /renew

   IP Address......................: 192.168.10.100
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: 192.168.10.254
   DNS Server......................: 192.168.30.20
```

Passer aussi `PC2`, `PC3` et `PC4` en DHCP.

!!! question "Comment le serveur sait-il quel pool utiliser ?"
    Le relais ajoute dans la demande l'adresse de l'interface qui l'a reçue, par exemple `192.168.20.254`. Le serveur choisit le pool du même réseau. Il n'a donc besoin que d'**une** carte réseau pour servir tous les VLAN.

!!! success "Vérifier son lab"
    - [ ] `show ip route` sur `MLS1` : quatre réseaux `C` en `Vlan`, un `C` sur Fa0/24, une ligne `S*`.
    - [ ] Les quatre PC ont une adresse à partir de `.100`, avec la passerelle de leur VLAN.
    - [ ] `PC1` joint `SRVEXT` (`172.16.0.20`).

    Maquette : [`10-switch-l3-corrige.pkt`](fichiers/10-switch-l3-corrige.pkt).

!!! failure "Si ça ne marche pas"
    | Symptôme | Cause probable |
    |---|---|
    | Le PC joint sa passerelle, mais aucun autre VLAN | `ip routing` absent |
    | Une SVI reste `down` | Son VLAN n'existe pas sur `MLS1`, ou aucun port actif ne le transporte |
    | `Command rejected` sur le trunk | `switchport trunk encapsulation dot1q` oublié |
    | Les VLAN se joignent, mais pas `SRVEXT` | Route par défaut sur `MLS1`, ou route de retour sur `R1` |
    | `169.254.x.x` avec le relais en place | Relais posé sur la mauvaise interface, service DHCP sur **Off**, ou passerelle de `SRV1` absente |

## 8. Exercices

### Exercice 1 : un nouveau service

Ajouter le VLAN 40 `DIRECTION` (`192.168.40.0/24`), avec un PC sur `SW1` Fa0/21, en DHCP. Faire d'abord la liste des équipements à modifier.

??? success "Réponse"
    🔀 `SW1` :

    ```text
    configure terminal
    vlan 40
    name DIRECTION
    exit
    interface gigabitEthernet 0/1
    switchport trunk allowed vlan add 40
    exit
    interface fastEthernet 0/21
    switchport mode access
    switchport access vlan 40
    end
    ```

    🔀 `MLS1` :

    ```text
    configure terminal
    vlan 40
    name DIRECTION
    exit
    interface gigabitEthernet 0/1
    switchport trunk allowed vlan add 40
    exit
    interface vlan 40
    ip address 192.168.40.254 255.255.255.0
    ip helper-address 192.168.30.20
    end
    ```

    🗄️ `SRV1` : un pool `DIRECTION`. `R1` : rien, la route résumée couvre déjà ce réseau.

### Exercice 2 : comparer les deux montages

`PC1` envoie un gros fichier à `PC2`, sur le même switch `SW1`. Par quels câbles passe-t-il dans la partie 9 ? Dans cette partie ?

??? success "Réponse"
    Partie 9 : `PC1` → `SW1` → `R1` → `SW1` → `PC2`. Le câble du routeur est emprunté deux fois, par **tous** les échanges entre VLAN de l'entreprise.

    Ici : `PC1` → `SW1` → `MLS1` → `SW1` → `PC2`. Le trajet se ressemble, mais chaque switch d'accès a **son propre** lien vers `MLS1`, et le routage est fait par des puces dédiées. Le lien n'est plus partagé par toute l'entreprise.

### Exercice 3 : le point faible

Que se passe-t-il si `MLS1` tombe en panne ? Que ferait une entreprise pour s'en protéger ?

??? success "Réponse"
    Tout s'arrête entre les VLAN, et même entre les deux switchs d'accès. On installe **deux** switchs de niveau 3, qui partagent une passerelle virtuelle grâce à un protocole comme **HSRP** (Cisco) ou **VRRP** (standard). Avec deux chemins entre les switchs, il faut aussi se protéger des boucles : c'est l'objet de la [partie suivante](11-boucles-spanning-tree.md).

### La partie en une carte

Cette carte rassemble les parties 8, 9 et 10. Redire chaque branche à voix haute, puis vérifier ici.

![Carte mentale des VLAN : pourquoi, port d'accès, trunk, routage, DHCP, vérification](images/carte-vlan.svg){ loading=lazy }
/// caption
Carte mentale de la partie
///

## 9. Questions de révision

1. Qu'est-ce qu'une SVI ?
2. Que fait la commande `no switchport` ?
3. Tout est configuré, mais aucun VLAN ne communique avec un autre. Quelle commande vérifier en premier ?
4. Pourquoi faut-il un relais DHCP ?
5. Sur quelle interface place-t-on `ip helper-address` : celle des clients ou celle du serveur ?
6. Pourquoi garde-t-on un routeur ou un pare-feu, si le switch sait router ?

??? success "Corrigé"
    1. Une interface IP virtuelle d'un switch dans un VLAN. Sur un switch de niveau 3, elle sert de passerelle à ce VLAN.
    2. Elle transforme un port de commutation en port routé, qui porte directement une adresse IP.
    3. `ip routing`.
    4. La demande DHCP est une diffusion, et un équipement de niveau 3 ne transmet pas les diffusions d'un réseau à l'autre.
    5. Celle des **clients** : c'est elle qui reçoit la demande.
    6. Pour les fonctions tournées vers l'extérieur : NAT, VPN, liaison opérateur, filtrage avancé.

---

## Ressources

- [Cisco : Configure InterVLAN Routing with Catalyst Switches](https://www.cisco.com/c/en/us/support/docs/lan-switching/inter-vlan-routing/41260-189.html) — la procédure officielle, en anglais

Partie précédente : [9. Routage inter-VLAN](09-routage-inter-vlan.md) · Partie suivante : [11. Boucles et Spanning Tree](11-boucles-spanning-tree.md)

*[SVI]: Switched Virtual Interface : interface IP d'un switch dans un VLAN
*[VLAN]: Virtual Local Area Network : réseau local virtuel
*[DHCP]: Dynamic Host Configuration Protocol : distribution automatique d'adresses IP
*[ISL]: Inter-Switch Link : ancien format d'étiquette de Cisco
*[HSRP]: Hot Standby Router Protocol : passerelle virtuelle partagée, propre à Cisco
*[VRRP]: Virtual Router Redundancy Protocol : passerelle virtuelle partagée, standard
*[VPN]: Virtual Private Network : liaison chiffrée entre deux sites ou vers un poste
