---
title: "Switch et routeur : cours et travaux pratiques avec Cisco Packet Tracer"
description: "Parcours complet pour débuter en réseau : rôles du hub, du switch et du routeur, adresses IP, VLAN, trunk, routage, DHCP, NAT et dépannage, avec maquettes et corrigés."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - switch
  - routeur
  - vlan
  - routage
  - packet-tracer
  - cours
  - travaux-pratiques
difficulty: débutant
os: Cisco Packet Tracer 9.0
status: publié
---

<!-- ============================================================ -->
<!-- ⚠️ RAPPEL IMPORTANT :                                          -->
<!-- Pensez TOUJOURS à ajouter une entrée dans le fichier d'index  -->
<!-- (index.md) du dossier correspondant (ex: docs/cloud/index.md) -->
<!-- afin de référencer ce nouvel article et permettre aux         -->
<!-- visiteurs de le trouver et de cliquer dessus !                -->
<!-- ============================================================ -->

# Switch et routeur : cours et travaux pratiques

!!! abstract "Résumé"
    À quoi sert un switch ? À quoi sert un routeur ? Ce parcours y répond en partant de zéro, puis fait **construire, configurer et dépanner** de vrais réseaux d'entreprise dans le simulateur gratuit Cisco Packet Tracer.

    Il contient deux cours, des travaux pratiques guidés pas à pas, huit pannes à trouver seul et un défi final. Les TP fournissent une maquette de départ, les résultats attendus et un corrigé, et le plus souvent une aide « si ça ne marche pas » : le parcours se suit **en autonomie**.

| Propriété | Valeur |
|-----------|--------|
| Public | Débutants en réseau : aucune connaissance de Cisco n'est demandée |
| Version décrite | Cisco Packet Tracer 9.0 |
| Organisation | Travail individuel, sur un PC avec Packet Tracer et un compte Cisco gratuit |
| Dernière mise à jour | 2026-12-28 |

[:material-file-pdf-box: Télécharger le cours complet en PDF (151 pages · 1,8 Mo)](fichiers/switch-routeur.pdf){ .md-button .md-button--primary download="switch-routeur.pdf" }

*Support complet hors ligne : cours, travaux pratiques, schémas, cartes mentales et corrigés regroupés à la fin.*

![Hub : il répète tout. Switch : il livre au bon port. Routeur : il relie des réseaux.](images/schema-roles-equipements.svg){ loading=lazy }
/// caption
Les trois rôles que ce parcours apprend à distinguer
///

---

## Objectifs du parcours

À la fin du parcours, il est possible de :

- expliquer le rôle d'un hub, d'un switch, d'un routeur et d'un switch de niveau 3, et choisir le bon ;
- lire une adresse IP et un masque, et dire si deux machines sont voisines ;
- configurer un switch et un routeur Cisco, et les administrer à distance de façon chiffrée ;
- séparer un réseau avec des VLAN, puis faire communiquer ces VLAN ;
- écrire des routes statiques, une route par défaut et une route de secours ;
- distribuer les adresses avec DHCP et relier un réseau privé à Internet avec le NAT ;
- protéger un réseau contre les boucles et les appareils non autorisés ;
- trouver une panne avec méthode.

## Le parcours en une carte

