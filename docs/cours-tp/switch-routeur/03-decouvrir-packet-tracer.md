---
title: "TP : découvrir Packet Tracer et comparer un hub et un switch"
description: "Installer Cisco Packet Tracer, câbler deux PC, leur donner une adresse IP, lancer un premier ping, puis voir en mode Simulation la différence entre un hub et un switch."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - packet-tracer
  - switch
  - hub
  - travaux-pratiques
difficulty: débutant
os: Cisco Packet Tracer 9.0
status: publié
---

# TP : découvrir Packet Tracer, comparer un hub et un switch

!!! abstract "Résumé"
    **Packet Tracer** est le simulateur réseau gratuit de Cisco. Il permet de poser des PC, des switchs et des routeurs sur un plan, de les câbler et de les configurer comme des vrais.

    Ce TP prend le logiciel en main : deux PC reliés par un câble, un premier ping, puis la comparaison d'un hub et d'un switch en regardant les messages passer **un par un**.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant |
| Type | Travaux pratiques |
| Version décrite | Cisco Packet Tracer 9.0 |
| Place dans le parcours | Partie 3 sur 15 du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

!!! info "Convention de lecture"
    Chaque action commence par un repère : 🖥️ **un PC** de la maquette, 🔀 **un switch**, 🌐 **un routeur**, 🗄️ **un serveur**, 🧰 **la fenêtre de Packet Tracer**. Les menus sont en **gras**, avec les mots anglais du logiciel, car Packet Tracer s'installe en anglais.

## 1. Installer Packet Tracer

1. Créer un compte gratuit sur le site [Cisco Networking Academy](https://www.netacad.com/).
2. Une fois connecté, ouvrir la page de téléchargement de Packet Tracer et choisir la version de son système (Windows, macOS ou Ubuntu).
3. Installer le logiciel en gardant les réglages proposés, puis le lancer.
4. Au démarrage, cliquer sur **LOGIN** et se connecter avec le compte Cisco. Sans connexion, le logiciel ne s'ouvre pas.

![Écran de connexion de Packet Tracer 9.0 avec le bouton LOGIN](images/03-connexion.png){ loading=lazy }
/// caption
L'écran de connexion au premier lancement
///

!!! warning "La version compte pour ouvrir les fichiers du parcours"
    Les maquettes `.pkt` à télécharger ont été enregistrées avec **Packet Tracer 9.0**. Une version plus ancienne refuse d'ouvrir un fichier créé par une version plus récente. Dans ce cas, mettre le logiciel à jour, ou **monter la maquette à la main** : chaque TP donne la liste des appareils et des câbles. Les pannes de la partie 14, elles, se reproduisent en suivant les corrigés.

## 2. Faire le tour de la fenêtre

![Fenêtre principale de Packet Tracer avec ses cinq zones numérotées](images/03-interface.png){ loading=lazy }
/// caption
Les zones utiles de la fenêtre. Les couleurs dépendent du thème choisi
///

| N° | Zone | À quoi elle sert |
|:---:|---|---|
| 1 | Barre d'outils | Enregistrer, annuler, zoomer, **supprimer** un objet (l'icône ⌫, appelée « gomme » dans ce parcours : cliquer dessus, puis sur l'objet ; ++esc++ pour reprendre la souris normale), ajouter une note |
| 2 | Espace de travail | Le plan où l'on pose les appareils |
| 3 | Familles d'appareils | Routeurs, switchs, hubs, terminaux (*End Devices*), câbles (l'**éclair**) |
| 4 | Modèles | Les appareils de la famille choisie |
| 5 | **Realtime / Simulation** | Temps réel, ou avance pas à pas |

## 3. Relier deux PC

### 3.1 Poser et câbler

