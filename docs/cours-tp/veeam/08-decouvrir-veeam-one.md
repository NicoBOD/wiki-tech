---
title: "Découvrir Veeam ONE 13.2 : supervision, architecture et licences"
date: 2026-12-02
author: Nicolas BODAINE
tags:
  - sauvegarde
  - supervision
  - veeam
  - veeam-one
  - cours
difficulty: débutant
os: Veeam ONE 13.2, Windows Server 2025
status: publié
---

# Découvrir Veeam ONE 13.2

!!! abstract "Résumé"
    Avoir des sauvegardes qui tournent ne suffit pas : encore faut-il savoir **en temps réel** si un dépôt se remplit trop vite, si un hyperviseur sature en mémoire, si un instantané oublié menace un disque ou si un job a échoué pendant la nuit.

    Ce cours présente **Veeam ONE 13.2**, l'outil de supervision, d'alerte et de rapports de la suite **Veeam Data Platform**. Il explique ses avantages face à un suivi manuel, détaille son architecture à deux bases (SQL Server et PostgreSQL), précise les limites de la **Community Edition**, et compare la supervision d'un environnement **VMware vSphere**, d'un environnement **Microsoft Hyper-V** et d'un serveur **Veeam Backup & Replication**.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant |
| Durée estimée | 1 h 15 |
| Version décrite | Veeam ONE **13.2** (build 13.2.0.8221) |
| Place dans le parcours | Partie 8 sur 12 du parcours [Veeam Backup & Replication et Veeam ONE](index.md) |
| Dernière mise à jour | 2026-12-02 |

---

## 1. Présentation de Veeam ONE

**Veeam ONE** est le module de **supervision** (*monitoring*), d'**alerte** (*alerting*) et de **rapports** (*reporting*) de la suite **Veeam Data Platform**. Là où **Veeam Backup & Replication** (VBR) exécute les sauvegardes et les restaurations, Veeam ONE joue le rôle du **tableau de bord et de la tour de contrôle** de toute l'infrastructure.

![Carte mentale des six piliers de Veeam ONE 13.2 : infrastructure supervisée, performances, alertes, rapports, sécurité et licences](images/08-veeam-one/carte-mentale-veeam-one.svg){ loading=lazy }
/// caption
Vue d'ensemble des six domaines couverts par Veeam ONE 13.2.
///

Concrètement, Veeam ONE observe en continu deux mondes complémentaires :

1. **L'infrastructure de protection des données** : serveurs Veeam Backup & Replication (Windows ou Veeam Software Appliance Linux), dépôts de sauvegarde, proxies, agents Windows et Linux, sauvegardes immuables, respect des objectifs **RPO** (*Recovery Point Objective*).
2. **L'infrastructure virtualisée** : hyperviseurs **VMware vSphere** (vCenter Server et hôtes ESXi) et **Microsoft Hyper-V** (hôtes autonomes, clusters et SCVMM), ainsi que les plateformes ajoutées depuis les versions 13.1 et 13.2 (Citrix XenServer / XCP-ng, Scale Computing HyperCore, HPE Morpheus VM Essentials, Sangfor aSV, Red Hat OpenShift Virtualization, Red Hat OpenStack Services on OpenShift, VergeOS et Virtuozzo Infrastructure System).

!!! question "Quelle différence entre VBR et Veeam ONE ?"
    Une analogie simple : **Veeam Backup & Replication** est le moteur qui sauvegarde les serveurs chaque nuit ; **Veeam ONE** est le tableau de bord d'avion qui affiche la température moteur, le niveau de carburant restant, allume un voyant rouge avant la panne et imprime le carnet de vol pour les audits.

### 1.1 Pourquoi ne pas se contenter de la console VBR ?

La console de Veeam Backup & Replication affiche bien l'état des jobs (vert, jaune, rouge) et envoie des e-mails de fin de tâche. Mais dès qu'une infrastructure dépasse quelques serveurs, ce suivi manuel montre vite ses limites :

