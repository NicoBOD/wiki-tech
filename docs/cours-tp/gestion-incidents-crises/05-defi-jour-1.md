---
title: "Défi du jour 1"
date: 2026-11-30
author: Nicolas BODAINE
tags:
  - cybersecurite
  - gestion-des-incidents
  - travaux-pratiques
difficulty: intermédiaire
os: Debian 13.7
status: publié
---

# 5. Défi du jour 1

!!! abstract "Résumé"
    Un défi de synthèse, sans pas-à-pas, qui mobilise tout ce qui a été vu depuis le début de la journée : préparer, détecter, analyser et qualifier un incident, seul face au lab.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 45 min |
| Version décrite | MITRE ATT&CK Enterprise v20.1, Hydra 9.5, Nmap 7.95, paquet `audit` 1:4.0.2-2+deb13u1 |
| Place dans le parcours | Partie 5 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 1 |
| Dernière mise à jour | 2026-12-01 |

## La mise en situation

Une alerte de supervision (fictive, pour ce défi) signale une activité réseau inhabituelle sur `incidents-cible` depuis le début de la soirée. Aucune autre information n'est fournie : c'est à vous de mener l'investigation, comme un analyste qui prend son poste et découvre cette alerte.

**Consigne : sans relire les parties 3 et 4 pour l'instant**, à partir de l'instantané `00-systemes-prets` :

1. Restaurer `incidents-cible` et `incidents-attaquante` à l'instantané `00-systemes-prets`.
2. Mener, de votre propre initiative, une tentative d'intrusion contre `incidents-cible` en utilisant les outils installés sur `incidents-attaquante` (un scan, puis une attaque sur un service trouvé ouvert).
3. Sur `incidents-cible`, retrouver dans les journaux (`auth.log`, `auditd`) tout ce que votre propre attaque y a laissé comme traces.
4. Identifier, pour chaque action menée, la technique MITRE ATT&CK correspondante (tactique et identifiant).
5. Qualifier la gravité de l'incident et rédiger une fiche d'incident complète.

Ce défi se joue à part, sur une reprise de `00-systemes-prets`. Une fois terminé, revenir à l'instantané `01-attaque-simulee` pris à la fin de la partie 3 : c'est l'état de départ du jour 2.

??? success "Corrigé : déroulé attendu et points de contrôle"
    Le déroulé attendu reprend exactement la logique des parties 3 et 4 :

    1. **Restauration** : `virsh snapshot-revert incidents-cible 00-systemes-prets` et de même pour `incidents-attaquante` (ou l'équivalent graphique sous VMware/VirtualBox/Proxmox), puis redémarrer les deux VM.
    2. **Reconnaissance** : un `nmap -sS -Pn -p 22,80 192.168.8.100` révèle SSH et HTTP ouverts — technique **T1046**.
    3. **Accès initial** : seul le compte `support` (mot de passe `soleil123`, volontairement faible) est une cible réaliste pour une force brute en quelques secondes ; `hydra -l support -P <liste-de-mots-de-passe> ssh://192.168.8.100` le retrouve — technique **T1110.001**, tactique Credential Access. La connexion elle-même relève de **T1078.003** (Local Accounts).
    4. **Traces dans `auth.log`** : rafale de `Failed password for support`, puis `Accepted password for support`, avec l'adresse IP de `incidents-attaquante`.
    5. **Persistance éventuelle** : si une tâche cron a été posée pendant la reproduction de l'attaque, elle apparaît dans `ausearch --input /var/log/audit/audit.log -k cron_modif -i` (ne pas oublier `--input`, voir la remarque de la partie 4) et dans `crontab -l -u support` — technique **T1053.003**.
    6. **Qualification** : un compte compromis par force brute, avec ou sans persistance, se qualifie au minimum en gravité **moyenne** (persistance absente, pas de propagation) à **élevée** (persistance posée). Une réponse qui qualifie l'incident en « faible » ou en « critique » sans justification solide est à revoir : relire la grille de la partie 4.
    7. **Fiche d'incident** : doit contenir au minimum l'identifiant, l'horodatage, les systèmes concernés, la description, les indicateurs de compromission (adresse IP source, compte compromis, techniques ATT&CK), la gravité justifiée, et un statut.

    Un point souvent manqué : la **justification** de la gravité (pourquoi ce niveau et pas un autre) est aussi importante que le niveau choisi lui-même — une fiche d'incident sert à ce qu'une autre personne comprenne la décision sans avoir mené l'investigation elle-même.

## Ressources

- [Détecter : journaux, indicateurs, MITRE ATT&CK](03-detecter-journaux-indicateurs.md) — le scénario d'attaque à reproduire.
- [Analyser et qualifier un incident](04-analyser-qualifier-incident.md) — la chronologie et la fiche d'incident.

Partie précédente : [4. Analyser et qualifier un incident](04-analyser-qualifier-incident.md) · Partie suivante : [6. Contenir et éradiquer](06-contenir-et-eradiquer.md)
