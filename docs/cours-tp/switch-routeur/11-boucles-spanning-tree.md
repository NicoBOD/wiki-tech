---
title: "TP : boucles réseau et Spanning Tree (STP, Rapid-PVST, PortFast)"
description: "Pourquoi un câble de trop entre switchs peut bloquer tout un réseau, comment le Spanning Tree l'évite, comment choisir le switch racine et accélérer la reprise."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - switch
  - spanning-tree
  - redondance
  - cisco-ios
  - packet-tracer
  - travaux-pratiques
difficulty: intermédiaire
os: Cisco Packet Tracer 9.0, switch Catalyst 2960
status: publié
---

# TP : relier des switchs en boucle sans danger

!!! abstract "Résumé"
    Deux chemins valent mieux qu'un : si un câble casse, l'autre prend le relais. Mais entre des switchs, deux chemins forment une **boucle**, et une boucle peut arrêter tout le réseau en quelques secondes.

    Le protocole **Spanning Tree** résout ce problème : il **bloque** le lien en trop et le rouvre en cas de panne. Ce TP l'observe, choisit le switch racine, puis coupe un câble pour voir la bascule.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Type | Travaux pratiques |
| Version décrite | Cisco Packet Tracer 9.0, switchs Catalyst 2960 |
| Place dans le parcours | Partie 11 sur 15 du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

## 1. Pourquoi une boucle est-elle si grave ?

Un switch envoie une **diffusion** par tous ses ports, sauf celui d'entrée. Avec trois switchs en triangle, la diffusion fait le tour, revient, repart… et ne s'arrête jamais. Chaque nouvelle diffusion s'ajoute aux précédentes, et les PC reçoivent les mêmes messages sans fin. C'est une **tempête de diffusion** (*broadcast storm*).

Un paquet IP perdu est arrêté par son TTL. Une **trame** Ethernet n'a **pas de TTL** : rien ne l'arrête, sauf débrancher un câble.

| Conséquence | Ce que l'on voit |
|---|---|
| Liens saturés | Plus personne ne travaille |
| Table MAC instable | La même adresse saute d'un port à l'autre |
| Processeur du switch saturé | On ne peut même plus l'administrer |

Cause fréquente : un utilisateur qui rebranche un câble libre… dans une autre prise du même mur.

## 2. La solution : Spanning Tree

Des petits messages, les **BPDU**, circulent toutes les 2 secondes entre les switchs. Grâce à eux, le protocole **STP** construit un arbre sans boucle, en trois temps :

1. les switchs élisent un **switch racine** (*root bridge*) : celui qui a le plus petit **identifiant**, formé de la priorité, puis de l'adresse MAC ;
2. chaque autre switch garde son **meilleur chemin** vers la racine ;
3. il reste un lien en trop, qui n'est le meilleur chemin de personne. Un seul de ses deux ports reste ouvert : celui du switch **le plus proche de la racine** ; à égalité, celui du switch au **plus petit identifiant**. L'autre port est **bloqué**, mais reste à l'écoute, prêt à servir.

![Sans Spanning Tree la diffusion tourne sans fin, avec Spanning Tree un lien est bloqué](images/schema-boucle-stp.svg){ loading=lazy }
/// caption
Le lien en trop n'est pas perdu : il attend, prêt à servir
///

| Rôle du port | Sens | État |
|---|---|---|
| `Root` | Le meilleur chemin vers la racine. **Un par switch**, aucun sur la racine | `FWD` (transmet) |
| `Desg` (*designated*) | Le port qui dessert un lien | `FWD` |
| `Altn` (*alternate*) | Le chemin de secours | **`BLK`** (bloqué) |

Le « meilleur » chemin est celui dont le **coût** total est le plus faible :

| Débit | Coût |
|---|---|
| 10 Mbit/s | 100 |
| 100 Mbit/s | 19 |
| 1 Gbit/s | 4 |
| 10 Gbit/s | 2 |

STP est **actif par défaut** sur les switchs Cisco. C'est lui qui garde les voyants orange une trentaine de secondes : le port écoute avant de transmettre.

## 3. La maquette

Télécharger [`11-boucle-depart.pkt`](fichiers/11-boucle-depart.pkt), ou la monter avec trois `2960` et des câbles **croisés** entre switchs.

![Trois switchs reliés en triangle, un PC sur SW2 et un sur SW3](images/topologie-11.svg){ loading=lazy }
/// caption
Trois liens là où deux suffiraient
///

| De | Vers |
|---|---|
| `SW1` Gi0/1 | `SW2` Gi0/1 |
| `SW1` Gi0/2 | `SW3` Gi0/1 |
| `SW2` Gi0/2 | `SW3` Gi0/2 |
| `PC1` (`192.168.1.11`) | `SW2` Fa0/1 |
| `PC2` (`192.168.1.12`) | `SW3` Fa0/1 |

