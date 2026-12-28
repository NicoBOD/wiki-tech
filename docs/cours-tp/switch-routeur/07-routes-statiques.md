---
title: "TP : routes statiques, route par défaut et route de secours (Cisco)"
description: "Relier trois sites avec trois routeurs Cisco : écrire des routes statiques, comprendre la route de retour, utiliser une route par défaut et préparer un lien de secours."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - routeur
  - routes-statiques
  - table-de-routage
  - cisco-ios
  - packet-tracer
  - travaux-pratiques
difficulty: intermédiaire
os: Cisco Packet Tracer 9.0, routeur 2911
status: publié
---

# TP : écrire des routes statiques

!!! abstract "Résumé"
    Un routeur connaît tout seul les réseaux **branchés sur lui**. Il ignore tous les autres. Dès qu'il y a deux routeurs, il faut donc leur indiquer le chemin.

    Ce TP relie trois sites : un siège, une agence et un entrepôt. On y rencontre la panne la plus instructive du routage, la **route de retour oubliée**, puis on ajoute une route par défaut et un lien de secours.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Type | Travaux pratiques |
| Version décrite | Cisco Packet Tracer 9.0, routeurs 2911, switchs 2960 |
| Place dans le parcours | Partie 7 sur 15 du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

## 1. La maquette

![Trois routeurs en triangle, un réseau local derrière chacun](images/topologie-07.svg){ loading=lazy }
/// caption
Trois sites reliés par des liaisons entre routeurs ; le lien en pointillés servira à la fin
///

Deux fichiers au choix :

- [`07-routes-interfaces-pretes.pkt`](fichiers/07-routes-interfaces-pretes.pkt) : câblage et adresses faits, il ne reste que les routes. **Conseillé pour commencer** ;
- [`07-routes-depart.pkt`](fichiers/07-routes-depart.pkt) : routeurs vierges, pour s'entraîner aussi sur les interfaces.

| Routeur | Interface | Adresse | Masque | Relié à |
|---|---|---|---|---|
| `R1` (siège) | Gi0/0 | `192.168.10.254` | `255.255.255.0` | `SW1` Gi0/1 |
| | Gi0/1 | `10.0.12.1` | `255.255.255.252` | `R2` Gi0/1 (croisé) |
| | Gi0/2 | `10.0.13.1` (section 7) | `255.255.255.252` | `R3` Gi0/2 (croisé) |
| `R2` (agence) | Gi0/0 | `192.168.20.254` | `255.255.255.0` | `SW2` Gi0/1 |
| | Gi0/1 | `10.0.12.2` | `255.255.255.252` | `R1` Gi0/1 |
| | Gi0/2 | `10.0.23.1` | `255.255.255.252` | `R3` Gi0/1 (croisé) |
| `R3` (entrepôt) | Gi0/0 | `192.168.30.254` | `255.255.255.0` | `SW3` Gi0/1 |
| | Gi0/1 | `10.0.23.2` | `255.255.255.252` | `R2` Gi0/2 |
| | Gi0/2 | `10.0.13.2` (section 7) | `255.255.255.252` | `R1` Gi0/2 |

| PC | Adresse | Masque | Passerelle | Branché sur |
|---|---|---|---|---|
| `PC1` | `192.168.10.11` | `255.255.255.0` | `192.168.10.254` | `SW1` Fa0/1 |
| `PC2` | `192.168.20.11` | `255.255.255.0` | `192.168.20.254` | `SW2` Fa0/1 |
| `PC3` | `192.168.30.11` | `255.255.255.0` | `192.168.30.254` | `SW3` Fa0/1 |

??? note "Avec les routeurs vierges : la configuration des interfaces"
    🌐 Exemple pour `R2`. Répondre d'abord `no` à la question du démarrage.

    ```text
    enable
    configure terminal
    hostname R2
    no ip domain-lookup
    interface gigabitEthernet 0/0
    ip address 192.168.20.254 255.255.255.0
    no shutdown
    exit
    interface gigabitEthernet 0/1
    ip address 10.0.12.2 255.255.255.252
    no shutdown
    exit
    interface gigabitEthernet 0/2
    ip address 10.0.23.1 255.255.255.252
    no shutdown
    end
    ```

    `R1` et `R3` suivent le même modèle, avec les adresses du tableau. Laisser le lien `10.0.13.0/30` de côté.

## 2. Comprendre une route

Une route statique répond à deux questions : **pour aller où ? par qui passer ?**

