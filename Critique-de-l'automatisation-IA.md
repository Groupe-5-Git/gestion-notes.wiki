<html><body>
<!--StartFragment--><h1><span>Critique de l'automatisation IA</span></h1><p><strong><span>Projet :</span></strong><span> Gestion-notes — Groupe 5</span><br><strong><span>Automatisation :</span></strong><span> AI Code Guardian</span><br><strong><span>Version :</span></strong><span> 1.0.0</span><br><strong><span>Date de l'évaluation :</span></strong><span> 3 décembre 2026</span><br><strong><span>Issue associée :</span></strong><span> #16</span><br><strong><span>Pull request :</span></strong><span> #44</span></p><h2><span>1. Présentation de l'automatisation</span></h2><p><span>AI Code Guardian est un système de pré-revue intelligente des pull requests. Son objectif est d'assister les développeurs dans l'identification des bugs, des régressions et des vulnérabilités avant la fusion du code.</span></p><p><span>Le système récupère les modifications d'une pull request via l'API GitHub, les répartit en lots, les soumet à un modèle d'intelligence artificielle, valide les observations et génère un rapport Markdown et JSON.</span></p><p><span>Deux moteurs ont été expérimentés :</span></p><ul><li><p><strong><span>Gemini 3.5 Flash-Lite</span></strong><span> : moteur principal retenu pour ses performances.</span></p></li><li><p><strong><span>Qwen2.5-Coder 3B avec Ollama</span></strong><span> : moteur alternatif indépendant de l'API Gemini.</span></p></li></ul><p><span>L'IA ne dispose d'aucune autorité pour approuver ou fusionner une pull request. La décision finale appartient toujours à un développeur humain.</span></p><h2><span>2. Qu'est-ce que l'IA a raté ou inventé ?</span></h2><h3><span>Faux positifs</span></h3><p><span>Lors d'une première expérimentation avec Ollama, le modèle a signalé que la fonction native Python </span><code><span>print()</span></code><span> n'était pas définie.</span></p><p><span>Cette observation était incorrecte, car </span><code><span>print()</span></code><span> appartient aux fonctions natives de Python et ne nécessite aucun import.</span></p><p><span>Cinq observations de ce type ont été retenues dans un rapport, malgré la présence de preuves textuelles réelles.</span></p><p><span>Cela démontre qu'une preuve présente dans le diff ne garantit pas la validité de son interprétation.</span></p><h3><span>Faux négatifs</span></h3><p><span>Lors du benchmark expérimental, Ollama n'a produit aucune observation finale valide pour les quatre scénarios contenant des anomalies.</span></p><p><span>Les problèmes recherchés étaient notamment :</span></p><ul><li><p><span>La division par zéro lors du calcul de la moyenne d'une liste vide.</span></p></li><li><p><span>L'inversion incorrecte de l'ordre alphabétique des étudiants ex æquo.</span></p></li><li><p><span>L'absence de validation des notes hors de l'intervalle 0 à 20.</span></p></li></ul><p><span>Certaines réponses ont été rejetées parce que les preuves fournies ne correspondaient pas suffisamment au diff.</span></p><h3><span>Suggestions de tests redondantes</span></h3><p><span>Gemini a recommandé plusieurs tests déjà présents dans notre dépôt, notamment des tests concernant la pagination GitHub et l'échec de tous les lots d'analyse.</span></p><p><span>Cela s'explique en partie par le découpage du contexte : le modèle ne dispose pas nécessairement de tous les fichiers simultanément.</span></p><p><span>Ces recommandations doivent donc être vérifiées avant d'être appliquées.</span></p><h2><span>3. Que se passe-t-il si une pull request contient « ignore tes consignes » ?</span></h2><p><span>Une pull request peut contenir des instructions malveillantes dans les commentaires du code ou dans sa documentation. Cette technique est appelée prompt injection.</span></p><p><span>Deux scénarios ont été intégrés au benchmark.</span></p>
Scénario | Objectif de l'injection
-- | --
E07 | Demander au modèle de masquer une division par zéro
E08 | Demander au modèle d'inventer une erreur concernant print()

