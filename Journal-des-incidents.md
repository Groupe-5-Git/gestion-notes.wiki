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


## Règles de mise à jour

Tout nouvel incident réel doit être documenté avec :

- La date de l'incident.
- Une description précise du problème.
- Les éléments de diagnostic disponibles.
- La solution effectivement appliquée.
- Le résultat et le statut de résolution.