1. 🧰 Dans les familles, cliquer sur **End Devices** (l'icône d'ordinateur), puis sur **PC**, puis sur l'espace de travail. Recommencer pour un second PC. Ils s'appellent `PC0` et `PC1`.
2. 🧰 Cliquer sur l'éclair (**Connections**), puis sur le câble **Copper Cross-Over** (trait noir en pointillés).
3. 🧰 Cliquer sur le premier PC et choisir **FastEthernet0**, puis sur le second PC et choisir **FastEthernet0**.

Deux petits triangles **verts** apparaissent aux extrémités du câble : la liaison est active.

!!! question "Câble droit ou croisé ?"
    - **Droit** (*Copper Straight-Through*, trait plein) : entre deux appareils de **familles différentes**, comme PC ↔ switch ou switch ↔ routeur.
    - **Croisé** (*Copper Cross-Over*, pointillés) : entre deux appareils de **même famille**, comme PC ↔ PC, switch ↔ switch, routeur ↔ routeur, et aussi PC ↔ routeur.

    La plupart des équipements récents s'adaptent seuls (fonction *Auto-MDIX*), et Packet Tracer aussi avec les switchs `2960` et les routeurs `2911`. Seule exception ici : entre **deux PC**, un câble droit laisse les voyants **rouges**. Choisir le bon câble reste une bonne habitude, car du matériel ancien peut l'exiger.

### 3.2 Donner une adresse IP

1. 🖥️ Cliquer sur `PC0`, ouvrir l'onglet **Desktop**, puis **IP Configuration**.
2. Vérifier que **Static** est coché, puis remplir :

    | Champ | `PC0` | `PC1` |
    |---|---|---|
    | IPv4 Address | `192.168.1.10` | `192.168.1.20` |
    | Subnet Mask | `255.255.255.0` | `255.255.255.0` |
    | Default Gateway | laisser vide | laisser vide |

3. Fermer la fenêtre : il n'y a pas de bouton « Enregistrer », la saisie est prise en compte tout de suite.
4. Faire la même chose sur `PC1`.

![Fenêtre IP Configuration d'un PC avec l'adresse et le masque](images/03-ip-configuration.png){ loading=lazy }
/// caption
Desktop > IP Configuration : l'adresse, le masque et la passerelle du PC
///

### 3.3 Le premier ping

Le **ping** envoie un petit message et attend la réponse. C'est l'outil le plus utilisé en réseau : « tu m'entends ? — oui ! »

🖥️ Sur `PC0`, onglet **Desktop > Command Prompt**, taper :

```text
ping 192.168.1.20
```

Résultat attendu :

```text
Pinging 192.168.1.20 with 32 bytes of data:

Reply from 192.168.1.20: bytes=32 time<1ms TTL=128
Reply from 192.168.1.20: bytes=32 time<1ms TTL=128
Reply from 192.168.1.20: bytes=32 time<1ms TTL=128
Reply from 192.168.1.20: bytes=32 time<1ms TTL=128

Ping statistics for 192.168.1.20:
    Packets: Sent = 4, Received = 4, Lost = 0 (0% loss),
```

Chaque ligne `Reply from` est une réponse : 32 octets reçus, en moins d'une milliseconde. Le `TTL` est expliqué dans la [partie 6](06-relier-deux-reseaux-routeur.md). Le bilan compte les messages envoyés, reçus et perdus.

!!! failure "Si le ping ne répond pas"
    - Triangles **rouges** : mauvais câble ou mauvais port. Supprimer le câble avec la gomme et recommencer.
    - `Request timed out` : relire les deux adresses et les deux masques. Une faute de frappe est la cause la plus fréquente.
    - Fenêtre **IP Configuration** vide : l'adresse a été saisie sur l'autre PC.

🧰 Enregistrer le travail : **File > Save As**. Le fichier porte l'extension `.pkt`.

## 4. Un hub et un switch face à face

### 4.1 Ouvrir la maquette

Télécharger [`03-hub-et-switch.pkt`](fichiers/03-hub-et-switch.pkt) et l'ouvrir avec **File > Open**. Elle contient deux réseaux séparés, déjà câblés et adressés :

