---
title: "Créer et planifier des rapports dans Veeam ONE 13.2"
date: 2026-12-02
author: Nicolas BODAINE
tags:
  - sauvegarde
  - supervision
  - veeam
  - veeam-one
  - rapports
  - travaux-pratiques
difficulty: débutant
os: Veeam ONE 13.2, Windows Server 2025
status: publié
---

# Créer et planifier des rapports

!!! abstract "Résumé"
    Superviser en temps réel sert à réagir vite ; produire des **rapports** sert à auditer l'infrastructure, préparer les évolutions matérielles et prouver la conformité des sauvegardes à la direction ou à un auditeur.

    Ce travail pratique apprend à utiliser le **Catalogue de rapports** du **Veeam ONE Web Client** (moteur HTML5 adossé à PostgreSQL), à exécuter et interpréter des **rapports standards** (*Host Configuration*, *Configuration Assessment*, *Active Checkpoints*), à les **exporter** en **PDF**, **Word** ou **Excel (`.xlsx`)**, puis à configurer une **planification automatique** de livraison vers un dossier ou par e-mail (en précisant le comportement exact de la *Community Edition*).

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant |
| Durée estimée | 1 h 15 |
| Version décrite | Veeam ONE **13.2** (build 13.2.0.8221) |
| Place dans le parcours | Partie 11 sur 12 du parcours [Veeam Backup & Replication et Veeam ONE](index.md) |
| Machines allumées (PC 16 Go) | `pfsense-19`, `veeam-one`, `srv-hyperv` |
| Dernière mise à jour | 2026-12-02 |

---

## 1. Comprendre la chaîne de reporting dans Veeam ONE 13.2

Depuis la version 13, Veeam ONE n'utilise plus *SQL Server Reporting Services* (SSRS) : les rapports sont rendus par un moteur web alimenté par la base **PostgreSQL** (`VeeamONEWarehouse`). La production d'un rapport suit trois étapes : choisir un modèle dans le **Catalogue de rapports**, régler ses paramètres (*Étendue*, période, filtres), puis soit l'**afficher / exporter à la demande**, soit le **planifier**.

![Schéma de la chaîne de création et de planification des rapports dans Veeam ONE 13.2](images/11-rapports/schema-flux-rapports-planifies.svg){ loading=lazy }
/// caption
De la collecte SQL/PostgreSQL à l'export interactif (PDF, Word, Excel) ou la livraison planifiée.
///

---

## 2. Explorer le Catalogue de rapports standards

🌐 **Dans le Veeam ONE Web Client** (`https://veeam-one:1239`), cliquer sur **Conformité > Catalogue de rapports** dans le menu de gauche.

![Catalogue de rapports du Web Client affichant Active Checkpoints, Alarms Overview, Capacity Planning, Configuration Assessment et Host Configuration](images/11-rapports/01-catalogue-rapports.png){ loading=lazy }
/// caption
Le catalogue regroupe des dizaines de modèles prêts à l'emploi, filtrables par nom ou par balises (Hyper-V, VMware, Alarms, Audit, Backup…).
///

### Les rapports standards les plus utiles au quotidien

| Catégorie | Rapport standard | Question à laquelle il répond |
|---|---|---|
| **Inventaire & configuration** | **Host Configuration** | Quelles sont les caractéristiques matérielles, ressources disponibles et cartes réseau de chaque hôte ? |
| **Audit de bonnes pratiques** | **Configuration Assessment** | Mon infrastructure respecte-t-elle les bonnes pratiques (ratios vCPU/cœur, réseau, stockage, compatibilité) ? |
| **Hygiène des instantanés** | **Active Checkpoints** (Hyper-V) / **VM Snapshots** (VMware) | Quelles VM conservent un instantané ancien ou volumineux qui menace le stockage ? |
| **Santé & incidents** | **Alarms Overview** / **Alarms Current State Overview** | Quelles alarmes ont été les plus fréquentes et quels problèmes restent ouverts aujourd'hui ? |
| **Capacité & dimensionnement** | **Capacity Planning** / **Oversized & Undersized VMs** | Quand les ressources seront-elles saturées, et quelles VM consomment trop ou trop peu ? |
| **Sauvegarde (VBR)** | **Protected VMs** / **Backup Infrastructure Audit** / **Latest Job Status** | Toutes mes machines sont-elles couvertes par une sauvegarde réussie et conforme au RPO ? |

---

## 3. Créer, prévisualiser et exporter des rapports standards

### 3.1 Vérifier la résolution du nom `veeam-one`

