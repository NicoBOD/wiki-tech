---
title: "TP : relier deux réseaux avec un routeur Cisco (passerelle par défaut)"
description: "Configurer les interfaces d'un routeur Cisco 2911, comprendre la passerelle par défaut, lire une table de routage et suivre un paquet d'un réseau à l'autre."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - routeur
  - passerelle
  - table-de-routage
  - cisco-ios
  - packet-tracer
  - travaux-pratiques
difficulty: débutant
os: Cisco Packet Tracer 9.0, routeur 2911
status: publié
---

# TP : relier deux réseaux avec un routeur

!!! abstract "Résumé"
    Deux réseaux, deux switchs, et aucun moyen de se parler. Ce TP branche un **routeur** entre les deux, configure ses interfaces, puis montre l'oubli classique : la **passerelle** des PC.

    On y vérifie aussi, preuves à l'appui, que l'adresse MAC change au passage du routeur et pas l'adresse IP.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant |
| Type | Travaux pratiques |
| Version décrite | Cisco Packet Tracer 9.0, routeur 2911, switchs 2960 |
| Place dans le parcours | Partie 6 sur 15 du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

## 1. La maquette

Télécharger [`06-routeur-depart.pkt`](fichiers/06-routeur-depart.pkt), ou la monter avec les tableaux ci-dessous.

![Un routeur entre deux switchs : le réseau des bureaux et le réseau des serveurs](images/topologie-06.svg){ loading=lazy }
/// caption
R1 a une interface dans chaque réseau
///

| Appareil | Modèle | Adresse IP | Masque | Passerelle |
|---|---|---|---|---|
| `R1` Gi0/0 | `2911` | `192.168.10.254` | `255.255.255.0` | — |
| `R1` Gi0/1 | | `192.168.20.254` | `255.255.255.0` | — |
| `PC1` | `PC` | `192.168.10.11` | `255.255.255.0` | *vide au départ* |
| `PC2` | `PC` | `192.168.10.12` | `255.255.255.0` | *vide au départ* |
| `PC3` | `PC` | `192.168.20.11` | `255.255.255.0` | *vide au départ* |
| `SRV1` | `Server` | `192.168.20.20` | `255.255.255.0` | *vide au départ* |

Tous les câbles sont **droits** :

| De | Vers |
|---|---|
| `PC1` FastEthernet0 | `SW1` FastEthernet0/1 |
| `PC2` FastEthernet0 | `SW1` FastEthernet0/2 |
| `SW1` GigabitEthernet0/1 | `R1` GigabitEthernet0/0 |
| `PC3` FastEthernet0 | `SW2` FastEthernet0/1 |
| `SRV1` FastEthernet0 | `SW2` FastEthernet0/2 |
| `SW2` GigabitEthernet0/1 | `R1` GigabitEthernet0/1 |

Les voyants entre les switchs et `R1` sont **rouges**. C'est normal pour l'instant.

## 2. Constater le problème

🖥️ Sur `PC1` :

```text
ping 192.168.10.12
ping 192.168.20.11
```

Le premier répond, le second donne quatre `Request timed out`. `PC2` est un voisin ; `PC3` est dans un autre réseau, et rien ne relie encore les deux.

## 3. Configurer le routeur

### 3.1 Premier démarrage

🌐 Cliquer sur `R1`, onglet **CLI**. Le routeur pose une question :

```text
Would you like to enter the initial configuration dialog? [yes/no]:
```

Répondre **`no`**, puis appuyer sur ++enter++ jusqu'à voir `Router>`.

!!! warning "Toujours répondre `no`"
    L'assistant de configuration pose une longue série de questions inutiles ici. Tant qu'on n'a pas répondu, **aucune commande n'est acceptée** : le routeur répète `Please answer 'yes' or 'no'`.

### 3.2 Regarder l'état de départ

```text
Router>enable
Router#show ip interface brief
```

```text
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     unassigned      YES unset  administratively down down
GigabitEthernet0/1     unassigned      YES unset  administratively down down
GigabitEthernet0/2     unassigned      YES unset  administratively down down
Vlan1                  unassigned      YES unset  administratively down down
```

**administratively down** veut dire : éteinte par la configuration. Un routeur Cisco démarre avec toutes ses interfaces **éteintes**, alors qu'un switch démarre avec tous ses ports allumés.

### 3.3 Configurer les deux interfaces

