---
title: "Défi final : construire seul le réseau d'une entreprise à deux sites (Cisco)"
description: "Un cahier des charges, une maquette câblée mais vierge et une grille de contrôle : VLAN, trunk, routage inter-VLAN, DHCP, routes statiques et SSH. Corrigé complet."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - switch
  - routeur
  - vlan
  - dhcp
  - routes-statiques
  - packet-tracer
  - travaux-pratiques
difficulty: intermédiaire
os: Cisco Packet Tracer 9.0
status: publié
---

# Défi final : le réseau d'une entreprise à deux sites

!!! abstract "Résumé"
    Plus d'étapes à suivre : un **cahier des charges**, une maquette câblée et vierge, et une grille pour contrôler son travail.

    Tout ce qui est demandé a été vu dans les parties [5](05-configurer-un-switch.md) à [9](09-routage-inter-vlan.md). Le corrigé complet est replié à la fin.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Type | Travaux pratiques |
| Version décrite | Cisco Packet Tracer 9.0, routeurs 2911, switchs 2960 |
| Place dans le parcours | Partie 15 sur 15 du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

## 1. Le cahier des charges

L'entreprise **Bois & Compagnie** fabrique des meubles. Elle a un site principal (bureaux et atelier) et une boutique en ville.

> Les bureaux et l'atelier doivent être séparés, mais pouvoir communiquer. Le serveur de fichiers a son propre réseau. Les ordinateurs des bureaux et de l'atelier reçoivent leur adresse automatiquement. La boutique doit joindre le serveur. Le switch principal, `SW1`, est administré à distance, de façon chiffrée. Dans les bureaux et l'atelier, les prises inutilisées sont éteintes.

![Un site principal avec deux switchs et un routeur, relié à une boutique avec son routeur et son switch](images/topologie-15.svg){ loading=lazy }
/// caption
Le réseau à construire
///

Maquette de départ, câblée et vierge : [`15-defi-depart.pkt`](fichiers/15-defi-depart.pkt).

Rien n'est réglé, **ni les équipements, ni les machines** : `SRV1` et `PC4` attendent leur adresse, leur masque et leur passerelle ; `PC1`, `PC2` et `PC3` sont à passer en DHCP.

### 1.1 Les réseaux

| Réseau | VLAN | Nom | Adresse | Passerelle | Attribution |
|---|---|---|---|---|---|
| Bureaux | 10 | BUREAUX | `192.168.10.0/24` | `.254` | DHCP, de `.100` à `.199` |
| Atelier | 20 | ATELIER | `192.168.20.0/24` | `.254` | DHCP, de `.100` à `.199` |
| Serveurs | 30 | SERVEURS | `192.168.30.0/24` | `.254` | Fixe |
| Administration | 99 | ADMIN | `192.168.99.0/24` | `.254` | Fixe : `SW1` `.2`, `SW2` `.3` |
| VLAN natif | 999 | NATIF | — | — | — |
| Boutique | — | — | `192.168.40.0/24` | `.254` | Fixe |
| Liaison `R1` – `R2` | — | — | `10.0.0.0/30` | — | `R1` `.1`, `R2` `.2` |

### 1.2 Les branchements

| Appareil | Port | Relié à | Rôle |
|---|---|---|---|
| `SW1` | Fa0/1 | `PC1` | VLAN 10 |
| | Fa0/11 | `PC2` | VLAN 20 |
| | Gi0/1 | `SW2` Gi0/1 | Trunk |
| | Gi0/2 | `R1` Gi0/0 | Trunk |
| `SW2` | Fa0/1 | `PC3` | VLAN 10 |
| | Fa0/11 | `SRV1` (`192.168.30.20`) | VLAN 30 |
| `R1` | Gi0/1 | `R2` Gi0/1 | Liaison entre sites |
| `R2` | Gi0/0 | `SW3` Gi0/1 | Boutique |
| `SW3` | Fa0/1 | `PC4` (`192.168.40.11`) | Boutique |

### 1.3 Les règles à respecter

- Trunks : VLAN natif 999, liste de VLAN limitée au nécessaire, pas de négociation.
- `SW1` accessible en SSH avec le compte `adminlab` / `TutoReseau-Lab!`.
- Tous les ports Fa inutilisés de `SW1` et `SW2` sont éteints.
- `R2` n'a qu'une route par défaut.
- Toutes les configurations sont sauvegardées.

## 2. Avancer sans se perdre

