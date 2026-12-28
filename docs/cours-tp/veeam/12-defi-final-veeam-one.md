---
title: "Défi final Veeam ONE : diagnostiquer un incident et livrer un rapport"
date: 2026-12-02
author: Nicolas BODAINE
tags:
  - sauvegarde
  - supervision
  - veeam
  - veeam-one
  - defi
  - travaux-pratiques
difficulty: intermédiaire
os: Veeam ONE 13.2, Windows Server 2025, Hyper-V
status: publié
---

# Défi final : diagnostiquer un incident et livrer un rapport

!!! abstract "Résumé"
    Ce défi final clôture le module **Veeam ONE 13.2** par une mise en situation concrète **sans pas-à-pas**. Un incident combiné survient sur l'infrastructure Hyper-V du lab : il faut mobiliser l'ensemble des compétences acquises (supervision, courbes de performance, alarmes, alarme personnalisée, rapports standards et planification) pour diagnostiquer la situation, sécuriser la détection et préparer les livrables demandés par la direction informatique.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 1 h 00 |
| Version décrite | Veeam ONE **13.2** (build 13.2.0.8221) |
| Place dans le parcours | Partie 12 sur 12 du parcours [Veeam Backup & Replication et Veeam ONE](index.md) |
| Machines allumées (PC 16 Go) | `pfsense-19`, `veeam-one`, `srv-hyperv` |
| Dernière mise à jour | 2026-12-02 |

---

## 1. Contexte de la mission

Vous êtes administrateur systèmes dans une PME dont l'infrastructure de virtualisation repose sur l'hôte **`srv-hyperv`** (`192.168.19.57`), supervisé par **`veeam-one`** (`192.168.19.56`).

Ce matin, l'équipe applicative signale trois symptômes :

1. Des ralentissements soudains viennent d'apparaître sur l'hôte de virtualisation.
2. Une des deux machines virtuelles applicatives ne répond plus.
3. Un technicien a oublié un instantané (*checkpoint*) après une opération de maintenance et la direction informatique exige un **audit complet** avant midi ainsi qu'une **alerte proactive** pour éviter que la situation ne se reproduise.

---

## 2. Préparer la scène d'incident

🪟 **Sur `srv-hyperv`** (PowerShell Administrateur), copier et lancer ce bloc tel quel pour déclencher le scénario d'incident (sans en analyser les détails avant le diagnostic) :

```powershell title="Déclencher la mise en situation sur srv-hyperv"
Stop-VM -Name vm-web -TurnOff -Force -ErrorAction SilentlyContinue
if (-not (Get-VMSnapshot -VMName vm-app -Name "maintenance-oubliee" -ErrorAction SilentlyContinue)) {
  Checkpoint-VM -Name vm-app -SnapshotName "maintenance-oubliee"
}
1..4 | ForEach-Object {
  Start-Job {
    $fin = (Get-Date).AddSeconds(180)
    while ((Get-Date) -lt $fin) { [math]::Sqrt(135792468) | Out-Null }
  }
} | Out-Null
Write-Output "Scénario d'incident actif sur srv-hyperv."
```

Attendre environ **2 minutes** pour laisser Veeam ONE collecter le nouvel état et les métriques.

---

## 3. Vos quatre objectifs

Sans suivre de pas-à-pas, réaliser les quatre missions suivantes à l'aide du **Veeam ONE Client** et du **Veeam ONE Web Client** :

### Mission 1 — Diagnostiquer l'infrastructure et les performances

- Identifier depuis **Veeam ONE** quelle machine virtuelle est arrêtée et laquelle fonctionne encore.
- Relever sur le graphique de performance de `srv-hyperv` le **pic de charge CPU** (en `%` et en `GHz`) ainsi que l'utilisation mémoire courante.
- Remettre la machine virtuelle arrêtée en service et vérifier dans Veeam ONE que le compteur *Powered-On VMs* repasse à **`2`**.

### Mission 2 — Traiter les alarmes et créer une règle préventive

