# Journal des incidents

Cette page recense les principaux problèmes rencontrés pendant le développement de Gestion-notes ainsi que les solutions apportées.

## Incident 1 – Problème d'installation des dépendances

**Problème :** Certaines dépendances Python peuvent être absentes lors de la préparation de l'environnement.

**Solution :** Installer les dépendances de développement avec la commande :

```bash
python -m pip install -e ".[dev]"
```

## Incident 2 – Échec des tests automatisés

**Problème :** Des tests peuvent échouer après une modification du code.

**Solution :** Consulter les messages d'erreur, corriger le code concerné et relancer les tests avec :

```bash
python -m pytest
```

## Incident 3 – Erreurs de qualité du code

**Problème :** Ruff peut signaler des erreurs ou des problèmes de style.

**Solution :** Examiner les avertissements et corriger les éléments signalés avec :

```bash
ruff check .
```

## Incident 4 – Échec d'une GitHub Action

**Problème :** Un workflow GitHub Actions peut échouer pendant les tests ou le déploiement.

**Solution :** Consulter les journaux d'exécution dans l'onglet Actions du dépôt GitHub, identifier l'étape en erreur et corriger le problème.

## Mise à jour du journal

Tout nouvel incident important doit être documenté avec :

- La date de l'incident.
- Une description du problème.
- La cause identifiée, si elle est connue.
- La solution appliquée.
- Le statut de résolution.
