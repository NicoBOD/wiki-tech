# AGENTS.md — Contrat de développement de `wiki-tech`

> **Source unique de vérité** pour tous les agents IA (`Architecte`, `Codeur`, `Relecteur`) et les humains intervenant sur `NicoBOD/wiki-tech` (wiki public `https://wiki.bodaine.fr`).
>
> **Règles d'or :**
> 1. **Toujours en français** : contenus du wiki, commits, descriptions de PR et commentaires de revue.
> 2. **Mode 100 % non-interactif** : toute commande ci-dessous tourne sans prompt humain ni mode `watch`.
> 3. **Dépôt 100 % PUBLIC — Zéro secret, zéro donnée privée :** ne jamais inclure d'IP privée réelle de production non anonymisée, de clé, de mot de passe ou de détail client.

---

## 1. Vue d'ensemble & Stack technique

* **Description :** Wiki technique public de dépannage, cours et TP (`https://wiki.bodaine.fr`), généré avec **MkDocs Material**.
* **Branche principale :** `main` — **tout push/fusion sur `main` déclenche `.github/workflows/deploy.yml` et publie automatiquement sur `wiki.bodaine.fr` (`gh-pages`) sans validation supplémentaire**. Toujours travailler sur une branche et valider avec `mkdocs build --strict`.
* **Stack :** Python 3.12+ + MkDocs Material (`mkdocs.yml`, `requirements.txt`, `hooks/`, `overrides/`).
* **CI :** `.github/workflows/ci.yml` (`mkdocs build --strict` sur PR), `deploy.yml` (publication au merge sur `main`), `linkcheck.yml` (vérification hebdomadaire des liens externes via `lychee`).

---

## 2. Cartographie du dépôt

```text
.
├── docs/                     # Pages Markdown, cours/TP et images
├── hooks/                    # Hooks Python MkDocs [PROTÉGÉ]
├── overrides/                # Surcharges de thème Material [PROTÉGÉ]
├── mkdocs.yml                # Configuration & navigation MkDocs
├── requirements.txt          # Dépendances Python épinglées [PROTÉGÉ]
├── .github/workflows/        # Pipelines CI/CD [PROTÉGÉ]
└── AGENTS.md                 # Ce fichier [PROTÉGÉ]
```

* **Dossiers générés (NE PAS commiter) :** `site/`, `.cache/`, `hooks/__pycache__/`.

---

## 3. Commandes canoniques (Non-interactives & Locales d'abord)

> **Économie de minutes GitHub Actions :** exécuter **`mkdocs build --strict` en local** avant tout `git push`.

| Étape | Commande exacte | Notes |
|---|---|---|
| **Environnement Python** | `python3 -m venv .venv && .venv/bin/pip install -q -r requirements.txt` | Réutiliser `.venv` si déjà présent |
| **Build strict (validation complète)** | `.venv/bin/mkdocs build --strict` | Échoue sur tout lien interne cassé, référence manquante ou avertissement MkDocs — obligatoire avant tout push |

---

## 4. Vérification visuelle autonome (Playwright MCP)

* **Quand l'exécuter :** lors de modifications d'overrides/CSS, de schémas SVG, de navigation `mkdocs.yml` ou de nouvelles pages riches (tableaux, Mermaid, carrousels).
* **Serveur local éphémère après `mkdocs build --strict` (port libre, ex. `18087`) :**
  ```bash
  python3 -m http.server 18087 --directory site --bind 127.0.0.1 >/dev/null 2>&1 &
  SRV_PID=$!
  trap "kill $SRV_PID 2>/dev/null || true" EXIT
  ```
* **Contrôles via `playwright-mcp` :** pages modifiées en desktop (`1440px`) et mobile (`390px`), `0` erreur console, images/SVG bien rendus, sommaire propre.
* **Nettoyage impératif :** arrêter le serveur HTTP éphémère (`kill $SRV_PID`) dès la vérification terminée.

---

## 5. Conventions, Garde-fous & Rôles Multica

* **Fichiers protégés (modification interdite sans autorisation explicite dans la spec) :** `.github/workflows/*`, `hooks/*`, `overrides/*`, `requirements.txt`, `AGENTS.md`.
* **Anti-contournement :** ne jamais retirer `--strict` ni ignorer des liens cassés pour faire passer le build.
* **Git & PR :**
  * Worktree isolé, branche `feat/<ticket-id>-<slug>` ou `fix/<ticket-id>-<slug>`, jamais de push direct sur `main` ni sur `gh-pages`, jamais de `git push --force` (`--force-with-lease` uniquement après rebase).
  * Commits *Conventional Commits* en français ; inclure `Closes <TICKET-ID>`.
* **Issues GitHub :** un agent qui crée une issue (`gh issue create`, API) suit le formulaire de son type dans `.github/ISSUE_TEMPLATE/` (`bug.yml`, `evolution.yml` ou `entretien.yml`) : mêmes étiquettes (`labels`), et chaque rubrique obligatoire sous un titre `### <label exact>`. Pour une liste, recopier une des options telle quelle. Une rubrique dont l'information manque reste vide : l'import Multica marque alors le ticket `a-completer`.
* **Rôles Multica :**
  * **`Architecte` (Spec) :** lit `AGENTS.md` + `mkdocs.yml`, vérifie la structure de navigation et les liens internes, rédige la spec sans modifier de fichiers.
  * **`Codeur` (Build) :** rédige/édite en worktree isolé, valide `.venv/bin/mkdocs build --strict` + `playwright-mcp` si rendu visuel impacté (max 5 essais sinon `Blocked`), ouvre la PR. Ne fusionne jamais.
  * **`Relecteur` (Code Review & Merge auto) :** aucun commit de code, vérifie CI `ci.yml` verte, absence de fuite d'info privée et qualité éditoriale, publie `[Review #N/3]`. Si `≥ 1 [Blocker]` et `N < 3` → `Build` ; si `N >= 3` → `Blocked` ; si `0 [Blocker]` et CI verte → `gh pr merge --squash --delete-branch` (publication auto `wiki.bodaine.fr` + webhook GitHub → `Done`).

---

## 6. Pièges connus (*Gotchas*)

* **Build `--strict` sensible aux ancres et chemins :** tout lien relatif vers une image ou une autre page doit pointer vers un chemin existant sous `docs/`.
* **Historique Git (`git-revision-date-localized`) :** le plugin de dates de révision repose sur l'historique Git ; ne pas casser la chronologie avec des `--force` sur `main`.
* **Plugin `social` / `optimize` :** nécessite parfois `libcairo2-dev` / `pngquant` en local ; si un plugin d'image bloque sur un runner minimal, tester avec `MKDOCS_DISABLE_SOCIAL` ou vérifier les dépendances système avant de basculer en `Blocked`.
