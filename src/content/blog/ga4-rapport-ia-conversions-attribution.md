---
title: "GA4 : le rapport IA ne mesure pas vos conversions"
description: "Le rapport IA lancé dans GA4 sépare clics et événements clés. Comment éviter un faux taux de conversion et construire un reporting SEO fiable."
date: "2026-12-12"
tags: ["seo", "actualite"]
---

Le [10 décembre 2026, Google a annoncé](https://support.google.com/analytics/answer/9164320?hl=en) l'arrivée des performances de sa recherche générative dans Google Analytics. Impressions, clics et CTR deviennent consultables dans GA4, après liaison avec Search Console. Au 12 décembre, cette nouveauté pose une question très pratique : peut-on enfin calculer combien rapportent ces visiteurs ?

**Pas avec ce rapport seul.** Et je préfère poser cette limite avant qu'un tableau de bord transforme des rapprochements de colonnes en certitudes commerciales.

## Les clics IA entrent dans GA4, pas dans un parcours client

Le [rapport Generative AI](https://support.google.com/analytics/answer/19061024) couvre les fonctionnalités organiques de Google Search, dont AI Overviews et AI Mode. Il propose trois dimensions : page, pays et appareil. Les données commencent au plus tôt le 18 mai 2026.

Google précise surtout, dans les [limites du rapport](https://support.google.com/analytics/answer/19061024#data_availability_and_limitations), que ces métriques restent séparées des utilisateurs actifs, sessions et événements clés de GA4. **Afficher deux mesures dans le même logiciel ne crée pas une liaison entre elles.** C'est la conséquence que j'en tire pour le reporting SEO.

Je ne présenterais donc pas ce lancement à un client comme un dispositif d'attribution des ventes IA. C'est un accès supplémentaire à des données de visibilité et de clics. La nuance change complètement ce que vous pouvez promettre au directeur commercial.

## Le faux taux de conversion à 5 %

Prenons un exemple entièrement fictif. Une page produit affiche 2 000 impressions IA et 100 clics. Sur la même période, votre suivi commercial enregistre cinq commandes liées à cette page, toutes sources confondues.

Le calcul du CTR est défendable : 100 divisés par 2 000 donnent **5 %**. C'est bien la définition donnée dans la [documentation du rapport](https://support.google.com/analytics/answer/19061024).

Diviser ensuite cinq commandes par 100 clics pour annoncer « 5 % de conversion IA » serait une erreur. Rien, dans cet exemple, ne rattache ces commandes aux personnes ayant cliqué depuis une réponse générée. Vous avez calculé un ratio entre deux populations dont la correspondance reste inconnue.

Même piège avec le chiffre d'affaires. Si ces commandes représentent 1 500 euros, écrire « l'IA a généré 1 500 euros » ajoute une attribution que vos données ne démontrent pas. Le chiffre semble précis. La conclusion ne l'est pas.

## Mon contrôle avant de partager le tableau

Je commencerais par la configuration. Le [guide de liaison Search Console et Analytics](https://support.google.com/analytics/answer/10737381) demande que les deux propriétés couvrent les mêmes pages. Il indique aussi que la collection Search Console est masquée par défaut et peut être publiée depuis la bibliothèque des rapports.

Ma recette serait courte : choisir dix URL importantes et préparer une fiche de contrôle pour chacune. Ce nombre est mon échantillon de départ, pas une consigne Google.

Pour chaque URL, je noterais :

- la période exacte analysée et le périmètre géographique ;
- les impressions et clics du rapport IA ;
- les résultats commerciaux disponibles, avec leur périmètre propre ;
- la présence ou l'absence d'une preuve reliant les deux ensembles.

En l'absence de liaison démontrée, je laisserais la cellule « conversions attribuées à l'IA » vide, avec la mention **non mesurable dans ce rapport**. Pas zéro. Zéro signifierait que nous avons mesuré une absence de conversion ; ici, nous n'avons pas cette mesure.

## Décider sans inventer un retour sur investissement

Je proposerais deux blocs séparés au client. Le premier répondrait à la question : quelles pages reçoivent des clics depuis les réponses IA de Google ? Le second montrerait les résultats commerciaux des pages, sans les rebaptiser résultats IA.

Cela suffit pour formuler une hypothèse de travail. Dans notre exemple, je regarderais la page qui reçoit 100 clics : l'offre est-elle compréhensible, le formulaire fonctionne-t-il, les conditions d'achat sont-elles explicites ? Ces vérifications méritent leur place dans une revue de page, même sans attribution complète.

Je consignerais ensuite la modification et sa date, puis comparerais les périodes suivantes à périmètre constant. Une progression simultanée des clics et des commandes serait un indice à examiner, pas une preuve automatique de causalité.

**Mon exigence pour le prochain reporting : chaque ratio doit nommer sa population.** Un CTR IA a son utilité. Un taux de conversion fabriqué à partir de commandes toutes sources peut conduire à financer le mauvais chantier. Gardez les chiffres, retirez la fausse certitude.