```text
ip route 192.168.20.0 255.255.255.0 10.0.12.2
         └─ réseau à atteindre ──┘  └ prochain routeur
```

Le **prochain saut** (*next hop*) est l'adresse du routeur **voisin**, sur le câble commun. Ce n'est jamais sa propre adresse, ni celle d'un routeur plus lointain.

Comparaison : un panneau routier n'indique pas tout le trajet jusqu'à Lyon. Il dit seulement « Lyon : prendre à droite ». Le carrefour suivant aura son propre panneau.

## 3. Constater ce que `R1` ne sait pas

🖥️ Sur `PC1` :

```text
C:\>ping 10.0.12.1
Reply from 10.0.12.1: bytes=32 time<1ms TTL=255

C:\>ping 10.0.12.2
Request timed out.

C:\>ping 192.168.20.11
Reply from 192.168.10.254: Destination host unreachable.
```

Trois résultats, trois situations :

| Destination | Résultat | Explication |
|---|---|---|
| `10.0.12.1` | Réponse | C'est `R1` lui-même |
| `10.0.12.2` | `Request timed out` | La demande arrive à `R2`, mais `R2` **ne sait pas revenir** vers `192.168.10.0` |
| `192.168.20.11` | `Destination host unreachable` | `R1` **ne connaît pas** ce réseau et le dit |

!!! success "Lire les deux messages d'échec : le meilleur réflexe du parcours"
    - **`Destination host unreachable`** : l'équipement dont l'adresse est écrite devant ne peut pas transmettre le message. Si c'est un routeur, il lui manque une **route** ; plus rarement, une règle de filtrage bloque le passage ([partie 12](12-securiser-les-ports.md)). C'est **lui** qu'il faut examiner. Sur un vrai PC Windows, l'adresse affichée peut être celle du PC lui-même : il n'a pas trouvé son voisin ou sa passerelle avec ARP.
    - **`Request timed out`** : silence. Le message s'est perdu à l'aller **ou au retour**. Penser d'abord à la **route de retour**.

## 4. Relier le siège et l'agence

### 4.1 L'aller

🌐 Sur `R1` :

```text
enable
configure terminal
ip route 192.168.20.0 255.255.255.0 10.0.12.2
end
show ip route static
```

```text
S    192.168.20.0/24 [1/0] via 10.0.12.2
```

Les crochets `[1/0]` contiennent la **distance administrative** (1), qui est la confiance accordée à la route, puis la **métrique** (0), qui est son coût. La plus petite distance gagne.

🖥️ Sur `PC1` : `ping 192.168.20.11`

```text
Request timed out.
Request timed out.
```

Le message a changé ! `R1` sait maintenant où aller. Mais…

### 4.2 Le retour

`PC2` reçoit la demande et répond à `192.168.10.11`. Il confie sa réponse à `R2`, qui ne connaît pas `192.168.10.0` : il la jette.

![L'aller arrive jusqu'à PC2, le retour est jeté par R2, qui ne connaît pas le réseau du siège](images/schema-aller-retour.svg){ loading=lazy }
/// caption
L'aller réussit, le retour se perd : le ping échoue quand même
///

🌐 Sur `R2` :

```text
enable
configure terminal
ip route 192.168.10.0 255.255.255.0 10.0.12.1
end
```

🖥️ Sur `PC1` :

```text
C:\>ping 192.168.20.11

Reply from 192.168.20.11: bytes=32 time<1ms TTL=126

C:\>tracert 192.168.20.11

  1   0 ms      0 ms      0 ms      192.168.10.254
  2   0 ms      0 ms      0 ms      10.0.12.2
  3   0 ms      0 ms      0 ms      192.168.20.11
```

`TTL=126` : deux routeurs traversés.

!!! danger "Une route va toujours par deux"
    **Chaque aller demande un retour.** Avant de déclarer un routage terminé, vérifier que **chaque** routeur du chemin connaît **les deux** réseaux d'extrémité.

## 5. Ajouter l'entrepôt avec une route par défaut

`R3` n'a qu'une seule sortie, vers `R2`. Lui écrire une route par réseau est inutile : tout ce qu'il ne connaît pas part au même endroit. C'est le rôle de la **route par défaut**.

🌐 Sur `R3` :

```text
enable
configure terminal
ip route 0.0.0.0 0.0.0.0 10.0.23.1
end
show ip route
```

```text
Gateway of last resort is 10.0.23.1 to network 0.0.0.0
...
S*   0.0.0.0/0 [1/0] via 10.0.23.1
```

