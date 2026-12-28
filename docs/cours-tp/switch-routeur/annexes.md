---
title: "Annexes : commandes Cisco, dépannage, vrai matériel et glossaire réseau"
description: "Aide-mémoire des commandes Cisco IOS pour switch et routeur, tableau de dépannage, passage de Packet Tracer au vrai matériel (câble console, PuTTY) et glossaire."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - cisco-ios
  - switch
  - routeur
  - aide-memoire
  - cours
difficulty: débutant
os: Cisco IOS, Cisco Packet Tracer 9.0
status: publié
---

# Annexes : commandes, dépannage, vrai matériel, glossaire

!!! abstract "Résumé"
    À garder ouvert pendant les TP : les commandes par besoin, les pannes fréquentes, la marche à suivre sur du vrai matériel et la définition des mots du parcours.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant |
| Type | Aide-mémoire |
| Version décrite | Cisco Packet Tracer 9.0 |
| Place dans le parcours | Annexes du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

## 1. Aide-mémoire des commandes

### 1.1 Se déplacer et s'aider

| Besoin | Commande |
|---|---|
| Passer en mode privilégié | `enable` |
| Entrer en configuration | `configure terminal` |
| Remonter d'un niveau / revenir au mode privilégié | `exit` / `end` |
| Voir les commandes possibles | `?` |
| Compléter un mot | ++tab++ |
| Annuler une commande | la même, avec `no` devant |
| Lancer un `show` depuis la configuration | `do show …` |
| Interrompre un ping ou un tracert | ++ctrl+shift+6++ (Cisco), ++ctrl+c++ (PC) |
| Sauvegarder | `copy running-config startup-config` |

### 1.2 Observer

| Besoin | Switch | Routeur |
|---|---|---|
| Toute la configuration | `show running-config` | `show running-config` |
| Interfaces et adresses | `show ip interface brief` | `show ip interface brief` |
| État des ports | `show interfaces status` | `show interfaces` |
| Qui est sur quel port ? | `show mac address-table` | — |
| VLAN | `show vlan brief` | — |
| Trunks | `show interfaces trunk` | — |
| Spanning Tree | `show spanning-tree` | — |
| Protection des ports | `show port-security` | — |
| Table ARP | — | `show arp` |
| Table de routage | `show ip route` (niveau 3) | `show ip route` |
| Baux DHCP | — | `show ip dhcp binding` |
| Traductions NAT | — | `show ip nat translations` |
| Listes d'accès | — | `show access-lists` |
| Voisins Cisco | `show cdp neighbors` | `show cdp neighbors` |

**CDP** est un protocole Cisco : chaque équipement annonce son nom et son port à ses voisins directs. `show cdp neighbors` dit donc quel équipement se trouve au bout de chaque câble, sans quitter son écran.

### 1.3 Configurer

| Besoin | Commandes |
|---|---|
| Nom | `hostname SW1` |
| Adresse d'un port de routeur | `interface g0/0` · `ip address IP MASQUE` · `no shutdown` |
| Adresse d'administration d'un switch | `interface vlan 99` · `ip address IP MASQUE` · `no shutdown` · `ip default-gateway IP` |
| Créer un VLAN | `vlan 10` · `name COMPTA` |
| Port d'accès | `switchport mode access` · `switchport access vlan 10` |
| Trunk | `switchport mode trunk` · `switchport trunk native vlan 999` · `switchport trunk allowed vlan 10,20` |
| Ajouter un VLAN au trunk | `switchport trunk allowed vlan add 30` |
| Sous-interface | `interface g0/0.10` · `encapsulation dot1Q 10` · `ip address IP MASQUE` |
| Route statique | `ip route RESEAU MASQUE PROCHAIN-SAUT` |
| Route par défaut | `ip route 0.0.0.0 0.0.0.0 PROCHAIN-SAUT` |
| Routage sur un switch de niveau 3 | `ip routing` · `interface vlan 10` · `ip address IP MASQUE` |
| Port routé d'un switch de niveau 3 | `no switchport` · `ip address IP MASQUE` |
| Relais DHCP | `ip helper-address IP-DU-SERVEUR` |

### 1.4 Sur les PC

| Besoin | Packet Tracer et Windows | Linux |
|---|---|---|
| Son adresse | `ipconfig` | `ip a` |
| Son adresse MAC | `ipconfig /all` | `ip link` |
| Sa passerelle | `ipconfig` | `ip route` |
| Tester une machine | `ping` | `ping` |
| Voir le chemin | `tracert` | `traceroute` |
| Table ARP | `arp -a` | `ip neigh` |
| Redemander une adresse DHCP | `ipconfig /renew` | dépend de la distribution |

