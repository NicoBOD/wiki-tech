---
title: "TP : sécuriser les ports d'un switch et filtrer entre VLAN (Cisco)"
description: "Limiter les appareils autorisés sur un port avec port-security, éteindre les ports inutilisés, réactiver un port coupé et filtrer le trafic entre VLAN avec une liste d'accès."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - switch
  - securite
  - port-security
  - acl
  - cisco-ios
  - packet-tracer
  - travaux-pratiques
difficulty: intermédiaire
os: Cisco Packet Tracer 9.0, switch Catalyst 2960
status: publié
---

# TP : sécuriser les ports et filtrer entre VLAN

!!! abstract "Résumé"
    Une prise réseau dans un couloir est une porte ouverte sur l'entreprise. Ce TP apprend à un switch quels appareils il accepte, éteint les prises inutilisées, puis simule un intrus et répare le port coupé.

    La seconde moitié filtre le passage **entre** les VLAN, avec une liste de contrôle d'accès (ACL) sur le routeur.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Type | Travaux pratiques |
| Version décrite | Cisco Packet Tracer 9.0, switch Catalyst 2960, routeur 2911 |
| Place dans le parcours | Partie 12 sur 15 du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

## 1. De quoi se protège-t-on ?

| Risque | Ce qui se passe | Parade |
|---|---|---|
| Appareil inconnu branché sur une prise libre | L'intrus est dans le réseau | Ports inutilisés éteints, dans un VLAN vide |
| Appareil inconnu à la place d'un poste | Il prend la place d'un PC autorisé | `port-security` |
| Saturation de la table MAC | Le switch inonde tout, comme un hub | `port-security` avec un nombre maximal d'adresses |
| Trunk négocié par un pirate | Accès à tous les VLAN | `switchport mode access`, `switchport nonegotiate` ([partie 8](08-vlan-et-trunk.md)) |
| Mot de passe lu sur le réseau | Prise de contrôle du switch | SSH ([partie 5](05-configurer-un-switch.md)) |
| Faux serveur DHCP | Les PC reçoivent une passerelle piégée | `ip dhcp snooping`, présenté en section 5 |
| Boucle créée par un utilisateur | Réseau bloqué | `bpduguard` ([partie 11](11-boucles-spanning-tree.md)) |

## 2. La maquette

Télécharger [`12-securite-ports-depart.pkt`](fichiers/12-securite-ports-depart.pkt), ou la monter : un switch `2960` nommé `SW1` et trois PC.

| PC | Adresse | Branché sur |
|---|---|---|
| `PC1` | `192.168.1.11/24` | `SW1` Fa0/1 |
| `PC2` | `192.168.1.12/24` | `SW1` Fa0/2 |
| `PC-INTRUS` | `192.168.1.11/24` : la même que `PC1` | **Rien** pour l'instant |

## 3. N'accepter que les appareils connus

### 3.1 Configurer

🔀 Sur `SW1` :

```text
enable
configure terminal
interface range fastEthernet 0/1 - 2
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
end
```

| Ligne | Rôle |
|---|---|
| `switchport mode access` | Obligatoire avant la suite : un port en négociation refuse `port-security` |
| `switchport port-security` | **Active** la protection. Sans cette ligne, les suivantes sont enregistrées, mais sans effet |
| `maximum 1` | Une seule adresse MAC autorisée |
| `mac-address sticky` | Apprend la première adresse vue et l'écrit dans la configuration |
| `violation shutdown` | Coupe le port si une autre adresse apparaît |

🖥️ Faire parler les PC : `PC1` → `ping 192.168.1.12`. Puis 🔀 :

```text
SW1#show port-security
Secure Port MaxSecureAddr CurrentAddr SecurityViolation Security Action
               (Count)       (Count)        (Count)
--------------------------------------------------------------------
        Fa0/1        1          1                 0         Shutdown
        Fa0/2        1          1                 0         Shutdown

SW1#show port-security address
Vlan    Mac Address       Type                          Ports   Remaining Age
   1    000D.BDD0.3896    SecureSticky                  Fa0/1        -
   1    0009.7C42.2794    SecureSticky                  Fa0/2        -
```

🔀 Sauvegarder : les adresses apprises survivent alors à un redémarrage.

### 3.2 L'intrus

1. 🧰 Supprimer le câble de `PC1` (gomme).
2. 🧰 Relier `PC-INTRUS` à `SW1` **Fa0/1**, avec un câble droit, et attendre le voyant vert.
3. 🖥️ `PC-INTRUS` : `ping 192.168.1.12` → `Request timed out`. Le voyant passe au **rouge**.

🔀 Sur `SW1` :

