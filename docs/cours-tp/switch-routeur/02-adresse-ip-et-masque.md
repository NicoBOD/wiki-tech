---
title: "Adresse IP, masque et passerelle : cours et exercices corrigés"
description: "Lire une adresse IPv4 et un masque, trouver l'adresse de réseau et de diffusion, savoir si deux machines sont voisines et choisir une passerelle. Exercices corrigés."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - ipv4
  - masque
  - sous-reseaux
  - cours
difficulty: débutant
os: Tous
status: publié
---

# Comprendre l'adresse IP et le masque

!!! abstract "Résumé"
    Avant de configurer un routeur, il faut savoir répondre à une question : **ces deux machines sont-elles dans le même réseau ?** Si oui, un switch suffit. Si non, il faut un routeur.

    Ce cours explique comment lire une adresse IPv4 et son masque, puis propose une série d'exercices corrigés, du plus simple au plus complet.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant |
| Type | Cours et exercices |
| Place dans le parcours | Partie 2 sur 15 du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

## 1. Une adresse IPv4 a deux morceaux

Une adresse IPv4 s'écrit avec quatre nombres de **0 à 255** séparés par des points : `192.168.10.11`. Chaque nombre est un **octet** (8 bits).

Elle contient deux informations collées l'une à l'autre :

- la **partie réseau** : dans quel réseau se trouve la machine ? (le nom de la rue)
- la **partie machine**, ou partie hôte : quelle machine dans ce réseau ? (le numéro dans la rue)

L'adresse seule ne dit pas où se trouve la coupure. C'est le rôle du **masque**.

