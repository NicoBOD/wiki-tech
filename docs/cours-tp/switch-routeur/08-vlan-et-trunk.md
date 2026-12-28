---
title: "TP : créer des VLAN et un trunk entre deux switchs Cisco"
description: "Séparer deux services sur les mêmes switchs avec des VLAN, transporter plusieurs VLAN sur un seul câble avec un trunk 802.1Q, et sécuriser ce trunk."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - switch
  - vlan
  - trunk
  - 802-1q
  - cisco-ios
  - packet-tracer
  - travaux-pratiques
difficulty: intermédiaire
os: Cisco Packet Tracer 9.0, switch Catalyst 2960
status: publié
---

# TP : séparer un réseau avec des VLAN

!!! abstract "Résumé"
    Un **VLAN** découpe un switch en plusieurs switchs virtuels. La comptabilité et le service technique peuvent ainsi partager le même appareil **sans se voir**.

    Ce TP crée deux VLAN sur deux switchs, constate qu'un simple câble entre eux ne suffit pas, puis configure un **trunk** et le sécurise.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Type | Travaux pratiques |
| Version décrite | Cisco Packet Tracer 9.0, switchs Catalyst 2960 |
| Place dans le parcours | Partie 8 sur 15 du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

## 1. Pourquoi des VLAN ?

Sans VLAN, toutes les machines d'un switch sont dans le même domaine de diffusion. Pour séparer deux services, il faudrait acheter deux switchs.

| | Deux switchs séparés | Un switch avec deux VLAN |
|---|---|---|
| Séparation | Oui | Oui |
| Matériel | Deux appareils par étage | Un seul |
| Un poste change de service | Tirer ou déplacer un câble | Une commande |
| Un service sur plusieurs étages | Deux câbles entre les étages | Un seul câble, en trunk |

![Un switch avec deux VLAN, à gauche, équivaut à deux switchs séparés, à droite](images/schema-vlan-deux-switchs.svg){ loading=lazy }
/// caption
Un seul boîtier, deux réseaux qui ne se voient pas
///

Un VLAN se reconnaît à son **numéro**, de 1 à 4094. Règle pratique : **un VLAN = un réseau IP**. Ici, le VLAN 10 utilise `192.168.10.0/24` et le VLAN 20 `192.168.20.0/24`.

Quand deux switchs portent les mêmes VLAN, un seul câble suffit entre eux, à condition de ne pas mélanger les trames. Ce câble partagé s'appelle un **trunk**. Avant d'y envoyer une trame, le switch y ajoute une **étiquette** (*tag*) avec le numéro du VLAN. Le switch d'en face la lit, choisit les bons ports, puis la retire. La norme qui décrit cette étiquette est **802.1Q**, écrite `dot1Q` dans les commandes.

Comparaison : deux services mettent leur courrier dans le même sac. Une pastille de couleur sur chaque lettre permet de refaire les deux piles à l'arrivée.

![Le port d'accès ne transporte pas d'étiquette, le trunk en ajoute une par VLAN](images/schema-trunk-8021q.svg){ loading=lazy }
/// caption
L'étiquette 802.1Q n'existe que sur le trunk
///

| | Port **d'accès** | Port **trunk** |
|---|---|---|
| Relié à | Un PC, une imprimante, un serveur | Un autre switch, un routeur, un point d'accès Wi-Fi |
| Nombre de VLAN | **Un seul** | **Plusieurs** |
| Étiquette 802.1Q | Non : le PC ignore son VLAN | Oui, sauf pour le VLAN natif |

## 2. La maquette

Télécharger [`08-vlan-depart.pkt`](fichiers/08-vlan-depart.pkt), ou la monter.

![Deux switchs reliés par un trunk, avec un PC de chaque VLAN sur chacun](images/topologie-08.svg){ loading=lazy }
/// caption
Chaque service a un poste sur chaque switch. Les adresses du schéma sont celles de la fin du TP
///

Au départ, les quatre PC sont **volontairement dans le même réseau** :

