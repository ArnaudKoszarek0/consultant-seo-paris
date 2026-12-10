---
title: "API Search Console IA : une réponse vide n'est pas une panne"
description: "Les données IA arrivent dans l'API Search Console. Comment distinguer réponse vide, zéro, erreur de collecte et période hors couverture dans vos rapports SEO."
date: "2026-12-10"
tags: ["seo", "actualite"]
---

Le 9 décembre 2026, Google a ouvert les données de performance IA à son API Search Console. L'annonce est utile. Mais avant de brancher un graphique supplémentaire, je regarderais ce que fait votre connecteur quand Google ne renvoie aucune ligne. **Une réponse vide ne se traite pas comme une panne.** Et une panne ne doit jamais devenir un zéro dans le rapport client. [Source : annonce Google](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms).

## Ce que Google vient de rendre accessible

Le nouveau paramètre `scope: generativeAi` permet de récupérer clics, impressions et CTR pour les fonctionnalités génératives. Google précise que, si la propriété n'a aucune impression IA sur la période demandée, la réponse ne contient aucune ligne. Ce comportement est explicitement documenté dans [l'annonce du 9 décembre](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms).

Voilà le détail qui m'intéresse. Pas la promesse d'un tableau de bord de plus, mais la manière de représenter une absence sans inventer une chute.

Mon conseil : définir le traitement des réponses avant de programmer les alertes. Sinon, le premier problème de collecte risque de déclencher une réunion sur une prétendue perte de visibilité.

## Quatre états à conserver séparément

Je recommande quatre statuts internes. Ce sont des choix d'implémentation, pas des catégories imposées par Google.

- Données reçues : la requête aboutit et contient des lignes exploitables.
- Réponse vide vérifiée : l'appel aboutit, mais aucune ligne n'est retournée après contrôle du périmètre.
- Collecte en échec : la requête n'aboutit pas ou la réponse ne peut pas être interprétée.
- Période hors couverture : la comparaison demandée dépasse l'historique disponible pour cette mesure.

Pourquoi cette séparation ? Parce qu'un responsable marketing ne devrait pas avoir à deviner si son zéro vient du moteur de recherche ou de votre script.

Je conserverais la réponse brute, l'horodatage, les paramètres envoyés et le statut de collecte. Le stockage coûte ici moins cher qu'une mauvaise décision éditoriale prise à partir d'un graphique trompeur.

## Une recette de contrôle sur 30 jours

Prenons un scénario fictif, pas les données d'un client. Vous demandez les résultats du 1er au 30 novembre. Votre traitement obtient des lignes pour 24 dates. Les 6 autres restent absentes.

La documentation générale de l'API indique que les jours sans données sont omis lorsque le regroupement utilise la date. Elle précise aussi qu'un `startRow` supérieur au nombre de résultats produit une réponse réussie sans lignes. **Le vide doit donc être interprété dans son contexte**, pas transformé automatiquement en alerte SEO. [Source : référence Search Analytics](https://developers.google.com/webmaster-tools/v1/searchanalytics/query).

Pour ma recette, je commencerais par un appel sans filtre, regroupé par date, avec `startRow: 0`. Je contrôlerais ensuite la propriété interrogée, puis les dates et le type de recherche. Enfin, je comparerais le résultat à l'interface sur le même périmètre. Cette comparaison sert à enquêter, pas à garantir une égalité universelle entre toutes les vues.

Si l'appel échoue, je garde une valeur manquante. Je refuse le raccourci qui consiste à remplacer toute exception par une liste vide puis à remplir le calendrier de zéros.

## Ne fabriquez pas de position zéro

Autre point à intégrer au contrat de données : la position moyenne n'est pas retournée avec `scope: generativeAi`. L'historique commence le **18 mai 2026**, et le paramètre est compatible avec `web`, `webMultimodal` et `discover`. Ces limites figurent dans [la référence officielle](https://developers.google.com/webmaster-tools/v1/searchanalytics/query).

Dans mon modèle de reporting, une métrique non fournie resterait indisponible. Jamais égale à zéro. Je bloquerais aussi une comparaison annuelle sur novembre 2026 : novembre 2025 est hors de cet historique, pas un mois où votre site aurait enregistré zéro performance IA.

## Le test que je demanderais au développeur

Avant livraison, je ferais passer quatre réponses de test au connecteur : une réponse avec des métriques, une réponse réussie sans lignes, une erreur de collecte et une demande antérieure à la couverture.

Critère d'acceptation : quatre états distincts doivent arriver jusqu'au tableau de bord. Puis je provoquerais une erreur après une collecte réussie pour vérifier que les anciennes valeurs ne sont ni effacées ni présentées comme fraîches.

C'est moins spectaculaire qu'un score de visibilité IA. Mais je préfère un rapport qui sait dire « donnée indisponible » à un rapport qui annonce une baisse de 100 % parce qu'un import a échoué.
