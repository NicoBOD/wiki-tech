---
title: "Hub, switch, routeur : comprendre le rôle des équipements réseau"
description: "Cours pour débutants : à quoi servent le hub, le switch, le routeur, le switch de niveau 3, le point d'accès et le pare-feu, et comment une trame et un paquet voyagent."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - switch
  - routeur
  - modele-osi
  - cours
difficulty: débutant
os: Tous
status: publié
---

# Comprendre le rôle des équipements réseau

!!! abstract "Résumé"
    Un **switch** relie des machines **d'un même réseau**. Un **routeur** relie **des réseaux différents**. Tout le reste du parcours découle de ces deux phrases.

    Ce cours explique pourquoi il faut ces deux équipements, ce que chacun regarde pour prendre sa décision (adresse MAC ou adresse IP), et ce qui se passe, étape par étape, quand un ordinateur envoie un message à un autre.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant |
| Type | Cours |
| Place dans le parcours | Partie 1 sur 15 du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

## 1. De quoi un réseau est-il fait ?

Un **réseau informatique** est un ensemble de machines reliées entre elles pour échanger des données. On y trouve deux familles d'appareils :

- les **équipements terminaux** (*end devices*) : PC, serveurs, imprimantes, téléphones, caméras. Ils **produisent** ou **consomment** les données ;
- les **équipements intermédiaires** : hub, switch, routeur, point d'accès Wi-Fi, pare-feu. Ils **transportent** les données des autres.

Pour être joint, un appareil a besoin d'adresses. Il en utilise deux, et la différence entre les deux est la clé de ce cours.

| | Adresse MAC | Adresse IP |
|---|---|---|
| Exemple | `00E0.F760.B745` ou `00:E0:F7:60:B7:45` | `192.168.10.11` |
| Taille | 48 bits, écrits en 12 chiffres hexadécimaux | 32 bits (IPv4), écrits en 4 nombres de 0 à 255 |
| Qui la donne ? | Le fabricant de la carte réseau | L'administrateur, ou un serveur DHCP |
| Comparaison | Le **nom sur la boîte aux lettres** | L'**adresse postale complète** (ville, rue, numéro) |
| Portée | Utile **seulement sur le réseau local** | Utile **d'un réseau à l'autre** |
| Qui s'en sert ? | Le **switch** | Le **routeur** |

Un **bit** est la plus petite information possible : 0 ou 1. L'écriture **hexadécimale** compte avec seize signes, de `0` à `9` puis de `A` à `F`. C'est pourquoi une adresse MAC contient des lettres.

!!! info "Une adresse MAC peut-elle changer ?"
    Elle est attribuée à la fabrication, mais le système d'exploitation peut en **présenter une autre**. Les téléphones le font d'ailleurs souvent sur le Wi-Fi, pour protéger la vie privée. Une adresse MAC n'est donc **pas une preuve d'identité** : il faudra s'en souvenir dans la partie sur la [sécurité des ports](12-securiser-les-ports.md).

!!! question "Pourquoi deux adresses et pas une seule ?"
    Avec l'adresse MAC seule, chaque équipement d'Internet devrait connaître la position de milliards de cartes réseau rangées au hasard. L'adresse IP est **organisée** : son début désigne un réseau, comme un code postal désigne une ville. Un routeur n'a donc pas besoin de connaître chaque machine, seulement chaque **réseau**. Et une fois arrivé dans le bon réseau, il faut bien désigner **une carte précise** sur le câble : c'est le travail de l'adresse MAC.

## 2. Le modèle OSI, pour savoir qui fait quoi

Le **modèle OSI** découpe la communication en sept couches. Chaque couche a une seule mission et s'appuie sur celle du dessous. Il ne sert pas à configurer un équipement : il sert à **situer un problème** et à parler le même langage entre techniciens.

Deux mots de vocabulaire. Un **protocole** est un ensemble de règles communes pour dialoguer : IP, TCP, ARP… « Couche 2 », « niveau 2 » et « L2 » (*layer 2*) veulent dire la même chose.

