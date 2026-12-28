---
title: "TP : routage inter-VLAN avec un routeur (router-on-a-stick) et DHCP"
description: "Faire communiquer deux VLAN avec un routeur Cisco et des sous-interfaces 802.1Q, puis distribuer les adresses IP automatiquement avec un serveur DHCP sur le routeur."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - routeur
  - switch
  - vlan
  - routage-inter-vlan
  - dhcp
  - cisco-ios
  - packet-tracer
  - travaux-pratiques
difficulty: intermédiaire
os: Cisco Packet Tracer 9.0, routeur 2911
status: publié
---

# TP : faire communiquer des VLAN avec un routeur

!!! abstract "Résumé"
    Les VLAN sont séparés, c'était le but. Mais la comptabilité doit tout de même joindre certaines machines du service technique. Comme les VLAN sont des réseaux différents, il faut un **routeur**.

    Ce TP utilise **un seul câble** entre le switch et le routeur pour tous les VLAN : c'est le montage *router-on-a-stick*. Le routeur devient ensuite **serveur DHCP**, pour ne plus saisir les adresses à la main.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Type | Travaux pratiques |
| Version décrite | Cisco Packet Tracer 9.0, routeur 2911, switchs 2960 |
| Place dans le parcours | Partie 9 sur 15 du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

## 1. Un câble par VLAN, ou un seul pour tous ?

| | Une interface du routeur par VLAN | Sous-interfaces sur un trunk (ce TP) |
|---|---|---|
| Câbles et ports nécessaires | Un par VLAN | **Un seul** |
| Limite | Le nombre de ports du routeur, souvent 2 à 4 | Le débit du câble, partagé entre les VLAN |
| Ajouter un VLAN | Un nouveau câble | Quelques commandes |
| Usage | Très rare | Petits réseaux |

Une **sous-interface** est une interface virtuelle, posée sur une interface réelle. `GigabitEthernet0/0.10` vit sur `GigabitEthernet0/0` et s'occupe du VLAN 10.

## 2. La maquette

Télécharger [`09-inter-vlan-depart.pkt`](fichiers/09-inter-vlan-depart.pkt). C'est la maquette terminée de la [partie 8](08-vlan-et-trunk.md), avec un routeur `2911` relié par un câble **droit** : `SW1` Gi0/2 ↔ `R1` Gi0/0.

![Un routeur relié par un trunk à deux switchs portant les VLAN 10 et 20](images/topologie-09.svg){ loading=lazy }
/// caption
Un seul câble entre SW1 et R1, pour tous les VLAN
///

| Sous-interface de `R1` | VLAN | Adresse (= passerelle du VLAN) |
|---|---|---|
| `Gi0/0.10` | 10 COMPTA | `192.168.10.254` |
| `Gi0/0.20` | 20 TECHNIQUE | `192.168.20.254` |
| `Gi0/0.99` | 99 ADMIN | `192.168.99.254` |

## 3. Côté switch : un trunk vers le routeur

🔀 Sur `SW1` :

```text
enable
configure terminal
interface gigabitEthernet 0/2
description Vers R1
switchport mode trunk
switchport trunk native vlan 999
switchport trunk allowed vlan 10,20,99,999
switchport nonegotiate
end
```

Le port reste rouge tant que l'interface du routeur est éteinte.

## 4. Côté routeur : les sous-interfaces

🌐 Sur `R1`, répondre `no` à la question du démarrage, puis :

```text
enable
configure terminal
hostname R1
no ip domain-lookup
interface gigabitEthernet 0/0
description Trunk vers SW1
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
interface gigabitEthernet 0/0.99
encapsulation dot1Q 99
ip address 192.168.99.254 255.255.255.0
end
```

!!! warning "Trois points qui bloquent souvent"
    1. **`encapsulation dot1Q` d'abord, `ip address` ensuite.** Dans l'autre sens, IOS refuse l'adresse.
    2. Le nombre après `dot1Q` est le **numéro du VLAN**. Celui après le point (`.10`) est libre ; on prend le même pour s'y retrouver.
    3. `no shutdown` se tape sur l'interface **réelle** Gi0/0, qui ne porte **pas** d'adresse IP.

