---
title: "Retour d'expérience et rapport post-incident"
date: 2026-11-30
author: Nicolas BODAINE
tags:
  - cybersecurite
  - gestion-des-incidents
  - travaux-pratiques
difficulty: intermédiaire
os: Debian 13
status: publié
---

# 12. Retour d'expérience et rapport post-incident

!!! abstract "Résumé"
    Un rapport d'incident transmet les constats et les décisions aux personnes qui devront mettre en œuvre les suites. Cette partie explique comment conduire un retour d'expérience **sans chercher de coupable**, puis rédige le rapport post-incident du scénario des jours 1 et 2, à partir de la fiche d'incident (partie 4), de la chronologie et des preuves déjà collectées (partie 7).

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 1 h 30 |
| Place dans le parcours | Partie 12 sur 13 du parcours [Gestion des incidents et des crises](index.md) — jour 3 |
| Dernière mise à jour | 2026-12-01 |

## 1. Le retour d'expérience, sans blâme

Un retour d'expérience (*post-mortem*, ou RETEX) réunit les personnes impliquées dans un incident pour comprendre ce qui s'est passé et comment s'améliorer — **pas** pour désigner un responsable. Cette règle a une raison concrète : une équipe qui craint d'être blâmée cache des détails, par peur des conséquences, et la prochaine analyse en pâtit.

!!! question "Et si quelqu'un a vraiment fait une erreur ?"
    Même alors, l'angle utile n'est pas « qui a cliqué sur le lien » mais « pourquoi notre système permettait-il qu'un clic entraîne une telle conséquence ? ». Une personne reproduira une erreur si rien dans le système ne change ; corriger le système (formation, contrôle technique, procédure) profite à toute l'organisation, pas seulement à l'incident déjà clos.

Quelques questions structurent un bon retour d'expérience :

- **Qu'est-ce qui a bien fonctionné ?** (à répéter la prochaine fois)
- **Qu'est-ce qui a manqué ou raté ?** (sans blâme, en se concentrant sur le système et les procédures)
- **Qu'aurait-il fallu savoir plus tôt ?**
- **Quelles actions concrètes en tirer ?** (avec un responsable et une échéance pour chacune)

## 2. Rédiger un rapport post-incident

Le rapport post-incident est le document qui survit à l'incident : il sert à informer la direction, à documenter une obligation réglementaire, et à transmettre l'expérience aux personnes qui n'étaient pas là. Sa structure type :

| Section | Contenu |
|---|---|
| Résumé | 3 à 5 lignes, pour un lecteur pressé |
| Chronologie | les faits dans l'ordre, avec leurs preuves |
| Cause profonde | ce qui a permis l'incident, pas seulement ce qui s'est passé |
| Impact | systèmes, données, personnes concernées |
| Actions prises | confinement, éradication, restauration |
| Recommandations | ce qui doit changer, avec responsable et échéance |

!!! question "Comment rendre une action facile à suivre ?"
    Indiquer un résultat observable, un responsable et une échéance. Exemple pour ce scénario. L'administrateur vérifie les comptes SSH du serveur dans la semaine et dépose le relevé des comptes examinés dans le dossier d'incident.

### 2.1 Exercice : rédiger le rapport du scénario

À partir de la fiche d'incident (partie 4), de la chronologie établie avec `auditd` (partie 4) et des preuves collectées (partie 7), rédiger le rapport post-incident complet de **INC-2026-11-30-001**.