![Les sept couches du modèle OSI, avec le hub en couche 1, le switch en couche 2 et le routeur en couche 3](images/schema-modele-osi.svg){ loading=lazy }
/// caption
Les sept couches du modèle OSI. Ce parcours se passe surtout dans les couches 1, 2 et 3.
///

Pour ce parcours, trois lignes suffisent :

- **couche 1, physique** : le câble, la prise, le signal. Le **hub** travaille ici ;
- **couche 2, liaison de données** : les adresses MAC, sur un réseau local. Le **switch** travaille ici ;
- **couche 3, réseau** : les adresses IP, d'un réseau à l'autre. Le **routeur** travaille ici.

!!! tip "OSI ou TCP/IP ?"
    Dans la pratique, Internet suit le modèle **TCP/IP**, qui regroupe ces couches en quatre : *accès réseau* (1 et 2), *internet* (3), *transport* (4) et *application* (5, 6 et 7). Les techniciens gardent pourtant les numéros OSI : un « switch de niveau 2 » ou un « problème de couche 1 » font toujours référence au modèle OSI.

### 2.1 L'encapsulation : des enveloppes dans des enveloppes

Quand un programme envoie des données, chaque couche ajoute **sa propre enveloppe** avec ses adresses.

![Encapsulation : les données sont placées dans un segment, le segment dans un paquet, le paquet dans une trame](images/schema-encapsulation.svg){ loading=lazy }
/// caption
Le nom du message change à chaque couche : segment, puis paquet, puis trame
///

Le **FCS**, à la fin de la trame, est une somme de contrôle : si elle est fausse à l'arrivée, la trame est abîmée et jetée.

| Couche | Nom du message | Adresses écrites sur l'enveloppe |
|---|---|---|
| 4 | **Segment** (TCP) ou datagramme (UDP) | Port source, port destination |
| 3 | **Paquet** | IP source, IP destination |
| 2 | **Trame** | MAC source, MAC destination |
| 1 | Bits | Aucune : c'est un signal |

!!! warning "Le mot « port » a deux sens"
    - **Port physique** : la prise où l'on branche le câble, comme `Fa0/1`. C'est celui du switch.
    - **Numéro de port** (couche 4) : un nombre qui désigne un **programme** dans la machine. L'adresse IP mène à l'immeuble, le numéro de port indique l'appartement. Un site web répond sur le port 80 (HTTP) ou 443 (HTTPS), SSH sur le port 22.

    **TCP** vérifie que tout est arrivé et renvoie ce qui manque (web, SSH). **UDP** envoie sans vérifier, ce qui est plus léger (voix, DHCP).

Un **switch** lit l'enveloppe extérieure (la trame) et ne l'ouvre pas. Un **routeur** ouvre la trame, lit le paquet, puis le remet dans une **nouvelle trame**. C'est la vraie différence entre les deux.

## 3. Le hub : il répète tout

Le **hub** (concentrateur) est une multiprise réseau. Le signal qui entre par un port ressort par **tous les autres**. Il ne lit aucune adresse et ne garde rien en mémoire.

Conséquences :

- **tout le monde reçoit tout** : chaque PC doit trier ce qui lui est destiné, et n'importe qui peut écouter les échanges des autres ;
- **un seul appareil peut parler à la fois** : si deux PC émettent en même temps, les signaux se mélangent. C'est une **collision**, et il faut recommencer ;
- **le débit est partagé** : un hub à 100 Mbit/s avec dix PC offre 100 Mbit/s **pour les dix**, pas pour chacun.

Le hub n'est plus installé aujourd'hui. On l'étudie parce qu'il montre, par contraste, tout ce que fait un switch.

## 4. Le switch : il livre au bon port

Le **switch** (commutateur) ressemble à un hub, mais il **réfléchit**. Il tient une **table d'adresses MAC**, aussi appelée table CAM, qui répond à une seule question : *derrière quel port se trouve cette adresse MAC ?*

