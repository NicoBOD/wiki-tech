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
    `sha256sum` calcule une valeur à partir du contenu du fichier. À la réception, le calcul est refait et comparé à la valeur de référence. Une différence signale que le contenu a changé. Conserver le manifeste des empreintes dans un lieu de confiance et consigner qui a collecté chaque fichier. La comparaison renseigne sur l'intégrité depuis la collecte, tandis que le journal de collecte renseigne sur la provenance.

## 3. Collecter les preuves de l'incident

🖥️ Si la copie a été éteinte pour prendre l'instantané `02-confinement`, redémarrer cette copie depuis l'hôte.

1️⃣ Depuis sa console dans l'état de fin de la partie 6, ouvrir un terminal administrateur avec `sudo -i` et rassembler dans un nouveau dossier les éléments qui prouvent l'intrusion : la tâche cron elle-même, l'extrait d'`auth.log`, l'extrait d'`auditd` qui relie `support` à la tâche posée, et — grâce à la règle posée en partie 2 — la preuve que ce même compte a lu le fichier `clients.csv`.

```text
root@incidents-cible:~# mkdir -m 700 /root/preuves-INC-2026-11-30-001
root@incidents-cible:~# cd /root/preuves-INC-2026-11-30-001
root@incidents-cible:~# crontab -l -u support > crontab-support.txt
root@incidents-cible:~# grep "support" /var/log/auth.log > auth-support.log
root@incidents-cible:~# ausearch --input /var/log/audit/audit.log -k cron_modif -i > audit-cron_modif.log
root@incidents-cible:~# ausearch --input /var/log/audit/audit.log -k lecture_donnees_clients -i > audit-lecture_donnees_clients.log
root@incidents-cible:~# date -u +"%Y-%m-%dT%H:%M:%SZ" > horodatage-collecte-utc.txt
```

Vérifier que les extractions attendues contiennent des événements avec `wc -l *.log`. Si le dossier de collecte existe déjà, choisir un nom distinct et le reporter dans la suite. Relier `auid=support` au chemin `clients.csv` à l'aide de l'identifiant d'événement de la [partie 4](04-analyser-qualifier-incident.md#34-verifier-lacces-aux-donnees). L'horodatage de collecte est en UTC : le `Z` final indique ce fuseau.

Calculer ensuite les empreintes des fichiers.

```text
root@incidents-cible:~# sha256sum crontab-support.txt auth-support.log audit-cron_modif.log audit-lecture_donnees_clients.log horodatage-collecte-utc.txt > SHA256SUMS
root@incidents-cible:~# chmod 600 *
```

!!! question "Pourquoi utiliser `ausearch --input` plutôt que la commande sans option ?"
    C'est le piège rencontré à la partie 4 : sur cette image, `ausearch` sans `--input` ne trouve rien, même quand l'événement existe. L'habitude à garder : préciser toujours le fichier avec `--input /var/log/audit/audit.log`.

### 3.1 Sortir les preuves de la machine compromise

1️⃣ Sur la cible, déposer une archive lisible par `adminlab` uniquement. La commande `mktemp` choisit un nom encore libre. Noter le chemin affiché par `printf`.

```bash
archive=$(mktemp /home/adminlab/preuves-XXXXXX.tar.gz)
tar -czf "$archive" -C /root preuves-INC-2026-11-30-001
chown adminlab "$archive"
printf '%s\n' "$archive"
```

🖥️ Depuis un poste de confiance qui peut joindre le réseau du lab, ouvrir un terminal et créer un dossier de réception privé. Utiliser un shell Bash sur ce poste. Les commandes de réception ci-dessous utilisent la syntaxe de Bash. SCP transfère des fichiers via SSH.

```bash
reception=$(mktemp -d)
cd "$reception"
```

Exécuter `read -r archive`, coller le chemin affiché par la VM et valider. Sur une première connexion, vérifier l'empreinte de la clé présentée par SSH. Sur la console de la cible, `ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub` affiche l'empreinte de sa clé hôte Ed25519. Comparer les empreintes du même type de clé avant d'accepter.

```bash
scp "adminlab@192.168.8.100:$archive" preuves.tar.gz
```

Avec la redirection VirtualBox, utiliser `scp -P 2222 "adminlab@127.0.0.1:$archive" preuves.tar.gz` à la dernière ligne. L'option `-P`, en majuscule, indique le port de connexion. Saisir le mot de passe d'`adminlab` si SCP le demande. Si le dossier de collecte a été renommé, utiliser le même nom lors de l'extraction et du test du filtre en partie 8.

```bash
tar -xzf preuves.tar.gz
cd preuves-INC-2026-11-30-001
LC_ALL=C sha256sum -c SHA256SUMS
```

```text
crontab-support.txt: OK
auth-support.log: OK
audit-cron_modif.log: OK
audit-lecture_donnees_clients.log: OK
horodatage-collecte-utc.txt: OK
```