| Besoin quotidien | Console VBR seule | Avec Veeam ONE |
|---|---|---|
| Savoir si une VM n'est protégée par **aucun** job | Vérification manuelle longue et source d'oubli | Rapport *Protected VMs* et alarme automatique sur les machines non sauvegardées |
| Voir qu'un dépôt sera plein dans 12 jours | On découvre l'erreur quand le job échoue | Suivi de tendance et alarme préventive avant la saturation |
| Repérer un instantané (*snapshot* / *checkpoint*) oublié depuis 15 jours | Invisible dans VBR | Alarme dédiée (*VM snapshot size / age*) et rapport de nettoyage |
| Diagnostiquer un ralentissement CPU ou RAM sur un hyperviseur | Hors périmètre de VBR | Graphiques temps réel et historiques sur les hôtes, VM et stockages |
| Prouver à un auditeur ou à la direction que toutes les sauvegardes respectent le RPO | Captures manuelles laborieuses | Rapports standards PDF, Word ou **XLSX** planifiés automatiquement chaque semaine |
| Superviser plusieurs serveurs VBR et plusieurs sites | Connexion séparée sur chaque serveur | Console unique qui agrège tous les serveurs |

---

## 2. Les avantages de Veeam ONE pour la supervision

Déployer Veeam ONE apporte cinq bénéfices directs à une équipe d'exploitation :

1. **Passer du mode réactif au mode proactif.** Plutôt que d'apprendre une panne par un appel utilisateur ou un échec de sauvegarde à 3 h du matin, plus de **300 alarmes prédéfinies** (issues des bonnes pratiques VMware, Microsoft et Veeam) préviennent dès qu'un seuil critique approche (espace disque, mémoire hôte, latence stockage, échec de job, expiration de licence).
2. **Corréler virtualisation et sauvegarde dans un seul outil.** Lorsqu'une sauvegarde ralentit brutalement, Veeam ONE permet de voir immédiatement si la cause est côté dépôt, côté réseau ou côté hyperviseur (par exemple un hôte saturé en CPU ou en entrées/sorties disque).
3. **Optimiser les ressources et éviter le gaspillage.** Les rapports d'évaluation (*Undersized VMs*, *Oversized VMs*, *Idle VMs*) repèrent les machines virtuelles surdimensionnées qui immobilisent de la RAM inutilement et celles qui manquent de ressources.
4. **Renforcer la détection face aux rançongiciels.** Le **Threat Center** surveille les comportements anormaux (explosion soudaine de la taille d'une sauvegarde incrémentielle, activité suspecte, état de l'immuabilité) et s'appuie sur *Veeam Intelligent Diagnostics* (VID) pour détecter des erreurs connues dans les journaux avant qu'elles ne bloquent les restaurations.
5. **Automatiser le reporting vers les métiers et la direction.** Les rapports standards s'exécutent à la demande ou selon un calendrier récurrent (quotidien, hebdomadaire, mensuel) et se livrent automatiquement par e-mail ou dans un dossier partagé.

!!! tip "Supervision sans agent sur les hyperviseurs"
    Veeam ONE n'installe **aucun agent** sur les hôtes VMware ESXi ni sur les machines virtuelles invitées : il interroge les API officielles (vCenter/ESXi en HTTPS, Hyper-V en WMI/RPC). Sur les serveurs Veeam Backup & Replication 13+, la collecte passe par le service dédié **Veeam Analytics Service**.

---

## 3. Architecture et composants de Veeam ONE 13.2

Contrairement à Veeam Backup & Replication 13 qui existe désormais sous forme d'appliance Linux, **Veeam ONE 13.2 s'installe exclusivement sur Windows** (Windows Server 2019, 2022 ou 2025, ou Windows 10/11 64 bits pour un poste de test).

