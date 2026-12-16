---
title: "Exercices : mettre en œuvre le RGPD"
date: 2026-12-16
author: Nicolas BODAINE
tags:
  - travaux-pratiques
  - conformite
  - securite
  - rgpd
  - cnil
  - journalisation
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

# Exercices : mettre en œuvre le RGPD

!!! abstract "Résumé"
    Cinq exercices sur des situations concrètes chez **Pédalune** : repérer des données personnelles dans des **journaux**, remplir une fiche de **registre**, fixer des **durées de conservation** et les automatiser, relire un contrat de **sous-traitance**, puis gérer une **violation de données** heure par heure.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 1 h 10 de pratique |
| Version décrite | RGPD (règlement 2016/679), logrotate 3.x, nginx |
| Place dans le parcours | Partie 5 sur 8 du parcours [Conformité : ANSSI, RGPD et RGAA](index.md) |
| Dernière mise à jour | 2026-12-16 |

---

## 1. Préparer l'exercice

| Fichier | Contenu | Exercice |
|---|---|:---:|
| [`journal-web.log`](fichiers/journal-web.log) | Extrait du journal de `srv-web` (données inventées) | 1 |
| [`registre-traitement.csv`](fichiers/registre-traitement.csv) | Fiche de registre vide, à ouvrir dans un tableur (séparateur : point-virgule) | 2 |
| [`logrotate-nginx-pedalune.txt`](fichiers/logrotate-nginx-pedalune.txt) | Corrigé de la rotation des journaux | 3 |

---

## 2. Exercice 1 : lire un journal avec les yeux de la CNIL (10 min)

📄 Trois lignes du journal de `srv-web` (navigateur retiré pour la lisibilité) :

```text
203.0.113.24 - lea.fontaine@example.org [15/Sep/2026:08:14:40 +0200] "POST /compte/connexion HTTP/1.1" 302 512
203.0.113.24 - lea.fontaine@example.org [15/Sep/2026:08:15:02 +0200] "GET /compte/commande?id=58213&nom=Fontaine&tel=0600000001 HTTP/1.1" 200 7420
203.0.113.80 - - [15/Sep/2026:08:16:10 +0200] "POST /sav?motif=accident&certificat=medical_fontaine.pdf HTTP/1.1" 200 310
```

**Travail demandé**

1. Relever toutes les données personnelles.
2. L'une d'elles est particulièrement délicate : laquelle, et pourquoi ?
3. Quel principe du RGPD n'est pas respecté ?
4. Proposer deux corrections techniques.
5. Ouvrir le [fichier complet](fichiers/journal-web.log) : quelle ligne ne concerne sans doute **aucune** personne ?

??? success "Corrigé"
    1. Adresses IP, adresse e-mail, nom, téléphone, numéro de commande, et le **comportement** (heures, pages vues).
    2. `motif=accident&certificat=medical_fontaine.pdf` : le nom du fichier révèle une information de **santé**, une donnée sensible.
    3. La **minimisation** (et la confidentialité) : ces valeurs n'ont rien à faire dans un journal technique. Les adresses de page passent aussi par l'historique du navigateur et d'éventuels serveurs intermédiaires.
    4. Deux corrections, détaillées ci-dessous.
    5. Celle du robot `ExempleBot`, qui lit `robots.txt` : c'est un programme, pas un visiteur.

    **Côté application** : ne plus mettre de données personnelles dans l'**adresse** ; utiliser le corps d'une requête POST ou un identifiant sans signification, et renommer les fichiers déposés.

    **Côté serveur** : enregistrer le chemin **sans ses paramètres**. Dans nginx :

    ```nginx
    map $request_uri $chemin {
        "~^(?<debut>[^?]*)" $debut;
    }
    log_format sans_parametres '$remote_addr [$time_local] '
                               '"$request_method $chemin $server_protocol" $status $body_bytes_sent';
    access_log /var/log/nginx/access.log sans_parametres;
    ```

    - `map` garde ce qui précède le `?`. La variable `$uri` semble plus simple, mais elle change lors des redirections internes : on lirait `/index.php` au lieu de la vraie page.
    - `$remote_user` est retiré, car il contenait l'adresse e-mail. Pour relier une ligne à un compte, préférer un identifiant interne écrit par l'application.
    - `error.log` n'est **pas** concerné par ce format : il garde l'adresse complète des requêtes en erreur. D'où l'importance de corriger d'abord l'application.

    `map` et `log_format` se placent dans le bloc `http`.

    !!! danger "Remplacer l'ancienne ligne, ne pas en ajouter une"
        La ligne `access_log` doit **remplacer** celle de `/etc/nginx/nginx.conf`, et celles des blocs `server` s'il y en a. Sinon, nginx écrit dans les **deux** formats et l'adresse complète reste dans le journal, sans aucun message d'erreur.

        Tester avec `sudo nginx -t`, recharger, ouvrir une page du site en ajoutant `?test=1`, puis lire la fin du journal : `test=1` ne doit pas y figurer.

    Les journaux **déjà écrits** doivent aussi être traités.