| PC | Adresse de départ | Port | VLAN prévu |
|---|---|---|---|
| `PC1` | `192.168.10.11` | `SW1` Fa0/1 | 10 COMPTA |
| `PC2` | `192.168.10.12` | `SW1` Fa0/11 | 20 TECHNIQUE |
| `PC3` | `192.168.10.13` | `SW2` Fa0/1 | 10 COMPTA |
| `PC4` | `192.168.10.14` | `SW2` Fa0/11 | 20 TECHNIQUE |

Masque `255.255.255.0`, sans passerelle. Un câble **croisé** relie `SW1` Gi0/1 à `SW2` Gi0/1.

| Ports de chaque switch | VLAN |
|---|---|
| Fa0/1 à Fa0/10 | 10 COMPTA |
| Fa0/11 à Fa0/20 | 20 TECHNIQUE |
| Gi0/1 | Trunk vers l'autre switch |

🖥️ Depuis `PC1`, vérifier que tout le monde répond : `ping 192.168.10.12`, `.13`, `.14`.

## 3. Créer les VLAN

### 3.1 L'état de départ

🔀 Sur `SW1`, après `enable` : `show vlan brief`

Tous les ports sont dans le **VLAN 1**, nommé `default`. Les VLAN 1002 à 1005 sont d'anciens VLAN réservés : ils apparaissent toujours et ne servent plus.

### 3.2 Créer, nommer, affecter

🔀 Taper **les mêmes commandes sur `SW1` et sur `SW2`** (en changeant le nom) :

```text
enable
configure terminal
hostname SW1
vlan 10
name COMPTA
vlan 20
name TECHNIQUE
exit
interface range fastEthernet 0/1 - 10
switchport mode access
switchport access vlan 10
exit
interface range fastEthernet 0/11 - 20
switchport mode access
switchport access vlan 20
end
show vlan brief
```

Le résultat doit montrer les ports Fa0/1 à Fa0/10 en face de `COMPTA`, et Fa0/11 à Fa0/20 en face de `TECHNIQUE`. Fa0/21 à Fa0/24, Gi0/1 et Gi0/2 restent dans le VLAN 1.

```text
VLAN Name                             Status    Ports
---- -------------------------------- --------- -------------------------------
1    default                          active    Fa0/21, Fa0/22, Fa0/23, Fa0/24
                                                Gig0/1, Gig0/2
10   COMPTA                           active    Fa0/1, Fa0/2, Fa0/3, Fa0/4
                                                Fa0/5, Fa0/6, Fa0/7, Fa0/8
                                                Fa0/9, Fa0/10
20   TECHNIQUE                        active    Fa0/11, Fa0/12, Fa0/13, Fa0/14
                                                Fa0/15, Fa0/16, Fa0/17, Fa0/18
                                                Fa0/19, Fa0/20
```

| Commande | Rôle |
|---|---|
| `vlan 10`, puis `name COMPTA` | Crée le VLAN 10 et lui donne un nom |
| `switchport mode access` | Réserve le port à un appareil terminal : il ne deviendra jamais un trunk |
| `switchport access vlan 10` | Range le port dans le VLAN 10 |

!!! tip "`interface range`"
    Cette commande configure plusieurs ports à la fois. Attention à l'espace de chaque côté du tiret : `0/1 - 10`.

### 3.3 Constater la séparation

🖥️ Sur `PC1` : `ping 192.168.10.12`

```text
Request timed out.
Request timed out.
```

`PC1` et `PC2` ont des adresses du **même réseau IP** et sont sur le **même switch**. Pourtant, ils ne se voient plus. Le VLAN sépare en **couche 2** : la demande ARP de `PC1` n'atteint jamais `PC2`.

### 3.4 Un réseau IP par VLAN

🖥️ Corriger les adresses du VLAN 20 :

| PC | Nouvelle adresse |
|---|---|
| `PC2` | `192.168.20.12` |
| `PC4` | `192.168.20.14` |

### 3.5 Un deuxième constat

🖥️ `PC1` vers `PC3`, tous deux dans le VLAN 10, mais sur deux switchs : `ping 192.168.10.13` échoue aussi.

!!! question "Pourquoi, alors que le câble est branché et vert ?"
    Regarder dans quel VLAN se trouve Gi0/1.

??? success "Réponse"
    Gi0/1 est encore un port du **VLAN 1**. Il ne transporte que le VLAN 1. Les trames du VLAN 10 n'ont pas le droit de l'emprunter. Il faut en faire un **trunk**.

