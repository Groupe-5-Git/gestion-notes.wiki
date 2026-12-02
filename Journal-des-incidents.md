# Journal des incidents

Cette page recense les incidents réellement rencontrés pendant le développement et la publication de Gestion-notes.

## Incident 1 – Échec du déploiement GitHub Pages

**Date :** 1er décembre 2026

**Problème :** Le workflow GitHub Actions de déploiement du site a échoué à l'étape de publication. Les journaux indiquaient que l'artefact `github-pages` était introuvable, alors que l'étape de téléversement de l'artefact avait réussi.

**Diagnostic :** Consultation des journaux d'exécution dans l'onglet Actions du dépôt GitHub. L'artefact `github-pages.zip` avait bien été créé et téléversé.

**Solution appliquée :** Relance complète du workflow GitHub Actions.

**Résultat :** Le workflow a terminé avec succès après cette relance. Le déploiement est passé au vert.

**Statut :** Résolu. La cause technique initiale exacte n'a pas été formellement identifiée.

## Incident 2 – Refus des véritables commits de fusion

**Date :** 2 décembre 2026

**Référence :** [Issue #41](https://github.com/Groupe-5-Git/gestion-notes/issues/41)

**Problème :** Le hook `commit-msg` refusait les messages générés automatiquement par Git lors des fusions, car ces messages ne respectaient pas le format Conventional Commits.

**Diagnostic :** Le problème a été reproduit localement sur des branches temporaires avec une véritable opération de fusion.

Commandes utilisées pour le diagnostic :

```bash
git merge --no-ff --no-edit test/41-hook-source
git status
git rev-parse --verify MERGE_HEAD
```

La présence de `MERGE_HEAD` permet de distinguer une véritable fusion d'un commit ordinaire.

**Solution appliquée :** Modification du hook `.githooks/commit-msg` afin d'autoriser les véritables commits de fusion tout en conservant la validation des commits ordinaires.

La correction a été réalisée dans la branche :

```text
fix/41-hook-merge
```

**Validation :**

- Message Conventional Commits valide accepté.
- Message de commit invalide refusé.
- Faux message de fusion refusé.
- Véritable commit de fusion accepté.
- Présence des deux parents du commit de fusion vérifiée.
- Blocage des fichiers `.env` vérifié.
- Détection des clés privées fictives vérifiée.
- Blocage des fichiers dépassant 5 Mo vérifié.
- 29 tests Pytest réussis.
- Aucune erreur Ruff.

**Pull Request :** [PR #47](https://github.com/Groupe-5-Git/gestion-notes/pull/47)

**Résultat :** La correction a été approuvée et fusionnée dans `develop`.

**Statut :** Résolu.

**Nature de l'incident :** Incident de développement lié aux hooks Git. Il ne constitue pas un hotfix de production.

## Incident 3 — Acceptation de notes invalides en production

### Identification

- **Date :** 2–3 décembre 2026
- **Responsable :** FDD-io
- **Version concernée :** v1.0.0
- **Type :** bug fonctionnel
- **Statut technique :** résolu
- **Issue :** [#50](https://github.com/Groupe-5-Git/gestion-notes/issues/50)
- **Origine :** incident découvert lors des vérifications internes de la branche main.

### Constat

Le programme acceptait des notes négatives ou supérieures à 20 lors de la lecture des fichiers CSV.

Le fichier suivant a permis de reproduire le problème :

```csv
Abena;15
Bella;25
Carine;-5
Daouda;20
```

Le programme classait Bella première avec une note de 25/20 et acceptait une note de -5/20 pour Carine.

Les statistiques obtenues étaient incorrectes :

- Moyenne : 13,75.
- Médiane : 17,50.
- Écart : 30,00.
- Taux de réussite : 75 %.

### Cause

La fonction lire_csv() convertissait les notes en nombres décimaux sans vérifier leur appartenance à l'intervalle [0, 20].

### Commandes et procédure de résolution

Création de la branche de correction depuis main :

```bash
git switch main
git pull --ff-only origin main
git switch -c hotfix/1.0.1
```

Des tests de régression ont été ajoutés pour reproduire le bug avant correction.

```bash
python -m pytest tests/test_lecture.py -v
```

Résultat initial : 4 tests en échec et 2 tests réussis.

La correction a consisté à :

- Contrôler chaque note lors de la lecture du CSV.
- Déclencher une exception ValueError en présence d'une note invalide.
- Gérer proprement cette exception dans le CLI.
- Retourner un code de sortie 2 sans produire de statistiques incorrectes.
- Ajouter six tests de régression.
- Mettre à jour la version vers 1.0.1.

```bash
python -m pytest -q
ruff check .
```

Résultat : 35 tests réussis et aucune erreur Ruff.

### Commits de correction

- `2f2c6dc` — fix(lecture): refuser les notes hors de 0 a 20
- `7161c12` — chore(release): preparer la version 1.0.1

### Intégration et publication

Le correctif a été intégré dans main par la [PR #51](https://github.com/Groupe-5-Git/gestion-notes/pull/51), après approbation de Yann879 et validation de la CI.

Commit de fusion : `389a52b`.

Publication du tag annoté :

```bash
git switch main
git pull --ff-only origin main
git tag -a v1.0.1 -m "Version 1.0.1 - Correction des notes invalides"
git push origin v1.0.1
```

Le workflow Release a publié automatiquement les packages Python.

- [Release v1.0.1](https://github.com/Groupe-5-Git/gestion-notes/releases/tag/v1.0.1)
- [Workflow Release](https://github.com/Groupe-5-Git/gestion-notes/actions/runs/46991484161)
- [Workflow GitHub Pages](https://github.com/Groupe-5-Git/gestion-notes/actions/runs/46990441550)

Le correctif a ensuite été reporté dans develop par la [PR #52](https://github.com/Groupe-5-Git/gestion-notes/pull/52).

Commit de fusion : `a302aa7`.

### Validation finale

- [x] Bug reproduit avant correction.
- [x] Notes invalides refusées.
- [x] Valeurs limites 0 et 20 acceptées.
- [x] Message d'erreur explicite.
- [x] 35 tests réussis.
- [x] Ruff sans erreur.
- [x] Revue argumentée et CI validées.
- [x] Release v1.0.1 publiée.
- [x] GitHub Pages déployé.
- [x] Contenu de main et develop identique.
- [x] Issue #50 fermée.

### Mesure préventive

Les tests automatisés de lecture et du CLI permettent désormais de détecter toute régression concernant les notes hors limites avant la fusion d'une Pull Request.

## Règles de mise à jour

Tout nouvel incident réel doit être documenté avec :

- La date de l'incident.
- Une description précise du problème.
- Les éléments de diagnostic disponibles.
- La solution effectivement appliquée.
- Le résultat et le statut de résolution.
