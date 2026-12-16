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
    Les chiffres à retenir, des listes de contrôle prêtes à l'emploi, un glossaire rangé par thème, un quiz corrigé et des jeux pour s'entraîner.

---

## 1. Aide-mémoire

### 1.1 Les chiffres à retenir

| Sujet | Valeur |
|---|---|
| Guide d'hygiène de l'ANSSI | 42 mesures |
| Notification d'une violation à la CNIL | 72 heures, week-ends compris |
| Réponse à une demande de droits | 1 mois en principe |
| Conservation des journaux | 6 mois à 1 an en général |
| Sanctions RGPD | 10 millions d'euros ou 2 % ; 20 millions ou 4 % |
| RGAA 4.1.2 | 106 critères, 13 thématiques |
| Partiellement conforme | À partir de 50 % |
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

1. La parcourir avec ++tab++ : tout est atteignable, et le focus se voit.
2. Zoomer à 200 % : rien ne se coupe.
3. Cliquer sur les étiquettes du formulaire : le curseur va dans le champ.
4. Lire le titre de l'onglet et les niveaux de titres.
5. Lancer un outil automatique, sans s'y limiter.

---

## 2. Glossaire

### 2.1 Droit et obligations

| Terme | Définition |
|---|---|
| **Base légale** | Raison prévue par le RGPD qui autorise un traitement ; il y en a six |
| **Délégataire** | Entreprise qui gère un service public à la place de la collectivité |
| **Directive** | Texte européen que chaque pays doit transformer en loi nationale |
| **Transposition** | Passage d'une directive européenne dans la loi d'un pays |
| **Règlement** | Texte européen qui s'applique directement dans tous les pays de l'Union |
| **Norme** | Document de référence d'un organisme de normalisation, volontaire sauf si un texte ou un contrat l'impose |
| **État de l'art** | Ce que les spécialistes considèrent comme de bonnes pratiques aujourd'hui ; sert de repère en cas de contrôle |
| **Mise en demeure** | Ordre officiel de se mettre en règle dans un délai, avant une sanction possible |
| **Astreinte** | Somme à payer pour chaque jour de retard |
| **Opérateur d'importance vitale** | Organisme dont l'arrêt mettrait le pays en danger |

### 2.2 Sécurité

| Terme | Définition |
|---|---|
| **Authentification multifacteur (MFA)** | Connexion qui demande au moins deux preuves de nature différente |
| **CERT-FR** | Équipe de l'ANSSI qui publie les alertes et aide à répondre aux attaques |
| **Cloisonnement** | Séparation d'un réseau en zones, avec filtrage entre elles |
| **Compte à privilèges** | Compte qui peut modifier un système ou les droits des autres |
| **Compte de service** | Compte utilisé par un logiciel, pas par une personne |
| **DMZ** | Zone réseau intermédiaire pour les services visibles depuis Internet |
| **Durcissement** | Réduction de ce qu'un attaquant peut utiliser sur un système |
| **Force brute** | Attaque qui essaie des mots de passe jusqu'à trouver le bon |
| **Habilitation** | Droit d'accès donné à une personne selon son travail |
| **Hachage** | Transformation à sens unique d'un mot de passe ; `bcrypt` est une méthode volontairement lente, donc plus résistante |
| **Imputabilité** | Possibilité d'attribuer une action à une personne précise |
| **Mesure compensatoire** | Protection mise en place quand on ne peut pas appliquer la mesure prévue |
| **Moindre privilège** | Ne donner que les droits nécessaires |
| **PSSI** | Document qui fixe les règles de sécurité d'une organisation |
| **Qualification** | Recommandation par l'État d'un produit ou d'un prestataire de sécurité |
| **Rançongiciel** | Logiciel qui chiffre les données et réclame une rançon |

### 2.3 Données personnelles

