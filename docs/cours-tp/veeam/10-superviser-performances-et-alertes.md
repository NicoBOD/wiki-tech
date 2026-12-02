---
title: "Superviser l'infrastructure, les performances et les alertes dans Veeam ONE 13.2"
date: 2026-12-02
author: Nicolas BODAINE
tags:
  - sauvegarde
  - supervision
  - veeam
  - veeam-one
  - hyper-v
  - vmware
  - travaux-pratiques
difficulty: débutant
os: Veeam ONE 13.2, Windows Server 2025, Hyper-V
status: publié
---

# Superviser l'infrastructure, les performances et les alertes

!!! abstract "Résumé"
    Une fois les sources connectées, ce travail pratique apprend à utiliser **Veeam ONE 13.2 au quotidien** : comprendre la complémentarité entre le **Veeam ONE Web Client** et le **Veeam ONE Client**, explorer la supervision d'un hôte **Microsoft Hyper-V** (avec les correspondances exactes pour **VMware vSphere**), provoquer et mesurer une charge CPU/RAM réelle sur des graphiques de performance, puis analyser, acquitter et personnaliser les **alarmes**.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant |
| Durée estimée | 2 h 00 |
| Version décrite | Veeam ONE **13.2** (build 13.2.0.8221) |
| Place dans le parcours | Partie 10 sur 12 du parcours [Veeam Backup & Replication et Veeam ONE](index.md) |
| Machines allumées (PC 16 Go) | `pfsense-19`, `veeam-one`, `srv-hyperv` (`vm-app` et `vm-web` démarrées) |
| Dernière mise à jour | 2026-12-02 |

---

## 1. Comprendre les deux interfaces utilisateur de Veeam ONE 13.2

Veeam ONE met à disposition **deux interfaces complémentaires** qu'un administrateur utilise en parallèle selon la tâche du moment.

| Interface | Accès | Langue | Usage principal |
|---|---|---|---|
| **Veeam ONE Web Client** | Navigateur : `https://veeam-one:1239` | **Français** (ou EN/DE/JA) | Tableaux de bord prêts à l'emploi, **Centre des menaces**, **Vue d'ensemble des alarmes**, **Catalogue de rapports** et **Planification** |
| **Veeam ONE Client** | Application Windows sur le bureau de `veeam-one` | Anglais | Inventaire hiérarchique détaillé (*Virtual Infrastructure*, *Veeam Backup & Replication*), **graphiques de performance temps réel**, *Business View* et création/modification fine des **alarmes** (*Alarm Management*) |

### 1.1 Ouvrir le Veeam ONE Client

🪟 **Sur `veeam-one`**, double-cliquer sur l'icône **Veeam ONE Client** sur le bureau. Laisser `Server: localhost` et la case **Log in as current user** cochée, puis cliquer sur **Connect**.

![Fenêtre de connexion du Veeam ONE Client sur localhost avec Log in as current user](images/10-supervision-alertes/01-client-connexion.png){ loading=lazy }
/// caption
Connexion rapide au serveur local via la session Windows courante.
///

Les cinq vues en bas à gauche structurent toute l'application :

1. **Veeam Backup & Replication** : serveurs de sauvegarde, dépôts, proxies, jobs et agents protégés.
2. **Veeam Backup for Microsoft 365** : organisations et sauvegardes Microsoft 365 (si présentes).
3. **Virtual Infrastructure** : arborescence des hyperviseurs (Hyper-V, VMware vSphere), hôtes, machines virtuelles et stockages.
4. **Business View** : regroupement logique des machines par métier, criticité, SLA ou emplacement (par exemple *Production*, *Critique*, *Test*).
5. **Alarm Management** : catalogue des plus de 300 alarmes prédéfinies, règles personnalisées, exclusions et notifications.

### 1.2 Explorer les tableaux de bord du Web Client

🌐 **Dans le Veeam ONE Web Client** (`https://veeam-one:1239`), cliquer sur **Observabilité > Tableaux de bord** dans le menu de gauche.

Veeam ONE affiche automatiquement les tableaux de bord correspondant aux plateformes connectées : pour l'hôte Hyper-V du lab, six tableaux de bord prédéfinis apparaissent (**Hyper-V Alarms**, **Hyper-V Datastores**, **Hyper-V Hosts and Clusters**, **Hyper-V Infrastructure**, **Hyper-V Trends** et **Hyper-V VMs**).

