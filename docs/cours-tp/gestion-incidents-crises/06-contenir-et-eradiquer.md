---
title: "Contenir et éradiquer"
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

# 6. Contenir et éradiquer

!!! abstract "Résumé"
    L'incident est qualifié (partie 4) : il faut maintenant agir. Cette partie distingue deux réflexes qu'on confond souvent — **confiner** (arrêter l'hémorragie tout de suite, sans tout casser) et **éradiquer** (retirer durablement ce qui a permis l'intrusion) — et explique pourquoi l'ordre entre les deux compte. Le compte compromis de `incidents-cible` est verrouillé et les échanges avec l'adresse source bloqués dans les deux sens ; l'éradication proprement dite attendra la partie 7, une fois les preuves mises en sécurité.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 2 h |
| Version décrite | Debian 13.7, nftables 1.1.3 |
| Place dans le parcours | Partie 6 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 2 |
| Dernière mise à jour | 2026-12-01 |

!!! info "Convention de lecture"
    🖥️ **PC hôte** · 1️⃣ **incidents-cible** · 2️⃣ **incidents-attaquante** · 🐧 commande Linux · 🛟 instantané.

## 1. Les deux temps du confinement

**Confiner**, c'est limiter l'ampleur de l'incident **tout de suite**, sans attendre d'en connaître tous les détails. On distingue en général deux temps :

- **Le confinement à court terme** : des mesures rapides et souvent réversibles — débrancher un câble réseau, désactiver un compte, bloquer une adresse IP au pare-feu, arrêter un service. Le but est d'arrêter la progression de l'attaquant en quelques minutes, quitte à perturber un peu le service.
- **Le confinement à long terme** : des mesures plus durables, prises une fois l'analyse plus avancée — isoler une partie du réseau, placer les systèmes sensibles sur un VLAN (réseau local séparé logiquement), renforcer temporairement l'authentification. Il prépare la transition vers l'éradication.

!!! question "Pourquoi ne pas simplement couper la machine ?"
    Éteindre une machine compromise semble la mesure de confinement la plus radicale, mais elle a un coût : elle peut faire perdre des preuves qui n'existent qu'en mémoire vive (processus en cours, connexions réseau actives) et elle interrompt un service que l'organisation utilise peut-être encore. Le confinement cherche l'action **la moins perturbante qui arrête l'attaquant** — verrouiller un compte ou bloquer une adresse réseau est souvent suffisant et bien moins coûteux qu'un arrêt complet.

**Éradiquer**, c'est retirer ce qui a permis l'intrusion et tout ce que l'attaquant a laissé derrière lui : le compte ou la faille qui a servi de porte d'entrée, les persistances posées, les fichiers déposés. L'éradication est un geste **destructeur** — une fois la tâche cron supprimée ou le mot de passe changé, impossible de revenir en arrière pour l'étudier.

!!! warning "L'ordre compte : jamais d'éradication avant la preuve"
    Éradiquer avant d'avoir collecté de preuves, c'est détruire ce qui aurait permis de comprendre l'étendue réelle de l'intrusion, d'alimenter une éventuelle procédure judiciaire, ou de vérifier que l'éradication a bien tout couvert. C'est pourquoi ce parcours confine dans cette partie, **sans toucher à la tâche cron posée par l'attaquant**, et réserve l'éradication à la fin de la partie 7, une fois les preuves en sécurité.

## 2. Confiner `incidents-cible`

🛟 Partir de la copie de travail dans l'état `01-attaque-simulee`. Si cet état est indisponible, utiliser les sorties ci-dessous pour expliquer ce que chaque contrôle vérifie.

1️⃣ Ouvrir la **console de la VM cible** et exécuter `sudo -i` depuis `adminlab`. Garder la console ouverte pendant le réglage du pare-feu. C'est l'accès de secours si la configuration coupe le réseau.

### 2.1 Verrouiller le compte compromis

1️⃣ Sur `incidents-cible`, vérifier qu'aucune session du compte `support` n'est active, puis verrouiller son mot de passe. `who` affiche les sessions enregistrées et `ps -u support` liste les processus du compte. Si une session est encore active, noter ses caractéristiques et décider de son arrêt depuis la console avant de poursuivre.

```text
root@incidents-cible:~# who | grep support
root@incidents-cible:~# ps -u support
    PID TTY          TIME CMD
root@incidents-cible:~# passwd -l support
passwd : mot de passe changé.
root@incidents-cible:~# passwd -S support
support L 2026-11-30 0 99999 7 -1
```

