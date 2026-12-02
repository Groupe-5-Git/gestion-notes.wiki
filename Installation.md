# Installation – Gestion-notes

Cette page présente les étapes nécessaires pour installer, préparer et utiliser Gestion-notes.

## Prérequis

- Python 3.10 ou une version supérieure.
- Git.
- pip, le gestionnaire de paquets Python.

## Récupération du projet

```bash
git clone https://github.com/Groupe-5-Git/gestion-notes.git
cd gestion-notes
```

## Création de l'environnement virtuel

### Windows (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

### Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### macOS

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## Installation des dépendances

Sur tous les systèmes :

```bash
python -m pip install -e ".[dev]"
```

## Utilisation

Pour afficher les résultats à partir du fichier CSV d'exemple :

```bash
python -m gestion_notes donnees/exemple.csv
```

Pour exporter le classement en CSV :

```bash
python -m gestion_notes donnees/exemple.csv --export classement.csv
```
## Exécution des tests

```bash
python -m pytest
```

## Vérification de la qualité du code

```bash
ruff check .
```
