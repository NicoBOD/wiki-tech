---
title: "Détecter : journaux, indicateurs, MITRE ATT&CK"
date: 2026-11-30
author: Nicolas BODAINE
tags:
  - cybersecurite
  - gestion-des-incidents
  - mitre-attack
  - travaux-pratiques
difficulty: intermédiaire
os: Debian 13.7
status: publié
---

# 3. Détecter : journaux, indicateurs, MITRE ATT&CK

!!! abstract "Résumé"
    Cette partie apprend à reconnaître les traces d'une intrusion simulée sur `incidents-cible` : des tentatives de connexion, un accès avec le compte `support`, puis une tâche planifiée inconnue. Les journaux de l'instantané du lab et les extraits ci-dessous permettent de partir des mêmes indices. On apprend ensuite à nommer ces traces avec le vocabulaire **MITRE ATT&CK**, une base de connaissance partagée par toute la communauté de la cybersécurité.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 1 h 45 |
| Version décrite | MITRE ATT&CK Enterprise v20 (13 octobre 2026), mise à jour mineure v20.1 |
| Place dans le parcours | Partie 3 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 1 |
| Dernière mise à jour | 2026-12-01 |

!!! info "Convention de lecture"
    🖥️ **PC hôte** · 1️⃣ **incidents-cible** · 2️⃣ **incidents-attaquante** · 🐧 commande Linux · 🛟 instantané.

## 1. Les sources de journaux à connaître