Contrôle :

```text
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES unset  up                    up
GigabitEthernet0/0.10  192.168.10.254  YES manual up                    up
GigabitEthernet0/0.20  192.168.20.254  YES manual up                    up
GigabitEthernet0/0.99  192.168.99.254  YES manual up                    up
```

`show ip route` affiche trois réseaux `C`, un par sous-interface. Aucune route statique n'est nécessaire.

### Le trajet d'un message entre deux VLAN

![Le message monte de SW1 vers R1 avec l'étiquette 10, puis redescend avec l'étiquette 20](images/schema-trajet-inter-vlan.svg){ loading=lazy }
/// caption
Le même câble sert à l'aller vers le routeur et au retour, avec deux étiquettes différentes
///

## 5. Les passerelles des PC

| PC | Passerelle |
|---|---|
| `PC1`, `PC3` | `192.168.10.254` |
| `PC2`, `PC4` | `192.168.20.254` |

🖥️ Sur `PC1` :

```text
C:\>ping 192.168.20.12
Request timed out.
Reply from 192.168.20.12: bytes=32 time=10ms TTL=127
Reply from 192.168.20.12: bytes=32 time<1ms TTL=127
Reply from 192.168.20.12: bytes=32 time<1ms TTL=127

C:\>tracert 192.168.20.14
  1   0 ms      0 ms      0 ms      192.168.10.254
  2   *         0 ms      0 ms      192.168.20.14
```

`PC1` et `PC2` sont branchés sur le **même switch**, et leur échange passe pourtant par le routeur : `TTL=127` le prouve. La trame fait l'aller-retour sur le même câble, une fois avec l'étiquette 10, une fois avec l'étiquette 20.

🧰 À voir en mode **Simulation** (filtre ICMP) : `PC1` → `SW1` → `R1` → `SW1` → `PC2`.

🔀 🌐 Sauvegarder `SW1` et `R1`.

!!! success "Vérifier son lab"
    - [ ] `SW1` : `show interfaces trunk` montre **Gig0/1 et Gig0/2**.
    - [ ] `R1` : trois sous-interfaces `up up`.
    - [ ] Les quatre PC se joignent tous.

    Maquette : [`09-inter-vlan-corrige.pkt`](fichiers/09-inter-vlan-corrige.pkt).

!!! failure "Si ça ne marche pas"
    | Depuis `PC1` | Résultat | Où chercher |
    |---|---|---|
    | `ping 192.168.10.254` | échec | Gi0/0 éteinte, trunk Gi0/2, ou mauvais numéro après `dot1Q` |
    | `ping 192.168.20.254` | échec alors que `.10.254` répond | Passerelle de `PC1`, ou sous-interface `.20` |
    | `ping 192.168.20.12` | échec alors que `.20.254` répond | Passerelle ou VLAN de `PC2` |

## 6. Distribuer les adresses avec DHCP

Saisir une adresse sur quatre PC passe encore. Sur deux cents, c'est long et source d'erreurs. Le protocole **DHCP** donne à chaque PC, tout seul : adresse, masque, passerelle et serveur DNS.

L'échange tient en quatre messages, que l'on retient avec le mot **DORA** :

| Étape | Qui parle ? | En clair |
|---|---|---|
| <strong>D</strong>iscover | PC, en diffusion | « Y a-t-il un serveur DHCP ? » |
| <strong>O</strong>ffer | Serveur | « Je propose `192.168.10.100` » |
| <strong>R</strong>equest | PC, en diffusion | « D'accord, je prends celle-là » |
| <strong>A</strong>cknowledge | Serveur | « C'est noté, elle est à toi pour un certain temps » |

L'adresse est donc **prêtée**, pas donnée. La durée de ce prêt s'appelle le **bail** (*lease*). Le PC le renouvelle tout seul avant la fin.