```text
configure terminal
hostname R1
no ip domain-lookup
interface gigabitEthernet 0/0
description LAN Bureaux
ip address 192.168.10.254 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/1
description LAN Serveurs
ip address 192.168.20.254 255.255.255.0
no shutdown
end
```

Contrôler :

```text
R1#show ip interface brief
Interface              IP-Address      OK? Method Status                Protocol
GigabitEthernet0/0     192.168.10.254  YES manual up                    up
GigabitEthernet0/1     192.168.20.254  YES manual up                    up
```

!!! tip "Lire les deux colonnes `Status` et `Protocol`"
    | Status | Protocol | Signification | Que faire |
    |---|---|---|---|
    | `up` | `up` | Tout va bien | — |
    | `administratively down` | `down` | Interface éteinte | `no shutdown` |
    | `down` | `down` | Allumée, mais pas de signal | Vérifier le câble et l'appareil d'en face |

## 4. Lire la table de routage

```text
R1#show ip route
Gateway of last resort is not set

     192.168.10.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.10.0/24 is directly connected, GigabitEthernet0/0
L       192.168.10.254/32 is directly connected, GigabitEthernet0/0
     192.168.20.0/24 is variably subnetted, 2 subnets, 2 masks
C       192.168.20.0/24 is directly connected, GigabitEthernet0/1
L       192.168.20.254/32 is directly connected, GigabitEthernet0/1
```

Personne n'a écrit ces routes : le routeur les a créées seul, dès que ses interfaces ont eu une adresse et sont passées à `up`.

Le reste de l'affichage, ligne par ligne :

- `Codes: L - local, C - connected…` : la légende des lettres, en tête de l'écran réel et retirée ici ;
- `Gateway of last resort is not set` : pas encore de route par défaut (voir la [partie 7](07-routes-statiques.md)) ;
- `… is variably subnetted…`, sans lettre au début : un simple **titre** de groupe, pas une route ;
- `/32` : un masque `255.255.255.255`, donc **une seule adresse**, celle du routeur.

| Lettre | Sens | Exemple |
|---|---|---|
| `C` (*connected*) | Un réseau branché directement sur le routeur | `192.168.10.0/24` par Gi0/0 |
| `L` (*local*) | L'adresse du routeur lui-même | `192.168.10.254/32` |
| `S` (*static*) | Une route écrite à la main | Voir la [partie 7](07-routes-statiques.md) |

## 5. Il manque encore quelque chose

🖥️ Sur `PC1` :

```text
ping 192.168.10.254
ping 192.168.20.11
```

La passerelle répond, `PC3` toujours pas. Le routeur est pourtant prêt.

!!! question "Pourquoi ? Réfléchir avant d'ouvrir la réponse"
    Que fait `PC1` quand la destination n'est pas dans son réseau ? Regarder `ipconfig`.

??? success "Réponse"
    `PC1` devrait confier le message à sa **passerelle**. Or `ipconfig` affiche `Default Gateway` vide : il ne sait pas à qui le donner. **Un routeur bien configuré ne sert à rien si les PC ne savent pas qu'il existe.**

🖥️ Renseigner la passerelle dans **Desktop > IP Configuration** :

| Appareil | Default Gateway |
|---|---|
| `PC1`, `PC2` | `192.168.10.254` |
| `PC3`, `SRV1` | `192.168.20.254` |

🖥️ Puis, sur `PC1`, deux fois :

```text
C:\>ping 192.168.20.11

Request timed out.
Request timed out.
Reply from 192.168.20.11: bytes=32 time<1ms TTL=127
Reply from 192.168.20.11: bytes=32 time<1ms TTL=127

C:\>ping 192.168.20.11

Reply from 192.168.20.11: bytes=32 time<1ms TTL=127
Reply from 192.168.20.11: bytes=32 time<1ms TTL=127
Reply from 192.168.20.11: bytes=32 time<1ms TTL=127
Reply from 192.168.20.11: bytes=32 time<1ms TTL=127
```

Les pertes du début viennent des recherches ARP, une de chaque côté du routeur.

!!! info "Le TTL compte les routeurs"
    Le **TTL** (*Time To Live*) est un compteur que chaque routeur diminue de 1. Entre voisins, `PC1` recevait `TTL=128`. Ici, il reçoit **`TTL=127`** : un routeur a été traversé. Le TTL évite qu'un paquet perdu tourne sans fin : à 0, il est jeté. Dans Packet Tracer, les PC partent de 128 et les équipements Cisco de 255. `TTL=255` vient donc d'un switch ou d'un routeur sans intermédiaire.

