---
title: Automatiser les mises à jour de sécurité sous Debian 13 avec unattended-upgrades
description: Installer et configurer unattended-upgrades sur Debian 13 pour appliquer automatiquement les correctifs de sécurité, tester en dry-run et lire les journaux.
date: 2027-01-01
author: Nicolas BODAINE
tags:
  - debian
  - linux
  - unattended-upgrades
  - apt
  - sécurité
  - automatisation
difficulty: débutant
os: Debian 13
status: publié
---

# Automatiser les mises à jour de sécurité sous Debian 13 avec unattended-upgrades

!!! abstract "Résumé"
    Sur un serveur, oublier les mises à jour de sécurité est l'une des causes les plus fréquentes de compromission. Ce TP installe `unattended-upgrades` sur Debian 13 (« trixie »), l'active, le teste en mode simulation (`--dry-run`) puis montre comment lire ses journaux.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Débutant |
| OS / Environnement | Debian 13 (VM de test) |
| Dernière mise à jour | 2027-01-01 |

## Contexte

`unattended-upgrades` est un paquet Debian qui télécharge et installe automatiquement les mises à jour, par défaut celles issues des dépôts de sécurité. Il s'appuie sur deux timers systemd fournis par APT :

- `apt-daily.timer` : met à jour la liste des paquets ;
- `apt-daily-upgrade.timer` : déclenche l'installation des mises à jour.

Le comportement est piloté par deux fichiers du dossier `/etc/apt/apt.conf.d/` :

| Fichier | Rôle |
|---------|------|
| `20auto-upgrades` | Active (ou non) l'exécution périodique |
| `50unattended-upgrades` | Définit **quoi** mettre à jour et les options (redémarrage, mail, etc.) |

!!! tip "Bonne pratique"
    Faites d'abord ce TP sur une VM de test. Sur un serveur de production, limitez l'automatisation aux correctifs de sécurité et gardez une sauvegarde ou un snapshot.

## Prérequis

- Une VM Debian 13 avec accès root ou `sudo`
- Un accès Internet vers les dépôts Debian
- Les dépôts `trixie` et `trixie-security` configurés dans les sources APT

## Procédure

### Étape 1 : Installer le paquet

```bash
sudo apt update
sudo apt install unattended-upgrades apt-listchanges
```

### Étape 2 : Activer les mises à jour automatiques

La méthode officielle est l'assistant de configuration :

```bash
sudo dpkg-reconfigure -plow unattended-upgrades
```

Répondez **Oui**. Le fichier `20auto-upgrades` est créé. Vous pouvez aussi l'écrire à la main :

```text title="/etc/apt/apt.conf.d/20auto-upgrades"
APT::Periodic::Update-Package-Lists "1";
APT::Periodic::Unattended-Upgrade "1";
```

`"1"` signifie « une fois par jour ».

### Étape 3 : Vérifier les origines autorisées

Ouvrez le fichier de configuration principal :

```bash
sudo nano /etc/apt/apt.conf.d/50unattended-upgrades
```

Le bloc `Unattended-Upgrade::Origins-Pattern` liste les dépôts dont les mises à jour sont appliquées. La configuration par défaut de Debian cible notamment les mises à jour de sécurité :

```text title="50unattended-upgrades (extrait)"
Unattended-Upgrade::Origins-Pattern {
        "origin=Debian,codename=${distro_codename},label=Debian";
        "origin=Debian,codename=${distro_codename},label=Debian-Security";
        "origin=Debian,codename=${distro_codename}-security,label=Debian-Security";
};
```

!!! note
    Le contenu exact du fichier peut varier légèrement selon la version du paquet. Les lignes `-updates` et `-proposed-updates` sont en général commentées : ne les activez que si vous en comprenez l'impact.

### Étape 4 : Régler quelques options utiles

Toujours dans `50unattended-upgrades`, décommentez et adaptez selon vos besoins :

```text
// Supprimer les dépendances devenues inutiles
Unattended-Upgrade::Remove-Unused-Dependencies "true";

// Redémarrer automatiquement si nécessaire (noyau, libc...)
Unattended-Upgrade::Automatic-Reboot "true";
Unattended-Upgrade::Automatic-Reboot-Time "03:30";

// Recevoir un rapport par mail (nécessite un MTA et la commande mail)
//Unattended-Upgrade::Mail "admin@exemple.fr";
```

!!! warning "Redémarrage automatique"
    `Automatic-Reboot` redémarre la machine sans prévenir. À éviter sur un serveur sans fenêtre de maintenance définie.

### Étape 5 : Tester en simulation (`--dry-run`)

```bash
sudo unattended-upgrade --dry-run --debug
```

L'option `--dry-run` n'installe rien : elle montre ce qui serait fait. Cherchez les lignes :

- `Allowed origins are: ...` : les origines prises en compte ;
- `Packages that will be upgraded: ...` ou `No packages found that can be upgraded unattended` : le résultat.

### Étape 6 : Lancer une vraie exécution (optionnel)

```bash
sudo unattended-upgrade -v
```

### Étape 7 : Vérifier les timers

```bash
systemctl list-timers 'apt-daily*'
```

Vous devez voir `apt-daily.timer` et `apt-daily-upgrade.timer` avec une prochaine exécution planifiée.

## Vérification

Consultez les journaux :

```bash
sudo tail -n 30 /var/log/unattended-upgrades/unattended-upgrades.log
sudo less /var/log/unattended-upgrades/unattended-upgrades-dpkg.log
```

Vérifiez l'historique des installations APT :

```bash
grep -i "upgrade" /var/log/apt/history.log | tail
```

Vérifiez si un redémarrage est en attente :

```bash
ls /var/run/reboot-required 2>/dev/null && cat /var/run/reboot-required.pkgs
```

!!! success "Résultat attendu"
    - `20auto-upgrades` contient les deux valeurs à `"1"` ;
    - `--dry-run` liste les origines autorisées sans erreur ;
    - les timers `apt-daily*` sont actifs ;
    - le journal `unattended-upgrades.log` montre les exécutions quotidiennes.

## Dépannage rapide

| Symptôme | Piste |
|----------|-------|
| `No packages found that can be upgraded unattended` | Normal si tout est à jour, ou si le paquet vient d'une origine non autorisée |
| Aucune exécution dans le journal | Vérifier `systemctl status apt-daily-upgrade.timer` |
| Mail non reçu | Installer un MTA et la commande `mail`, puis renseigner `Unattended-Upgrade::Mail` |
| Paquet « retenu » (held) | Un `apt-mark hold` empêche la mise à jour : `apt-mark showhold` |

## Aide-mémoire

| Commande / Action | Description |
|-------------------|-------------|
| `sudo dpkg-reconfigure -plow unattended-upgrades` | Activer/désactiver le service |
| `sudo unattended-upgrade --dry-run --debug` | Simuler sans rien installer |
| `sudo unattended-upgrade -v` | Exécuter immédiatement |
| `systemctl list-timers 'apt-daily*'` | Voir la planification |
| `/var/log/unattended-upgrades/` | Dossier des journaux |

## Ressources

- [Wiki Debian — UnattendedUpgrades](https://wiki.debian.org/UnattendedUpgrades) — Guide officiel de la communauté Debian
- [Manuel unattended-upgrade(8)](https://manpages.debian.org/unattended-upgrade) — Options de la commande
- [Planifier un script avec un timer systemd](planifier-script-timer-systemd-linux.md) — Comprendre les timers utilisés par APT