![Les quatre messages DHCP entre un PC et un serveur : Discover, Offer, Request, Acknowledge](images/schema-dhcp-dora.svg){ loading=lazy }
/// caption
Quatre messages, et le PC a son adresse
///

### 6.1 Configurer le routeur

🌐 Sur `R1` :

```text
configure terminal
ip dhcp excluded-address 192.168.10.1 192.168.10.99
ip dhcp excluded-address 192.168.10.200 192.168.10.254
ip dhcp excluded-address 192.168.20.1 192.168.20.99
ip dhcp excluded-address 192.168.20.200 192.168.20.254
ip dhcp pool COMPTA
network 192.168.10.0 255.255.255.0
default-router 192.168.10.254
exit
ip dhcp pool TECHNIQUE
network 192.168.20.0 255.255.255.0
default-router 192.168.20.254
end
```

- `excluded-address` réserve les adresses à **ne pas distribuer** : la passerelle, les serveurs, les imprimantes ;
- un `pool` par réseau. `R1` choisit le bon d'après la sous-interface qui reçoit la demande ;
- `network` indique le réseau dans lequel piocher les adresses ;
- `default-router` est la **passerelle** transmise aux PC. Il ne change rien au routage de `R1`.

Les PC recevront des adresses de `.100` à `.199`.

### 6.2 Passer les PC en automatique

🖥️ Sur chaque PC : **Desktop > IP Configuration**, cocher **DHCP**. Le message `DHCP request successful` s'affiche.

```text
C:\>ipconfig

   IPv4 Address....................: 192.168.10.100
   Subnet Mask.....................: 255.255.255.0
   Default Gateway.................: ::
                                     192.168.10.254
```

🌐 Sur `R1` :

```text
R1#show ip dhcp binding
IP address       Client-ID/              Lease expiration        Type
                 Hardware address
192.168.10.100   0009.7CE8.E9BE           --                     Automatic
192.168.10.101   0060.7013.494B           --                     Automatic
192.168.20.101   00D0.97B4.7BC7           --                     Automatic
192.168.20.100   00E0.F946.6234           --                     Automatic
```

L'ordre d'attribution dépend du PC passé en DHCP le premier : les adresses peuvent être échangées entre deux PC.

!!! failure "Le PC affiche une adresse en `169.254.x.x`"
    Il n'a reçu **aucune réponse**. Dans l'ordre : le PC joint-il sa passerelle avec une adresse fixe ? Le `pool` a-t-il le bon `network` ? La plage exclue n'est-elle pas trop large ? Relancer ensuite avec `ipconfig /renew`.

🌐 Sauvegarder `R1`. Maquette : [`09-inter-vlan-dhcp-corrige.pkt`](fichiers/09-inter-vlan-dhcp-corrige.pkt).

## 7. Exercices

### Exercice 1 : un VLAN de plus

Ajouter le VLAN 30 `DIRECTION` (`192.168.30.0/24`), avec un PC sur `SW2` Fa0/21, une adresse donnée par DHCP, et un accès aux autres VLAN. Lister d'abord sur papier les équipements à modifier.

??? success "Réponse"
    🔀 `SW1` : créer le VLAN 30, puis l'ajouter sur **les deux** trunks.

    ```text
    configure terminal
    vlan 30
    name DIRECTION
    exit
    interface range gigabitEthernet 0/1 - 2
    switchport trunk allowed vlan add 30
    end
    ```

    🔀 `SW2` : le VLAN, le trunk et le port du PC.

    ```text
    configure terminal
    vlan 30
    name DIRECTION
    exit
    interface gigabitEthernet 0/1
    switchport trunk allowed vlan add 30
    exit
    interface fastEthernet 0/21
    switchport mode access
    switchport access vlan 30
    end
    ```

    🌐 `R1` : la sous-interface et le pool.

    ```text
    configure terminal
    interface gigabitEthernet 0/0.30
    encapsulation dot1Q 30
    ip address 192.168.30.254 255.255.255.0
    exit
    ip dhcp excluded-address 192.168.30.1 192.168.30.99
    ip dhcp excluded-address 192.168.30.200 192.168.30.254
    ip dhcp pool DIRECTION
    network 192.168.30.0 255.255.255.0
    default-router 192.168.30.254
    end
    ```

    Le VLAN 30 doit exister sur `SW1` même si aucun PC de `SW1` ne l'utilise : ses trames le traversent.

