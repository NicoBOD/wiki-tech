---
title: "Comprendre le RGAA"
date: 2026-12-16
author: Nicolas BODAINE
tags:
  - cours
  - conformite
  - securite
  - rgaa
  - accessibilite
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

# Comprendre le RGAA

!!! abstract "Résumé"
    Cette partie présente le **RGAA** : à qui il sert, qui doit l'appliquer, comment il est construit et comment se calcule un taux de conformité. Elle montre surtout ce qu'un **administrateur d'infrastructure** peut casser ou réparer, sans écrire une ligne du site.

| Propriété | Valeur |
|-----------|--------|
| Difficulté | Intermédiaire |
| Durée estimée | 45 min de cours et de questions |
| Version décrite | RGAA 4.1.2 (en vigueur au 16 décembre 2026) |
| Place dans le parcours | Partie 6 sur 8 du parcours [Conformité : ANSSI, RGPD et RGAA](index.md) |
| Dernière mise à jour | 2026-12-16 |

---

## 1. À quoi sert l'accessibilité numérique ?

L'accessibilité numérique permet à **tout le monde**, y compris aux personnes handicapées, d'utiliser un service en ligne. En France, 12 à 15 millions de personnes sont concernées par un handicap, selon la direction interministérielle du numérique (DINUM).

| Situation | Façon d'utiliser l'ordinateur | Ce qui bloque |
|---|---|---|
| Personne aveugle | **Lecteur d'écran** : il lit la page à voix haute ou en braille | Image sans texte, bouton sans nom |
| Personne malvoyante | Zoom, contrastes renforcés | Texte gris clair, page qui casse au zoom |
| Daltonisme | Écran habituel | « Les champs en rouge sont obligatoires » |
| Handicap moteur | **Clavier** seul, commande vocale | Bouton utilisable seulement à la souris |
| Surdité | Lecture | Vidéo sans sous-titres, assistance seulement par téléphone |
| Troubles de l'attention ou dyslexie | Lecture aidée | Délai trop court, page confuse |

!!! tip "L'accessibilité sert à tous"
    Un bras dans le plâtre, un écran en plein soleil, une souris en panne : chacun peut en avoir besoin un jour. C'est comme une rampe à l'entrée d'un bâtiment, utile au fauteuil roulant, à la poussette et au chariot de livraison.

---

## 2. Le RGAA : nom, but et contenu

**RGAA** signifie aujourd'hui **Référentiel général d'amélioration de l'accessibilité**. Les premières versions s'appelaient « Référentiel général d'accessibilité pour les administrations », un nom que l'on rencontre encore. Le changement a un sens : des entreprises privées sont aussi concernées.

Il comprend deux parties :

1. les **obligations** : qui est concerné, quels documents publier ;
2. la **méthode technique** : **106 critères**, répartis en **13 thématiques**, pour vérifier une page web.

La méthode s'appuie sur les **WCAG 2.1** (règles internationales), niveaux A et AA, reprises dans la norme européenne **EN 301 549**.

| Principe des WCAG | Question | Exemple de critère RGAA |
|---|---|---|
| **Perceptible** | Peut-on percevoir l'information ? | 1.1 : alternative textuelle des images |
| **Utilisable** | Peut-on agir ? | 7.3 : utilisation au clavier |
| **Compréhensible** | Peut-on comprendre ? | 8.3 : langue de la page indiquée |
| **Robuste** | Cela marche-t-il avec les outils d'assistance ? | 7.1 : scripts compatibles |

Les 13 thématiques : images, cadres, couleurs, multimédia, tableaux, liens, scripts, éléments obligatoires, structuration, présentation, formulaires, navigation, consultation.