![L'adresse 192.168.10.11 avec le masque 255.255.255.0 : les trois premiers octets sont la partie réseau](images/schema-masque.svg){ loading=lazy }
/// caption
Un masque à 255 garde la partie réseau, un masque à 0 laisse la place aux machines
///

Le masque `255.255.255.0` s'écrit aussi **`/24`**, car il contient 24 bits à 1 en partant de la gauche. Les deux écritures disent la même chose.

Un **bit** vaut 0 ou 1. Chaque `255` du masque représente 8 bits à 1. Il suffit donc de les compter :

| Écriture | Masque | Partie réseau | Partie machine |
|---|---|---|---|
| `/8` | `255.0.0.0` | Le premier nombre | Les trois autres |
| `/16` | `255.255.0.0` | Les deux premiers | Les deux derniers |
| `/24` | `255.255.255.0` | Les trois premiers | Le dernier |

« Appliquer le masque » veut dire : garder les nombres placés en face d'un `255`, et remplacer par 0 ceux placés en face d'un `0`.

## 2. Les quatre adresses à trouver dans un réseau

Pour le réseau `192.168.10.0/24` :

| Adresse | Valeur | Rôle |
|---|---|---|
| **Adresse de réseau** | `192.168.10.0` | Le nom du réseau. **Jamais** donnée à une machine |
| **Première machine** | `192.168.10.1` | Utilisable |
| **Dernière machine** | `192.168.10.254` | Utilisable |
| **Adresse de diffusion** | `192.168.10.255` | Parler à tout le monde. **Jamais** donnée à une machine |

Un `/24` offre donc 256 adresses, moins 2 réservées : **254 machines**.

!!! info "Où placer la passerelle ?"
    La passerelle est l'adresse du routeur dans le réseau. N'importe quelle adresse utilisable convient. Deux habitudes existent : la **première** (`.1`) ou la **dernière** (`.254`). Tout ce parcours utilise **`.254`**. L'important est de choisir une règle et de s'y tenir.

## 3. Deux machines sont-elles voisines ?

La règle : **on applique le masque aux deux adresses. Si les parties réseau sont identiques, elles sont voisines.**

| Machine A | Machine B | Masque | Partie réseau de A | Partie réseau de B | Voisines ? |
|---|---|---|---|---|---|
| `192.168.10.11` | `192.168.10.200` | `/24` | `192.168.10` | `192.168.10` | **Oui**, un switch suffit |
| `192.168.10.11` | `192.168.20.11` | `/24` | `192.168.10` | `192.168.20` | **Non**, il faut un routeur |
| `172.16.5.1` | `172.16.9.1` | `/16` | `172.16` | `172.16` | **Oui** |
| `172.16.5.1` | `172.16.9.1` | `/24` | `172.16.5` | `172.16.9` | **Non** |

Les deux dernières lignes montrent les mêmes adresses avec deux masques différents : **c'est le masque qui décide**, pas la ressemblance entre les adresses.

![Même partie réseau : la trame va directement au voisin. Sinon : elle va à la passerelle.](images/schema-voisin-ou-passerelle.svg){ loading=lazy }
/// caption
La question que se pose un PC avant chaque envoi
///

!!! success "C'est exactement ce que fait un PC"
    Avant chaque envoi, le PC applique **son** masque à l'adresse de destination :

    - même réseau : il cherche directement la MAC du destinataire (ARP) ;
    - autre réseau : il cherche la MAC de sa **passerelle** et lui confie le message.

    Un masque faux sur un PC provoque donc des pannes étranges : il croit certaines machines voisines alors qu'elles ne le sont pas, ou l'inverse.

## 4. Un peu de binaire, pour les masques qui ne tombent pas juste

Un octet est une suite de 8 bits. Chaque position a une valeur :

| Bit | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
|---|---|---|---|---|---|---|---|---|
| Valeur | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

On additionne les valeurs des bits à 1. `11000000` vaut 128 + 64 = **192**. `11111111` vaut **255**.

Dans un masque, les 1 sont **toujours à gauche** et les 0 à droite. Il n'y a donc que quelques valeurs possibles :

| Notation | Dernier octet du masque | Binaire | Taille du bloc | Machines utilisables |
|---|---|---|---|---|
| `/24` | `0` | `00000000` | 256 | 254 |
| `/25` | `128` | `10000000` | 128 | 126 |
| `/26` | `192` | `11000000` | 64 | 62 |
| `/27` | `224` | `11100000` | 32 | 30 |
| `/28` | `240` | `11110000` | 16 | 14 |
| `/29` | `248` | `11111000` | 8 | 6 |
| `/30` | `252` | `11111100` | 4 | 2 |

Chaque bit ajouté au masque coupe le réseau en deux. Dans l'autre sens, un `/23` (`255.255.254.0`) réunit **deux** `/24` voisins : 512 adresses, 510 machines. Exemple : `10.10.20.0/23` va de `10.10.20.0` à `10.10.21.255`.

### 4.1 La méthode du « nombre magique »

Elle évite presque tout le binaire. Exemple avec `192.168.1.77/26` :

1. Trouver l'octet intéressant du masque : `255.255.255.192`, c'est **192**.
2. Calculer **256 − 192 = 64**. C'est le nombre magique, la taille des blocs.
3. Écrire les multiples de 64 : **0, 64, 128, 192**. Ce sont les débuts de réseaux.
4. Placer 77 : il est entre 64 et 128. Le réseau est donc **`192.168.1.64/26`**.
5. La diffusion est juste avant le bloc suivant : 128 − 1 = **`192.168.1.127`**.
6. Les machines vont de **`.65`** à **`.126`**, soit 62 adresses.

Le même calcul, vu en entier, sur le réseau `192.168.10.0/24` coupé en blocs de 64 :

![Un réseau /24 coupé en quatre réseaux /26 : .0, .64, .128 et .192](images/schema-decoupage-26.svg){ loading=lazy }
/// caption
Un /24 contient quatre /26 : chacun a son adresse de réseau et sa diffusion
///

!!! tip "Pourquoi un /30 entre deux routeurs ?"
    Une liaison entre deux routeurs n'a besoin que de **deux** adresses. Un `/30` en offre exactement deux : aucune adresse n'est gaspillée, et personne d'autre ne peut s'ajouter sur ce lien. C'est ce qu'utilise la [partie 7](07-routes-statiques.md).

## 5. Les adresses à reconnaître au premier coup d'œil

| Plage | Rôle |
|---|---|
| `10.0.0.0/8` (de `10.0.0.0` à `10.255.255.255`) | Adresses **privées** |
| `172.16.0.0/12` (de `172.16.0.0` à `172.31.255.255`) | Adresses **privées** |
| `192.168.0.0/16` (de `192.168.0.0` à `192.168.255.255`) | Adresses **privées** |
| `127.0.0.0/8` | **Bouclage** : la machine se parle à elle-même (`127.0.0.1`) |
| `169.254.0.0/16` | **APIPA** : adresse que le PC s'invente quand aucun serveur DHCP ne répond |
| `255.255.255.255` | Diffusion sur le réseau local |
| `192.0.2.0/24`, `198.51.100.0/24`, `203.0.113.0/24` | Réservées à la **documentation** ; les deux dernières servent dans la partie sur le NAT |
| `198.18.0.0/15` | Réservée aux **tests** de matériel réseau ; sert aussi dans la partie sur le NAT |

Une adresse **privée** est libre d'usage dans n'importe quelle entreprise ou maison, mais elle ne circule **pas** sur Internet. Pour sortir, il faut la traduire : c'est le [NAT](13-sortir-vers-internet-nat.md).

!!! info "Et les classes A, B et C ?"
    À l'origine, le masque se déduisait du premier nombre : classe A (1 à 126) en `/8`, classe B (128 à 191) en `/16`, classe C (192 à 223) en `/24`. Ce système gaspillait énormément d'adresses. Il est remplacé depuis 1993 par la notation `/nn`, appelée **CIDR**. On rencontre encore ces mots, mais **on se fie toujours au masque écrit**, jamais à la classe.

### La partie en une carte

Refermer la page et redire à voix haute chaque branche, puis vérifier ici.

![Carte mentale : adresse, masque, quatre adresses à trouver, voisins, adresses privées](images/carte-adresse-ip.svg){ loading=lazy }
/// caption
Carte mentale de la partie
///

## 6. Exercices

Prendre une feuille, cacher les réponses et vérifier ensuite.

### Exercice 1 : adresse valide ou non ?

Peut-on donner ces adresses à un PC ? Le masque est `/24`.

1. `192.168.1.0`
2. `192.168.1.255`
3. `192.168.1.254`
4. `172.16.20.312`
5. `127.0.0.5`
6. `10.0.0.1`

??? success "Réponse"
    1. **Non** : c'est l'adresse du réseau.
    2. **Non** : c'est l'adresse de diffusion.
    3. **Oui** : c'est la dernière adresse utilisable, souvent celle de la passerelle.
    4. **Non** : un octet ne dépasse jamais 255.
    5. **Non** : la plage `127.x.x.x` est réservée au bouclage.
    6. **Oui**.

### Exercice 2 : voisins ou pas ?

1. `192.168.5.10/24` et `192.168.5.250/24`
2. `192.168.5.10/24` et `192.168.6.10/24`
3. `10.1.2.3/8` et `10.200.0.1/8`
4. `192.168.1.60/26` et `192.168.1.70/26`
5. `192.168.1.100/25` et `192.168.1.130/25`

??? success "Réponse"
    1. **Oui** : même partie réseau `192.168.5`.
    2. **Non** : `192.168.5` et `192.168.6`.
    3. **Oui** : avec un `/8`, seul le premier octet compte.
    4. **Non** : blocs de 64. 60 est dans le bloc 0 à 63, 70 dans le bloc 64 à 127.
    5. **Non** : blocs de 128. 100 est dans le bloc 0 à 127, 130 dans le bloc 128 à 255.

### Exercice 3 : trouver les quatre adresses

Pour chaque machine, donner l'adresse de réseau, la première et la dernière adresse utilisables, et la diffusion.

1. `192.168.30.45/24`
2. `172.16.8.200/16`
3. `192.168.1.200/27`
4. `10.0.12.2/30`
5. `192.168.100.140/26`

??? success "Réponse"
    | Machine | Réseau | Première | Dernière | Diffusion |
    |---|---|---|---|---|
    | `192.168.30.45/24` | `192.168.30.0` | `192.168.30.1` | `192.168.30.254` | `192.168.30.255` |
    | `172.16.8.200/16` | `172.16.0.0` | `172.16.0.1` | `172.16.255.254` | `172.16.255.255` |
    | `192.168.1.200/27` | `192.168.1.192` | `192.168.1.193` | `192.168.1.222` | `192.168.1.223` |
    | `10.0.12.2/30` | `10.0.12.0` | `10.0.12.1` | `10.0.12.2` | `10.0.12.3` |
    | `192.168.100.140/26` | `192.168.100.128` | `192.168.100.129` | `192.168.100.190` | `192.168.100.191` |

### Exercice 4 : choisir le bon masque

Quel est le **plus petit** réseau (donc le plus grand `/nn`) qui convient ? Ne pas oublier de compter l'adresse du routeur.

1. 100 PC
2. 50 PC
3. 25 PC
4. 14 PC
5. La liaison entre deux routeurs

??? success "Réponse"
    1. 100 + 1 routeur = 101 → **`/25`** (126 adresses).
    2. 51 → **`/26`** (62 adresses).
    3. 26 → **`/27`** (30 adresses).
    4. 15 → **`/27`** aussi : un `/28` n'offre que 14 adresses, il en manque une pour le routeur. C'est le piège classique.
    5. 2 → **`/30`**. Entre deux routeurs, un `/31` est aussi permis par une règle spéciale (RFC 3021), mais le `/30` reste le choix classique.

### Exercice 5 : chercher l'erreur

Une petite entreprise utilise le réseau `172.16.20.0/24`, avec la passerelle `172.16.20.254`. Trouver l'erreur sur chaque ligne, ou écrire « correct ».

| Machine | Adresse | Masque | Passerelle |
|---|---|---|---|
| Serveur web | `172.16.20.0` | `255.255.255.0` | `172.16.20.254` |
| PC comptabilité | `172.16.20.31` | `255.255.255.0` | `172.16.20.1` |
| Imprimante | `172.16.20.40` | `255.255.255.0` | `172.16.20.254` |
| PC direction | `172.16.20.40` | `255.255.255.0` | `172.16.20.254` |
| PC atelier | `172.16.21.15` | `255.255.255.0` | `172.16.20.254` |
| PC accueil | `172.16.20.60` | `255.255.255.0` | `172.16.20.254` |

??? success "Réponse"
    - **Serveur web** : `172.16.20.0` est l'adresse du réseau, inutilisable.
    - **PC comptabilité** : mauvaise passerelle. Il joindra ses voisins, mais jamais l'extérieur.
    - **Imprimante et PC direction** : la **même adresse** pour deux machines, c'est un conflit. L'une des deux doit changer.
    - **PC atelier** : il est dans le réseau `172.16.21.0`, sa passerelle est dans un autre réseau que lui. Il ne joindra personne.
    - **PC accueil** : correct.

### Exercice 6 : découper un réseau

L'entreprise reçoit `192.168.50.0/24`. Elle veut **quatre réseaux de même taille** : bureaux, ateliers, serveurs, visiteurs. Donner pour chacun l'adresse de réseau, la plage utilisable et la passerelle (dernière adresse utilisable).

??? success "Réponse"
    256 adresses à partager en quatre parts égales : des blocs de 64, donc des **`/26`** (masque `255.255.255.192`).

    | Réseau | Adresse | Plage utilisable | Passerelle |
    |---|---|---|---|
    | Bureaux | `192.168.50.0/26` | `.1` à `.62` | `192.168.50.62` |
    | Ateliers | `192.168.50.64/26` | `.65` à `.126` | `192.168.50.126` |
    | Serveurs | `192.168.50.128/26` | `.129` à `.190` | `192.168.50.190` |
    | Visiteurs | `192.168.50.192/26` | `.193` à `.254` | `192.168.50.254` |

### Exercice 7 : découper au plus juste

Avec `192.168.60.0/24`, créer quatre réseaux de tailles différentes : 100 machines, 50 machines, 20 machines, et une liaison entre deux routeurs. Commencer par **le plus grand**.

Pour chaque besoin : choisir dans le tableau de la section 4 le plus petit bloc qui suffit, le placer **juste après** le bloc précédent, puis recommencer.

??? success "Réponse"
    | Besoin | Réseau | Plage utilisable | Diffusion |
    |---|---|---|---|
    | 100 machines | `192.168.60.0/25` | `.1` à `.126` | `.127` |
    | 50 machines | `192.168.60.128/26` | `.129` à `.190` | `.191` |
    | 20 machines | `192.168.60.192/27` | `.193` à `.222` | `.223` |
    | Liaison | `192.168.60.224/30` | `.225` et `.226` | `.227` |

    Cette technique, qui donne à chaque réseau un masque adapté, s'appelle le **VLSM**. En commençant par le plus grand, les blocs s'emboîtent sans trou.

## 7. Questions de révision

1. À quoi sert le masque ?
2. Pourquoi un `/24` permet-il 254 machines et pas 256 ?
3. Un PC a l'adresse `169.254.17.3`. Qu'est-ce que cela indique ?
4. Que se passe-t-il si la passerelle d'un PC n'est pas dans le même réseau que lui ?
5. `192.168.1.10/24` et `192.168.1.200/25` peuvent-ils se parler sans problème ?

??? success "Corrigé"
    1. À séparer la partie réseau de la partie machine, donc à savoir qui est voisin de qui.
    2. Deux adresses sont réservées : la première désigne le réseau, la dernière est l'adresse de diffusion.
    3. Le PC attendait une adresse d'un serveur DHCP et **n'a rien reçu**. Il faut chercher du côté du câble, du VLAN ou du serveur DHCP.
    4. En principe, il ne peut pas la joindre, donc il ne sort pas de son réseau. Certains systèmes, et Packet Tracer dans certains cas, tolèrent l'erreur et cherchent quand même la passerelle avec ARP. Ne jamais compter dessus : la passerelle doit être dans le réseau du PC.
    5. Non. Le premier croit le second voisin. Le second, avec son `/25`, se croit dans `192.168.1.128/25` et considère `.10` comme étranger : il répondra par sa passerelle, ou pas du tout. Des masques différents dans un même réseau sont une erreur.

---

## Ressources

- [RFC 1918](https://www.rfc-editor.org/rfc/rfc1918) — les plages d'adresses privées
- [RFC 4632](https://www.rfc-editor.org/rfc/rfc4632) — la notation CIDR, qui a remplacé les classes
- [RFC 5737](https://www.rfc-editor.org/rfc/rfc5737) — les plages réservées à la documentation

Partie précédente : [1. Comprendre les rôles](01-comprendre-les-roles.md) · Partie suivante : [3. Découvrir Packet Tracer](03-decouvrir-packet-tracer.md)

*[CIDR]: Classless Inter-Domain Routing : écriture d'un masque sous la forme /nn
*[VLSM]: Variable Length Subnet Mask : masques de longueurs différentes dans un même plan d'adressage
*[DHCP]: Dynamic Host Configuration Protocol : distribution automatique d'adresses IP
*[APIPA]: Automatic Private IP Addressing : adresse 169.254.x.x choisie par le PC
*[ARP]: Address Resolution Protocol : trouve l'adresse MAC qui correspond à une adresse IP
*[NAT]: Network Address Translation : traduction d'adresses
