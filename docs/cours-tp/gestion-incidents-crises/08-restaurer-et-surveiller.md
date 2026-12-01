---
title: "Restaurer et surveiller"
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

# 8. Restaurer et surveiller

!!! abstract "Résumé"
    L'éradication est faite : il reste à remettre le service en état normal, et à s'assurer qu'une attaque similaire ne recommencera pas sans être détectée beaucoup plus tôt. Cette partie réactive le compte `support` avec un mot de passe conforme à la politique du lab, puis installe une surveillance automatique des tentatives de connexion SSH — testée en conditions réelles.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 1 h 30 |
| Version décrite | Debian 13.7, fail2ban 1.1 |
| Place dans le parcours | Partie 8 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 2 |
| Dernière mise à jour | 2026-12-01 |

!!! info "Convention de lecture"
    🖥️ **PC hôte** · 1️⃣ **incidents-cible** · 🐧 commande Linux.

## 1. Décider du retour en production

Revenir à un fonctionnement normal n'est pas automatique dès que l'éradication est faite : quelques questions se posent avant de rouvrir un service ou de réactiver un compte.

- **L'éradication est-elle complète ?** (voir la vérification de la partie 7 : contrôles des mécanismes de persistance)
- **La cause profonde est-elle traitée ?** Dans ce lab, un mot de passe faible : le réactiver à l'identique referait recommencer l'incident immédiatement.
- **Une surveillance est-elle en place** pour détecter une récidive plus tôt que la dernière fois ?

!!! question "Pourquoi ne pas simplement supprimer le compte `support` ?"
    Ce serait la solution la plus simple, mais elle suppose que le compte n'a plus d'usage légitime — ce qui n'est pas toujours vrai en dehors d'un lab pédagogique. Ce parcours choisit de le réactiver avec un mot de passe conforme, pour illustrer le cas le plus fréquent en entreprise : un compte légitime, mal protégé, qu'il faut corriger plutôt que supprimer.

## 2. Restaurer le service

1️⃣ Ouvrir la console d'`incidents-cible` et passer en administrateur (`sudo -i`). Définir directement le [nouveau mot de passe de `support`](index.md#comptes-et-mots-de-passe). La commande de changement remplace le mot de passe verrouillé par le nouveau. Ainsi, l'ancien mot de passe reste inutilisable pendant la remise en service.

```text
root@incidents-cible:~# passwd support
Nouveau mot de passe :
Retapez le nouveau mot de passe :
passwd : mot de passe mis à jour avec succès
root@incidents-cible:~# passwd -S support
support P 2026-11-30 0 99999 7 -1
```

Le `P` indique qu'un mot de passe utilisable est défini. Ici, le `L` de la partie 6 indiquait le verrouillage du mot de passe.