![Catalogue de tableaux de bord du Web Client affichant les six vues Hyper-V](images/10-supervision-alertes/02-web-catalogue-tableaux-bord.png){ loading=lazy }
/// caption
Tableaux de bord prédéfinis générés automatiquement après l'ajout de srv-hyperv.
///

---

## 2. Superviser l'infrastructure virtualisée (Hyper-V et correspondances VMware)

### 2.1 Vue synthétique dans le tableau de bord Hyper-V Infrastructure

🌐 Cliquer sur la tuile **Hyper-V Infrastructure** pour ouvrir le tableau de bord de synthèse.

![Tableau de bord Hyper-V Infrastructure dans le Web Client : 1 hôte, 2 VM démarrées, CPU, RAM et capacité disque](images/10-supervision-alertes/03-web-dashboard-hyperv.png){ loading=lazy }
/// caption
Vue d'ensemble instantanée de l'infrastructure Hyper-V : inventaire, ratios d'allocation et ressources gaspillées.
///

Six cartes résument la santé de l'infrastructure en un coup d'œil :

- **Virtual Environment** : nombre d'hôtes (`1`), de VM (`2`) et de VM allumées (`2`).
- **CPU and Memory Resources** : capacité CPU totale de l'hôte (`16,03 GHz`) et mémoire physique (`3,98 Go`).
- **Datastore Capacity** : capacité totale du volume hôte (`0,06 To`, soit 60 Go) et espace libre (`0,05 To`).
- **Consolidation Ratio** : ratio de densité (`2` VM par hôte et par volume).
- **Allocation Ratio** : part des ressources allouées aux VM (`50 %` des vCPU, `25,1 %` de la RAM, `17,6 %` du stockage).
- **Wasted Resources** : détection des vCPU ou de la mémoire alloués à des VM éteintes ou sous-utilisées (`0` ici).

### 2.2 Vue détaillée par objet dans le Veeam ONE Client

🪟 **Dans le Veeam ONE Client**, cliquer sur **Virtual Infrastructure** en bas à gauche, dérouler l'arborescence et cliquer sur **`srv-hyperv`**.