!!! tip "Un ordre qui évite les retours en arrière"
    1. Lire tout le cahier des charges et compléter le plan sur papier.
    2. Switchs : noms, VLAN, ports d'accès, trunks. **Tester** : les trunks sont-ils actifs ?
    3. `R1` : sous-interfaces. **Tester** depuis un PC, avec une adresse fixe provisoire.
    4. `R1` : DHCP. **Tester** : les PC reçoivent-ils une adresse ?
    5. `R2`, la liaison et les routes. **Tester** : `PC1` vers `PC4`.
    6. SSH, ports éteints, sauvegardes.
    7. Dérouler toute la grille de contrôle.

    Tester après **chaque** étape. Une erreur trouvée tout de suite se corrige en une minute.

!!! question "Bloqué ?"
    Reprendre la méthode de la [partie 14](14-pannes-a-trouver.md#1-une-methode-pas-de-la-chance) : qui est touché, quel est le premier test qui échoue, que dit la commande `show` de cet équipement ?

## 3. Grille de contrôle

| N° | Test | Résultat attendu |
|:---:|---|---|
| 1 | `show vlan brief` sur `SW1` et `SW2` | VLAN 10, 20, 30, 99 et 999 présents |
| 2 | `show interfaces trunk` sur `SW1` | Gig0/1 et Gig0/2, natif 999 |
| 3 | `ipconfig` sur `PC1` et `PC3` | Adresse entre `192.168.10.100` et `.199` |
| 4 | `ipconfig` sur `PC2` | Adresse entre `192.168.20.100` et `.199` |
| 5 | `PC1` → `PC3` | Réponse, `TTL=128` |
| 6 | `PC1` → `PC2` | Réponse, `TTL=127` |
| 7 | `PC1` → `SRV1` | Réponse, `TTL=127` |
| 8 | `PC4` → `SRV1` | Réponse, `TTL=126` |
| 9 | `tracert 192.168.40.11` depuis `PC1` | Trois lignes : `R1`, `R2`, `PC4` |
| 10 | `ssh -l adminlab 192.168.99.2` depuis `PC4` | Connexion acceptée |
| 11 | `show ip route` sur `R2` | Une seule ligne `S*`, aucune autre route statique |
| 12 | `show interfaces status` sur `SW2` | Ports libres `disabled` |
| 13 | `show startup-config` sur les cinq équipements | La configuration est sauvegardée |

## 4. Corrigé

Une solution parmi d'autres : ce qui compte est que la grille soit entièrement validée.

??? success "SW1"
    ```text
    enable
    configure terminal
    hostname SW1
    vlan 10
    name BUREAUX
    vlan 20
    name ATELIER
    vlan 30
    name SERVEURS
    vlan 99
    name ADMIN
    vlan 999
    name NATIF
    exit
    interface range fastEthernet 0/1 - 24
    shutdown
    exit
    interface fastEthernet 0/1
    switchport mode access
    switchport access vlan 10
    no shutdown
    exit
    interface fastEthernet 0/11
    switchport mode access
    switchport access vlan 20
    no shutdown
    exit
    interface range gigabitEthernet 0/1 - 2
    switchport mode trunk
    switchport trunk native vlan 999
    switchport trunk allowed vlan 10,20,30,99,999
    switchport nonegotiate
    exit
    interface vlan 99
    ip address 192.168.99.2 255.255.255.0
    no shutdown
    exit
    ip default-gateway 192.168.99.254
    enable secret TutoReseau-Lab!
    username adminlab secret TutoReseau-Lab!
    ip domain-name lab.lan
    crypto key generate rsa
    1024
    ip ssh version 2
    line vty 0 15
    login local
    transport input ssh
    end
    copy running-config startup-config
    ```

??? success "SW2"
    ```text
    enable
    configure terminal
    hostname SW2
    vlan 10
    name BUREAUX
    vlan 20
    name ATELIER
    vlan 30
    name SERVEURS
    vlan 99
    name ADMIN
    vlan 999
    name NATIF
    exit
    interface range fastEthernet 0/1 - 24
    shutdown
    exit
    interface fastEthernet 0/1
    switchport mode access
    switchport access vlan 10
    no shutdown
    exit
    interface fastEthernet 0/11
    switchport mode access
    switchport access vlan 30
    no shutdown
    exit
    interface gigabitEthernet 0/1
    switchport mode trunk
    switchport trunk native vlan 999
    switchport trunk allowed vlan 10,20,30,99,999
    switchport nonegotiate
    exit
    interface vlan 99
    ip address 192.168.99.3 255.255.255.0
    no shutdown
    exit
    ip default-gateway 192.168.99.254
    end
    copy running-config startup-config
    ```

    Aucun poste de l'atelier n'est branché sur `SW2` pour l'instant. Garder le VLAN 20 sur le trunk permet d'en ajouter un plus tard ; le retirer est également correct.

??? success "R1"
    ```text
    enable
    configure terminal
    hostname R1
    no ip domain-lookup
    interface gigabitEthernet 0/0
    no shutdown
    exit
    interface gigabitEthernet 0/0.10
    encapsulation dot1Q 10
    ip address 192.168.10.254 255.255.255.0
    exit
    interface gigabitEthernet 0/0.20
    encapsulation dot1Q 20
    ip address 192.168.20.254 255.255.255.0
    exit
    interface gigabitEthernet 0/0.30
    encapsulation dot1Q 30
    ip address 192.168.30.254 255.255.255.0
    exit
    interface gigabitEthernet 0/0.99
    encapsulation dot1Q 99
    ip address 192.168.99.254 255.255.255.0
    exit
    interface gigabitEthernet 0/1
    ip address 10.0.0.1 255.255.255.252
    no shutdown
    exit
    ip dhcp excluded-address 192.168.10.1 192.168.10.99
    ip dhcp excluded-address 192.168.10.200 192.168.10.254
    ip dhcp excluded-address 192.168.20.1 192.168.20.99
    ip dhcp excluded-address 192.168.20.200 192.168.20.254
    ip dhcp pool BUREAUX
    network 192.168.10.0 255.255.255.0
    default-router 192.168.10.254
    exit
    ip dhcp pool ATELIER
    network 192.168.20.0 255.255.255.0
    default-router 192.168.20.254
    exit
    ip route 192.168.40.0 255.255.255.0 10.0.0.2
    end
    copy running-config startup-config
    ```

??? success "R2 et SW3"
    🌐 `R2` :

    ```text
    enable
    configure terminal
    hostname R2
    no ip domain-lookup
    interface gigabitEthernet 0/0
    ip address 192.168.40.254 255.255.255.0
    no shutdown
    exit
    interface gigabitEthernet 0/1
    ip address 10.0.0.2 255.255.255.252
    no shutdown
    exit
    ip route 0.0.0.0 0.0.0.0 10.0.0.1
    end
    copy running-config startup-config
    ```

    🔀 `SW3` : seulement `hostname SW3` et la sauvegarde. Il n'y a qu'un réseau, donc aucun VLAN à créer.

    🖥️ `PC4` : `192.168.40.11`, `255.255.255.0`, passerelle `192.168.40.254`. 🗄️ `SRV1` : `192.168.30.20`, `255.255.255.0`, passerelle `192.168.30.254`.

Maquette terminée : [`15-defi-corrige.pkt`](fichiers/15-defi-corrige.pkt).

## 5. Aller plus loin

Le défi est validé ? Voici de quoi continuer, sans corrigé pas à pas :

1. **Protéger l'administration** : seul le VLAN 10 peut joindre le VLAN 99 ([partie 12](12-securiser-les-ports.md#6-filtrer-entre-les-vlan-avec-une-acl)).
2. **Verrouiller les ports** de `PC1` et `PC2` avec `port-security` ([partie 12](12-securiser-les-ports.md)).
3. **Remplacer le routage de `R1`** par un switch de niveau 3 ([partie 10](10-switch-niveau-3-relais-dhcp.md)).
4. **Relier l'entreprise à Internet** : un routeur `FAI`, une route par défaut et du PAT ([partie 13](13-sortir-vers-internet-nat.md)). Attention : la boutique doit sortir aussi.
5. **Ajouter une seconde boutique**, `192.168.50.0/24`. Combien de routes faut-il ajouter, et sur quels routeurs ?

??? success "Réponse à la question 5"
    Si la seconde boutique est branchée sur `R1` par son propre routeur `R3` : une route sur `R1` vers `192.168.50.0/24` et une route par défaut sur `R3`. `R2` n'a rien à changer : sa route par défaut l'envoie déjà vers `R1`.

Partie précédente : [14. Pannes à trouver](14-pannes-a-trouver.md) · Pour finir : [Annexes](annexes.md)

*[VLAN]: Virtual Local Area Network : réseau local virtuel
*[DHCP]: Dynamic Host Configuration Protocol : distribution automatique d'adresses IP
*[SSH]: Secure Shell : accès à distance chiffré
*[PAT]: Port Address Translation : NAT partagé entre plusieurs machines grâce aux ports
*[TTL]: Time To Live : compteur diminué de 1 par chaque routeur