!!! success "Vérifier son lab"
    ```text
    root@incidents-cible:~# systemctl is-active nginx ssh auditd
    active
    active
    active
    ```

    Vérifier aussi l'ouverture de l'intranet depuis un poste autorisé (voir [partie 2](02-se-preparer-equipe-lab.md#25-verifier-son-lab)). Les contrôles de service en console indiquent que les processus tournent. Le navigateur vérifie que le site est accessible depuis le poste qui doit l'utiliser.

!!! question "Et l'adresse 192.168.8.200, toujours bloquée ?"
    Le blocage posé en partie 6 reste en place : dans ce scénario, l'adresse appartient à la machine qui a servi à l'attaque. Le maintien ou la levée de ce blocage fait partie des décisions à consigner selon le risque résiduel et les besoins de service.

## 3. Mettre en place une surveillance

1️⃣ Installer et configurer `fail2ban`. Un **filtre** reconnaît des lignes de journal. Une **jail** associe un filtre, des seuils et une action de blocage pour un service. Dans ce TP, la jail `sshd` surveille la journalisation du serveur SSH.

```text
root@incidents-cible:~# apt install -y fail2ban python3-systemd
[...]
root@incidents-cible:~# tee /etc/fail2ban/jail.d/lab-ssh.conf <<'EOF'
[sshd]
enabled = true
backend = systemd
banaction = nftables
maxretry = 5
bantime = 1h
findtime = 10m
EOF
root@incidents-cible:~# fail2ban-client -t
root@incidents-cible:~# systemctl enable fail2ban
root@incidents-cible:~# systemctl restart fail2ban
```

`maxretry = 5` et `findtime = 10m` signifient : 5 échecs en moins de 10 minutes depuis la même adresse déclenchent un bannissement d'une heure (`bantime = 1h`).

### 3.1 Vérifier le filtre et le service

1️⃣ Sur la cible, tester le filtre à partir du fichier d'authentification collecté en partie 7. Le test lit les lignes du fichier et indique combien le filtre en reconnaît. Reporter le nom du dossier de la partie 7 s'il diffère de l'exemple.

```bash
LC_ALL=C fail2ban-regex /root/preuves-INC-2026-11-30-001/auth-support.log /etc/fail2ban/filter.d/sshd.conf
fail2ban-client status sshd
```

Dans l'extrait du scénario, le filtre fait correspondre 10 des 44 lignes. Le nombre varie avec le journal. Ce contrôle vérifie la reconnaissance des événements dans un fichier. `status sshd` confirme que la jail est chargée. Ces commandes ne déclenchent pas de bannissement. La capture associe un état de la jail à deux lignes d'un test antérieur conservées dans le journal.

![État de la jail sshd et deux lignes du journal fail2ban montrant le bannissement puis le débannissement de 192.168.8.1](images/08-001-fail2ban.png){ loading=lazy }
/// caption
L'état de la jail affiche zéro adresse bannie. Les lignes datées `Ban` et `Unban` proviennent d'un test antérieur du service actif.
///

!!! success "Vérifier son lab"
    Sur la cible, `fail2ban-client status sshd` doit afficher les sections `Filter` et `Actions`. Comparer aussi les résultats de `fail2ban-client get sshd maxretry`, `fail2ban-client get sshd findtime` et `fail2ban-client get sshd bantime` aux valeurs attendues : `5`, `600` et `3600` (durées en secondes).

!!! note "Comment lire les compteurs ?"
    `Currently banned` est le nombre d'adresses actuellement bannies. `Total banned` reflète les bannissements comptés par la jail en cours. Les lignes datées du journal permettent de retrouver les événements antérieurs. Avec l'action nftables, les règles de bannissement peuvent être installées au premier bannissement.

!!! success "Prendre l'instantané `04-restaure-surveille`"
    🛟 Compte `support` réactivé avec un mot de passe conforme, `fail2ban` installé et vérifié, règle de confinement conservée :

    Sous KVM, lancer la commande depuis le terminal hôte qui identifie la copie. Avec un autre hyperviseur, prendre un instantané de la copie dans son interface.

    ```bash
    virsh -c qemu:///system snapshot-create-as \
        "${vm_cible:?Renseigner le nom libvirt de la copie}" 04-restaure-surveille \
        --disk-only --atomic "support réactivé, fail2ban vérifié"
    ```

## 4. Questions de révision

1. Citer deux conditions à vérifier avant de considérer un retour à la normale comme sûr.
2. Que signifie exactement `maxretry = 5` et `findtime = 10m` dans une configuration fail2ban ?
3. Que vérifient respectivement `fail2ban-regex` et `fail2ban-client status sshd` ?
4. Un seuil de cinq échecs garantit-il l'absence de connexion non autorisée ?

??? success "Corrigé"
    1. Par exemple : l'éradication est vérifiée complète (contrôles des mécanismes de persistance), et la cause profonde (ici, le mot de passe faible) est corrigée — réactiver le compte à l'identique aurait recréé la même faille.
    2. 5 échecs d'authentification pour la même adresse IP, survenus en moins de 10 minutes, déclenchent le bannissement de cette adresse (pour la durée définie par `bantime`).
    3. `fail2ban-regex` vérifie la reconnaissance des traces dans un fichier. `status sshd` indique que la jail est chargée et présente ses compteurs. Les événements `Ban` et `Unban` documentent l'action effectivement réalisée.
    4. Le seuil déclenche le bannissement après le nombre d'échecs surveillés pour une même adresse. Une authentification avec un identifiant valide peut réussir avant cette limite. La protection des comptes et la surveillance des connexions réussies restent utiles.

## Ressources

- [Manuel de la configuration fail2ban sur Debian 13](https://manpages.debian.org/trixie/fail2ban/jail.conf.5.en.html) — fonctionnement d'une jail, choix du journal et seuils.
- NIST SP 800-61 révision 3, fonction **Recover** : critères de retour à un fonctionnement normal.

Partie précédente : [7. Préserver les preuves](07-preserver-les-preuves.md) · Partie suivante : [9. Défi du jour 2](09-defi-jour-2.md)
