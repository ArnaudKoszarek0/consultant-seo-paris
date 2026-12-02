---
title: "API Search Analytics : filtres multi-pays et piège du CTR"
description: "Les filtres multi-pays et appareils simplifient les extractions Search Console. Voici comment vérifier les totaux et éviter un CTR de groupe erroné."
date: "2026-12-02"
tags: ["seo", "actualite"]
---

Dans la veille SEO de ce **2 décembre 2026**, une nouveauté technique mérite mieux qu'une ligne dans un récapitulatif : les filtres multi-pays et multi-appareils de l'API Search Analytics. Soyons précis sur la date. Google les a annoncés le **16 novembre**, pas ce matin. Ils permettent de demander un ensemble de marchés dans un même appel, au lieu de reconstruire systématiquement ce périmètre après extraction. [Annonce officielle](https://developers.google.com/search/blog/2026/11/search-analytics-api-update).

Mon angle est simple : avant de remplacer vos extractions existantes, vérifiez ce que votre nouveau total représente. Un appel plus court ne garantit pas un meilleur reporting.

## Filtrer plusieurs pays sans fabriquer une intersection impossible

Le nouveau champ `filterLists` accepte plusieurs valeurs pour une même dimension. Une ligne correspond si elle satisfait l'une des valeurs proposées. Pour les pays, Google attend des codes à trois lettres ; pour les appareils, les valeurs documentées sont `DESKTOP`, `MOBILE` et `TABLET`. [Référence API](https://developers.google.com/webmaster-tools/v1/searchanalytics/query).

Prenons un cas de travail fictif : une boutique veut suivre la France, la Belgique et la Suisse sur mobile et tablette. La sélection devient « FRA ou BEL ou CHE », croisée avec « MOBILE ou TABLET ». Le périmètre comprend donc **six combinaisons** possibles.

Je conserverais ce périmètre dans un fichier versionné, avec un nom explicite : `fr-bel-ch-mobile-tablette`. Pas « Europe ». Cette étiquette serait commode, mais fausse. Le jour où quelqu'un ajoutera l'Allemagne, vous devrez pouvoir retrouver exactement quand et pourquoi le périmètre a changé.

## Le piège : confondre sélection et ventilation

L'API distingue les filtres, qui sélectionnent les données, des dimensions, qui organisent les lignes retournées. Sélectionner trois pays ne demande donc pas automatiquement trois lignes distinctes. La documentation décrit séparément ces deux paramètres. [Fonctionnement des dimensions](https://developers.google.com/webmaster-tools/v1/searchanalytics/query).

Pour la recette, je recommande deux extractions sur une période terminée de sept jours. La première fournit le total du groupe. La seconde garde le détail par pays et appareil. Même propriété, mêmes dates, même type de recherche, même mode d'agrégation.

Pourquoi cette double lecture ? Parce que je veux pouvoir expliquer un résultat, pas seulement l'afficher. Si le mobile français représente presque toute la hausse, le titre « progression sur trois marchés » serait une interprétation abusive. Le détail doit rester consultable derrière le chiffre présenté à la direction.

## Un CTR de groupe ne se calcule pas à la moyenne simple

Voici un exemple inventé, volontairement petit. Un segment produit 100 clics pour 1 000 impressions : son CTR est de 10 %. Un autre produit 90 clics pour 9 000 impressions : son CTR est de 1 %.

La moyenne des deux pourcentages donne 5,5 %. Elle raconte n'importe quoi sur l'ensemble. Le calcul pertinent est **190 clics divisés par 10 000 impressions, soit 1,9 %**.

Je demanderais au développeur du tableau de bord un test automatisé avec ces quatre nombres. C'est peu spectaculaire. C'est aussi une façon directe d'empêcher qu'une simplification des appels API introduise une erreur de calcul dans tous les rapports clients.

## Deux contrôles avant de basculer les scripts

Google interdit de filtrer une même dimension simultanément dans `filters` et `filterLists`. Autre limite à garder en tête : l'API ne garantit pas de restituer toutes les lignes détaillées, mais les principales. Un export volumineux ne devient pas exhaustif grâce au nouveau filtre. [Contraintes officielles](https://developers.google.com/webmaster-tools/v1/searchanalytics/query).

Ma proposition : faire tourner ancien et nouveau traitements en parallèle sur un petit périmètre. Archiver les paramètres envoyés, les réponses et les écarts. Si les totaux divergent, chercher d'abord une différence de dates, de sélection ou d'agrégation avant d'accuser Google.

Je fixerais la bascule après validation de trois cas : un pays seul, plusieurs pays, puis plusieurs pays avec deux appareils. Ces tests sont une recommandation de recette, pas une exigence du moteur.

**Le gain recherché est un reporting vérifiable.** Réduire six appels à un seul peut aider. Mais si personne ne sait expliquer les pays inclus, les appareils exclus et le calcul du CTR, vous aurez seulement automatisé une confusion plus rapidement.
