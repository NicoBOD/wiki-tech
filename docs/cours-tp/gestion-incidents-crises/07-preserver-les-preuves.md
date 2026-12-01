---
title: "Préserver les preuves : chaîne de conservation et collecte"
date: 2026-11-30
author: Nicolas BODAINE
tags:
  - cybersecurite
  - gestion-des-incidents
  - forensique
  - travaux-pratiques
difficulty: intermédiaire
os: Debian 13.7
status: publié
---

# 7. Préserver les preuves : chaîne de conservation et collecte

!!! abstract "Résumé"
    Avant d'éradiquer quoi que ce soit, il faut mettre en sécurité ce qui prouve ce qui s'est passé — sous une forme qui tiendrait si l'incident devait un jour aller devant un juge, un assureur ou un prestataire qualifié chargé d'un second regard. Cette partie explique la notion de **chaîne de conservation**, collecte et horodate les preuves du scénario, vérifie leur intégrité après transfert, puis **termine l'éradication** laissée en suspens à la partie 6.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 2 h |
| Version décrite | Debian 13.7, `sha256sum` (coreutils), auditd (règle `lecture_donnees_clients`) |
| Place dans le parcours | Partie 7 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 2 |
| Dernière mise à jour | 2026-12-01 |

!!! info "Convention de lecture"
    🖥️ **PC hôte** · 1️⃣ **incidents-cible** · 🐧 commande Linux.

## 1. Pourquoi préserver des preuves

Même quand un incident ne débouche sur aucune procédure judiciaire, conserver des preuves rigoureuses sert à plusieurs fins :

- **Comprendre l'étendue réelle** de l'intrusion, pour ne pas sous-estimer un incident (voir la grille de gravité, partie 4).
- **Vérifier que l'éradication a tout couvert**, en comparant l'état avant et après.
- **Appuyer une déclaration réglementaire** (RGPD, NIS2 — partie 10) ou une plainte.
- **Faire relire le dossier par un tiers** : un prestataire qualifié (PRIS), un assureur cyber, ou la justice si l'affaire s'y prête.

Une preuve numérique a une particularité : elle est facile à altérer, volontairement ou par accident, souvent sans laisser de trace de l'altération elle-même. D'où l'intérêt d'une méthode de collecte rigoureuse.

## 2. La chaîne de conservation

La **chaîne de conservation** (*chain of custody*) retrace, pour chaque élément de preuve : qui l'a collecté, quand, comment, et ce qu'il en a fait ensuite. Elle répond par avance à la question « comment être sûr que cette preuve n'a pas été modifiée depuis sa collecte ? ».

Trois principes la soutiennent :

- **Copier avant de toucher** : travailler sur une copie, jamais sur l'original, pour ne pas risquer de l'altérer par inadvertance.
- **Empreinte cryptographique** : calculer une empreinte (`sha256sum`) au moment de la collecte, qui permet de vérifier à tout moment que le fichier n'a pas changé d'un seul octet.
- **Horodater et documenter** : noter qui a collecté quoi, quand, et où la copie a été mise en sécurité.

!!! question "Pourquoi une empreinte SHA-256 et pas juste une sauvegarde ?"
    Une sauvegarde garantit qu'on a *une* copie du fichier ; elle ne prouve rien sur le fait que cette copie n'a pas été modifiée après coup, volontairement ou non. Une empreinte cryptographique, calculée à la collecte et vérifiée plus tard, détecte la moindre modification : changer un seul caractère du fichier change complètement son empreinte. C'est cette propriété qui permet d'affirmer, des mois plus tard, qu'une preuve est restée intacte.

## 3. Collecter les preuves de l'incident

1️⃣ Sur `incidents-cible`, rassembler dans un dossier dédié les éléments qui prouvent l'intrusion : la tâche cron elle-même, l'extrait d'`auth.log`, l'extrait d'`auditd` qui relie `support` à la tâche posée, et — grâce à la règle posée en partie 2 — la preuve que ce même compte a lu le fichier `clients.csv`.