| Terme | Définition |
|---|---|
| **AIPD** | Étude des risques d'un traitement pour les personnes, avant son lancement |
| **Anonymisation** | Transformation qui empêche définitivement de retrouver une personne |
| **Clauses contractuelles types** | Contrat modèle de la Commission européenne pour encadrer un envoi de données hors d'Europe |
| **CNIL** | Autorité française qui conseille, contrôle et sanctionne sur les données personnelles |
| **Donnée personnelle** | Information qui se rapporte à une personne que l'on peut identifier, directement ou non |
| **Donnée sensible** | Donnée très intime (santé, religion, opinions, biométrie…), interdite de traitement sauf exception |
| **DPO** | Personne chargée de conseiller et de contrôler la protection des données |
| **Finalité** | But précis pour lequel on utilise des données |
| **Intérêt légitime** | Base légale d'un besoin réel de l'organisme, qui ne lèse pas les personnes |
| **Minimisation** | Ne collecter que les données vraiment nécessaires |
| **Pseudonymisation** | Remplacement de l'identité par un code ; le RGPD s'applique encore pour qui détient la table |
| **Purge** | Suppression des données arrivées au bout de leur durée |
| **Registre des traitements** | Liste de tout ce que l'organisme fait avec des données personnelles |
| **Responsable de traitement** | Celui qui décide des buts et des moyens d'un traitement |
| **Sous-traitant** | Celui qui traite des données pour le compte d'un autre |
| **Traitement** | Toute action sur des données personnelles, même les consulter ou les sauvegarder |
| **Transfert hors UE** | Envoi de données, ou simple accès à distance, depuis un pays extérieur à l'Union |
| **Violation de données** | Fuite, modification ou perte de données personnelles, volontaire ou non |

### 2.4 Accessibilité

| Terme | Définition |
|---|---|
| **Accessibilité numérique** | Fait qu'un service en ligne soit utilisable par tous, y compris les personnes handicapées |
| **Alternative textuelle (`alt`)** | Texte qui remplace une image pour qui ne la voit pas |
| **Arcom** | Autorité qui contrôle l'accessibilité des services publics en ligne |
| **CAPTCHA** | Test destiné à distinguer un humain d'un robot |
| **Contraste** | Écart de luminosité entre un texte et son fond ; 4,5 au minimum pour un texte normal |
| **Critère (RGAA)** | Point de contrôle : conforme, non conforme ou non applicable |
| **Déclaration d'accessibilité** | Document public qui indique l'état de conformité d'un service |
| **Échantillon** | Pages choisies pour représenter un site pendant un audit |
| **Focus** | Élément actif au clavier, signalé par un contour |
| **Lecteur d'écran** | Logiciel qui lit l'écran par la voix ou en braille |
| **Lien d'évitement** | Premier lien d'une page, qui saute le menu pour aller au contenu |
| **Progiciel** | Logiciel acheté tout prêt, comme un outil de paie ou de tickets |
| **Taux de conformité** | Critères conformes divisés par critères applicables |
| **WCAG** | Règles internationales d'accessibilité du web, sur lesquelles s'appuie le RGAA |

---

## 3. Jeux et ateliers pour s'entraîner

