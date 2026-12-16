---
title: "Études de cas : corriger une infrastructure avec l'ANSSI"
date: 2026-12-16
author: Nicolas BODAINE
tags:
  - travaux-pratiques
  - conformite
  - securite
  - anssi
  - ssh
  - durcissement
difficulty: intermédiaire
os: Indépendant du système (RGAA 4.1.2, RGPD, guides ANSSI)
status: publié
---

<!-- ============================================================ -->
<!-- ⚠️ RAPPEL IMPORTANT :                                          -->
<!-- Pensez TOUJOURS à ajouter une entrée dans le fichier d'index  -->
<!-- (index.md) du dossier correspondant (ex: docs/cloud/index.md) -->
<!-- afin de référencer ce nouvel article et permettre aux         -->
<!-- visiteurs de le trouver et de cliquer dessus !                -->
<!-- ============================================================ -->

# Études de cas : corriger une infrastructure avec l'ANSSI

!!! abstract "Résumé"
    Trois études de cas sur l'infrastructure de **Pédalune** : un service **SSH** mal réglé, des **comptes d'administration** à nettoyer et un **réseau à plat** à cloisonner. La dernière étape assemble le tout dans un **plan d'action** que l'on pourrait présenter à une direction.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 1 h de pratique |
| Version décrite | OpenSSH 9.x, guides ANSSI cités en partie 2 |
| Place dans le parcours | Partie 3 sur 8 du parcours [Conformité : ANSSI, RGPD et RGAA](index.md) |
| Dernière mise à jour | 2026-12-16 |

---

## 1. Préparer l'exercice

Aucune machine virtuelle n'est nécessaire : tout se lit et se corrige dans un éditeur de texte.

| Fichier | Contenu |
|---|---|
| [`sshd_config-srv-web.txt`](fichiers/sshd_config-srv-web.txt) | Configuration SSH actuelle de `srv-web` |
| [`comptes-privilegies.csv`](fichiers/comptes-privilegies.csv) | Export des comptes d'administration, daté du 16 septembre 2026 |

!!! tip "Méthode"
    Pour chaque cas : chercher 10 minutes, puis ouvrir le corrigé. Un écart se décrit toujours en trois temps : **constat**, **risque**, **correction**.

    **Exemple.**

    - **Constat** : le service Telnet écoute sur un commutateur.
    - **Risque** : le mot de passe circule en clair. Une personne placée sur le réseau peut le lire.
    - **Correction** : désactiver Telnet et activer SSH.

---

## 2. Cas 1 : le service SSH de srv-web (15 min)

📄 Voici l'extrait de `/etc/ssh/sshd_config` :

```text
Port 22
ListenAddress 0.0.0.0
HostKey /etc/ssh/ssh_host_ed25519_key
HostKey /etc/ssh/ssh_host_rsa_key
LogLevel ERROR
LoginGraceTime 2m
PermitRootLogin yes
StrictModes no
MaxAuthTries 20
PubkeyAuthentication yes
PasswordAuthentication yes
PermitEmptyPasswords yes
X11Forwarding yes
AllowTcpForwarding yes
PermitUserEnvironment yes
Subsystem sftp /usr/lib/openssh/sftp-server
```

**Travail demandé**

1. Repérer au moins **huit** réglages à corriger.
2. Expliquer le risque de chacun.
3. Écrire la ligne corrigée.
4. Choisir les **trois** corrections à faire en premier.

