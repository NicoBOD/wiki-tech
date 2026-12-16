---
title: "Exercices : auditer et corriger une page web"
date: 2026-12-16
author: Nicolas BODAINE
tags:
  - travaux-pratiques
  - conformite
  - securite
  - rgaa
  - accessibilite
  - html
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

# Exercices : auditer et corriger une page web

!!! abstract "Résumé"
    Trois exercices : trouver **13 défauts** dans une page de contact piégée, **corriger** son code et vérifier le résultat, puis commencer un véritable audit avec **Ara**, l'outil gratuit de l'État, sur une page publique.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 1 h 10 de pratique |
| Version décrite | RGAA 4.1.2, Ara, axe-core 4.14 |
| Place dans le parcours | Partie 7 sur 8 du parcours [Conformité : ANSSI, RGPD et RGAA](index.md) |
| Dernière mise à jour | 2026-12-16 |

---

## 1. Préparer l'exercice

🌐 Il faut un navigateur récent (Firefox, Chrome ou Edge) et un éditeur de texte.

Télécharger ces trois fichiers dans **un même dossier**, par un clic droit puis **Enregistrer la cible du lien sous…** (ou **Enregistrer le lien sous…**) :

| Fichier | Rôle |
|---|---|
| [`page-contact.html`](fichiers/page-contact.html) | La page à auditer |
| [`logo-pedalune.svg`](fichiers/logo-pedalune.svg) | Le logo affiché par la page |
| [`page-contact-corrigee.html`](fichiers/page-contact-corrigee.html) | Le corrigé, à ne pas ouvrir tout de suite |

La page peut aussi s'ouvrir directement en cliquant sur le lien. Pour lire son code : ++ctrl+u++. Pour inspecter un élément : ++f12++.

!!! info "Page fictive"
    Le formulaire n'envoie rien. Les liens du menu ne mènent nulle part : ce n'est pas un défaut à relever.

### 1.1 Le minimum de HTML à connaître

Pas besoin de savoir développer. Ces quelques éléments suffisent pour lire la page :

| Élément | À quoi il sert |
|---|---|
| **Focus** | L'élément actif au clavier. Un contour montre où l'on est, comme le curseur dans un texte |
| `lang="fr"` | Dit dans quelle langue lire la page |
| `<title>` | Le nom affiché dans l'onglet, et la première chose lue à voix haute |
| `alt="…"` | Le texte qui remplace une image quand on ne la voit pas |
| `<h1>` à `<h6>` | Les titres, du plus général au plus détaillé. Ils servent de sommaire |
| `<th>` et `<td>` | Une case d'en-tête de tableau, et une case ordinaire |
| `<label>` | Le nom d'un champ de formulaire, relié à lui par `for` et `id` |
| `autocomplete` | Dit au navigateur quel champ il peut remplir seul (nom, e-mail…) |
| `<button>` et `<div>` | Un vrai bouton, et une simple boîte que le clavier ignore |
| **Lien d'évitement** | Un premier lien « Aller au contenu », qui évite de traverser tout le menu |

---

## 2. Exercice 1 : auditer la page (30 min)

### 2.1 Au clavier (5 min)

Recharger la page, **lâcher la souris**, puis parcourir la page avec ++tab++, ++shift+tab++ et ++enter++.

1. Sait-on toujours **où l'on est** dans la page ?
2. Peut-on **envoyer** le formulaire ?

Noter les deux réponses : elles correspondent à deux des 13 défauts.

### 2.2 À l'œil et dans le code (15 min)

La page contient **13 défauts**, un par critère. En trouver **au moins huit**, puis lire le corrigé pour les autres :

| N° | Ce qui ne va pas | Qui est gêné ? | Critère RGAA |
|:---:|---|---|:---:|
| 1 | | | |