## 4. Configurer le trunk

🔀 Sur `SW1` **et** `SW2` :

```text
configure terminal
interface gigabitEthernet 0/1
switchport mode trunk
end
show interfaces trunk
```

```text
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      1

Port        Vlans allowed on trunk
Gig0/1      1-1005

Port        Vlans allowed and active in management domain
Gig0/1      1,10,20

Port        Vlans in spanning tree forwarding state and not pruned
Gig0/1      1,10,20
```

Les quatre blocs se lisent dans l'ordre :

1. le port est bien en trunk (`trunking`), avec son VLAN natif ;
2. les VLAN **autorisés** sur ce câble ;
3. ceux qui sont autorisés **et** créés sur ce switch ;
4. ceux qui **passent vraiment** en ce moment.

Par défaut, tous les VLAN sont autorisés. Packet Tracer l'écrit `1-1005` ; un vrai switch affiche `1-4094`.

Juste après la commande, le quatrième bloc affiche `none` : le switch vérifie d'abord qu'il n'y a pas de boucle. Attendre une trentaine de secondes, relancer `show interfaces trunk`, puis tester :

| Test | Résultat attendu |
|---|---|
| 🖥️ `PC1` → `PC3` (`192.168.10.13`) | ✅ Même VLAN |
| 🖥️ `PC2` → `PC4` (`192.168.20.14`) | ✅ Même VLAN |
| 🖥️ `PC1` → `PC2` (`192.168.20.12`) | ❌ VLAN différents, et c'est **voulu** |

🔀 La table MAC range maintenant les adresses **par VLAN** :

```text
SW1#show mac address-table
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----
  10    0009.7ce8.e9be    DYNAMIC     Fa0/1
  10    0060.7013.494b    DYNAMIC     Gig0/1
  20    00d0.97b4.7bc7    DYNAMIC     Gig0/1
  20    00e0.f946.6234    DYNAMIC     Fa0/11
```

Ce tableau est un extrait : une adresse de `SW2` lui-même apparaît aussi sur Gig0/1, dans plusieurs VLAN.

!!! info "Les trunks qui se créent tout seuls : DTP"
    En configurant seulement `SW1`, on constate que `SW2` passe aussi en trunk. C'est le protocole **DTP** : les switchs Cisco négocient. C'est pratique, mais dangereux : un pirate branché sur une prise peut négocier un trunk et accéder à **tous** les VLAN. Deux réglages l'empêchent : `switchport mode access` sur les prises des postes, déjà fait pour Fa0/1 à Fa0/20, et `switchport nonegotiate` sur le trunk, fait dans la section suivante. Les ports encore libres (Fa0/21 à Fa0/24 et Gi0/2) restent ouverts à la négociation : la [partie 12](12-securiser-les-ports.md#4-fermer-les-prises-inutilisees) montre comment les fermer.

## 5. Sécuriser le trunk

Quatre réglages, à faire sur **les deux** switchs :

1. un **VLAN natif** dédié et inutilisé, 999 au lieu de 1 : `switchport trunk native vlan 999`. C'est le VLAN des trames qui circulent **sans** étiquette ;
2. une **liste** des VLAN autorisés : `switchport trunk allowed vlan …` ;
3. la fin de la **négociation** DTP : `switchport nonegotiate` ;
4. un VLAN d'**administration**, 99, qui porte l'adresse IP du switch : `interface vlan 99`. Il remplace `Vlan1`, utilisé dans la [partie 5](05-configurer-un-switch.md).

=== "SW1"

    ```text
    configure terminal
    vlan 99
    name ADMIN
    vlan 999
    name NATIF
    exit
    interface gigabitEthernet 0/1
    switchport mode trunk
    switchport trunk native vlan 999
    switchport trunk allowed vlan 10,20,99,999
    switchport nonegotiate
    exit
    interface vlan 99
    ip address 192.168.99.2 255.255.255.0
    no shutdown
    exit
    ip default-gateway 192.168.99.254
    end
    ```

