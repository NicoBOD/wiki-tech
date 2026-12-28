---
title: "TP de dépannage réseau : huit pannes Cisco à trouver seul (avec corrigés)"
description: "Une méthode de dépannage réseau couche par couche et huit maquettes Packet Tracer en panne : passerelle, VLAN, trunk, sous-interface, routes. Indices et corrigés."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - depannage
  - switch
  - routeur
  - vlan
  - packet-tracer
  - travaux-pratiques
difficulty: intermédiaire
os: Cisco Packet Tracer 9.0
status: publié
---

# TP : huit pannes à trouver seul

!!! abstract "Résumé"
    Configurer un réseau s'apprend en suivant des étapes. Le **dépanner** s'apprend en cherchant. Ce TP donne une méthode, puis huit maquettes en panne, de la plus simple à la plus retorse.

    Chaque panne a des indices et un corrigé, repliés. Chercher **avant** d'ouvrir : c'est l'exercice.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Type | Travaux pratiques |
| Version décrite | Cisco Packet Tracer 9.0, routeurs 2911, switchs 2960 |
| Place dans le parcours | Partie 14 sur 15 du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

## 1. Une méthode, pas de la chance

Essayer des commandes au hasard fait perdre du temps et ajoute des pannes. La bonne méthode avance **du plus proche au plus lointain**.

![Six étapes : câble, adresse du PC, voisin, passerelle, autre réseau, service](images/schema-methode-depannage.svg){ loading=lazy }
/// caption
S'arrêter au premier test qui échoue : la panne est là
///

1. **Constater** soi-même le symptôme. Que joint-on encore ? Que ne joint-on plus ?
2. **Délimiter** : une seule machine, un VLAN entier, ou tout le monde ? C'est la question la plus rentable.
3. **Tester de proche en proche** : voisin, passerelle, autre côté du routeur, destination.
4. **Lire** la configuration de l'équipement suspect, sans rien modifier.
5. **Corriger une seule chose**, puis retester.
6. **Sauvegarder et noter** la cause.

| Qui est touché ? | Où chercher d'abord |
|---|---|
| Une seule machine | Son adresse, son masque, sa passerelle, son port, son VLAN |
| Un VLAN sur un seul switch | Le trunk de ce switch |
| Un VLAN partout | La sous-interface du routeur, le pool DHCP |
| Tous les VLAN entre eux | L'interface du routeur, le trunk vers lui |
| Une seule destination | Les routes, dans les deux sens, ou la destination elle-même |

### Un diagnostic complet, pour exemple

Plainte : « `PC3` n'accède plus au serveur `172.16.0.20`. »

| Test depuis `PC3` | Résultat | Ce que l'on en déduit |
|---|---|---|
| `ping 192.168.10.11` (voisin) | Réponse | Câble, port, VLAN et trunk entre switchs : bons |
| `ping 192.168.10.254` (passerelle) | Réponse | Lien vers `R1` et sous-interface : bons |
| `ping 192.168.20.12` (autre VLAN) | Réponse | Passerelle de `PC3` et routage de `R1` : bons |
| `ping 172.16.0.20` (serveur) | `Reply from 192.168.10.254: Destination host unreachable` | C'est `R1` qui répond : **il** n'a pas de route |

Quatre tests ont suffi pour désigner un seul équipement. `show ip route` sur `R1` confirme qu'il manque `172.16.0.0/24`. Correction : `ip route 172.16.0.0 255.255.255.0 10.0.12.2`, puis refaire **les quatre** tests.

### Les commandes d'enquête

| Équipement | Commandes |
|---|---|
| 🖥️ PC | `ipconfig` · `ping` · `tracert` · `arp -a` |
| 🔀 Switch | `show interfaces status` · `show vlan brief` · `show interfaces trunk` · `show mac address-table` |
| 🌐 Routeur | `show ip interface brief` · `show ip route` · `show arp` · `show running-config` |

!!! warning "Règle du jeu"
    Ne pas ouvrir la fenêtre graphique **Config** des équipements, et ne pas comparer avec la maquette saine avant d'avoir cherché. Dans la vraie vie, il n'y a pas de maquette saine.

