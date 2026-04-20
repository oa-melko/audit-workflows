# audit-workflows

Workflow GitHub Actions réutilisable qui audite automatiquement un repo : README, LICENSE, dépendances, tests, lint, secrets. Adapte les checks selon le stack détecté (Python / JS / mixte).

Sur chaque push/PR, un résumé est affiché dans l'onglet Actions ET un email HTML est envoyé avec les résultats.

## Brancher un projet à l'audit

Dans le repo client, créer `.github/workflows/audit.yml` :

```yaml
name: Audit
on: [push, pull_request]
jobs:
  audit:
    uses: oa-melko/audit-workflows/.github/workflows/audit.yml@main
    secrets: inherit
```

## Prérequis côté repo client

Ajouter ces 2 secrets dans **Settings → Secrets and variables → Actions** :

- `MAIL_USERNAME` : email expéditeur Gmail
- `MAIL_PASSWORD` : App Password Gmail (pas le mot de passe normal)

Les secrets ne sont pas partagés entre repos sur un compte GitHub personnel — il faut les ajouter à chaque projet client.

## Checks effectués

**Universels** (tous les projets) :
- README.md (présence, taille, sections install/usage)
- LICENSE
- .gitignore
- Scan de secrets (gitleaks)

**Si Python détecté** (`requirements.txt`, `pyproject.toml`, `setup.py`) :
- Installation des dépendances
- `pip check` (conflits)
- Imports vs requirements (détection packages manquants via pipreqs)
- `ruff check` (lint)
- `pytest` si dossier `tests/` présent

**Si JS détecté** (`package.json`) :
- Validité JSON
- `npm ci` / `npm install`
- `npm audit` (vulnérabilités high/critical)
- `npm test` si script défini
- `npm run lint` si script défini

## Sortie

1. **Summary GitHub** dans l'onglet Actions du repo client
2. **Email HTML** envoyé à `Oamek@melko-energie.com` (à chaque run)
3. **Exit code** : rouge si au moins 1 ❌, vert sinon

## Modifier l'audit

Éditer `.github/workflows/audit.yml` dans ce repo. Tous les repos clients prennent automatiquement la nouvelle version à leur prochain push (tant qu'ils pointent sur `@main`).
