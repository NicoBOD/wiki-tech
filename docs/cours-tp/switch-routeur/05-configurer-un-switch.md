---
title: "TP : configurer un switch Cisco depuis zéro (nom, mots de passe, SSH)"
description: "Découvrir la ligne de commande Cisco IOS : modes, aide, nom, mots de passe, adresse d'administration, accès SSH et sauvegarde de la configuration d'un switch 2960."
date: 2026-12-28
author: Nicolas BODAINE
tags:
  - reseau
  - switch
  - cisco-ios
  - ssh
  - packet-tracer
  - travaux-pratiques
difficulty: débutant
os: Cisco Packet Tracer 9.0, switch Catalyst 2960
status: publié
---

# TP : configurer un switch

!!! abstract "Résumé"
    Un switch sorti du carton fonctionne, mais il n'a ni nom, ni mot de passe. N'importe qui peut brancher un câble et le modifier.

    Ce TP présente la **ligne de commande Cisco (IOS)** depuis zéro, puis donne au switch son nom, ses mots de passe, une adresse d'administration et un accès à distance chiffré.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant |
| Type | Travaux pratiques |
| Version décrite | Cisco Packet Tracer 9.0, switch Catalyst 2960 |
| Place dans le parcours | Partie 5 sur 15 du parcours [Switch et routeur](index.md) |
| Dernière mise à jour | 2026-12-28 |

---

## 1. La maquette

Reprendre celle de la [partie 4](04-voir-un-switch-apprendre.md) : [`04-table-mac-depart.pkt`](fichiers/04-table-mac-depart.pkt). Tout le travail se fait sur `SW1`.

![Deux switchs reliés entre eux, trois PC sur le premier, un PC sur le second](images/topologie-04.svg){ loading=lazy }
/// caption
La maquette ne change pas ; seul SW1 est configuré
///

| Élément | Valeur |
|---|---|
| Nom du switch | `SW1` |
| Adresse d'administration | `192.168.1.2`, masque `255.255.255.0` |
| Passerelle du switch | `192.168.1.254` |
| Compte d'administration | `adminlab` |
| Mot de passe (tous usages) | `TutoReseau-Lab!` |

!!! danger "Un mot de passe de lab reste dans le lab"
    Ce mot de passe est écrit sur une page publique. Il ne doit **jamais** servir sur un vrai équipement.

## 2. Se repérer dans la ligne de commande

🔀 Cliquer sur `SW1`, ouvrir l'onglet **CLI** et appuyer sur ++enter++.

Dans la vraie vie, cet onglet correspond à un PC relié au port **console** du switch par un câble série, avec un logiciel comme PuTTY. Voir l'[annexe sur le vrai matériel](annexes.md#3-passer-au-vrai-materiel).

### 2.1 Les modes

Cisco IOS range les commandes dans des **modes**. Une commande tapée dans le mauvais mode est en général refusée. Exception pratique : depuis un sous-mode, on peut ouvrir directement un autre sous-mode, par exemple taper `interface vlan 20` sans faire `exit`. Le texte affiché avant le curseur, l'**invite**, indique toujours le mode.

![Les quatre modes de Cisco IOS et les commandes pour passer de l'un à l'autre](images/schema-modes-ios.svg){ loading=lazy }
/// caption
enable et configure terminal pour descendre, exit et end pour remonter
///

| Invite | Mode | On y va avec |
|---|---|---|
| `Switch>` | Utilisateur : regarder un peu | (au démarrage) |
| `Switch#` | Privilégié : tout voir, sauvegarder, redémarrer | `enable` |
| `Switch(config)#` | Configuration globale : régler l'équipement | `configure terminal` |
| `Switch(config-if)#` | Configuration d'un port | `interface fastEthernet 0/1` |
| `Switch(config-line)#` | Configuration d'un accès (console, SSH) | `line console 0` |

Essayer l'aller-retour :

```text
Switch>enable
Switch#configure terminal
Switch(config)#interface fastEthernet 0/1
Switch(config-if)#exit
Switch(config)#end
Switch#
```

### 2.2 Les quatre aides à connaître par cœur

| Aide | Exemple | Effet |
|---|---|---|
| `?` | `show ?` | Liste ce qu'on peut écrire ensuite |
| ++tab++ | `conf` puis ++tab++ | Complète le mot |
| Abréviation | `conf t`, `int fa0/1`, `sh run` | Suffit si elle n'est pas ambiguë |
| ++arrow-up++ | | Rappelle la commande précédente |

Et **`no`** devant une commande l'annule : `no shutdown`, `no hostname`, `no ip address`.

### 2.3 Lire un message d'erreur

