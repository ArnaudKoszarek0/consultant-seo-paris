---
title: "Robots.txt en erreur 429 : Google précise quand le crawl s’arrête"
description: "Google corrige sa documentation robots.txt : erreurs 429, arrêt du crawl pendant 12 heures et recette de contrôle des protections serveur."
date: "2026-12-06"
tags: ["seo", "actualite"]
---

Le 2 décembre 2026, Google a corrigé sa documentation sur les erreurs du fichier robots.txt. Le détail à retenir : une réponse **429**, souvent utilisée pour limiter les requêtes, relève du même traitement que les erreurs serveur 5xx. Google précise que le comportement de ses robots ne change pas. C'est le texte qui était inexact. [Source : journal officiel des modifications](https://developers.google.com/crawling/docs/changelog).

Pour cette veille du 6 décembre, je retiens une question très opérationnelle : votre protection contre les requêtes excessives peut-elle empêcher Google de lire les consignes d'exploration ? Avant de lancer une nouvelle production de contenu, je vérifierais ce point.

## Un fichier à surveiller séparément

Prenons un scénario fictif. Une boutique protège toutes ses routes avec la même règle de limitation. Les visiteurs accèdent aux produits. La page d'accueil répond normalement. Mais certaines demandes vers `/robots.txt` reçoivent un code 429.

Mon diagnostic ne commencerait pas par les positions. Je demanderais les réponses effectivement servies sur cette URL, avec leurs horaires et la règle de sécurité déclenchée. Un contrôle ponctuel depuis mon ordinateur ne suffirait pas à innocenter toute la chaîne technique.

Selon la [spécification publiée par Google](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec), les erreurs 5xx ou 429 sur robots.txt entraînent d'abord un arrêt de l'exploration pendant **12 heures**, avec des tentatives de récupération du fichier. Ensuite, Google peut utiliser sa dernière copie valide jusqu'à 30 jours. Sans copie en cache, l'exploration reste arrêtée.

Ce délai de 30 jours n'est donc pas une période pendant laquelle on pourrait ignorer l'incident. Ma recommandation : classer cette panne parmi les incidents d'accès, pas parmi les petites anomalies éditoriales.

## Trois erreurs, trois diagnostics

La même documentation distingue les autres erreurs 4xx, hors 429 : Google les interprète comme une absence de fichier valide, donc sans restrictions d'exploration. Un 403 sur robots.txt n'est pas un moyen de ralentir le robot. Les erreurs DNS ou réseau provoquent généralement un arrêt sans recours à une copie en cache. [Source : traitement des erreurs robots.txt](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec#handling-of-errors-and-http-status-codes).

**Ne regroupez pas tout sous “robots.txt inaccessible”.** Cette étiquette masque précisément l'information dont le développeur a besoin.

Dans mon ticket d'incident, je demanderais le code HTTP, l'heure, le domaine concerné et le composant qui a produit la réponse. Si aucune réponse HTTP n'arrive, je demanderais de distinguer résolution DNS, connexion et expiration du délai. Chaque hypothèse doit mener à une vérification, pas à un changement de configuration au hasard.

## Ma recette de contrôle : 24 heures et 3 parcours

Voici le protocole que je proposerais à une équipe technique. Les chiffres sont des choix de travail, pas des seuils imposés par Google.

Extraire **24 heures de journaux** sur `/robots.txt`. Conserver les réponses réussies autant que les erreurs. Séparer les requêtes observées au niveau du CDN de celles arrivées au serveur d'origine, puis rechercher la règle responsable des refus.

Tester ensuite trois parcours : accès public normal, accès depuis un second point de mesure, comportement contrôlé lors d'une maintenance en préproduction. L'objectif n'est pas de provoquer une surcharge en production. Il est de vérifier que le fichier reste disponible quand les protections prévues s'activent.

Enfin, comparer les consignes renvoyées avec la version attendue. Je ne considérerais pas un simple statut 200 comme une recette complète : je veux le bon fichier, sur le bon domaine, avec les bonnes règles.

Le livrable tient sur une page : symptôme reproduit, cause identifiée, correction limitée au périmètre nécessaire, preuve du retour à la normale. Pas besoin d'un audit de 80 diapositives.

## Ralentir Google reste une mesure d'urgence

Google documente l'utilisation temporaire des codes 500, 503 ou 429 pour réduire l'exploration lors d'une urgence, sur quelques heures ou **1 à 2 jours**. Pour 503 et 429, l'en-tête `Retry-After` peut indiquer un délai avant une nouvelle tentative. [Source : réduction du rythme d'exploration](https://developers.google.com/crawling/docs/crawlers-fetchers/reduce-crawl-rate).

Ce guide avertit aussi qu'un usage prolongé peut affecter la présence dans ses produits, jusqu'au retrait d'URL de l'index Search lorsque les erreurs persistent plusieurs jours. [Source : avertissement officiel](https://developers.google.com/crawling/docs/crawlers-fetchers/reduce-crawl-rate#reduce-crawl-rate).

Mon avis : une limitation volontaire doit avoir un responsable et une condition de retrait. Pour robots.txt, je veux surtout éviter l'erreur involontaire noyée dans une règle globale. Le prochain contrôle utile est simple : quelle réponse ce fichier a-t-il réellement renvoyée à chaque demande refusée ?
