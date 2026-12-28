---
title: "TP : sortir vers Internet avec le NAT et le PAT sur un routeur Cisco"
description: "Comprendre pourquoi une adresse privée ne sort pas sur Internet, configurer le PAT sur un routeur Cisco, lire la table de traduction et publier un serveur interne."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - routeur
  - nat
  - pat
  - internet
  - cisco-ios
  - packet-tracer
  - travaux-pratiques
difficulty: intermédiaire
os: Cisco Packet Tracer 9.0, routeur 2911
status: publié
---

# TP : sortir vers Internet avec le NAT

!!! abstract "Résumé"
    Les adresses privées ne circulent pas sur Internet. Pour que tous les PC d'une entreprise sortent avec **une seule adresse publique**, le routeur remplace leur adresse par la sienne : c'est la **traduction d'adresses**, ou NAT.

    Ce TP simule un fournisseur d'accès, configure la traduction, lit la table du routeur, puis rend un serveur web interne accessible depuis l'extérieur.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Type | Travaux pratiques |
| Version décrite | Cisco Packet Tracer 9.0, routeurs 2911 |
| Place dans le parcours | Partie 13 sur 15 du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

## 1. Pourquoi traduire ?

`192.168.10.11` existe dans des millions de maisons et d'entreprises. Un serveur d'Internet qui recevrait un message de cette adresse ne saurait pas à qui répondre, et les opérateurs ne transportent pas ces adresses.

| Type | Ce qu'il fait | Usage |
|---|---|---|
| **NAT statique** | Une adresse privée ↔ une adresse publique, pour toujours | Publier un serveur |
| **NAT dynamique** | Une adresse publique prise dans une réserve | Rare |
| **PAT**, ou NAT avec surcharge | **Toutes** les machines derrière **une** adresse publique, distinguées par le numéro de port | Box, entreprises : le cas courant |

![Deux PC sortent avec la même adresse publique, distingués par leur port](images/schema-nat-pat.svg){ loading=lazy }
/// caption
Le PAT distingue les échanges grâce aux numéros de port
///

Chaque PC choisit au hasard un numéro de port de départ. Sur le schéma, les deux ont pris le même : 1025. Derrière une seule adresse publique, les réponses se confondraient. `R1` garde donc 1025 pour l'un, donne 1024 à l'autre, et le note dans sa table.

Cisco utilise quatre mots pour décrire une traduction :

| Terme | En clair | Dans ce TP |
|---|---|---|
| *Inside local* | L'adresse privée de la machine interne | `192.168.10.11` |
| *Inside global* | L'adresse publique qui la représente | `203.0.113.2` |
| *Outside global* | L'adresse du serveur distant | `198.51.100.10` |
| *Outside local* | La même, vue de l'intérieur | `198.51.100.10` |

## 2. La maquette

Télécharger [`13-nat-depart.pkt`](fichiers/13-nat-depart.pkt). Les adresses des interfaces sont déjà configurées.