```text
SW1#show port-security interface fastEthernet 0/1
Port Security              : Enabled
Port Status                : Secure-shutdown
Violation Mode             : Shutdown
Maximum MAC Addresses      : 1
Last Source Address:Vlan   : 0002.165E.1460:1
Security Violation Count   : 1

SW1#show interfaces status
Port      Name               Status       Vlan       Duplex  Speed Type
Fa0/1                        err-disabled 1          auto    auto  10/100BaseTX
Fa0/2                        connected    1          a-full  a-100 10/100BaseTX
```

L'intrus avait la bonne adresse **IP**, mais pas la bonne adresse **MAC**. Le port est en **`err-disabled`** : coupé par une protection. La ligne `Last Source Address` garde la trace du coupable.

### 3.3 Réparer

1. 🧰 Retirer `PC-INTRUS` et rebrancher `PC1` sur Fa0/1. Son ping échoue **encore** : le port reste coupé.
2. 🔀 Éteindre puis rallumer le port :

    ```text
    configure terminal
    interface fastEthernet 0/1
    shutdown
    no shutdown
    end
    ```

3. 🖥️ `PC1` → `ping 192.168.1.12` : la réponse revient.

!!! warning "Toujours traiter la cause avant de rallumer"
    Si l'appareil non autorisé est encore branché, le port se recoupe aussitôt.

### 3.4 Les trois réactions possibles

| Mode | Trames de l'intrus | Port | Compteur de violations |
|---|---|---|---|
| `protect` | Jetées | Reste allumé | Non |
| `restrict` | Jetées | Reste allumé | **Oui** |
| `shutdown` (par défaut) | Jetées | **Coupé** | Oui |

`restrict` convient à un poste partagé : le bon appareil continue de fonctionner. `shutdown` est plus strict, et se voit tout de suite.

!!! info "Les limites de `port-security`"
    Une adresse MAC se copie. Un intrus qui a lu l'étiquette du PC peut présenter la même. Pour une vraie authentification, on utilise **802.1X** : l'appareil ou l'utilisateur prouve son identité à un serveur RADIUS avant que le port ne s'ouvre.

## 4. Fermer les prises inutilisées

🔀 Placer tous les ports libres dans un VLAN sans issue, puis les éteindre :

```text
configure terminal
vlan 666
name PARKING
exit
interface range fastEthernet 0/3 - 24 , gigabitEthernet 0/1 - 2
switchport mode access
switchport access vlan 666
shutdown
end
show interfaces status
```

Les ports affichent `disabled` et le VLAN `666`. Double sécurité : si quelqu'un rallume un port par erreur, il ne donne accès à rien.

!!! success "Vérifier son lab"
    - [ ] Fa0/1 et Fa0/2 sont `connected`, tous les autres `disabled`.
    - [ ] `show port-security` montre une adresse apprise par port.
    - [ ] Je sais remettre en service un port `err-disabled`.

    Maquette : [`12-securite-ports-corrige.pkt`](fichiers/12-securite-ports-corrige.pkt).

## 5. Bloquer les faux serveurs DHCP

Quand un PC demande une adresse, il accepte la **première** réponse. Un pirate, ou une simple box branchée par erreur, peut répondre avant le vrai serveur et donner une fausse passerelle.

`ip dhcp snooping` classe les ports : seuls les ports **de confiance** (*trust*) ont le droit de répondre comme un serveur DHCP. Ouvrir [`09-inter-vlan-dhcp-corrige.pkt`](fichiers/09-inter-vlan-dhcp-corrige.pkt) : `R1` y distribue les adresses des VLAN 10 et 20.

Le port de confiance est celui **qui mène au vrai serveur**. Il n'est donc pas le même sur les deux switchs :

=== "🔀 SW1 (R1 est sur Gi0/2)"

    ```text
    enable
    configure terminal
    interface gigabitEthernet 0/2
    ip dhcp snooping trust
    exit
    ip dhcp snooping
    ip dhcp snooping vlan 10,20
    no ip dhcp snooping information option
    end
    ```

=== "🔀 SW2 (R1 est derrière Gi0/1)"

    ```text
    enable
    configure terminal
    interface gigabitEthernet 0/1
    ip dhcp snooping trust
    exit
    ip dhcp snooping
    ip dhcp snooping vlan 10,20
    no ip dhcp snooping information option
    end
    ```

| Commande | Rôle |
|---|---|
| `ip dhcp snooping trust` | Ce port mène au vrai serveur : ses réponses sont acceptées |
| `ip dhcp snooping` | Active la protection sur le switch |
| `ip dhcp snooping vlan 10,20` | Choisit les VLAN surveillés |
| `no ip dhcp snooping information option` | Empêche le switch d'ajouter une note (l'« option 82 ») dans les demandes. Un routeur Cisco serveur DHCP refuse par défaut les demandes ainsi modifiées |