`0.0.0.0 0.0.0.0` signifie « n'importe quelle adresse ». L'étoile marque la route par défaut. C'est l'équivalent, pour un routeur, de la passerelle d'un PC.

🌐 `R2` doit connaître le réseau de l'entrepôt :

```text
configure terminal
ip route 192.168.30.0 255.255.255.0 10.0.23.2
end
```

🖥️ `PC2` joint maintenant `PC3`. Et `PC1` ?

```text
C:\>ping 192.168.30.11
Reply from 192.168.10.254: Destination host unreachable.
```

!!! question "Quel routeur faut-il corriger ? Avec quelle commande ?"
    Le message le dit. Essayer avant d'ouvrir la réponse.

??? success "Réponse"
    `192.168.10.254` est `R1`. Il connaît l'agence, mais pas l'entrepôt :

    ```text
    configure terminal
    ip route 192.168.30.0 255.255.255.0 10.0.12.2
    end
    ```

    Le prochain saut est `R2`, le voisin, et **non** `R3`, qui est plus loin.

🖥️ Résultat attendu sur `PC1` :

```text
C:\>ping 192.168.30.11
Reply from 192.168.30.11: bytes=32 time<1ms TTL=125

C:\>tracert 192.168.30.11
  1   0 ms      0 ms      0 ms      192.168.10.254
  2   0 ms      0 ms      0 ms      10.0.12.2
  3   0 ms      16 ms     0 ms      10.0.23.2
  4   0 ms      0 ms      0 ms      192.168.30.11
```

🌐 Sauvegarder les trois routeurs : `copy running-config startup-config`.

!!! success "Vérifier son lab"
    - [ ] Les trois PC se joignent tous.
    - [ ] `PC1` vers `PC3` : `TTL=125`, trois routeurs dans `tracert`.
    - [ ] `R3` affiche une ligne `S*`.

    Maquette terminée : [`07-routes-corrige.pkt`](fichiers/07-routes-corrige.pkt).

!!! failure "Si ça ne marche pas"
    | Symptôme | Où chercher |
    |---|---|
    | `Destination host unreachable` depuis `X` | Il manque une route sur le routeur `X` |
    | `Request timed out` | Route de retour absente, ou passerelle du PC distant |
    | La route tapée n'apparaît pas dans `show ip route` | Le prochain saut n'est pas joignable : interface éteinte ou adresse fausse |
    | `%Inconsistent address and mask` | L'adresse n'est pas celle d'un **réseau** (écrire `192.168.20.0`, pas `192.168.20.11`) |
    | Le `tracert` tourne entre deux adresses | Boucle : deux routeurs se renvoient le paquet. Un prochain saut est faux |

    Pour effacer une route fausse, retaper la ligne avec `no` devant.

## 6. Comment un routeur choisit

Quand plusieurs routes conviennent, le routeur applique ces règles **dans l'ordre** :

1. **La plus précise gagne** : le plus grand `/nn`. Une route `/24` passe avant une route `/16`, qui passe avant la route par défaut `/0` ;
2. à précision égale, **la plus petite distance administrative** ;
3. à distance égale, **la plus petite métrique**.

**Exemple.** Un paquet part vers `192.168.30.11`. Le routeur connaît quatre routes :

| Route | Convient ? | Pourquoi |
|---|:---:|---|
| `0.0.0.0/0` par A | ✅ | Convient à tout |
| `192.168.0.0/16` par B | ✅ | L'adresse commence par `192.168` |
| `192.168.30.0/24` par C | ✅ | L'adresse commence par `192.168.30` |
| `192.168.20.0/24` par D | ❌ | Autre réseau |

Trois routes conviennent. La plus précise est `/24` : le paquet part par **C**. La distance n'est même pas regardée ; elle départage seulement deux routes vers le **même** réseau, avec le **même** masque.

| Origine de la route | Distance |
|---|---|
| Réseau branché directement | 0 |
| Route statique | 1 |
| OSPF | 110 |
| RIP | 120 |

### Statique ou dynamique ?

| | Routes statiques | Routage dynamique (OSPF, RIP…) |
|---|---|---|
| Qui écrit les routes ? | L'administrateur | Les routeurs, en discutant entre eux |
| Panne d'un lien | Rien ne change tout seul, sauf route de secours | Un autre chemin est recalculé |
| Taille adaptée | Quelques routeurs | Des dizaines de routeurs |
| Charge et complexité | Très faibles | Plus élevées |
| Usage courant | Petits sites, route vers Internet | Réseaux d'entreprise |

