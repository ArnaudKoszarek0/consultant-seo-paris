---
title: "Google googsrc=ai-uk : ne perdez pas vos clics IA"
description: "Google identifie certains clics IA britanniques avec googsrc=ai-uk. Voici une recette sur 12 URL pour préserver ce signal avant la mesure analytics."
date: "2026-12-05"
tags: ["seo", "actualite"]
---

Le changement tient dans treize caractères : `googsrc=ai-uk`. Google a documenté ce paramètre le **1er décembre 2026** pour identifier certains clics provenant de ses fonctionnalités génératives. Dans la veille de ce 5 décembre, je retiens ce détail plutôt qu'une nouvelle promesse de visibilité IA. Il donne un travail précis aux équipes techniques. [Source : journal Search Central](https://developers.google.com/search/updates).

L'angle est simple : vérifier que votre site ne détruit pas cette information avant de l'enregistrer. Pas besoin de lancer une refonte du reporting pour commencer.

## Un marqueur britannique, pas un compteur mondial

Le paramètre concerne les utilisateurs situés au Royaume-Uni qui suivent un lien organique depuis les fonctions génératives de Search, dont AI Overviews, AI Mode et Discover. Les liens publicitaires sont exclus. **Le périmètre est géographique**, pas linguistique : ce n'est pas un marqueur réservé aux pages anglaises. [Documentation Google](https://developers.google.com/search/docs/monitor-debug/identify-google-search-traffic).

Google précise que ce paramètre ne modifie ni l'exploration, ni l'indexation, ni le classement des pages. Inutile de lui inventer une fonction SEO supplémentaire. [Précision officielle](https://developers.google.com/search/docs/monitor-debug/identify-google-search-traffic).

Je nommerais donc le segment « Entrées avec marqueur IA britannique », plutôt que « Trafic IA Google ». Cette formulation moins vendeuse évite une mauvaise lecture en réunion. Si vous présentez un chiffre partiel comme un total, tout le raisonnement budgétaire qui suit devient discutable.

## Le premier contrôle se fait avant le tableau de bord

Google demande de conserver le paramètre jusqu'à l'enregistrement de la page vue. Une redirection ou une configuration analytics peut le supprimer prématurément. [Consigne technique](https://developers.google.com/search/docs/monitor-debug/identify-google-search-traffic).

Je propose une recette sur **12 URL**, choisies pour leurs parcours différents : quatre pages éditoriales, quatre pages commerciales et quatre entrées avec changement de langue ou redirection historique. Ce nombre est mon échantillon de départ, pas une recommandation officielle.

Pour chacune, ajoutez le marqueur à l'adresse dans un environnement de test. Notez l'URL demandée, chaque destination intermédiaire et l'adresse visible au moment du déclenchement de la mesure. Vérifiez ensuite la valeur réellement collectée. Regarder seulement la barre du navigateur ne suffirait pas à valider cette recette.

Testez aussi une adresse contenant déjà un autre paramètre. Je veux vérifier que l'ajout du marqueur conserve le fonctionnement attendu de la page, sans écraser un filtre produit ou un choix de variante.

Le livrable doit tenir dans une feuille : URL, résultat attendu, résultat observé, responsable de la correction. Un échec reproductible vaut mieux qu'un ticket intitulé « améliorer le tracking IA ».

## Séparer la collecte du regroupement des pages

Mon choix serait de conserver deux informations distinctes dans l'analyse : la présence du marqueur à l'entrée et une clé de page normalisée pour regrouper les résultats. L'objectif est de comparer une même fiche commerciale avec et sans ce signal, sans fabriquer deux lignes concurrentes dans chaque graphique.

Je déconseille d'ajouter ce paramètre aux liens internes pour « aider » la mesure. Dans notre protocole, il doit rester un signal d'entrée observé. Le recopier partout brouillerait l'interprétation.

Autre limite déduite du fonctionnement d'une URL : un lien copié avec son marqueur peut être partagé ailleurs. Sa présence ne certifie donc pas, à elle seule, un clic direct depuis Google. Je croiserais le segment avec le référent disponible et j'isolerais les origines ambiguës.

Même prudence pour les tests manuels. Identifiez les visites de recette et écartez-les de vos analyses commerciales. Sinon, votre première conversion attribuée au nouveau segment risque d'être celle du développeur qui vérifie le formulaire. Ce serait un démarrage assez ridicule.

## Mesurer une contribution, sans extrapoler

L'absence du marqueur ne prouve pas l'absence d'un clic IA : sa portée reste britannique. Google renvoie vers le rapport génératif de Search Console pour une vue plus large. [Périmètre de mesure](https://developers.google.com/search/docs/monitor-debug/identify-google-search-traffic).

Voici un **exemple fictif** : 120 visites marquées et six demandes commerciales donnent un taux de conversion observé de 5 %. Cela ne démontre pas que toutes les visites issues des réponses génératives convertiront à 5 %. Je garderais le volume brut à côté du pourcentage, avec la période et les pages concernées.

Après validation technique, je commencerais par 28 jours d'observation. Ce délai est une proposition de travail, à prolonger si le volume reste faible. Je comparerais ensuite des pages et des objectifs similaires, plutôt qu'un total britannique à l'ensemble du trafic français.

Mon avis : avant d'acheter un nouvel outil de visibilité, faites passer ces douze URL au contrôle. **Une donnée correctement conservée** permettra de poser de meilleures questions sur les demandes réellement obtenues. Un beau tableau alimenté par des redirections mal testées ne permettra rien de sérieux.