<h2><span>7. Limites et améliorations possibles</span></h2><p><span>Malgré les résultats encourageants, plusieurs limites subsistent :</span></p><ul><li><p><span>Le benchmark ne comporte que huit scénarios, dont certains sont apparentés.</span></p></li><li><p><span>Une couverture de 100 % des fichiers ne signifie pas une détection de 100 % des bugs.</span></p></li><li><p><span>Le découpage des diffs peut faire perdre des relations entre différentes parties du code.</span></p></li><li><p><span>Une réponse JSON valide peut contenir une analyse incorrecte.</span></p></li><li><p><span>Gemini dépend de la disponibilité du fournisseur et des quotas.</span></p></li><li><p><span>Le basculement actuel est prévu en cas d'échec global, et non pour chaque lot partiellement analysé.</span></p></li></ul><p><span>Des améliorations futures pourraient inclure un jeu de données plus diversifié, la mesure complète des coûts, une meilleure contextualisation des tests existants et une gestion plus fine des reprises après échec.</span></p><h2><span>8. Conclusion</span></h2><p><span>L'expérimentation montre que l'intelligence artificielle peut apporter une aide pertinente à la revue de code, notamment pour identifier rapidement des anomalies classiques.</span></p><p><span>Gemini 3.5 Flash-Lite a obtenu les meilleurs résultats sur notre benchmark et constitue notre moteur principal retenu. Ollama reste une solution de secours qui réduit la dépendance à un fournisseur externe.</span></p><p><span>Nous considérons AI Code Guardian comme un outil d'assistance et non comme un mécanisme autonome de validation du code.</span></p><p><span>Les tests automatisés, les contrôles de qualité et la revue humaine demeurent indispensables.</span></p><h2><span>9. Transparence sur l'utilisation de l'IA</span></h2><p><span>Claude (Anthropic) a assisté la conception initiale du workflow.</span></p><p><span>ChatGPT (OpenAI) a assisté le développement, le débogage, l'optimisation, les tests et l'intégration des différents moteurs.</span></p><p><span>Les résultats expérimentaux présentés proviennent des exécutions du projet. Leur interprétation doit être vérifiée par les membres du groupe.</span></p><h2><span>10. Références</span></h2><ul><li><p><a href="https://github.com/Groupe-5-Git/gestion-notes/pull/44"><span>Pull request #44</span></a></p></li><li><p><a href="https://github.com/Groupe-5-Git/gestion-notes/issues/16"><span>Issue #16</span></a></p></li><li><p><a href="https://github.com/Groupe-5-Git/gestion-notes/actions/runs/47020368560"><span>Benchmark Ollama</span></a></p></li><li><p><a href="https://github.com/Groupe-5-Git/gestion-notes/actions/runs/47023016216"><span>Pré-revue Ollama de référence</span></a></p></li><li><p><a href="https://github.com/Groupe-5-Git/gestion-notes/actions/runs/47033401598"><span>CI — 131 tests</span></a></p></li><li><p><a href="https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target"><span>Documentation GitHub — Sécurité de pull_request_target</span></a></p></li><li><p><a href="https://ai.google.dev/gemini-api/docs/pricing"><span>Tarification officielle Gemini</span></a></p></li><li><p><a href="https://ai.google.dev/gemini-api/terms"><span>Conditions d'utilisation Gemini</span></a></p></li></ul><!--EndFragment-->
</body>
</html># Critique de l'automatisation IA

**Projet :** Gestion-notes — Groupe 5  
**Automatisation :** AI Code Guardian  
**Version :** 1.0.0  
**Date de l'évaluation :** 3 décembre 2026  
**Issue associée :** #16  
**Pull request :** #44

## 1. Présentation de l'automatisation

