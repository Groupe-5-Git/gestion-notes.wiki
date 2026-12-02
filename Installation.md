# Installation – Gestion-notes

Cette page présente les étapes nécessaires pour installer et préparer l'environnement du projet Gestion-notes.

## Prérequis

- Python 3.10 ou une version supérieure.
- Git.
- pip, le gestionnaire de paquets Python.

## Récupération du projet

Clonez le dépôt GitHub :

```bash
git clone https://github.com/Groupe-5-Git/gestion-notes.git
```

Accédez au dossier du projet :

```bash
cd gestion-notes
```

## Création de l'environnement virtuel

Sous Windows :

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

## Installation des dépendances

```bash
python -m pip install -e ".[dev]"
```

## Exécution des tests

```bash
python -m pytest
```

## Vérification de la qualité du code

```bash
ruff check .
```
