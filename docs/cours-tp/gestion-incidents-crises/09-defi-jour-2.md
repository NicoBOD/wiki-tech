---
title: "Défi du jour 2"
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

# 9. Défi du jour 2

!!! abstract "Résumé"
    Un défi de synthèse, sans pas-à-pas, qui mobilise tout le cycle de la journée : confiner, préserver les preuves, éradiquer, restaurer, surveiller — sur un incident mené de bout en bout sans consignes détaillées.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 1 h 30 |
| Place dans le parcours | Partie 9 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 2 |
| Dernière mise à jour | 2026-12-01 |

## 1. La mise en situation

Depuis l'état préparé `01-attaque-simulee`, le compte `support` d'`incidents-cible` est de nouveau compromis, avec sa tâche cron de persistance.

🛟 Après la partie 8, repartir d'une nouvelle copie de l'état `01-attaque-simulee`. Éteindre la première copie avant de démarrer la suivante si elles partagent la même adresse. Sous KVM, suivre les [consignes de reprise](index.md#instantanes-conseilles), puis renseigner `vm_cible` avec le nouveau nom et vérifier son disque. Avec un autre hyperviseur, utiliser une copie de travail préparée dans le même état.

Mener le cycle de traitement sans relire les parties 6 à 8 pour l'instant :

1. **Confiner** : arrêter la progression sans encore rien éradiquer.
2. **Préserver les preuves** : collecter, horodater, calculer une empreinte, sortir les preuves de la machine, vérifier leur intégrité après transfert.
3. **Éradiquer** : retirer la persistance, chercher d'autres mécanismes de persistance sur les emplacements vérifiés en partie 7.
4. **Restaurer** : remettre le service en état normal sans reproduire la faille d'origine.
5. **Surveiller** : mettre en place une détection qui aurait permis de repérer l'attaque plus tôt, et vérifier son filtre sur les journaux collectés.

Sur dossier, décrire les gestes à effectuer et les résultats attendus à l'aide des sorties des parties 6 à 8. Pour chaque étape, rédiger une ligne qui explique le geste et sa raison — ce sera la matière du rapport post-incident de la partie 12.

??? success "Corrigé : déroulé attendu et points de contrôle"
    1. **Confinement** : `passwd -l support` (vérifier d'abord qu'aucune session n'est active), puis bloquer le trafic entrant et sortant associé à l'adresse d'`incidents-attaquante` et vérifier les compteurs (partie 6). La tâche cron n'est **pas** encore touchée.
    2. **Preuves** : copier la crontab, l'extrait d'`auth.log`, la sortie `ausearch --input /var/log/audit/audit.log -k cron_modif -i`, et la sortie `ausearch --input /var/log/audit/audit.log -k lecture_donnees_clients -i` (si le fichier de données a aussi été consulté) ; horodater ; `sha256sum` sur les extraits et l'horodatage ; transférer hors de la machine (`scp`) ; vérifier avec `sha256sum -c`. Un oubli fréquent : vérifier l'intégrité **après** le transfert, pas seulement la calculer avant — et oublier l'un des fichiers dans le `sha256sum`, ce qui laisse une preuve sans empreinte vérifiable.
    3. **Éradication** : retirer **seulement** la ligne de l'attaquant (en vérifiant la ligne exacte avant de l'éditer, voir la partie 7) ; vérifier `/home/support/.ssh/authorized_keys`, `/etc/cron.d/`, et les clés d'audit `comptes_modif`/`ssh_conf` pour écarter d'autres traces de persistance.
    4. **Restauration** : déverrouiller le compte avec un **nouveau** mot de passe conforme à la politique du lab (jamais le même qu'avant) ; vérifier que les services utiles (`nginx`, `ssh`, `auditd`) sont actifs.
    5. **Surveillance** : installer `fail2ban` (jail `sshd`, `maxretry` et `findtime` raisonnables) ; contrôler le filtre sur les extraits et distinguer son résultat des événements de bannissement consignés par le service.

    Un point souvent manqué : l'ordre **confiner → preuves → éradiquer**, pas l'inverse. Une réponse qui supprime la tâche cron dès la première étape perd la possibilité de la documenter proprement et doit être reprise.

## Ressources

- [Manuel nftables](https://netfilter.org/projects/nftables/manpage.html) — syntaxe et fonctions de filtrage.
- [NIST SP 800-86](https://csrc.nist.gov/pubs/sp/800/86/final) — collecte et analyse des preuves dans la réponse à incident.

Partie précédente : [8. Restaurer et surveiller](08-restaurer-et-surveiller.md) · Partie suivante : [10. Gérer une crise](10-gerer-une-crise.md)