- Ouvrir **Vue d'ensemble des alarmes** (Web Client) et **Alarms** (Veeam ONE Client), identifier toute alarme active ou récente, l'**acquitter** (*Acknowledge*) puis vérifier son passage en **Résolu** une fois l'anomalie corrigée.
- Dans **Alarm Management**, créer une alarme personnalisée nommée **`Defi - Surcharge CPU Hyper-V`** ciblant `srv-hyperv` :
    - niveau **Warning** dès **50 %** d'utilisation CPU pendant **1 minute** ;
    - niveau **Error** dès **75 %** d'utilisation CPU pendant **1 minute**.

### Mission 3 — Nettoyer les checkpoints oubliés et produire les preuves

- Repérer tous les checkpoints présents sur `vm-app`, puis supprimer le checkpoint **`maintenance-oubliee`** (en conservant un état propre).
- Générer dans le **Veeam ONE Web Client** deux rapports standards :
    1. **`Host Configuration`** (exporté manuellement au format **PDF**) ;
    2. **`Configuration Assessment`** (exporté manuellement au format **Excel**).
- Relever le pourcentage de critères en *Passed* et en *Warning* dans *Configuration Assessment*, et formuler **deux recommandations concrètes** pour la direction.

### Mission 4 — Préparer la planification mensuelle pour la direction

- Enregistrer le rapport **`Configuration Assessment`** dans **Rapports enregistrés > My reports** sous le nom **`Audit Direction Mensuel`**.
- Configurer sa **planification** pour une exécution **le premier lundi de chaque mois à 08:00**, au format **PDF + XLSX**, vers le dossier **`C:\Rapports-VeeamONE`**.
- Expliquer en deux phrases à la direction pourquoi l'automatisation de cette remise exige une évolution de licence par rapport à la *Community Edition* actuellement installée.

---

## 4. Corrigé détaillé

!!! tip "Chercher avant d'ouvrir"
    Prendre le temps de réaliser les quatre missions dans le lab avant de déplier le corrigé ci-dessous.