![Carte mentale : comprendre, le switch, le routeur, les VLAN, aller plus loin, s'éprouver](images/carte-parcours.svg){ loading=lazy }
/// caption
Six étapes, de la théorie au défi final
///

## Plan du parcours

| Partie | Type | Contenu |
|---|---|---|
| **Comprendre** | | |
| [1. Comprendre les rôles](01-comprendre-les-roles.md) | Cours | Adresses MAC et IP, modèle OSI, hub, switch, routeur, trajet d'un message |
| [2. Adresse IP et masque](02-adresse-ip-et-masque.md) | Cours et exercices | Partie réseau, partie machine, voisins, découpage |
| **Le switch** | | |
| [3. Découvrir Packet Tracer](03-decouvrir-packet-tracer.md) | TP | Premier ping, hub et switch comparés message par message |
| [4. Voir un switch apprendre](04-voir-un-switch-apprendre.md) | TP | Table MAC, ARP, inondation, retrouver une machine |
| [5. Configurer un switch](05-configurer-un-switch.md) | TP | Ligne de commande, mots de passe, SSH, sauvegarde |
| **Le routeur** | | |
| [6. Relier deux réseaux](06-relier-deux-reseaux-routeur.md) | TP | Interfaces, passerelle, table de routage |
| [7. Routes statiques](07-routes-statiques.md) | TP | Trois sites, route de retour, route par défaut, secours |
| **Les VLAN** | | |
| [8. VLAN et trunk](08-vlan-et-trunk.md) | TP | Séparer les services, transporter les VLAN sur un câble |
| [9. Routage inter-VLAN](09-routage-inter-vlan.md) | TP | Sous-interfaces, serveur DHCP |
| [10. Switch de niveau 3](10-switch-niveau-3-relais-dhcp.md) | TP | Routage dans le switch, port routé, relais DHCP |
| **Aller plus loin** | | |
| [11. Boucles et Spanning Tree](11-boucles-spanning-tree.md) | TP | Lien de secours entre switchs, choix du switch racine |
| [12. Sécuriser les ports](12-securiser-les-ports.md) | TP | Appareils autorisés, prises éteintes, filtrage entre VLAN |
| [13. Sortir vers Internet](13-sortir-vers-internet-nat.md) | TP | NAT, PAT, publier un serveur |
| **S'éprouver** | | |
| [14. Pannes à trouver](14-pannes-a-trouver.md) | TP | Méthode de dépannage et huit maquettes en panne |
| [15. Défi final](15-defi-final.md) | TP | Construire seul le réseau de deux sites |

Les [annexes](annexes.md) rassemblent les commandes, le dépannage, le passage au vrai matériel et un glossaire.

!!! tip "Dans quel ordre avancer ?"
    Suivre l'ordre jusqu'à la partie 9 : chaque TP s'appuie sur le précédent. Les parties 10 à 13 sont indépendantes les unes des autres. Les parties 14 et 15 demandent seulement les parties 5 à 9.

## Comment travailler en autonomie

1. **Ouvrir la maquette de départ** de la partie, ou la monter avec les tableaux.
2. **Taper les commandes soi-même**, sans copier-coller : les fautes de frappe et leurs messages font partie de l'apprentissage.
3. **Comparer** avec le résultat attendu, à chaque étape. Ne pas continuer sur une étape qui a échoué.
4. En cas de blocage, dans cet ordre : l'encadré **« Si ça ne marche pas »**, le [tableau de dépannage](annexes.md#2-depannage), puis la **maquette corrigée**, à comparer avec la sienne.
5. Faire les **exercices** avant d'ouvrir les réponses.
6. **Sauvegarder** chaque équipement (`copy running-config startup-config`), puis le fichier (**File > Save As**, avec un nouveau nom).

### Les repères des TP

| Repère | Où faire l'action |
|:---:|---|
| 🖥️ | Sur un **PC** de la maquette : onglet **Desktop** |
| 🗄️ | Sur un **serveur** de la maquette |
| 🔀 | Sur un **switch** : onglet **CLI** |
| 🌐 | Sur un **routeur** : onglet **CLI** |
| 🧰 | Dans la fenêtre de **Packet Tracer** elle-même |

Dans les blocs de commandes, l'invite (`SW1#`, `C:\>`) est affichée seulement quand le résultat est montré avec la commande. **Elle ne se tape pas.**

## Adresses utilisées

La règle est la même dans tous les réseaux de l'entreprise : la passerelle termine par **`.254`** (seul l'Internet simulé de la partie 13 utilise `.1`), et le troisième nombre rappelle le numéro du VLAN.

