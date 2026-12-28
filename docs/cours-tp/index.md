---
icon: material/school
description: Cours complets et travaux pratiques en laboratoire virtuel — sauvegarde, systèmes, réseaux — pour débutants et techniciens en formation.
---

# Cours et Travaux Pratiques

Cette catégorie rassemble des **supports de formation complets**. Chaque parcours enchaîne un ou plusieurs cours théoriques et des travaux pratiques (TP) détaillés pas à pas, pensés pour être réalisés **en autonomie** par des débutants.

Tous les TP se déroulent dans un **laboratoire virtuel** : les captures d'écran, les adresses et les mots de passe indiqués sont ceux du lab décrit dans chaque parcours.

## Parcours disponibles

<div class="grid cards" markdown>

- :material-shield-lock:{ .lg .middle } __Audit, durcissement Active Directory et bastion Apache Guacamole__

    ---

    Répondre de bout en bout à un incident Active Directory en laboratoire virtuel (3 jours) : analyse de la faille LLMNR/NetNTLMv2, audit **PingCastle** avant/après, durcissement par GPO et PowerShell (LLMNR/NBT-NS/mDNS, NTLMv2, SMB Signing, **Windows LAPS**, FGPP, **Tiering Model**, SSH/UFW), puis déploiement d'un bastion **Apache Guacamole 1.6.0** (Docker + Nginx HTTPS, **LDAPS**, **MFA TOTP**, enregistrement vidéo) derrière un **VPN WireGuard** sur pfSense.

    [:octicons-arrow-right-24: Commencer le parcours](securite-ad-bastion-guacamole/index.md)

    [:material-file-pdf-box: Télécharger le cours en PDF (93 pages)](securite-ad-bastion-guacamole/fichiers/securite-ad-bastion-guacamole.pdf){ download="securite-ad-bastion-guacamole.pdf" }

- :material-robot:{ .lg .middle } __Formation agents IA : des chatbots aux équipes d'agents autonomes__

    ---

    Un cours théorique en 6 modules et 21 pages (environ 7 h de lecture), sans prérequis technique. Comprendre ce qu'est un modèle de langage, bien demander et bien vérifier, puis distinguer un chatbot (ChatGPT, Claude, Gemini, Vibe), un agent à la demande (Claude Code, Codex, Antigravity, Kilo Code), un agent proactif (Hermes, Claude Duet, ChatGPT Dots) et une équipe d'agents (Multica, Paperclip). Où ils tournent, comment ils se paient, comment leur donner des skills, une mémoire partagée et l'accès à vos applications, comment garder vos secrets hors de la conversation, et les règles de sécurité à connaître avant de laisser un agent agir.

    [:octicons-arrow-right-24: Commencer le parcours](formation-agents-ia/index.md)

    [:material-file-pdf-box: Télécharger le cours en PDF (223 pages)](formation-agents-ia/fichiers/formation-agents-ia.pdf){ download="formation-agents-ia.pdf" }

- :material-backup-restore:{ .lg .middle } __Veeam Backup & Replication 13.1 et Veeam ONE 13.2__

    ---

    Comprendre la sauvegarde (RAID, 3-2-1-1-0, PCA/PRA), installer l'appliance Linux de Veeam, créer des dépôts, sauvegarder un serveur Windows et restaurer un serveur Linux complet, puis déployer **Veeam ONE 13.2** pour superviser Hyper-V/VMware et VBR, suivre les performances, gérer les alarmes et planifier des rapports.

    [:octicons-arrow-right-24: Commencer le parcours](veeam/index.md)

    [:material-file-pdf-box: Télécharger le cours en PDF (267 pages)](veeam/fichiers/veeam.pdf){ download="veeam.pdf" }

- :material-wall-fire:{ .lg .middle } __Cluster pfSense en haute disponibilité__

    ---

    Construire un cluster actif/passif de deux pare-feux pfSense : adresses IP virtuelles CARP, synchronisation pfsync et XML-RPC, tests de bascule, agrégation LACP et mise à jour du cluster sans interruption de service.

    [:octicons-arrow-right-24: Commencer le parcours](pfsense-ha/index.md)

    [:material-file-pdf-box: Télécharger le cours en PDF (95 pages)](pfsense-ha/fichiers/pfsense-ha.pdf){ download="pfsense-ha.pdf" }

- :material-shield-alert:{ .lg .middle } __Gestion des incidents et des crises de cybersécurité__

    ---

    Détecter, analyser et traiter un incident de cybersécurité (force brute, persistance) à travers un scénario d'intrusion mis en scène dans un laboratoire virtuel, puis coordonner une crise : cellule de crise, communication, obligations réglementaires (RGPD, NIS2) et retour d'expérience.

    [:octicons-arrow-right-24: Commencer le parcours](gestion-incidents-crises/index.md)

    [:material-file-pdf-box: Télécharger le cours en PDF (68 pages)](gestion-incidents-crises/fichiers/gestion-incidents-crises.pdf){ download="gestion-incidents-crises.pdf" }