Les cinq résultats indiquent que les fichiers reçus concordent avec le manifeste qui les accompagne. Conserver une référence du manifeste dans le dossier d'incident du poste de confiance et inscrire l'identité de la personne qui a reçu l'archive. En cas d'erreur, vérifier l'archive et le transfert avant l'éradication.

### 3.2 La fiche de chaîne de conservation

Un document accompagne les preuves : qui les a collectées, quand, comment, où elles ont été transférées. Elle se construit en même temps que la collecte, pas après coup.

??? success "Exemple de fiche pour ce scénario"
    | Champ | Valeur |
    |---|---|
    | Identifiant | INC-2026-11-30-001 |
    | Système source | incidents-cible (192.168.8.100) |
    | Collecté par | analyste |
    | Date de collecte | 2026-11-30T22:44:32Z dans l'exemple |
    | Remis à, à quelle heure et où | à compléter à réception : personne, horodatage et emplacement protégé |
    | Méthode | copie directe + `sha256sum`, puis `scp` vers une machine de confiance |
    | Vérification après transfert | `sha256sum -c SHA256SUMS` → OK (5/5) |
    | Éléments | `crontab-support.txt`, `auth-support.log`, `audit-cron_modif.log`, `audit-lecture_donnees_clients.log`, `horodatage-collecte-utc.txt` |

## 4. Éradiquer, preuves en main

Les preuves sont en sécurité et leur intégrité est vérifiée : l'éradication, réservée depuis la partie 6, peut maintenant avoir lieu.

1️⃣ Afficher d'abord la table avec `crontab -l -u support`. Comparer la ligne inconnue à celle conservée dans `crontab-support.txt`. Ouvrir ensuite la table avec `crontab -e -u support` et retirer uniquement cette ligne. Si le système demande un éditeur, choisir celui dont on connaît les commandes d'enregistrement et de fermeture.

Examiner quelques autres emplacements où une persistance pourrait subsister.

```bash
ls -ld /home/support/.ssh /home/support/.ssh/authorized_keys
ls /etc/cron.d/
ausearch --input /var/log/audit/audit.log -k comptes_modif -i
ausearch --input /var/log/audit/audit.log -k ssh_conf -i
```

Sur dossier, utiliser les extraits de la partie 4 pour indiquer les éléments à conserver et la fiche ci-dessus pour consigner la collecte qui serait nécessaire.

Le fichier `authorized_keys` liste les clés publiques autorisées pour accéder au compte par SSH. Sur une installation neuve, il peut être absent. Dans l'état fourni, il est vide. Comparer les autres résultats à l'état attendu de la machine. Une recherche ciblée renseigne sur ces emplacements et les règles configurées.

!!! question "Pourquoi retirer une seule ligne ?"
    Sur un système qui exécute aussi des tâches légitimes, supprimer la table entière avec `crontab -r` interromprait ces tâches. La comparaison avec la copie conservée permet de choisir précisément la ligne à supprimer.

!!! success "Vérifier son lab"
    ```text
    root@incidents-cible:~# crontab -l -u support; echo "code=$?"
    code=0
    ```

    Un code de sortie `0` avec une sortie vide indique que la table est présente et vide. Si elle contenait aussi des tâches légitimes, les vérifier à l'aide de la copie collectée. Avant de poursuivre, vérifier les cinq lignes `OK` sur le poste de réception.

!!! success "Prendre l'instantané `03-preuves-et-eradication`"
    🛟 Preuves collectées et vérifiées, persistance supprimée, aucun autre mécanisme de persistance trouvé :

    Sous KVM, lancer la commande depuis le terminal hôte qui identifie la copie. Avec un autre hyperviseur, prendre un instantané de la copie dans son interface.

    ```bash
    virsh -c qemu:///system snapshot-create-as \
        "${vm_cible:?Renseigner le nom libvirt de la copie}" 03-preuves-et-eradication \
        --disk-only --atomic "preuves collectées, persistance supprimée"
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
    4. Non, cela ne garantit rien de façon absolue : ces deux vérifications ciblent des mécanismes de persistance précis et connus (clé SSH, comptes). Une compromission plus profonde (par exemple avec un accès root) pourrait avoir laissé d'autres traces non couvertes par ces seules vérifications — d'où l'intérêt, en cas de doute, d'envisager une réinstallation complète (partie 6, section 3).

## Ressources

- NIST SP 800-86, *Guide to Integrating Forensic Techniques into Incident Response* : principes de collecte et de chaîne de conservation en environnement numérique.
- ANSSI, *Crise d'origine cyber* (ANSSI-PA-089), fiche « conduire l'investigation numérique » : [messervices.cyber.gouv.fr](https://messervices.cyber.gouv.fr/documents-guides/anssi-guide-gestion_crise_cyber.pdf)

Partie précédente : [6. Contenir et éradiquer](06-contenir-et-eradiquer.md) · Partie suivante : [8. Restaurer et surveiller](08-restaurer-et-surveiller.md)

*[PRIS]: Prestataire de réponse aux incidents de sécurité