| Réseau | Usage |
|---|---|
| `192.168.1.0/24` | Parties 3 à 5, 11 et 12 : un seul réseau (avec `192.168.2.0/24` dans la partie 3) |
| `192.168.10.0/24` | Bureaux, siège, VLAN 10 |
| `192.168.20.0/24` | Second réseau, VLAN 20 |
| `192.168.30.0/24` | Entrepôt ou serveurs, VLAN 30 |
| `192.168.40.0/24` | Boutique (partie 15) |
| `172.16.0.0/24` | Réseau distant (parties 10 et 14) |
| `192.168.99.0/24` | Administration des équipements, VLAN 99 |
| `10.0.x.x/30` | Liaisons entre routeurs |
| `203.0.113.0/30`, `198.51.100.0/24`, `198.18.0.0/24` | Internet simulé (partie 13) |

## Comptes et mots de passe

| Où | Compte | Mot de passe |
|---|---|---|
| Accès console et SSH des switchs | `adminlab` | `TutoReseau-Lab!` |
| Mode privilégié (`enable`) | — | `TutoReseau-Lab!` |

Ces comptes existent seulement après la partie 5 et dans le corrigé du défi (partie 15). Les autres équipements s'ouvrent **sans mot de passe**.

!!! warning "Mot de passe public"
    Il est écrit ici pour que chacun puisse suivre à l'identique. Ne jamais l'utiliser sur un vrai équipement.

## Les maquettes

Toutes les maquettes ont été enregistrées avec **Packet Tracer 9.0**. Une version plus ancienne ne peut pas les ouvrir.

| Partie | Départ | Corrigé |
|---|---|---|
| 3 | [Hub et switch](fichiers/03-hub-et-switch.pkt) | — |
| 4 et 5 | [Table MAC](fichiers/04-table-mac-depart.pkt) | [Switch configuré](fichiers/05-switch-configure.pkt) |
| 6 | [Deux réseaux](fichiers/06-routeur-depart.pkt) | [Corrigé](fichiers/06-routeur-corrige.pkt) |
| 7 | [Routeurs vierges](fichiers/07-routes-depart.pkt) · [Interfaces prêtes](fichiers/07-routes-interfaces-pretes.pkt) | [Corrigé](fichiers/07-routes-corrige.pkt) · [Avec secours](fichiers/07-routes-secours-corrige.pkt) |
| 8 | [VLAN](fichiers/08-vlan-depart.pkt) · [Avant le trunk](fichiers/08-vlan-sans-trunk.pkt) | [Corrigé](fichiers/08-vlan-corrige.pkt) |
| 9 | [Inter-VLAN](fichiers/09-inter-vlan-depart.pkt) | [Corrigé](fichiers/09-inter-vlan-corrige.pkt) · [Avec DHCP](fichiers/09-inter-vlan-dhcp-corrige.pkt) |
| 10 | [Switch de niveau 3](fichiers/10-switch-l3-depart.pkt) · [Routage actif](fichiers/10-switch-l3-etape-routage.pkt) | [Corrigé](fichiers/10-switch-l3-corrige.pkt) |
| 11 | [Boucle](fichiers/11-boucle-depart.pkt) | [Corrigé](fichiers/11-boucle-corrige.pkt) |
| 12 | [Ports](fichiers/12-securite-ports-depart.pkt) | [Corrigé](fichiers/12-securite-ports-corrige.pkt) · [ACL](fichiers/12-acl-corrige.pkt) |
| 13 | [NAT](fichiers/13-nat-depart.pkt) | [Corrigé](fichiers/13-nat-corrige.pkt) |
| 14 | [Réseau sain](fichiers/14-reseau-sain.pkt), puis une maquette par panne | Dans la page |
| 15 | [Défi](fichiers/15-defi-depart.pkt) | [Corrigé](fichiers/15-defi-corrige.pkt) |

---

**Commencer par la [partie 1 : comprendre le rôle des équipements réseau](01-comprendre-les-roles.md).**

*[VLAN]: Virtual Local Area Network : réseau local virtuel
*[NAT]: Network Address Translation : traduction d'adresses
*[PAT]: Port Address Translation : NAT partagé entre plusieurs machines grâce aux ports
*[DHCP]: Dynamic Host Configuration Protocol : distribution automatique d'adresses IP
*[ACL]: Access Control List : liste de règles qui autorisent ou interdisent