Le `L` confirme que le mot de passe est verrouillé : toute authentification **par mot de passe**, y compris avec le bon mot de passe, échoue désormais.

!!! warning "Un verrouillage de mot de passe ne suffit pas toujours"
    `passwd -l` ne bloque ni une authentification par **clé SSH** déjà en place sur le compte, ni une **session déjà ouverte**. Dans le scénario de cette partie, la règle réseau complète le verrouillage du mot de passe. Si une clé SSH inconnue ou une session ouverte est repérée, documenter son état avant d'interrompre l'accès concerné. Le défi final examine ce cas.

### 2.2 Bloquer les échanges avec l’adresse source

1️⃣ Installer `nftables`, sauvegarder sa configuration et l'ouvrir dans Nano. Avant de modifier le fichier, vérifier que l'intranet répond depuis un poste autorisé, comme à la partie 2.

```bash
apt install -y nftables iputils-ping nano
cp -p /etc/nftables.conf /root/nftables-avant-confinement.conf
nano /etc/nftables.conf
```

Dans la table `inet filter` du fichier Debian, ajouter les deux lignes `ip` ci-dessous aux chaînes existantes. La chaîne `input` examine les paquets destinés à la VM. La chaîne `output` examine ceux que la VM émet. Laisser en place la chaîne `forward` et les autres lignes du fichier.

```nftables
table inet filter {
  chain input {
    type filter hook input priority filter;
    ip saddr 192.168.8.200 counter drop
  }
  chain forward {
    type filter hook forward priority filter;
  }
  chain output {
    type filter hook output priority filter;
    ip daddr 192.168.8.200 counter drop
  }
}
```

Dans Nano, faire **Ctrl+O**, puis **Entrée** pour enregistrer et **Ctrl+X** pour quitter. Vérifier la configuration avant d'appliquer les règles.

```bash
nft -c -f /etc/nftables.conf &&
    systemctl enable nftables &&
    systemctl restart nftables
nft list table inet filter
```

`nft -c -f` vérifie le fichier avant de l'appliquer. Si le contrôle signale une erreur ou si un accès légitime disparaît, revenir à la configuration précédente depuis la console. Dans le résultat, `ip saddr` désigne l'adresse IPv4 source et `ip daddr` l'adresse de destination. `counter` compte les paquets qui atteignent la règle et `drop` les jette.

```bash
cp -p /root/nftables-avant-confinement.conf /etc/nftables.conf
nft -c -f /etc/nftables.conf && systemctl restart nftables
```

Effectuer ce retour arrière uniquement en cas de problème. Il retire le blocage ajouté à cette étape.