🧰 Regarder les voyants des liens entre switchs : **l'un d'eux reste orange**, même après une longue attente. C'est le port bloqué. 🖥️ `PC1` joint pourtant `PC2`.

## 4. Trouver la racine et le port bloqué

🔀 Sur chacun des trois switchs, après `enable` : `show spanning-tree`

Le port bloqué est ici sur `SW1` :

```text
SW1#show spanning-tree
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0001.6377.ECDB
             Cost        4
             Port        25(GigabitEthernet0/1)

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0002.4A22.9315

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Gi0/1            Root FWD 4         128.25   P2p
Gi0/2            Altn BLK 4         128.26   P2p
```

Et la racine est `SW2`, qui le dit en toutes lettres :

```text
SW2#show spanning-tree
  Root ID    Priority    32769
             Address     0001.6377.ECDB
             This bridge is the root
```

!!! info "Le résultat peut être différent sur une maquette montée à la main"
    Les trois switchs ont la même priorité, 32769 (32768 + le numéro du VLAN). C'est donc la **plus petite adresse MAC** qui décide, et Packet Tracer les tire au hasard. Remplir ce tableau pour sa propre maquette :

    | Switch | Priorité | Adresse MAC | Racine ? | Port `Root` | Port `Altn` |
    |---|---|---|---|---|---|
    | `SW1` | | | | | |
    | `SW2` | | | | | |
    | `SW3` | | | | | |

!!! question "Laisser le hasard décider, est-ce gênant ?"
    Oui. La plus petite adresse MAC appartient souvent au switch le plus **ancien**. Une grande partie du trafic passerait alors par l'appareil le plus lent du réseau. On choisit donc soi-même la racine.

## 5. Choisir la racine

`SW1` est au centre du réseau : il sera la racine. `SW2` prendra sa place en cas de panne.

=== "SW1"

    ```text
    configure terminal
    spanning-tree vlan 1 root primary
    end
    ```

=== "SW2"

    ```text
    configure terminal
    spanning-tree vlan 1 root secondary
    end
    ```

Attendre une trentaine de secondes, puis 🔀 `show spanning-tree` :

| Switch | Priorité | Rôle |
|---|---|---|
| `SW1` | **24577** | `This bridge is the root`, tous les ports en `Desg FWD` |
| `SW2` | 28673 | Port `Root` : Gi0/1 |
| `SW3` | 32769 | Port `Root` : Gi0/1, port bloqué : **Gi0/2** |

**D'où viennent ces nombres ?** Les autres switchs ayant gardé 32768, `root primary` règle la priorité à 24576 et `root secondary` à 28672. Le switch y ajoute le numéro du VLAN, ici 1. **Le plus petit gagne.**

**Pourquoi ce lien, et ce port ?** Refaire le calcul à la main :

| Depuis | Chemin direct vers `SW1` | Chemin par l'autre switch | Choix |
|---|:---:|:---:|---|
| `SW2` | **4** | 4 + 4 = 8 | Gi0/1 |
| `SW3` | **4** | 4 + 4 = 8 | Gi0/1 |

Le lien `SW2` – `SW3` n'est le meilleur chemin de personne : c'est lui qui est en trop. À ses deux bouts, le coût est le même (4). L'identifiant départage : 28673 pour `SW2` contre 32769 pour `SW3`. Le port de `SW2` reste ouvert, celui de `SW3` se bloque.

![SW1 est la racine, le port Gi0/2 de SW3 est bloqué, les autres ports transmettent](images/schema-stp-roles.svg){ loading=lazy }
/// caption
Le rôle de chaque port après le choix de la racine
///

Le contrôle, sur `SW3` :

```text
SW3#show spanning-tree
Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------------------------------
Gi0/1            Root FWD 4         128.25   P2p
Fa0/1            Desg FWD 19        128.1    P2p
Gi0/2            Altn BLK 4         128.26   P2p
```

Le lien bloqué est maintenant celui entre `SW2` et `SW3` : le plus éloigné de la racine. Un réseau prévisible se dépanne plus facilement.

!!! note "Avec plusieurs VLAN"
    Cisco calcule un arbre **par VLAN** (PVST+). On peut donc écrire `spanning-tree vlan 10,20 root primary`, et même partager la charge : `SW1` racine du VLAN 10, `SW2` racine du VLAN 20.

## 6. Couper un câble

1. 🖥️ Sur `PC1`, lancer un ping continu : `ping -t 192.168.1.12`
2. 🔀 Sur `SW1`, couper le lien vers `SW3` :

    ```text
    configure terminal
    interface gigabitEthernet 0/2
    shutdown
    end
    ```

