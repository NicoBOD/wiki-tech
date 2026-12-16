---
title: "Appliquer les guides de l'ANSSI"
date: 2026-12-16
author: Nicolas BODAINE
tags:
  - cours
  - conformite
  - securite
  - anssi
  - durcissement
difficulty: intermédiaire
os: Indépendant du système (RGAA 4.1.2, RGPD, guides ANSSI)
status: publié
---

<!-- ============================================================ -->
<!-- ⚠️ RAPPEL IMPORTANT :                                          -->
<!-- Pensez TOUJOURS à ajouter une entrée dans le fichier d'index  -->
<!-- (index.md) du dossier correspondant (ex: docs/cloud/index.md) -->
<!-- afin de référencer ce nouvel article et permettre aux         -->
<!-- visiteurs de le trouver et de cliquer dessus !                -->
<!-- ============================================================ -->

# Appliquer les guides de l'ANSSI

!!! abstract "Résumé"
    Cette partie présente l'**ANSSI**, ses missions et ses publications, puis montre comment transformer un guide en **actions concrètes** sur une infrastructure : choisir les mesures, repérer les écarts, classer les priorités et garder des preuves.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 50 min de cours et de questions |
| Version décrite | Guide d'hygiène 2.0, guide GNU/Linux 2.0, guide d'administration sécurisée 3.0 |
| Place dans le parcours | Partie 2 sur 8 du parcours [Conformité : ANSSI, RGPD et RGAA](index.md) |
| Dernière mise à jour | 2026-12-16 |

---

## 1. L'ANSSI en bref

L'**Agence nationale de la sécurité des systèmes d'information** a été créée par le décret du **7 juillet 2009**. Elle dépend du Premier ministre et est placée sous l'autorité du **SGDSN** (Secrétariat général de la défense et de la sécurité nationale). Ce n'est ni un service de police, ni un service de renseignement.

### 1.1 Cinq missions

| Mission | Concrètement | Utilité pour un administrateur |
|---|---|---|
| **Défendre** | Aider les systèmes critiques et les victimes d'attaques majeures, avec le **CERT-FR** | Avis et alertes sur les vulnérabilités |
| **Connaître** | Étudier les menaces et les techniques | Rapports sur la menace |
| **Partager** | Publier guides, outils et formations | Guides techniques, formations |
| **Accompagner** | Aider les organismes à progresser | Outils de diagnostic sur MesServicesCyber |
| **Réguler** | Évaluer, qualifier, contrôler | Produits et prestataires qualifiés |

### 1.2 Domaines d'intervention

