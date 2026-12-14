---
title: "Google QAPage : comptez les réponses, pas tous les messages"
description: "Google précise le balisage QAPage dans son programme UGC. Comment vérifier answerCount, upvoteCount et éviter de confondre réponses et commentaires."
date: "2026-12-14"
tags: ["seo", "actualite"]
---

Le 11 décembre 2026, Google a ajouté `QAPage`, `upvoteCount` et `answerCount` aux exemples de balisage de son UGC Fresh Data Program. C'est une précision documentaire, pas le lancement d'un nouveau type Schema.org. Le [journal officiel de Search Central](https://developers.google.com/search/updates?hl=en) donne la date et le périmètre du changement.

Pour cette veille du 14 décembre, je retiens un problème très concret : **vos compteurs décrivent-ils réellement les réponses de votre communauté ?** Avant de préparer une intégration, je vérifierais ce point. Un nombre bien formaté peut raconter quelque chose de faux.

## Une réponse n'est pas un message de plus

Le [guide Google consacré à QAPage](https://developers.google.com/search/docs/appearance/structured-data/qapage) distingue les réponses d'une question des commentaires qui les accompagnent. Une demande de précision sous une réponse relève de `Comment`, pas de `Answer`. Le balisage concerne une page centrée sur une seule question, à laquelle les utilisateurs peuvent proposer des réponses.

Prenons un exemple fictif : un forum affiche une question, 4 réponses et 12 commentaires répartis sous ces réponses. Le compteur de contributions peut afficher 16 messages. Mais `answerCount` doit décrire les réponses, pas l'ensemble des interventions : [Schema.org définit cette propriété](https://schema.org/answerCount) comme leur nombre, associé à `Question`.

Je ne mapperais donc jamais automatiquement une colonne générique `post_count` vers ce champ. Je demanderais d'abord au développeur ce qu'elle compte. Réponses, commentaires, messages supprimés, publications en attente ? Sans cette définition, le ticket SEO est incomplet.

## Les votes doivent rester attachés au bon contenu

Même vigilance pour `upvoteCount`. [Schema.org le définit](https://schema.org/upvoteCount) comme le nombre de votes positifs reçus par une question, une réponse ou un commentaire. Ce n'est pas le total d'activité du fil.

Dans notre exemple fictif, imaginons 9 votes sur la question et 23 sur une réponse. Je conserverais ces deux valeurs sur leurs objets respectifs. Reporter 32 partout rendrait les données incohérentes avec l'interface et empêcherait de comprendre quelle contribution a réellement été appréciée.

Attention à la convention Google : son [guide QAPage](https://developers.google.com/search/docs/appearance/structured-data/qapage) demande le score agrégé quand les votes négatifs existent. Avec 8 votes positifs et 3 négatifs, la valeur attendue est 5. Je documenterais donc les compteurs bruts et leur conversion, plutôt que de me fier au seul nom du champ.

## Ne transformez pas toutes vos pages en QAPage

Google exclut de ce balisage les FAQ éditoriales sans réponses alternatives proposées par les utilisateurs, ainsi que les pages regroupant plusieurs questions. Ajouter trois questions commerciales sous une fiche produit ne suffit donc pas à la transformer en page communautaire admissible au traitement Q&A. Ces limites figurent dans le [guide officiel](https://developers.google.com/search/docs/appearance/structured-data/qapage).

Le programme UGC, lui, impose ses propres critères. Sa [documentation actualisée](https://developers.google.com/search/docs/appearance/ugc-fresh-data-program) cite désormais les discussions entre utilisateurs sous forme de questions-réponses. Elle exige aussi un contenu public, une attribution identifiable et une modération active. Une candidature ne garantit ni l'admission ni l'apparition des contenus dans Search.

Je séparerais donc deux décisions : le balisage représente-t-il correctement la page, et la plateforme remplit-elle les conditions du programme ? Cocher la première case ne répond pas à la seconde.

## Ma recette : dix discussions, pas seulement un validateur

Je proposerais un premier contrôle sur **10 discussions** : trois simples, trois avec commentaires imbriqués, deux paginées et deux ayant subi une suppression après modération. C'est un échantillon de travail, pas un seuil publié par Google.

Pour chaque discussion, je comparerais la base applicative, l'affichage public et le JSON-LD. Quatre points à consigner : nombre de réponses, nature des commentaires, rattachement des votes et identifiant de chaque contribution. Soit **40 vérifications** avant même de généraliser le correctif.

Sur les discussions paginées, j'exigerais une règle écrite : que représente le compteur global, et quelles réponses sont effectivement présentes sur cette URL ? Pour les suppressions, je testerais une modification réelle en préproduction, puis le rafraîchissement de la page et de son balisage.

Enfin, je demanderais une preuve simple dans le ticket de livraison : un exemple avant, un exemple après, et les résultats des dix contrôles. Mon critère de validation serait la concordance des données, pas seulement l'absence d'erreur de syntaxe.

L'annonce de décembre mérite mieux qu'un ajout automatique de propriétés. **Commencez par compter les bonnes choses.** Une communauté se décrit contribution par contribution, pas en copiant son compteur de messages dans tous les champs disponibles.