=== "SW2"

    ```text
    configure terminal
    vlan 99
    name ADMIN
    vlan 999
    name NATIF
    exit
    interface gigabitEthernet 0/1
    switchport mode trunk
    switchport trunk native vlan 999
    switchport trunk allowed vlan 10,20,99,999
    switchport nonegotiate
    exit
    interface vlan 99
    ip address 192.168.99.3 255.255.255.0
    no shutdown
    exit
    ip default-gateway 192.168.99.254
    end
    ```

!!! warning "Un message inquiétant entre les deux switchs"
    Tant qu'un seul switch est configuré, un message comme celui-ci apparaît :

    ```text
    %SPANTREE-2-BLOCK_PVID_LOCAL: Blocking GigabitEthernet0/1 on VLAN0999. Inconsistent local vlan.
    ```

    Les deux extrémités n'ont pas le **même VLAN natif**. Le message disparaît dès que le second switch est configuré. S'il persiste, comparer `show interfaces trunk` des deux côtés.

!!! question "Qu'est-ce que le VLAN natif ?"
    C'est le VLAN dont les trames voyagent **sans étiquette** sur le trunk. Si une trame arrive sans étiquette, le switch la place dans ce VLAN. En choisissant un VLAN où il n'y a personne, une trame sans étiquette envoyée par un pirate n'arrive nulle part.

🔀 Contrôle sur `SW1` :

```text
SW1#show interfaces trunk
Port        Mode         Encapsulation  Status        Native vlan
Gig0/1      on           802.1q         trunking      999

Port        Vlans allowed on trunk
Gig0/1      10,20,99,999

SW1#ping 192.168.99.3
..!!!
Success rate is 60 percent (3/5), round-trip min/avg/max = 0/0/0 ms
```

Sur un équipement Cisco, `!` est une réponse et `.` une réponse manquante. Relancer : `!!!!!`.

🔀 Sauvegarder les deux switchs.

!!! danger "Ajouter un VLAN à un trunk sans tout casser"
    Pour ajouter le VLAN 30 à la liste, écrire `switchport trunk allowed vlan `**`add`**` 30`. Sans le mot `add`, la nouvelle liste **remplace** l'ancienne : tous les autres VLAN sont coupés d'un coup. Cette erreur a arrêté plus d'une entreprise.

!!! success "Vérifier son lab"
    - [ ] `show vlan brief` : les VLAN 10, 20, 99 et 999 existent sur les **deux** switchs.
    - [ ] `show interfaces trunk` : même VLAN natif et même liste des deux côtés.
    - [ ] `PC1` joint `PC3`, `PC2` joint `PC4`, et `PC1` **ne joint pas** `PC2`.

    Maquettes : [avant le trunk](fichiers/08-vlan-sans-trunk.pkt) · [terminée](fichiers/08-vlan-corrige.pkt).

!!! failure "Si ça ne marche pas"
    | Symptôme | Cause probable | Commande de contrôle |
    |---|---|---|
    | Deux PC du même VLAN, sur le même switch, ne se voient pas | Un port n'est pas dans le bon VLAN | `show vlan brief` |
    | Même VLAN, switchs différents : échec | Trunk absent, ou VLAN hors de la liste | `show interfaces trunk` |
    | Un VLAN passe, l'autre non | VLAN non créé sur un des switchs, ou oublié dans la liste | `show vlan brief` des deux côtés |
    | Un port n'apparaît plus dans `show vlan brief` | Il est en trunk : c'est normal | `show interfaces trunk` |
    | `PC1` joint `PC2` | Tous deux dans le même VLAN et le même réseau | `show vlan brief` |

## 6. Exercices

### Exercice 1 : changer un poste de service

`PC2` rejoint la comptabilité. Faire le nécessaire **sans toucher aux câbles**.

??? success "Réponse"
    ```text
    configure terminal
    interface fastEthernet 0/11
    switchport access vlan 10
    end
    ```

    Puis changer son adresse IP pour une adresse libre du VLAN 10, par exemple `192.168.10.12`. Les deux sont nécessaires. Remettre ensuite le VLAN 20 et `192.168.20.12`.

### Exercice 2 : ajouter un service

Créer un VLAN 30 `DIRECTION`, réseau `192.168.30.0/24`, avec un nouveau PC sur Fa0/21 de chaque switch. Ils doivent se joindre.