| Message | Signification | Que faire |
|---|---|---|
| `% Invalid input detected at '^' marker.` | Erreur à l'endroit du `^`, ou mauvais mode | Relire l'invite, puis utiliser `?` |
| `% Incomplete command.` | Il manque quelque chose à la fin | Retaper la commande suivie de ` ?` |
| `% Ambiguous command` | Abréviation trop courte | Écrire quelques lettres de plus |
| `Translating "xxx"...domain server` | Mot inconnu pris pour un nom de machine | Attendre, ou ++ctrl+shift+6++ ; `no ip domain-lookup` évite cela |

!!! info "Un `%` n'est pas toujours une erreur"
    Le switch écrit aussi ce qui lui arrive, parfois au milieu d'une frappe :

    ```text
    %SYS-5-CONFIG_I: Configured from console by console
    %LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/1, changed state to up
    ```

    Ce sont des **informations** : « la configuration a été modifiée », « ce port vient de s'allumer ». Une erreur, elle, suit aussitôt la commande et contient `Invalid`, `Incomplete` ou `Ambiguous`. Si un message coupe la saisie, continuer à taper : rien n'est perdu.

!!! tip "Taper une commande `show` sans quitter la configuration"
    `do` permet de lancer une commande du mode privilégié depuis n'importe quel mode de configuration : `SW1(config)#do show ip interface brief`.

## 3. Donner un nom et protéger les accès

🔀 Sur `SW1`. Les commandes sont données **sans l'invite** : taper chaque ligne, puis ++enter++.

Les blocs des sections 3 à 5 **s'enchaînent**. À partir de 3.2, chacun commence avec l'invite `SW1(config)#`. Si l'invite affiche `SW1#`, retaper d'abord `configure terminal`. Si elle affiche `SW1>`, taper `enable`, puis `configure terminal`.

### 3.1 Le nom

```text
enable
configure terminal
hostname SW1
no ip domain-lookup
```

L'invite devient `SW1(config)#`. La seconde commande évite l'attente de plusieurs secondes après une faute de frappe.

### 3.2 Les mots de passe

```text
enable secret TutoReseau-Lab!
username adminlab secret TutoReseau-Lab!
banner motd #Acces reserve aux administrateurs du lab.#
```

- `enable secret` protège le passage en mode privilégié ;
- `username … secret …` crée un compte ;
- `banner motd` affiche un avertissement à la connexion. Le `#` marque le début et la fin du message ; on évite les accents.

!!! warning "`secret`, jamais `password`"
    `enable password` existe encore, mais garde le mot de passe **en clair** dans la configuration. `secret` en garde une empreinte. Si les deux sont présents, c'est `secret` qui compte. La commande `service password-encryption` masque les mots de passe en clair restants, avec une méthode **réversible** : elle évite un regard par-dessus l'épaule, rien de plus.

### 3.3 L'accès par le port console

```text
line console 0
login local
logging synchronous
exec-timeout 10 0
exit
```

- `login local` demande un compte créé avec `username` ;
- `logging synchronous` empêche les messages du switch de couper la commande qu'on est en train d'écrire ;
- `exec-timeout 10 0` ferme la session après 10 minutes sans activité.

!!! info "Au prochain accès, le switch demande un compte"
    Après une fermeture de session ou un redémarrage, la console affiche `Username:` puis `Password:`. Taper `adminlab`, puis `TutoReseau-Lab!`. **Rien ne s'affiche pendant la saisie du mot de passe**, c'est normal. Ensuite seulement apparaît l'invite `SW1>`.

## 4. Donner une adresse au switch pour l'administrer

Un switch de niveau 2 n'a pas besoin d'adresse IP pour transmettre des trames. Elle sert à **se connecter dessus** depuis un PC. On ne la met pas sur un port, mais sur une interface virtuelle, `Vlan1`. Les VLAN sont expliqués dans la [partie 8](08-vlan-et-trunk.md). Pour l'instant, retenir ceci : tous les ports d'un switch neuf sont dans le VLAN 1. Une adresse posée sur `Vlan1` est donc joignable depuis n'importe lequel d'entre eux.

```text
interface vlan 1
ip address 192.168.1.2 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.1.254
```

`ip default-gateway` permettra au switch de répondre à un administrateur situé dans un autre réseau. Rien n'a encore l'adresse `192.168.1.254` dans cette maquette : ce n'est pas une erreur.

🖥️ Depuis `PC1` :

```text
C:\>ping 192.168.1.2

Request timed out.
Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
Reply from 192.168.1.2: bytes=32 time<1ms TTL=255
```

!!! info "Le premier ping se perd souvent, et c'est normal"
    Pendant que `PC1` cherche l'adresse MAC de `192.168.1.2` avec ARP, le premier message peut dépasser le délai. **Relancer le ping** : si les quatre réponses arrivent, tout va bien. Cette règle vaut pour tout le parcours.

## 5. Ouvrir un accès à distance chiffré (SSH)

