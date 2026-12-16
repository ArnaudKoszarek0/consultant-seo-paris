---
title: "Bing : vos sous-domaines vérifiés échappent au réglage IA parent"
description: "Préférences IA temporaires Bing : héritage des sous-domaines, verrouillage de 24 heures et contrôles à mener avant mars 2027."
date: "2026-12-16"
tags: ["seo", "actualite"]
---

Bing ouvre une transition que les équipes SEO ne doivent pas traiter comme une simple case à cocher. Depuis le 15 décembre 2026, les sites où Bing avait détecté NoArchive ou NoCache à cette date peuvent enregistrer une préférence temporaire pour l'utilisation de leurs contenus dans les réponses IA. C'est le calendrier annoncé dans la [FAQ officielle Microsoft](https://www.bing.com/webmasters/help/new-ai-preferences-2t1cc16d).

Mon point de vigilance : **les sous-domaines vérifiés séparément**. Un responsable peut croire avoir couvert tout son patrimoine web alors qu'une propriété secondaire conserve un autre réglage. Avant de choisir une politique IA, il faut savoir exactement où elle s'applique.

## Le sous-domaine vérifié ne suit pas forcément son parent

La [documentation des préférences temporaires](https://www.bing.com/webmasters/help/temporary-ai-preferences-a7e4c91b) distingue deux situations. Un sous-domaine non vérifié séparément hérite de la restriction Disallow ou DisallowExtended verrouillée sur le domaine racine éligible. Un sous-domaine vérifié est indépendant : sans choix propre, il reste sur Allow, même si son parent restreint l'utilisation.

Les variantes HTTP, HTTPS et www partagent une préférence temporaire. Les propriétés de sous-répertoire ne sont pas prises en charge. Les plateformes d'hébergement mutualisé ne transmettent pas le réglage de leur racine aux sous-domaines de leurs clients. Ces périmètres sont précisés dans cette même documentation.

Je recommande donc de partir de l'inventaire des propriétés, pas du seul nom commercial du site. La question à poser en réunion est précise : qui possède quel accès, sur quel hôte, et quelle décision a réellement été enregistrée ? Une réponse comme « c'est bon, le domaine est configuré » ne suffit pas.

## Trois choix, deux usages à ne pas mélanger

Le [billet officiel de Microsoft](https://blogs.bing.com/search/2026/10/your-content-your-choice-clearer-preferences-for-training-and-grounding/) sépare l'entraînement des modèles, AI Training, et l'utilisation du contenu pour alimenter des réponses, AI Grounding. Pour ce second usage, trois options existent :

- Allow autorise cette utilisation.
- DisallowExtended la limite aux expériences exploitées par Microsoft, hors services de grounding fournis à des tiers.
- Disallow la refuse.

Ces préférences ne changent pas l'éligibilité aux résultats classiques de Bing. Autoriser le grounding ne garantit ni citation, ni visite, ni rémunération, rappelle Microsoft dans son annonce.

Je refuse les recommandations automatiques du type « bloquez tout » ou « autorisez tout pour votre visibilité ». Une documentation produit publique et une analyse éditoriale vendue par abonnement n'ont pas nécessairement le même objectif. L'arbitrage appartient à l'éditeur ; le SEO doit en rendre l'exécution contrôlable.

## Un calendrier de migration, pas un bouton magique

La [FAQ Microsoft](https://www.bing.com/webmasters/help/new-ai-preferences-2t1cc16d) fixe le début de prise en compte des nouvelles préférences au 1er février 2027, au fil du crawl. Pour maintenir leurs restrictions de grounding, les utilisateurs concernés doivent publier leurs contrôles permanents et enregistrer leur préférence temporaire avant le **1er mars 2027**.

Pour chaque page, le temporaire cesse lorsque Microsoft découvre le contrôle permanent, ou au plus tard le **30 septembre 2027**. La FAQ avertit aussi qu'une balise publiée n'est pas effective avant sa découverte par recrawl. Aucun réglage temporaire d'entraînement n'est proposé dans Bing Webmaster Tools. Conservez les anciennes directives jusqu'au 1er mars 2027, comme le demande le [guide temporaire](https://www.bing.com/webmasters/help/temporary-ai-preferences-a7e4c91b).

Autre contrainte opérationnelle : après verrouillage, une seule modification est possible pendant **24 heures**. Cette modification rend le choix définitif dans l'outil ; sans modification, le verrouillage devient définitif à l'expiration du délai. C'est indiqué dans le [mode d'emploi officiel](https://www.bing.com/webmasters/help/temporary-ai-preferences-a7e4c91b).

## Ma recette : douze lignes de contrôle avant validation

Voici une méthode que je propose, pas une exigence Microsoft. Prenez quatre hôtes représentatifs de votre organisation. Pour chacun, documentez trois éléments : la décision éditoriale approuvée, l'état constaté dans l'outil et le contrôle permanent attendu sur les pages. Cela donne **12 points de contrôle**.

Ajoutez une colonne « responsable » et une preuve datée. Une capture sans nom d'hôte visible ne vaut pas grand-chose pour cet audit. Une consigne envoyée à l'agence ne prouve pas non plus son application. Je demanderais une seconde lecture avant verrouillage, surtout lorsque plusieurs équipes administrent les propriétés.

Après déploiement, choisissez quelques URL témoins par gabarit et conservez leur état technique. Le livrable utile reste un inventaire où chaque exception possède une justification et un propriétaire. Pas un message « terminé » accompagné d'une capture du domaine principal.
