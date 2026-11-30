# Conventions de l'équipe

Cette page présente les règles communes adoptées par l'équipe pour organiser le développement du projet Gestion-notes.

## Organisation Git

- La branche main contient les versions stables du projet.
- La branche develop sert à intégrer les nouvelles fonctionnalités.
- Chaque nouvelle fonctionnalité est développée dans une branche dédiée.

## Convention de nommage des branches

Les branches suivent cette structure :

```text
feature/<numero>-<description>
```

Exemple :

```text
feature/15-github-wiki
```

## Pull Requests

- Chaque fonctionnalité doit être proposée par une Pull Request.
- Les Pull Requests ciblent la branche develop, sauf procédure particulière de release ou de correction.
- Un autre membre de l'équipe doit effectuer une revue avant la fusion.
- Les commits directs sur main et develop sont interdits.

## Convention des messages de commit

L'équipe utilise Conventional Commits.

Exemples :

```text
feat: add student ranking
fix: correct average calculation
docs: update project wiki
test: add statistics tests
ci: configure GitHub Actions
```

## Qualité du code

- Les tests automatisés doivent être exécutés avant la fusion.
- Ruff est utilisé pour vérifier la qualité du code.
- Les modifications doivent être documentées lorsque cela est nécessaire.

## Collaboration

Chaque membre doit communiquer sur les modifications réalisées et participer aux revues de code.
