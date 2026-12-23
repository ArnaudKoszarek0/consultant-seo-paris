---
title: "Search Console MCP : lecture seule, données clients exposées ?"
description: "Le serveur MCP Search Console répond chez Google. Avant de le connecter, vérifiez les propriétés accessibles et le trajet des données clients."
date: "2026-12-23"
tags: ["seo", "actualite"]
---

Le 23 décembre 2026, j'ai interrogé le catalogue public du [serveur MCP Search Console hébergé par Google](https://searchconsole.googleapis.com/mcp). Il renvoie **deux outils** : `sites_list` et `query`. Tous deux sont déclarés en lecture seule. Aucun compte client n'a été connecté pour cette vérification : lire la description des outils ne donne pas accès aux statistiques d'un site.

Voilà une porte d'entrée intéressante pour l'analyse SEO assistée. Mais avant de brancher le compte Google d'une agence, je poserais une autre question : **quels clients cet assistant pourra-t-il voir ?**

## Un serveur accessible, pas une promesse de stabilité

À la date du contrôle, Search Console ne figure pas dans la [liste officielle des produits disposant d'un serveur MCP](https://docs.cloud.google.com/mcp/supported-products). L'adresse répond chez Google. Cela ne suffit pas à établir une disponibilité générale, une garantie de support ou un calendrier de maintenance.

Le catalogue observé décrit un outil pour lister les propriétés accessibles et un autre pour interroger les performances. Il ne propose ni inspection d'URL ni gestion des sitemaps. Je ne remplacerais donc pas un connecteur de production par cette interface sur la seule base d'une démonstration réussie.

Pour expérimenter, oui. Pour rendre un reporting contractuel dépendant d'un service non répertorié, non.

## Lecture seule ne veut pas dire confidentialité

Google distingue deux autorisations dans sa [documentation OAuth Search Console](https://developers.google.com/webmaster-tools/v1/how-tos/authorizing) : `webmasters` permet la lecture et l'écriture ; `webmasters.readonly` limite l'accès à la lecture. Pour une analyse, je retiendrais uniquement la seconde.

Cette restriction répond à la question des opérations autorisées. Elle ne dit pas quels dossiers clients doivent entrer dans la conversation.

La [méthode officielle sites.list](https://developers.google.com/webmaster-tools/v1/sites/list) renvoie les propriétés de l'utilisateur avec leurs niveaux de permission. Le catalogue MCP observé décrit le même périmètre pour `sites_list`. J'en déduis une précaution simple : avant d'autoriser l'assistant, contrôler les propriétés accessibles au compte utilisé, pas seulement le nom du site inscrit dans le prompt.

Prenons un cas fictif. Un consultant possède des accès à **30 propriétés**, mais souhaite tester l'analyse d'un seul site. Écrire « travaille uniquement sur ce domaine » définit une consigne. Je ne considérerais pas cette phrase comme une séparation des accès.

Ma préférence : une identité dédiée, limitée à la propriété retenue pour l'essai. Le périmètre doit être vérifiable avant la première extraction.

## Le trajet des données compte autant que leur origine

Je demanderais ensuite où passent les résultats : application cliente, modèle distant, historique de conversation, journaux techniques, exports partagés. Pour chaque destination, noter qui peut consulter les données et quelle conservation est configurée. Sans réponse claire, je garderais les chiffres clients hors du test.

L'objectif est modeste : éviter qu'un essai de confort produise une copie inutile d'informations commerciales. Une extraction de requêtes et de pages peut intéresser beaucoup plus de monde que l'équipe chargée du reporting.

Je commencerais avec **28 jours et 20 lignes**, uniquement sur une propriété autorisée pour cette expérimentation. Ce sont mes bornes de test, pas des limites imposées par Google.

## Six contrôles avant le premier compte rendu

Voici la recette que je proposerais à une agence :

1. Vérifier que l'identité de test n'accède qu'au périmètre prévu.
2. Contrôler l'autorisation de lecture réellement accordée.
3. Comparer le catalogue reçu aux deux outils observés aujourd'hui.
4. Rejouer une extraction avec les mêmes dates, filtres et dimensions dans l'API documentée.
5. Examiner les fichiers et historiques conservés par l'application cliente.
6. Révoquer l'accès d'essai et vérifier qu'une nouvelle lecture échoue après expiration des accès résiduels.

Je conserverais les paramètres et les résultats de ces contrôles avec le dossier du test. Une réponse bien rédigée n'est pas une preuve de conformité.

Dernier piège : l'exhaustivité. La [documentation Search Analytics](https://developers.google.com/webmaster-tools/v1/searchanalytics/query) précise que l'API ne garantit pas toutes les lignes. Elle accepte un `rowLimit` allant jusqu'à **25 000**, mais cette valeur ne transforme pas une extraction en inventaire complet.

Dans le rapport, je veux donc lire le périmètre interrogé et les limites rencontrées. Pas « analyse complète » par défaut.

Le bénéfice attendu reste réel : moins de manipulations pour explorer les performances. Mon critère d'adoption sera pourtant très terre à terre : un accès borné, des chiffres reproductibles et aucune propriété cliente embarquée par accident.