??? success "Proposition de rapport"
    **Résumé** : le mot de passe du compte `support`, volontairement faible, a été deviné par force brute SSH depuis 192.168.8.200. Sur `incidents-cible`, les journaux montrent la rafale d'échecs, la connexion réussie, puis les actions du compte : ouverture du fichier clients en lecture et pose d'une tâche cron de persistance. L'incident a été confiné, documenté puis éradiqué ; le compte a ensuite été réactivé avec un mot de passe conforme et une surveillance mise en place.

    **Chronologie** : voir la [chronologie de la partie 4](04-analyser-qualifier-incident.md#35-construire-la-chronologie). Ajouter les actions des parties 6 à 8 et leur source. Le fichier d'horodatage de la collecte indique `2026-11-30T22:44:32Z`, soit 23 h 44 min 32 s dans le fuseau UTC+1 de l'exemple.

    **Cause profonde** : un compte disposant d'un mot de passe ne respectant pas la politique de complexité du reste du parc, et une absence de détection automatique des échecs d'authentification répétés au moment des faits.

    **Impact** : un compte compromis, une tâche de persistance active pendant la durée de l'incident, lecture confirmée (preuve `auditd`) d'un fichier de 5 fiches clients fictives sur `incidents-cible`. Aucune exfiltration (transfert des données hors de la VM) n'est établie par les preuves collectées ; seule la lecture du fichier est prouvée.

    **Actions prises** : compte verrouillé puis réactivé avec un mot de passe conforme ; adresse de l'attaquant bloquée au pare-feu ; preuves collectées et vérifiées (chaîne de conservation) ; tâche de persistance supprimée ; recherche de traces de persistance complémentaires dans les emplacements vérifiés en partie 7.

    **Recommandations** :

    | Action | Responsable | Échéance |
    |---|---|---|
    | Revue de tous les comptes du système pour vérifier la conformité des mots de passe | administrateur système | sous 1 semaine |
    | Déploiement de `fail2ban` (ou équivalent) sur tous les serveurs exposés à SSH | administrateur système | sous 2 semaines (fait sur `incidents-cible`, partie 8) |
    | Formation courte sur le choix des mots de passe pour les comptes à usage partagé | RSSI | avant la fin du trimestre |

## 3. Mettre à jour les procédures

Le retour d'expérience referme la boucle ouverte en partie 1 : dans le profil CSF 2.0 du NIST, cette boucle porte un nom — la catégorie **Improvement**, au sein de la fonction **Identify**. Ce n'est pas une case à cocher une fois l'incident clos, mais une alimentation continue : chaque recommandation du rapport devrait mettre à jour un document qui sert réellement (un playbook, une checklist de durcissement, le programme de formation), sans quoi le retour d'expérience reste un exercice de style.

## 4. Questions de révision

1. Pourquoi un retour d'expérience « sans blâme » produit-il de meilleures informations qu'un retour d'expérience qui cherche un responsable ?
2. Quelle est la différence entre la section « Impact » et la section « Cause profonde » d'un rapport post-incident ?
3. Une recommandation sans responsable ni échéance a-t-elle de bonnes chances d'être appliquée ?
4. À quelle fonction et quelle catégorie du CSF 2.0 (partie 1) correspond la boucle du retour d'expérience ?

??? success "Corrigé"
    1. Parce qu'une personne qui craint d'être blâmée pour une erreur a tendance à en dire le moins possible, ce qui prive l'analyse de détails utiles. Se concentrer sur le système plutôt que sur les personnes encourage à tout dire, puisque rien ne sera retenu contre qui que ce soit.
    2. « Impact » décrit les conséquences constatées (quels systèmes, quelles données, quelles personnes). « Cause profonde » décrit pourquoi l'incident a pu se produire (ici, un mot de passe trop faible et l'absence de détection) — corriger l'impact ne suffit pas si la cause profonde reste intacte, l'incident peut se reproduire.
    3. Non : sans responsable désigné, personne ne se sent comptable de l'exécuter ; sans échéance, elle n'a aucune priorité face aux urgences du quotidien et risque de ne jamais être traitée.
    4. La fonction **Identify**, catégorie **Improvement (ID.IM)**.

## Ressources

- [NIST SP 800-61 révision 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final) — catégorie Improvement (ID.IM).
- [ANSSI, Crise d'origine cyber](https://messervices.cyber.gouv.fr/documents-guides/anssi-guide-gestion_crise_cyber.pdf) — fiche 18, tirer les leçons de la crise.

Partie précédente : [11. Exercice de crise sur table](11-exercice-de-crise-sur-table.md) · Partie suivante : [13. Défi final](13-defi-final.md)

*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[CSF]: Cybersecurity Framework (cadre de cybersécurité du NIST)