### La partie en une carte

À garder sous les yeux pendant toute la partie.

![Carte mentale du dépannage : cerner, câble, VLAN, adresse, route, corriger](images/carte-depannage.svg){ loading=lazy }
/// caption
Carte mentale de la partie
///

## 2. Le réseau en bon état

![Quatre PC dans deux VLAN, un routeur inter-VLAN, un second routeur et un serveur](images/topologie-14.svg){ loading=lazy }
/// caption
Toutes les pannes partent de ce réseau
///

Maquette saine, pour s'approprier le réseau : [`14-reseau-sain.pkt`](fichiers/14-reseau-sain.pkt).

| Appareil | Adresse | Passerelle | Où |
|---|---|---|---|
| `PC1` | `192.168.10.11/24` | `192.168.10.254` | `SW1` Fa0/1, VLAN 10 |
| `PC2` | `192.168.20.12/24` | `192.168.20.254` | `SW1` Fa0/11, VLAN 20 |
| `PC3` | `192.168.10.13/24` | `192.168.10.254` | `SW2` Fa0/1, VLAN 10 |
| `PC4` | `192.168.20.14/24` | `192.168.20.254` | `SW2` Fa0/11, VLAN 20 |
| `SRV1` | `172.16.0.20/24` | `172.16.0.254` | `R2` Gi0/0 |
| `R1` | Gi0/0.10, .20, .99 : `192.168.X.254` · Gi0/1 : `10.0.12.1/30` | — | |
| `R2` | Gi0/1 : `10.0.12.2/30` · Gi0/0 : `172.16.0.254/24` | — | |

Les câbles entre équipements : `SW1` Gi0/1 – `SW2` Gi0/1 (croisé), `SW1` Gi0/2 – `R1` Gi0/0 (droit), `R1` Gi0/1 – `R2` Gi0/1 (croisé), `R2` Gi0/0 – `SRV1` (croisé).

En bon état, **tout le monde joint tout le monde**. Les équipements n'ont pas de mot de passe.

!!! tip "Tenir une fiche par panne"
    Écrire trois lignes : *symptôme*, *cause*, *correction*. En entreprise, cette fiche fait gagner des heures à la personne suivante.

## 3. Les pannes

### Panne 1

[`14-panne-1.pkt`](fichiers/14-panne-1.pkt) — « `PC1` voit `PC3`, mais plus rien d'autre. »

??? tip "Indice"
    Une seule machine est touchée, et elle joint son voisin. Que faut-il à un PC pour sortir de son réseau ?

??? success "Corrigé"
    **Cause** : la passerelle de `PC1` est `192.168.10.245` au lieu de `192.168.10.254`. Deux chiffres inversés.

    **Preuve** : `ipconfig`. Le ping vers `192.168.10.254` répond, mais `PC1` ne l'utilise pas.

    **Correction** : remettre `192.168.10.254` dans **Desktop > IP Configuration**.

### Panne 2

[`14-panne-2.pkt`](fichiers/14-panne-2.pkt) — « `PC4` ne joint plus personne. `PC2`, du même service, fonctionne. »

??? tip "Indice"
    L'adresse de `PC4` est bonne. Avec qui son port de switch le met-il en relation ?

??? success "Corrigé"
    **Cause** : `SW2` Fa0/11 est dans le VLAN 10 au lieu du VLAN 20.

    **Preuve** : `show vlan brief` sur `SW2`.

    **Correction** :

    ```text
    configure terminal
    interface fastEthernet 0/11
    switchport access vlan 20
    end
    ```

### Panne 3

[`14-panne-3.pkt`](fichiers/14-panne-3.pkt) — « `PC4` ne joint plus personne… et cette fois son port est dans le bon VLAN. »

??? tip "Indice 1"
    `PC3`, sur le même switch, fonctionne. Quelle différence y a-t-il entre eux ?