## 7. Préparer une route de secours

Le lien direct `R1` – `R3` existe, mais n'est pas utilisé. Il servira **seulement si** le chemin par `R2` tombe.

### 7.1 Allumer le lien

🌐 Sur `R1` :

```text
configure terminal
interface gigabitEthernet 0/2
description Secours vers R3
ip address 10.0.13.1 255.255.255.252
no shutdown
end
```

🌐 Sur `R3` : la même chose, avec `10.0.13.2` sur Gi0/2.

### 7.2 Écrire les routes de secours

🌐 `R1`, puis `R3`. Le **`5`** à la fin est la distance administrative :

=== "R1"

    ```text
    configure terminal
    ip route 192.168.30.0 255.255.255.0 10.0.13.2 5
    end
    ```

=== "R3"

    ```text
    configure terminal
    ip route 192.168.10.0 255.255.255.0 10.0.13.1 5
    end
    ```

🌐 Sur `R1` :

```text
R1#show ip route static
S    192.168.20.0/24 [1/0] via 10.0.12.2
S    192.168.30.0/24 [1/0] via 10.0.12.2

R1#show running-config | include ip route
ip route 192.168.20.0 255.255.255.0 10.0.12.2
ip route 192.168.30.0 255.255.255.0 10.0.12.2
ip route 192.168.30.0 255.255.255.0 10.0.13.2 5
```

La route de secours est bien **enregistrée**, mais **absente de la table** : la distance 1 bat la distance 5. On parle de **route statique flottante** (*floating static route*).

!!! info "Et sur `R3` ?"
    Sur `R3`, la route vers `192.168.10.0/24` apparaît **tout de suite**. Elle est plus précise que la route par défaut `/0`, et la précision passe avant la distance. Les réponses de `PC3` à `PC1` prennent donc déjà le lien direct. L'aller et le retour suivent deux chemins différents : c'est permis, et fréquent sur Internet.

### 7.3 Provoquer la panne

🌐 Sur `R1`, couper le lien vers `R2` :

```text
configure terminal
interface gigabitEthernet 0/1
shutdown
end
show ip route static
```

```text
S    192.168.30.0/24 [5/0] via 10.0.13.2
```

La route de secours a pris la place, seule. 🖥️ `PC1` joint toujours `PC3`. La preuve est dans `tracert 192.168.30.11` : le deuxième saut est maintenant `10.0.13.2`, et il y a un routeur de moins. Le `TTL=126` du ping, lui, était déjà là avant la panne : il compte les routeurs traversés par la **réponse**, et `R3` répondait déjà par le lien direct.

🌐 Rallumer le lien : `interface gigabitEthernet 0/1`, puis `no shutdown`. La route `[1/0]` revient d'elle-même.

!!! warning "La limite de cette méthode"
    La bascule a lieu parce que l'interface **de `R1`** tombe. Si c'est le lien `R2` – `R3` qui casse, `R1` ne voit rien : son propre lien va bien. Il continue d'envoyer vers `R2`, et `PC1` reçoit `Reply from 10.0.12.2: Destination host unreachable`. Pour détecter une panne lointaine, il faut du routage dynamique, ou un test permanent du chemin (*IP SLA*).

Maquette avec le secours : [`07-routes-secours-corrige.pkt`](fichiers/07-routes-secours-corrige.pkt).

## 8. Exercices

### Exercice 1 : écrire les routes sur papier

Un quatrième site, `192.168.40.0/24`, est branché sur un routeur `R4`, relié à `R3` par `10.0.34.0/30` (`R3` = `.1`, `R4` = `.2`). Écrire toutes les routes à ajouter pour que `PC1` joigne ce site par `R2`, puis `R3`.

??? success "Réponse"
    | Routeur | Route |
    |---|---|
    | `R1` | `ip route 192.168.40.0 255.255.255.0 10.0.12.2` |
    | `R2` | `ip route 192.168.40.0 255.255.255.0 10.0.23.2` |
    | `R3` | `ip route 192.168.40.0 255.255.255.0 10.0.34.2` |
    | `R4` | `ip route 0.0.0.0 0.0.0.0 10.0.34.1` (une seule sortie : route par défaut) |

    Le retour de `R3` vers `192.168.10.0` existe déjà.

### Exercice 2 : le monter