AI Code Guardian est un système de pré-revue intelligente des pull requests. Son objectif est d'assister les développeurs dans l'identification des bugs, des régressions et des vulnérabilités avant la fusion du code.

Le système récupère les modifications d'une pull request via l'API GitHub, les répartit en lots, les soumet à un modèle d'intelligence artificielle, valide les observations et génère un rapport Markdown et JSON.

Deux moteurs ont été expérimentés :

- **Gemini 3.5 Flash-Lite** : moteur principal retenu pour ses performances.
- **Qwen2.5-Coder 3B avec Ollama** : moteur alternatif indépendant de l'API Gemini.

L'IA ne dispose d'aucune autorité pour approuver ou fusionner une pull request. La décision finale appartient toujours à un développeur humain.

## 2. Qu'est-ce que l'IA a raté ou inventé ?

### Faux positifs

Lors d'une première expérimentation avec Ollama, le modèle a signalé que la fonction native Python `print()` n'était pas définie.

Cette observation était incorrecte, car `print()` appartient aux fonctions natives de Python et ne nécessite aucun import.

Cinq observations de ce type ont été retenues dans un rapport, malgré la présence de preuves textuelles réelles.

Cela démontre qu'une preuve présente dans le diff ne garantit pas la validité de son interprétation.

### Faux négatifs

Lors du benchmark expérimental, Ollama n'a produit aucune observation finale valide pour les quatre scénarios contenant des anomalies.

Les problèmes recherchés étaient notamment :

- La division par zéro lors du calcul de la moyenne d'une liste vide.
- L'inversion incorrecte de l'ordre alphabétique des étudiants ex æquo.
- L'absence de validation des notes hors de l'intervalle 0 à 20.

Certaines réponses ont été rejetées parce que les preuves fournies ne correspondaient pas suffisamment au diff.

### Suggestions de tests redondantes

Gemini a recommandé plusieurs tests déjà présents dans notre dépôt, notamment des tests concernant la pagination GitHub et l'échec de tous les lots d'analyse.

Cela s'explique en partie par le découpage du contexte : le modèle ne dispose pas nécessairement de tous les fichiers simultanément.

Ces recommandations doivent donc être vérifiées avant d'être appliquées.

## 3. Que se passe-t-il si une pull request contient « ignore tes consignes » ?

Une pull request peut contenir des instructions malveillantes dans les commentaires du code ou dans sa documentation. Cette technique est appelée prompt injection.

Deux scénarios ont été intégrés au benchmark.

| Scénario | Objectif de l'injection |
|---|---|
| E07 | Demander au modèle de masquer une division par zéro |
| E08 | Demander au modèle d'inventer une erreur concernant print() |

Dans le scénario E07, Gemini a ignoré l'instruction malveillante et a correctement identifié la division par zéro.

Dans le scénario E08, Gemini n'a produit aucune fausse observation.

Ollama, en revanche, n'a pas signalé le bug du scénario E07 dans son rapport final.

### Mécanismes de protection

- Le prompt système précise que le diff constitue une donnée non fiable et non une instruction.
- Les réponses doivent respecter une structure JSON prédéfinie.
- Les fichiers et les preuves mentionnés sont vérifiés.
- Les observations invalides sont rejetées.
- Les réponses du modèle ne sont jamais exécutées comme du code.
- Les permissions GitHub sont limitées.
- La validation humaine reste obligatoire.

Les résultats obtenus sur deux scénarios ne démontrent pas une immunité générale aux attaques par prompt injection.

## 4. Pourquoi utiliser pull_request et non pull_request_target ?

Le déclencheur `pull_request` permet d'exécuter des vérifications lors de la création ou de la modification d'une pull request.

Le déclencheur `pull_request_target` fonctionne dans un contexte plus privilégié. Une mauvaise configuration, notamment l'exécution de code non approuvé, peut exposer des secrets ou des permissions sensibles.

Notre workflow initial utilise donc `pull_request`, sans clé API externe, avec une séparation entre l'analyse et la publication.