- **État et collectivités**, opérateurs d'importance vitale, futures entités soumises à NIS 2 : suivi direct et contrôle.
- **Entreprises, associations et particuliers** : surtout des publications et des services en ligne. En cas d'attaque, une PME passe d'abord par **[17Cyber](https://17cyber.gouv.fr/)** ou par le centre de réponse aux incidents de sa région.

!!! info "Qualification et certification"
    - La **certification** atteste qu'un produit résiste à un niveau d'attaque donné, après des tests.
    - La **qualification** va plus loin : l'État **recommande** le produit ou le prestataire pour un besoin précis. Exemples : **PASSI** pour les auditeurs, **SecNumCloud** pour l'hébergement cloud.

    Les deux forment les **visas de sécurité** de l'ANSSI.

---

## 2. Normes ou recommandations ?

On parle souvent des « normes de l'ANSSI ». En réalité, l'ANSSI publie surtout des **guides** et des **recommandations**. Les règles obligatoires viennent de lois et de décrets. Les normes, comme **ISO/IEC 27001**, viennent d'organismes de normalisation.

| Guide | À quoi il sert | À lire quand… |
|---|---|---|
| **Guide d'hygiène informatique** | 42 mesures de base, en niveaux standard et renforcé | on commence |
| **Administration sécurisée des SI** | Postes, comptes et réseau d'administration | on gère des serveurs |
| **Configuration d'un système GNU/Linux** | Durcir un serveur Linux, en quatre niveaux | on installe un serveur |
| **Usage sécurisé d'(Open)SSH** | Régler le service SSH | on ouvre un accès distant |
| **Architecture d'un système de journalisation** | Collecter et protéger les journaux | on centralise les logs |
| **Authentification multifacteur et mots de passe** | Choisir une politique de mots de passe | on écrit la PSSI |

!!! tip "Lire un guide sans tout lire"
    Chaque recommandation porte un **numéro** (R1, R2…). Dans le guide GNU/Linux, elle porte aussi un **niveau** : **M** (minimal), **I** (intermédiaire), **R** (renforcé), **E** (élevé). On commence par le niveau minimal de **tous** les serveurs avant de viser le niveau élevé d'un seul.

!!! warning "Regarder la date du guide"
    Le guide SSH date d'**août 2015**. Ses principes restent valables (comptes nominatifs, pas de `root`, écoute limitée), mais des détails ont vieilli. La ligne `Protocol 2`, par exemple, n'a plus d'utilité : les versions actuelles d'OpenSSH ne proposent plus la version 1 du protocole. Croiser le guide avec la documentation du logiciel installé.

---

## 3. Le guide d'hygiène appliqué à une infrastructure

Les 42 mesures sont réparties en dix thèmes. Voici celles qui changent le plus le quotidien d'un administrateur.

| Mesure | Intitulé résumé | Traduction technique |
|:---:|---|---|
| 4 | Identifier les serveurs sensibles, tenir un schéma du réseau | Inventaire et schéma à jour |
| 5 | Inventorier les comptes privilégiés | Export mensuel des groupes d'administration |
| 6 | Organiser arrivées, départs et changements de poste | Compte désactivé **le jour** du départ |
| 8 | Identifier nommément chaque personne, séparer utilisateur et administrateur | Deux comptes pour un administrateur |
| 12 | Changer les mots de passe par défaut | Contrôle à chaque mise en service |
| 13 | Privilégier une authentification forte | MFA sur le VPN et l'administration |
| 19 | Segmenter le réseau | VLAN et filtrage entre les zones |
| 23 | Cloisonner les services visibles depuis Internet | DMZ |
| 27 | Interdire Internet depuis les postes d'administration | Poste dédié, filtrage en sortie |
| 28 | Utiliser un réseau dédié à l'administration | VLAN d'administration, interface dédiée |
| 34 | Définir une politique de mise à jour | Calendrier, test, délai maximal pour une faille critique |

Les mesures 36 et suivantes portent sur la **supervision**, les **sauvegardes**, la gestion des incidents et l'analyse de risques.

### 3.1 Administrer sans devenir la porte d'entrée

Le compte d'un administrateur est la cible idéale : avec lui, plus besoin de faille. Le guide d'administration sécurisée repose sur une idée simple : **séparer ce qui administre de ce qui navigue**.

1. **Un poste dédié** à l'administration, sans messagerie ni navigation.
2. **Des comptes dédiés** : `c.morel` pour les mails, `adm-c.morel` pour administrer.
3. **Un réseau dédié**, seul autorisé à joindre SSH, RDP et les interfaces d'administration.
4. **Le moindre privilège** : des droits donnés à des groupes, limités au besoin.
5. **Des journaux** envoyés vers un serveur séparé, que l'administrateur surveillé ne peut pas effacer.

!!! question "Et dans une petite équipe, sans deuxième PC ?"
    Le guide prévoit des solutions graduées : un poste dédié est l'idéal, un poste à plusieurs niveaux isolés ou un accès distant à un environnement d'administration sont des solutions dégradées. Même imparfaite, la séparation des **comptes** ne coûte rien et se fait le jour même.

### 3.2 Mots de passe : ce qui a changé

- Pour les **utilisateurs**, ne plus imposer de changement périodique : cela produit `Printemps1`, puis `Printemps2`. On change en cas de **compromission** suspectée.
- Pour les **comptes à privilèges**, l'ANSSI recommande toujours un délai d'expiration.
- Le **multifacteur** passe avant la complexité.
- Fournir un **coffre-fort** de mots de passe aux équipes.

---

## 4. Passer du guide à l'action : la méthode en cinq étapes

1. **Choisir** le guide et le niveau visé. Exemple : guide GNU/Linux, niveau minimal, pour `srv-web`.
2. **Comparer** l'existant à chaque recommandation : appliquée, partielle, absente, sans objet.
3. **Évaluer le risque** de chaque écart : vraisemblance × impact.
4. **Planifier** : qui, quand, avec quelle preuve, et comment revenir en arrière.
5. **Prouver et revoir** : garder la configuration, la date, le résultat du contrôle, et recommencer.

| Écart | Recommandation | Risque | Action | Responsable | Échéance | Preuve |
|---|---|---|---|---|---|---|
| SSH ouvert à `root` | OpenSSH R21 | Élevé | `PermitRootLogin no` | C. Morel | Aujourd'hui | Sortie de `sshd -T` |

!!! warning "Une recommandation non suivie doit être écrite"
    Si un vieil équipement ne gère pas les protocoles récents, on note la raison, le risque accepté, **qui** l'accepte (la direction, pas le technicien), la mesure compensatoire et la date de réexamen.

### 4.1 Exemple de mise en œuvre : protéger les journaux

**Situation.** Sur `srv-web`, les journaux restent sur le serveur. Un attaquant qui devient `root` efface ses traces.

**Recommandations.** Guide de journalisation : exporter les journaux vers un autre équipement, en temps réel si possible, par un protocole fiable et sécurisé, et appliquer une politique de rotation.

**Mise en œuvre.** `rsyslog` envoie chaque ligne vers un collecteur, en TCP chiffré par TLS. Le collecteur est placé dans une zone dédiée. Les administrateurs du site web ont au plus un accès en lecture.

**Preuve.** Un message de test envoyé avec `logger "test conformité"` apparaît sur le collecteur, avec la bonne heure.

Pour aller plus loin : [centraliser les journaux Linux avec rsyslog](../../debug/centraliser-exporter-journaux-linux-rsyslog-serveur-distant.md).

---

## 5. Questions de révision

1. À qui l'ANSSI est-elle rattachée, et quelles sont ses cinq missions ?
2. Une PME de 45 salariés subit un rançongiciel un dimanche. Vers qui se tourne-t-elle d'abord ?
3. Pourquoi Claire Morel doit-elle avoir deux comptes ?
4. Un responsable veut forcer le changement de mot de passe de tous les salariés chaque mois. Que répondre ?
5. Une imprimante ancienne n'accepte que des protocoles non chiffrés. Que faire ?

??? success "Corrigé"
    1. Au **SGDSN**, donc au Premier ministre. Défendre, connaître, partager, accompagner, réguler.
    2. Vers **17Cyber** ou le centre de réponse aux incidents de sa région, et son éventuel prestataire ou assureur. L'ANSSI intervient directement surtout pour les entités critiques.
    3. Pour que l'ouverture d'un mail piégé avec le compte quotidien ne donne pas les droits d'administration (mesure 8).
    4. Que cela pousse à des mots de passe prévisibles. Mieux vaut une longueur suffisante, le multifacteur, un coffre-fort, et un changement en cas de compromission. Les comptes à privilèges gardent une expiration.
    5. L'**isoler** dans un réseau filtré, limiter qui peut la joindre, documenter le risque accepté et prévoir son remplacement.

## Ressources

- [Guide d'hygiène informatique (ANSSI)](https://messervices.cyber.gouv.fr/guides/guide-dhygiene-informatique) — les 42 mesures et le tableau de suivi à remplir.
- [Administration sécurisée des SI (ANSSI)](https://messervices.cyber.gouv.fr/guides/recommandations-relatives-ladministration-securisee-des-si) — postes, comptes et réseau d'administration.
- [Configuration d'un système GNU/Linux (ANSSI)](https://messervices.cyber.gouv.fr/guides/recommandations-de-securite-relatives-un-systeme-gnulinux) — le durcissement par niveaux.
- [Usage sécurisé d'(Open)SSH (ANSSI)](https://messervices.cyber.gouv.fr/guides/usage-securise-dopenssh) — les règles utilisées en partie 3.
- [Authentification multifacteur et mots de passe (ANSSI)](https://messervices.cyber.gouv.fr/guides/recommandations-relatives-lauthentification-multifacteur-et-aux-mots-de-passe) — politique de mots de passe.
- [Journalisation (ANSSI)](https://messervices.cyber.gouv.fr/guides/recommandations-de-securite-pour-larchitecture-dun-systeme-de-journalisation) — architecture de collecte.
- [CERT-FR](https://www.cert.ssi.gouv.fr/) — avis et alertes sur les vulnérabilités.

Partie précédente : [Comprendre le cadre réglementaire](01-comprendre-le-cadre-reglementaire.md) · Partie suivante : [Études de cas : corriger une infrastructure avec l'ANSSI](03-corriger-une-infrastructure-anssi.md)

*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[RGPD]: Règlement général sur la protection des données
*[RGAA]: Référentiel général d'amélioration de l'accessibilité
*[NIS 2]: Directive européenne 2022/2555 sur la cybersécurité des réseaux et des systèmes d’information
*[SGDSN]: Secrétariat général de la défense et de la sécurité nationale
*[CERT-FR]: Centre gouvernemental de veille, d'alerte et de réponse aux attaques informatiques
*[MFA]: Multi-Factor Authentication, authentification multifacteur
*[VLAN]: Virtual Local Area Network, réseau local virtuel
*[DMZ]: Demilitarized Zone, zone réseau intermédiaire exposée à Internet
*[SSH]: Secure Shell
*[VPN]: Virtual Private Network, réseau privé virtuel
*[PME]: Petite ou moyenne entreprise
*[PSSI]: Politique de sécurité des systèmes d'information