## 6. Suivre le chemin et trouver les preuves

### 6.1 Le chemin, avec `tracert`

🖥️ Sur `PC1` :

```text
C:\>tracert 192.168.20.20

  1   0 ms      0 ms      0 ms      192.168.10.254
  2   *         0 ms      0 ms      192.168.20.20

Trace complete.
```

Chaque ligne est une étape, testée **trois fois** : d'où les trois temps. Le premier saut est la passerelle, le second est le serveur. Une étoile isolée est une réponse arrivée trop tard, sans gravité.

### 6.2 Les adresses MAC s'arrêtent au routeur

🖥️ Sur `PC1` :

```text
C:\>arp -a
  Internet Address      Physical Address      Type
  192.168.10.12         000c.85d9.b947        dynamic
  192.168.10.254        0001.642b.6d01        dynamic
```

`PC1` vient de parler à `PC3` et à `SRV1`, et pourtant **leurs adresses n'y sont pas**. Il n'a écrit que l'adresse MAC de la passerelle sur ses trames.

🌐 `R1`, lui, connaît les deux côtés :

```text
R1#show arp
Protocol  Address          Age (min)  Hardware Addr   Type   Interface
Internet  192.168.10.11           0   000A.F3BE.92E6  ARPA   GigabitEthernet0/0
Internet  192.168.10.254          -   0001.642B.6D01  ARPA   GigabitEthernet0/0
Internet  192.168.20.11           0   0006.2AE5.2499  ARPA   GigabitEthernet0/1
Internet  192.168.20.20           0   0090.2B86.DED6  ARPA   GigabitEthernet0/1
Internet  192.168.20.254          -   0001.642B.6D02  ARPA   GigabitEthernet0/1
```

### 6.3 Le voir en mode Simulation

1. 🧰 Mode **Simulation**, filtre **ICMP** seulement.
2. 🖥️ `PC1` : `ping 192.168.20.11`, puis avancer jusqu'à ce que l'enveloppe soit sur `R1`.
3. 🧰 Cliquer sur l'enveloppe, puis comparer les onglets **Inbound PDU Details** (entrée) et **Outbound PDU Details** (sortie).

| Champ | À l'entrée de `R1` | À la sortie de `R1` |
|---|---|---|
| MAC source | `PC1` | **`R1` Gi0/1** |
| MAC destination | **`R1` Gi0/0** | `PC3` |
| IP source | `192.168.10.11` | `192.168.10.11` |
| IP destination | `192.168.20.11` | `192.168.20.11` |

C'est la démonstration du schéma de la [partie 1](01-comprendre-les-roles.md#52-le-trajet-complet-dun-message).

## 7. Le routeur bloque les diffusions

1. 🧰 Mode **Simulation**, filtre **ARP** seulement.
2. 🖥️ Sur `PC1` : `arp -d`, puis `ping 192.168.10.12`.
3. 🧰 Avancer : la demande ARP va vers `PC2` **et** vers `R1`, mais ne sort pas de l'autre côté.

`PC3` et `SRV1` ne sont pas dérangés. Chaque interface du routeur est la limite d'un **domaine de diffusion**.

🧰 Revenir en mode **Realtime**, puis 🌐 sauvegarder `R1` : `copy running-config startup-config`.

!!! success "Vérifier son lab"
    - [ ] `show ip interface brief` : Gi0/0 et Gi0/1 sont `up up`.
    - [ ] `PC1` et `PC2` joignent `PC3` et `SRV1`, avec `TTL=127`.
    - [ ] `tracert` montre deux lignes.
    - [ ] La configuration de `R1` est sauvegardée.

    Maquette terminée : [`06-routeur-corrige.pkt`](fichiers/06-routeur-corrige.pkt).

!!! failure "Si ça ne marche pas : avancer pas à pas depuis `PC1`"
    | Test | S'il échoue |
    |---|---|
    | 1. `ping 192.168.10.12` (voisin) | Adresse, masque ou câble de `PC1` |
    | 2. `ping 192.168.10.254` (passerelle) | Gi0/0 de `R1` : adresse ou `no shutdown` |
    | 3. `ping 192.168.20.254` (autre côté du routeur) | Passerelle de `PC1` absente ou fausse, ou Gi0/1 éteinte |
    | 4. `ping 192.168.20.11` (destination) | Passerelle, adresse ou câble de `PC3` |

    Le premier test qui échoue désigne la zone de la panne.