| Source | Ce qu'elle enregistre | Commande pour la consulter |
|---|---|---|
| **`/var/log/auth.log`** (via rsyslog) | authentifications : connexions SSH réussies et échouées, usage de `sudo` | `tail -f /var/log/auth.log` |
| **`journalctl`** (systemd-journald) | tous les journaux du système, y compris ceux des services qui n'écrivent pas de fichier dédié | `journalctl -f` (suivi en direct) |
| **`auditd`** (démon qui lit le sous-système d'audit du noyau) | événements bas niveau définis par des règles : exécution de commandes, modification de fichiers surveillés | `ausearch`, `aureport` |
| **Journal de nginx** (`/var/log/nginx/access.log`) | chaque requête HTTP reçue par le serveur web | `tail -f /var/log/nginx/access.log` |

`rsyslog` et `journalctl` se recoupent largement sur une Debian récente : `journald` collecte tout, et `rsyslog` relaie une partie de ces événements vers des fichiers texte classiques comme `auth.log`, plus faciles à archiver et à transmettre. `auditd`, lui, voit des choses qu'aucun des deux autres ne voit : quel **programme** a été lancé et avec quels arguments selon les règles actives, ou qu'un **fichier précis** (par exemple `/etc/passwd`) a été modifié — à condition d'avoir défini des règles de surveillance à l'avance (c'est l'objet de la préparation, partie 2).

!!! question "Pourquoi plusieurs sources plutôt qu'une seule ?"
    Parce qu'aucune source ne raconte toute l'histoire à elle seule. `auth.log` dit *qu'une* connexion a réussi, pas ce que l'utilisateur a fait ensuite. `auditd` indique par exemple *quel programme* a été exécuté, mais si les règles ne surveillaient pas le bon fichier, l'information n'existe simplement pas. Recouper plusieurs sources est une des compétences centrales de l'analyste : c'est ce qu'on pratique dans cette partie et la suivante.

## 2. MITRE ATT&CK : un vocabulaire commun pour décrire une attaque

**MITRE ATT&CK** est une base de connaissance publique, maintenue par l'organisation à but non lucratif MITRE, qui catalogue les **tactiques** (les objectifs d'un attaquant : accéder, persister, se déplacer…) et les **techniques** (les moyens concrets d'y parvenir) observées dans des attaques réelles. Chaque technique porte un identifiant stable, par exemple **T1110** pour la force brute, et parfois des sous-techniques plus précises comme **T1110.001** (deviner des mots de passe).

L'intérêt : au lieu d'écrire « l'attaquant a essayé plein de mots de passe », un rapport d'incident peut écrire « technique **T1110.001 — Password Guessing** », une expression comprise sans ambiguïté par n'importe quel analyste dans le monde, et directement reliée à des mesures de défense documentées sur [attack.mitre.org](https://attack.mitre.org/).

| Technique observée dans ce lab | ID MITRE ATT&CK | Tactique |
|---|---|---|
| Balayage des ports ouverts | **T1046** — Network Service Discovery | Discovery (reconnaissance) |
| Deviner un mot de passe par force brute | **T1110.001** — Password Guessing (sous-technique de T1110 Brute Force) | Credential Access |
| Se connecter avec un compte valide obtenu | **T1078.003** — Local Accounts (sous-technique de T1078 Valid Accounts) | Stealth, Persistence, Privilege Escalation, Initial Access |
| Poser une tâche planifiée pour revenir plus tard | **T1053.003** — Cron (sous-technique de T1053 Scheduled Task/Job) | Execution, Persistence, Privilege Escalation |

!!! note "Une technique peut servir plusieurs objectifs"
    La fiche [T1078.003](https://attack.mitre.org/techniques/T1078/003/) répertorie plusieurs tactiques. Pour le premier accès de ce scénario, retenir **Initial Access**. Pour un autre incident, choisir la tactique qui correspond à l'usage observé du compte.

Ce tableau n'est pas à apprendre par cœur : l'objectif est de savoir où le retrouver (le site [attack.mitre.org](https://attack.mitre.org/)) et de prendre le réflexe, après chaque constat technique, de se demander « comment MITRE nomme-t-il ça ? ».

## 3. Retrouver les traces de l'intrusion

🛟 Dans le lab préparé, la cible doit être dans l'état `01-attaque-simulee`, avant le confinement. [Vérifier le mode de reprise des instantanés](index.md#instantanes-conseilles) avant toute restauration. Pour suivre l'analyse sans cet état, utiliser les extraits ci-dessous et ceux de la [partie 4](04-analyser-qualifier-incident.md).

### 3.1 Ouvrir le journal d'authentification

1️⃣ Sur `incidents-cible`, ouvrir une console et consulter les lignes qui concernent le compte `support`. Une **authentification** vérifie l'identité présentée, par exemple par un mot de passe ou une clé.

```bash
sudo grep -E 'Failed password for support|Accepted password for support' /var/log/auth.log
```

Lire l'heure, le résultat, le compte et l'adresse source sur chaque ligne. Les journaux sont propres à la machine et à la date de l'exercice.

### 3.2 Interpréter le relevé des services

Le relevé réseau de l'incident signale deux **ports** ouverts sur la cible. Un port désigne ici le point d'entrée numérique d'un service sur une adresse IP. Le relevé recense les services joignables à cet instant.

```text
PORT   STATE SERVICE
22/tcp open  ssh
80/tcp open  http
```

SSH donne accès à un terminal distant et HTTP sert à consulter le site web. Le relevé indique que ces deux services étaient accessibles au moment de l'observation. Pour qualifier une connexion SSH, il faut ensuite consulter les événements d'authentification.

### 3.3 Relier les refus et les succès SSH

Extrait de `auth.log` sur `incidents-cible` :

```text
2026-11-30T23:43:56.279715+01:00 incidents-cible sshd-session[4954]: Failed password for support from 192.168.8.200 port 35332 ssh2
2026-11-30T23:43:56.375699+01:00 incidents-cible sshd-session[4952]: Failed password for support from 192.168.8.200 port 35316 ssh2
[…]
2026-11-30T23:43:58.867116+01:00 incidents-cible sshd-session[4954]: Accepted password for support from 192.168.8.200 port 35332 ssh2
[…]
2026-11-30T23:44:01.506712+01:00 incidents-cible sshd-session[4991]: Accepted password for support from 192.168.8.200 port 35352 ssh2
```

Une série d'échecs suivie d'un succès pour le même compte, depuis la même adresse, est **compatible avec** une devinette de mot de passe (T1110.001). Relever la concordance du processus `sshd-session[4954]` et du port source `35332` entre le premier refus et le succès de l'extrait. Le premier succès établit qu'une authentification a abouti. La dernière ligne signale une deuxième connexion, dont l'ouverture précède de peu les actions d'audit examinées en partie 4.

!!! question "Qu'est-ce qui distingue un indice d'une preuve ?"
    Plusieurs refus peuvent aussi venir d'une personne qui a oublié son mot de passe. Pour appuyer la qualification, conserver les lignes concernées et les recouper avec les actions inhabituelles enregistrées après la connexion.

### 3.4 Repérer la tâche planifiée

1️⃣ Sur `incidents-cible`, afficher la table de planification de `support` :

```bash
sudo crontab -l -u support
```

Dans l'état préparé, la table contient une ligne qui commence par `*/5 * * * *` et mentionne `192.168.8.200:4444`. Ces cinq champs de planification déterminent quand la tâche est lancée. Ici, `*/5` dans le champ des minutes indique une exécution toutes les cinq minutes. La tâche est une **persistance** au sens où elle reste planifiée après la fermeture de la session. Le contenu de la table indique une tentative de contact périodique prévue. Un échange effectif demanderait une trace réseau.

### 3.5 Vérifier quel fichier était visé

1️⃣ Sur `incidents-cible`, consulter les événements regroupés par la clé d'audit définie en partie 2. La **clé d'audit** est le nom donné à la règle pour retrouver les événements qu'elle a signalés.

```bash
sudo ausearch --input /var/log/audit/audit.log -k lecture_donnees_clients -i
```

Repérer le champ `auid=support` et le chemin `/srv/donnees/clients.csv` dans le même événement. La [partie 4](04-analyser-qualifier-incident.md#34-verifier-lacces-aux-donnees) explique comment rapprocher les lignes.

!!! success "Vérifier son lab"
    Retrouver un refus et un succès SSH pour `support`, la tâche planifiée, puis un événement d'accès au fichier sous l'identité `support`. Si le journal courant est vide ou ne contient que des événements récents, vérifier l'état de départ. Avec les extraits, noter la source de chaque indice et son horodatage lorsque le journal le fournit.

## 4. Questions de révision

1. À quelle tactique MITRE ATT&CK appartient la technique T1046 (Network Service Discovery) ?
2. Quel motif dans `auth.log` fait soupçonner une devinette de mot de passe qui a abouti ?
3. Pourquoi la tâche cron constitue-t-elle une persistance ?
4. En environnement réel (hors de ce lab), le scan de ports de la partie 3.2 serait-il facile à détecter avec les seuls outils mis en place ici ? Pourquoi ?

??? success "Corrigé"
    1. **Discovery** (reconnaissance) : l'attaquant cherche à savoir ce qui est accessible, pas encore à y entrer.
    2. Une série de lignes `Failed password` pour le même compte, en peu de temps, depuis la même adresse IP, suivie d'une ligne `Accepted password` pour ce même compte et cette même IP.
    3. La tâche est enregistrée dans la table cron du compte. Elle reste planifiée après la fermeture de la session et démarre selon l'horaire défini tant qu'elle est présente et que cron fonctionne.
    4. Non : un balayage de ports sans tentative d'authentification ne laisse quasiment pas de trace dans `auth.log` ou dans `auditd` tels que configurés dans ce lab. Le détecter demanderait un outil dédié (par exemple un système de détection d'intrusion réseau, ou une analyse des journaux du pare-feu), hors du périmètre de ce TP.

## Ressources

- MITRE ATT&CK, matrice Enterprise : [attack.mitre.org/matrices/enterprise](https://attack.mitre.org/matrices/enterprise/)
- Technique T1110 (Brute Force) et sa sous-technique T1110.001 : [attack.mitre.org/techniques/T1110](https://attack.mitre.org/techniques/T1110/)
- Technique T1053.003 (Cron) : [attack.mitre.org/techniques/T1053/003](https://attack.mitre.org/techniques/T1053/003/)

Partie précédente : [2. Se préparer : équipe, rôles, procédures, montage du lab](02-se-preparer-equipe-lab.md) · Partie suivante : [4. Analyser et qualifier un incident](04-analyser-qualifier-incident.md)

*[SSH]: Secure Shell (accès distant chiffré)
*[HTTP]: Hypertext Transfer Protocol (échange entre navigateur et serveur web)