Contrôler :

- 🖥️ sur `PC1` et `PC4`, `ipconfig /renew` donne toujours une adresse ;
- 🔀 sur `SW1`, `show ip dhcp snooping` affiche `yes` dans la colonne *Trusted* pour `GigabitEthernet0/2`, et `no` pour les autres ports.

!!! danger "Oublier le port de confiance coupe le DHCP de tout le monde"
    Dès que la protection est active, un port non déclaré jette les réponses DHCP. Les PC gardent leur adresse jusqu'à la fin du bail, puis tombent en `169.254.x.x` les uns après les autres. Déclarer les ports de confiance **avant** d'activer la fonction.

## 6. Filtrer entre les VLAN avec une ACL

Le routage inter-VLAN laisse tout passer. Règle voulue : **le service technique (VLAN 20) ne doit pas atteindre le réseau d'administration (VLAN 99)**. Les échanges avec le VLAN 10 ne changent pas.

Ouvrir [`09-inter-vlan-corrige.pkt`](fichiers/09-inter-vlan-corrige.pkt).

### 6.1 Constater

🖥️ `PC2` (VLAN 20) : `ping 192.168.99.2`. `SW1` répond, après une ou deux pertes au début.

### 6.2 Écrire la règle

Une **ACL** est une liste lue **de haut en bas**. La première ligne qui correspond décide, et la lecture s'arrête. À la fin se cache toujours une ligne invisible : **tout le reste est interdit**.

🌐 Sur `R1` :

```text
enable
configure terminal
ip access-list extended PROTEGE-ADMIN
deny ip 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255
permit ip any any
exit
interface gigabitEthernet 0/0.20
ip access-group PROTEGE-ADMIN in
end
```

![Le paquet est comparé à chaque ligne, de haut en bas ; la première qui correspond décide](images/schema-lecture-acl.svg){ loading=lazy }
/// caption
La lecture d'une ACL, ligne par ligne
///

| Élément | Lecture |
|---|---|
| `deny ip SOURCE DESTINATION` | Interdire tout, de ce réseau vers cet autre |
| `192.168.20.0 0.0.0.255` | Tout le réseau `192.168.20.0/24`. `0.0.0.255` est un **masque générique**, un masque à l'envers : `0` = ce nombre doit être identique, `255` = peu importe |
| `permit ip any any` | Autoriser le reste. **Sans cette ligne, le VLAN 20 n'aurait plus accès à rien** |
| `in` | Contrôler les paquets qui **entrent** dans le routeur par cette sous-interface |

### 6.3 Vérifier

| Test | Résultat attendu |
|---|---|
| 🖥️ `PC2` → `192.168.99.2` | ❌ `Reply from 192.168.20.254: Destination host unreachable.` |
| 🖥️ `PC2` → `PC1` (`192.168.10.11`) | ✅ |
| 🖥️ `PC1` → `192.168.99.2` | ✅ La règle ne vise que le VLAN 20 |

Ici, `Destination host unreachable` ne veut **pas** dire « pas de route ». `R1` connaît le VLAN 99, mais l'ACL lui interdit de transmettre. Devant ce message, vérifier donc la route, **puis** les ACL du routeur qui répond.

🌐 `show access-lists` compte les paquets de chaque ligne :

```text
R1#show access-lists
Extended IP access list PROTEGE-ADMIN
    10 deny ip 192.168.20.0 0.0.0.255 192.168.99.0 0.0.0.255 (2 match(es))
    20 permit ip any any (2 match(es))
```

C'est la meilleure façon de savoir quelle règle agit.

!!! warning "Cette ACL ferme les deux sens"
    Elle ne garde pas la mémoire des échanges. Si `SW1` (VLAN 99) appelle `PC2` (VLAN 20), la demande passe, mais la **réponse** de `PC2` part du VLAN 20 vers le VLAN 99 : elle correspond à la ligne `deny` et elle est jetée. Le ping de `SW1` vers `192.168.20.12` échoue donc aussi. Un vrai pare-feu, lui, se souvient de la demande et laisse revenir la réponse.

Maquette : [`12-acl-corrige.pkt`](fichiers/12-acl-corrige.pkt).

### 6.4 Viser un seul service

Une ACL étendue peut aussi regarder le **numéro de port** ([partie 1](01-comprendre-les-roles.md)) :

```text
deny tcp 192.168.20.0 0.0.0.255 host 192.168.99.2 eq 23
```

| Morceau | Lecture |
|---|---|
| `tcp` | Seulement le trafic TCP ; `ip` voudrait dire « tout » |
| `host 192.168.99.2` | Une seule machine, sans masque |
| `eq 23` | Dont le port de destination est égal (*equal*) à 23 |

