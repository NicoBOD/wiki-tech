---
title: "TP : voir un switch apprendre (table MAC, ARP, diffusion)"
description: "Observer la table d'adresses MAC d'un switch Cisco se remplir, comprendre l'inondation et la diffusion, et lire la table ARP d'un PC dans Packet Tracer."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - switch
  - table-mac
  - arp
  - packet-tracer
  - travaux-pratiques
difficulty: débutant
os: Cisco Packet Tracer 9.0, switch Catalyst 2960
status: publié
---

# TP : voir un switch apprendre

!!! abstract "Résumé"
    Un switch neuf ne connaît personne. Ce TP vide sa mémoire, fait parler les PC un par un et regarde la **table MAC** se remplir. On y découvre aussi la **table ARP** des PC, et ce que voit un switch quand un second switch est branché derrière lui.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant |
| Type | Travaux pratiques |
| Version décrite | Cisco Packet Tracer 9.0, switchs Catalyst 2960 |
| Place dans le parcours | Partie 4 sur 15 du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

## 1. La maquette

Télécharger [`04-table-mac-depart.pkt`](fichiers/04-table-mac-depart.pkt), ou la monter avec les tableaux ci-dessous.

![Deux switchs reliés entre eux, trois PC sur le premier, un PC sur le second](images/topologie-04.svg){ loading=lazy }
/// caption
Un seul réseau, 192.168.1.0/24, réparti sur deux switchs
///

| Appareil | Modèle | Adresse IP | Masque |
|---|---|---|---|
| `SW1`, `SW2` | `2960` | — | — |
| `PC1` | `PC` | `192.168.1.11` | `255.255.255.0` |
| `PC2` | `PC` | `192.168.1.12` | `255.255.255.0` |
| `PC3` | `PC` | `192.168.1.13` | `255.255.255.0` |
| `PC4` | `PC` | `192.168.1.14` | `255.255.255.0` |

| Câble | De | Vers |
|---|---|---|
| Droit | `PC1` FastEthernet0 | `SW1` FastEthernet0/1 |
| Droit | `PC2` FastEthernet0 | `SW1` FastEthernet0/2 |
| Droit | `PC3` FastEthernet0 | `SW1` FastEthernet0/3 |
| Droit | `PC4` FastEthernet0 | `SW2` FastEthernet0/1 |
| **Croisé** | `SW1` GigabitEthernet0/1 | `SW2` GigabitEthernet0/1 |

!!! info "Les adresses MAC seront différentes"
    Packet Tracer donne des adresses MAC au hasard à chaque nouvel appareil. En montant la maquette à la main, les MAC affichées ne seront pas celles de cette page. Ce qui compte est le **port** en face de chacune.

## 2. Noter les adresses MAC des PC

🖥️ Sur `PC1`, **Desktop > Command Prompt** :

```text
ipconfig /all
```

```text
FastEthernet0 Connection:(default port)

   Connection-specific DNS Suffix..:
   Physical Address................: 0030.A35D.805D
   Link-local IPv6 Address.........: FE80::230:A3FF:FE5D:805D
   IPv6 Address....................: ::
   IPv4 Address....................: 192.168.1.11
   Subnet Mask.....................: 255.255.255.0
```

La ligne **Physical Address** est l'adresse MAC. Lire celle du bloc **FastEthernet0** : plus bas, un bloc **Bluetooth Connection** en montre une autre, à ignorer. Les lignes IPv6 ne servent pas non plus ici ; `::` y signifie « vide ». Faire de même sur les trois autres PC et remplir ce tableau sur une feuille :

| PC | Adresse MAC | Port du switch |
|---|---|---|
| `PC1` | | |
| `PC2` | | |
| `PC3` | | |
| `PC4` | | |

## 3. Vider puis lire la table MAC

🔀 Cliquer sur `SW1`, onglet **CLI**, puis appuyer sur ++enter++. Le switch affiche `Switch>` : c'est l'**invite**, elle ne se tape pas. Taper seulement ce qui la suit, puis ++enter++ à chaque ligne :

```text
Switch>enable
Switch#clear mac address-table dynamic
Switch#show mac address-table
```

```text
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

Switch#
```

La table est vide. `enable` donne accès aux commandes avancées ; tous les modes sont expliqués dans la [partie 5](05-configurer-un-switch.md).

!!! question "Une ligne est déjà là, sur Gig0/1 ?"
    C'est normal. `SW2` envoie de lui-même de petits messages à son voisin, par exemple pour la détection des boucles. `SW1` apprend donc très vite l'adresse MAC de **SW2**, même si aucun PC n'a parlé.

## 4. Faire parler les PC

### 4.1 Avant : la table ARP de PC1

🖥️ Sur `PC1` :

```text
C:\>arp -a
No ARP Entries Found
```

`PC1` ne connaît personne non plus.

### 4.2 Un ping, deux tables remplies

🖥️ Sur `PC1` :

```text
C:\>ping 192.168.1.13
C:\>arp -a
```