**Telnet** envoie tout en clair, mot de passe compris. **SSH** chiffre l'échange. SSH a besoin d'un nom de machine, d'un nom de domaine et d'une paire de clés. La clé **privée** reste secrète dans le switch, la clé **publique** est donnée à tous. Avec la première, le switch **signe** ; avec la seconde, le PC **vérifie** qu'il parle au bon switch. Comparaison : un cachet que lui seul possède, mais que chacun sait reconnaître. Le nom complet, `SW1.lab.lan`, sert à nommer cette paire de clés.

```text
ip domain-name lab.lan
crypto key generate rsa
```

Le switch demande la taille de la clé. Répondre **`1024`** :

```text
The name for the keys will be: SW1.lab.lan
How many bits in the modulus [512]: 1024
% Generating 1024 bit RSA keys, keys will be non-exportable...[OK]
```

!!! note "Sur un vrai équipement : 2048 bits au minimum"
    Une clé de 1024 bits suffit ici, car le simulateur la calcule vite. Elle est trop faible en production. La valeur proposée par défaut, 512, ne permet même pas SSH version 2.

Puis :

```text
ip ssh version 2
line vty 0 15
login local
transport input ssh
exit
end
```

Les lignes **vty** sont les portes d'entrée à distance. `0 15` les règle toutes d'un coup, de la ligne 0 à la ligne 15 : seize connexions possibles en même temps. `transport input ssh` refuse Telnet.