```text
root@incidents-cible:~# mkdir /root/preuves-INC-2026-11-30-001
root@incidents-cible:~# cd /root/preuves-INC-2026-11-30-001
root@incidents-cible:~# crontab -l -u support > crontab-support.txt
root@incidents-cible:~# grep "support" /var/log/auth.log > auth-support.log
root@incidents-cible:~# ausearch --input /var/log/audit/audit.log -k cron_modif -i > audit-cron_modif.log
root@incidents-cible:~# ausearch --input /var/log/audit/audit.log -k lecture_donnees_clients -i > audit-lecture_donnees_clients.log
root@incidents-cible:~# date -u +"%Y-%m-%dT%H:%M:%SZ" > horodatage-collecte-utc.txt
root@incidents-cible:~# sha256sum crontab-support.txt auth-support.log audit-cron_modif.log audit-lecture_donnees_clients.log horodatage-collecte-utc.txt > SHA256SUMS
root@incidents-cible:~# chmod 600 *
```

Le fichier `audit-lecture_donnees_clients.log` montre un événement avec `comm=cat`, `exe=/usr/bin/cat` et **`auid=support`** : la preuve que c'est bien le compte compromis, et non un processus système, qui a consulté `clients.csv`. C'est cette preuve précise qui alimentera la partie 10 (obligations réglementaires).

!!! question "Pourquoi utiliser `ausearch --input` plutôt que la commande sans option ?"
    C'est l'habitude prise à la partie 4 : préciser toujours le fichier avec `--input /var/log/audit/audit.log`, pour que `ausearch` lise exactement ce journal sans dépendre de la configuration de la machine. Une recherche sans `--input` qui ne renvoie rien ne prouve pas l'absence d'événement : vérifier le fichier avant de conclure.

### 3.1 Sortir les preuves de la machine compromise