```text
  Internet Address      Physical Address      Type
  192.168.1.13          00e0.f760.b745        dynamic
```

🔀 Sur `SW1` :

```text
Switch#show mac address-table
          Mac Address Table
-------------------------------------------

Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    0030.a35d.805d    DYNAMIC     Fa0/1
   1    00e0.f760.b745    DYNAMIC     Fa0/3
```

Comparer avec le tableau de la section 2 : la première adresse est celle de `PC1`, la seconde celle de `PC3`. `PC2` **n'apparaît pas**, car il n'a pas parlé.

Avant le premier ping, `PC1` ne connaît que l'adresse IP de `PC3`. Il demande donc son adresse MAC à tout le monde. C'est le protocole **ARP** :

![ARP : la question est diffusée à tous, la réponse revient à une seule machine](images/schema-arp.svg){ loading=lazy }
/// caption
La question est criée à tous, la réponse ne va qu'à celui qui l'a posée
///

Ne pas confondre les deux tables :

| Table | Où ? | Elle relie |
|---|---|---|
| `arp -a` | Dans le **PC** | Une adresse **IP** à une adresse **MAC** |
| `show mac address-table` | Dans le **switch** | Une adresse **MAC** à un **port** |

### 4.3 Et derrière le second switch ?

🖥️ Sur `PC1`, puis sur `PC2` : `ping 192.168.1.14`

🔀 Sur `SW1` :

```text
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    000d.bdd4.5193    DYNAMIC     Gig0/1
   1    0030.a35d.805d    DYNAMIC     Fa0/1
   1    0060.5c7b.3b5d    DYNAMIC     Fa0/2
   1    00e0.f760.b745    DYNAMIC     Fa0/3
```

🔀 Sur `SW2`, après `enable` :

```text
Vlan    Mac Address       Type        Ports
----    -----------       --------    -----

   1    000d.bdd4.5193    DYNAMIC     Fa0/1
   1    0030.a35d.805d    DYNAMIC     Gig0/1
   1    0060.5c7b.3b5d    DYNAMIC     Gig0/1
   1    00e0.a33b.9d19    DYNAMIC     Gig0/1
```

Pour `SW1`, `PC4` est « quelque part derrière Gig0/1 ». Il ne sait pas qu'il y a un autre switch, et n'a pas besoin de le savoir. Pour `SW2`, **plusieurs adresses MAC sont derrière le même port** Gig0/1 : `PC1`, `PC2` et le switch `SW1` lui-même.

!!! tip "Un réflexe de dépannage"
    Un port avec **une** adresse MAC mène à un poste. Un port avec **plusieurs** adresses MAC mène le plus souvent à un autre switch. Ce peut être aussi une borne Wi-Fi, un téléphone IP avec un PC derrière lui, un serveur de machines virtuelles, ou un hub caché sous un bureau. En suivant les ports de switch en switch, on retrouve physiquement une machine à partir de son adresse MAC.

## 5. Voir l'inondation

1. 🔀 Sur `SW1` et `SW2` : `clear mac address-table dynamic`
2. 🧰 Passer en mode **Simulation**, avec le filtre **ICMP** seulement.
3. 🖥️ Sur `PC1` : `ping 192.168.1.13`
4. 🧰 Avancer pas à pas.

La table ARP de `PC1` contient encore l'adresse MAC de `PC3` : la trame lui est donc adressée directement. Mais `SW1`, lui, a tout oublié. Il envoie la trame vers `PC2`, `PC3` **et** `SW2`. Au retour, il connaît `PC1` : la réponse sort par un seul port. Dès le deuxième ping, il n'y a plus d'inondation.

🧰 Revenir en mode **Realtime**.

## 6. Chercher une machine qui n'existe pas

🖥️ Sur `PC1` :

```text
C:\>arp -d
C:\>ping 192.168.1.99
```

```text
Request timed out.
Request timed out.
Request timed out.
Request timed out.
```

```text
C:\>arp -a
No ARP Entries Found
```

`192.168.1.99` est dans le même réseau, donc `PC1` crie « qui a `192.168.1.99` ? ». Personne ne répond, la table ARP reste vide, et le ping n'est **même pas parti**.

!!! tip "Lire un échec avec `arp -a`"
    Après un ping raté vers un **voisin**, regarder `arp -a` :

    - l'adresse IP **n'y est pas** : problème de couche 1 ou 2 (câble, port, VLAN) ou adresse IP inexistante ;
    - l'adresse IP **y est** : le voisin a répondu à ARP, le câblage est bon. Chercher plutôt un pare-feu ou un problème plus haut.

## 7. D'autres commandes utiles

🔀 Sur `SW1` :

| Commande | Ce qu'elle montre |
|---|---|
| `show interfaces status` | Une ligne par port : branché ou non, VLAN, vitesse, mode duplex |
| `show interfaces fastEthernet 0/1` | Le détail d'un port, avec les compteurs d'erreurs |
| `show mac address-table interfaces gigabitEthernet 0/1` | Les adresses apprises sur un seul port |

