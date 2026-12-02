# Journal des incidents

Cette page recense les incidents réellement rencontrés pendant le développement et la publication de Gestion-notes.

## Incident 1 – Échec du déploiement GitHub Pages

**Date :** 1er décembre 2026

**Problème :** Le workflow GitHub Actions de déploiement du site a échoué à l'étape de publication. Les journaux indiquaient que l'artefact `github-pages` était introuvable, alors que l'étape de téléversement de l'artefact avait réussi.

**Diagnostic :** Consultation des journaux d'exécution dans l'onglet Actions du dépôt GitHub. L'artefact `github-pages.zip` avait bien été créé et téléversé.

**Solution appliquée :** Relance complète du workflow GitHub Actions.

**Résultat :** Le workflow a terminé avec succès après cette relance. Le déploiement est passé au vert.

**Statut :** Résolu. La cause technique initiale exacte n'a pas été formellement identifiée.

## Règles de mise à jour

Tout nouvel incident réel doit être documenté avec :

- La date de l'incident.
- Une description précise du problème.
- Les éléments de diagnostic disponibles.
- La solution effectivement appliquée.
- Le résultat et le statut de résolution.
