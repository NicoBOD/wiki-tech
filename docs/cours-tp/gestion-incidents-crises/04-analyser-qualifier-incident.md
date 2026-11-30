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

Qualifier, c'est répondre à trois questions : **quoi** (quel type d'incident), **combien** (quelle étendue : un compte ? un serveur ? toute une infrastructure ?) et **à quel point c'est grave**. La grille d'exemple ci-dessous utilise quatre niveaux. Elle aide à justifier une priorité à partir de l'**impact** réel ou possible et de l'**urgence** à agir.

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
| **Indicateurs de compromission (IOC)** | adresses IP, comptes, fichiers. Noter à part les techniques MITRE ATT&CK qui décrivent les comportements |
| **Gravité** | selon l'échelle ci-dessus, avec la justification |
| **Actions engagées** | confinement, éradication, en cours ou prévues |
| **Statut** | ouvert, en cours de traitement, clos |

## 3. Reconstituer la chronologie avec `auditd`

### 3.1 Ce que `journalctl` et `auth.log` ont déjà montré

La partie 3 a repéré des services accessibles et des échecs SSH suivis d'un succès pour le compte `support`. Les événements d'audit complètent cette observation en montrant des actions de la session sur la cible.

### 3.2 Interroger `auditd` avec `ausearch`

1️⃣ Dans la console d’`incidents-cible` à l'état `01-attaque-simulee`, ouvrir un terminal administrateur avec `sudo -i`. Le caractère `#` dans l'invite indique ici le compte administrateur `root`. Si l'état préparé est indisponible, lire les sorties ci-dessous et remplir la fiche de la section 4.

```text
adminlab@incidents-cible:~$ sudo -i
root@incidents-cible:~#
```

Chercher les événements associés à la clé `cron_modif` définie à la préparation.

!!! note "Préciser le fichier de journal"
    Si la recherche simple renvoie `<no matches>`, vérifier la source avant de conclure à l'absence de trace. `--input` indique à `ausearch` le fichier à lire. L'option `-i` traduit certaines valeurs numériques, comme l'identifiant du compte, en noms lisibles.

```text
root@incidents-cible:~# ausearch --input /var/log/audit/audit.log -k cron_modif -i

type=SYSCALL msg=audit(30/11/2026 23:44:01.539:1788) : arch=x86_64 syscall=openat success=yes exit=3 [...] auid=support uid=support gid=support [...] comm=crontab exe=/usr/bin/crontab subj=unconfined key=cron_modif
type=SYSCALL msg=audit(30/11/2026 23:44:01.631:1789) : arch=x86_64 syscall=fchmod success=yes exit=0 [...] auid=support uid=support gid=support [...] comm=crontab exe=/usr/bin/crontab subj=unconfined key=cron_modif
type=SYSCALL msg=audit(30/11/2026 23:44:01.631:1790) : arch=x86_64 syscall=rename success=yes exit=0 [...] auid=support uid=support gid=support [...] comm=crontab exe=/usr/bin/crontab subj=unconfined key=cron_modif
```

Un **appel système** est une action qu'un programme demande au noyau, par exemple ouvrir un fichier (`openat`), modifier ses droits (`fchmod`) ou le renommer (`rename`). Ces trois opérations correspondent à l'enregistrement de la table cron. Le champ `auid=support` rattache les opérations à la session ouverte avec le compte `support`.

!!! question "Pourquoi lire `auid` ?"
    `auid` désigne l'identité de connexion enregistrée pour la session. Cette identité reste visible lors d'une action effectuée ensuite avec `sudo`. Elle identifie un compte, dont le titulaire peut être différent de la personne qui l'a utilisé pendant l'incident.

### 3.3 Lire la crontab elle-même

```bash
crontab -l -u support
```

Lire la fréquence et l'adresse de destination de la tâche (voir [partie 3](03-detecter-journaux-indicateurs.md#34-reperer-la-tache-planifiee)). L'adresse de destination est un **indicateur de compromission** dans le contexte de cet incident. Chercher des événements comparables sur d'autres machines aiderait à évaluer une éventuelle propagation.

### 3.4 Vérifier l'accès aux données

La règle `lecture_donnees_clients` posée en partie 2 enregistre l'ouverture du fichier en lecture. Dans l'extrait, les lignes `SYSCALL` et `PATH` appartiennent au même événement. Le numéro `1785`, après l'horodatage, permet de les rapprocher.

```text
root@incidents-cible:~# ausearch --input /var/log/audit/audit.log -k lecture_donnees_clients -i

type=SYSCALL msg=audit(30/11/2026 23:44:01.539:1785) : arch=x86_64 syscall=openat success=yes exit=3 a0=AT_FDCWD […] a2=O_RDONLY […] auid=support […] comm=cat […] key=lecture_donnees_clients
type=PATH msg=audit(30/11/2026 23:44:01.539:1785) : item=0 name=/srv/donnees/clients.csv […]
```

`success=yes` et `O_RDONLY` indiquent que le processus `cat` a ouvert le fichier en lecture avec succès. Ce constat documente un accès non autorisé dans le scénario. Pour établir une **exfiltration**, c'est-à-dire une sortie de données hors du système autorisé, il faudrait des preuves supplémentaires, par exemple un relevé de transfert.

### 3.5 Construire la chronologie

En recoupant `auth.log` (partie 3) et `auditd` (ci-dessus), la chronologie de l'incident s'écrit :