??? tip "Indice 2"
    Par quel câble passe le VLAN 20 pour sortir de `SW2` ? A-t-il le droit d'y passer ?

??? success "Corrigé"
    **Cause** : le VLAN 20 manque dans la liste autorisée du trunk de `SW2`.

    **Preuve** : `show interfaces trunk` sur `SW2` affiche `10,99,999`. Sur `SW1`, la liste est `10,20,99,999`.

    **Correction** :

    ```text
    configure terminal
    interface gigabitEthernet 0/1
    switchport trunk allowed vlan add 20
    end
    ```

    C'est la conséquence typique d'une liste réécrite sans le mot `add`.

### Panne 4

[`14-panne-4.pkt`](fichiers/14-panne-4.pkt) — « Tout le service technique est coupé du reste. `PC2` et `PC4` se voient encore. »

??? tip "Indice 1"
    Tout un VLAN est touché, sur les deux switchs. Quel est leur point commun pour sortir ?

??? tip "Indice 2"
    `show ip interface brief` affiche `up up` partout. Une interface allumée est-elle forcément dans le bon VLAN ?

??? success "Corrigé"
    **Cause** : sur `R1`, `Gi0/0.20` porte `encapsulation dot1Q 12` au lieu de `20`.

    **Preuve** : `show running-config` sur `R1`.

    **Correction** (retaper aussi l'adresse évite une surprise : certaines versions l'effacent avec ce changement) :

    ```text
    configure terminal
    interface gigabitEthernet 0/0.20
    encapsulation dot1Q 20
    ip address 192.168.20.254 255.255.255.0
    end
    ```

### Panne 5

[`14-panne-5.pkt`](fichiers/14-panne-5.pkt) — « Plus rien ne passe d'un service à l'autre, et le serveur est injoignable. Chaque service fonctionne encore de son côté. »

??? tip "Indice"
    Tous les VLAN ont perdu leur passerelle en même temps. Regarder les voyants, puis `R1`.

??? success "Corrigé"
    **Cause** : l'interface réelle `Gi0/0` de `R1` est éteinte. Toutes ses sous-interfaces tombent avec elle.

    **Preuve** : `show ip interface brief` affiche `administratively down` pour Gi0/0.

    **Correction** : `interface gigabitEthernet 0/0`, puis `no shutdown`.

### Panne 6

[`14-panne-6.pkt`](fichiers/14-panne-6.pkt) — « `PC2` joint `PC1`, mais pas le serveur. `PC1`, lui, joint le serveur. »

??? tip "Indice 1"
    `PC2` obtient-il `Request timed out` ou `Destination host unreachable` ? Que raconte ce message ?

??? tip "Indice 2"
    Le message arrive au serveur. Qui doit ramener la réponse ?

??? success "Corrigé"
    **Cause** : `R2` n'a plus de route vers `192.168.20.0/24`. C'est la **route de retour**.

    **Preuve** : `show ip route static` sur `R2` montre les réseaux `.10` et `.99`, mais pas `.20`.

    **Correction** : `ip route 192.168.20.0 255.255.255.0 10.0.12.1` sur `R2`.

### Panne 7

[`14-panne-7.pkt`](fichiers/14-panne-7.pkt) — « Personne ne joint le serveur. Le routeur juste devant lui, `172.16.0.254`, répond pourtant à tout le monde. »

??? tip "Indice"
    Un ping est un aller-retour. Les routeurs sont hors de cause. Qui reste-t-il ?

??? success "Corrigé"
    **Cause** : `SRV1` n'a plus de passerelle. Il reçoit les demandes, mais ne sait pas à qui confier ses réponses.

    **Preuve** : `ipconfig` sur `SRV1`. Et depuis `R2`, dans le même réseau, `ping 172.16.0.20` fonctionne.

    **Correction** : passerelle `172.16.0.254` sur `SRV1`.

### Panne 8 : plusieurs causes

[`14-panne-8.pkt`](fichiers/14-panne-8.pkt) — « `PC2` ne marche plus du tout. On a déjà réparé quelque chose, mais ça ne marche toujours pas. »

