---
title: "Analyser et qualifier un incident"
date: 2026-11-30
author: Nicolas BODAINE
tags:
  - cybersecurite
  - gestion-des-incidents
  - forensique
  - travaux-pratiques
difficulty: intermédiaire
os: Debian 13.7
status: publié
---

# 4. Analyser et qualifier un incident

!!! abstract "Résumé"
    Détecter une attaque ne suffit pas : il faut ensuite reconstituer précisément ce qui s'est passé (quand, comment, avec quelle ampleur) et lui donner un niveau de gravité, pour décider des actions à mener et du niveau d'escalade. Cette partie creuse les traces laissées par le scénario de la partie 3 avec `auditd`, construit une chronologie, puis remplit une **fiche d'incident** — le document qui accompagnera l'incident jusqu'à sa clôture.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 1 h 30 |
| Version décrite | Debian 13.7, paquet `audit` 1:4.0.2-2+deb13u1 |
| Place dans le parcours | Partie 4 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 1 |
| Dernière mise à jour | 2026-12-01 |

!!! info "Convention de lecture"
    🖥️ **PC hôte** · 1️⃣ **incidents-cible** · 🐧 commande Linux.

## 1. Qualifier un incident : une échelle de gravité

Qualifier, c'est répondre à trois questions : **quoi** (quel type d'incident), **combien** (quelle étendue : un compte ? un serveur ? toute une infrastructure ?) et **à quel point c'est grave**. La plupart des organisations utilisent une échelle à 4 niveaux, construite à partir de deux critères : l'**impact** réel ou potentiel, et l'**urgence** à agir.

| Niveau | Impact typique | Exemple |
|---|---|---|
| **Faible** | Aucun système de production touché, aucune donnée exposée | Un poste de travail isolé infecté par un maliciel détecté et bloqué par l'antivirus |
| **Moyen** | Un système non critique affecté, pas de propagation constatée | Un compte à faible privilège compromis, action corrective en cours |
| **Élevé** | Un système critique affecté, ou propagation en cours, ou données personnelles concernées | Persistance posée sur un serveur exposé, risque de rebond vers d'autres systèmes |
| **Critique** | Service essentiel interrompu, fuite de données confirmée à grande échelle, ou situation qui dépasse les capacités de l'équipe | Rançongiciel ayant chiffré plusieurs serveurs de production |

!!! question "Pourquoi ne pas se fier qu'à l'impact déjà constaté ?"
    Parce qu'un incident évalué uniquement sur ce qui est **déjà** arrivé sous-estime souvent le risque. Un compte compromis avec une tâche de persistance encore active n'a peut-être causé aucun dommage visible, mais le risque qu'il en cause demain — tant que la persistance n'est pas supprimée — doit compter dans la qualification. C'est pourquoi l'échelle ci-dessus croise impact constaté et risque de propagation.

Le passage au niveau **critique** (ou le franchissement d'un seuil propre à l'organisation) est en général ce qui déclenche l'activation d'une cellule de crise — voir la partie 10.

## 2. La fiche d'incident

Un document de suivi accompagne chaque incident, de sa détection à sa clôture. Il se complète au fil de l'investigation, jamais après coup de mémoire.

| Champ | Contenu |
|---|---|
| **Identifiant** | un numéro unique, pour le retrouver dans tous les échanges |
| **Date et heure de détection** | au format précis, avec le fuseau horaire |
| **Détecté par** | personne, outil, ou signalement externe |
| **Systèmes concernés** | noms, adresses, rôle dans l'infrastructure |
| **Description** | ce qui s'est passé, en langage clair |
| **Indicateurs de compromission (IOC)** | adresses IP, comptes, fichiers, techniques MITRE ATT&CK |
| **Gravité** | selon l'échelle ci-dessus, avec la justification |
| **Actions engagées** | confinement, éradication, en cours ou prévues |
| **Statut** | ouvert, en cours de traitement, clos |

## 3. Reconstituer la chronologie avec `auditd`

### 3.1 Ce que `journalctl` et `auth.log` ont déjà montré

La partie 3 a établi, en direct, trois faits : un scan de ports, une force brute SSH réussie sur le compte `support`, et une connexion de ce compte vers `incidents-cible`. Il reste à vérifier si l'attaquant a fait autre chose une fois connecté — c'est le rôle d'`auditd`, configuré en partie 2 pour surveiller notamment `/var/spool/cron/crontabs`.

### 3.2 Interroger `auditd` avec `ausearch`