| À gauche : `HUB1` | À droite : `SW1` (switch 2960) |
|---|---|
| `PC1` : `192.168.1.11` | `PC5` : `192.168.2.11` |
| `PC2` : `192.168.1.12` | `PC6` : `192.168.2.12` |
| `PC3` : `192.168.1.13` | `PC7` : `192.168.2.13` |
| `PC4` : `192.168.1.14` | `PC8` : `192.168.2.14` |

![Maquette avec un hub et quatre PC à gauche, un switch et quatre PC à droite](images/03-maquette-hub-switch.png){ loading=lazy }
/// caption
Quatre PC derrière un hub, quatre PC derrière un switch
///

??? note "Monter la maquette à la main"
    - Famille **Network Devices > Hubs** : un `Hub-PT`. Relier les quatre PC aux ports **FastEthernet0** à **FastEthernet3** du hub, avec des câbles droits.
    - Famille **Network Devices > Switches** : un `2960`. Relier les quatre autres PC aux ports **FastEthernet0/1** à **FastEthernet0/4**, avec des câbles droits.
    - Donner les adresses du tableau, avec le masque `255.255.255.0`.

!!! info "Les voyants orange du switch"
    Quand on branche un câble sur un switch, le voyant reste **orange** environ 30 secondes avant de passer au vert. Le switch vérifie qu'il n'y a pas de boucle ; c'est expliqué dans la [partie 11](11-boucles-spanning-tree.md). Pour aller plus vite, cliquer sur le bouton **Fast Forward Time** (double flèche, en bas à gauche).

### 4.2 Préparer les tables

Faire d'abord un ping normal dans chaque réseau. Les PC et le switch se connaissent ensuite.

🖥️ Sur `PC1` : `ping 192.168.1.13` · 🖥️ Sur `PC5` : `ping 192.168.2.13`

### 4.3 Regarder passer les messages avec le hub

1. 🧰 En bas à droite, cliquer sur **Simulation**. Le panneau de simulation s'ouvre.
2. 🧰 Cliquer sur **Show All/None** pour tout décocher, puis sur **Edit Filters** et cocher seulement **ICMP** (le protocole du ping), dans l'onglet **IPv4**. Contrôle : la zone **Visible Events** n'affiche plus que `ICMP`. Un ping envoie quatre messages à la suite : observer le premier aller-retour suffit.
3. 🖥️ Sur `PC1`, taper `ping 192.168.1.13`. Rien ne bouge : en mode Simulation, le temps est arrêté.
4. 🧰 Cliquer sur le bouton **avancer d'un pas** (▶| ) et observer. Une enveloppe part de `PC1` vers `HUB1`.
5. 🧰 Avancer encore : le hub envoie **trois** enveloppes, vers `PC2`, `PC3` **et** `PC4`.