## 2. Dépannage

### 2.1 Packet Tracer

| Symptôme | Solution |
|---|---|
| Un fichier `.pkt` refuse de s'ouvrir | Mettre Packet Tracer à jour : le fichier vient d'une version plus récente |
| Les commandes ne répondent pas dans la CLI | Cliquer dans la zone de texte et appuyer sur ++enter++. Une question `[yes/no]` attend peut-être une réponse |
| `Please answer 'yes' or 'no'` se répète | Répondre `no` |
| Rien ne bouge, les pings ne partent pas | Le mode **Simulation** est resté actif : revenir en **Realtime** |
| Voyants orange | Attendre une trentaine de secondes, ou utiliser **Fast Forward Time** |
| Le premier ping échoue | Relancer : ARP n'avait pas fini |
| Une commande de la documentation Cisco est refusée | Packet Tracer ne simule qu'une partie d'IOS |

### 2.2 Messages d'IOS

| Message | Sens |
|---|---|
| `% Invalid input detected at '^' marker.` | Faute de frappe, ou mauvais mode |
| `% Incomplete command.` | Il manque un élément |
| `% Ambiguous command` | Abréviation trop courte |
| `%Inconsistent address and mask` | L'adresse n'est pas une adresse de réseau pour ce masque |
| `% … overlaps with …` | Deux interfaces de routeur dans le même réseau |
| `administratively down` | Interface éteinte : `no shutdown` |
| `err-disabled` | Port coupé par une protection : traiter la cause, puis `shutdown` et `no shutdown` |
| `CDP-4-NATIVE_VLAN_MISMATCH` | VLAN natif différent des deux côtés du trunk |

### 2.3 Résultat d'un ping

| Résultat | Première piste |
|---|---|
| `Reply from` la destination | Tout va bien |
| `Request timed out` vers un voisin | Câble, VLAN, adresse IP de la cible |
| `Request timed out` vers un autre réseau | Passerelle de la cible, route de retour |
| `Destination host unreachable`, envoyé par un routeur | Route absente sur **ce** routeur, ou ACL |

## 3. Passer au vrai matériel

Les commandes sont les mêmes. Ce qui change est la façon de se connecter la première fois.

### 3.1 Se connecter au port console

1. Relier le port **Console** de l'équipement au PC, avec un câble console (RJ45 vers USB, souvent bleu clair) ou un câble USB si l'équipement a un port console USB.
2. Trouver le port série attribué : **Gestionnaire de périphériques > Ports (COM et LPT)** sous Windows, `/dev/ttyUSB0` ou `/dev/ttyACM0` sous Linux.
3. Ouvrir le port :

=== "Windows (PuTTY)"

    **Connection type : Serial**, **Serial line** : le numéro du port, par exemple `COM3`, **Speed** : `9600`. Puis **Open** et ++enter++.

=== "Linux"

    ```bash
    sudo screen /dev/ttyUSB0 9600
    ```

    Pour quitter : ++ctrl+a++ puis ++k++.

Réglages habituels chez Cisco : 9600 bauds, 8 bits de données, pas de parité, 1 bit d'arrêt, aucun contrôle de flux.

### 3.2 Ce qui diffère du simulateur

| Point | Packet Tracer | Vrai matériel |
|---|---|---|
| Démarrage | Quelques secondes | Plusieurs minutes |
| Configuration précédente | Jamais | Souvent : l'équipement a déjà servi |
| Câble croisé | Obligatoire seulement entre deux PC | Inutile sur la plupart des équipements récents |
| Clé SSH | 1024 bits acceptés | 2048 bits au minimum |
| Commandes | Une partie d'IOS | Toutes, selon la version et la licence |
| `ping` vers un voisin absent | `Request timed out` | Souvent `Destination host unreachable`, avec l'adresse **du PC lui-même** : la recherche ARP a échoué |

### 3.3 Remettre un switch Cisco à zéro

!!! danger "Ces commandes effacent tout"
    À réserver à un équipement de lab, après avoir vérifié qu'il n'est pas utilisé.

```text
enable
delete flash:vlan.dat
erase startup-config
reload
```

Les VLAN d'un switch sont enregistrés **à part**, dans `vlan.dat`. Effacer seulement la configuration laisse les anciens VLAN en place : c'est la surprise classique. À la question `Save?` pendant le `reload`, répondre `no`.

### 3.4 Et les autres marques ?

Les notions sont identiques partout ; seul le vocabulaire change.