Chaque port a un nom. `Fa0/1` se lit *FastEthernet* 0/1 (100 Mbit/s) et `Gi0/1` *GigabitEthernet* 0/1 (1 Gbit/s). Le dernier nombre est le numéro de la prise ; le `0` désigne le bloc de ports. Certains affichages écrivent `Gig0/1` : c'est le même port.

Il la remplit **tout seul**, avec deux règles :

1. **Apprendre** avec l'adresse MAC **source** : « cette trame vient de AA et elle est entrée par le port Fa0/1, donc AA est derrière Fa0/1 » ;
2. **Livrer** avec l'adresse MAC **destination** :
    - adresse connue : la trame sort par **ce port seulement** ;
    - adresse inconnue : la trame sort par **tous les ports sauf celui d'entrée**. C'est l'**inondation** (*flooding*) ;
    - adresse de diffusion `FFFF.FFFF.FFFF` : la trame sort aussi partout, exprès.

![Trois étapes : table vide, apprentissage de PC1 et inondation, puis livraison directe de la réponse](images/schema-apprentissage-mac.svg){ loading=lazy }
/// caption
Un switch apprend avec l'adresse source et livre avec l'adresse de destination
///

Chaque entrée est **oubliée** après un temps sans trafic, 5 minutes par défaut sur les switchs Cisco. La table reste ainsi juste quand on déplace un PC.

!!! warning "Table MAC et table ARP : ne pas les confondre"
    - La **table MAC** est dans le **switch** : adresse MAC → **port**.
    - La **table ARP** est dans les **PC, serveurs et routeurs** : adresse IP → **adresse MAC**.

    Un switch n'a pas besoin de table ARP pour transmettre les trames des autres.

### 4.1 Ce qu'un switch apporte par rapport à un hub

| | Hub | Switch |
|---|---|---|
| Couche OSI | 1 | 2 |
| Décision | Aucune | Selon l'adresse MAC de destination |
| Qui reçoit une trame destinée à un seul PC ? | Tout le monde | Le destinataire, sauf la première fois |
| Émettre et recevoir en même temps (*full-duplex*) | Non | Oui |
| Collisions | Fréquentes | Aucune en full-duplex |
| Débit | Partagé entre tous | Disponible sur chaque port |
| Écouter les échanges des voisins | Facile | Difficile |

### 4.2 Switch administrable ou non

Un switch **non administrable** fonctionne dès qu'on le branche, mais ne se règle pas. Un switch **administrable** (*manageable*) a une ligne de commande ou une page web. On peut y créer des VLAN, couper un port, limiter les appareils autorisés, consulter les statistiques. C'est celui qu'on trouve en entreprise.

!!! question "Un switch de niveau 2 a-t-il besoin d'une adresse IP ?"
    **Pour transmettre les trames, non.** Il fonctionne parfaitement sans. **Pour être administré à distance, oui** : on lui donne alors une adresse IP de gestion, qui sert uniquement à se connecter dessus en SSH. C'est ce que fait la [partie 5](05-configurer-un-switch.md).

## 5. Le routeur : il relie des réseaux

Un **routeur** possède plusieurs **interfaces** : ce sont ses prises réseau, avec chacune sa propre adresse IP. **Chacune est dans un réseau différent**. Quand un paquet arrive, il lit l'adresse IP de destination et consulte sa **table de routage** : *pour atteindre ce réseau, par quelle sortie passer ?*

S'il connaît le réseau, il envoie le paquet par la bonne interface. S'il ne le connaît pas et n'a pas de route par défaut, il **jette** le paquet et prévient l'expéditeur.

Les différences avec un switch :

| | Switch | Routeur |
|---|---|---|
| Question posée | Derrière quel **port** est cette **MAC** ? | Par où passe-t-on pour ce **réseau IP** ? |
| Sa table | Table MAC, remplie **toute seule** | Table de routage : réseaux branchés dessus, puis routes ajoutées par l'administrateur ou par un protocole |
| Destination inconnue | Il envoie **partout** | Il **jette** |
| Diffusion (*broadcast*) | Il la **propage** | Il la **bloque** |
| Ports au démarrage (Cisco) | **Allumés** | **Éteints**, à activer un par un |
| Nombre de ports | Beaucoup (24, 48) | Peu (2 à 4) |