![Schéma d'architecture de Veeam ONE 13.2 en déploiement All-in-One : clients, services Windows, bases SQL Server et PostgreSQL, et cibles supervisées](images/08-veeam-one/schema-architecture-veeam-one.svg){ loading=lazy }
/// caption
Architecture All-in-One de Veeam ONE 13.2 et flux réseau vers les cibles supervisées.
///

### 3.1 Les composants logiciels

| Composant | Rôle |
|---|---|
| **Veeam ONE Server** | Cœur de la plateforme : héberge le service de collecte (*Monitoring Service*), le moteur d'alarmes et le service de rapports (*Reporting Service*). |
| **Veeam ONE Web Services** | Site web hébergé sous IIS (port HTTPS **1239** par défaut) qui sert le **Veeam ONE Web Client** (tableaux de bord, Threat Center, catalogue de rapports et planification). |
| **Veeam ONE Client** | Application Windows dédiée à la supervision temps réel, aux courbes de performance détaillées, à l'inventaire (*Virtual Infrastructure*, *Data Protection*, *Business View*) et à la gestion fine des alarmes (*Alarm Management*). |
| **Veeam Analytics Service** | Introduit en version 13, ce service remplace les anciens agents de collecte sur les serveurs Veeam Backup & Replication (port TCP **2805**). |
| **Microsoft SQL Server** | Base principale stockant la configuration, les objets supervisés, les alarmes et les métriques. L'installeur inclut **SQL Server Express** (limité à 10 Go par base, suffisant pour un lab ou une petite infrastructure). |
| **PostgreSQL** | **Nouveauté majeure de la génération 13** : une seconde base de données, dédiée au moteur de rapports HTML5 (qui remplace définitivement l'ancien SQL Server Reporting Services / SSRS). Elle accélère la génération des rapports lourds et s'installe automatiquement avec l'assistant. |

### 3.2 Deux scénarios de déploiement

- **Déploiement *All-in-One* (tout-en-un)** : tous les composants (Server, Web Services, Client, SQL Express et PostgreSQL) sont installés sur **une seule machine**. C'est le mode recommandé pour les petites et moyennes infrastructures, les démonstrations et la Community Edition.
- **Déploiement *Custom* (distribué)** : les rôles sont répartis sur plusieurs serveurs dédiés (un serveur Veeam ONE Server, un serveur Web Services, une instance SQL Server Standard/Enterprise externe et un serveur PostgreSQL dédié). Ce mode est réservé aux grandes infrastructures (et nécessite une licence payante ou d'évaluation).

### 3.3 Nouveautés clés des versions 13.0, 13.1 et 13.2

| Version | Principales évolutions |
|---|---|
| **13.0** | Nouveau moteur de rapports **HTML5** (fin de SSRS), base dédiée **PostgreSQL**, remplacement des anciens agents de collecte par le **Veeam Analytics Service**, file de téléchargement des rapports en arrière-plan. |
| **13.1** | Authentification **MFA** (Web Client et Client Windows), **SSO SAML**, rôles **RBAC** (*Backup Administrator* par périmètre), tableau de bord *Veeam Intelligent Diagnostics*, affichage des alarmes Veeam ONE directement dans la console VBR. |
| **13.2** | **Export natif au format Excel (`.xlsx`)** dans les rapports, nouveaux widgets de tableau de bord, support élargi (Red Hat OpenShift Virtualization, OpenStack RHOSO, VergeOS, Virtuozzo) et suivi des *Application Backup Repositories*. |

### 3.4 Ports réseau essentiels

| Port | Protocole | Source → Destination | Usage |
|---|---|---|---|
| **1239** | TCP (HTTPS) | Navigateur → Veeam ONE Web Services | Accès au **Veeam ONE Web Client** |
| **2714** | TCP | Veeam ONE Client → Veeam ONE Server | Supervision temps réel (Monitoring Service) |
| **2741** | TCP | Web Services ↔ Veeam ONE Server | API web interne |
| **2742** | TCP | Web Services ↔ Reporting Service | Exécution des rapports |
| **2743** | TCP | Veeam ONE Caching Service | Mise en cache des données de performance |
| **2805** | TCP | Veeam ONE ↔ Serveur VBR | Collecte *Veeam Analytics Service* |
| **443** | TCP (HTTPS) | Veeam ONE → Appliance VBR 13+ | Enregistrement initial du serveur VBR |
| **1433** | TCP | Veeam ONE Server → SQL Server | Base de données principale (si distante) |
| **5432** | TCP | Veeam ONE Server → PostgreSQL | Base de rapports (si distante) |
| **443 / 5989** | TCP | Veeam ONE → vCenter / ESXi | Collecte VMware vSphere (HTTPS et CIM) |
| **135, 445 + RPC dyn.** | TCP | Veeam ONE → Hôte Hyper-V | Collecte Microsoft Hyper-V (WMI et registre distant) |

---

## 4. Éditions, licences et règle de compatibilité

Veeam ONE utilise **la même image ISO** quelle que soit l'édition. Sans fichier de licence (`.lic`), le logiciel démarre automatiquement en **Veeam ONE Community Edition**, gratuite et sans date d'expiration.

| Critère | Community Edition (gratuite) | Éditions payantes (VDP Advanced / Premium) ou Évaluation 30 j |
|---|---|---|
| **Coût et durée** | Gratuit, illimité dans le temps | Licence par charge de travail (*Veeam Universal License*) |
| **Nombre de workloads VBR** | **10 workloads maximum** (VM, agents Windows/Linux, partages NAS) | Selon le volume de licence |
| **Supervision hyperviseur & VBR** | Incluse (Hyper-V, VMware, VBR) | Incluse sans restriction |
| **Alarmes prédéfinies & personnalisées** | Incluses (300+ alarmes) | Incluses + actions de remédiation avancées |
| **Rapports standards & exports manuels** | Inclus (aperçu HTML5, export manuel PDF, Word, Excel) | Inclus |
| **Planification automatique des rapports** | Assistant visible mais **exécution bloquée** (licence d'évaluation ou payante requise) | Incluse (livraison dossier, partage ou e-mail SMTP) |
| **Historique des performances** | **7 jours** dans la console, **24 heures** dans les rapports | Historique complet (mois / années) |
| **Planification de capacité (*Deployment Projects*)** | Indisponible | Disponible |
| **Déploiement distribué (*Custom*)** | Indisponible (*All-in-One* uniquement) | Disponible |
| **Support officiel Veeam** | Communautaire uniquement | Support technique 24/7 |

!!! warning "Règle d'or de compatibilité des versions : Veeam ONE ≥ VBR"
    La version de **Veeam ONE** doit **toujours être supérieure ou égale** à la version de **Veeam Backup & Replication** supervisée.

    - **Veeam ONE 13.2** supervise sans difficulté un serveur **VBR 13.1** (c'est le cas dans les TP suivants) ou **VBR 12**.
    - À l'inverse, un serveur **Veeam ONE 12** ne peut **pas** superviser un serveur **VBR 13**. Lors d'une mise à jour en entreprise, on met donc **toujours à jour Veeam ONE avant Veeam Backup & Replication**.

---

## 5. Superviser une infrastructure virtualisée : VMware vSphere vs Microsoft Hyper-V

Le cœur de Veeam ONE est sa capacité à superviser en profondeur les deux grands hyperviseurs d'entreprise : **VMware vSphere** et **Microsoft Hyper-V**. Même si les concepts restent proches (hôtes physiques, machines virtuelles, CPU, RAM, stockage, réseau), la manière de s'y connecter et certains indicateurs diffèrent.

### 5.1 Comparatif technique

| Aspect | VMware vSphere | Microsoft Hyper-V |
|---|---|---|
| **Point de connexion recommandé** | **vCenter Server** (ou un hôte ESXi autonome pour un petit site) | **Hôte Hyper-V** autonome, **cluster de basculement** (*Failover Cluster*) ou **SCVMM** |
| **Protocole de collecte** | API **HTTPS (TCP 443)** + CIM XML (TCP 5989 pour le matériel ESXi) | **WMI** (*Windows Management Instrumentation*) et registre distant (TCP 135, 445 et ports RPC dynamiques 49152–65535) |
| **Compte nécessaire** | Compte vCenter/ESXi avec privilèges de lecture (`Datastore.Browse`, `Global.Licenses`, `Host.CIM`, `Virtual machine.Interaction`, tags vSphere) | Membre des groupes locaux **Hyper-V Administrators**, **Performance Monitor Users** et **Distributed COM Users** (ou Administrateur local en lab / cluster) + droits WMI distants |
| **Unités de stockage** | **Datastores** (VMFS, NFS, vSAN) | **Volumes locaux**, partages **SMB 3.0** et **CSV** (*Cluster Shared Volumes*) |
| **Instantanés à surveiller** | **Snapshots** (fichiers delta `.vmdk`) | **Checkpoints** (fichiers `.avhdx`) |
| **Gestion avancée de la RAM** | *Ballooning*, *Swap* ESXi, *Transparent Page Sharing* | **Mémoire dynamique** (*Dynamic Memory* : demande mémoire vs mémoire assignée) |
| **Indicateur CPU clé** | **CPU Ready** (temps pendant lequel une VM prête à s'exécuter attend un cœur physique) | **Hypervisor CPU Wait Time / Total Run Time** |

### 5.2 Les 5 indicateurs à surveiller en priorité sur un hyperviseur

1. **Contention CPU** : un pourcentage d'utilisation CPU élevé sur un hôte n'est pas forcément grave, mais si les VM attendent leur tour (*CPU Ready* > 5 % sur VMware, ou *Wait Time* élevé sur Hyper-V), les applications deviennent visiblement lentes.
2. **Pression mémoire** : sur VMware, l'apparition de *ballooning* ou de *swap* indique que l'hôte manque de RAM physique. Sur Hyper-V, un ratio *Memory Demand > Memory Assigned* sur la mémoire dynamique signale la même tension.
3. **Saturation et latence du stockage** : un datastore ou un volume CSV plein au-delà de **85–90 %** empêche la création de nouveaux *snapshots* lors des sauvegardes et peut figer les VM en écriture. Une latence disque durablement supérieure à **20 ms** dégrade toutes les VM hébergées.
4. **Snapshots / Checkpoints anciens ou volumineux** : un instantané oublié pendant plusieurs semaines grossit à chaque écriture, dégrade les performances disque et rend sa suppression ultérieure longue et risquée.
5. **VM non protégées ou hors RPO** : croiser l'inventaire hyperviseur avec celui de VBR permet de repérer en un clic une nouvelle VM mise en production qui n'a pas encore été ajoutée à un job de sauvegarde.

---

## 6. Mise en pratique : étude de cas

Avant de passer à l'installation dans la partie suivante, voici deux situations courantes en entreprise.

### Exercice 1 — Choisir l'édition et l'ordre de mise à jour

Une PME exploite un serveur **Veeam Backup & Replication 13.1** qui sauvegarde **8 serveurs** (5 VM Hyper-V et 3 serveurs physiques avec agents), ainsi qu'un hôte Hyper-V autonome. L'équipe souhaite superviser son infrastructure sans budget logiciel supplémentaire, recevoir des alertes en cas de saturation disque et envoyer chaque lundi matin un rapport PDF des sauvegardes à la direction. Elle prévoit aussi de passer VBR en version **13.2** le mois prochain.

1. Quelle édition de Veeam ONE suffit pour ce besoin ? Quelle limite faudra-t-il garder en tête ?
2. Quelle version de Veeam ONE installer dès aujourd'hui pour préparer le passage de VBR en 13.2 ?
3. Quel scénario de déploiement choisir (*All-in-One* ou *Custom*) ?

??? success "Réponse"
    1. **Veeam ONE Community Edition** couvre la supervision des **8 workloads** (sous le plafond gratuit de 10), les alertes et les **rapports standards à la demande** (exports PDF, Word, Excel). En revanche, **l'exécution automatique d'un rapport planifié** (envoi automatique chaque lundi matin) n'est pas autorisée en Community Edition : pour cette fonction précise, il faut soit une licence **Veeam Data Platform Advanced** (ou une clé d'évaluation 30 jours pour tester), soit générer et exporter le rapport manuellement. L'historique des performances en Community Edition est aussi limité à **7 jours** dans la console (et **24 heures** dans les rapports).
    2. Il faut installer **Veeam ONE 13.2** dès aujourd'hui : il supervise déjà VBR 13.1 sans problème, et respectera la règle **Veeam ONE ≥ VBR** lorsque VBR passera en 13.2 (alors qu'un Veeam ONE 13.1 bloquerait la montée de version de VBR).
    3. Le déploiement **All-in-One** (seul autorisé en Community Edition, et largement dimensionné pour 8 workloads).

### Exercice 2 — Diagnostiquer le bon niveau de supervision

Dans une entreprise équipée de VMware vSphere et de VBR, les utilisateurs signalent que l'ERP est très lent chaque matin entre 9 h et 11 h, alors que tous les jobs de sauvegarde de la nuit sont « verts ».

1. Pourquoi la console VBR ne montre-t-elle aucune anomalie ?
2. Quels trois indicateurs vérifier en premier dans Veeam ONE côté infrastructure virtualisée ?

??? success "Réponse"
    1. La console VBR ne supervise que les tâches de sauvegarde et de réplication : si les sauvegardes nocturnes ont réussi, tout est au vert côté VBR, même si l'hyperviseur souffre en journée.
    2. Dans Veeam ONE (vue *Virtual Infrastructure*), vérifier en priorité :
        - le **CPU Ready** et la charge CPU de la VM ERP et de son hôte ESXi ;
        - la **mémoire** (présence de *ballooning* ou de *swap* sur l'hôte) ;
        - la **latence stockage** du datastore et la présence éventuelle d'un **snapshot oublié** ou d'une tâche lourde sur une VM voisine.

---

## 7. Questions de révision

1. Quelle est la principale différence de rôle entre **Veeam Backup & Replication** et **Veeam ONE** ?
2. Pourquoi **Veeam ONE 13.2** installe-t-il désormais **deux moteurs de base de données** (Microsoft SQL Server et PostgreSQL) ?
3. Sur quel port HTTPS accède-t-on par défaut au **Veeam ONE Web Client**, et quelle est la différence d'usage entre le **Web Client** et le **Veeam ONE Client** ?
4. Citez deux limites précises de **Veeam ONE Community Edition** par rapport à une édition payante.
5. Pourquoi doit-on toujours mettre à jour **Veeam ONE avant Veeam Backup & Replication** ?
6. Quel protocole principal utilise Veeam ONE pour collecter les métriques d'un hôte **VMware ESXi/vCenter**, et quel protocole utilise-t-il pour un hôte **Microsoft Hyper-V** ?

??? success "Corrigé"
    1. **VBR** exécute les opérations de sauvegarde, réplication et restauration. **Veeam ONE** supervise en continu les performances, détecte les anomalies via des alarmes proactives et génère/planifie des rapports d'audit et de capacité.
    2. **SQL Server** conserve la configuration, les objets supervisés, les alarmes et les métriques de monitoring, tandis que **PostgreSQL** alimente le nouveau moteur de rapports **HTML5** (qui remplace SSRS depuis la version 13) pour accélérer la génération des rapports.
    3. Le **Veeam ONE Web Client** écoute par défaut sur le port **TCP 1239 (HTTPS)** ; il sert aux tableaux de bord, au Threat Center, à l'exécution et à la planification des rapports. Le **Veeam ONE Client** (application Windows, port 2714) sert à la supervision temps réel, aux graphiques détaillés et à la configuration des alarmes.
    4. Parmi les limites de la Community Edition : plafond de **10 workloads** VBR supervisés, historique de performance limité à **7 jours** dans la console (et **24 h** dans les rapports), **livraison planifiée automatique des rapports bloquée**, impossibilité d'utiliser les *Deployment Projects* (simulation de capacité) et déploiement limité au mode *All-in-One*.
    5. Parce que la matrice de compatibilité Veeam impose **Veeam ONE ≥ VBR** : un Veeam ONE plus ancien refuse de collecter les données d'un serveur VBR plus récent.
    6. **HTTPS (port TCP 443)** (plus CIM TCP 5989 pour le matériel) côté **VMware vSphere**, contre **WMI / RPC (ports TCP 135, 445 et ports dynamiques)** côté **Microsoft Hyper-V**.

---

## Ressources

- [Veeam ONE 13.2 Monitoring Guide](https://helpcenter.veeam.com/docs/one/monitor/overview.html) — documentation officielle complète (supervision, alarmes, vues temps réel).
- [Veeam ONE 13.2 Deployment Guide](https://helpcenter.veeam.com/docs/one/deployment/overview.html) — prérequis système, ports réseau et scénarios d'installation.
- [Veeam ONE 13.2 Release Notes](https://helpcenter.veeam.com/rn/veeam_one_13_2_release_notes.html) — nouveautés détaillées de la version 13.2.

---

Partie précédente : [7. Sauvegarder vers Azure Blob Storage](07-sauvegarder-vers-azure-blob.md) · Partie suivante : [9. Installer et configurer Veeam ONE 13.2](09-installer-configurer-veeam-one.md)

*[CIM]: Common Information Model
*[CSV]: Cluster Shared Volume
*[IIS]: Internet Information Services
*[MFA]: Multi-Factor Authentication (authentification multifacteur)
*[RBAC]: Role-Based Access Control (contrôle d'accès basé sur les rôles)
*[RPC]: Remote Procedure Call
*[RPO]: Recovery Point Objective (perte maximale de données admissible)
*[SAML]: Security Assertion Markup Language
*[SCVMM]: System Center Virtual Machine Manager
*[SSO]: Single Sign-On (authentification unique)
*[SSRS]: SQL Server Reporting Services
*[VBR]: Veeam Backup & Replication
*[VDP]: Veeam Data Platform
*[VID]: Veeam Intelligent Diagnostics
*[WMI]: Windows Management Instrumentation