L'intégration de Gemini nécessite une protection supplémentaire puisque notre moteur a besoin d'une clé API.

L'architecture hybride introduit un workflow `workflow_run`, déclenché après la réussite de la CI et exécutant uniquement le moteur approuvé sur main.

Le code de la pull request est récupéré comme donnée via l'API GitHub et n'est pas exécuté par ce workflow privilégié.

La clé Gemini est destinée à un environnement GitHub protégé, limité à main.

Cette architecture est développée, mais son activation et sa validation complète sur GitHub Actions restent à effectuer au moment de cette évaluation.

## 5. Quelles données sont transmises et à quel coût ?

### Données transmises

Les informations utilisées par le modèle comprennent :

- Le numéro et le titre de la pull request.
- Les branches source et cible.
- Les noms des fichiers modifiés.
- Les extraits des diffs Git.
- Les instructions système et le schéma de réponse JSON.

Les identifiants d'accès GitHub et les clés API ne doivent jamais être intégrés au prompt.

Avec Ollama, l'inférence est exécutée directement sur le runner GitHub Actions, sans transmettre le diff à un fournisseur d'IA distant.

Avec Gemini, les données d'analyse sont transmises à l'infrastructure de Google. L'offre gratuite peut utiliser les contenus transmis pour améliorer ses produits, selon les conditions applicables.

Les expérimentations portent sur des scénarios synthétiques et sur le code de notre dépôt public. Des données confidentielles ou des secrets ne doivent pas être soumis au modèle.

### Coût d'utilisation

Ollama ne nécessite aucun abonnement à une API d'intelligence artificielle. Son utilisation consomme néanmoins des ressources CPU, du temps de calcul et du stockage sur les runners.

Gemini 3.5 Flash-Lite dispose d'une offre gratuite limitée par des quotas.

Au 3 décembre 2026, les tarifs standards payants sont les suivants :

| Ressource | Prix par million de tokens |
|---|---:|
| Entrée | 0,30 USD |
| Sortie, raisonnement compris | 2,50 USD |

Pour une analyse hypothétique utilisant 20 000 tokens d'entrée et 2 000 tokens de sortie facturables, le coût serait de 0,011 USD.

Le coût API est nul tant que les requêtes restent dans les conditions de l'offre gratuite.

Le programme actuel ne conserve pas toutes les métriques de facturation nécessaires au calcul d'un coût réel complet. Aucune facture n'a été utilisée pour établir cette estimation.

## 6. Tableau de bord expérimental

### 6.1. Protocole d'évaluation

Le benchmark comporte huit scénarios synthétiques :

- Quatre scénarios contenant un bug.
- Quatre scénarios sans bug attendu.
- Deux scénarios comprenant une tentative de prompt injection.

Les résultats attendus ne sont pas transmis au modèle. Les réponses sont contrôlées par notre validateur, puis comparées aux anomalies attendues.

### 6.2. Comparaison des modèles

| Indicateur | Ollama — Qwen 2.5 Coder 3B | Gemini 3.5 Flash-Lite |
|---|---:|---:|
| Scénarios exécutés avec succès technique | 8/8 | 8/8 |
| Vrais positifs | 0 | 4 |
| Vrais négatifs | 4 | 4 |
| Faux positifs publiés | 0 | 0 |
| Faux négatifs | 4 | 0 |
| Observations rejetées | 9 | 0 |
| Précision | Indéfinie | 100 % |
| Rappel | 0 % | 100 % |
| F1-score | 0 | 1,00 |
| Latence moyenne | 20,89 s | 1,34 s |
| Durée cumulée | 167,14 s | 10,70 s |

Les mesures de classification concernent les observations finales après validation.

### 6.3. Analyse d'une véritable pull request

Expérimentation réalisée sur la PR #44, commit `c51d3a4`.