## 8. Exercices

### Exercice 1 : ajouter un troisième réseau

Ajouter un switch `SW3` et un PC `PC4` sur l'interface **Gi0/2** de `R1`, avec le réseau `192.168.30.0/24`. `PC4` doit joindre `SRV1`.

??? success "Réponse"
    Câbles droits : `PC4` FastEthernet0 → `SW3` FastEthernet0/1, `SW3` GigabitEthernet0/1 → `R1` GigabitEthernet0/2.

    ```text
    configure terminal
    interface gigabitEthernet 0/2
    description LAN Atelier
    ip address 192.168.30.254 255.255.255.0
    no shutdown
    end
    ```

    `PC4` : `192.168.30.11`, masque `255.255.255.0`, passerelle `192.168.30.254`. Aucune route à écrire : `R1` est branché sur les trois réseaux.

### Exercice 2 : la passerelle oubliée du serveur

Effacer la passerelle de `SRV1`. `PC1` peut-il encore le joindre ? Et `PC3` ?

??? success "Réponse"
    `PC3` y arrive, car c'est un voisin. `PC1` obtient `Request timed out` : sa demande **arrive** au serveur, mais le serveur ne sait pas à qui confier la **réponse**. Un ping est toujours un **aller-retour**. Remettre `192.168.20.254` ensuite.

### Exercice 3 : deux interfaces dans le même réseau

Essayer de donner à Gi0/2 l'adresse `192.168.10.253 255.255.255.0`. Que répond `R1`, et pourquoi ?

??? success "Réponse"
    `% 192.168.10.0 overlaps with GigabitEthernet0/0`. Chaque interface d'un routeur doit être dans un réseau **différent**. Sinon, il ne saurait pas par laquelle sortir.

### Exercice 4 : ouvrir une page web

Depuis `PC1`, **Desktop > Web Browser**, ouvrir `http://192.168.20.20`. Dans quelle couche OSI travaille le navigateur ? Et le routeur ?

??? success "Réponse"
    La page du serveur s'affiche. Le navigateur travaille en couche 7 (HTTP). Le routeur ne regarde que la couche 3 : il transmet de la même façon un ping et une page web.

## 9. Questions de révision

1. Pourquoi les interfaces du routeur étaient-elles rouges au départ ?
2. Que signifient les lettres `C` et `L` dans la table de routage ?
3. Quelle adresse MAC de destination `PC1` écrit-il pour joindre `SRV1` ?
4. Un ping répond avec `TTL=125`, pour une machine dont le TTL de départ est 128. Combien de routeurs ont été traversés ?
5. `PC1` joint sa passerelle, mais aucun autre réseau. Citer deux causes possibles.
6. La commande `show mac address-table` est refusée sur `R1`. Pourquoi est-ce logique ?

??? success "Corrigé"
    1. Un routeur Cisco démarre avec ses interfaces éteintes. Il faut `no shutdown` sur chacune.
    2. `C` : réseau directement branché. `L` : adresse propre du routeur sur cette interface.
    3. Celle de sa passerelle, l'interface Gi0/0 de `R1`.
    4. Trois : 128 − 125. Le compte porte sur le chemin de la **réponse**, en général le même qu'à l'aller.
    5. La passerelle n'est pas renseignée sur `PC1`, l'autre interface du routeur est éteinte, ou la destination n'a pas de passerelle.
    6. Une table MAC associe des adresses à des ports de commutation. Le routeur n'en a pas ici : il utilise une table de routage et une table ARP.

---

## Ressources

- [RFC 1812](https://www.rfc-editor.org/rfc/rfc1812) — ce qu'un routeur IPv4 doit savoir faire

Partie précédente : [5. Configurer un switch](05-configurer-un-switch.md) · Partie suivante : [7. Routes statiques](07-routes-statiques.md)

*[TTL]: Time To Live : compteur diminué de 1 par chaque routeur
*[ARP]: Address Resolution Protocol : trouve l'adresse MAC qui correspond à une adresse IP
*[LAN]: Local Area Network : réseau local
*[ICMP]: Internet Control Message Protocol : le protocole utilisé par ping
*[PDU]: Protocol Data Unit : nom général d'un message, quelle que soit la couche
