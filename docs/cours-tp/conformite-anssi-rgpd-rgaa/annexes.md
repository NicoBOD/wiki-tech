---
title: "Annexes : aide-mémoire, glossaire et jeux"
date: 2026-12-16
author: Nicolas BODAINE
tags:
  - cours
  - conformite
  - anssi
  - rgpd
  - rgaa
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

# Annexes : aide-mémoire, glossaire et jeux

!!! abstract "Résumé"
    Les chiffres à retenir, des listes de contrôle prêtes à l'emploi, le glossaire du parcours et des jeux pour s'entraîner.

---

## 1. Aide-mémoire

### 1.1 Les chiffres à retenir

| Sujet | Valeur |
|---|---|
| Guide d'hygiène de l'ANSSI | 42 mesures |
| Notification d'une violation à la CNIL | 72 heures, week-ends compris |
| Réponse à une demande de droits | 1 mois en principe |
| Conservation des journaux | 6 mois à 1 an en général |
| Sanctions RGPD | 10 millions d'euros ou 2 % ; 20 millions ou 4 % |
| RGAA 4.1.2 | 106 critères, 13 thématiques |
| Partiellement conforme | À partir de 50 % |
| Contraste minimal | 4,5 pour un texte normal, 3 pour un grand texte |
| Déclaration d'accessibilité | Valable 3 ans au plus |

### 1.2 Mettre en service un serveur

- [ ] Rôle, responsable et données hébergées notés dans l'inventaire
- [ ] Zone réseau choisie, flux ouverts justifiés
- [ ] Mises à jour appliquées, services inutiles désactivés
- [ ] Comptes nominatifs, pas d'accès direct à `root`
- [ ] Journaux envoyés vers un autre serveur, durée fixée
- [ ] Sauvegarde externe faite, restauration **testée**
- [ ] Registre des traitements mis à jour si des données personnelles sont présentes
- [ ] Pages de connexion, d'erreur et de maintenance utilisables au clavier

### 1.3 Réagir à une violation de données

1. Noter la **date et l'heure** de la constatation.
2. Prévenir la direction et le DPO.
3. Arrêter la fuite **sans détruire** les preuves.
4. Lister les données et le nombre de personnes.
5. Évaluer le risque **pour les personnes**.
6. Notifier la CNIL avant 72 heures s'il existe un risque.
7. Informer les personnes si le risque est élevé.
8. Remplir le registre des violations, puis corriger la cause.

### 1.4 Tester une page en cinq minutes

1. La parcourir avec ++tab++ : tout est atteignable, et le focus se voit.
2. Zoomer à 200 % : rien ne se coupe.
3. Cliquer sur les étiquettes du formulaire : le curseur va dans le champ.
4. Lire le titre de l'onglet et les niveaux de titres.
5. Lancer un outil automatique, sans s'y limiter.

---

## 2. Glossaire

| Terme | Définition |
|---|---|
| **Anonymisation** | Transformation qui empêche définitivement de retrouver une personne |
| **AIPD** | Étude des risques d'un traitement pour les personnes, avant son lancement |
| **Cloisonnement** | Séparation d'un réseau en zones, avec filtrage entre elles |
| **Déclaration d'accessibilité** | Document public qui indique l'état de conformité d'un service |
| **DMZ** | Zone réseau intermédiaire pour les services visibles depuis Internet |
| **DPO** | Personne chargée de conseiller et de contrôler la protection des données |
| **Durcissement** | Réduction de ce qu'un attaquant peut utiliser sur un système |
| **État de l'art** | Meilleures pratiques reconnues à un moment donné |
| **Imputabilité** | Possibilité d'attribuer une action à une personne précise |
| **Lecteur d'écran** | Logiciel qui lit l'écran par la voix ou en braille |
| **Moindre privilège** | Ne donner que les droits nécessaires |
| **Pseudonymisation** | Remplacement de l'identité par un code ; le RGPD s'applique encore |
| **Responsable de traitement** | Celui qui décide des buts et des moyens d'un traitement |
| **Sous-traitant** | Celui qui traite des données pour le compte d'un autre |
| **Transposition** | Passage d'une directive européenne dans la loi d'un pays |

---

## 3. Jeux et ateliers pour s'entraîner

| Ressource | Sujet | Comment l'utiliser |
|---|---|---|
| [Datak](https://www.datak.ch/) | Données personnelles | Jeu en ligne : faire les bons choix face à des situations du quotidien |
| [J'accepte](https://donneespersonnelles.rdvconso.org/) | Données personnelles | Jeu en ligne sur ce que l'on accepte sans y penser |
| [RGPD, un jeu de données](https://openseriousgames.org/rgpdgame/) | RGPD | Jeu à plusieurs, à télécharger et à imprimer |
| [L'Atelier RGPD](https://atelier-rgpd.cnil.fr/) | RGPD | Formation en ligne de la CNIL, par modules, sur un compte gratuit |
| [Modèle de rapport d'audit (ODT)](https://accessibilite.numerique.gouv.fr/doc/rgaa4-2019-modele-rapport-audit.odt) | RGAA | Rédiger un rapport complet après l'audit Ara |
| [Exemple de déclaration (ODT)](https://accessibilite.numerique.gouv.fr/doc/rgaa4-2019-exemple-declaration.odt) | RGAA | Écrire la déclaration d'un site que l'on gère |

---

## 4. Pour aller plus loin sur ce wiki

- [Gestion des incidents et des crises de cybersécurité](../gestion-incidents-crises/index.md) — détecter, contenir et analyser une intrusion dans un lab.
- [Auditer la sécurité d'un Linux avec Lynis](../../cybersecurite/lynis-audit-securite-linux.md) — mesurer le durcissement d'un serveur.
- [Les tests en informatique](../tests/index.md) — intégrer les contrôles dans un pipeline.

Retour à l'[accueil du parcours](index.md).

*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[CNIL]: Commission nationale de l'informatique et des libertés
*[RGPD]: Règlement général sur la protection des données
*[RGAA]: Référentiel général d'amélioration de l'accessibilité
*[DPO]: Data Protection Officer, délégué à la protection des données
*[AIPD]: Analyse d'impact relative à la protection des données
*[DMZ]: Demilitarized Zone, zone réseau intermédiaire exposée à Internet