### Exercice 2 : administrer à distance

Depuis `PC1`, faire un ping vers `SW2` (`192.168.99.3`). Quel réglage du switch, fait en partie 8, permet au switch de répondre à un autre réseau ?

??? success "Réponse"
    `ip default-gateway 192.168.99.254`. Sans lui, `SW2` recevrait la demande, mais ne saurait pas à qui confier la réponse. Les premiers essais peuvent se perdre à cause d'ARP : relancer.

### Exercice 3 : mauvais numéro

Que se passe-t-il si l'on écrit `encapsulation dot1Q 12` sur `Gi0/0.20` ? Le prévoir, puis l'essayer.

??? success "Réponse"
    `Gi0/0.20` reste `up up`, mais `R1` attend des trames étiquetées 12, qui n'arrivent jamais. Tout le VLAN 20 perd sa passerelle. **`up up` ne prouve pas que le VLAN est bon.** Contrôler avec `show running-config | section interface`. Pour réparer : retaper `encapsulation dot1Q 20`, puis vérifier avec `show ip interface brief` que l'adresse IP est toujours là. Si elle a disparu, la remettre.

### Exercice 4 : le DHCP en direct

En mode Simulation, avec le filtre **DHCP** seulement, passer un PC de **Static** à **DHCP** et avancer pas à pas. Retrouver les quatre messages DORA. Pourquoi `R1` reçoit-il le premier message, alors que le PC n'a pas encore d'adresse ?

??? success "Réponse"
    Le message Discover est une **diffusion** (`255.255.255.255`). Il atteint tous les appareils du VLAN, dont la sous-interface de `R1`. Une diffusion ne traverse pas un routeur : si le serveur était dans un autre réseau, il faudrait un **relais**. C'est l'objet de la [partie 10](10-switch-niveau-3-relais-dhcp.md).

## 8. Questions de révision

1. Qu'est-ce qu'une sous-interface ?
2. Pourquoi le port du switch vers le routeur doit-il être un trunk ?
3. `PC1` et `PC2` sont sur le même switch. Pourquoi leurs messages passent-ils par le routeur ?
4. Quelle est la principale limite de ce montage quand le trafic entre VLAN augmente ?
5. À quoi sert `ip dhcp excluded-address` ?
6. Que signifie une adresse `169.254.x.x` ?

??? success "Corrigé"
    1. Une interface virtuelle, posée sur une interface réelle, qui traite un seul VLAN.
    2. Il transporte plusieurs VLAN, et le routeur a besoin de l'étiquette pour les distinguer.
    3. Ils sont dans deux VLAN et deux réseaux IP différents. Le switch de niveau 2 ne sait pas passer de l'un à l'autre.
    4. Tout passe par un seul câble, deux fois : une à l'aller vers le routeur, une au retour. Un switch de niveau 3 lève cette limite.
    5. À empêcher la distribution d'adresses déjà utilisées, comme la passerelle ou les serveurs.
    6. Le PC n'a reçu aucune réponse d'un serveur DHCP.

---

## Ressources

- [RFC 2131](https://www.rfc-editor.org/rfc/rfc2131) — le protocole DHCP

Partie précédente : [8. VLAN et trunk](08-vlan-et-trunk.md) · Partie suivante : [10. Switch de niveau 3 et relais DHCP](10-switch-niveau-3-relais-dhcp.md)

*[VLAN]: Virtual Local Area Network : réseau local virtuel
*[DHCP]: Dynamic Host Configuration Protocol : distribution automatique d'adresses IP
*[DNS]: Domain Name System : traduit les noms en adresses IP
*[TTL]: Time To Live : compteur diminué de 1 par chaque routeur
*[ARP]: Address Resolution Protocol : trouve l'adresse MAC qui correspond à une adresse IP
