---
title: "Partie 4 — Auditer Active Directory avec PingCastle"
date: 2026-12-17
author: Nicolas BODAINE
tags:
  - active-directory
  - pingcastle
  - audit
  - cybersecurite
  - travaux-pratiques
difficulty: intermédiaire
os: Windows Server 2025, PingCastle 4.1.3
status: publié
---

# Partie 4 — Auditer Active Directory avec PingCastle

!!! abstract "Objectifs de la partie"
    À la fin de cette partie, il sera possible de :

    - exécuter un audit non intrusif **PingCastle 4.1.3** sur le domaine `ad.bodaine.fr` ;
    - lire le score global de risque et les quatre indicateurs (*Stale Objects*, *Privileged Accounts*, *Trusts*, *Anomalies*) ;
    - relier chaque règle déclenchée à un risque concret d'exploitation ;
    - bâtir un plan de remédiation priorisé pour les parties 5, 6 et 7.

    **Durée estimée :** 1 h 30 · **Type :** TP · **Machines allumées :** `FW-BODAINE`, `SRV-DC-01`

---

## 1. Principe de fonctionnement de PingCastle

**PingCastle** (maintenu par Netwrix) réalise une photographie rapide et **non intrusive** de la posture de sécurité d'un domaine Active Directory. Il interroge l'annuaire en lecture seule (LDAP, SYSVOL, GPO, registre distant ou local sur le DC) et génère :

- un rapport HTML autonome (`ad_hc_<domaine>.html`) muni de jauges visuelles et de fiches de remédiation ;
- un fichier XML structuré (`ad_hc_<domaine>.xml`) exploitable pour suivre l'évolution du score dans le temps.

Le **score global** (*Domain Risk Level*, de `0` à `100`, **plus il est bas, meilleur il est**) est égal au **maximum des quatre sous-scores** :

| Indicateur | Ce qu'il mesure |
|---|---|
| **Stale Objects** | Comptes ou machines obsolètes, protocoles anciens (NTLMv1/LM), quota de jonction au domaine, sous-réseaux AD manquants |
| **Privileged Accounts** | Comptes administrateurs délégables, Corbeille AD absente, membres permanents dans `Schema Admins`, chemins d'élévation |
| **Trusts** | Relations d'approbation inter-domaines ou inter-forêts mal cloisonnées (SID Filtering, délégation) |
| **Anomalies** | Politiques de mots de passe faibles, absence de LAPS, journalisation incomplète sur les DC, chemins UNC non durcis, LLMNR actif |

!!! info "Échelle de lecture du risque"
    - **0 à 25 (vert)** : posture saine, risques résiduels faibles ou structurels ;
    - **26 à 50 (jaune)** : faiblesses notables nécessitant un plan d'action court terme ;
    - **51 à 75 (orange)** : exposition importante à une prise de contrôle du domaine ;
    - **76 à 100 (rouge)** : compromission rapide probable, remédiation urgente.

---

## 2. Exécuter l'audit initial sur `SRV-DC-01`

🪟 **Sur `SRV-DC-01`**, télécharger l'archive officielle de **PingCastle 4.1.3** depuis [GitHub netwrix/pingcastle](https://github.com/netwrix/pingcastle/releases), puis la décompresser et lancer le *healthcheck* en PowerShell :

```powershell
# Créer le dossier d'audit et extraire l'archive (adapter le chemin du ZIP téléchargé)
New-Item -Path 'C:\Outils\PingCastle' -ItemType Directory -Force | Out-Null
Expand-Archive -Path 'C:\Users\Administrateur\Downloads\PingCastle_4.1.3.zip' `
    -DestinationPath 'C:\Outils\PingCastle' -Force

# Exécuter l'audit du domaine ad.bodaine.fr
Set-Location 'C:\Outils\PingCastle'
.\PingCastle.exe --healthcheck --server ad.bodaine.fr