??? success "Corrigé complet des quatre missions"

    ### Mission 1 — Diagnostic et remise en service

    1. **Veeam ONE Client** → **Virtual Infrastructure > srv-hyperv > Infrastructure Objects** (ou **Web Client > Tableaux de bord > Hyper-V Infrastructure**) :
        - `vm-web` apparaît avec l'icône éteinte (*Powered Off*), et *Powered-On VMs* tombe à `1` sur `2`.
        - `vm-app` reste démarrée (*Healthy*).
    2. **Veeam ONE Client** → **srv-hyperv > Performance > CPU** :
        - Le graphique montre un pic net de *Total Run Time* pendant les 3 minutes de charge (valeurs relevées dans le tableau *Performance Chart Legend* en `%` et en `GHz`).
        - L'onglet **Memory** affiche une consommation stable autour de **60–65 %** sur un hôte de 4 Go (ou **75–85 %** en profil léger de 3 Go).
    3. Remise en service sur `srv-hyperv` :
       ```powershell
       Start-VM -Name vm-web
       Get-VM | Format-Table Name,State,Uptime -AutoSize
       ```
       Après actualisation (**Actualiser le tableau de bord** dans le Web Client), *Powered-On VMs* repasse à **`2`**.

    ### Mission 2 — Alarmes et alarme personnalisée

    1. Dans **Supervision > Vue d'ensemble des alarmes** (Web Client) ou **Virtual Infrastructure > srv-hyperv > Alarms** (Client), les alarmes actives se consultent avec leur cause et leur résolution. Un clic droit → **Acknowledge** marque la prise en charge ; une fois l'anomalie corrigée, les alarmes à résolution automatique repassent en **Resolved**.
    2. Création de l'alarme personnalisée dans **Veeam ONE Client > Alarm Management** :
        - Dérouler **Microsoft Hyper-V > Host**.
        - Cliquer sur **New...** dans le volet *Actions*.
        - Nom : `Defi - Surcharge CPU Hyper-V`.
        - Onglet **Rules** → **Add...** → **CPU usage** → **Warning : `50 %`**, **Error : `75 %`**, durée **`1 minute`**.
        - Onglet **Assignment** → sélectionner **`srv-hyperv`**.
        - Cliquer sur **Save**.

    ### Mission 3 — Nettoyage des checkpoints et rapports d'audit

    1. Vérifier et supprimer le checkpoint oublié sur `srv-hyperv` :
       ```powershell
       Get-VMSnapshot -VMName vm-app | Format-Table Name,CreationTime -AutoSize
       Remove-VMSnapshot -VMName vm-app -Name "maintenance-oubliee"
       ```
       (Le checkpoint `checkpoint-avant-maj` créé en partie 10 apparaît aussi dans la liste : le supprimer également si l'on souhaite repartir d'une VM sans aucun instantané.)
    2. Dans **Veeam ONE Web Client** (`https://veeam-one:1239`) → **Conformité > Catalogue de rapports** :
        - Ouvrir **Host Configuration** → **Aperçu** → icône disquette (**Export**) → **PDF**.
        - Ouvrir **Configuration Assessment** → **Aperçu** → icône disquette (**Export**) → **Excel**.
    3. Exemples de recommandations concrètes issues de *Configuration Assessment* et de la topologie du lab :
        - Séparer le stockage système (`C:`) du stockage des VM (disque dédié ou stockage partagé CSV) et prévoir une redondance d'hôtes (cluster à 2 nœuds minimum) pour éliminer le point de défaillance unique (*SPOF*).
        - Mettre en place une politique de surveillance et de purge des checkpoints (alerte au-delà de 24–48 h) et configurer un serveur SMTP pour recevoir les alarmes critiques en temps réel.

    ### Mission 4 — Planification mensuelle et argumentaire licence

    1. Ouvrir **Catalogue de rapports > Configuration Assessment** → **Planifier** :
        - **Général** : nom `Audit Direction Mensuel`, dossier `My reports`.
        - **Planification** : choisir **Mensuellement**, **Démarrer à : `08:00`**, tous les mois, **Le : `Premier` `Lundi`**.
        - **Remise** : décocher *Envoyer par e-mail* (faute de SMTP en lab) et *Exécuter un script*, cocher **Enregistrer dans un dossier**, formats **PDF** et **XLSX**.
        - **Dossier cible** : `C:\Rapports-VeeamONE` → **Terminer**.
    2. **Argumentaire licence pour la direction** :
        - *Veeam ONE Community Edition* permet de superviser jusqu'à 10 workloads et d'exporter manuellement les rapports, mais bloque l'exécution automatique des rapports planifiés et limite l'historique de performance à 7 jours (24 h dans les rapports). Pour recevoir automatiquement les rapports mensuels d'audit et conserver un historique de tendance sur l'année, il faut passer sur une licence **Veeam Data Platform Advanced** (ou activer une licence d'évaluation 30 jours pour valider le dispositif).

---

## 5. Synthèse du parcours Veeam ONE 13.2

Vous maîtrisez maintenant l'ensemble de la chaîne **Veeam ONE 13.2** :

- **Comprendre** le rôle complémentaire de Veeam ONE face à Veeam Backup & Replication, son architecture (SQL Server + PostgreSQL) et ses licences ([partie 8](08-decouvrir-veeam-one.md)) ;
- **Installer et raccorder** Veeam ONE 13.2 sur Windows Server 2025 en activant la collecte virtuelle et en connectant un hôte Hyper-V et une appliance VBR durcie ([partie 9](09-installer-configurer-veeam-one.md)) ;
- **Superviser** les infrastructures virtualisées, analyser les courbes de performance et gérer les alarmes prédéfinies comme personnalisées ([partie 10](10-superviser-performances-et-alertes.md)) ;
- **Auditer et planifier** des rapports standards exportables en PDF, Word et Excel ([partie 11](11-creer-et-planifier-des-rapports.md)).

---

## Ressources

- [Veeam ONE 13.2 Monitoring Guide](https://helpcenter.veeam.com/docs/one/monitor/overview.html) — guide complet de supervision et de gestion des alarmes.
- [Veeam ONE 13.2 Alarms Reference](https://helpcenter.veeam.com/docs/one/alarms/overview.html) — référence des alarmes prédéfinies (Hyper-V, VMware, VBR).

---

Partie précédente : [11. Créer et planifier des rapports](11-creer-et-planifier-des-rapports.md) · Retour au [sommaire du parcours](index.md)

*[CSV]: Cluster Shared Volume
*[SMTP]: Simple Mail Transfer Protocol
*[SPOF]: Single Point of Failure (point de défaillance unique)
*[VBR]: Veeam Backup & Replication
*[XLSX]: Format de classeur Microsoft Excel (Office Open XML)