- :material-server-network:{ .lg .middle } __Virtualisation en 5 jours__

    ---

    Comprendre la virtualisation, l'hyperviseur et la machine virtuelle, créer ses VM Debian avec VMware Workstation, partager le processeur, la mémoire et le disque, maîtriser instantanés et clones, puis découvrir la virtualisation des serveurs, du réseau, du stockage, les conteneurs et le cloud.

    [:octicons-arrow-right-24: Commencer le parcours](virtualisation/index.md)

    [:material-file-pdf-box: Télécharger le cours en PDF (155 pages)](virtualisation/fichiers/virtualisation.pdf){ download="virtualisation.pdf" }

- :material-docker:{ .lg .middle } __Docker en 5 jours__

    ---

    Installer Docker sur Debian, lancer et dépanner des conteneurs, les gérer avec Portainer et LazyDocker, garder leurs données, les brancher sur le réseau, publier des services derrière un reverse proxy en HTTPS, puis construire ses images et monter un cluster Swarm. Un parcours pensé pour les administrateurs systèmes et réseaux.

    [:octicons-arrow-right-24: Commencer le parcours](docker/index.md)

    [:material-file-pdf-box: Télécharger le cours en PDF (226 pages)](docker/fichiers/docker.pdf){ download="docker.pdf" }

- :material-switch:{ .lg .middle } __Switch et routeur__

    ---

    Comprendre le rôle du hub, du switch et du routeur, puis construire ses réseaux dans Cisco Packet Tracer : table MAC, adresses IP, routes statiques, VLAN et trunk, routage inter-VLAN, switch de niveau 3, DHCP, Spanning Tree, sécurité des ports et NAT. Maquettes, corrigés, huit pannes à trouver et un défi final, à suivre en autonomie.

    [:octicons-arrow-right-24: Commencer le parcours](switch-routeur/index.md)

    [:material-file-pdf-box: Télécharger le cours en PDF (151 pages)](switch-routeur/fichiers/switch-routeur.pdf){ download="switch-routeur.pdf" }

- :material-test-tube:{ .lg .middle } __Les tests en informatique__

    ---

    Comprendre pourquoi et comment on teste, du script à l'infrastructure : tests unitaires avec pytest et Pester, tests de charge avec JMeter, tests de sécurité (scan, test d'intrusion, Nmap, OpenVAS, ZAP), puis automatisation de tous les tests dans un pipeline CI/CD avec Jenkins. Un cours de 1 h 40, sans installation.

    [:octicons-arrow-right-24: Commencer le parcours](tests/index.md)

    [:material-file-pdf-box: Télécharger le cours en PDF (42 pages)](tests/fichiers/tests.pdf){ download="tests.pdf" }

- :material-scale-balance:{ .lg .middle } __Conformité : ANSSI, RGPD et RGAA__

    ---

    Comprendre et appliquer les trois cadres qui concernent l'administration d'infrastructure : corriger une configuration avec les guides de l'ANSSI, gérer journaux, sous-traitants et violation de données avec le RGPD, auditer et réparer une page web avec le RGAA. Une journée de cours et d'exercices, sans machine virtuelle.

    [:octicons-arrow-right-24: Commencer le parcours](conformite-anssi-rgpd-rgaa/index.md)

    [:material-file-pdf-box: Télécharger le cours en PDF (90 pages)](conformite-anssi-rgpd-rgaa/fichiers/conformite-anssi-rgpd-rgaa.pdf){ download="conformite-anssi-rgpd-rgaa.pdf" }

</div>

## Autres cours et TP du wiki

Ces supports, plus anciens, sont rangés dans leur catégorie thématique :

- [Découvrir les fonctions serveur de Windows Server](../systemes/windows-server-fonctions-serveur.md) — 21 h de cours et travaux dirigés : stockage, partages SMB, quotas, IIS, sauvegarde.
- [Découvrir les services d'infrastructure Windows Server](../systemes/windows-server-dns-ad-dhcp-wins.md) — 21 h : DNS, Active Directory, GPO, DHCP et WINS.

## Comment utiliser ces supports

- **Suivre l'ordre** des parties : chaque TP s'appuie sur le précédent.
- **Prendre des instantanés** (*snapshots*) des machines virtuelles aux points indiqués (🛟) : en cas d'erreur, on revient en arrière en un clic au lieu de tout recommencer.
- **Chercher avant d'ouvrir les corrigés** : ils sont repliés exprès.
- **Lire les encadrés** « Pourquoi ? » : ils expliquent ce que fait chaque réglage. Comprendre vaut mieux que recopier.