# Archiver l'état initial avant tout durcissement (pour la comparaison en partie 6)
Copy-Item 'ad_hc_ad.bodaine.fr.html' 'ad_hc_initial.html'
Copy-Item 'ad_hc_ad.bodaine.fr.xml'  'ad_hc_initial.xml'
```

L'exécution dure quelques secondes et se conclut par :

```text
[00:22:43] Computing risks
[00:22:43] Generating xml file for consolidation report
[00:22:43] Generating html report
[00:22:44] Done
Task Perform analysis for ad.bodaine.fr completed
```

---

## 3. Lire et interpréter le rapport initial

🌐 **Ouvrir `C:\Outils\PingCastle\ad_hc_initial.html`** dans un navigateur web (ou inspecter le XML directement en PowerShell) :

![Rapport PingCastle 4.1.3 initial sur le domaine ad.bodaine.fr](images/p04-pingcastle-avant.png){ loading=lazy }
/// caption
Tableau de bord PingCastle 4.1.3 avant durcissement sur `ad.bodaine.fr` : score global à 45 / 100, tiré par Anomalies (45), Privileged Accounts (40) et Stale Objects (35).
///

Il est également possible d'extraire la liste exacte des règles valorisées depuis `ad_hc_initial.xml` :

```powershell
[xml]$x = Get-Content 'C:\Outils\PingCastle\ad_hc_initial.xml'
$x.HealthcheckData.RiskRules.HealthcheckRiskRule |
    Where-Object { [int]$_.Points -gt 0 } |
    Sort-Object Category, RiskId |
    Format-Table Category, RiskId, Points, Rationale -AutoSize
