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

- **L'éradication est-elle complète ?** (voir la vérification de la partie 7 : pas d'autre foothold trouvé)
- **La cause profonde est-elle traitée ?** Dans ce lab, un mot de passe faible : le réactiver à l'identique referait recommencer l'incident immédiatement.
- **Une surveillance est-elle en place** pour détecter une récidive plus tôt que la dernière fois ?

!!! question "Pourquoi ne pas simplement supprimer le compte `support` ?"
    Ce serait la solution la plus simple, mais elle suppose que le compte n'a plus d'usage légitime — ce qui n'est pas toujours vrai en dehors d'un lab pédagogique. Ce parcours choisit de le réactiver avec un mot de passe conforme, pour illustrer le cas le plus fréquent en entreprise : un compte légitime, mal protégé, qu'il faut corriger plutôt que supprimer.

## 2. Restaurer le service

1️⃣ Sur `incidents-cible`, déverrouiller le compte `support` et lui donner un mot de passe qui respecte la politique du lab (au moins 12 caractères, majuscule, minuscule, chiffre, caractère spécial, sans année ; celui du [tableau des comptes](index.md#comptes-et-mots-de-passe)). La saisie est masquée :

```text
root@incidents-cible:~# passwd -u support
passwd : mot de passe changé.
root@incidents-cible:~# passwd support
Nouveau mot de passe :
Retapez le nouveau mot de passe :
passwd : mot de passe mis à jour avec succès
root@incidents-cible:~# passwd -S support
support P 2026-11-30 0 99999 7 -1
```

Le `P` confirme que le compte a de nouveau un mot de passe valide (au lieu du `L` verrouillé de la partie 6).

!!! success "Vérifier son lab"
    ```text
    root@incidents-cible:~# systemctl is-active nginx ssh auditd
    active
    active
    active
    ```

    Les services qui comptent pour l'intranet et l'investigation sont bien actifs.

!!! question "Et l'adresse 192.168.8.200, toujours bloquée ?"
    Le blocage posé en partie 6 reste en place : dans ce scénario, l'adresse appartient à la machine qui a servi à l'attaque. Il ne serait levé qu'une fois cette machine elle-même vérifiée saine — ce qui n'a pas été fait ici, puisque `incidents-attaquante` joue volontairement l'attaquant pour tout le parcours. Si l'adresse avait appartenu à une infrastructure extérieure clairement malveillante, elle resterait bloquée durablement, en liste noire.

## 3. Mettre en place une surveillance

Une force brute aussi simple que celle de la partie 3 (15 mots de passe) se détecte très bien avec un outil dédié, qui bloque automatiquement une adresse après un nombre défini d'échecs. 1️⃣ Installer et configurer `fail2ban` :

```text
root@incidents-cible:~# apt install -y fail2ban
[...]
root@incidents-cible:~# tee /etc/fail2ban/jail.d/lab-ssh.conf <<'EOF'
[sshd]
enabled = true
backend = systemd
maxretry = 5
bantime = 1h
findtime = 10m
EOF
root@incidents-cible:~# systemctl enable --now fail2ban
```

`maxretry = 5` et `findtime = 10m` signifient : 5 échecs en moins de 10 minutes depuis la même adresse déclenchent un bannissement d'une heure (`bantime = 1h`).

### 3.1 Vérifier que la surveillance fonctionne réellement

Une configuration qu'on n'a jamais vue agir n'est qu'une promesse. 🖥️ Depuis une machine qui n'est **pas** déjà bloquée par le pare-feu (par exemple le PC hôte, via la passerelle du réseau NAT), provoquer volontairement plusieurs échecs. Chaque tentative demande un mot de passe : appuyer sur **Entrée** (mot de passe vide) à chaque invite pour provoquer un échec.

```text
user@pc-hote:~$ for i in 1 2 3 4 5 6; do ssh -o ConnectTimeout=3 utilisateurinconnu@192.168.8.100; done
```

1️⃣ Sur `incidents-cible`, constater le bannissement :

```text
root@incidents-cible:~# fail2ban-client status sshd
Status for the jail: sshd
|- Filter
|  |- Currently failed:	0
|  |- Total failed:	5
|  `- Journal matches:	_SYSTEMD_UNIT=ssh.service + _COMM=sshd
`- Actions
   |- Currently banned:	1
   |- Total banned:	1
   `- Banned IP list:	192.168.8.1
```

L'adresse qui a multiplié les échecs apparaît bannie. `fail2ban` agit en ajoutant ses propres règles au pare-feu (une table `f2b-table` distincte de celle posée à la partie 6), visibles avec `nft list ruleset`.

!!! question "Pourquoi tester avec une autre adresse que celle de l'attaquant du scénario ?"
    Parce que `192.168.8.200` est déjà bloquée par la règle posée en partie 6 : les paquets n'atteignent jamais `fail2ban`, qui ne voit donc rien à bannir depuis cette adresse. Tester avec une adresse encore autorisée (ici celle du PC hôte, via la passerelle) est le seul moyen de vérifier que `fail2ban` réagit bien de lui-même.

Pour ne pas rester bloqué après le test :

```text
root@incidents-cible:~# fail2ban-client set sshd unbanip 192.168.8.1
```

Le journal `fail2ban.log` garde une trace du bannissement puis du débannissement de l'adresse de test :

![Statut de la jail sshd (plus aucune adresse bannie) et deux lignes du journal fail2ban : Ban puis Unban de 192.168.8.1](images/08-001-fail2ban.png){ loading=lazy }
/// caption
Après le débannissement, la jail n'a plus d'adresse bannie, et `/var/log/fail2ban.log` conserve le bannissement de test puis sa levée.
///

!!! success "Prendre l'instantané `04-restaure-surveille`"
    🛟 Compte `support` réactivé avec un mot de passe conforme, `fail2ban` installé et vérifié, blocage de l'attaquant conservé :

    ```bash
    virsh snapshot-create-as incidents-cible 04-restaure-surveille "support réactivé, fail2ban vérifié"
    ```

    Sous VMware Workstation, VirtualBox ou Proxmox VE, prendre l'instantané équivalent depuis l'interface.

## 4. Questions de révision

1. Citer deux conditions à vérifier avant de considérer un retour à la normale comme sûr.
2. Que signifie exactement `maxretry = 5` et `findtime = 10m` dans une configuration fail2ban ?
3. Pourquoi le test de la section 3.1 utilise-t-il une adresse différente de celle du scénario d'attaque ?
4. `fail2ban` aurait-il empêché la force brute réussie de la partie 3 ?

??? success "Corrigé"
    1. Par exemple : l'éradication est vérifiée complète (pas d'autre foothold trouvé), et la cause profonde (ici, le mot de passe faible) est corrigée — réactiver le compte à l'identique aurait recréé la même faille.
    2. 5 échecs d'authentification pour la même adresse IP, survenus en moins de 10 minutes, déclenchent le bannissement de cette adresse (pour la durée définie par `bantime`).
    3. Parce que l'adresse de l'attaquant du scénario (`192.168.8.200`) est déjà bloquée par la règle nftables posée à la partie 6 : ses paquets n'atteignent jamais le service SSH, donc fail2ban ne peut rien observer depuis cette adresse. Une adresse encore autorisée est nécessaire pour vérifier que fail2ban agit de lui-même.
    4. Oui, très probablement : 15 tentatives en quelques secondes dépasse largement le seuil de 5 échecs en 10 minutes ; l'adresse de l'attaquant aurait été bannie bien avant que la bonne combinaison (`support` / `soleil123`) ne soit atteinte, ce qui aurait empêché la connexion réussie.

## Ressources

- Documentation fail2ban : [github.com/fail2ban/fail2ban/wiki](https://github.com/fail2ban/fail2ban/wiki)
- NIST SP 800-61 révision 3, fonction **Recover** : critères de retour à un fonctionnement normal.

Partie précédente : [7. Préserver les preuves](07-preserver-les-preuves.md) · Partie suivante : [9. Défi du jour 2](09-defi-jour-2.md)