!!! info "Le RGAA 5 arrive"
    La DINUM rédige la **version 5**, annoncée pour **fin 2026**. Elle doit intégrer les WCAG 2.2 et ajouter des critères pour les **applications mobiles** et les **documents bureautiques**. Au 16 décembre 2026, la version en vigueur reste la **4.1.2**, et la DINUM demande de ne pas suspendre les travaux en cours. Vérifier la version affichée sur [accessibilite.numerique.gouv.fr](https://accessibilite.numerique.gouv.fr/) avant un audit.

---

## 3. Qui est concerné ?

Deux régimes coexistent.

| | Article 47 de la loi de 2005 (RGAA) | Directive européenne « accessibilité » |
|---|---|---|
| **Qui ?** | Secteur public, **délégataires** d'une mission de service public, entreprises de plus de **250 millions d'euros** de chiffre d'affaires en France | Entreprises qui vendent certains produits et services |
| **Quoi ?** | Sites, **intranets**, **extranets**, **progiciels** utilisés dans un navigateur, applications mobiles | Commerce en ligne, banque, téléphonie, transports, livres numériques… |
| **Depuis quand ?** | Progressivement depuis la loi de 2005 | **28 juin 2025**, avec des délais pour certains services et contrats antérieurs |
| **Exception notable** | Contenus exemptés, **charge disproportionnée** à justifier | Services des très petites entreprises : moins de **10 salariés** et au plus **2 millions d'euros** de chiffre d'affaires ou de bilan |
| **Contrôle** | Arcom | DGCCRF, avec d'autres autorités selon le secteur |

Pour un site web, appliquer le RGAA aide à répondre aux deux, mais la directive ajoute ses propres exigences, par exemple sur l'information des clients.

### 3.1 Les obligations de publication (article 47)

- une **mention** sur la page d'accueil : « Accessibilité : totalement conforme », « partiellement conforme » ou « non conforme » ;
- une **déclaration d'accessibilité**, avec un moyen de contact et le recours au Défenseur des droits ;
- un **schéma pluriannuel** et un **plan d'action** annuel.

La déclaration est à refaire après une refonte, au plus tard **3 ans** après sa publication, ou **18 mois** après la sortie d'une nouvelle version du référentiel.

### 3.2 Les sanctions

Pour l'article 47, l'Arcom peut infliger, après mise en demeure, jusqu'à **50 000 euros** pour un service public en ligne qui reste non accessible, et jusqu'à **25 000 euros** pour un manquement aux obligations de publication. La sanction peut être **renouvelée** si rien ne change. Pour la directive européenne, des contraventions sont prévues.

---

## 4. Mesurer la conformité

![Cinq étapes : échantillon, audit des 106 critères, calcul du taux, déclaration, correction, puis retour au début](images/schema-demarche-rgaa.svg){ loading=lazy }
/// caption
L'accessibilité se mesure, se publie et se corrige en boucle.
///

Pour chaque page, un critère est **conforme**, **non conforme** ou **non applicable** (pas de vidéo, donc pas de critère vidéo). Un **seul** élément fautif suffit à rendre un critère non conforme, et un critère non conforme sur **une** page l'est pour tout l'échantillon.

> **Taux = critères conformes ÷ critères applicables**

**Exemple.** Sur 106 critères, 40 sont non applicables. Il en reste 66, dont 45 conformes : 45 ÷ 66 = **68 %**.

| Résultat | Mention |
|---|---|
| 100 % | Totalement conforme |
| 50 % ou plus | Partiellement conforme |
| Moins de 50 %, **ou aucun audit valable** | Non conforme |

!!! warning "Un outil automatique ne suffit pas"
    Un outil voit qu'une image n'a pas de texte alternatif. Il ne sait pas si le texte « image1 » a un sens. La [partie 7](07-auditer-l-accessibilite.md) le montre sur une page d'exercice : l'outil **axe** y trouve **4 défauts sur 13**.

---

## 5. Le rôle de l'administrateur d'infrastructure

Le développeur écrit la page, mais l'administrateur choisit, configure et exploite ce qui l'entoure. Il peut rendre inaccessible un site parfait.

| Élément géré par l'infrastructure | Risque | Bonne pratique |
|---|---|---|
| **Portail d'authentification** (SSO, VPN, Wi-Fi invité) | Bloque tout le reste s'il n'est pas utilisable au clavier | Le tester en premier, avec le clavier seul |
| **MFA** | Une seule méthode, inutilisable par certains | Proposer plusieurs moyens : application, clé physique, code |
| **CAPTCHA et pare-feu applicatif** | Image à déchiffrer, lecteur d'écran pris pour un robot | Préférer une protection invisible ou une alternative |
| **Expiration de session** | Formulaire perdu pour qui a besoin de temps | Prévenir et permettre de prolonger |
| **Pages d'erreur et de maintenance** (404, 503) | Page sans titre, simple image de texte | Une page HTML simple, avec langue, titre et texte |
| **Postes de travail** | Lecteur d'écran bloqué par la politique de sécurité | Prévoir NVDA ou l'outil demandé dans les logiciels autorisés |
| **Progiciels internes** (tickets, supervision, congés) | Un collègue ne peut pas travailler | Exiger la déclaration d'accessibilité **avant** l'achat |
| **Intégration continue** | Les défauts reviennent à chaque mise en ligne | Ajouter un contrôle automatique au pipeline |
| **Page `/accessibilite`** | Déclaration introuvable ou en erreur 404 | La surveiller comme les autres pages importantes |

!!! question "Sécurité et accessibilité sont-elles opposées ?"
    Non. Un code à recopier en 20 secondes exclut des personnes sans arrêter un attaquant équipé. Une clé de sécurité physique est souvent **plus sûre et plus simple**. Quand les deux semblent en conflit, on cherche une **autre méthode**, pas un renoncement.

### 5.1 Une clause utile dans un achat

> Le fournisseur indique le niveau de conformité de la solution au RGAA 4.1.2 (ou à sa version en vigueur), remet le rapport d'audit et la déclaration d'accessibilité, et s'engage sur un calendrier de correction des non-conformités bloquantes.

---

## 6. Questions de révision

1. Que signifie RGAA aujourd'hui, et pourquoi le nom a-t-il changé ?
2. L'intranet d'une mairie est-il concerné ?
3. Un site a 80 critères applicables, dont 36 conformes. Quel taux, et quelle mention ?
4. Un outil automatique n'affiche aucune erreur. Le site est-il conforme ?
5. Citer trois éléments gérés par un administrateur qui peuvent bloquer une personne handicapée.

??? success "Corrigé"
    1. **Référentiel général d'amélioration de l'accessibilité.** L'obligation dépasse les administrations : délégataires et grandes entreprises sont concernés.
    2. **Oui.** Les intranets et les progiciels utilisés dans un navigateur entrent dans le champ.
    3. 36 ÷ 80 = **45 %** : « Accessibilité : **non conforme** », car c'est moins de 50 %.
    4. **Pas forcément.** L'outil ne vérifie qu'une partie des critères ; le reste demande un contrôle humain.
    5. Par exemple : le portail d'authentification, un CAPTCHA, une session trop courte, une politique qui bloque le lecteur d'écran, une page de maintenance en image.

## Ressources

- [RGAA : site officiel](https://accessibilite.numerique.gouv.fr/) — obligations, méthode et actualité de la version 5.
- [Champ d'application (RGAA)](https://accessibilite.numerique.gouv.fr/obligations/champ-application/) — qui est concerné et quels contenus sont exemptés.
- [Déclaration d'accessibilité (RGAA)](https://accessibilite.numerique.gouv.fr/obligations/declaration-accessibilite/) — contenu, durée de validité et modèle.
- [Le chantier du RGAA 5 (DINUM)](https://design.numerique.gouv.fr/articles/2026-03-02-rgaa5/) — ce qui va changer.
- [Comprendre la directive européenne (DINUM)](https://design.numerique.gouv.fr/articles/2025-07-31-european-accessibility-act/) — le second régime.
- [Ordonnance du 6 septembre 2023 (Vie publique)](https://www.vie-publique.fr/loi/290899-ordonnance-6-septembre-2023-accessibilite-sites-web-publics-renforcee) — le rôle de l'Arcom et les sanctions.

Partie précédente : [Exercices : mettre en œuvre le RGPD](05-mettre-en-oeuvre-le-rgpd.md) · Partie suivante : [Exercices : auditer et corriger une page web](07-auditer-l-accessibilite.md)

*[ANSSI]: Agence nationale de la sécurité des systèmes d'information
*[RGPD]: Règlement général sur la protection des données
*[RGAA]: Référentiel général d'amélioration de l'accessibilité
*[MFA]: Multi-Factor Authentication, authentification multifacteur
*[WCAG]: Web Content Accessibility Guidelines, règles internationales pour un web accessible
*[Arcom]: Autorité de régulation de la communication audiovisuelle et numérique
*[DGCCRF]: Direction générale de la concurrence, de la consommation et de la répression des fraudes
*[VPN]: Virtual Private Network, réseau privé virtuel
*[NVDA]: NonVisual Desktop Access, lecteur d’écran libre pour Windows
