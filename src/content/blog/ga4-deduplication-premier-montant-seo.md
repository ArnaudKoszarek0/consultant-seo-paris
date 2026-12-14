---
title: "GA4 : dédupliquer les achats ne corrige pas leur montant"
description: "GA4 déduplique les achats multi-sources, mais un import ne corrige pas forcément le montant initial. Voici une recette en 12 commandes pour fiabiliser le SEO."
date: "2026-12-14"
tags: ["seo", "actualite"]
---

La nouveauté Analytics à examiner ce 14 décembre 2026 concerne directement le chiffre d'affaires de vos rapports SEO. Google a annoncé le **11 décembre** la déduplication des événements provenant de plusieurs sources, grâce aux identifiants de transaction. Objectif : rapprocher les achats transmis par les balises et ceux importés ou envoyés côté serveur, sans compter deux ventes. [Source officielle : nouveautés Analytics](https://support.google.com/analytics/answer/9164320?hl=en).

Bonne nouvelle. Mais je regarderais d'abord le montant conservé, avant de célébrer la disparition des doublons.

## Une transaction dédupliquée peut garder une mauvaise valeur

Le dispositif d’import, documenté en bêta, fonctionne en **insert-only** : un import ultérieur ne remplace pas la valeur ni les articles d'une transaction déjà enregistrée. Lorsque deux événements de même nom portent le même `transaction_id`, la priorité repose sur l'horodatage le plus ancien pendant le traitement. [Source : traitement des données](https://support.google.com/analytics/answer/16391665?hl=en#data-handling).

Prenons un exemple fictif. Votre boutique enregistre correctement une commande de 90 euros. Une balise transmet pourtant 100 euros à Analytics, à cause d'une remise mal récupérée. Le lendemain, votre export commercial renvoie 90 euros avec le même identifiant. **Ne comptez pas sur cet import pour corriger automatiquement les 100 euros.** C'est la conséquence pratique de la règle précédente, pas le résultat d'un test client.

Sur 200 commandes présentant cet écart, le différentiel théorique atteint 2 000 euros. Voilà pourquoi je refuse de valider un reporting uniquement parce que son nombre de transactions semble cohérent.

## Le contrôle que je demanderais avant activation

Mon protocole serait simple : préparer **12 commandes fictives**, dans une propriété de test, sans polluer les ventes réelles. Ce volume est un choix de recette, pas une recommandation officielle de Google.

Je répartirais les commandes en quatre groupes de trois :

- Des achats transmis par une seule source, pour établir une référence.
- Des achats identiques envoyés par la balise puis par l'import.
- Des achats dont le second envoi contient volontairement un montant différent.
- Des achats identiques dont on inverse l'ordre d'envoi entre les sources.

Pour chaque commande, je conserverais le numéro métier, le montant attendu et les messages effectivement envoyés. J'ajouterais deux colonnes distinctes : heure de l'achat déclarée dans l'événement et heure de transmission. Mélanger ces deux horloges rendrait l'analyse du résultat inutilement confuse.

Le livrable attendu ? Un tableau où chaque écart possède une explication. Pas une capture montrant une courbe verte.

## Décider qui produit le montant de référence

Google demande de conserver le même identifiant de transaction entre les différentes sources. [Source : déduplication des achats](https://support.google.com/analytics/answer/16391665?hl=en#deduplication).

J'en ferais un contrat de données écrit avec le développeur. Quelle application crée cet identifiant ? À quel moment le montant devient-il définitif ? Comment les remises sont-elles transmises ? La définition du revenu est-elle identique dans les deux exports ?

Je vérifierais aussi les commandes provenant de plusieurs boutiques. Si deux systèmes peuvent produire le numéro `12345`, je demanderais un identifiant commun non ambigu avant leur raccordement. Ce contrôle relève de notre architecture, pas d'une promesse du connecteur.

La documentation précise par ailleurs que les événements standard `refund` échappent à cette déduplication, contrairement aux événements de remboursement renommés. [Source : remboursements](https://support.google.com/analytics/answer/16391665?hl=en#data-handling). Je prévoirais donc une recette séparée pour les remboursements partiels, au lieu de les confondre avec une correction du prix initial.

## Ne pas annoncer une baisse SEO avant rapprochement

Imaginons maintenant que votre tableau passe de 120 ventes affichées à 100 après modification de la collecte, tandis que votre système commercial reste à 100. La baisse apparente atteint **16,7 %**. Dans cet exemple construit, aucune commande n'a disparu : le comptage précédent était gonflé.

Avant d'accuser une page catégorie ou de couper un budget éditorial, je demanderais un rapprochement commande par commande sur un échantillon comparable. Même période, mêmes boutiques, même définition du montant.

Attention au calendrier de recette : Google indique jusqu'à 24 heures pour retrouver les données importées dans les rapports. [Source : import des achats](https://support.google.com/analytics/answer/16391665?hl=en#how-to-import-data).

Je daterais enfin le changement dans le reporting et conserverais l'ancien calcul pour expliquer la rupture. La question utile n'est pas : « Analytics affiche-t-il moins de doublons ? » C'est : **savons-nous justifier chaque euro utilisé pour évaluer le SEO ?**