### 5.1 La passerelle par défaut

Un PC sait parler directement aux machines **de son réseau**. Pour toutes les autres, il confie le message à une adresse unique : sa **passerelle par défaut** (*default gateway*). C'est l'adresse IP du routeur **sur le réseau du PC**.

Comparaison : pour parler à un collègue du même bureau, on se retourne. Pour écrire à une autre ville, on dépose la lettre au bureau de poste. La passerelle est ce bureau de poste.

### 5.2 Le trajet complet d'un message

PC1 (`192.168.10.11`) envoie un message à PC3 (`192.168.20.11`), dans un autre réseau.

![Trajet du paquet : les adresses IP restent identiques, les adresses MAC sont réécrites par le routeur](images/schema-trajet-paquet.svg){ loading=lazy }
/// caption
Le routeur ouvre la première trame et en fabrique une nouvelle
///

1. PC1 compare l'adresse de PC3 à son propre réseau : ce n'est **pas** le même. Il faut donc passer par la passerelle `192.168.10.254`.
2. PC1 connaît l'**IP** de la passerelle, mais pas son adresse **MAC**. Il crie sur le réseau : « Qui a `192.168.10.254` ? ». C'est une requête **ARP**, envoyée en diffusion.
3. Le routeur R1 répond avec sa MAC. PC1 la note dans sa table ARP.
4. PC1 fabrique la trame : MAC de destination = **celle de R1**, IP de destination = **celle de PC3**.
5. SW1 lit la MAC de destination et livre la trame au port du routeur.
6. R1 ouvre la trame, lit l'IP de destination, consulte sa table de routage : `192.168.20.0/24` est derrière son autre interface.
7. R1 cherche la MAC de PC3 (encore une requête ARP, de l'autre côté), fabrique une **nouvelle trame** et l'envoie.
8. SW2 livre la trame à PC3. La réponse fera le chemin inverse, avec les mêmes étapes.

!!! success "La phrase à retenir"
    **Du départ à l'arrivée, les adresses IP ne changent pas. Les adresses MAC changent à chaque routeur traversé.** (La seule exception, le NAT, est l'objet de la [partie 13](13-sortir-vers-internet-nat.md).)

## 6. Domaines de collision et domaines de diffusion

Ces deux expressions reviennent souvent en entretien et en examen.

- Un **domaine de collision** est une zone où deux appareils ne peuvent pas parler en même temps.
- Un **domaine de diffusion** (*broadcast domain*) est une zone où un message envoyé « à tout le monde » est reçu par tous.

![Un routeur sépare deux domaines de diffusion ; le hub forme un seul domaine de collision](images/schema-domaines.svg){ loading=lazy }
/// caption
Le switch découpe les domaines de collision, le routeur découpe les domaines de diffusion
///

| Équipement | Domaines de collision | Domaines de diffusion |
|---|---|---|
| Hub | **Un seul** pour tous les ports | Un seul |
| Switch | **Un par port** | Un seul (sauf avec des VLAN) |
| Routeur | Un par port | **Un par port** |

!!! question "Pourquoi limiter les diffusions ?"
    Chaque diffusion est reçue et traitée par **toutes** les machines du domaine. Avec 20 PC, personne ne le remarque. Avec 1 000 PC dans le même réseau, le bruit de fond devient gênant, et une panne ou une attaque touche tout le monde d'un coup. On découpe donc en plusieurs réseaux, avec des routeurs ou avec des [VLAN](08-vlan-et-trunk.md).

## 7. Le switch de niveau 3 : deux métiers dans un boîtier

Un **switch de niveau 3** (*multilayer switch*) a beaucoup de ports comme un switch, et sait router entre plusieurs réseaux comme un routeur. Le routage y est fait par des **puces spécialisées**, donc très vite.