| Notion | Cisco | Ailleurs, on rencontre aussi |
|---|---|---|
| Port relié à un poste | *access* | *untagged* |
| Port portant plusieurs VLAN | *trunk* | *tagged* |
| VLAN sans étiquette | *native VLAN* | *PVID*, *untagged VLAN* |
| Interface de routage d'un VLAN | *SVI*, `interface vlan` | *VLAN interface*, *L3 interface* |
| Plusieurs câbles réunis en un seul lien | *EtherChannel* | *LAG*, *trunk* (chez certains fabricants !) |

## 4. Glossaire

| Terme | Définition |
|---|---|
| **802.1Q** (`dot1Q`) | Norme qui décrit l'étiquette des trames sur un trunk |
| **ACL** | Liste de règles qui autorisent ou interdisent du trafic |
| **Adresse IP** | Adresse d'une machine dans un réseau, choisie par l'administrateur ou par DHCP |
| **Adresse MAC** | Adresse d'une carte réseau, utile seulement sur le réseau local |
| **ARP** | Protocole qui trouve l'adresse MAC correspondant à une adresse IP |
| **Bail** (*lease*) | Durée pendant laquelle une adresse DHCP est prêtée |
| **Bit / octet** | Un bit vaut 0 ou 1 ; un octet est un groupe de 8 bits |
| **BPDU** | Message échangé par les switchs pour le Spanning Tree |
| **Broadcast** (diffusion) | Message envoyé à toutes les machines du réseau local |
| **CLI** | Ligne de commande d'un équipement |
| **Couche / niveau / L2, L3** | Étage du modèle OSI ; les trois mots sont équivalents |
| **DHCP** | Protocole qui distribue les adresses IP |
| **Domaine de diffusion** | Zone où une diffusion est reçue par tous |
| **DTP** | Protocole Cisco qui négocie les trunks |
| **EtherChannel** | Plusieurs câbles réunis en un seul lien |
| **Étiquette** (*tag*) | Numéro de VLAN ajouté à une trame sur un trunk |
| **ICMP** | Protocole utilisé par `ping` |
| **Inondation** (*flooding*) | Envoi d'une trame par tous les ports, sauf celui d'entrée, faute de connaître le destinataire |
| **Interface** | Prise réseau d'un équipement, réelle ou virtuelle |
| **Invite** (*prompt*) | Texte affiché avant le curseur, qui indique le mode |
| **IOS** | Système des équipements Cisco |
| **Masque** | Sépare la partie réseau et la partie machine d'une adresse IP |
| **Masque générique** (*wildcard*) | Masque inversé des listes d'accès : `0` = identique, `255` = peu importe |
| **NAT / PAT** | Remplacement d'une adresse IP par une autre / par une seule adresse partagée |
| **Paquet** | Message de couche 3, avec des adresses IP |
| **Passerelle** | Adresse du routeur dans le réseau d'un PC |
| **Port** | Prise d'un équipement, **ou** numéro qui désigne un programme (80 = HTTP) |
| **Prochain saut** | Routeur voisin auquel confier un paquet |
| **Protocole** | Règles communes pour dialoguer |
| **Relais DHCP** | Fonction qui transmet les demandes DHCP vers un serveur situé dans un autre réseau |
| **Route par défaut** | Route utilisée quand aucune autre ne convient |
| **Sous-interface** | Interface virtuelle d'un routeur, dédiée à un VLAN |
| **Spanning Tree** | Protocole qui bloque les boucles entre switchs |
| **SSH / Telnet** | Accès à distance à un équipement, chiffré / en clair |
| **SVI** | Interface virtuelle d'un switch dans un VLAN |
| **Table de routage** | Dans un routeur : réseau → sortie |
| **Table MAC** | Dans un switch : adresse MAC → port |
| **TCP / UDP** | Protocoles de couche 4 : avec / sans vérification de l'arrivée |
| **Trame** | Message de couche 2, avec des adresses MAC |
| **Trunk** | Lien qui transporte plusieurs VLAN |
| **TTL** | Compteur diminué par chaque routeur, qui évite les paquets éternels |
| **VLAN** | Réseau local virtuel, isolé des autres sur le même switch |
| **VLAN natif** | VLAN des trames qui circulent sans étiquette sur un trunk |

---

Retour à l'[accueil du parcours](index.md).

Partie précédente : [15. Défi final](15-defi-final.md)

*[CLI]: Command Line Interface : ligne de commande
*[LAG]: Link Aggregation Group : plusieurs câbles réunis en un seul lien
*[PVID]: Port VLAN Identifier : VLAN des trames sans étiquette