Il y a **trois** erreurs. Corriger la première ne suffit pas : c'est le cas le plus déroutant, et il est fréquent.

??? tip "Indice 1"
    Commencer par la couche 1 : `show interfaces status` sur `SW1`.

??? tip "Indice 2"
    `PC2` joint maintenant `PC4`, mais rien en dehors de son VLAN : comparer avec la panne 1.

??? tip "Indice 3"
    `PC2` joint `PC1`, mais pas `SRV1` : comparer avec la panne 6. Cette fois, la route existe. Lire attentivement le prochain saut.

??? success "Corrigé"
    | Ordre | Cause | Preuve | Correction |
    |:---:|---|---|---|
    | 1 | `SW1` Fa0/11 est éteint | `disabled` dans `show interfaces status` | `no shutdown` sur Fa0/11 |
    | 2 | Passerelle de `PC2` : `192.168.20.253` | `ipconfig` : la vraie passerelle est `.254`, sur `R1`. `PC2` joint `PC4`, dans son VLAN, mais rien d'autre | Remettre `192.168.20.254` |
    | 3 | Sur `R2`, la route vers `192.168.20.0` passe par `172.16.0.253` | `show ip route` : cette adresse est du côté de `SRV1`, où aucun routeur ne répond. `R1` est en `10.0.12.1` | Enlever la route avec `no`, puis `ip route 192.168.20.0 255.255.255.0 10.0.12.1` |

    **La leçon** : après chaque correction, refaire **tous** les tests depuis le début. Un symptôme qui *change* est un progrès, même si le problème n'est pas résolu.

!!! success "Vérifier son travail"
    Pour chaque panne, les cinq tests suivants doivent réussir :

    - [ ] `PC1` → `PC3`
    - [ ] `PC2` → `PC4`
    - [ ] `PC1` → `PC2`
    - [ ] `PC2` → `SRV1`
    - [ ] `PC3` → `SRV1`

## 4. À son tour de casser

À deux : chacun ouvre la maquette saine, y glisse **une** panne, enregistre sous un autre nom, puis échange son fichier avec l'autre. Seul : préparer trois copies avec une panne chacune, les renommer au hasard, puis les réparer le lendemain. Quelques idées :

- deux machines avec la même adresse IP ;
- un VLAN natif différent des deux côtés d'un trunk ;
- un VLAN supprimé sur un seul switch ;
- une ACL sans `permit ip any any` à la fin ;
- un câble branché sur le mauvais port.

Inventer une panne demande de comprendre précisément ce qu'elle provoque : c'est un excellent exercice de révision.

## 5. Questions de révision

1. Pourquoi commencer par demander « qui est touché » ?
2. Pourquoi ne corriger qu'une chose à la fois ?
3. Un ping vers la passerelle répond, un ping vers un autre réseau donne `timed out`. Citer trois causes possibles.
4. Un ping échoue, mais le site web du même serveur s'ouvre. Est-ce une panne ?
5. Quelle est la dernière étape de tout dépannage ?

??? success "Corrigé"
    1. La réponse élimine d'un coup la plupart des équipements.
    2. Sinon, on ne sait pas ce qui a réparé, ni si l'on a ajouté une nouvelle erreur.
    3. Route de retour absente, passerelle absente sur la machine distante, pare-feu ou ACL qui bloque.
    4. Pas forcément : un pare-feu peut bloquer ICMP et laisser passer HTTP. Tester **le service** dont l'utilisateur a besoin.
    5. Sauvegarder la configuration et noter la cause et la correction.

Partie précédente : [13. Sortir vers Internet avec le NAT](13-sortir-vers-internet-nat.md) · Partie suivante : [15. Défi final](15-defi-final.md)

*[VLAN]: Virtual Local Area Network : réseau local virtuel
*[ACL]: Access Control List : liste de règles qui autorisent ou interdisent
*[DHCP]: Dynamic Host Configuration Protocol : distribution automatique d'adresses IP
*[ICMP]: Internet Control Message Protocol : le protocole utilisé par ping