---

## 3. Exercice 2 : remplir une fiche de registre (15 min)

**Situation.** Pédalune journalise les connexions à ses serveurs et à l'espace client pour détecter les attaques. Les journaux partent vers un collecteur interne. Seuls Claire Morel et le technicien y accèdent. Un prestataire français de supervision reçoit les alertes.

**Travail demandé** : remplir la fiche pour le traitement « Journalisation de sécurité ».

??? success "Corrigé"
    | Rubrique | Réponse |
    |---|---|
    | Nom du traitement | Journalisation de sécurité des serveurs et de l'espace client |
    | Responsable du traitement | Pédalune, représentée par sa direction |
    | Contact du DPO | dpo@pedalune.example |
    | Finalités | Détecter et analyser les incidents de sécurité ; établir des preuves |
    | Base légale | **Intérêt légitime** : protéger le système et les données |
    | Personnes concernées | Clients, salariés, prestataires qui se connectent |
    | Catégories de données | Identifiant, adresse IP, date et heure, action, résultat |
    | Données sensibles | Non (à vérifier après la correction de l'exercice 1) |
    | Destinataires internes | Administratrice et technicien |
    | Sous-traitants | Prestataire de supervision (contrat article 28) |
    | Transfert hors UE | Non |
    | Durée de conservation | 6 mois, puis suppression automatique |
    | Mesures de sécurité | Collecteur isolé, TLS, accès nominatif avec MFA, lecture seule, horloges synchronisées |

    **Erreurs fréquentes** : écrire « sécurité » sans préciser le but, indiquer « consentement » comme base légale, ou oublier les **salariés** parmi les personnes concernées.

---

## 4. Exercice 3 : fixer et automatiser les durées (15 min)

**Travail demandé**

1. Associer une durée à chaque donnée : **1 mois**, **6 mois à 1 an**, **2 ans**, **3 ans**, **10 ans**. Chaque durée sert une fois. Pour celles que le cours n'a pas données, se demander pendant combien de temps la donnée reste **utile**.

    | Donnée | Durée |
    |---|---|
    | Journaux de connexion | |
    | Images de la vidéosurveillance de l'atelier | |
    | Factures | |
    | Contacts de prospects qui ne répondent plus | |
    | CV d'un candidat non retenu | |

2. Les journaux nginx de `srv-web` sont gardés depuis 2021. Écrire une configuration `logrotate` qui garde environ **six mois** de journaux, avec une rotation par jour.

??? tip "Indice pour logrotate"
    Commencer par `/var/log/nginx/*.log { … }`. À l'intérieur, il faut : une rotation par jour, un nombre de fichiers gardés, un âge maximal et la compression. Le [manuel de logrotate (en anglais)](https://manpages.ubuntu.com/manpages/noble/man8/logrotate.8.html) donne le nom de chaque option.

??? success "Corrigé"
    **1. Durées usuelles.**

    | Donnée | Durée | Origine |
    |---|---|---|
    | Journaux de connexion | 6 mois à 1 an | Recommandation de la CNIL |
    | Vidéosurveillance | 1 mois au plus en règle générale ; quelques jours suffisent souvent | Doctrine de la CNIL |
    | Factures | 10 ans | Code de commerce |
    | Prospects inactifs | 3 ans après la collecte ou le dernier contact venant d'eux | Référentiel de la CNIL |
    | CV non retenu | 2 ans au plus après le dernier contact, pour le recontacter, s'il a donné son accord ou s'il a été informé et peut s'opposer | Recommandation de la CNIL |

    **2. Rotation.** 🐧 Fichier `/etc/logrotate.d/nginx` :

    ```text
    /var/log/nginx/*.log {
        daily
        rotate 185
        maxage 185
        compress
        delaycompress
        missingok
        notifempty
        create 0640 www-data adm
        sharedscripts
        postrotate
            systemctl reload nginx
        endscript
    }
    ```

    - `daily` et `rotate 185` : un fichier par jour, 185 fichiers gardés, soit un peu plus de six mois.
    - `maxage 185` : supprime les archives de plus de 185 jours au moment d'une rotation.
    - `create 0640` : le nouveau fichier n'est lisible que par `www-data` et le groupe `adm`.

    Simuler **sans rien modifier** :

    ```bash
    sudo logrotate -d /etc/logrotate.d/nginx
    ```

!!! warning "Avant de purger"
    - Vérifier qu'aucune **enquête** ni aucun litige n'impose de garder ces journaux. L'affaire du compte `j.bastien` (partie 3) en est un exemple : on met d'abord de côté la période utile.
    - `logrotate` ne nettoie **pas** tout l'historique : les archives au-delà de la limite, ou nommées autrement, peuvent rester. Lister ce qui subsiste avec `sudo find /var/log/nginx -type f -mtime +185`, contrôler la liste, puis effacer ces fichiers **à la main**. Sans cette étape, les journaux de 2021 sont toujours là.
    - Penser aux **copies** : collecteur de journaux et sauvegardes.

---

## 5. Exercice 4 : relire un contrat de sous-traitance (10 min)

**Situation.** Pour envoyer sa lettre d'information, Pédalune choisit **EnvoiFacile**, un service en ligne fictif. Extraits du contrat :

> **Art. 3.** Le prestataire met en œuvre les mesures de sécurité qu'il estime utiles.
>
> **Art. 5.** Le prestataire peut faire appel à d'autres prestataires sans en informer le client.
>
> **Art. 7.** Le support technique, situé hors de l'Union européenne, peut accéder aux données.
>
> **Art. 9.** En cas d'incident, le client est informé sous trente jours.
>
> **Art. 12.** À la fin du contrat, les données sont conservées pour améliorer nos services.

**Travail demandé** : pour chaque article, dire ce qui ne va pas et proposer une correction en une phrase.

??? success "Corrigé"
    | Article | Problème | Correction possible |
    |---|---|---|
    | 3 | Aucune garantie vérifiable | Annexer une liste : chiffrement, MFA, sauvegardes, tests, et un droit d'**audit** |
    | 5 | L'article 28 exige une **autorisation** du client, écrite | Fournir la liste des sous-traitants et prévenir avant tout changement, avec droit de s'opposer |
    | 7 | L'accès depuis un pays tiers est un **transfert** | Support dans l'Union, ou pays adéquat, ou clauses contractuelles types avec mesures complémentaires |
    | 9 | Trente jours : Pédalune ne pourrait pas tenir ses 72 heures | Informer « dans les meilleurs délais, et au plus tard sous 24 heures » |
    | 12 | Réutilisation pour son propre compte | **Supprimer ou restituer** les données, avec une attestation |

---

## 6. Exercice 5 : une violation de données (20 min)

Lire la chronologie, puis répondre. À plusieurs, se répartir les rôles : administratrice, direction et DPO.

| Date et heure | Événement |
|---|---|
| Vendredi 18 septembre 2026, 16 h 50 | Un inconnu signale par e-mail que `https://pedalune.example/sauvegardes/clients.sql.gz` se télécharge librement |
| 17 h 20 | Claire Morel ouvre l'adresse et **confirme** : c'est une copie de la base clients, non chiffrée |
| 17 h 35 | Elle retire le fichier du site et en garde une copie protégée |
| 18 h 10 | Les journaux montrent **trois téléchargements complets** depuis deux adresses inconnues, les 12 et 16 septembre |
| 18 h 40 | Contenu du fichier : 8 400 clients (nom, adresse, e-mail, téléphone, mot de passe haché avec bcrypt), dont **1 150 IBAN** |

**Travail demandé**

1. S'agit-il d'une violation de données ? De quel type ?
2. Quelle est l'heure limite pour notifier la CNIL ?
3. Le risque est-il nul, présent ou élevé ? Justifier avec le contenu du fichier.
4. Qui prévenir, et dans quel ordre ?
5. Rédiger le message aux clients, en dix lignes au plus : ce qui s'est passé, les données touchées, le risque, ce que le client doit faire, ce que Pédalune a fait, qui contacter.
6. Proposer trois mesures pour que cela ne se reproduise pas.

??? tip "Indice"
    Que peut faire un escroc qui connaît le nom, le téléphone, l'adresse et l'IBAN d'une personne ?

??? success "Corrigé"
    **1.** Oui : une perte de **confidentialité**. Le fichier était public et a été téléchargé.

    **2.** Le délai part du moment où Pédalune a une **certitude raisonnable**, donc au plus tard de la confirmation : vendredi 17 h 20. La limite est **lundi 21 septembre à 17 h 20**. Les samedis et dimanches comptent. Par prudence, on peut partir du signalement de 16 h 50. (En calcul strict, l'heure entamée ne compte pas et la limite tombe à 18 h : mieux vaut ne pas jouer avec cette marge.)

    ![Frise du vendredi 17 h 20 au lundi 17 h 20. Le samedi et le dimanche sont comptés dans les 72 heures](images/frise-violation-week-end.svg){ loading=lazy }
    /// caption
    Le week-end compte. Une équipe qui attend lundi matin n'a plus que quelques heures.
    ///

    **3. Élevé.** Nom, téléphone et IBAN réunis permettent des prélèvements frauduleux et surtout des **appels de faux conseillers bancaires** crédibles. Les mots de passe hachés résistent mieux, mais les plus simples peuvent être retrouvés.

    **4.** La **direction** et le **DPO** tout de suite ; la **CNIL** avant lundi 17 h 20, même si l'enquête n'est pas finie (la notification se complète ensuite) ; les **clients** dans les meilleurs délais. Déposer plainte est recommandé, et un contrat d'assurance cyber peut imposer un délai. Comme une partie des données concerne les vélos en libre-service, vérifier aussi ce que le contrat avec la **métropole** impose : si elle est responsable de ce traitement, c'est à elle de notifier pour cette partie.

    **5. Exemple de message.**

    > **Objet : vos données personnelles ont été exposées**
    >
    > Bonjour,
    >
    > Un fichier contenant vos données est resté accessible sur notre site et a été téléchargé par des inconnus les 12 et 16 septembre. Il contient vos nom, adresse, e-mail, téléphone et mot de passe sous forme protégée, ainsi que votre IBAN si vous êtes abonné.
    >
    > Le risque principal : des tentatives d'escroquerie par téléphone ou par e-mail, et des prélèvements non autorisés. Surveillez vos comptes et ne donnez jamais de code par téléphone, même à quelqu'un qui connaît votre IBAN.
    >
    > Nous avons retiré le fichier et prévenu la CNIL. Votre mot de passe a été réinitialisé : changez-le aussi sur les autres sites où vous l'utilisez.
    >
    > Contact de notre délégué à la protection des données : dpo@pedalune.example.

    L'article 34 demande en effet : la nature de la violation, un **contact**, les conséquences probables et les mesures prises, en termes **clairs**.

    **6.** Par exemple : interdire toute sauvegarde dans un dossier publié par le serveur web ; **chiffrer** les sauvegardes ; rechercher chaque jour des fichiers `.sql`, `.gz` ou `.bak` dans la racine du site ; alerter sur les téléchargements anormaux ; ne garder que les IBAN encore utiles.

### 6.1 Et dans ces deux cas ?

1. Un commercial perd son ordinateur. Le disque est **chiffré**, la clé n'est pas compromise et les données sont sauvegardées ailleurs.
2. Un rançongiciel chiffre le serveur de fichiers des ressources humaines. Les sauvegardes permettent de tout restaurer en **trois jours**. Rien ne dit si des données ont été copiées.

??? success "Corrigé"
    1. Violation **sans risque** probable : on l'inscrit au **registre des violations**, sans notifier. Il faut pouvoir prouver le chiffrement.
    2. Il y a perte de **disponibilité** pendant trois jours, et la fuite **ne peut pas être exclue**. On **notifie** la CNIL. Si le risque est **élevé** pour les salariés, ce qui est probable avec des dossiers de ressources humaines copiés, on les informe aussi.

!!! success "Vérifier son travail"
    - [ ] Chaque durée de conservation a une **raison** écrite.
    - [ ] La suppression est **automatique**, et testée.
    - [ ] L'heure de constatation d'un incident est **notée**.
    - [ ] On sait qui appeler un vendredi à 17 h 20.

---

!!! note "À retenir"
    - Noter l'heure, contenir, évaluer, prévenir : **dans cet ordre**.
    - La CNIL accepte une notification incomplète. Elle n'accepte pas un silence.
    - Une donnée qu'on ne garde pas ne peut pas fuir.

---

## 7. Questions de révision

1. Pourquoi ne faut-il pas mettre de données personnelles dans une adresse web ?
2. Une notification incomplète à la CNIL est-elle possible ?
3. Faut-il inscrire au registre une violation sans risque ?
4. Pourquoi « le client est informé sous trente jours » est-il inacceptable dans un contrat ?

??? success "Corrigé"
    1. Elle est enregistrée dans les journaux, l'historique du navigateur et parfois par des serveurs intermédiaires.
    2. **Oui.** On notifie dans les 72 heures avec ce que l'on sait, puis on complète.
    3. **Oui**, toutes les violations y figurent, avec la justification de la décision.
    4. Le responsable doit notifier sous 72 heures après en avoir eu connaissance, et les personnes doivent pouvoir se protéger vite.

## Ressources

- [Notifier une violation (CNIL)](https://www.cnil.fr/fr/services-en-ligne/notifier-une-violation-de-donnees-personnelles) — le service en ligne et la liste des informations demandées.
- [Les durées de conservation (CNIL)](https://www.cnil.fr/fr/les-durees-de-conservation-des-donnees) — la méthode pour les fixer.
- [Manuel de logrotate (en anglais)](https://manpages.ubuntu.com/manpages/noble/man8/logrotate.8.html) — toutes les options.
- [Format des journaux nginx (en anglais)](https://nginx.org/en/docs/http/ngx_http_log_module.html) — la directive `log_format`.

Partie précédente : [Comprendre le RGPD quand on administre des serveurs](04-comprendre-le-rgpd.md) · Partie suivante : [Comprendre le RGAA](06-comprendre-le-rgaa.md)

*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[CNIL]: Commission nationale de l'informatique et des libertés
*[RGPD]: Règlement général sur la protection des données
*[RGAA]: Référentiel général d'amélioration de l'accessibilité
*[DPO]: Data Protection Officer, délégué à la protection des données
*[MFA]: Multi-Factor Authentication, authentification multifacteur
*[IBAN]: International Bank Account Number, identifiant international de compte bancaire
*[TLS]: Transport Layer Security, chiffrement des échanges réseau