Extrait de `show interfaces fastEthernet 0/1` :

```text
FastEthernet0/1 is up, line protocol is up (connected)
  Hardware is Lance, address is 00e0.a33b.9d01 (bia 00e0.a33b.9d01)
  Full-duplex, 100Mb/s
     0 input errors, 0 CRC, 0 frame, 0 overrun, 0 ignored, 0 abort
     0 output errors, 0 collisions, 10 interface resets
```

- **up / up** : le câble est branché et la liaison fonctionne ;
- **Full-duplex** : on émet et on reçoit en même temps ;
- **CRC** et **collisions** qui augmentent : câble abîmé, ou réglage duplex différent aux deux bouts.

!!! success "Vérifier son travail"
    - [ ] Je sais vider et lire la table MAC d'un switch.
    - [ ] Je peux dire, pour chaque ligne, quelle machine se trouve derrière.
    - [ ] Je sais expliquer pourquoi `SW2` voit plusieurs adresses sur Gig0/1.

## 8. Exercices

### Exercice 1 : déménagement

🧰 Débrancher `PC2` de Fa0/2 (gomme) et le rebrancher sur **Fa0/10**. Attendre le voyant vert, puis `PC2` fait un ping vers `PC1`. Que dit la table MAC ? Fallait-il configurer quelque chose ?

??? success "Réponse"
    L'adresse MAC de `PC2` est maintenant sur **Fa0/10**. Rien à configurer : le switch met sa table à jour dès la première trame reçue. Remettre ensuite `PC2` sur Fa0/2.

### Exercice 2 : retrouver un PC

Un utilisateur se plaint, et on ne connaît que son adresse IP : `192.168.1.14`. En partant de `PC1`, trouver sur **quel port de quel switch** il est branché, sans regarder le plan.

??? success "Réponse"
    1. `PC1` : `ping 192.168.1.14` puis `arp -a` donne sa MAC, `000d.bdd4.5193`.
    2. `SW1` : `show mac address-table` la place sur **Gig0/1**. Ce port porte plusieurs adresses ou mène à un switch : on passe au suivant.
    3. `SW2` : la même adresse est sur **Fa0/1**. C'est le port cherché.

### Exercice 3 : deux machines, une adresse

Dans **IP Configuration**, donner à `PC2` la même adresse IP que `PC1` (`192.168.1.11`), puis passer au champ suivant. Que fait Packet Tracer ? Que se passerait-il sur un réseau où personne ne vérifie ?

??? success "Réponse"
    Packet Tracer refuse : il affiche `This address is already used in the network` et **vide** l'adresse et le masque de `PC2`. Remettre `192.168.1.12` et `255.255.255.0`.

    Beaucoup de vrais systèmes font aussi ce contrôle, mais pas tous les appareils (imprimantes, caméras, vieux équipements). Sans contrôle, les deux machines répondent à la même question ARP, et on ne peut pas prévoir laquelle recevra les messages. Résultat : des pannes intermittentes, très difficiles à comprendre. Le switch, lui, ne voit rien d'anormal : il ne lit pas les adresses IP.

## 9. Questions de révision

1. Avec quelle adresse, source ou destination, un switch **apprend-il** ? Avec laquelle **livre-t-il** ?
2. Pourquoi `PC2` n'apparaît-il pas dans la table après le ping de `PC1` vers `PC3` ?
3. Une table MAC est effacée. Le réseau s'arrête-t-il ?
4. Quelle est la différence entre une inondation et une diffusion ?
5. Que se passerait-il si un pirate envoyait des milliers de fausses adresses MAC au switch ?

??? success "Corrigé"
    1. Il apprend avec la **source**, il livre avec la **destination**.
    2. Il n'a envoyé aucune trame. La diffusion ARP lui est bien parvenue, mais **recevoir** ne fait rien apprendre au switch.
    3. Non. Il inonde quelques trames, réapprend, puis tout redevient normal.
    4. La **diffusion** est voulue par l'expéditeur (adresse `FFFF.FFFF.FFFF`). L'**inondation** est décidée par le switch, parce qu'il ne connaît pas le destinataire.
    5. La table se remplirait jusqu'à saturation. Les nouvelles adresses ne pourraient plus être apprises, et le switch inonderait leurs trames, comme un hub. C'est l'attaque **MAC flooding**, que bloque la [sécurité des ports](12-securiser-les-ports.md).

---

## Ressources

- [RFC 826](https://www.rfc-editor.org/rfc/rfc826) — le protocole ARP

Partie précédente : [3. Découvrir Packet Tracer](03-decouvrir-packet-tracer.md) · Partie suivante : [5. Configurer un switch](05-configurer-un-switch.md)

*[ARP]: Address Resolution Protocol : trouve l'adresse MAC qui correspond à une adresse IP
*[CLI]: Command Line Interface : ligne de commande
*[CRC]: Cyclic Redundancy Check : contrôle d'erreur d'une trame