```

### Synthèse des 12 règles valorisées à l'état initial

![Matrice de risques PingCastle 4.1.3 sur le domaine ad.bodaine.fr](images/p04-pingcastle-constats.png){ loading=lazy }
/// caption
Matrice des domaines de risque PingCastle 4.1.3 avant durcissement : les cases orange et jaunes guident directement l'ordre de priorité des remédiations (chaque intitulé est cliquable dans le rapport HTML).
///

| Catégorie | Règle PingCastle | Points | Constat sur `ad.bodaine.fr` | Partie de remédiation |
|---|---|---:|---|---|
| **Anomalies** (`45/100`) | `A-LAPS-Not-Installed` | +15 | Aucune gestion centralisée des mots de passe administrateurs locaux | Partie 6 (Windows LAPS) |
| **Anomalies** | `A-AuditDC` | +10 | Politique d'audit avancée insuffisante sur le contrôleur de domaine | Partie 6 (Audit avancé) |
| **Anomalies** | `A-MinPwdLen` | +10 | Longueur minimale par défaut inférieure à 8 caractères (`7` par défaut) | Partie 6 (14 car. + FGPP 16 car.) |
| **Anomalies** | `A-HardenedPaths` | +5 | Chemins UNC `SYSVOL` / `NETLOGON` non protégés par authentification mutuelle | Partie 5 (Hardened UNC Paths) |
| **Anomalies** | `A-NotEnoughDC` | +5 | Un seul contrôleur de domaine (risque de disponibilité, inhérent au lab) | Accepté en lab (2 DC en prod) |
| **Privileged Accounts** (`40/100`) | `P-Delegated` | +20 | Compte `Administrateur` sans l'attribut *sensible et ne peut être délégué* | Partie 6 & 7 (`AccountNotDelegated`) |
| **Privileged Accounts** | `P-RecycleBin` | +10 | Corbeille Active Directory désactivée | Partie 6 (`Enable-ADOptionalFeature`) |
| **Privileged Accounts** | `P-SchemaAdmin` | +10 | Le groupe `Administrateurs du schéma` contient 1 membre permanent | Partie 6 (vidage du groupe) |
| **Stale Objects** (`35/100`) | `S-OldNtlm` | +15 | Niveau d'authentification LAN Manager autorisant encore LM / NTLMv1 | Partie 5 (`LmCompatibilityLevel = 5`) |
| **Stale Objects** | `S-ADRegistration` | +10 | Tout utilisateur standard peut joindre jusqu'à 10 machines (`MachineAccountQuota = 10`) | Partie 6 (`Quota = 0`) |
| **Stale Objects** | `S-DC-SubnetMissing` | +5 | Le sous-réseau `192.168.20.0/24` n'est pas déclaré dans *Sites et services AD* | Partie 6 (`New-ADReplicationSubnet`) |
| **Stale Objects** | `S-OS-W10` | +5 | Poste client détecté sur une branche Windows en fin de support | Hors périmètre lab (MAJ OS en prod) |

!!! warning "Attention aux règles à 0 point mais critiques"
    PingCastle signale également des règles à **0 point** dans le rapport détaillé : `A-NoGPOLLMNR` (aucune GPO ne désactive LLMNR), `A-AuditPowershell` (journalisation PowerShell absente) et `S-KerberosArmoring` (FAST non activé). La partie 3 a justement démontré qu'un simple `A-NoGPOLLMNR` à 0 point suffit à compromettre un domaine entier en quelques secondes : il ne faut jamais se limiter aux seuls points chiffrés.

---

## 4. Construire le plan de remédiation priorisé

Pour présenter un plan d'action clair à la direction de l'École BODAINE, les actions sont ordonnées par **impact de réduction du risque** :

1. **Priorité 1 — Couper immédiatement le vecteur d'intrusion réseau (partie 5)** :
    - désactiver **LLMNR**, **mDNS** et **NBT-NS** (via GPO et option DHCP `MSFT 5.0`) ;
    - imposer **NTLMv2 uniquement** (`LmCompatibilityLevel = 5`) dans les stratégies de sécurité ;
    - activer **SMB Signing obligatoire** et **Hardened UNC Paths** (`SYSVOL`/`NETLOGON`) ;
    - désactiver le **Spouleur d'impression** sur `SRV-DC-01`.
2. **Priorité 2 — Durcir les identités, les postes et la détection (partie 6)** :
    - fixer `ms-DS-MachineAccountQuota = 0` ;
    - déployer une politique de mots de passe conforme ANSSI (14 car. sans rotation forcée) + **FGPP** (16 car. pour les administrateurs) et renouveler tous les mots de passe faibles ;
    - activer la **Corbeille AD**, déclarer le sous-réseau `192.168.20.0/24`, vider `Administrateurs du schéma` et protéger les comptes privilégiés contre la délégation ;
    - déployer **Windows LAPS natif** sur `OU=Postes` et activer la **journalisation avancée** + **PowerShell ScriptBlockLogging**.
3. **Priorité 3 — Cloisonner l'administration et les accès (parties 7 à 9)** :
    - implémenter le **modèle de Tiering (T0/T1/T2)** avec `Protected Users` et GPO de refus de session ;
    - durcir **OpenSSH** et **UFW** sur `SRV-METIER-01` ;
    - imposer le passage des prestataires externes par un **bastion Apache Guacamole** en DMZ derrière un **VPN WireGuard**.

---

## 5. Vérification de fin de partie

- Les deux fichiers `C:\Outils\PingCastle\ad_hc_initial.html` et `ad_hc_initial.xml` sont bien archivés pour le comparatif de fin de partie 6.
- Le score initial (**45 / 100**) et les quatre sous-scores (**Stale Objects 35**, **Privileged Accounts 40**, **Trusts 0**, **Anomalies 45**) sont notés.

---

## Questions de révision

1. **Pourquoi le score global PingCastle est-il de `45 / 100` alors que la somme des quatre catégories dépasse 100 ?**

    ??? success "Réponse"
        PingCastle ne somme pas les quatre catégories : le *Domain Risk Level* est égal au **maximum** des quatre sous-scores (`max(35, 40, 0, 45) = 45`). Cela évite qu'une excellente note sur trois axes masque une faille critique sur le quatrième.

2. **Pourquoi faut-il vider le groupe `Administrateurs du schéma` (`P-SchemaAdmin`) même pour le compte `Administrateur` intégré ?**

    ??? success "Réponse"
        Le schéma Active Directory n'est modifié que très rarement (mise à niveau de forêt, extension LAPS ou Exchange). Garder un compte en permanence dans `Schema Admins` augmente inutilement la surface d'attaque : ce groupe doit rester vide au quotidien et n'être peuplé que temporairement le temps d'une opération planifiée.

3. **Un rapport PingCastle affiche `A-NoGPOLLMNR` avec 0 point : peut-on ignorer cette alerte ?**

    ??? success "Réponse"
        Non. L'absence de points sur une règle ne signifie pas absence de risque : elle reflète le barème interne de PingCastle. Comme l'a prouvé la partie 3, LLMNR actif permet la capture immédiate d'un condensat NetNTLMv2 sur le réseau local.

---

[← Partie 3 : Reproduire l'attaque LLMNR / NetNTLMv2](03-reproduire-attaque-llmnr-ntlmv2.md) · [Accueil du parcours](index.md) · [Partie 5 : Durcir le réseau et l'authentification AD →](05-durcir-reseau-authentification-ad.md)