![Sorties de nftables montrant un paquet bloqué en entrée et un en sortie pour l'adresse 192.168.8.200](images/06-001-nftables.png){ loading=lazy }
/// caption
Le test dans un espace réseau isolé de la VM montre un paquet rejeté dans chaque sens, avec un accès maintenu vers une autre adresse.
///

!!! question "Pourquoi filtrer dans les deux sens ?"
    Bloquer seulement l'entrée empêcherait les réponses provenant de l'adresse source. La cible pourrait encore émettre vers cette adresse. La règle sortante bloque ces envois pendant que la tâche cron est conservée pour la collecte.

!!! success "Vérifier son lab"
    2️⃣ Depuis `incidents-attaquante` allumée sur le même réseau, confirmer depuis cette source que la connexion est bloquée :

    ```text
    adminlab@incidents-attaquante:~$ ssh -o ConnectTimeout=3 adminlab@192.168.8.100
    ssh: connect to host 192.168.8.100 port 22: Connection timed out
    ```

    Le délai d'attente est cohérent avec une règle `drop`. Contrôler que SSH reste actif sur la cible avec `systemctl is-active ssh` et que l'intranet répond toujours depuis le poste autorisé utilisé avant la modification.

    1️⃣ Sur la cible, consulter le compteur de la règle de sortie, lancer le test de connectivité, puis consulter de nouveau le compteur.

    ```bash
    nft list chain inet filter output
    ping -c 1 -W 2 192.168.8.200
    nft list chain inet filter output
    ```

    Le ping ne reçoit pas de réponse. Une augmentation du compteur `ip daddr 192.168.8.200` montre que le pare-feu de la cible a rejeté le paquet en sortie. Pour le contrôle entrant, vérifier aussi le compteur `ip saddr 192.168.8.200` après la tentative SSH.

!!! success "Prendre l'instantané `02-confinement`"
    🛟 Compte verrouillé, trafic filtré dans les deux sens et tâche cron toujours présente. Dans la console de la cible, exécuter `sync` pour écrire les modifications en attente sur le disque. Si la VM peut être arrêtée, l'éteindre proprement avant la prise de l'instantané. Sous KVM, lancer ensuite la commande depuis le [terminal hôte où la copie est identifiée](index.md#instantanes-conseilles). Avec un autre hyperviseur, prendre l'instantané de la copie dans son interface.

    ```bash
    virsh -c qemu:///system snapshot-create-as \
        "${vm_cible:?Renseigner le nom libvirt de la copie}" 02-confinement \
        --disk-only --atomic "compte support verrouillé, trafic vers et depuis 192.168.8.200 bloqué"
    ```

## 3. Les stratégies d'éradication

Une fois les preuves collectées (partie 7), plusieurs stratégies d'éradication sont possibles, de la plus légère à la plus radicale :

| Stratégie | Quand l'utiliser |
|---|---|
| Retirer l'élément précis (fichier, tâche planifiée, compte) | L'intrusion est bien circonscrite et comprise dans son intégralité |
| Changer tous les secrets exposés (mots de passe, clés) | Un compte ou une clé a pu être utilisé pour accéder à d'autres ressources |
| Corriger la vulnérabilité d'origine (mettre à jour, durcir une configuration) | La porte d'entrée est identifiée et peut se reproduire si elle n'est pas corrigée |
| Réinstaller le système depuis une sauvegarde saine | L'étendue de la compromission est incertaine, ou un accès root a pu être obtenu |

!!! question "Pourquoi parfois tout réinstaller plutôt que nettoyer ?"
    Parce qu'il est impossible de prouver une **absence** : si l'attaquant a eu un accès root, rien ne garantit qu'il n'a pas laissé une porte dérobée (*backdoor*) ailleurs que là où on a cherché. Une réinstallation complète depuis une sauvegarde antérieure à l'incident élimine ce doute, au prix d'une interruption de service plus longue. C'est un compromis entre le temps d'indisponibilité et le niveau de certitude recherché.

Dans ce lab, l'intrusion est bien circonscrite (un compte, une tâche cron) : l'éradication par retrait ciblé, à la fin de la partie 7, est suffisante.

## 4. Questions de révision

1. Quelle est la différence entre confiner et éradiquer ?
2. Pourquoi le lab verrouille-t-il le compte `support` plutôt que de le supprimer ?
3. Pourquoi ne faut-il jamais éradiquer avant d'avoir collecté les preuves ?
4. Dans quel cas une réinstallation complète est-elle préférable à un nettoyage ciblé ?

??? success "Corrigé"
    1. Confiner arrête la progression de l'attaquant tout de suite, souvent par une mesure réversible (verrouiller, bloquer). Éradiquer retire durablement ce qui a permis l'intrusion (compte, persistance, vulnérabilité), de façon généralement irréversible.
    2. Parce que le compte sert encore (c'est un compte `support` légitime de l'organisation) et que le verrouiller est réversible : une fois l'incident clos, on peut le déverrouiller avec un nouveau mot de passe, sans perdre sa configuration ni recréer le compte depuis zéro.
    3. Parce que l'éradication est destructrice : supprimer une tâche cron ou changer un mot de passe avant d'avoir collecté de preuve efface ce qui aurait permis de comprendre l'étendue exacte de l'intrusion, ou de l'utiliser dans une éventuelle procédure.
    4. Quand l'étendue de la compromission est incertaine ou qu'un accès root a pu être obtenu : on ne peut pas prouver qu'aucune autre porte dérobée n'a été posée ailleurs, donc repartir d'une sauvegarde saine réduit ce risque.

## Ressources

- ANSSI, *Crise d'origine cyber* (ANSSI-PA-089), fiches de préparation à la réponse à incident : [messervices.cyber.gouv.fr](https://messervices.cyber.gouv.fr/documents-guides/anssi-guide-gestion_crise_cyber.pdf)
- Documentation Debian, nftables : [wiki.debian.org/nftables](https://wiki.debian.org/nftables)

Partie précédente : [5. Défi du jour 1](05-defi-jour-1.md) · Partie suivante : [7. Préserver les preuves](07-preserver-les-preuves.md)