| Heure du 30 novembre 2026 (UTC+1) | Source | Fait |
|---|---|---|
| 23:43:56 | `auth.log` | Début de la série de refus SSH pour `support` depuis 192.168.8.200 dans l'extrait |
| 23:43:58 | `auth.log` | Premier succès SSH de l'extrait (processus 4954, port source 35332). La session se ferme avant 23:44. |
| 23:44:01.506 | `auth.log` | Nouveau succès depuis la même adresse (processus 4991, port source 35352) |
| 23:44:01.539 | `auditd` (événement 1785) | Ouverture en lecture de `/srv/donnees/clients.csv` par un processus de la session `support` |
| 23:44:01.631 | `auditd` (événement 1790) | Enregistrement de la table cron dans une session du compte `support` |
| Après la modification | Table cron | Une tâche prévoit un contact toutes les cinq minutes avec 192.168.8.200 sur le port 4444 |

![Quatre traces ordonnées : refus SSH, succès SSH, ouverture du fichier clients, puis modification de la table cron](images/schema-chronologie-incident.svg){ loading=lazy }
/// caption
La frise montre le premier succès SSH et les deux actions relevées dans l'audit. Le tableau détaille la deuxième connexion qui précède ces actions.
///

!!! success "Vérifier son lab"
    Comparer les sources `auth.log` et `auditd`, puis lire la tâche dans la table cron. Pour le fichier clients et la table cron, vérifier le compte et l'heure dans le même événement d'audit. Si les heures diffèrent de l'exemple, utiliser celles de la VM et indiquer le fuseau. Avec les extraits, séparer dans la fiche le constat établi et les hypothèses restant à confirmer.

## 4. Remplir la fiche d'incident

??? success "Proposition de fiche remplie pour ce scénario"
    | Champ | Contenu |
    |---|---|
    | **Identifiant** | INC-2026-11-30-001 |
    | **Date et heure de détection** | 2026-11-30, 23:43:56 (UTC+1), premier refus retenu dans l'exemple |
    | **Détecté par** | analyse de `/var/log/auth.log` |
    | **Systèmes concernés** | `incidents-cible` (192.168.8.100) |
    | **Description** | Le journal montre des refus puis un succès SSH pour `support` depuis 192.168.8.200. L'audit établit ensuite une ouverture du fichier clients en lecture et un changement de la table cron. Le scénario attribue la connexion à une devinette de mot de passe. |
    | **Indicateurs de compromission** | compte `support@incidents-cible`, adresse source 192.168.8.200, tâche planifiée inconnue. Comportements associés à T1046, T1110.001, T1078.003 et T1053.003. |
    | **Gravité** | **Élevée** : compte compromis avec persistance active sur un système exposé, et accès en lecture à un fichier de données fictives. L'étendue reste à vérifier. La partie 10 applique le raisonnement réglementaire à un cas réel comparable. |
    | **Actions engagées** | voir le jour 2 (confinement, éradication, restauration) |
    | **Statut** | en cours de traitement |

## 5. Questions de révision

1. Pourquoi la fiche d'incident se remplit-elle au fil de l'investigation plutôt qu'une fois celle-ci terminée ?
2. Dans ce scénario, pourquoi la gravité est-elle qualifiée d'« élevée » plutôt que de « moyenne » ?
3. Que signifie le champ `AUID` d'un événement `auditd`, et pourquoi est-il plus fiable que le champ `UID` pour retrouver l'auteur réel d'une action après un `sudo` ?
4. Un `ausearch -k <clé>` ne renvoie aucun résultat sur une machine. Cela prouve-t-il qu'aucun événement correspondant à cette clé n'existe ?

??? success "Corrigé"
    1. Parce que la mémoire est faillible et que l'investigation peut durer plusieurs heures ou plusieurs jours : consigner chaque fait au moment où il est établi, avec sa preuve (commande, capture, horodatage), évite les oublis et les approximations, et permet à une autre personne de reprendre l'incident en cours de route.
    2. Parce qu'un compte a été compromis **et** qu'une persistance a été posée sur un système exposé : le risque ne se limite pas à ce qui a déjà été constaté, il continue tant que la tâche cron n'est pas retirée.  L'accès au fichier élargit l'impact à évaluer. La gravité peut être revue si d'autres systèmes sont touchés ou si une sortie de données est établie.
    3. `AUID` (*audit user ID*, aussi appelé *loginuid*) enregistre l'identité avec laquelle l'utilisateur **s'est connecté à l'origine**, et cette valeur ne change pas même si l'utilisateur passe ensuite root avec `sudo` ou `su`. `UID` reflète l'identité **courante** au moment de l'action, qui peut être `root` après un `sudo` : `AUID` rattache l'action à un compte de connexion. Les champs d'identité courante, notamment `euid`, renseignent sur l'identité effective du programme.
    4. Non, pas nécessairement, comme l'explique la section 3.2 : avant de conclure à l'absence d'événement, vérifier directement le fichier de journal (`grep <clé> /var/log/audit/audit.log`) ou relancer la recherche avec `--input <fichier>` explicite.

## Ressources

- `auditd`, pages de manuel `ausearch(8)` et `auditd.conf(5)` : `man ausearch`, `man auditd.conf` (installées avec le paquet `auditd`)
- ANSSI, échelles de qualification d'incident (principe général, à adapter) : [cyber.gouv.fr](https://cyber.gouv.fr/)

Partie précédente : [3. Détecter : journaux, indicateurs, MITRE ATT&CK](03-detecter-journaux-indicateurs.md) · Partie suivante : [5. Défi du jour 1](05-defi-jour-1.md)

*[IOC]: Indicator of Compromise (indicateur de compromission)
*[AUID]: Audit User ID (identité d'origine d'une session, utilisée par auditd)