1️⃣ Sur `incidents-cible`, passer en superutilisateur (`ausearch` a besoin d'accéder directement au fichier de journal) :

```text
adminlab@incidents-cible:~$ sudo -i
root@incidents-cible:~#
```

Chercher les événements associés à la clé `cron_modif` définie à la préparation, en précisant le fichier de journal à lire avec `--input` :

```text
root@incidents-cible:~# ausearch --input /var/log/audit/audit.log -k cron_modif -i

type=SYSCALL msg=audit(30/11/2026 22:21:40.934:644) : arch=x86_64 syscall=openat success=yes exit=3 [...] auid=support uid=support gid=support [...] comm=crontab exe=/usr/bin/crontab subj=unconfined key=cron_modif
type=SYSCALL msg=audit(30/11/2026 22:21:40.974:645) : arch=x86_64 syscall=fchmod success=yes exit=0 [...] auid=support uid=support gid=support [...] comm=crontab exe=/usr/bin/crontab subj=unconfined key=cron_modif
type=SYSCALL msg=audit(30/11/2026 22:21:40.974:646) : arch=x86_64 syscall=rename success=yes exit=0 [...] auid=support uid=support gid=support [...] comm=crontab exe=/usr/bin/crontab subj=unconfined key=cron_modif
```

!!! tip "Toujours préciser le fichier avec `--input`"
    `--input /var/log/audit/audit.log` dit à `ausearch` quel fichier lire, sans dépendre de la configuration de la machine (chemin du journal, rotation). C'est l'habitude à garder : si une recherche `ausearch -k <clé>` **sans** cette option ne renvoie rien, ne pas conclure trop vite à l'absence d'événement — vérifier d'abord directement le fichier (`grep <clé> /var/log/audit/audit.log`), puis relancer avec `--input`. L'option `-i` traduit en plus les identifiants numériques (UID, etc.) en noms lisibles.

Trois appels système (`openat`, `fchmod`, `rename`) correspondent exactement à la façon dont la commande `crontab` enregistre une nouvelle tâche : elle écrit un fichier temporaire, ajuste ses droits, puis le renomme à la place de l'ancien. Le champ **`auid=support`** (*audit user ID*, l'identité d'origine de la session, qui ne change pas même après un `sudo`) confirme que c'est bien le compte compromis qui a posé cette tâche, et non un processus système.

!!! question "Pourquoi `auid` et pas seulement `uid` ?"
    `uid` est l'identité **courante** au moment de l'action (elle devient `root` après un `sudo`) ; `auid` est l'identité de **connexion** d'origine de la session, qui ne change pas après un `sudo`. L'option `-i` traduit cet identifiant en nom (`auid=support`). Selon le format d'`auditd` (RAW par défaut, ou ENRICHED), le même événement peut afficher le seul champ `auid` en minuscules, ou le doubler d'un bloc en majuscules (`AUID="support"`…) : ce qui compte est le **nom du champ** (`auid`), pas la casse.

### 3.3 Lire la crontab elle-même

```text
root@incidents-cible:~# crontab -l -u support
*/5 * * * * curl -s http://192.168.8.200:4444/beacon >/dev/null 2>&1
```

L'adresse `192.168.8.200` est celle d'`incidents-attaquante` : dans un incident réel, ce serait un indicateur de compromission (IOC) à rechercher ailleurs dans l'infrastructure — un même serveur contacté depuis plusieurs machines internes serait un signe de propagation.

### 3.4 Vérifier l'accès aux données

La règle `lecture_donnees_clients` posée en partie 2 permet de confirmer, sans ambiguïté, que le fichier de données a bien été lu par le compte compromis :

```text
root@incidents-cible:~# ausearch --input /var/log/audit/audit.log -k lecture_donnees_clients -i | tail -8

type=PATH msg=audit(30/11/2026 22:21:41.052:648) : item=0 name=/srv/donnees/clients.csv inode=25435 dev=fe:01 mode=file,644 ouid=root ogid=root [...]
type=SYSCALL msg=audit(30/11/2026 22:21:41.052:648) : arch=x86_64 syscall=openat success=yes exit=3 a0=AT_FDCWD a2=O_RDONLY [...] auid=support uid=support gid=support [...] comm=cat exe=/usr/bin/cat subj=unconfined key=lecture_donnees_clients
```

Le champ `auid=support` confirme que cette lecture vient bien du compte compromis, pas d'un processus système légitime (une sauvegarde planifiée, par exemple, aurait un `auid` différent). C'est cette preuve précise qui déclenchera les obligations réglementaires de la partie 10.

### 3.5 Construire la chronologie

En recoupant `auth.log` (partie 3) et `auditd` (ci-dessus), la chronologie de l'incident s'écrit :

| Heure (CET) | Source | Fait |
|---|---|---|
| 22:21:03 | journal d'Hydra (`incidents-attaquante`) | début de la force brute contre le compte `support` |
| 22:21:06 – 22:21:12 | `auth.log` (`incidents-cible`) | rafale d'échecs d'authentification SSH pour `support` depuis 192.168.8.200 |
| 22:21:09 | `auth.log` | première connexion réussie du compte `support` depuis 192.168.8.200 |
| 22:21:40 | `auditd` (clé `cron_modif`) | le compte `support` modifie sa table cron (ajout d'une tâche) |
| 22:21:41 | `auditd` (clé `lecture_donnees_clients`) | le compte `support` lit `/srv/donnees/clients.csv` |
| continu | — | tâche cron active toutes les 5 minutes, contact vers 192.168.8.200:4444 |

![Frise chronologique en cinq points : 22:21:03 début de la force brute, 22:21:06-12 rafale d'échecs SSH, 22:21:09 connexion réussie, 22:21:40 tâche cron posée, en continu la balise réseau](images/schema-chronologie-incident.svg){ loading=lazy }
/// caption
Trois sources (Hydra, auth.log, auditd) recoupées en une seule chronologie.
///

!!! success "Vérifier son lab"
    Avant de qualifier l'incident, s'assurer que la chronologie ci-dessus est bien reproductible depuis les seuls journaux de `incidents-cible` :

    ```text
    root@incidents-cible:~# ausearch --input /var/log/audit/audit.log -k cron_modif -i | grep -io 'auid=[a-z]*' | sort -u
    auid=support
    ```

    Si `auid` renvoie autre chose que `support` (ou rien du tout), reprendre la section 3.2 avant de continuer : la chaîne de preuve n'est pas complète.

## 4. Remplir la fiche d'incident

??? success "Proposition de fiche remplie pour ce scénario"
    | Champ | Contenu |
    |---|---|
    | **Identifiant** | INC-2026-11-30-001 |
    | **Date et heure de détection** | 2026-11-30, 22:21 CET |
    | **Détecté par** | suivi en direct de `/var/log/auth.log` (analyste) |
    | **Systèmes concernés** | `incidents-cible` (192.168.8.100) |
    | **Description** | Le compte `support`, protégé par un mot de passe faible, a été deviné par force brute SSH depuis 192.168.8.200, utilisé pour lire le fichier de données clients `/srv/donnees/clients.csv`, puis pour poser une tâche planifiée de persistance (balise réseau toutes les 5 minutes). |
    | **Indicateurs de compromission** | compte `support@incidents-cible` ; adresse source 192.168.8.200 ; techniques T1046, T1110.001, T1078.003, T1053.003 ; fichier consulté `/srv/donnees/clients.csv` ; commande de persistance `curl -s http://192.168.8.200:4444/beacon` |
    | **Gravité** | **Élevée** : compte compromis avec persistance active sur un système exposé, et lecture confirmée d'un fichier de données personnelles — voir la partie 10 pour les obligations réglementaires que cela déclenche ; pas de propagation constatée à ce stade |
    | **Actions engagées** | voir le jour 2 (confinement, éradication, restauration) |
    | **Statut** | en cours de traitement |

## 5. Questions de révision

1. Pourquoi la fiche d'incident se remplit-elle au fil de l'investigation plutôt qu'une fois celle-ci terminée ?
2. Dans ce scénario, pourquoi la gravité est-elle qualifiée d'« élevée » plutôt que de « moyenne » ?
3. Que signifie le champ `AUID` d'un événement `auditd`, et pourquoi est-il plus fiable que le champ `UID` pour retrouver l'auteur réel d'une action après un `sudo` ?
4. Un `ausearch -k <clé>` ne renvoie aucun résultat sur une machine. Cela prouve-t-il qu'aucun événement correspondant à cette clé n'existe ?

??? success "Corrigé"
    1. Parce que la mémoire est faillible et que l'investigation peut durer plusieurs heures ou plusieurs jours : consigner chaque fait au moment où il est établi, avec sa preuve (commande, capture, horodatage), évite les oublis et les approximations, et permet à une autre personne de reprendre l'incident en cours de route.
    2. Parce qu'un compte a été compromis **et** qu'une persistance a été posée sur un système exposé : le risque ne se limite pas à ce qui a déjà été constaté, il continue tant que la tâche cron n'est pas retirée. Ce serait « moyen » si le compte compromis n'avait aucun moyen de revenir (pas de persistance), et « critique » si un service essentiel était interrompu ou si une fuite de données était confirmée.
    3. `AUID` (*audit user ID*, aussi appelé *loginuid*) enregistre l'identité avec laquelle l'utilisateur **s'est connecté à l'origine**, et cette valeur ne change pas même si l'utilisateur passe ensuite root avec `sudo` ou `su`. `UID` reflète l'identité **courante** au moment de l'action, qui peut être `root` après un `sudo` : `AUID` répond donc à « qui a fait ça », quand `UID` répond seulement à « avec quels droits ».
    4. Non, pas nécessairement : une recherche peut échouer à lire le bon fichier (rotation, chemin, option manquante). Avant de conclure à l'absence d'événement, vérifier directement le fichier de journal (`grep <clé> /var/log/audit/audit.log`) ou relancer la recherche avec `--input <fichier>` explicite (voir la section 3.2).

## Ressources

- `auditd`, pages de manuel `ausearch(8)` et `auditd.conf(5)` : `man ausearch`, `man auditd.conf` (installées avec le paquet `auditd`)
- ANSSI, échelles de qualification d'incident (principe général, à adapter) : [cyber.gouv.fr](https://cyber.gouv.fr/)

Partie précédente : [3. Détecter : journaux, indicateurs, MITRE ATT&CK](03-detecter-journaux-indicateurs.md) · Partie suivante : [5. Défi du jour 1](05-defi-jour-1.md)

*[IOC]: Indicator of Compromise (indicateur de compromission)
*[AUID]: Audit User ID (identité d'origine d'une session, utilisée par auditd)
