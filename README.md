# Wiki Tech

Wiki technique personnel de NicoBOD — notes, découvertes, débugs et astuces.

Thèmes : systèmes, réseaux, cloud, cybersécurité, IA, automatisation, logiciels, cours et travaux pratiques.

**Consulter le wiki :** [wiki.bodaine.fr](https://wiki.bodaine.fr)

## Ajouter du contenu

1. Cloner le repo : `git clone git@github.com:NicoBOD/wiki-tech.git`
2. Créer une branche : `git switch -c docs/ma-note` (pas de push direct sur `main`, cf. `AGENTS.md`)
3. Copier le template : `cp docs/_template.md docs/<catégorie>/ma-note.md`
4. Éditer la note : garder les blocs pertinents, supprimer les autres
5. Ajouter la page dans `nav:` de `mkdocs.yml` et dans l'`index.md` de sa rubrique
6. Valider en local : `mkdocs build --strict`
7. Pousser la branche et ouvrir une PR : la CI vérifie le build, puis la fusion sur `main` publie le site

## Utiliser le template

Le fichier `docs/_template.md` est un modèle polyvalent pour toutes les notes. Il contient :

- **Métadonnées** (frontmatter YAML) : titre, description (SEO et aperçus de partage), date, auteur, tags, difficulté, OS, statut
- **En-tête** : résumé et tableau récapitulatif
- **9 blocs modulaires** adaptés à chaque type de note :

| Bloc | Usage |
|------|-------|
| Contexte | Situation de départ, besoin, problème |
| Prérequis | Liste des prérequis |
| Procédure | Étapes pas-à-pas avec variantes OS |
| Problème / Solution | Erreur + message + résolution |
| Aide-mémoire | Tableau de commandes / actions |
| Checklist | Liste de vérification |
| Glossaire | Définition des termes techniques |
| Vérification | Commande de vérification + résultat attendu |
| Ressources | Liens utiles |

Chaque bloc est précédé d'un commentaire HTML (`<!-- BLOC: ... -->`) qui indique quand l'utiliser. Ces commentaires ne s'affichent pas dans le rendu final et sont retirés du HTML publié (plugin `minify`).