Réaliser l'exercice 1 dans Packet Tracer. Les trois interfaces de `R3` sont prises si le lien de secours est actif : que faire ?

??? success "Réponse"
    Le plus simple est de repartir de `07-routes-corrige.pkt` : Gi0/2 de `R3` y est libre, après avoir retiré le câble du lien de secours. Sur un vrai routeur, on ajouterait une carte d'extension. Ajouter un routeur `2911` (`R4`), un switch et un PC (`PC4`). `R3` Gi0/2 : `10.0.34.1/30`. `R4` Gi0/1 : `10.0.34.2/30`, relié à `R3` par un câble croisé. `R4` Gi0/0 : `192.168.40.254/24`, relié au switch par un câble droit. `PC4` : `192.168.40.11/24`, passerelle `192.168.40.254`. Taper ensuite les routes de l'exercice 1. Contrôle : `tracert 192.168.40.11` depuis `PC1` montre quatre routeurs.

### Exercice 3 : résumer

`R1` a deux routes, vers `192.168.20.0/24` et `192.168.30.0/24`, par le même voisin. Peut-on n'en écrire qu'une ? Quel est le risque ?

??? success "Réponse"
    Oui : `ip route 192.168.0.0 255.255.0.0 10.0.12.2`, ou une route par défaut. La table est plus courte. Le risque : `R1` envoie aussi à `R2` les paquets pour des réseaux qui n'existent pas. Si `R2` a lui-même une route par défaut vers `R1`, ces paquets tournent en boucle jusqu'à la fin du TTL.

### Exercice 4 : provoquer une boucle

Sur la maquette corrigée, ajouter sur `R2` : `ip route 0.0.0.0 0.0.0.0 10.0.23.2`. Depuis `PC2`, faire `tracert 192.168.99.1`. Expliquer.

??? success "Réponse"
    `R3` renvoie vers `R2` (sa route par défaut), et `R2` renvoie vers `R3`. Les deux adresses alternent jusqu'à 30 sauts. Le TTL finit par arrêter chaque paquet. Interrompre avec ++ctrl+c++, puis enlever la route : `no ip route 0.0.0.0 0.0.0.0 10.0.23.2`.

### La partie en une carte

Refermer la page et redire à voix haute chaque branche, puis vérifier ici.

![Carte mentale du routeur : rôle, interfaces, table de routage, choix d'une route](images/carte-routeur.svg){ loading=lazy }
/// caption
Carte mentale de la partie
///

## 9. Questions de révision

1. Quels réseaux un routeur connaît-il sans qu'on lui écrive de route ?
2. Quelle est la différence entre `Request timed out` et `Destination host unreachable` ?
3. Pourquoi utiliser des `/30` entre les routeurs ?
4. À quoi sert une route par défaut ? Où la trouve-t-on le plus souvent ?
5. Une table contient `10.0.0.0/8 via A` et `10.1.0.0/16 via B`. Par où part un paquet pour `10.1.5.5` ?
6. Pourquoi une route avec une distance de 5 n'apparaît-elle pas dans la table ?

??? success "Corrigé"
    1. Ceux qui sont branchés directement sur ses interfaces actives.
    2. `timed out` : aucune réponse, le message s'est perdu, souvent au retour. `unreachable` : un routeur signale qu'il n'a pas de route, et donne son adresse.
    3. Une liaison n'a que deux extrémités, et un `/30` offre exactement deux adresses.
    4. À envoyer tout ce qui est inconnu vers une seule sortie. On la trouve sur le routeur relié à Internet et sur les sites n'ayant qu'une sortie.
    5. Par **B** : `/16` est plus précis que `/8`.
    6. Une autre route vers le même réseau a une distance plus petite. Celle-ci attend que l'autre disparaisse.

---

## Ressources

- [Cisco : Specify a Next Hop IP Address for Static Routes](https://www.cisco.com/c/en/us/support/docs/dial-access/floating-static-route/118263-technote-nexthop-00.html) — les bonnes pratiques, en anglais

Partie précédente : [6. Relier deux réseaux avec un routeur](06-relier-deux-reseaux-routeur.md) · Partie suivante : [8. VLAN et trunk](08-vlan-et-trunk.md)

*[TTL]: Time To Live : compteur diminué de 1 par chaque routeur
*[OSPF]: Open Shortest Path First : protocole de routage dynamique
*[RIP]: Routing Information Protocol : ancien protocole de routage dynamique
*[SLA]: Service Level Agreement : ici, fonction Cisco qui teste un chemin en permanence