| | Switch de niveau 2 | Switch de niveau 3 | Routeur |
|---|---|---|---|
| Relier des PC d'un même réseau | Oui | Oui | Ce n'est pas son rôle |
| Router entre réseaux internes | Non | **Oui, très vite** | Oui |
| Relier l'entreprise à Internet (NAT, VPN, liaisons opérateur) | Non | Rarement, selon les modèles | **Oui** |
| Nombre de ports | Élevé | Élevé | Faible |
| Place habituelle | Près des postes de travail | Au cœur du réseau de l'entreprise | En bordure, vers l'extérieur |

La [partie 10](10-switch-niveau-3-relais-dhcp.md) en configure un.

## 8. Les autres équipements à connaître

| Équipement | Son rôle en une phrase | À ne pas confondre avec |
|---|---|---|
| **Point d'accès Wi-Fi** | Relie les appareils sans fil au réseau câblé ; c'est un « switch sans fil » de couche 2 | Un routeur : le point d'accès ne crée pas de nouveau réseau |
| **Pare-feu** (*firewall*) | Autorise ou bloque le trafic selon des règles ; il route aussi, le plus souvent | Un routeur simple, qui laisse tout passer par défaut |
| **Modem / ONT** | Transforme le signal de l'opérateur (fibre, câble, téléphone) en signal Ethernet | Le routeur placé juste derrière |
| **Pont** (*bridge*) | L'ancêtre du switch, avec deux ports | — |
| **Répéteur** | Régénère un signal affaibli | — |