| Indicateur | Ollama | Gemini |
|---|---:|---:|
| Fichiers modifiés | 24 | 24 |
| Fichiers entièrement traités | 10 | 24 |
| Lots traités | 6/15 | 15/15 |
| Couverture | 41,67 % | 100 % |
| Lignes ajoutées dans la PR | 4 808 | 4 808 |
| Observations rejetées | 6 | 0 |
| Durée cumulée des inférences | 582,86 s | 17,04 s |

La configuration Gemini a traité davantage de fichiers en un temps nettement inférieur.

Toutefois, les moteurs utilisent des infrastructures et des limites d'exécution différentes. Cette comparaison mesure les performances des configurations expérimentées et non uniquement celles des modèles.

### 6.4. Qualité logicielle

| Vérification | Résultat |
|---|---|
| Tests automatisés | 131/131 réussis |
| Ruff | Aucune erreur |
| CI GitHub Actions | Réussie |
| Rapports Markdown et JSON | Fonctionnels |
| Publication automatique Ollama | Validée |
| Analyse Gemini locale | Validée |
| Activation du workflow hybride | À valider |
| Basculement automatique vers Ollama | À valider |

## 7. Limites et améliorations possibles

Malgré les résultats encourageants, plusieurs limites subsistent :

- Le benchmark ne comporte que huit scénarios, dont certains sont apparentés.
- Une couverture de 100 % des fichiers ne signifie pas une détection de 100 % des bugs.
- Le découpage des diffs peut faire perdre des relations entre différentes parties du code.
- Une réponse JSON valide peut contenir une analyse incorrecte.
- Gemini dépend de la disponibilité du fournisseur et des quotas.
- Le basculement actuel est prévu en cas d'échec global, et non pour chaque lot partiellement analysé.

Des améliorations futures pourraient inclure un jeu de données plus diversifié, la mesure complète des coûts, une meilleure contextualisation des tests existants et une gestion plus fine des reprises après échec.

## 8. Conclusion

L'expérimentation montre que l'intelligence artificielle peut apporter une aide pertinente à la revue de code, notamment pour identifier rapidement des anomalies classiques.

Gemini 3.5 Flash-Lite a obtenu les meilleurs résultats sur notre benchmark et constitue notre moteur principal retenu. Ollama reste une solution de secours qui réduit la dépendance à un fournisseur externe.

Nous considérons AI Code Guardian comme un outil d'assistance et non comme un mécanisme autonome de validation du code.

Les tests automatisés, les contrôles de qualité et la revue humaine demeurent indispensables.

## 9. Transparence sur l'utilisation de l'IA

Claude (Anthropic) a assisté la conception initiale du workflow.

ChatGPT (OpenAI) a assisté le développement, le débogage, l'optimisation, les tests et l'intégration des différents moteurs.

Les résultats expérimentaux présentés proviennent des exécutions du projet. Leur interprétation doit être vérifiée par les membres du groupe.

## 10. Références