Critères à utiliser (leur ordre ne suit pas celui de la page) : **1.1** (images), **3.1** (information par la couleur), **3.2** (contraste), **5.6** (en-têtes de tableau), **6.1** (liens explicites), **7.3** (clavier), **8.3** (langue), **8.6** (titre de page), **9.1** (hiérarchie des titres), **10.7** (focus visible), **11.1** (étiquettes de champ), **11.13** (saisie automatique), **12.7** (lien d'évitement).

Le détail de chaque critère est sur la [page officielle](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/).

??? tip "Indice : mesurer un contraste"
    Faire un clic droit sur le texte gris « Réponse sous deux jours ouvrés », puis **Inspecter**. Dans les règles CSS, cliquer sur le petit carré de couleur : le navigateur affiche le **rapport de contraste**. Le minimum est **4,5** pour un texte normal et **3** pour un grand texte.

??? success "Corrigé des 13 défauts"
    | N° | Défaut | Qui est gêné ? | Critère |
    |:---:|---|---|:---:|
    | 1 | `<html>` sans `lang="fr"` | Lecteur d'écran : il peut lire le français avec une voix anglaise | 8.3 |
    | 2 | Titre de page « Document » | Toute personne qui a plusieurs onglets, lecteur d'écran | 8.6 |
    | 3 | Logo sans attribut `alt` | Personnes aveugles | 1.1 |
    | 4 | Passage de `h1` à `h4` | Navigation par titres au lecteur d'écran | 9.1 |
    | 5 | Texte `#aaa` sur blanc : contraste **2,32** | Personnes malvoyantes. La consigne d'urgence est illisible | 3.2 |
    | 6 | Lien « cliquez ici » | Lecture de la liste des liens hors contexte | 6.1 |
    | 7 | Tableau d'horaires sans en-têtes `<th>` | Lecteur d'écran : « 14 h - 18 h », mais de quel jour ? | 5.6 |
    | 8 | Champs sans `<label>`, seulement un texte grisé qui disparaît à la saisie | Lecteur d'écran, troubles de la mémoire, commande vocale | 11.1 |
    | 9 | Champs obligatoires signalés seulement en rouge | Daltonisme, lecteur d'écran | 3.1 |
    | 10 | `outline: none` : le focus est invisible | Utilisateurs du clavier | 10.7 |
    | 11 | « Envoyer » est un `<div>` : impossible à atteindre au clavier | Clavier, lecteur d'écran, commande vocale | 7.3 |
    | 12 | Pas d'attribut `autocomplete` sur nom, e-mail et téléphone | Handicap moteur ou cognitif | 11.13 |
    | 13 | Pas de lien « Aller au contenu » | Clavier : il faut traverser le menu à chaque page | 12.7 |

    ![La page de contact avec une pastille numérotée près de chaque défaut visible. Les défauts 1, 2 et 13 sont invisibles à l'écran](images/page-defauts-numerotes.png){ loading=lazy }
    /// caption
    Les numéros sont ceux du tableau. Le n° 8 concerne les quatre champs, le n° 12 trois d'entre eux, le n° 10 toute la page.
    ///

    **Le plus grave** : le n° 11. Les autres défauts gênent ; celui-ci **empêche** d'envoyer le message.

    Certains défauts touchent plusieurs critères. Le n° 9 concerne aussi le 11.10 (indication des champs obligatoires), et le n° 11 le 7.1 (compatibilité des scripts).

    **Sur les numéros** : se tromper de critère n'est pas grave. Savoir **décrire** le problème et qui il touche compte davantage.

### 2.3 Se mettre à la place des autres (5 min)

À lire **après** le corrigé.

??? example "Ce que voit une personne daltonienne ou malvoyante"
    ![La même page en vision courante, avec un daltonisme rouge-vert et avec une vision floue. Avec le daltonisme, les cadres rouges ne se distinguent presque plus](images/vision-simulee.png){ loading=lazy }
    /// caption
    Au centre, « les champs en rouge » ne veut plus rien dire. À droite, la consigne d'urgence a disparu.
    ///

    Pour refaire ces vues dans Chrome ou Edge : ++f12++, puis ++ctrl+shift+p++, taper « rendering » (ou « rendu »), et choisir une option dans la liste des déficiences visuelles.

??? example "Ce que le navigateur transmet à un lecteur d'écran"
    Un lecteur d'écran ne regarde pas l'écran : il lit une liste préparée par le navigateur. Voici des extraits de cette liste, avant et après correction :

    | Élément | Page piégée | Page corrigée |
    |---|---|---|
    | Logo | image, **sans nom** | image « Pédalune » |
    | Lien | lien « cliquez ici » | lien « Voir la liste des stations ouvertes » |
    | Case « Mardi » | cellule ordinaire | **en-tête de ligne** |
    | Champ du nom | champ « Nom » | champ « Nom **(obligatoire)** » |
    | Envoyer | simple texte | **bouton** « Envoyer » |

    La phrase entendue change d'un logiciel à l'autre, mais aucun ne peut inventer ce que la page ne dit pas. Dans les outils du navigateur, cette liste se trouve dans l'onglet **Accessibilité**.

### 2.4 Comparer avec un outil automatique (5 min)

Facultatif : installer l'extension de navigateur **axe DevTools** ou **WAVE**, puis analyser la page.

Le moteur libre **axe-core 4.14** signale **4 défauts** : langue absente, image sans `alt`, contraste de 2,32 et saut de titre. Il ne dit rien du bouton inutilisable au clavier, du « cliquez ici » ni du focus invisible.

!!! question "Pourquoi l'outil accepte-t-il les champs sans étiquette ?"
    Il se contente du texte `placeholder`, car le navigateur peut s'en servir comme nom de secours. Le RGAA, lui, demande une vraie étiquette. Un « zéro erreur » automatique ne vaut donc **pas** conformité.

---

## 3. Exercice 2 : corriger la page (20 min)

Travailler sur `page-contact.html`, dans un éditeur de texte. Corriger dans cet ordre, en rechargeant la page (++f5++) après chaque étape.

1. **Le bouton** : remplacer le `<div>` par un vrai `<button>`, et brancher l'envoi (voir juste en dessous).
2. **Le focus** : supprimer la règle `*:focus { outline: none; }`.
3. **Les champs** : ajouter un `<label>` relié à chaque champ, la mention « (obligatoire) » et `autocomplete`.
4. **La langue et le titre** de la page.
5. Le reste : image, contraste, titres, lien, tableau, lien d'évitement.

Pour l'étape 1, remplacer `<form>` par `<form id="contact">`, puis coller ce script juste avant `</body>` :

```html
<script>
  document.getElementById('contact').addEventListener('submit', function (evenement) {
    evenement.preventDefault();
    document.getElementById('retour').textContent = "Message envoyé (exercice : rien n'a été transmis).";
  });
</script>
```

Sans lui, la page se recharge à l'envoi et n'affiche aucun message. Avec lui, « Message envoyé » apparaît sous le formulaire.

??? success "Corrigé : les corrections essentielles"
    **Bouton et message**

    ```html
    <button type="submit">Envoyer</button>
    ```

    Un `<button>` reçoit le focus et réagit à ++enter++ et à ++space++ **sans aucun script**. Le script fourni intercepte seulement l'envoi du formulaire pour afficher le message.

    **Étiquette, obligation et saisie automatique**

    ```html
    <label for="mel">Adresse e-mail (obligatoire), exemple : nom@exemple.fr</label>
    <input type="email" id="mel" name="mel" autocomplete="email" required>
    ```

    La valeur de `for` doit être **identique** à celle de `id`. Vérification : un clic sur le texte place le curseur dans le champ.

    **Langue, titre, image, lien**

    ```html
    <html lang="fr">
    <title>Nous contacter - Pédalune</title>
    <img src="logo-pedalune.svg" width="180" height="50" alt="Pédalune">
    <a href="#stations">Voir la liste des stations ouvertes</a>
    ```

    **Tableau**

    ```html
    <tr><th scope="col">Jour</th><th scope="col">Matin</th><th scope="col">Après-midi</th></tr>
    <tr><th scope="row">Mardi</th><td>9 h - 12 h</td><td>14 h - 18 h</td></tr>
    ```

    **Contraste et focus**

    ```css
    .info { color: #595959; }
    *:focus-visible { outline: 3px solid #b34700; outline-offset: 2px; }
    ```

    **Lien d'évitement**, premier élément de `<body>` :

    ```html
    <a class="evitement" href="#contenu">Aller au contenu</a>
    …
    <main id="contenu" tabindex="-1">
    ```

    Ces deux règles CSS le placent hors de l'écran, puis le montrent quand il reçoit le focus :

    ```css
    .evitement { position: absolute; left: -999rem; }
    .evitement:focus { position: static; }
    ```

    **Deux derniers détails** : `<h4>Horaires de l'atelier</h4>` devient `<h2>…</h2>`, et « Les champs en rouge sont obligatoires » devient « Les champs marqués “(obligatoire)” doivent être remplis ». Retirer aussi les `placeholder`, devenus inutiles. Page complète : [`page-contact-corrigee.html`](fichiers/page-contact-corrigee.html).

??? success "Avant et après, en images"
    ![En haut, aucun contour visible. En bas, un contour entoure le lien Nos vélos](images/focus-avant-apres.png){ loading=lazy }
    /// caption
    Même page, même nombre de pressions sur la touche de tabulation. En haut, impossible de savoir où l'on est.
    ///

    ![La page de contact avant et après correction, côte à côte](images/page-avant-apres.png){ loading=lazy }
    /// caption
    La page corrigée reste simple. Les champs ont un nom visible et le texte gris est lisible.
    ///

!!! success "Vérifier son travail"
    - [ ] La première pression sur ++tab++ affiche « Aller au contenu ».
    - [ ] Un contour est visible à chaque étape.
    - [ ] Le formulaire s'envoie avec ++enter++, sans souris.
    - [ ] Un champ obligatoire vide affiche un message du navigateur.
    - [ ] À 200 % de zoom (++ctrl+plus++), rien n'est coupé.
    - [ ] Si l'extension est installée : elle ne signale plus aucun défaut.

    🪟 Pour aller plus loin, écouter la page avec le lecteur d'écran **NVDA** (gratuit), ou avec le **Narrateur** de Windows (++ctrl+windows+enter++).

---

## 4. Exercice 3 : commencer un audit avec Ara (15 min)

**Ara** est l'outil gratuit de la DINUM pour conduire un audit RGAA. Il guide critère par critère et produit le rapport. Pour un audit complet, il calcule aussi le taux.

1. 🌐 Ouvrir [ara.numerique.gouv.fr](https://ara.numerique.gouv.fr/) et démarrer un nouvel audit. Un compte n'est pas indispensable, mais une **adresse e-mail** est demandée : elle sert à retrouver l'audit.
2. Dans les **audits partiels**, choisir celui de **25 critères**. Un audit partiel n'a **pas de valeur légale** ; seul l'audit complet de 106 critères permet de déclarer un taux.
3. Nommer le site « CNIL - page de contact (exercice) ».
4. Ajouter **une seule page** à l'échantillon : `https://www.cnil.fr/fr/saisir-la-cnil/nous-contacter`.
5. Évaluer les **5 premiers critères** du tableau, en ouvrant l'aide de chaque test. Les cinq suivants sont pour ceux qui ont le temps.

    | Critère | Comment vérifier rapidement |
    |---|---|
    | 1.1 Images | Inspecter le logo et les images : `alt` présent ? |
    | 6.1 Liens | Chaque lien se comprend-il seul, ou avec la phrase autour ? |
    | 7.3 Clavier | Menu et recherche utilisables avec ++tab++, ++enter++ et ++esc++ ? |
    | 8.3 Langue | `<html lang="fr">` dans le code ? |
    | 10.7 Focus | Le focus est-il visible partout ? |
    | 3.1 Couleur | Une information est-elle donnée **seulement** par une couleur ? |
    | 8.5 Titre | Une balise `<title>` est-elle présente ? |
    | 9.1 Titres | Les niveaux `h1`, `h2`, `h3` se suivent-ils ? |
    | 11.1 Étiquettes | Chaque champ, dont la recherche, a-t-il une étiquette ? |
    | 11.10 Contrôle de saisie | Champs obligatoires indiqués, erreurs expliquées ? Si non : « non conforme ». « Non applicable » seulement s'il n'y a ni champ obligatoire ni contrôle de saisie |

6. Pour chaque défaut trouvé, noter **l'endroit**, **l'impact** et **une recommandation**.
7. Ouvrir le rapport et relever le lien de partage en lecture seule.

!!! warning "Rester dans le cadre"
    On **observe** une page publique avec son navigateur. On ne remplit pas de formulaire au nom de quelqu'un d'autre, et on ne lance pas d'outil de test de charge ou d'intrusion. Le résultat reste un exercice : ne pas le publier comme un audit officiel.

??? success "Repères pour se corriger"
    La page peut changer, il n'y a donc pas de corrigé figé. Un bon travail respecte ces points :

    - un critère sans objet est « **non applicable** », pas « conforme » ;
    - chaque « non conforme » cite **un élément précis** ;
    - la recommandation dit **quoi faire** (« ajouter `alt="…"` »), pas seulement « à corriger » ;
    - aucun **taux** n'est annoncé : il n'a de sens que pour un audit complet des 106 critères.

    Exemple de formulation : « Critère 6.1, bloc Actualités : trois liens "Lire la suite" identiques. Une personne qui parcourt la liste des liens ne peut pas les distinguer. Ajouter le titre de l'article dans l'intitulé. »

### 4.1 Pour finir : la déclaration (5 min)

Un audit complet du site des vélos en libre-service donne : **39** critères conformes, **31** non conformes et **36** non applicables. Donner le taux, la mention à afficher en page d'accueil et deux éléments obligatoires de la déclaration.

??? success "Réponse"
    On écarte les 36 critères non applicables. Il en reste 39 + 31 = 70, dont 39 conformes : 39 ÷ 70 = **56 %** environ. C'est plus de 50 % et moins de 100 %, donc « **Accessibilité : partiellement conforme** ». La déclaration comprend notamment : l'état de conformité, la liste des contenus non accessibles, un **moyen de contact** et la possibilité de saisir le **Défenseur des droits**.

---

!!! note "À retenir"
    - Commencer par le **clavier** : c'est gratuit, rapide et très révélateur.
    - Un vrai `<button>` vaut mieux que dix lignes de script.
    - « Zéro erreur » dans un outil ne veut **pas** dire accessible.

---

## 5. Questions de révision

1. Pourquoi commencer un audit par le clavier ?
2. Pourquoi `alt=""` peut-il être correct ?
3. Pourquoi un `<button>` vaut-il mieux qu'un `<div>` cliquable ?
4. Comment éviter que les défauts reviennent à la prochaine mise en ligne ?

??? success "Corrigé"
    1. Le test est rapide, ne demande aucun outil et révèle des défauts **bloquants** que les outils ratent souvent.
    2. Pour une image **décorative** : le lecteur d'écran l'ignore. Pour une image qui informe, il faut un texte.
    3. Il gère seul le focus, le clavier et l'annonce « bouton » au lecteur d'écran.
    4. Ajouter un contrôle automatique au [pipeline CI/CD](../tests/05-tests-integration-et-ci-cd.md), un test au clavier avant chaque mise en ligne et un audit complet régulier.

## Ressources

- [Critères et tests du RGAA](https://accessibilite.numerique.gouv.fr/methode/criteres-et-tests/) — les 106 critères, avec la méthode de test.
- [Ara](https://ara.numerique.gouv.fr/) — l'outil d'audit de la DINUM.
- [Kit d'audit du RGAA](https://accessibilite.numerique.gouv.fr/ressources/kit-audit/) — grille et modèle de rapport.
- [NVDA (en anglais)](https://www.nvaccess.org/download/) — le lecteur d'écran libre pour Windows.
- [axe-core (en anglais)](https://github.com/dequelabs/axe-core) — le moteur de contrôle automatique.

Partie précédente : [Comprendre le RGAA](06-comprendre-le-rgaa.md) · Partie suivante : [Défi final : le portail vélo de Valombre](08-defi-final.md)

*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[CNIL]: Commission nationale de l'informatique et des libertés
*[RGPD]: Règlement général sur la protection des données
*[RGAA]: Référentiel général d'amélioration de l'accessibilité
*[HTML]: HyperText Markup Language, langage des pages web
*[CSS]: Cascading Style Sheets, mise en forme des pages web
*[DINUM]: Direction interministérielle du numérique
*[NVDA]: NonVisual Desktop Access, lecteur d’écran libre pour Windows
