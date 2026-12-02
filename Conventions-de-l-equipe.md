# Conventions de l'équipe

Cette page présente les règles communes adoptées par l'équipe pour organiser le développement du projet Gestion-notes.

## Organisation Git

- La branche main contient les versions stables du projet.
- La branche develop sert à intégrer les nouvelles fonctionnalités.
- Chaque nouvelle fonctionnalité est développée dans une branche dédiée.

## Convention de nommage des branches

Les branches suivent les conventions suivantes :

- `feature/<numero>-<sujet>` : nouvelle fonctionnalité.
- `fix/<numero>-<sujet>` : correction d'un bug.
- `docs/<numero>-<sujet>` : documentation.
- `release/<version>` : préparation d'une version.
- `hotfix/<version>` : correction d'un bug en production.

Exemple : `feature/15-github-wiki`

Les branches `main` et `develop` sont protégées. Les push directs, les force-push et leur suppression sont interdits.


## Pull Requests

- Chaque fonctionnalité doit être proposée par une Pull Request.
- Les Pull Requests ciblent la branche develop, sauf procédure particulière de release ou de correction.
- Un autre membre de l'équipe doit effectuer une revue avant la fusion.
- Les commits directs sur main et develop sont interdits.
- Effectuer un `git rebase -i develop` avant la revue des branches de fonctionnalité ou de correction.
- Associer chaque Pull Request à son issue avec `Closes #numero`.
- Obtenir au moins une approbation accompagnée d'une revue argumentée.
- Attendre la réussite de la CI obligatoire avant la fusion.
- Résoudre les éventuels conflits avant la fusion.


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

## Hooks Git

Le projet utilise des hooks Git pour automatiser certaines vérifications avant les commits.

### Hook `pre-commit`

Le hook `pre-commit` vérifie les fichiers préparés pour le commit :

- Refuse l'ajout d'un fichier `.env`.
- Refuse les fichiers dépassant 5 Mo.
- Recherche la présence de clés privées dans les fichiers concernés.

### Hook `commit-msg`

Le hook `commit-msg` vérifie que les messages de commit respectent la convention Conventional Commits.

Exemples de messages acceptés :

```text
feat(notes): ajout du classement
fix(calcul): correction de la moyenne
docs(wiki): mise à jour du wiki
```

Les messages ne respectant pas le format attendu sont rejetés.

### Activation des hooks Git

Chaque membre doit activer les hooks dans son dépôt local :

```bash
git config core.hooksPath .githooks
```

Pour vérifier leur activation :

```bash
git config --get core.hooksPath
```

Résultat attendu : `.githooks`.

Le fichier `.gitattributes` impose les fins de ligne Unix pour les scripts des hooks, notamment sous Windows.

La CI vérifie également les messages de commit afin de garantir le respect des conventions même lorsque les hooks locaux sont contournés.


### Objectif

Ces hooks permettent de renforcer la sécurité du dépôt et de maintenir un historique Git cohérent.