Le rôle de chaque réglage est décrit dans le [manuel de sshd_config (en anglais)](https://manpages.ubuntu.com/manpages/noble/man5/sshd_config.5.html).

??? tip "Indice"
    Chercher : qui peut se connecter, avec quoi, depuis où, combien d'essais, ce qui est journalisé, et quelles fonctions sont ouvertes sans être utiles.

??? success "Corrigé du cas 1"
    | Réglage actuel | Risque | Correction | Guide SSH |
    |---|---|---|---|
    | `PermitRootLogin yes` | Attaque directe du compte le plus puissant, actions non imputables | `PermitRootLogin no` | R21 |
    | `PasswordAuthentication yes` | Force brute sur les mots de passe | `PasswordAuthentication no` et `KbdInteractiveAuthentication no`, avec des clés | R17 |
    | `PermitEmptyPasswords yes` | Connexion **sans** mot de passe si un compte n'en a pas | `PermitEmptyPasswords no` | section 4.3 |
    | `ListenAddress 0.0.0.0` | SSH joignable depuis tous les réseaux | `ListenAddress 192.168.50.10` aujourd'hui, et un filtrage au pare-feu ; puis `10.20.99.10`, l'interface d'administration, après le cas 3 | R25 |
    | Aucune liste d'accès | Tout compte du système peut tenter SSH | `AllowGroups ssh-admins` | R22 |
    | `MaxAuthTries 20` | Vingt essais par connexion | `MaxAuthTries 2` | section 4.3 |
    | `LoginGraceTime 2m` | Connexions en attente qui occupent le service | `LoginGraceTime 30` | section 4.3 |
    | `LogLevel ERROR` | Les connexions ne sont pas journalisées : aucune preuve | `LogLevel VERBOSE` (plus de détails que `INFO` sur les tentatives refusées) | – |
    | `StrictModes no` | SSH accepte un fichier de clés que d'autres comptes peuvent modifier : il suffit d'y ajouter sa clé pour entrer | `StrictModes yes` | section 4.1 |
    | `X11Forwarding yes` | Fonction inutile sur un serveur web | `X11Forwarding no` | R28 |
    | `AllowTcpForwarding yes` | Le serveur peut servir de **tunnel** vers le réseau interne | `AllowTcpForwarding no` | R27 |
    | `PermitUserEnvironment yes` | Un utilisateur peut imposer ses variables d'environnement, comme `LD_PRELOAD`, et contourner des restrictions | `PermitUserEnvironment no` | R23 |

    **Les trois premières** : `PermitEmptyPasswords`, `PermitRootLogin`, `PasswordAuthentication`. Ensemble, elles laissent n'importe qui sur le réseau essayer des mots de passe sur `root`, jusqu'à prendre le serveur.

    Pour retrouver ces réglages sur n'importe quel serveur, cinq questions suffisent :

    ![Cinq questions sur un service SSH : qui, avec quoi, depuis où, combien d'essais, quelle trace, puis à quoi sert chaque fonction ouverte](images/schema-questions-ssh.svg){ loading=lazy }
    /// caption
    Cinq questions à se poser devant tout accès distant, pas seulement SSH.
    ///

    Extrait corrigé : [`sshd_config-srv-web-corrige.txt`](fichiers/sshd_config-srv-web-corrige.txt). Sur un vrai serveur, **modifier ces lignes** dans le fichier existant, sans l'écraser : il contient d'autres réglages utiles, comme l'usage de PAM.

!!! danger "Avant de toucher à SSH sur un vrai serveur"
    Une erreur peut couper tout accès distant. Dans l'ordre :

    1. vérifier qu'une **clé** fonctionne déjà pour un compte membre de `ssh-admins` et autorisé à utiliser `sudo` ;
    2. prévoir un accès de secours (console de l'hyperviseur ou de l'hébergeur) ;
    3. copier le fichier : `sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.avant` ;
    4. tester la syntaxe : `sudo sshd -t` (aucun message = syntaxe correcte), puis vérifier avec `ip -br address` que l'adresse de `ListenAddress` **existe** sur le serveur : `sshd -t` ne le contrôle pas, et une adresse absente empêche SSH d'accepter de nouvelles connexions ;
    5. recharger **sans fermer la session en cours** : `sudo systemctl reload ssh` ;
    6. ouvrir une **deuxième** session pour vérifier, puis seulement fermer la première.

    Avec `MaxAuthTries 2`, un agent SSH qui contient plusieurs clés peut échouer avant d'essayer la bonne. Indiquer la clé côté client : `ssh -o IdentitiesOnly=yes -i ~/.ssh/cle_srv_web compte@serveur`.

!!! success "Vérifier"
    🐧 Sur le serveur, `sudo sshd -T` affiche la configuration calculée **à partir des fichiers**, valeurs par défaut comprises :

    ```bash
    sudo sshd -T | grep -E '^(permitrootlogin|maxauthtries|passwordauthentication|logingracetime|loglevel|allowgroups)'
    ```

    Résultat attendu (l'ordre peut varier) :

    ```text
    logingracetime 30
    maxauthtries 2
    permitrootlogin no
    passwordauthentication no
    loglevel VERBOSE
    allowgroups ssh-admins
    ```

    Cette commande ne prouve pas que le service a été **rechargé**. Pour en être sûr, essayer une connexion par mot de passe depuis un autre poste : elle doit être refusée.

    ```bash
    ssh -o PubkeyAuthentication=no compte@192.168.50.10
    ```

    Réponse attendue : `Permission denied (publickey).`

---

## 3. Cas 2 : les comptes d'administration (15 min)

📄 Export du 16 septembre 2026 :

| Compte | Type | Titulaire | Droits | Dernière connexion | Mot de passe changé le | MFA |
|---|---|---|---|---|---|:---:|
| `administrateur` | Partagé | Équipe informatique | Admins du domaine | 14/09/2026 | 12/03/2021 | Non |
| `c.morel` | Nominatif | Claire Morel, usage quotidien **et** administration | Admins du domaine | 15/09/2026 | 02/06/2026 | Non |
| `j.bastien` | Nominatif | Jules Bastien, technicien **parti le 30/04/2026** | Admins du domaine | 27/08/2026 | 11/01/2026 | Non |
| `svc-sauvegarde` | Service | Logiciel de sauvegarde | Admins du domaine | 15/09/2026 | 19/05/2019 | Non |
| `presta-web` | Prestataire | Agence web, contrat terminé le 28/02/2025 | `sudo` sur `srv-web` | 03/02/2025 | 20/10/2023 | Non |

**Travail demandé**

1. Quel compte révèle un **incident possible**, et non un simple défaut de gestion ? Que faire dans l'heure ?
2. Pour chaque compte, décider : désactiver, réduire les droits, séparer en deux comptes ou réserver au secours. Dire pourquoi en une phrase.
3. Rattacher chaque décision à une mesure du guide d'hygiène : 5 (inventaire des comptes), 6 (départs), 8 (comptes nominatifs et séparés) ou 13 (authentification forte).
4. Proposer une procédure de départ en cinq lignes.

??? success "Corrigé du cas 2"
    **1. `j.bastien`.** Le technicien est parti le 30 avril, mais le compte s'est connecté le **27 août**. Soit l'ancien salarié s'en sert encore, soit quelqu'un d'autre a son mot de passe. On traite un **incident de sécurité** :

    - **désactiver** le compte, sans le supprimer, pour garder les traces ;
    - fermer ses sessions, retirer ses clés SSH et ses accès VPN ;
    - extraire et protéger les journaux depuis le 30 avril ;
    - changer les secrets qu'il connaissait, dont `administrateur` et `svc-sauvegarde` ;
    - prévenir la direction et la personne chargée des données personnelles : s'il y a eu accès à des données de clients, la [procédure de violation](05-mettre-en-oeuvre-le-rgpd.md#6-exercice-5-une-violation-de-donnees-20-min) s'applique.

    ![Frise : départ le 30 avril, connexion le 27 août, export le 16 septembre. Le compte a gardé ses droits 139 jours après le départ](images/frise-compte-oublie.svg){ loading=lazy }
    /// caption
    Un oubli de cinq minutes le jour du départ, et 139 jours de porte ouverte.
    ///

    **2 et 3.**

    | Compte | Pourquoi ? | Décision | Mesure |
    |---|---|---|:---:|
    | `administrateur` | Partagé : on ne sait pas qui agit. Mot de passe de 2021 | Réserver au secours : mot de passe long sous enveloppe ou en coffre-fort, alerte à chaque usage | 5, 8 |
    | `c.morel` | Un e-mail piégé ouvert avec ce compte donne tout le domaine | Retirer des Admins du domaine ; créer `adm-c.morel` avec MFA, utilisé seulement depuis le poste d'administration | 8, 13 |
    | `j.bastien` | Compte actif d'une personne partie | Désactiver tout de suite, enquêter, supprimer après l'enquête | 6 |
    | `svc-sauvegarde` | Mot de passe de 2019, connu des anciens, avec les droits les plus élevés | Limiter aux droits demandés par l'éditeur, interdire l'ouverture de session interactive, renouveler le secret | 5 |
    | `presta-web` | Droits `sudo` sur le serveur exposé à Internet, sans aucun besoin | Désactiver puis supprimer ; à l'avenir, compte avec **date d'expiration** | 5, 6 |

    **Ce que la liste ne montre pas.** Le technicien encore en poste n'a aucun compte à son nom : il utilise donc sans doute `administrateur`. Il faut lui créer un compte quotidien **et** un compte d'administration. Sinon, le compte partagé continuera de servir.

    **4. Procédure de départ.**

    1. Les ressources humaines préviennent l'informatique avec la date de départ.
    2. Le jour même : compte désactivé, sessions fermées, VPN et MFA révoqués.
    3. Les secrets partagés connus de la personne sont changés.
    4. Le matériel est rendu et le transfert des dossiers est fait par le responsable.
    5. La fiche de départ est signée et archivée ; le compte est supprimé après un délai fixé.

---

## 4. Cas 3 : le réseau à plat (15 min)

![À gauche, un seul réseau où toutes les machines se voient. À droite, un pare-feu sépare DMZ, serveurs, postes, sauvegarde, administration et visiteurs](images/schema-reseau-avant-apres.svg){ loading=lazy }
/// caption
Cloisonner, c'est décider quels flux ont une raison d'exister.
///

Le réseau cible comporte six zones. Chaque serveur a en plus une **interface d'administration** en `10.20.99.0/24` (par exemple `10.20.99.10` pour `srv-web`), non représentée pour garder un schéma lisible. Le collecteur de journaux se place dans cette même zone. Les flux 6 et 11 du tableau passent par cette interface. La règle par défaut est : **tout ce qui n'est pas autorisé est interdit**.

!!! warning "Une interface d'administration ne doit pas devenir un raccourci"
    Si `srv-web` est piraté, l'attaquant voit aussi la zone d'administration. Deux précautions : les serveurs ne peuvent **pas se joindre entre eux** par ces interfaces (VLAN privé ou filtrage), et aucun serveur ne fait passer le trafic d'une interface à l'autre.

**Travail demandé**

1. Dans le réseau actuel, un salarié ouvre une pièce jointe piégée. Quelle machine l'attaquant a-t-il le plus intérêt à viser ensuite, et pourquoi ?
2. Pour chaque flux ci-dessous, décider : **autoriser** ou **bloquer**.

| N° | Source | Destination | Port |
|:---:|---|---|---|
| 1 | Internet | DMZ (`srv-web`) | TCP 443 |
| 2 | Internet | DMZ (`srv-web`) | TCP 22 |
| 3 | DMZ (`srv-web`) | Serveurs (`srv-bdd`) | TCP 5432 (PostgreSQL) |
| 4 | DMZ (`srv-web`) | Serveurs (`srv-ad`) | Tous |
| 5 | Postes | Serveurs (`srv-bdd`) | TCP 5432 |
| 6 | Administration | Toutes les zones de serveurs | TCP 22, 3389 |
| 7 | Sauvegarde (`srv-sauv`) | Serveurs et DMZ | Ports de l'agent de sauvegarde |
| 8 | Serveurs et DMZ | Sauvegarde (`srv-sauv`) | Tous |
| 9 | Visiteurs | Internet | TCP 80, 443 |
| 10 | Administration | Internet | Tous |
| 11 | Serveurs et DMZ | Collecteur de journaux (administration) | TCP 6514 (syslog chiffré) |
| 12 | Postes | Serveurs (`srv-ad`) | Ports de l'annuaire et du partage de fichiers |

??? success "Corrigé du cas 3"
    **1.** `srv-sauv`, sans hésiter beaucoup : un rançongiciel cherche les sauvegardes pour empêcher la restauration. `srv-ad` est l'autre bonne réponse, car l'annuaire donne les droits sur tout le reste. Dans un réseau à plat, les deux sont joignables directement.

    | N° | Décision | Pourquoi |
    |:---:|---|---|
    | 1 | Autoriser | C'est le service rendu. Le port 80 peut s'ouvrir pour rediriger vers HTTPS |
    | 2 | **Bloquer** | L'administration passe par la zone dédiée, ou par un VPN avec MFA |
    | 3 | Autoriser | Seul flux nécessaire, vers **une** machine et **un** port |
    | 4 | **Bloquer** | Si `srv-web` est compromis, l'annuaire ne doit pas être joignable |
    | 5 | **Bloquer** | Les utilisateurs passent par l'application, jamais par la base |
    | 6 | Autoriser | Avec journalisation et comptes dédiés |
    | 7 | Autoriser | Le serveur de sauvegarde **va chercher** les données |
    | 8 | **Bloquer** | Un serveur compromis ne doit pas pouvoir effacer les sauvegardes |
    | 9 | Autoriser | Et rien d'autre : aucun accès aux zones internes (il faut aussi prévoir le DNS) |
    | 10 | **Bloquer** | Mesure 27. Les mises à jour passent par un serveur relais |
    | 11 | Autoriser | Vers cette machine et ce port seulement : les journaux partent en temps réel |
    | 12 | Autoriser | Sans lui, personne n'ouvre sa session. Cloisonner, ce n'est pas tout couper : c'est ne garder que l'utile |

!!! question "Et la sauvegarde hors ligne ?"
    Le cloisonnement ralentit un attaquant, il ne l'arrête pas toujours. Il faut garder au moins une copie **hors ligne** ou **non modifiable**, et tester régulièrement la restauration. Voir [comprendre la sauvegarde](../veeam/01-comprendre-la-sauvegarde.md).

---

## 5. Cas 4 : le plan d'action (15 min)

La direction de Pédalune demande **une page** : cinq actions, dans l'ordre, avec un responsable, une échéance et une preuve.

**Travail demandé** : remplir le tableau à partir des trois cas.

| Priorité | Action | Risque réduit | Responsable | Échéance | Preuve |
|:---:|---|---|---|---|---|
| 1 | | | | | |
| 2 | | | | | |
| 3 | | | | | |
| 4 | | | | | |
| 5 | | | | | |

??? success "Exemple de corrigé"
    | Priorité | Action | Risque réduit | Responsable | Échéance | Preuve |
    |:---:|---|---|---|---|---|
    | 1 | Désactiver `j.bastien`, enquêter, changer les secrets partagés | Intrusion en cours | C. Morel | Aujourd'hui | Journal des actions, export du compte désactivé |
    | 2 | Corriger SSH sur `srv-web` | Prise de contrôle du site | C. Morel | 48 h | Sortie de `sshd -T` |
    | 3 | Isoler `srv-sauv` et créer une copie hors ligne | Perte totale après un rançongiciel | Technicien | 2 semaines | Test de restauration daté |
    | 4 | Créer des comptes d'administration séparés, avec MFA | Vol d'un compte puissant | C. Morel | 1 mois | Export des groupes |
    | 5 | Cloisonner en six zones | Propagation d'une attaque | Technicien, avec un prestataire | 3 mois | Schéma à jour, règles exportées, test de flux |

    ![Grille de risques remplie : compte j.bastien et SSH ouvert à root en 9, comptes sans MFA, sauvegarde exposée, réseau à plat et compte presta-web en 6, LogLevel en 4, X11Forwarding en 1](images/schema-matrice-risques.svg){ loading=lazy }
    /// caption
    Les écarts des trois cas, placés sur la grille de la partie 2. Les deux premières actions du plan viennent de la case notée 9.
    ///

    Le cloisonnement arrive en dernier parce qu'il est **long**, pas parce qu'il est secondaire.

    D'autres ordres se défendent. L'essentiel : traiter d'abord ce qui est **peut-être en cours**, puis ce qui est **grave et rapide à corriger**, et prévoir une **preuve** pour chaque ligne.

!!! success "Vérifier son travail"
    - [ ] Chaque écart a un constat, un risque et une correction.
    - [ ] Chaque action a **une seule** personne responsable.
    - [ ] Chaque échéance est une date ou un délai, jamais « dès que possible ».
    - [ ] Chaque preuve peut être montrée à quelqu'un d'extérieur.

---

!!! note "À retenir"
    - Constat, risque, correction : trois temps, toujours dans cet ordre.
    - On traite d'abord ce qui est **peut-être en cours**, puis ce qui est grave et rapide à corriger.
    - Une action sans **preuve** n'est pas terminée.

---

## 6. Questions de révision

1. Pourquoi garder une session ouverte quand on recharge SSH ?
2. Pourquoi désactiver un compte suspect au lieu de le supprimer ?
3. Pourquoi le serveur de sauvegarde doit-il aller chercher les données, au lieu de les recevoir ?
4. Que signifie « tout ce qui n'est pas autorisé est interdit » ?

??? success "Corrigé"
    1. Si la nouvelle configuration empêche de se connecter, la session déjà ouverte permet de **revenir en arrière**.
    2. La suppression efface des éléments utiles à l'enquête (identifiant, groupes, dates). La désactivation bloque l'accès **et** garde la preuve.
    3. Pour que les serveurs sauvegardés n'aient **aucun droit d'écriture** sur les sauvegardes. S'ils sont compromis, les copies survivent.
    4. La dernière règle du pare-feu bloque tout. Chaque ouverture est une exception, justifiée et documentée.

## Ressources

- [Usage sécurisé d'(Open)SSH (ANSSI)](https://messervices.cyber.gouv.fr/guides/usage-securise-dopenssh) — les recommandations R1 à R31.
- [Manuel de sshd_config (en anglais)](https://manpages.ubuntu.com/manpages/noble/man5/sshd_config.5.html) — toutes les directives et leurs valeurs par défaut.
- [Guide d'hygiène informatique (ANSSI)](https://messervices.cyber.gouv.fr/guides/guide-dhygiene-informatique) — les mesures citées dans les corrigés.

Partie précédente : [Appliquer les guides de l'ANSSI](02-appliquer-les-guides-de-l-anssi.md) · Partie suivante : [Comprendre le RGPD quand on administre des serveurs](04-comprendre-le-rgpd.md)

*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[RGPD]: Règlement général sur la protection des données
*[RGAA]: Référentiel général d'amélioration de l'accessibilité
*[MFA]: Multi-Factor Authentication, authentification multifacteur
*[VLAN]: Virtual Local Area Network, réseau local virtuel
*[DMZ]: Demilitarized Zone, zone réseau intermédiaire exposée à Internet
*[SSH]: Secure Shell
*[VPN]: Virtual Private Network, réseau privé virtuel
*[PAM]: Pluggable Authentication Modules, modules d’authentification de Linux