??? success "Réponse"
    Sur les **deux** switchs :

    ```text
    configure terminal
    vlan 30
    name DIRECTION
    exit
    interface fastEthernet 0/21
    switchport mode access
    switchport access vlan 30
    exit
    interface gigabitEthernet 0/1
    switchport trunk allowed vlan add 30
    end
    ```

    Adresses : `192.168.30.11` et `192.168.30.12`. L'oubli de la dernière étape est l'erreur la plus fréquente.

### Exercice 3 : supprimer un VLAN utilisé

Sur `SW2`, taper `no vlan 20` en mode configuration, puis `show vlan brief`. Où est passé le port de `PC4` ? Comment réparer ?

??? success "Réponse"
    Fa0/11 à Fa0/20 ont disparu de la liste : ils appartiennent à un VLAN qui n'existe plus et sont inactifs. Recréer le VLAN suffit : `vlan 20`, puis `name TECHNIQUE`. Les ports avaient gardé leur affectation.

### Exercice 4 : plan de VLAN

Une école a 40 postes d'administration, 200 postes dans les salles, 15 imprimantes, 60 téléphones IP et un réseau Wi-Fi pour les visiteurs. Proposer un plan : numéro, nom, réseau, masque.

??? success "Réponse"
    Une solution parmi d'autres :

    | VLAN | Nom | Réseau | Raison |
    |---|---|---|---|
    | 10 | ADMINISTRATION | `10.10.10.0/24` | Données sensibles, séparées |
    | 20 | SALLES | `10.10.20.0/23` | 200 postes et de la marge (510 adresses) |
    | 30 | IMPRIMANTES | `10.10.30.0/24` | Peu mises à jour : à isoler |
    | 40 | TELEPHONES | `10.10.40.0/24` | Voix prioritaire |
    | 50 | VISITEURS | `10.10.50.0/24` | Accès à Internet seulement |
    | 99 | GESTION | `10.10.99.0/24` | Administration des switchs |
    | 999 | NATIF | — | VLAN natif des trunks, vide |

    Une bonne habitude : reprendre le numéro du VLAN dans l'adresse. On lit alors le service directement dans l'adresse IP.

## 7. Questions de révision

1. Que signifie « un VLAN est un domaine de diffusion » ?
2. Quelle est la différence entre un port d'accès et un trunk ?
3. Le PC sait-il dans quel VLAN il se trouve ?
4. Pourquoi ne pas laisser le VLAN 1 comme VLAN natif ?
5. Que fait `switchport trunk allowed vlan 30` sur un trunk qui transportait 10 et 20 ?
6. Comment faire communiquer le VLAN 10 et le VLAN 20 ?

??? success "Corrigé"
    1. Une diffusion envoyée dans un VLAN n'est reçue que par les machines de ce VLAN.
    2. Le port d'accès transporte un seul VLAN, sans étiquette, vers un appareil terminal. Le trunk en transporte plusieurs, avec une étiquette, vers un autre équipement réseau.
    3. Non. C'est le **port du switch** qui décide. Le PC ne voit que son adresse IP.
    4. Tous les ports y sont par défaut, et plusieurs attaques s'appuient dessus. Un VLAN natif vide et dédié est plus sûr.
    5. Il remplace la liste : 10 et 20 sont coupés. Il fallait écrire `add 30`.
    6. Avec un équipement de couche 3 : un [routeur](09-routage-inter-vlan.md) ou un [switch de niveau 3](10-switch-niveau-3-relais-dhcp.md).

---

## Ressources

- [Cisco : Understand and Configure 802.1Q trunking](https://www.cisco.com/c/en/us/support/docs/lan-switching/8021q/17056-741-4.html) — le fonctionnement du trunk, en anglais

Partie précédente : [7. Routes statiques](07-routes-statiques.md) · Partie suivante : [9. Routage inter-VLAN](09-routage-inter-vlan.md)

*[VLAN]: Virtual Local Area Network : réseau local virtuel
*[DTP]: Dynamic Trunking Protocol : négociation automatique des trunks chez Cisco
*[ARP]: Address Resolution Protocol : trouve l'adresse MAC qui correspond à une adresse IP