🖥️ Depuis `PC1`, **Command Prompt** (l'option est la lettre **l** de *login*) :

```text
C:\>ssh -l adminlab 192.168.1.2

Password:

Acces reserve aux administrateurs du lab.

SW1>enable
Password:
SW1#exit
```

Le mot de passe ne s'affiche **pas du tout** pendant la frappe, même pas avec des étoiles. Le premier est celui du compte `adminlab`, le second celui de `enable secret`. Ils sont identiques dans ce lab ; en entreprise, ils doivent être différents.

## 6. Sauvegarder

IOS a **deux** configurations :

| Nom | Où ? | Que devient-elle au redémarrage ? |
|---|---|---|
| `running-config` | En mémoire vive : ce qui s'applique maintenant | **Perdue** |
| `startup-config` | En mémoire permanente | Relue au démarrage |

🔀 Sur `SW1#` :

```text
SW1#copy running-config startup-config
Destination filename [startup-config]?
Building configuration...
[OK]
```

Appuyer sur ++enter++ à la question. `write memory`, ou `wr`, fait la même chose en plus court.

!!! danger "L'oubli le plus fréquent"
    Une modification prend effet tout de suite, on croit donc qu'elle est acquise. Sans sauvegarde, une coupure de courant efface tout. **Terminer chaque TP par une sauvegarde sur chaque équipement**, puis par **File > Save** dans Packet Tracer.

![copy running-config startup-config enregistre la configuration, relue au démarrage](images/schema-sauvegarde.svg){ loading=lazy }
/// caption
La configuration qui tourne doit être copiée pour survivre à un redémarrage
///

## 7. Contrôler son travail

| Commande | Ce qu'elle montre |
|---|---|
| `show running-config` | Toute la configuration active |
| `show ip interface brief` | L'état et l'adresse de chaque interface |
| `show ip ssh` | L'état de SSH |
| `show users` | Qui est connecté |
| `show version` | Le modèle, la version d'IOS, la durée depuis le démarrage |

`show running-config` s'arrête sur `--More--` : ++space++ pour la page suivante, ++enter++ pour une ligne, ++q++ pour quitter.

!!! success "Vérifier son lab"
    - [ ] L'invite affiche `SW1`.
    - [ ] `show ip interface brief` affiche `Vlan1  192.168.1.2  …  up  up`.
    - [ ] `ssh -l adminlab 192.168.1.2` fonctionne depuis `PC1`.
    - [ ] `show startup-config` contient `hostname SW1`.

    Maquette terminée, pour comparer : [`05-switch-configure.pkt`](fichiers/05-switch-configure.pkt).

!!! failure "Si ça ne marche pas"
    | Symptôme | Cause probable | Correction |
    |---|---|---|
    | `PC1` ne joint pas `192.168.1.2`, même au deuxième essai | `Vlan1` est éteinte | `interface vlan 1`, puis `no shutdown` |
    | SSH : `Password:` revient sans cesse | Mot de passe mal tapé, ou compte absent | `show running-config`, chercher `username adminlab` |
    | SSH : la connexion est refusée | Clé absente, ou `transport input` oublié | Refaire la section 5 |
    | `% Please define a domain-name first.` | L'étape `ip domain-name` manque | La taper, puis recommencer |
    | Mot de passe `enable` oublié | | Fermer Packet Tracer **sans enregistrer** et rouvrir le fichier |

## 8. Exercices

### Exercice 1 : configurer `SW2` sans aide

Configurer `SW2` : nom, mots de passe, console, adresse d'administration `192.168.1.3`, SSH, sauvegarde. Puis se connecter en SSH à `SW2` depuis `PC1`.

??? success "Réponse"
    ```text
    enable
    configure terminal
    hostname SW2
    no ip domain-lookup
    enable secret TutoReseau-Lab!
    username adminlab secret TutoReseau-Lab!
    line console 0
    login local
    logging synchronous
    exit
    interface vlan 1
    ip address 192.168.1.3 255.255.255.0
    no shutdown
    exit
    ip default-gateway 192.168.1.254
    ip domain-name lab.lan
    crypto key generate rsa
    1024
    ip ssh version 2
    line vty 0 15
    login local
    transport input ssh
    end
    copy running-config startup-config
    ```

    Contrôle : `ssh -l adminlab 192.168.1.3` depuis `PC1`.

### Exercice 2 : décrire les ports

Sur `SW1`, écrire une description pour les ports de `PC1`, `PC2`, `PC3` et pour le lien vers `SW2`. Quelle commande permet de relire toutes les descriptions d'un coup ?

??? success "Réponse"
    ```text
    configure terminal
    interface fastEthernet 0/1
    description Poste PC1
    interface fastEthernet 0/2
    description Poste PC2
    interface fastEthernet 0/3
    description Poste PC3
    interface gigabitEthernet 0/1
    description Lien vers SW2
    end
    ```

    `show running-config` les montre toutes. `show interfaces status` affiche aussi le nom de chaque port, dans un tableau plus lisible. Sur un vrai switch, `show interfaces description` existe également.

### Exercice 3 : que se passe-t-il sans sauvegarde ?

Changer le nom de `SW1` en `ESSAI`, **sans sauvegarder**, puis taper `reload` et confirmer avec ++enter++. Se reconnecter avec `adminlab` : quel nom apparaît au redémarrage ?

??? success "Réponse"
    `SW1`. Le nom `ESSAI` n'existait que dans la `running-config`. Si le switch demande `Save? [yes/no]`, répondre `no` pour cet essai. C'est aussi une méthode pour **annuler** une erreur : redémarrer sans sauvegarder.

### Exercice 4 : Telnet est-il bien fermé ?

Depuis `PC1`, taper `telnet 192.168.1.2`. Qu'observe-t-on ? Pourquoi est-ce une bonne nouvelle ?

??? success "Réponse"
    La connexion est fermée immédiatement, à cause de `transport input ssh`. Avec Telnet, une personne placée au bon endroit du réseau lirait le mot de passe en clair.

### La partie en une carte

Refermer la page et redire à voix haute chaque branche, puis vérifier ici.

![Carte mentale du switch : rôle, table MAC, modes, administration, vérification](images/carte-switch.svg){ loading=lazy }
/// caption
Carte mentale de la partie
///

## 9. Questions de révision

1. Quelle est la différence entre `Switch>` et `Switch#` ?
2. À quoi sert l'adresse IP d'un switch de niveau 2 ?
3. Pourquoi préférer `secret` à `password` ?
4. Une configuration fonctionnait hier et a disparu ce matin. Quelle est l'explication la plus probable ?
5. Comment annuler la commande `ip default-gateway 192.168.1.254` ?
6. Que faut-il créer avant de pouvoir utiliser SSH ?

??? success "Corrigé"
    1. `>` est le mode utilisateur, très limité. `#` est le mode privilégié, qui permet de tout voir et d'entrer en configuration.
    2. Uniquement à l'administrer à distance (SSH, supervision). Il transmet les trames sans elle.
    3. `secret` enregistre une empreinte ; `password` garde le texte en clair, ou masqué de façon réversible.
    4. Elle n'a pas été copiée dans la `startup-config`, et l'équipement a redémarré.
    5. `no ip default-gateway 192.168.1.254`, en mode configuration globale.
    6. Un nom d'hôte, un nom de domaine, une paire de clés RSA et au moins un compte.

---

## Ressources

- [Cisco : Configure SSH on Routers and Switches](https://www.cisco.com/c/en/us/support/docs/security-vpn/secure-shell-ssh/4145-ssh.html) — la procédure officielle

Partie précédente : [4. Voir un switch apprendre](04-voir-un-switch-apprendre.md) · Partie suivante : [6. Relier deux réseaux avec un routeur](06-relier-deux-reseaux-routeur.md)

*[IOS]: Internetwork Operating System : système des équipements Cisco
*[CLI]: Command Line Interface : ligne de commande
*[SSH]: Secure Shell : accès à distance chiffré
*[RSA]: Algorithme de chiffrement à clé publique et clé privée
*[ARP]: Address Resolution Protocol : trouve l'adresse MAC qui correspond à une adresse IP