!!! warning "Éviter l'erreur `DNS_PROBE_FINISHED_NXDOMAIN` à l'aperçu"
    Lors d'un clic sur **Aperçu**, Veeam ONE ouvre le visualiseur dans un nouvel onglet en utilisant le **nom d'hôte** du serveur (`https://veeam-one:1239/...`). Depuis le navigateur du PC hôte (en ayant saisi l'IP `192.168.19.56`), ajouter la ligne suivante dans le fichier `hosts` du PC hôte (`C:\Windows\System32\drivers\etc\hosts` sous Windows, `/etc/hosts` sous Linux) — ou ouvrir simplement Edge **dans** la VM `veeam-one` :

    ```text
    192.168.19.56 veeam-one
    ```

### 3.2 Paramétrer un rapport avec filtres : *Active Checkpoints*

1. 🌐 Dans **Catalogue de rapports**, cliquer sur **Active Checkpoints**.
2. Un panneau latéral **Paramètres du rapport** s'ouvre à droite :
    - **Étendue** : laisser **Objets d'infrastructure : Virtual Infrastructure** (ou cliquer sur le lien vert pour cibler uniquement `srv-hyperv`).
    - **Ancienneté du checkpoint, supérieure à** : conserver ou saisir **`1`** (valeur minimale acceptée — `0` est refusé) et choisir l'unité souhaitée (*Hours*, *Days*, *Weeks*). Si le checkpoint créé en partie 10 a moins d'une heure, un aperçu immédiat ressort vide ; il apparaîtra dès qu'il dépassera le seuil choisi.
    - Laisser cochée la case **Ignorer les VM de réplique créées par les produits Veeam**.

     ![Panneau Paramètres du rapport Active Checkpoints avec portée Virtual Infrastructure et filtre d'ancienneté](images/11-rapports/02-parametres-active-checkpoints.png){ loading=lazy }
     /// caption
     Chaque modèle de rapport expose ses propres filtres avant exécution.
     ///

3. Cliquer sur **Enregistrer vers** pour mémoriser ce rapport paramétré dans **Rapports enregistrés > My reports** (pratique pour le relancer en un clic sans re-saisir les filtres).

### 3.3 Exécuter un audit de bonnes pratiques : *Configuration Assessment*

1. 🌐 Dans **Catalogue de rapports**, cliquer sur **Configuration Assessment**.
2. Conserver les paramètres par défaut (**Virtual Infrastructure**, **All items**, **Max vCPUs per physical core : 8**), puis cliquer sur le bouton vert **Aperçu**.
3. Le rapport s'ouvre en quelques secondes (4 pages) avec un diagramme circulaire de conformité (*Passed*, *Warning*, *Not applicable*) suivi du détail de chaque règle vérifiée :

![Aperçu du rapport Configuration Assessment montrant le graphique circulaire de conformité Hyper-V (36,36 % Passed, 27,27 % Warning)](images/11-rapports/03-apercu-configuration-assessment.png){ loading=lazy }
/// caption
Le rapport Configuration Assessment évalue automatiquement les bonnes pratiques de l'hôte Hyper-V et met en évidence les points d'amélioration.
///

### 3.4 Générer et exporter *Host Configuration* (PDF, Word, Excel)

1. 🌐 Dans **Catalogue de rapports**, cliquer sur **Host Configuration**, puis cliquer sur **Aperçu**.
2. Observer la première page de synthèse (**Total number of hosts : 1**, **VMs per host : 2,00**, **Hosts per datastore : 1,00**) et passer à la page 2 (flèche `>` en haut) pour lire le détail matériel et réseau de `srv-hyperv`.

    ![Aperçu du rapport Host Configuration affichant 1 hôte, 2 VM par hôte et 1 hôte par datastore](images/11-rapports/04-apercu-host-configuration.png){ loading=lazy }
    /// caption
    Page de synthèse du rapport Host Configuration généré sur le lab.
    ///

3. Dans la barre d'outils en haut du visualiseur, cliquer sur l'icône de disquette (menu **Export**). Trois formats interactifs sont immédiatement proposés : **Excel**, **PDF** et **Word**.

    ![Menu d'export du visualiseur de rapport proposant Excel, PDF et Word](images/11-rapports/05-menu-export-formats.png){ loading=lazy }
    /// caption
    Export manuel à la demande en Excel, PDF ou Word directement depuis l'aperçu.
    ///

4. Cliquer sur **PDF** puis sur **Excel** pour télécharger les deux fichiers et vérifier que les tableaux s'ouvrent proprement.

---

## 4. Planifier l'exécution automatique d'un rapport

En entreprise, personne ne génère manuellement vingt rapports tous les lundis matin : on configure une **planification** qui génère et dépose automatiquement les fichiers dans un dossier partagé (ou les envoie par e-mail aux responsables).

### 4.1 Préparer le dossier de destination sur `veeam-one`

🪟 **Sur `veeam-one`** (PowerShell Administrateur), créer un dossier local dédié (et un partage SMB optionnel) pour recevoir les rapports générés :

```powershell title="Créer le dossier de destination des rapports planifiés"
New-Item -ItemType Directory -Force -Path C:\Rapports-VeeamONE | Out-Null
New-SmbShare -Name Rapports-VeeamONE -Path C:\Rapports-VeeamONE -FullAccess "Administrateurs"
```

### 4.2 Configurer l'assistant *Ajouter une planification de rapport*

🌐 **Dans le Veeam ONE Web Client**, ouvrir **Catalogue de rapports > Host Configuration**, puis cliquer sur **Planifier** en bas du panneau latéral. L'assistant déroule **4 à 6 étapes** :

1. **Général** : saisir le nom **`Audit Hebdo Hyper-V`** et conserver le dossier **`My reports`** (le rapport est enregistré automatiquement dans *Rapports enregistrés* avant d'être planifié) → **Suivant**.

    ![Étape Général de l'assistant Ajouter une planification de rapport avec Audit Hebdo Hyper-V](images/11-rapports/06-planification-general.png){ loading=lazy }
    /// caption
    Nommage et classement du rapport dans le dossier My reports.
    ///

2. **Planification** : choisir la fréquence souhaitée — ici **Quotidiennement à : `09:00`** pour les tests du lab (pour un véritable rythme hebdomadaire, cliquer sur *Jours : Tous les jours* et ne cocher que *Lundi* ; on peut aussi choisir *Périodiquement toutes les N heures* ou *Mensuellement*, par exemple le premier lundi du mois) → **Suivant**.

    ![Étape Planification proposant une exécution périodique, quotidienne ou mensuelle](images/11-rapports/07-planification-horaire.png){ loading=lazy }
    /// caption
    Réglage de la récurrence (périodique, quotidienne ou mensuelle).
    ///

3. **Remise** :
    - **Décocher** *Envoyer par e-mail* (un bandeau jaune rappelle qu'aucun serveur SMTP n'est configuré dans le lab ; en entreprise, cocher cette case ouvre l'étape **Destinataires** pour saisir les adresses e-mail).
    - **Cocher** **Enregistrer dans un dossier** et **décocher** *Exécuter un script après la génération du rapport*.
    - Sous **Type de format**, cocher **PDF** (A4, Paysage) **et** **XLSX** (l'export natif Excel introduit en version 13.2 ; les formats *MS Word*, *CSV* et *XML* sont aussi disponibles) → **Suivant**.

     ![Étape Remise configurée pour enregistrer dans un dossier aux formats PDF et XLSX](images/11-rapports/08-planification-remise.png){ loading=lazy }
     /// caption
     Choix du mode de remise (dossier cible) et des formats PDF + XLSX.
     ///

4. **Dossier cible** : saisir **`C:\Rapports-VeeamONE`** (ou un partage réseau UNC du type `\\serveur\Rapports-VeeamONE` avec identifiants dédiés si la destination est distante) → cliquer sur **Terminer**.

![Étape Dossier cible avec le chemin C:\Rapports-VeeamONE](images/11-rapports/09-planification-dossier-cible.png){ loading=lazy }
/// caption
Spécification du dossier local ou réseau où Veeam ONE déposera les fichiers.
///

### 4.3 Consulter la planification et connaître la limite Community Edition

🌐 Ouvrir **Automatisation > Planification** dans le menu de gauche : la tâche **`Audit Hebdo Hyper-V`** apparaît dans le tableau (*Type : Rapport*, *Destination : `C:\Rapports-VeeamONE`*, *Planification : Quotidien*, *Statut : Idle*).

![Page Automatisation > Planification affichant Audit Hebdo Hyper-V prêt à être exécuté](images/11-rapports/10-planification-creee.png){ loading=lazy }
/// caption
Toutes les planifications de rapports et de tableaux de bord sont centralisées dans Automatisation > Planification.
///

Cocher la case à gauche de **`Audit Hebdo Hyper-V`** puis cliquer sur **Exécuter maintenant** pour tester l'exécution immédiate.

![Notification Reporting data scheduling issue après exécution manuelle en Community Edition](images/11-rapports/11-planification-community-limite.png){ loading=lazy }
/// caption
En Community Edition, la tâche planifiée passe en Error : la livraison automatique des rapports requiert une licence payante ou d'évaluation.
///

!!! info "Pourquoi la tâche passe en `Error` en Community Edition ?"
    En consultant le journal `C:\ProgramData\Veeam\Veeam ONE\Logs\Reporter\Tasks\Report scheduling.log`, on lit le motif exact renvoyé par Veeam ONE :

    ```text
    Report scheduling: Veeam ONE is operating in Community Edition.
    To achieve full capability of Veeam ONE, obtain and install a license.
    ```

    **À retenir pour le choix de licence en entreprise** :

    - En **Community Edition**, l'exécution **à la demande** (*Aperçu*) et l'**export manuel** (PDF, Excel, Word) fonctionnent librement.
    - La **livraison planifiée automatique** (dépôt automatique dans un dossier ou envoi programmé par e-mail) s'active dès qu'une licence **Veeam Data Platform Advanced / Premium** ou une **clé d'évaluation 30 jours** est installée dans **Configuration > Informations de licence**.

---

## 5. Vérifier son lab

!!! success "Vérifier son lab"
    1. 🌐 Dans **Conformité > Catalogue de rapports**, les rapports **Host Configuration** et **Configuration Assessment** s'ouvrent en aperçu HTML5 sans erreur DNS et s'exportent manuellement en **PDF** et **Excel**.
    2. 🌐 Dans **Conformité > Rapports enregistrés > My reports**, le rapport **`Audit Hebdo Hyper-V`** est bien mémorisé.
    3. 🌐 Dans **Automatisation > Planification**, la tâche **`Audit Hebdo Hyper-V`** apparaît avec la destination **`C:\Rapports-VeeamONE`**.
    4. 🪟 **Sur `veeam-one`** (PowerShell), le dossier cible existe :
       ```powershell
       Test-Path C:\Rapports-VeeamONE
       ```
       Résultat attendu : `True`.

!!! success "Prendre l'instantané `04-lab-complet` (🛟)"
    Prendre l'instantané **`04-lab-complet`** sur `veeam-one` et sur `srv-hyperv` avant de passer au défi final de la partie 12.

---

## 6. Questions de révision

1. Quelle base de données alimente le moteur de rapports HTML5 de Veeam ONE 13.2 ?
2. Quel rapport standard lancer en priorité pour vérifier que l'hôte Hyper-V respecte les bonnes pratiques de configuration ?
3. Pourquoi un poste client distant obtient-il parfois `DNS_PROBE_FINISHED_NXDOMAIN` lorsqu'il clique sur **Aperçu**, et comment corriger cela en 30 secondes ?
4. Quels formats d'export sont disponibles dans l'étape **Remise** de la planification des rapports en version 13.2 ?
5. Quelle différence existe-t-il entre l'export manuel d'un rapport et sa livraison planifiée en **Community Edition** ?

??? success "Corrigé"
    1. La base **PostgreSQL** (`VeeamONEWarehouse`), installée automatiquement à côté de SQL Server depuis la version 13 (en remplacement de SSRS).
    2. **Configuration Assessment**, qui audite automatiquement les règles de bonnes pratiques (ratios vCPU/cœur, réseau, stockage, etc.) et produit une synthèse graphique *Passed / Warning*.
    3. Le visualiseur de rapport ouvre un nouvel onglet pointant vers le **nom d'hôte** du serveur (`https://veeam-one:1239/...`) au lieu de son adresse IP. Il suffit d'ajouter `192.168.19.56 veeam-one` dans le fichier `hosts` du poste client (ou dans le DNS local).
    4. **PDF** (avec format de page et orientation), **XLSX** (Excel natif en v13.2), **MS Word**, **CSV** et **XML**.
    5. En **Community Edition**, on peut exécuter les rapports à la demande (*Aperçu*) et les exporter manuellement en PDF, Excel ou Word ; en revanche, l'**exécution automatique** d'une planification est bloquée et exige une licence payante ou d'évaluation 30 jours.

---

## Ressources

- [Rapports standards dans Veeam ONE 13.2 (Reporting Reference)](https://helpcenter.veeam.com/docs/one/reporter/overview.html) — catalogue complet des rapports par plateforme.
- [Planifier la remise des rapports et tableaux de bord](https://helpcenter.veeam.com/docs/one/reporter/scheduling_reports.html) — livraison par e-mail, dossier partagé et scripts post-génération.

---

Partie précédente : [10. Superviser l'infrastructure, les performances et les alertes](10-superviser-performances-et-alertes.md) · Partie suivante : [12. Défi final : diagnostiquer un incident et livrer un rapport](12-defi-final-veeam-one.md)

*[CSV]: Comma-Separated Values
*[RPO]: Recovery Point Objective
*[SMB]: Server Message Block
*[SMTP]: Simple Mail Transfer Protocol
*[SSRS]: SQL Server Reporting Services
*[UNC]: Universal Naming Convention (`\\serveur\partage`)
*[VBR]: Veeam Backup & Replication
*[XLSX]: Format de classeur Microsoft Excel (Office Open XML)