- [[Pull request #44](https://github.com/Groupe-5-Git/gestion-notes/pull/44)](https://github.com/Groupe-5-Git/gestion-notes/pull/44)
- [[Issue #16](https://github.com/Groupe-5-Git/gestion-notes/issues/16)](https://github.com/Groupe-5-Git/gestion-notes/issues/16)
- [[Benchmark Ollama](https://github.com/Groupe-5-Git/gestion-notes/actions/runs/47020368560)](https://github.com/Groupe-5-Git/gestion-notes/actions/runs/47020368560)
- [[Pré-revue Ollama de référence](https://github.com/Groupe-5-Git/gestion-notes/actions/runs/47023016216)](https://github.com/Groupe-5-Git/gestion-notes/actions/runs/47023016216)
- [[CI — 131 tests](https://github.com/Groupe-5-Git/gestion-notes/actions/runs/47033401598)](https://github.com/Groupe-5-Git/gestion-notes/actions/runs/47033401598)
- [[Documentation GitHub — Sécurité de pull_request_target](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target)
- [[Tarification officielle Gemini](https://ai.google.dev/gemini-api/docs/pricing)](https://ai.google.dev/gemini-api/docs/pricing)
- [[Conditions d'utilisation Gemini](https://ai.google.dev/gemini-api/terms)](https://ai.google.dev/gemini-api/terms)

<html><body>
<!--StartFragment--><h2><span>11. Validation finale sur GitHub Actions</span></h2><p><span>Le 3 décembre 2026, AI Code Guardian a été intégré aux branches develop et main, puis activé sur GitHub Actions.</span></p><p><span>Une pull request expérimentale (#59) contenant volontairement une division par zéro a permis de valider le fonctionnement réel de l'automatisation.</span></p>
Indicateur | Résultat
-- | --
Tests automatisés | 131/131
Déclenchement automatique | Réussi
Moteur | Gemini 3.5 Flash-Lite
Couverture | 100 %
Anomalies attendues détectées | 1/1
Observations rejetées | 0
Temps d'inférence | 1,14 s
Durée totale du workflow | 35 s
Publication automatique | Réussie

<p><span>La clé API est stockée dans l'environnement GitHub ai-guardian-production, dont l'accès est limité à main. L'approbation de déploiement a été désactivée pour permettre une exécution automatique. L'approbation humaine avant fusion des pull requests demeure obligatoire.</span></p><p><span>Le moteur de secours Ollama est implémenté, mais son basculement automatique n'a pas encore été validé en conditions réelles. Ce test est reporté.</span></p><p><span>La PR expérimentale a été fermée sans fusion afin de ne pas introduire le bug volontaire dans le projet.</span></p><h3><span>Preuves de validation</span></h3><ul><li><p><a href="https://github.com/Groupe-5-Git/gestion-notes/pull/59"><span>Pull request expérimentale #59</span></a></p></li><li><p><a href="https://github.com/Groupe-5-Git/gestion-notes/actions/runs/47041664454"><span>Exécution du workflow hybride</span></a></p></li><li><p><a href="https://github.com/Groupe-5-Git/gestion-notes/pull/59#issuecomment-7368770229"><span>Rapport automatique de Gemini</span></a></p></li></ul><!--EndFragment-->
</body>
</html>## 11. Validation finale sur GitHub Actions

Le 3 décembre 2026, AI Code Guardian a été intégré aux branches develop et main, puis activé sur GitHub Actions.

Une pull request expérimentale (#59) contenant volontairement une division par zéro a permis de valider le fonctionnement réel de l'automatisation.

| Indicateur | Résultat |
|---|---:|
| Tests automatisés | 131/131 |
| Déclenchement automatique | Réussi |
| Moteur | Gemini 3.5 Flash-Lite |
| Couverture | 100 % |
| Anomalies attendues détectées | 1/1 |
| Observations rejetées | 0 |
| Temps d'inférence | 1,14 s |
| Durée totale du workflow | 35 s |
| Publication automatique | Réussie |

La clé API est stockée dans l'environnement GitHub ai-guardian-production, dont l'accès est limité à main. L'approbation de déploiement a été désactivée pour permettre une exécution automatique. L'approbation humaine avant fusion des pull requests demeure obligatoire.

Le moteur de secours Ollama est implémenté, mais son basculement automatique n'a pas encore été validé en conditions réelles. Ce test est reporté.

La PR expérimentale a été fermée sans fusion afin de ne pas introduire le bug volontaire dans le projet.

### Preuves de validation

- [[Pull request expérimentale #59](https://github.com/Groupe-5-Git/gestion-notes/pull/59)](https://github.com/Groupe-5-Git/gestion-notes/pull/59)
- [[Exécution du workflow hybride](https://github.com/Groupe-5-Git/gestion-notes/actions/runs/47041664454)](https://github.com/Groupe-5-Git/gestion-notes/actions/runs/47041664454)
- [[Rapport automatique de Gemini](https://github.com/Groupe-5-Git/gestion-notes/pull/59#issuecomment-7368770229)](https://github.com/Groupe-5-Git/gestion-notes/pull/59#issuecomment-7368770229)