| Ressource | Sujet | Comment l'utiliser |
|---|---|---|
| [Datak](https://www.datak.ch/) | Données personnelles | Jeu en ligne : faire les bons choix face à des situations du quotidien |
| [J'accepte](https://donneespersonnelles.rdvconso.org/) | Données personnelles | Jeu en ligne sur ce que l'on accepte sans y penser |
| [RGPD, un jeu de données](https://openseriousgames.org/rgpdgame/) | RGPD | Jeu à plusieurs, à télécharger et à imprimer |
| [L'Atelier RGPD](https://atelier-rgpd.cnil.fr/) | RGPD | Formation en ligne de la CNIL, par modules, sur un compte gratuit |
| [Modèle de rapport d'audit (ODT)](https://accessibilite.numerique.gouv.fr/doc/rgaa4-2019-modele-rapport-audit.odt) | RGAA | Rédiger un rapport complet après l'audit Ara |
| [Exemple de déclaration (ODT)](https://accessibilite.numerique.gouv.fr/doc/rgaa4-2019-exemple-declaration.odt) | RGAA | Écrire la déclaration d'un site que l'on gère |

---

## 4. Quiz final

Une seule bonne réponse par question. Noter ses lettres, puis ouvrir le corrigé.

**1. Quel texte européen s'applique directement, sans loi nationale ?**

- **A.** Une directive
- **B.** Un règlement
- **C.** Un guide

**2. Un guide de l'ANSSI n'est pas suivi. Que faut-il faire ?**

- **A.** Rien, il n'est pas obligatoire
- **B.** Écrire la raison, le risque et qui l'accepte
- **C.** Payer une amende

**3. Claire lit ses e-mails avec un compte d'administration du domaine. Quel est le problème ?**

- **A.** Le compte manque de place
- **B.** Un e-mail piégé donnerait les droits sur tout le domaine
- **C.** Aucun, si elle fait attention

**4. Un technicien quitte l'entreprise vendredi. Quand désactiver son compte ?**

- **A.** Le jour du départ
- **B.** À la fin du mois
- **C.** Quand quelqu'un le remplace

**5. Pourquoi le serveur de sauvegarde va-t-il chercher les données lui-même ?**

- **A.** Pour aller plus vite
- **B.** Pour économiser du disque
- **C.** Pour qu'un serveur piraté ne puisse pas effacer les copies

**6. Laquelle de ces informations n'est pas une donnée personnelle ?**

- **A.** L'adresse IP d'un visiteur
- **B.** Le nombre total de ventes du mois
- **C.** Un numéro de client

**7. Remplacer les noms par des codes, avec une table de correspondance, c'est…**

- **A.** anonymiser
- **B.** pseudonymiser
- **C.** chiffrer

**8. Combien de temps garder les journaux d'accès, en général ?**

- **A.** Un mois
- **B.** Six mois à un an
- **C.** Dix ans

**9. Une fuite est confirmée un vendredi à 17 h. Quand finit le délai de notification ?**

- **A.** Lundi à 17 h
- **B.** Mercredi à 17 h
- **C.** Il commence lundi

**10. L'hébergeur d'e-mails de Pédalune est piraté. Qui notifie la CNIL ?**

- **A.** L'hébergeur
- **B.** Pédalune
- **C.** Les clients

**11. Un site a 60 critères applicables, dont 30 conformes. Quelle mention ?**

- **A.** Totalement conforme
- **B.** Partiellement conforme
- **C.** Non conforme

**12. Quel est le premier test à faire sur une page ?**

- **A.** La parcourir au clavier
- **B.** Vérifier les couleurs du logo
- **C.** Compter les images

??? success "Corrigé du quiz"
    | N° | Réponse | Pourquoi |
    |:---:|:---:|---|
    | 1 | **B** | Le RGPD est un règlement. NIS 2 est une directive. |
    | 2 | **B** | S'écarter est possible, à condition de l'expliquer et de le documenter. |
    | 3 | **B** | On sépare le compte quotidien et le compte d'administration. |
    | 4 | **A** | Mesure 6 du guide d'hygiène. |
    | 5 | **C** | Les serveurs sauvegardés n'ont aucun droit d'écriture sur les sauvegardes. |
    | 6 | **B** | Un total ne désigne personne. |
    | 7 | **B** | Le retour à la personne reste possible : le RGPD s'applique encore. |
    | 8 | **B** | Plus longtemps, il faut une raison écrite. |
    | 9 | **A** | 72 heures, week-end compris. |
    | 10 | **B** | Le responsable de traitement notifie. Le sous-traitant l'alerte. |
    | 11 | **B** | 30 ÷ 60 = 50 %, et la mention « partiellement » commence à 50 %. |
    | 12 | **A** | Il est rapide et révèle les défauts bloquants. |

    **10 bonnes réponses ou plus** : les bases sont solides. **Moins de 7** : relire les encadrés « À retenir » de chaque partie, puis recommencer.

---

## 5. Pour aller plus loin sur ce wiki

- [Gestion des incidents et des crises de cybersécurité](../gestion-incidents-crises/index.md) — détecter, contenir et analyser une intrusion dans un lab.
- [Auditer la sécurité d'un Linux avec Lynis](../../cybersecurite/lynis-audit-securite-linux.md) — mesurer le durcissement d'un serveur.
- [Les tests en informatique](../tests/index.md) — intégrer les contrôles dans un pipeline.

Retour à l'[accueil du parcours](index.md).

*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[CNIL]: Commission nationale de l'informatique et des libertés
*[RGPD]: Règlement général sur la protection des données
*[RGAA]: Référentiel général d'amélioration de l'accessibilité
*[NIS 2]: Directive européenne 2022/2555 sur la cybersécurité des réseaux et des systèmes d’information
*[CERT-FR]: Centre gouvernemental de veille, d'alerte et de réponse aux attaques informatiques
*[DPO]: Data Protection Officer, délégué à la protection des données
*[AIPD]: Analyse d'impact relative à la protection des données
*[MFA]: Multi-Factor Authentication, authentification multifacteur
*[WCAG]: Web Content Accessibility Guidelines, règles internationales pour un web accessible
*[Arcom]: Autorité de régulation de la communication audiovisuelle et numérique
*[DMZ]: Demilitarized Zone, zone réseau intermédiaire exposée à Internet
*[PSSI]: Politique de sécurité des systèmes d'information
*[CAPTCHA]: Test destiné à distinguer un humain d’un robot
