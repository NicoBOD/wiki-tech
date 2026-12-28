---
title: "Défi final"
date: 2026-11-30
author: Nicolas BODAINE
tags:
  - cybersecurite
  - gestion-des-incidents
  - gestion-de-crise
  - travaux-pratiques
difficulty: intermédiaire
os: Debian 13.7
status: publié
---

# 13. Défi final

!!! abstract "Résumé"
    Le défi de synthèse du parcours : une variante technique inédite à détecter et traiter de bout en bout, puis son volet crise à documenter — sans pas-à-pas, en mobilisant les trois jours.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 1 h 30 |
| Version décrite | MITRE ATT&CK T1098.004 (SSH Authorized Keys) |
| Place dans le parcours | Partie 13 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 3 |
| Dernière mise à jour | 2026-12-01 |

## La mise en situation

🛟 Repartir de l'instantané `00-systemes-prets`. Cette fois, une fois le compte `support` compromis (partie 3), l'attaquant **n'utilise pas de tâche cron** : il ajoute sa propre clé publique au fichier `~/.ssh/authorized_keys` du compte `support` — une autre façon, parmi d'autres, de poser une persistance.

**Partie technique**

1. Reproduire la reconnaissance et la force brute (partie 3) jusqu'à obtenir l'accès à `support`.
2. Depuis ce compte, générer une paire de clés sur `incidents-attaquante` et ajouter la clé publique au fichier `authorized_keys` de `support` sur `incidents-cible`.
3. Vérifier que cette clé permet bien de se reconnecter sans mot de passe.
4. Avec les règles d'audit telles que configurées en partie 2, cette action est-elle détectée ? Vérifier, puis conclure.
5. Si elle ne l'est pas : proposer et mettre en place une règle qui la détecterait, et la vérifier réellement.
6. Mener le reste du cycle (confinement, preuves, éradication, restauration, surveillance) comme aux parties 6 à 8, adapté à cette persistance.

**Partie crise**

7. Le fichier `/srv/donnees/clients.csv` a été lu par le compte compromis pendant l'intrusion. Rédiger les éléments d'une notification à la CNIL (contenu minimal de l'article 33(3), voir la partie 10), **sans** l'envoyer réellement.
8. Décider, en le justifiant, si la cellule de crise doit être activée pour cet incident précis.
9. Rédiger le rapport post-incident complet (partie 12).

??? success "Corrigé : déroulé attendu et points de contrôle"
    **Partie technique**

    **1 à 3.** Même déroulé que la partie 3, puis :
    ```text
    root@incidents-attaquante:~# ssh support@192.168.8.100
    support@incidents-cible:~$ exit
    root@incidents-attaquante:~# ssh-keygen -t ed25519 -N "" -f /root/.ssh/id_persistance -q
    root@incidents-attaquante:~# ssh support@192.168.8.100 "cat >> ~/.ssh/authorized_keys" < /root/.ssh/id_persistance.pub
    root@incidents-attaquante:~# ssh -i /root/.ssh/id_persistance -o IdentitiesOnly=yes support@192.168.8.100 whoami
    support
    ```
    Cette technique correspond à **T1098.004 — SSH Authorized Keys** (sous-technique de T1098 Account Manipulation), tactiques Persistence et Privilege Escalation.

    **4.** La règle `cmd_utilisateur` (qui journalise l'exécution de toute commande par un compte `auid>=1000`) capture bien le `cat` qui écrit dans `authorized_keys` — mais seulement comme « le compte `support` a exécuté `cat` », sans dire *quel fichier* a été modifié. Aucune des quatre règles ne surveille **spécifiquement** `~/.ssh/authorized_keys` comme `cron_modif` surveille `/var/spool/cron/crontabs` : la modification du fichier lui-même reste invisible, seule l'exécution de la commande l'est. C'est un **angle mort volontaire** de ce parcours, pour illustrer qu'une préparation (partie 2) n'est jamais exhaustive — et que « une commande a été exécutée » n'est pas la même preuve que « ce fichier précis a été modifié ».

    **5.** Une règle supplémentaire comble ce blanc :
    ```text
    root@incidents-cible:~# echo '-w /home/support/.ssh/authorized_keys -p wa -k ssh_cles_modif' >> /etc/audit/rules.d/50-lab-incident.rules
    root@incidents-cible:~# augenrules --load
    ```
    Une nouvelle tentative d'écriture sur ce fichier apparaît alors avec `ausearch --input /var/log/audit/audit.log -k ssh_cles_modif -i`.

    **6.** Confinement : verrouiller `support`, bloquer l'adresse de l'attaquant. Preuves : copier `authorized_keys`, l'extrait d'`auth.log`, et l'événement `ssh_cles_modif` une fois la règle ajoutée. Éradication : retirer la ligne ajoutée dans `authorized_keys` (pas tout le fichier). Restauration : nouveau mot de passe conforme. Surveillance : conserver la nouvelle règle d'audit en plus de `fail2ban`.

    **Partie crise**

    **7.** Contenu minimal attendu (RGPD art. 33(3)) : nature de la violation (accès à un fichier de données clients via un compte compromis), catégories et nombre approximatif de personnes concernées (5 clients fictifs), point de contact, conséquences probables, mesures prises.

    **8.** Une activation de la cellule de crise se justifie si des données personnelles sont confirmées lues par un tiers non autorisé et que les délais réglementaires commencent à courir — ce qui est le cas ici dès que la lecture du fichier est confirmée (comme à l'inject 2 de la partie 11).

    **9.** Même structure qu'à la partie 12, avec cette fois une section « Impact » qui mentionne l'exposition potentielle de données personnelles, et des recommandations qui incluent la couverture des règles d'audit (point 5 ci-dessus).

    Un point qui distingue une bonne réponse d'une réponse excellente : avoir **cherché soi-même** la limite des règles d'audit de la partie 2 (point 4), plutôt que de supposer qu'elles couvraient tout parce qu'elles avaient suffi aux parties précédentes.

## Ressources

- [MITRE ATT&CK, T1098.004](https://attack.mitre.org/techniques/T1098/004/) — SSH Authorized Keys, pour qualifier le comportement.
- [Manuel d'`auditctl` sous Debian 13](https://manpages.debian.org/trixie/auditd/auditctl.8.en.html) — syntaxe des règles de surveillance de fichier.
- [Manuel de `sshd` sous Debian 13](https://manpages.debian.org/trixie/openssh-server/sshd.8.en.html) — format du fichier `authorized_keys`.

Partie précédente : [12. Retour d'expérience et rapport post-incident](12-retour-experience-rapport.md) · [Retour à l'accueil du parcours](index.md)

*[CNIL]: Commission nationale de l'informatique et des libertés
*[RGPD]: Règlement général sur la protection des données