!!! example "Et la box de la maison ?"
    Une box Internet réunit **quatre ou cinq équipements** dans un seul boîtier : un modem ou une prise fibre, un **routeur** (avec NAT), un petit **switch** (les prises jaunes à l'arrière), un **point d'accès Wi-Fi** et un pare-feu simple. C'est aussi un serveur DHCP. En entreprise, ces rôles sont séparés, pour la puissance, la sécurité et le dépannage.

## 9. Le résumé en une image

![Hub : il répète tout. Switch : il livre au bon port. Routeur : il relie des réseaux.](images/schema-roles-equipements.svg){ loading=lazy }
/// caption
Les trois rôles, côte à côte
///

### La partie en une carte

Refermer la page et redire à voix haute chaque branche, puis vérifier ici.

![Carte mentale : hub, switch, routeur, switch de niveau 3, adresse MAC, adresse IP](images/carte-roles.svg){ loading=lazy }
/// caption
Carte mentale de la partie
///

## 10. S'entraîner

### Exercice 1 : quel équipement ?

Pour chaque besoin, choisir **hub, switch de niveau 2, switch de niveau 3, routeur, point d'accès ou pare-feu**, et dire pourquoi.

1. Relier 30 PC d'un même service, dans le même réseau.
2. Relier le réseau `192.168.10.0/24` au réseau `192.168.20.0/24` dans une petite agence.
3. Donner un accès réseau aux ordinateurs portables d'une salle de réunion, sans câble.
4. Faire communiquer très vite les 12 réseaux internes d'un grand bâtiment.
5. Interdire au réseau des visiteurs de joindre les serveurs.
6. Relier l'entreprise à son opérateur Internet.

??? success "Réponse"
    1. **Switch de niveau 2** : même réseau, beaucoup de ports.
    2. **Routeur** : il faut passer d'un réseau à l'autre, avec peu de ports.
    3. **Point d'accès** : il prolonge le réseau câblé sans fil.
    4. **Switch de niveau 3** : du routage interne, rapide, entre de nombreux réseaux.
    5. **Pare-feu** : il s'agit de filtrer. Un routeur ou un switch de niveau 3 avec des listes de contrôle d'accès (ACL) peut aussi le faire, de façon plus simple.
    6. **Routeur**, ou pare-feu jouant aussi le rôle de routeur : c'est le lien entre le réseau interne et l'extérieur.

### Exercice 2 : compter les domaines

Un routeur a deux interfaces utilisées. Derrière la première, un switch relie 5 PC. Derrière la seconde, un hub relie 4 PC. Combien y a-t-il de domaines de diffusion ? De domaines de collision ?

??? success "Réponse"
    - **Domaines de diffusion : 2**, un par interface du routeur.
    - **Domaines de collision : 7.** Côté switch, un par câble : 5 PC + le câble vers le routeur = 6. Côté hub, un seul pour tout le hub, câble du routeur compris = 1.

### Exercice 3 : remplir une table MAC à la main

Un switch vient de démarrer. PC1 (MAC AA) est sur Fa0/1, PC2 (BB) sur Fa0/2, PC3 (CC) sur Fa0/3. Dans l'ordre : AA écrit à BB, BB répond à AA, CC écrit à AA. Pour chaque trame, dire par quels ports elle **sort** et ce que contient la table **ensuite**.

??? success "Réponse"
    | Trame | Sort par | Table ensuite |
    |---|---|---|
    | AA → BB | Fa0/2 **et** Fa0/3 : BB est inconnu, inondation | AA→Fa0/1 |
    | BB → AA | Fa0/1 seulement : AA est connu | AA→Fa0/1, BB→Fa0/2 |
    | CC → AA | Fa0/1 seulement | AA→Fa0/1, BB→Fa0/2, CC→Fa0/3 |

    Le switch apprend toujours avec la **source** : c'est pourquoi il connaît CC dès que CC a parlé, même si personne ne lui a écrit.

## 11. Questions de révision

1. Quelle adresse un switch de niveau 2 lit-il pour livrer une trame ? Et un routeur pour transmettre un paquet ?
2. Que fait un switch quand il ne connaît pas l'adresse MAC de destination ? Et un routeur quand il ne connaît pas le réseau de destination ?
3. PC1 envoie un message à un serveur situé dans un autre réseau. Quelle adresse MAC de destination écrit-il dans la trame ?
4. Pourquoi dit-on qu'un routeur « découpe les domaines de diffusion » ?
5. Un collègue affirme : « le switch a une table ARP ». Que lui répondre ?
6. Citer trois rôles différents réunis dans une box Internet.

??? success "Corrigé"
    1. Le switch lit l'**adresse MAC de destination** (couche 2). Le routeur lit l'**adresse IP de destination** (couche 3).
    2. Le switch **inonde** : il envoie la trame par tous les ports sauf celui d'entrée, et le destinataire répondra. Le routeur **jette** le paquet, sauf s'il a une route par défaut. Sans cette règle, des paquets perdus tourneraient partout dans Internet.
    3. Celle de sa **passerelle**, donc de l'interface du routeur située dans son réseau. L'adresse IP de destination reste celle du serveur.
    4. Parce qu'il ne transmet pas les diffusions d'une interface à l'autre. Un message « à tout le monde » s'arrête au routeur.
    5. Pour transmettre les trames, il utilise une **table MAC** (MAC → port). La table ARP (IP → MAC) se trouve dans les PC, les serveurs et les routeurs. Un switch administrable en a une aussi, mais seulement pour **ses propres** échanges, quand on l'administre à distance.
    6. Au choix : modem ou terminaison fibre, routeur, switch, point d'accès Wi-Fi, pare-feu, serveur DHCP.

---

## Ressources

- [Cisco : What Is a Network Switch vs. a Router?](https://www.cisco.com/c/en/us/solutions/small-business/resource-center/networking/network-switch-vs-router.html) — la comparaison officielle, en anglais
- [RFC 826](https://www.rfc-editor.org/rfc/rfc826) — la définition du protocole ARP
- [RFC 1812](https://www.rfc-editor.org/rfc/rfc1812) — ce qu'un routeur IPv4 doit savoir faire

Partie suivante : [2. Comprendre l'adresse IP et le masque](02-adresse-ip-et-masque.md)

*[MAC]: Media Access Control : adresse d'une carte réseau
*[ARP]: Address Resolution Protocol : trouve l'adresse MAC qui correspond à une adresse IP
*[OSI]: Open Systems Interconnection : modèle en sept couches
*[NAT]: Network Address Translation : traduction d'adresses
*[DHCP]: Dynamic Host Configuration Protocol : distribution automatique d'adresses IP
*[ONT]: Optical Network Terminal : boîtier qui termine la fibre chez le client
*[VPN]: Virtual Private Network : liaison chiffrée entre deux sites ou vers un poste
