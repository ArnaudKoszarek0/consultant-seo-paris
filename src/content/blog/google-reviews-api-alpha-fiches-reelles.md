---
title: "Google Reviews API : une alpha sur vos vraies fiches"
description: "La nouvelle Reviews API agit sur les fiches réelles. Risques, faux zéros et 12 contrôles pour tester sans perturber votre SEO local."
date: "2026-12-18"
tags: ["seo", "actualite"]
---

La nouvelle **Business Profile Reviews API** est [relayée dans l'actualité SEO locale ce 18 décembre 2026](https://www.seroundtable.com/google-business-profiles-reviews-api-v1alpha-42790.html). Attention au calendrier : Google l'a annoncée le **8 décembre**, dans son [journal officiel des mises à jour](https://developers.google.com/my-business/content/latest-updates). Le sujet mérite mieux qu'une annonce sur l'automatisation des avis. Le piège opérationnel est ailleurs : cette API est en alpha, mais elle travaille sur de vraies fiches.

Mon conseil aux agences est simple : préparez vos connecteurs, sans transformer les établissements de vos clients en terrain d'essai.

## Une alpha n'est pas un bac à sable

Google le précise dans sa [documentation sur les versions](https://developers.google.com/my-business/content/api-versions) : `v1alpha` lit et modifie les mêmes données réelles que le canal stable correspondant. Les changements s'appliquent aux Business Profiles en ligne. Le suffixe ne protège donc pas une fiche contre une écriture accidentelle.

Autre chiffre à retenir : les fonctionnalités alpha peuvent changer ou disparaître avec un préavis d'au moins **30 jours**. Google déconseille leur utilisation dans les intégrations de production. Pour une version majeure stable dépréciée, le délai de disponibilité annoncé est d'au moins 12 mois. Ce ne sont pas les mêmes engagements.

J'en tire une règle de travail : une expérimentation doit rester isolée du traitement quotidien des avis, même lorsqu'elle utilise les identifiants habituels de l'agence.

## Lire un avis et publier une réponse sont deux risques différents

La [référence REST officielle](https://developers.google.com/my-business/reference/reviews/rest) expose six méthodes. Certaines récupèrent des avis ou leur synthèse. Deux agissent sur la réponse du propriétaire : `updateReply` et `deleteReply`.

La première utilise une requête `PATCH`. La seconde utilise `DELETE`. Ce dernier appel supprime la réponse du propriétaire, pas l'avis du client. Cette distinction doit être explicite dans l'interface interne, les journaux et les droits fonctionnels de votre outil.

Je recommande de commencer avec un client expérimental qui refuse techniquement toute méthode d'écriture. Un bouton grisé ne suffit pas : la restriction doit aussi exister dans le code qui envoie les requêtes. L'objectif est de comprendre les nouvelles réponses de l'API sans pouvoir modifier une fiche par erreur.

## Le zéro qui ne signifie pas zéro avis

Le [guide de la Reviews API](https://developers.google.com/my-business/content/reviews-api?hl=en) documente un comportement à surveiller : pour un établissement non vérifié, la liste revient vide avec `totalSize` à 0. La synthèse renvoie aussi une note moyenne et un nombre d'avis à 0.

**Un zéro technique ne prouve donc pas l'absence d'avis.**

Dans votre tableau de bord, je séparerais le statut de vérification de la fiche, le résultat de la collecte et les valeurs remontées. Sinon, une agence risque d'envoyer une alerte « tous les avis ont disparu » alors que son intégration rencontre une situation déjà documentée.

C'est précisément le genre d'incident qui fait perdre une matinée à trois personnes sans améliorer le référencement local d'un millimètre.

## Tester le connecteur sans migrer dans l'urgence

Le [guide de migration depuis v4.9](https://developers.google.com/my-business/content/reviews-migration) indique que les anciennes méthodes restent disponibles et qu'aucune dépréciation de ces méthodes n'est annoncée. Il signale aussi des changements de structure : la synthèse des notes dispose de sa propre méthode, et les chemins de ressources n'incluent plus le compte pour plusieurs opérations.

Il faut donc tester le mapping. Pas seulement remplacer un nom de domaine dans une configuration.

Je propose une recette de **12 contrôles**, construite pour l'équipe et non imposée par Google : trois situations, chacune examinée sous quatre angles.

Les situations : une fiche vérifiée avec avis, une fiche vérifiée sans réponse propriétaire sur l'avis sélectionné, puis un cas non vérifié reproduit avec une réponse simulée conforme à la documentation. Inutile de dévérifier une vraie fiche pour tester.

Les quatre angles : identification de l'établissement, interprétation du résultat, affichage dans le tableau de bord et preuve qu'aucune écriture n'est partie. Conservez les résultats attendus à côté des résultats obtenus.

La décision finale doit rester sobre. Si votre outil actuel fonctionne, gardez-le pour les opérations quotidiennes. Préparez la compatibilité dans un environnement séparé. **La nouveauté technique n'est pas une échéance de migration**, encore moins une autorisation de tester des réponses automatiques sur les clients d'un commerce.