![Simulation : le hub envoie l'enveloppe à PC2, PC3 et PC4](images/03-simulation-hub.png){ loading=lazy }
/// caption
Le hub répète le message partout : trois enveloppes pour un seul destinataire
///

`PC2` et `PC4` affichent une croix : le message n'était pas pour eux, ils le jettent. Mais **ils l'ont reçu**.

### 4.4 La même chose avec le switch

1. 🧰 Repasser en **Realtime** quelques secondes, le temps que le ping de `PC1` se termine, puis revenir en **Simulation**.
2. 🖥️ Sur `PC5`, taper `ping 192.168.2.13`.
3. 🧰 Avancer pas à pas.

![Simulation : le switch envoie l'enveloppe à PC7 seulement](images/03-simulation-switch.png){ loading=lazy }
/// caption
Le switch livre au seul port de PC7
///

Le switch envoie **une seule** enveloppe, vers `PC7`. `PC6` et `PC8` ne savent même pas que cet échange a eu lieu.

🧰 Cliquer sur une enveloppe : la fenêtre **PDU Information** montre les couches OSI traversées. Sur le switch, la fenêtre s'arrête à la **couche 2**. Sur un PC, elle monte jusqu'à la couche 3.

🧰 Revenir en mode **Realtime** avant de continuer.

!!! success "Vérifier son travail"
    - [ ] `PC1` joint `PC3`, et `PC5` joint `PC7`.
    - [ ] Avec le hub, trois enveloppes sortent. Avec le switch, une seule.
    - [ ] Je sais revenir de **Simulation** à **Realtime**.

## 5. Exercices

### Exercice 1 : et si les deux PC ne sont pas dans le même réseau ?

Reprendre les deux PC de la section 3. Donner à `PC1` l'adresse `192.168.2.20` au lieu de `192.168.1.20`. Le câble et les voyants sont bons. Le ping marche-t-il ?

??? success "Réponse"
    Non : `Request timed out`. `PC0` voit que `192.168.2.20` n'est pas dans son réseau. Il voudrait passer par une passerelle, mais il n'en a pas. **Un câble qui marche ne suffit pas : il faut aussi un plan d'adressage juste.** Remettre l'adresse d'origine avant de continuer.

### Exercice 2 : la diffusion

Sur la maquette hub/switch, en mode Simulation avec seulement **ARP** coché : sur `PC5`, taper `arp -d` (oublier les adresses MAC apprises), puis `ping 192.168.2.13`. Combien d'enveloppes sortent du switch pour la première requête ? Pourquoi ?

??? success "Réponse"
    **Trois.** Après `arp -d`, `PC5` a oublié l'adresse MAC de `PC7`. Il la demande à **tout le monde** : c'est une diffusion, à l'adresse MAC `FFFF.FFFF.FFFF`. Un switch transmet une diffusion sur tous ses ports, sauf celui par lequel elle est entrée. La réponse, elle, revient par un seul port.

### Exercice 3 : écouter ses voisins

Une personne mal intentionnée est installée sur `PC2`, avec un logiciel de capture. Que peut-elle lire des échanges entre `PC1` et `PC3` ? Et sur `PC6`, des échanges entre `PC5` et `PC7` ?

??? success "Réponse"
    Derrière le hub, **tout** : chaque trame lui parvient. Derrière le switch, seulement les diffusions et les trames inondées au tout début. Un switch n'est pas pour autant une protection suffisante : des attaques savent le tromper. Le chiffrement (HTTPS, SSH) reste indispensable.

## 6. Questions de révision

1. Quel câble faut-il entre un PC et un switch ? Entre deux switchs ?
2. À quoi sert le mode **Simulation** ?
3. Pourquoi le voyant d'un switch reste-t-il orange une trentaine de secondes ?
4. Que signifie `Request timed out` ?
5. Un fichier `.pkt` refuse de s'ouvrir. Quelle est la première chose à vérifier ?

??? success "Corrigé"
    1. Un câble droit entre PC et switch, un câble croisé entre deux switchs.
    2. À arrêter le temps et à faire avancer les messages un pas après l'autre, pour voir par où ils passent.
    3. Il vérifie que ce nouveau lien ne crée pas de boucle, grâce au protocole Spanning Tree.
    4. Le PC a envoyé la demande, ou essayé, et n'a reçu **aucune réponse** dans le délai. Cela ne dit pas où est la panne.
    5. La version de Packet Tracer : elle doit être au moins aussi récente que celle qui a créé le fichier.

---

## Ressources

- [Cisco Networking Academy : Packet Tracer](https://www.netacad.com/cisco-packet-tracer) — le téléchargement et les cours d'introduction gratuits

Partie précédente : [2. Adresse IP et masque](02-adresse-ip-et-masque.md) · Partie suivante : [4. Voir un switch apprendre](04-voir-un-switch-apprendre.md)

*[ICMP]: Internet Control Message Protocol : le protocole utilisé par ping
*[ARP]: Address Resolution Protocol : trouve l'adresse MAC qui correspond à une adresse IP
*[PDU]: Protocol Data Unit : nom général d'un message, quelle que soit la couche
