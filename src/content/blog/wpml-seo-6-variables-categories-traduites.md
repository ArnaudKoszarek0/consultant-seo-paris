---
title: "WPML SEO 6.0 : contrôlez vos catégories traduites"
description: "WPML SEO 6.0 corrige les variables et métadonnées traduites. Une recette de 48 contrôles pour vérifier les catégories Yoast et Rank Math."
date: "2026-12-16"
tags: ["seo", "actualite"]
---

Le **16 décembre 2026**, WPML publie la version stable **WPML SEO 6.0.0**. Un point mérite davantage qu'une ligne dans votre liste de mises à jour : la protection des variables SEO pendant la traduction, ainsi que plusieurs corrections concernant les titres et descriptions des catégories traduites. L'annonce figure dans le [journal officiel de WPML](https://wpml.org/version/wp-seo-multilingual-6-0-0/).

Mon avis : avant de commander cinquante nouvelles traductions, vérifiez que les métadonnées déjà rédigées arrivent correctement dans vos pages publiques. Voici la recette que je recommande pour ce correctif précis.

## Le défaut se cache entre le modèle et la page

L'éditeur indique que les variables Yoast, comme `%%title%%` et `%%sep%%`, restent intactes pendant la traduction. Même principe pour `%title%` et `%sep%` chez Rank Math. Il annonce aussi le rétablissement des titres et descriptions Yoast propres aux catégories traduites, y compris dans certains cas de chaînes enregistrées en double. Ces corrections sont détaillées dans la [section consacrée aux métadonnées](https://wpml.org/version/wp-seo-multilingual-6-0-0/#seo-titles-breadcrumbs-and-analysis).

Il faut distinguer deux contrôles. Dans un modèle, je veux retrouver la variable technique intacte. Dans le HTML public, j'attends sa valeur finale. Une variable préservée dans l'éditeur ne suffit donc pas à valider le résultat.

Prenons un exemple fictif : une catégorie française « Chaussures de randonnée » et sa traduction anglaise. Mon test échoue si la page anglaise reçoit le titre français, une description vide ou un marqueur technique littéral. Peu importe que le tableau de traduction affiche une opération terminée.

## Pourquoi regarder les catégories en priorité

Pour cette recette, je commencerais par les catégories qui servent de portes d'entrée commerciales. Je laisserais les pages secondaires pour le second passage. L'objectif est de contrôler les textes qui présentent réellement votre offre, pas de collectionner des captures d'écran rassurantes.

Google demande que la langue du titre corresponde à celle du contenu principal. En cas de décalage, il peut choisir un autre texte pour son résultat, comme l'explique sa [documentation sur les liens de titre](https://developers.google.com/search/docs/appearance/title-link).

Attention au raccourci inverse : une description corrigée ne garantit pas son affichage dans Google. Le moteur compose principalement ses extraits à partir du contenu et utilise parfois la métadescription. C'est explicite dans sa [documentation sur les snippets](https://developers.google.com/search/docs/appearance/snippet).

**Je ne promets aucun gain de position avec cette mise à jour.** Je demande une sortie HTML conforme aux textes validés. C'est moins spectaculaire, mais testable.

## Une recette de 48 contrôles, pas un crawl au hasard

Je propose un échantillon de **8 catégories dans 3 langues**, soit 24 URL. Vérifiez deux champs par URL : le titre et la métadescription. Cela donne **48 contrôles**. Ces chiffres décrivent ma méthode de test, pas une étude de performance.

Choisissez des cas différents : titre entièrement personnalisé, modèle avec variables, catégorie récemment traduite, traduction ancienne retouchée manuellement. Si votre site n'a que deux langues, adaptez l'échantillon au lieu d'inventer une troisième version.

Pour chaque URL, consignez :

- la valeur attendue, validée par une personne qui maîtrise la langue ;
- la valeur réellement présente dans le HTML public ;
- le statut conforme ou non conforme, avec le défaut exact ;
- la date du contrôle et les versions des extensions testées.

Je ferais un premier relevé avant modification, sur une copie de préproduction. Puis je mettrais à jour l'ensemble WPML compatible, avant de refaire exactement le même relevé. Gardez la sauvegarde et le relevé initial : sans point de comparaison, vous pourrez montrer un résultat, mais pas établir ce qui a changé.

## Tester aussi la modification suivante

Ne vous arrêtez pas au premier affichage correct. Sur la copie de test, modifiez une description traduite, enregistrez-la, puis rejouez votre parcours habituel de mise à jour du contenu source. Relisez ensuite les deux champs publics. Je veux savoir si la correction tient après une opération éditoriale normale.

Après déploiement validé, séparez la vérification technique du suivi Google. Le moteur précise qu'il doit réexplorer et retraiter la page pour reconnaître les changements affectant ses titres, avec un délai possible de [quelques jours à quelques semaines](https://developers.google.com/search/docs/appearance/title-link#how-title-links-in-google-search-are-created).

Mon critère de sortie reste simple : **48 contrôles conformes**, aucune variable brute dans les champs rendus, aucune ancienne traduction réapparue après modification. Tant que ce résultat n'est pas obtenu, je ne considérerais pas cette recette comme terminée.