Une règle simple de la chaîne de conservation : **ne jamais laisser l'unique copie d'une preuve sur le système qui a été compromis**. 🖥️ Depuis le PC hôte (ou le poste d'analyse), transférer l'archive puis vérifier qu'elle est arrivée intacte :

```text
root@incidents-cible:~# tar -czf /tmp/preuves.tar.gz -C /root preuves-INC-2026-11-30-001
root@incidents-cible:~# chmod 644 /tmp/preuves.tar.gz

user@pc-hote:~$ scp adminlab@192.168.8.100:/tmp/preuves.tar.gz ./
user@pc-hote:~$ tar -xzf preuves.tar.gz
user@pc-hote:~$ cd preuves-INC-2026-11-30-001 && sha256sum -c SHA256SUMS
crontab-support.txt: Réussi
auth-support.log: Réussi
audit-cron_modif.log: Réussi
audit-lecture_donnees_clients.log: Réussi
horodatage-collecte-utc.txt: Réussi
```

Les cinq « Réussi » confirment que les fichiers reçus ont exactement la même empreinte qu'au moment de la collecte : la chaîne de conservation tient. (Sous VirtualBox, passer par la redirection de port du [plan d'adressage](index.md#plan-dadressage) : `scp -P 2222 adminlab@127.0.0.1:/tmp/preuves.tar.gz ./`.)

### 3.2 La fiche de chaîne de conservation

Un document accompagne les preuves : qui les a collectées, quand, comment, où elles ont été transférées. Elle se construit en même temps que la collecte, pas après coup.

??? success "Exemple de fiche pour ce scénario"
    | Champ | Valeur |
    |---|---|
    | Identifiant | INC-2026-11-30-001 |
    | Système source | incidents-cible (192.168.8.100) |
    | Collecté par | analyste |
    | Méthode | copie directe + `sha256sum`, puis `scp` vers une machine de confiance |
    | Vérification après transfert | `sha256sum -c SHA256SUMS` → Réussi (5/5) |
    | Éléments | `crontab-support.txt`, `auth-support.log`, `audit-cron_modif.log`, `audit-lecture_donnees_clients.log`, `horodatage-collecte-utc.txt` |

## 4. Éradiquer, preuves en main

Les preuves sont en sécurité et leur intégrité est vérifiée : l'éradication, réservée depuis la partie 6, peut maintenant avoir lieu.

1️⃣ Retirer **uniquement** la tâche ajoutée par l'attaquant, puis vérifier qu'aucun autre foothold n'a été laissé :

```text
root@incidents-cible:~# crontab -l -u support
*/5 * * * * curl -s http://192.168.8.200:4444/beacon >/dev/null 2>&1
root@incidents-cible:~# crontab -l -u support | grep -v "beacon" | crontab -u support -
root@incidents-cible:~# crontab -l -u support
root@incidents-cible:~# ls -la /home/support/.ssh/ 2>/dev/null || echo "pas de dossier .ssh"
pas de dossier .ssh
root@incidents-cible:~# ls /etc/cron.d/
e2scrub_all
root@incidents-cible:~# ausearch --input /var/log/audit/audit.log -k comptes_modif -i | tail -3
root@incidents-cible:~# ausearch --input /var/log/audit/audit.log -k ssh_conf -i | tail -3
```

Pas de dossier `~/.ssh` pour `support` (ou, s'il existe, un `authorized_keys` vide) : l'attaquant n'a pas laissé de clé SSH. Aucune entrée inattendue dans `/etc/cron.d/`, et aucun événement de modification de `/etc/passwd` ou de `sshd_config` (en dehors de la mise en place des règles elles-mêmes, à la partie 2) : l'investigation ne trouve pas d'autre foothold que la tâche cron déjà retirée.

!!! question "Pourquoi `crontab -l | grep -v … | crontab -` plutôt que `crontab -r` ?"
    `crontab -r` supprime **toute** la table cron de l'utilisateur. Ici, l'unique tâche de `support` est celle de l'attaquant, donc le résultat serait identique — mais retirer précisément la ligne litigieuse, plutôt que tout effacer, reste la bonne habitude à prendre : un compte réel aurait pu avoir ses propres tâches légitimes à côté de celle de l'attaquant, qu'un `crontab -r` aurait supprimées par erreur.

!!! success "Vérifier son lab"
    ```text
    root@incidents-cible:~# crontab -l -u support; echo "code=$?"
    code=0
    ```

    Un code de sortie `0` avec une sortie vide confirme que la table cron existe toujours (contrairement à « no crontab for support », qui signalerait qu'elle a été entièrement supprimée) mais ne contient plus aucune tâche.

!!! success "Prendre l'instantané `03-preuves-et-eradication`"
    🛟 Preuves collectées et vérifiées, persistance supprimée, aucun autre foothold trouvé :

    ```bash
    virsh snapshot-create-as incidents-cible 03-preuves-et-eradication "preuves collectées, persistance supprimée"
    ```

## 5. Questions de révision

1. Pourquoi ne faut-il jamais travailler directement sur l'original d'une preuve numérique ?
2. À quoi sert concrètement une empreinte SHA-256 dans une chaîne de conservation ?
3. Pourquoi sortir les preuves de la machine compromise avant même l'éradication ?
4. Un `authorized_keys` vide et aucune modification détectée sur `/etc/passwd` : cela suffit-il à garantir qu'aucune autre porte dérobée n'existe ?

??? success "Corrigé"
    1. Parce que toute manipulation risque de modifier accidentellement la preuve (changer une date d'accès, écraser un fichier) et parce qu'une preuve altérée, même involontairement, perd sa valeur : elle ne peut plus garantir qu'elle reflète l'état exact du système au moment des faits.
    2. Elle permet de vérifier, à tout moment après la collecte, qu'un fichier n'a pas été modifié d'un seul octet depuis que son empreinte a été calculée : il suffit de recalculer l'empreinte et de la comparer à celle enregistrée au moment de la collecte.
    3. Parce que la machine compromise reste un système sur lequel l'attaquant a eu un accès : tant que les preuves n'existent qu'à cet endroit, un attaquant encore présent (ou revenu) pourrait les altérer ou les supprimer.
    4. Non, cela ne garantit rien de façon absolue : ces deux vérifications ciblent des footholds précis et connus (clé SSH, comptes). Une compromission plus profonde (par exemple avec un accès root) pourrait avoir laissé d'autres traces non couvertes par ces seules vérifications — d'où l'intérêt, en cas de doute, d'envisager une réinstallation complète (partie 6, section 3).

## Ressources

- NIST SP 800-86, *Guide to Integrating Forensic Techniques into Incident Response* : principes de collecte et de chaîne de conservation en environnement numérique.
- ANSSI, *Crise d'origine cyber* (ANSSI-PA-089), fiche « conduire l'investigation numérique » : [messervices.cyber.gouv.fr](https://messervices.cyber.gouv.fr/documents-guides/anssi-guide-gestion_crise_cyber.pdf)

Partie précédente : [6. Contenir et éradiquer](06-contenir-et-eradiquer.md) · Partie suivante : [8. Restaurer et surveiller](08-restaurer-et-surveiller.md)

*[PRIS]: Prestataire de réponse aux incidents de sécurité