En clair : « interdire au VLAN 20 d'ouvrir une session Telnet sur `SW1` ». Ports utiles : 22 (SSH), 23 (Telnet), 80 (HTTP), 443 (HTTPS).

!!! tip "Où placer une ACL ?"
    Une ACL **étendue** (source **et** destination) se place au plus près de la **source** : on arrête le trafic interdit avant qu'il ne traverse le réseau. Une ACL **standard** (source seulement) se place au plus près de la **destination**, sinon elle bloque trop de choses.

## 7. Exercices

### Exercice 1 : un téléphone et un PC sur la même prise

Un téléphone IP est branché sur Fa0/2, et le PC derrière le téléphone. Que faut-il changer dans la configuration de `port-security` ?

??? success "Réponse"
    Deux adresses MAC passeront par le port : `switchport port-security maximum 2`. Avec `maximum 1`, le second appareil déclencherait la coupure.

### Exercice 2 : remplacement d'un PC

`PC2` est en panne et remplacé par un neuf. Le port se coupe. Donner la procédure propre.

Indice : `mac-address sticky` a écrit l'ancienne adresse quelque part.

??? success "Réponse"
    Il faut effacer l'ancienne adresse apprise, puis rallumer le port :

    ```text
    configure terminal
    interface fastEthernet 0/2
    shutdown
    no switchport port-security mac-address sticky
    switchport port-security mac-address sticky
    no shutdown
    end
    copy running-config startup-config
    ```

    Vérifier avec `show port-security address` que l'ancienne adresse a disparu. Si une ligne `switchport port-security mac-address sticky XXXX.XXXX.XXXX` reste dans la configuration, la retirer avec `no` devant.

### Exercice 3 : lire une ACL

Que fait cette liste, placée en entrée du VLAN 10 ? Où est l'erreur ?

```text
permit ip any any
deny ip 192.168.10.0 0.0.0.255 192.168.99.0 0.0.0.255
```

??? success "Réponse"
    Elle ne bloque **rien**. La première ligne autorise tout, la lecture s'arrête là. Il faut inverser : le cas particulier d'abord, le général ensuite.

### Exercice 4 : écrire une ACL

Le VLAN 10 doit seulement pouvoir ouvrir des pages web (HTTP et HTTPS) sur le serveur `172.16.0.20`. Tout autre accès **à ce serveur** est interdit, et le reste du trafic est libre.

??? success "Réponse"
    ```text
    ip access-list extended COMPTA-WEB
    permit tcp 192.168.10.0 0.0.0.255 host 172.16.0.20 eq 80
    permit tcp 192.168.10.0 0.0.0.255 host 172.16.0.20 eq 443
    deny ip 192.168.10.0 0.0.0.255 host 172.16.0.20
    permit ip any any
    ```

    À placer en `in` sur `Gi0/0.10`. Conséquence à connaître : un ping vers ce serveur échoue, alors que le site s'ouvre. Un ping qui échoue ne prouve donc pas toujours une panne.

## 8. Questions de révision

1. Que signifie l'état `err-disabled` ? Comment en sortir ?
2. Quelle est la différence entre `restrict` et `shutdown` ?
3. Pourquoi mettre les ports libres dans un VLAN vide **et** les éteindre ?
4. Quelle ligne invisible termine toute ACL ?
5. Pourquoi `port-security` ne suffit-il pas à identifier une personne ?

??? success "Corrigé"
    1. Le switch a coupé le port lui-même, à cause d'une protection. Traiter la cause, puis `shutdown` et `no shutdown`.
    2. `restrict` jette les trames non autorisées et laisse le port allumé. `shutdown` coupe le port pour tout le monde.
    3. Deux barrières valent mieux qu'une : un port rallumé par erreur n'ouvre sur rien.
    4. `deny ip any any` : tout ce qui n'est pas autorisé est interdit.
    5. Il ne contrôle qu'une adresse MAC, qui peut être copiée. L'authentification 802.1X vérifie une identité.

---

## Ressources

- [Cisco : Configure Commonly Used IP ACLs](https://www.cisco.com/c/en/us/support/docs/ip/access-lists/26448-ACLsamples.html) — des exemples d'ACL, en anglais

Partie précédente : [11. Boucles et Spanning Tree](11-boucles-spanning-tree.md) · Partie suivante : [13. Sortir vers Internet avec le NAT](13-sortir-vers-internet-nat.md)

*[ACL]: Access Control List : liste de règles qui autorisent ou interdisent
*[VLAN]: Virtual Local Area Network : réseau local virtuel
*[RADIUS]: Remote Authentication Dial-In User Service : serveur d'authentification
*[DHCP]: Dynamic Host Configuration Protocol : distribution automatique d'adresses IP
*[SSH]: Secure Shell : accès à distance chiffré