![Un réseau privé derrière R1, un fournisseur d'accès et un serveur web distant](images/topologie-13.svg){ loading=lazy }
/// caption
Le routeur FAI joue le rôle d'Internet
///

| Appareil | Interface | Adresse | Passerelle |
|---|---|---|---|
| `PC1` | | `192.168.10.11/24` | `192.168.10.254` |
| `PC2` | | `192.168.10.12/24` | `192.168.10.254` |
| `SRVINT` | | `192.168.10.20/24` | `192.168.10.254` |
| `R1` | Gi0/0 (intérieur) | `192.168.10.254/24` | — |
| | Gi0/1 (extérieur) | `203.0.113.2/30` | — |
| `FAI` | Gi0/1 | `203.0.113.1/30` | — |
| | Gi0/0 | `198.51.100.1/24` | — |
| | Gi0/2 | `198.18.0.1/24` | — |
| `SRVWEB` | | `198.51.100.10/24` | `198.51.100.1` |
| `PCEXT` | | `198.18.0.10/24` | `198.18.0.1` |

Les routeurs sont des 2911 et le switch un 2960.

| Câble | De | Vers |
|---|---|---|
| Droit | `PC1`, `PC2`, `SRVINT` | `SW1` Fa0/1, Fa0/2, Fa0/3 |
| Droit | `SW1` Gi0/1 | `R1` Gi0/0 |
| Croisé | `R1` Gi0/1 | `FAI` Gi0/1 |
| Croisé | `FAI` Gi0/0 | `SRVWEB` |
| Croisé | `FAI` Gi0/2 | `PCEXT` |

!!! warning "Ne pas ajouter de route sur `FAI`"
    Comme un vrai opérateur, `FAI` ignore le réseau privé `192.168.10.0`. Lui ajouter une route « réparerait » le TP, mais en trichant : aucun opérateur ne le fera jamais.

## 3. Constater les deux problèmes

### 3.1 Pas de route vers l'extérieur

🖥️ Sur `PC1` : `ping 198.51.100.10`

```text
Reply from 192.168.10.254: Destination host unreachable.
```

`R1` ne connaît pas ce réseau. On ne va pas écrire une route pour chaque réseau d'Internet : une route par défaut suffit.

🌐 Sur `R1` :

```text
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 203.0.113.1
end
ping 198.51.100.10
```

```text
..!!!
Success rate is 60 percent (3/5), round-trip min/avg/max = 0/0/0 ms
```

`R1` sort : il utilise son adresse publique.

### 3.2 Mais les PC ne sortent toujours pas

🖥️ Sur `PC1` : `ping 198.51.100.10`

```text
Request timed out.
Request timed out.
```

Le message a changé. La demande arrive au serveur, qui répond à `192.168.10.11`. `FAI` ne connaît pas cette adresse et jette la réponse. C'est la panne de la **route de retour**, qu'on ne peut pas réparer chez l'opérateur. Il faut donc que `PC1` se présente avec une adresse que l'opérateur connaît.

## 4. Configurer le PAT

Trois informations à donner au routeur : **qui** traduire, **vers quelle adresse**, et où sont **l'intérieur** et **l'extérieur**.

🌐 Sur `R1` :

```text
configure terminal
access-list 1 permit 192.168.10.0 0.0.0.255
ip nat inside source list 1 interface gigabitEthernet 0/1 overload
interface gigabitEthernet 0/0
ip nat inside
exit
interface gigabitEthernet 0/1
ip nat outside
end
```

| Ligne | Rôle |
|---|---|
| `access-list 1 permit …` | Qui a le droit d'être traduit : le réseau `192.168.10.0/24`. Cette liste d'accès ne bloque rien : elle sert seulement à **désigner** des machines. Le `1` est son nom ; ce format court ne regarde que l'adresse source |
| `ip nat inside source … overload` | Traduire vers l'adresse de Gi0/1 ; `overload` = tous derrière la même |
| `ip nat inside` / `outside` | De quel côté se trouve chaque interface |

!!! info "`0.0.0.255` : un masque à l'envers"
    Les listes d'accès utilisent un **masque générique** (*wildcard*) : `0` signifie « ce nombre doit être identique », `255` signifie « peu importe ». Pour l'obtenir, soustraire le masque de `255.255.255.255`. Un `/24` donne `0.0.0.255`, un `/26` donne `0.0.0.63`.

🖥️ Sur `PC1`, puis sur `PC2` : `ping 198.51.100.10`

```text
Reply from 198.51.100.10: bytes=32 time<1ms TTL=126
```

## 5. Lire la table de traduction

🌐 Juste après les pings, car les lignes s'effacent vite :

```text
R1#show ip nat translations
Pro  Inside global     Inside local       Outside local      Outside global
icmp 203.0.113.2:1     192.168.10.12:1    198.51.100.10:1    198.51.100.10:1
icmp 203.0.113.2:2     192.168.10.12:2    198.51.100.10:2    198.51.100.10:2
icmp 203.0.113.2:5     192.168.10.11:5    198.51.100.10:5    198.51.100.10:5
icmp 203.0.113.2:6     192.168.10.11:6    198.51.100.10:6    198.51.100.10:6
```

La colonne **Inside global** est la même partout : `203.0.113.2`. Le nombre après les deux-points distingue chaque échange. Pour une page web, c'est le numéro de port. Un ping n'a pas de port : `R1` utilise à la place un numéro inscrit dans le message ICMP. Quand la réponse revient pour `203.0.113.2:5`, `R1` lit la ligne et la remet à `192.168.10.11`.

🖥️ Depuis `PC1`, ouvrir aussi `http://198.51.100.10` dans **Desktop > Web Browser**, puis relire la table : une ligne **tcp** vers le port 80 apparaît.

!!! question "Le NAT est-il une protection ?"
    Un peu, par effet de bord : une machine extérieure ne peut pas ouvrir une connexion vers `PC1`, faute de ligne dans la table. Mais ce n'est **pas un pare-feu** : il ne filtre rien de ce que les PC vont chercher eux-mêmes. En IPv6, les adresses sont assez nombreuses pour se passer de NAT, et c'est bien un pare-feu qui protège.

## 6. Publier un serveur interne

`SRVINT` héberge un site web. Un visiteur extérieur doit pouvoir l'ouvrir.

🧰 Constater d'abord : depuis `PCEXT`, le navigateur n'arrive pas à afficher `http://203.0.113.2`.

🌐 Sur `R1`, une **redirection de port**. La commande se lit de gauche à droite : le protocole, puis l'adresse et le port **internes**, puis l'adresse et le port **publics** :

```text
configure terminal
ip nat inside source static tcp 192.168.10.20 80 203.0.113.2 80
end
show ip nat translations
```

```text
tcp 203.0.113.2:80     192.168.10.20:80   ---                ---
```

Cette ligne est **permanente** : elle attend les visiteurs. 🖥️ Depuis `PCEXT`, `http://203.0.113.2` affiche maintenant la page de `SRVINT`.

![Le navigateur de PCEXT affiche la page du serveur interne à l'adresse 203.0.113.2](images/13-redirection-web.png){ loading=lazy }
/// caption
Le visiteur ne connaît que l'adresse publique
///

!!! danger "Ouvrir un port, c'est ouvrir une porte"
    Le serveur devient joignable par le monde entier. En entreprise, on le place dans une zone séparée, la **DMZ**, derrière un pare-feu, et on n'ouvre que le port nécessaire.

🌐 Sauvegarder `R1`.

!!! success "Vérifier son lab"
    - [ ] `PC1` et `PC2` joignent `198.51.100.10`.
    - [ ] La table montre une seule adresse *Inside global*.
    - [ ] `PCEXT` ouvre `http://203.0.113.2`.

    Maquette : [`13-nat-corrige.pkt`](fichiers/13-nat-corrige.pkt).

!!! failure "Si ça ne marche pas"
    | Symptôme | Cause probable |
    |---|---|
    | `show ip nat translations` reste vide après un ping | `ip nat inside` / `outside` inversés ou absents, ou liste d'accès fausse |
    | `Destination host unreachable` depuis `192.168.10.254` | Route par défaut absente |
    | `PC1` sort, `PC2` non | Mot `overload` oublié, ou passerelle de `PC2` |
    | `PCEXT` n'ouvre pas la page | Mauvaise adresse interne dans la redirection, ou service HTTP arrêté sur `SRVINT` |

## 7. Exercices

### Exercice 1 : deux réseaux à traduire

Un second réseau interne, `192.168.20.0/24`, arrive sur Gi0/2 de `R1`. Que faut-il ajouter pour qu'il sorte aussi ?

??? success "Réponse"
    ```text
    configure terminal
    access-list 1 permit 192.168.20.0 0.0.0.255
    interface gigabitEthernet 0/2
    ip address 192.168.20.254 255.255.255.0
    ip nat inside
    no shutdown
    end
    ```

    La ligne `overload` ne change pas : elle s'appuie sur la liste 1.

### Exercice 2 : calculer un masque générique

Donner le masque générique de : `255.255.255.0`, `255.255.255.192`, `255.255.0.0`, `255.255.255.252`.

??? success "Réponse"
    `0.0.0.255`, `0.0.0.63`, `0.0.255.255`, `0.0.0.3`.

### Exercice 3 : un port différent

Le visiteur doit ouvrir `http://203.0.113.2:8080`, mais `SRVINT` écoute toujours sur le port 80. Quelle commande écrire ?

??? success "Réponse"
    `ip nat inside source static tcp 192.168.10.20 80 203.0.113.2 8080`. Le port interne vient avec l'adresse interne, le port externe avec l'adresse externe.

### Exercice 4 : à la maison

Chercher l'adresse IP de son propre ordinateur (`ipconfig` ou `ip a`), puis son adresse publique avec un site qui l'affiche. Pourquoi sont-elles différentes ?

??? success "Réponse"
    La première est privée, donnée par la box. La seconde est celle de la box sur Internet. La box fait du PAT, comme `R1`. Chez certains opérateurs, une **seconde** traduction a lieu dans leur propre réseau (CGNAT) : l'adresse publique est alors partagée entre plusieurs clients.

### La partie en une carte

Cette carte rassemble les parties 11, 12 et 13.

![Carte mentale : Spanning Tree, EtherChannel, port-security, DHCP snooping, ACL, NAT](images/carte-aller-plus-loin.svg){ loading=lazy }
/// caption
Carte mentale de la partie
///

## 8. Questions de révision

1. Quelle est la différence entre NAT statique et PAT ?
2. À quoi sert le mot `overload` ?
3. Pourquoi `R1` joignait-il le serveur web avant même la configuration du NAT ?
4. Comment `R1` sait-il à quel PC remettre une réponse ?
5. Dans tout le parcours, « l'adresse IP ne change pas en route ». Le NAT respecte-t-il cette règle ?

??? success "Corrigé"
    1. Le NAT statique associe une adresse privée à une adresse publique. Le PAT place de nombreuses machines derrière une seule adresse, grâce aux ports.
    2. À autoriser plusieurs machines à partager la même adresse publique en même temps.
    3. Il envoyait le ping avec son adresse Gi0/1, `203.0.113.2`, que l'opérateur connaît.
    4. Par le numéro de port, noté dans sa table de traduction.
    5. Non, c'est l'exception : le routeur NAT réécrit l'adresse IP source à l'aller et l'adresse de destination au retour.

---

## Ressources

- [RFC 3022](https://www.rfc-editor.org/rfc/rfc3022) — la traduction d'adresses traditionnelle
- [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) — les adresses privées

Partie précédente : [12. Sécuriser les ports](12-securiser-les-ports.md) · Partie suivante : [14. Pannes à trouver](14-pannes-a-trouver.md)

*[NAT]: Network Address Translation : traduction d'adresses
*[PAT]: Port Address Translation : NAT partagé entre plusieurs machines grâce aux ports
*[FAI]: Fournisseur d'accès à Internet
*[DMZ]: Demilitarized Zone : réseau isolé pour les serveurs exposés
*[CGNAT]: Carrier-Grade NAT : traduction faite par l'opérateur
*[HTTP]: HyperText Transfer Protocol : protocole des pages web
