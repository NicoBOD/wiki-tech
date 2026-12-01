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
    Le défi de synthèse s'appuie sur le dossier d'une nouvelle intrusion. Il faut apprécier ce que les traces permettent d'établir, proposer un confinement et une surveillance, puis documenter les décisions de crise.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 1 h 30 |
| Version décrite | MITRE ATT&CK T1098.004 (SSH Authorized Keys) |
| Place dans le parcours | Partie 13 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 3 |
| Dernière mise à jour | 2026-12-01 |

## 1. La mise en situation

Le dossier prolonge l'[incident des parties 3 et 4](04-analyser-qualifier-incident.md). Dans cette variante fictive, le dossier d'enquête indique une entrée inconnue dans `/home/support/.ssh/authorized_keys` et une authentification par clé du compte `support`. Pour l'exercice, retenir aussi l'accès en lecture au fichier clients établi dans le [journal de la partie 4](04-analyser-qualifier-incident.md#34-verifier-lacces-aux-donnees).

Une **clé publique autorisée** est une entrée qu'OpenSSH peut accepter pour authentifier un compte lorsque le client prouve qu'il détient la clé privée correspondante. Une entrée ajoutée sans autorisation relève de la sous-technique MITRE ATT&CK **T1098.004**.

### Dossier technique

Extrait des règles actives de la cible. La commande `sudo auditctl -l` permet de consulter ces règles si la VM est disponible.

```text
-a always,exit -F arch=b64 -S execve -F auid>=1000 -F auid!=-1 -F key=cmd_utilisateur
-w /var/spool/cron/crontabs -p wa -k cron_modif
-w /etc/passwd -p wa -k comptes_modif
-w /etc/ssh/sshd_config -p wa -k ssh_conf
-w /srv/donnees/clients.csv -p r -k lecture_donnees_clients
```

1. Indiquer ce que ces règles peuvent établir à propos de l'exécution d'un programme et de la modification du fichier de clés.
2. Proposer une surveillance qui permette d'attribuer une future modification du fichier. Indiquer comment vérifier le dispositif avec une modification bénigne.
3. Proposer des actions de confinement, collecte, éradication, restauration et surveillance. Pour chacune, préciser le résultat attendu ou la trace à garder.

### Décisions de crise

4. Rédiger un projet de notification à la CNIL en appliquant l'article 33, paragraphe 3 du RGPD au scénario fictif.
5. Justifier la décision d'activer la cellule de crise ou de poursuivre avec les procédures habituelles. Indiquer quel fait nouveau pourrait changer cette décision.
6. Rédiger un rapport post-incident qui distingue les faits établis, les risques et les questions ouvertes.

??? success "Corrigé : déroulé attendu et points de contrôle"
    1. La règle `cmd_utilisateur` journalise les exécutions qui correspondent à ses critères. Le dossier indique qu'une session SSH par clé a abouti et qu'une entrée inconnue est présente. Les règles affichées surveillent la configuration du serveur SSH (`sshd_config`). Aucune ne surveille les modifications du fichier de clés du compte. Conserver séparément les constats provenant de l'authentification, de l'examen du fichier et de l'audit.
    2. Une règle de surveillance possible est `-w /home/support/.ssh/authorized_keys -p wa -k ssh_cles_modif` si le fichier existe. L'option `-p wa` vise les écritures et les changements d'attributs. Après chargement de la règle, une modification bénigne des attributs à ce chemin dans une copie de travail de la VM permet de contrôler le résultat avec `ausearch --input /var/log/audit/audit.log -k ssh_cles_modif -i`. Rapprocher le chemin du fichier, l'heure et l'identité de session pour le même événement. La nouvelle règle renseigne sur les événements ultérieurs à son activation.
    3. Limiter l'accès réseau en gardant la console d'administration. Documenter les sessions ouvertes et, si nécessaire, les interrompre. Conserver le fichier de clés et les journaux, horodater la collecte et vérifier les empreintes après le transfert. Retirer l'entrée inconnue en préservant les entrées légitimes. Contrôler les accès et surveiller les changements ultérieurs. Le verrouillage du mot de passe seul laisse possible l'authentification avec une clé autorisée.
    4. Décrire la nature de la violation simulée, les catégories de données et le nombre approximatif de personnes et d'enregistrements, le point de contact, les conséquences probables et les mesures prises. Dans un cas réel, l'[évaluation du risque](10-gerer-une-crise.md) détermine s'il faut transmettre la notification.
       Exemple de notification fictive. « L'équipe a établi qu'un compte compromis a ouvert un fichier de coordonnées. Le dossier concerne cinq personnes et cinq fiches. Nous étudions un risque de messages frauduleux ciblés. La source est bloquée et les preuves sont conservées. Nous compléterons l'évaluation après examen des transferts. Le point de contact est le DPO de l'organisation fictive. »

    5. Motiver la décision selon les critères d'escalade de l'organisation. Par exemple, une divulgation confirmée et une sollicitation de la presse peuvent justifier la coordination par une cellule de crise. Le responsable de traitement suit les échéances réglementaires même si la situation relève encore des procédures habituelles.
    6. Reprendre la structure du [rapport post-incident](12-retour-experience-rapport.md). Préciser la limite des journaux disponibles et prévoir un contrôle régulier de la couverture d'audit.

## Ressources

- [MITRE ATT&CK, T1098.004](https://attack.mitre.org/techniques/T1098/004/) — référence pour identifier le comportement.
- [Manuel d'`auditctl` sous Debian 13](https://manpages.debian.org/trixie/auditd/auditctl.8.en.html) — liste des règles et signification des permissions de surveillance.
- [Manuel de `sshd` sous Debian 13](https://manpages.debian.org/trixie/openssh-server/sshd.8.en.html) — format du fichier de clés autorisées.

Partie précédente : [12. Retour d'expérience et rapport post-incident](12-retour-experience-rapport.md) · [Retour à l'accueil du parcours](index.md)

*[CNIL]: Commission nationale de l'informatique et des libertés
*[RGPD]: Règlement général sur la protection des données
