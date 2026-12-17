---
title: "Merchant Center : testez les seuils de livraison, pas les cases"
description: "Tableaux de livraison 50 × 50 dans Merchant Center : une recette de 18 paniers pour contrôler les seuils tarifaires et les exceptions produit."
date: "2026-12-17"
tags: ["seo", "actualite"]
---

La veille e-commerce du **17 décembre 2026** met en avant les tableaux de livraison de Merchant Center. La documentation Google consultée aujourd'hui confirme une capacité de **50 lignes, 50 colonnes et 2 dimensions**. Je retiens cette limite documentée, sans lui attribuer une date précise de déploiement. [Source officielle](https://support.google.com/merchants/answer/12577710?hl=en).

Cela représente théoriquement 2 500 croisements tarifaires. Mon avis : remplir une grille plus grande n'a aucun intérêt si ses frontières restent fausses. Le chantier utile concerne les montants facturés juste avant et juste après chaque seuil de livraison.

## Le SEO marchand ne s'arrête pas au prix du produit

Les frais de livraison sont obligatoires pour les fiches gratuites en France, selon la [documentation de l'attribut shipping](https://support.google.com/merchants/answer/6324484?hl=en). Ce paramétrage concerne donc aussi la visibilité organique marchande, pas seulement les campagnes publicitaires.

Prenons un exemple fictif. Vous vendez un équipement à 79 euros. Votre boutique facture 6,90 euros de port jusqu'à 79,99 euros, puis offre la livraison dès 80 euros. Une personne qui ajoute un accessoire peut changer de tranche. Je voudrais vérifier ce parcours avant de discuter d'une nouvelle optimisation des titres produits.

La bonne question devient : **quelle promesse de livraison le marchand est-il capable de tenir pour ce panier précis ?** Dans cet exemple, je ne cherche pas un gain de position. Je cherche à éliminer une contradiction commerciale.

## Deux dimensions, pas toutes les règles du transporteur

Google permet de croiser deux dimensions, par exemple poids et prix. Au-delà de la capacité du tableau, sa documentation renvoie vers Merchant API. [Détail du paramétrage](https://support.google.com/merchants/answer/12577710?hl=en).

Je commencerais par dessiner la règle commerciale sur papier. Un tableau poids-prix doit répondre à une question simple : pour cette masse et ce montant, combien facture-t-on ? Si l'équipe ajoute oralement « sauf pour cette famille » ou « sauf le samedi », je demande où cette exception est enregistrée avant de valider la grille.

Mon conseil : ne traduisez pas directement un vieux fichier transporteur dans l'interface Google. Faites d'abord approuver le tarif réellement appliqué au client. Le tarif acheté au transporteur et le tarif revendu au consommateur ne sont pas forcément le même objet de gestion.

## Une recette de 18 paniers, plutôt que 2 500 cases cochées

Voici le test que je propose pour notre boutique fictive. Il s'agit d'une méthode de contrôle, pas d'une exigence Google.

Retenez trois montants : **79,99 euros, 80 euros et 80,01 euros**. Croisez-les avec trois poids autour d'un seuil hypothétique de 5 kg : 4,999 kg, 5 kg et 5,001 kg. Vous obtenez neuf situations. Rejouez-les sur deux destinations autorisées : dix-huit paniers.

Pour chaque cas, consignez le montant attendu, le tarif calculé à partir du paramétrage Merchant Center et le montant présenté au paiement. Ajoutez l'identifiant du produit, le code postal et l'heure du test. Sans ces éléments, un développeur devra deviner comment reproduire l'écart.

Je fixerais deux critères d'acceptation : aucun frais sous-estimé dans l'échantillon et aucune gratuité déclenchée avant le seuil prévu. Ce ne sont pas des objectifs de performance SEO. Ce sont des conditions de mise en production proposées pour ce cas.

Attention aux résultats rassurants : dix-huit tests réussis ne prouvent pas que toutes les combinaisons fonctionnent. Complétez l'échantillon avec les exceptions commerciales identifiées. Gardez les cas de régression pour la prochaine modification tarifaire.

## Vérifiez qui écrit le dernier tarif

Un réglage produit via `shipping`, accompagné du sous-attribut `price`, peut prendre le dessus sur le paramétrage du compte. C'est expliqué dans la [spécification Google](https://support.google.com/merchants/answer/6324484?hl=en). Je contrôlerais donc les exceptions produit avant d'accuser le nouveau tableau.

Autre point documenté : une mise à jour automatisée par API peut écraser une correction manuelle. [Avertissement Merchant Center](https://support.google.com/merchants/answer/12577710?hl=en).

Pour la recette, je conserverais un export avant modification, puis je rejouerais les paniers après la synchronisation suivante. J'attribuerais aussi un responsable au paramétrage. Sinon, l'équipe acquisition corrige une valeur pendant que le connecteur prépare déjà son remplacement.

Ma priorité serait simple : faire signer les dix-huit cas par la personne responsable du transport et celle responsable du catalogue. **Une grille correcte après synchronisation** vaut mieux qu'une belle capture prise juste après la correction.