![Vue Virtual Infrastructure sur srv-hyperv dans le Veeam ONE Client montrant l'onglet Summary et les VM vm-app et vm-web](images/10-supervision-alertes/04-client-hyperv-summary.png){ loading=lazy }
/// caption
Arborescence Virtual Infrastructure : un hôte (srv-hyperv), deux VM (vm-app, vm-web) et son stockage local.
///

Cliquer ensuite sur l'onglet **Infrastructure Objects** pour inspecter le tableau comparatif de toutes les VM hébergées sur l'hôte (état, espace provisionné, espace réellement utilisé, CPU, mémoire en % et en Go) :

![Onglet Infrastructure Objects listant vm-app et vm-web avec leur statut Healthy et leur consommation mémoire](images/10-supervision-alertes/05-client-hyperv-objets.png){ loading=lazy }
/// caption
Comparaison immédiate de l'état et de la consommation de toutes les machines virtuelles de l'hôte.
///

### 2.3 Ce qui change sur une infrastructure VMware vSphere

Dans une entreprise équipée de **VMware vSphere**, la navigation dans **Virtual Infrastructure** est strictement identique, avec les équivalences suivantes :

| Notion supervisée | Sur Microsoft Hyper-V (lab) | Sur VMware vSphere |
|---|---|---|
| **Racine de l'inventaire** | `srv-hyperv` (hôte autonome, cluster ou SCVMM) | `vCenter Server` → Datacenter → Cluster → Hôtes ESXi |
| **Stockage** | `Local storage` (volume `C:`) ou **CSV** | **Datastores** (VMFS, NFS, vSAN) |
| **Instantanés** | **Checkpoints** (`.avhdx`) | **Snapshots** (`.vmdk` delta) |
| **Indicateur de contention CPU** | `Total Run Time` / `Hypervisor Wait Time` | **`CPU Ready`** (seuil d'alerte habituel : > 5 %) |
| **Indicateur de pression RAM** | `Memory Usage` et demande de mémoire dynamique | **`Ballooning`** et **`Swap`** ESXi |
| **Réseau virtuel** | Onglet **Virtual Switch** (`vSwitch-LAN`) | **vSwitch Standard** et **Distributed Switch (vDS)** |

---

## 3. Suivre l'utilisation des ressources et les performances en réel

Pour observer le comportement réel des graphiques de performance, on va provoquer **deux événements contrôlés** sur `srv-hyperv` :

1. Créer un **checkpoint** sur `vm-app` (qui servira aussi pour les audits en partie 11).
2. Générer une **charge CPU contrôlée de 2 minutes** sur `srv-hyperv`.

🪟 **Sur `srv-hyperv`** (PowerShell Administrateur), exécuter :

```powershell title="Créer un checkpoint sur vm-app et générer une charge CPU de 2 minutes"
# 1. Créer un checkpoint nommé sur vm-app
Checkpoint-VM -Name vm-app -SnapshotName "checkpoint-avant-maj"
Get-VMSnapshot -VMName vm-app | Format-Table Name,CreationTime -AutoSize

# 2. Générer une charge CPU contrôlée pendant 120 secondes sur 4 threads
1..4 | ForEach-Object {
  Start-Job {
    $fin = (Get-Date).AddSeconds(120)
    while ((Get-Date) -lt $fin) { [math]::Sqrt(987654321) | Out-Null }
  }
}
Write-Output "Charge CPU lancée pour 2 minutes..."
```

🪟 **Dans le Veeam ONE Client**, sélectionner **`srv-hyperv`** puis ouvrir l'onglet **Performance > Overview** :

![Onglet Performance Overview sur srv-hyperv affichant Total Run Time, Memory Usage, Network et Disk](images/10-supervision-alertes/06-client-hyperv-perf-overview.png){ loading=lazy }
/// caption
Vue Performance Overview : les quatre grands compteurs (CPU, mémoire, réseau et disque) réunis sur un même écran.
///

Cliquer ensuite sur le sous-onglet **CPU** pour lire la courbe détaillée (en `%` sur l'axe gauche et en `GHz` sur l'axe droit) ainsi que le tableau de légende (*Latest*, *Minimum*, *Average*) :

![Sous-onglet Performance CPU montrant le pic CPU à 1,6 GHz sur srv-hyperv et la légende détaillée](images/10-supervision-alertes/07-client-hyperv-perf-cpu.png){ loading=lazy }
/// caption
Le pic de charge CPU provoqué sur srv-hyperv apparaît nettement (montée à 1,6 GHz) avec le détail des valeurs moyennes et minimales.
///

!!! tip "Lire une courbe de performance comme un administrateur"
    - Un **pic ponctuel** (quelques minutes, comme ce test ou une mise à jour Windows) est normal.
    - Un **plateau prolongé** au-dessus de 80 % de CPU ou de 85 % de RAM sur plusieurs heures annonce un sous-dimensionnement ou une fuite mémoire.
    - Utiliser le sélecteur **Period** en bas à droite (*Real-time*, *Last hour*, *Last day*, *Last week*) pour distinguer une anomalie ponctuelle d'une tendance de fond. En **Community Edition**, l'historique remonte jusqu'à **7 jours**.

---

## 4. Détection des problèmes et gestion des alarmes

Veeam ONE intègre plus de **300 alarmes prédéfinies** classées par plateforme (VMware vSphere, Microsoft Hyper-V, Veeam Backup & Replication, agents, infrastructure interne). Chaque alarme suit un cycle de vie précis :

![Cycle de vie d'une alarme Veeam ONE : collecte et règle, déclenchement Warning/Error, notification, acquittement Acknowledge et résolution](images/10-supervision-alertes/schema-cycle-vie-alarme.svg){ loading=lazy }
/// caption
Les cinq étapes du cycle de vie d'une alarme dans Veeam ONE.
///

### 4.1 Consulter la Vue d'ensemble des alarmes dans le Web Client

🌐 **Dans le Veeam ONE Web Client**, cliquer sur **Supervision > Vue d'ensemble des alarmes** dans le menu de gauche.

![Vue d'ensemble des alarmes dans le Web Client : graphique circulaire des statuts, courbe journalière et tableau détaillé](images/10-supervision-alertes/08-web-vue-ensemble-alarmes.png){ loading=lazy }
/// caption
Vue centralisée des alarmes actives (en rouge) et résolues (en vert) avec l'objet touché et la raison.
///

On y retrouve immédiatement l'historique réel du lab :

- Les deux alarmes de collecte sur `srv-hyperv` (*Events data collection failure* et *Performance data collection failure*) apparaissent automatiquement en **Résolu** dès que le service `RemoteRegistry` et les règles de pare-feu sont actifs.
- L'alarme sur `192.168.19.55` (*Veeam Analytics service on the remote server is not running*) apparaît uniquement si l'appliance `vbr` a été raccordée en partie 9 et reste en **Erreur** tant que le service Analytics n'est pas installé sur `vbr`.

### 4.2 Provoquer, acquitter et résoudre un incident réel

Pour pratiquer le traitement complet d'un incident :

1. 🪟 **Sur `srv-hyperv`** (PowerShell), arrêter temporairement le service `RemoteRegistry` (ou couper la connexion réseau quelques instants) pour provoquer une alarme réelle de collecte :
   ```powershell
   Stop-Service RemoteRegistry
   ```
2. 🪟 **Dans le Veeam ONE Client** (sur `veeam-one`), sélectionner `srv-hyperv` → onglet **Alarms** (ou actualiser **Vue d'ensemble des alarmes** dans le Web Client après 2 à 3 minutes).
3. Cliquer sur l'alarme active et observer son encadré **Knowledge / Cause / Resolution** : Veeam ONE explique directement l'origine probable et la démarche de correction.
4. Faire un clic droit sur l'alarme → **Acknowledge** (*Acquitter*) : l'icône indique à toute l'équipe que l'incident est pris en charge.
5. 🪟 **Sur `srv-hyperv`** (PowerShell), corriger la cause en redémarrant le service :
   ```powershell
   Start-Service RemoteRegistry
   ```
6. Vérifier que l'alarme repasse automatiquement en **Resolved** (ou cliquer sur **Resolve** pour une alarme à résolution manuelle).

### 4.3 Explorer et personnaliser les règles dans Alarm Management

🪟 **Dans le Veeam ONE Client**, cliquer sur **Alarm Management** en bas à gauche.

![Vue Alarm Management dans le Veeam ONE Client montrant les catégories VMware vSphere, Hyper-V, les règles prédéfinies et l'encadré Knowledge/Cause/Resolution](images/10-supervision-alertes/09-client-alarm-management.png){ loading=lazy }
/// caption
Catalogue Alarm Management : chaque règle embarque sa base de connaissances intégrée (Knowledge, Cause, Resolution).
///

Pour créer une alarme personnalisée adaptée à un besoin précis (par exemple, être alerté dès que la mémoire de `srv-hyperv` dépasse **60 %** en avertissement et **80 %** en erreur pendant **1 minute**) :

1. Dans l'arborescence de gauche, dérouler **Microsoft Hyper-V** et sélectionner **Host**.
2. Dans le volet **Actions** à droite, cliquer sur **New...**.
3. Donner un nom explicite : **`Alerte lab - Mémoire hôte Hyper-V`**.
4. Dans l'onglet **Rules**, cliquer sur **Add...** → choisir le compteur **`Memory usage`** → régler **Warning** à **`60 %`** et **Error** à **`80 %`** pendant **`1 minute`**.
5. Dans l'onglet **Assignment**, cibler **`srv-hyperv`** (ou *Virtual Infrastructure*).
6. Dans l'onglet **Notifications**, choisir le canal souhaité (e-mail si un serveur SMTP est configuré dans **Server Settings > Mail Server**, trap SNMP ou exécution d'un script PowerShell de remédiation) → valider avec **Save**.

!!! info "Configurer l'envoi d'e-mails (SMTP)"
    En production, l'envoi automatique des alertes par e-mail se configure dans le Veeam ONE Client via le menu principal (icône en haut à gauche) → **Server Settings > Mail Server** (serveur SMTP, port 25/587, authentification et adresse d'expéditeur). Le bouton **Send Test Email** valide immédiatement la configuration.

---

## 5. Vérifier son lab

!!! success "Vérifier son lab"
    1. 🪟 **Dans le Veeam ONE Client**, sous **Virtual Infrastructure > srv-hyperv > Infrastructure Objects**, les deux VM `vm-app` et `vm-web` sont listées au statut vert **Healthy**.
    2. 🪟 Sous **Virtual Infrastructure > srv-hyperv > Performance > CPU**, une courbe de charge apparaît (avec des valeurs non nulles dans la légende *Latest* / *Average*).
    3. 🪟 **Sur `srv-hyperv`** (PowerShell), le checkpoint créé pour la suite du TP est bien présent :
       ```powershell
       Get-VMSnapshot -VMName vm-app | Select-Object Name,CreationTime
       ```
       Résultat attendu : une ligne pour **`checkpoint-avant-maj`**.
    4. 🌐 **Dans le Veeam ONE Web Client**, **Supervision > Vue d'ensemble des alarmes** affiche l'historique des alarmes et **Observabilité > Tableaux de bord > Hyper-V Infrastructure** affiche `Hosts: 1` et `Powered-On VMs: 2`.

---

## 6. Questions de révision

1. Quelle différence d'usage existe-t-il entre le **Veeam ONE Web Client** et le **Veeam ONE Client** ?
2. Quels sont les équivalents **VMware vSphere** des notions Hyper-V suivantes : *Checkpoint*, *Volume local / CSV*, *Virtual Switch* ?
3. Quelle différence entre **Acknowledge** (*Acquitter*) et **Resolve** (*Résoudre*) une alarme ?
4. Pourquoi un pic CPU isolé de 2 minutes ne justifie-t-il généralement pas d'ajouter des cœurs à un serveur, contrairement à un plateau à 85 % toute la journée ?
5. À quoi sert la section **Knowledge / Cause / Resolution** intégrée dans **Alarm Management** ?

??? success "Corrigé"
    1. Le **Web Client** (`:1239`, en français) est centré sur les tableaux de bord synthétiques, le *Centre des menaces*, la vue globale des alarmes, le catalogue de rapports et la planification. Le **Veeam ONE Client** (application Windows) sert à la supervision détaillée en temps réel (courbes CPU/RAM/disque/réseau), à *Business View* et à la configuration fine des règles d'alarme (*Alarm Management*).
    2. Respectivement : **Snapshot** (`.vmdk` delta), **Datastore** (VMFS/NFS/vSAN) et **vSwitch** (Standard ou Distributed Switch).
    3. **Acknowledge** signale qu'un administrateur a pris l'incident en charge (l'alarme reste ouverte) ; **Resolve** clôt l'alarme une fois la cause traitée (ou automatiquement quand la métrique repasse sous le seuil).
    4. Un pic bref correspond souvent à une tâche ponctuelle légitime (sauvegarde, mise à jour, démarrage de service). Un plateau durable indique en revanche une saturation structurelle qui ralentit les utilisateurs et nécessite une action de dimensionnement ou d'optimisation.
    5. Elle fournit immédiatement la documentation de diagnostic de l'alerte (ce qui s'est passé, les causes fréquentes et les étapes concrètes de correction), ce qui accélère le dépannage même pour un technicien qui découvre l'alarme.

---

## Ressources

- [Supervision Hyper-V dans Veeam ONE 13.2](https://helpcenter.veeam.com/docs/one/monitor/hyperv_monitoring.html) — compteurs de performance et vues disponibles.
- [Supervision VMware vSphere dans Veeam ONE 13.2](https://helpcenter.veeam.com/docs/one/monitor/monitoring_vsphere.html) — équivalents vCenter/ESXi et compteurs CPU Ready / Ballooning.
- [Gestion des alarmes (Alarm Management)](https://helpcenter.veeam.com/docs/one/monitor/working_with_alarms.html) — acquittement, résolution, règles personnalisées et notifications.

---

Partie précédente : [9. Installer et configurer Veeam ONE 13.2](09-installer-configurer-veeam-one.md) · Partie suivante : [11. Créer et planifier des rapports](11-creer-et-planifier-des-rapports.md)

*[CSV]: Cluster Shared Volume
*[SLA]: Service Level Agreement (accord de niveau de service)
*[SMTP]: Simple Mail Transfer Protocol
*[SNMP]: Simple Network Management Protocol
*[vDS]: vSphere Distributed Switch