3. 🖥️ Observer : des `Request timed out`, puis les réponses reviennent.

    La coupure dure **une quarantaine de secondes** dans Packet Tracer. Le calcul donne 30 secondes, deux phases de 15 secondes ; le simulateur en ajoute quelques-unes. Si la panne a lieu plus loin, sur un lien que `SW3` ne voit pas tomber, le switch attend d'abord 20 secondes de plus (*Max Age*), soit 50 secondes. Ici, Gi0/2 de `SW3` passe de `BLK` à `LIS` (écoute), puis `LRN` (apprentissage), et enfin `FWD`. On peut suivre ces états avec `show spanning-tree` sur `SW3`.

4. 🔀 Rallumer le lien : `interface gigabitEthernet 0/2`, puis `no shutdown`.
5. 🖥️ Arrêter le ping avec ++ctrl+c++.

## 7. Aller plus vite : Rapid-PVST et PortFast

Le STP d'origine passe par des phases d'attente : 15 secondes d'écoute, puis 15 secondes d'apprentissage. Sa version rapide, **RSTP** (*Rapid Spanning Tree*), remplace ces attentes par un dialogue entre switchs.

| | STP / PVST+ | RSTP / Rapid-PVST+ |
|---|---|---|
| Reprise après une panne | 30 à 50 secondes | Quelques secondes au plus, souvent moins d'une |
| Port de secours | Repasse par les phases d'attente | Prend le relais immédiatement |
| À choisir | Très ancien matériel seulement | **Partout** |

🔀 Sur **les trois** switchs :

```text
configure terminal
spanning-tree mode rapid-pvst
end
```

Un port relié à un **PC** ne peut pas créer de boucle : inutile d'attendre. **PortFast** l'ouvre tout de suite, et **BPDU Guard** le coupe si un switch y est branché par erreur.

🔀 Sur `SW2` et `SW3` :

```text
configure terminal
interface fastEthernet 0/1
spanning-tree portfast
spanning-tree bpduguard enable
end
```

!!! danger "Jamais PortFast vers un autre switch"
    IOS l'affiche d'ailleurs à chaque fois : `portfast should only be enabled on ports connected to a single host`. Sur un lien entre switchs, il peut créer la boucle que STP devait éviter. `bpduguard` est le filet de sécurité : le port passe en `err-disabled`. Pour le remettre en service, voir la [partie 12](12-securiser-les-ports.md#33-reparer).

Refaire ensuite la coupure de la section 6.

Cette fois, **un seul ping se perd** : le port de secours prend le relais presque aussitôt.

```text
Reply from 192.168.1.12: bytes=32 time<1ms TTL=128
Request timed out.
Reply from 192.168.1.12: bytes=32 time<1ms TTL=128
```

Si la coupure dure encore longtemps, l'un des trois switchs est resté en `protocol ieee` : `show spanning-tree` le montre. Le mode rapide doit être actif partout.

🔀 `show spanning-tree` affiche maintenant `Spanning tree enabled protocol rstp`. Sauvegarder les trois switchs.

!!! success "Vérifier son lab"
    - [ ] `SW1` est la racine, avec la priorité 24577.
    - [ ] Un seul port est en `BLK`, sur `SW3`.
    - [ ] Après la coupure d'un lien, `PC1` finit par joindre `PC2` de nouveau.
    - [ ] Les trois switchs affichent `protocol rstp`.

    Maquette : [`11-boucle-corrige.pkt`](fichiers/11-boucle-corrige.pkt).

!!! failure "Si ça ne marche pas"
    | Symptôme | Cause probable |
    |---|---|
    | Aucun port bloqué | Un lien manque : il n'y a pas de boucle |
    | `SW1` n'est pas la racine | Commande tapée sur un autre switch, ou autre numéro de VLAN |
    | Le port du PC est `err-disabled` | Un switch est branché sur un port protégé par `bpduguard` |

## 8. EtherChannel : deux liens actifs en même temps

Avec STP, le second câble entre deux switchs ne sert à rien tant que tout va bien. **EtherChannel** réunit plusieurs câbles en **un seul lien logique** : STP n'y voit pas de boucle, les échanges se répartissent entre les câbles, et la perte d'un câble ne coupe pas le lien. Attention : un même échange entre deux machines passe toujours par le même câble. Deux liens de 1 Gbit/s servent donc mieux plusieurs PC à la fois, mais ne doublent pas la vitesse d'une seule copie de fichier.

| | Deux câbles avec STP | EtherChannel |
|---|---|---|
| Câbles utilisés | Un seul, l'autre attend | Tous |
| Perte d'un câble | Bascule | Le reste continue |
| Condition | Aucune | Mêmes réglages sur tous les ports du groupe |

!!! warning "Ne pas taper ces commandes sur la maquette en triangle"
    Gi0/1 et Gi0/2 y mènent à deux switchs **différents**. Cette section se lit d'abord, puis se pratique dans l'[exercice 3](#exercice-3-monter-un-etherchannel), sur une nouvelle maquette.

Quand deux switchs sont reliés par Gi0/1 **et** Gi0/2, taper sur chacun :

```text
configure terminal
interface range gigabitEthernet 0/1 - 2
channel-group 1 mode active
exit
interface port-channel 1
switchport mode trunk
end
show etherchannel summary
```

`mode active` utilise **LACP**, le protocole standard, compatible avec les autres marques. Dans le résumé, `SU` signifie que le groupe fonctionne, et `P` que le port en fait partie :

```text
Group  Port-channel  Protocol    Ports
------+-------------+-----------+----------------------------------------------
1      Po1(SU)           LACP   Gig0/1(P) Gig0/2(P)
```

!!! info "« suspended: LACP currently not enabled on the remote port »"
    Ce message apparaît tant que le second switch n'est pas configuré. Il est normal, et le groupe se forme dès que les deux côtés sont prêts.

## 9. Exercices

### Exercice 1 : prévoir avant de regarder

Sur la maquette corrigée, on donne à `SW3` la priorité 4096 : `spanning-tree vlan 1 priority 4096`. Quel switch devient la racine ? Quel lien sera bloqué ? Vérifier ensuite.

??? success "Réponse"
    `SW3` : 4096 est plus petit que 24576. Le lien bloqué est alors `SW1` – `SW2`, le seul qui ne touche pas la racine. Entre les deux, c'est le port de `SW1` ou de `SW2` ayant le plus grand identifiant qui se bloque, donc celui de `SW2` (28673, contre 24577). Revenir en arrière avec `no spanning-tree vlan 1 priority 4096`.

### Exercice 2 : une priorité refusée

Essayer `spanning-tree vlan 1 priority 5000`. Que répond le switch ?

??? success "Réponse"
    `% Bridge Priority must be in increments of 4096.` La priorité doit être un **multiple de 4096** (0, 4096, 8192… jusqu'à 61440). Le reste du nombre sert à écrire le numéro du VLAN.

### Exercice 3 : monter un EtherChannel

Dans une nouvelle maquette, relier deux `2960` par deux câbles croisés (Gi0/1 et Gi0/2), avec un PC de chaque côté. Constater le port bloqué, puis configurer EtherChannel.

??? success "Réponse"
    Appliquer la configuration de la section 8 sur les deux switchs. Contrôles : `show etherchannel summary` affiche `Po1(SU)` avec Gig0/1(P) et Gig0/2(P), et `show spanning-tree` ne montre plus qu'un seul lien entre les switchs, `Po1`, en `FWD`. Débrancher un des deux câbles : le ping continue.

## 10. Questions de révision

1. Pourquoi une trame peut-elle tourner sans fin, alors qu'un paquet IP finit par s'arrêter ?
2. Comment le switch racine est-il choisi si l'on ne configure rien ?
3. Un port en `BLK` est-il en panne ?
4. À quoi sert PortFast ? Où ne faut-il jamais le mettre ?
5. Quelle est la différence entre un lien de secours STP et un EtherChannel ?

??? success "Corrigé"
    1. Le paquet IP a un TTL, diminué par chaque routeur. La trame Ethernet n'a pas de compteur.
    2. La plus petite priorité gagne. Si elles sont égales, la plus petite adresse MAC.
    3. Non : il attend, prêt à prendre le relais. C'est le comportement voulu.
    4. À ouvrir immédiatement un port relié à un poste. Jamais sur un lien entre switchs.
    5. Avec STP, un seul lien travaille à la fois. Avec EtherChannel, tous travaillent ensemble.

---

## Ressources

- [Cisco : Understand Rapid Spanning Tree Protocol (802.1w)](https://www.cisco.com/c/en/us/support/docs/lan-switching/spanning-tree-protocol/24062-146.html) — le fonctionnement de RSTP, en anglais

Partie précédente : [10. Switch de niveau 3 et relais DHCP](10-switch-niveau-3-relais-dhcp.md) · Partie suivante : [12. Sécuriser les ports](12-securiser-les-ports.md)

*[STP]: Spanning Tree Protocol : évite les boucles entre switchs
*[RSTP]: Rapid Spanning Tree Protocol : version rapide de STP
*[PVST]: Per-VLAN Spanning Tree : un arbre par VLAN, chez Cisco
*[BPDU]: Bridge Protocol Data Unit : message échangé par les switchs pour STP
*[LACP]: Link Aggregation Control Protocol : protocole standard d'agrégation de liens
*[TTL]: Time To Live : compteur diminué de 1 par chaque routeur
