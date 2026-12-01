---
title: "Search Console : un groupe de propriétés peut fausser votre comparaison"
description: "Google lance les groupes de propriétés. Avant de comparer les clics, contrôlez le périmètre et la vérification : une baisse peut venir du calcul."
date: "2026-12-01"
tags: ["seo", "actualite"]
---

Le **1er décembre 2026**, Google annonce les groupes de propriétés dans Search Console. Un même rapport rassemble désormais plusieurs présences d'une marque. Bonne nouvelle pour la lecture d'ensemble. Mais avant d'envoyer la courbe au client, je regarderais une chose : quelles propriétés entrent réellement dans le total ? [Source : annonce Google](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights).

L'angle mérite mieux qu'une capture d'écran enthousiaste. Je propose de traiter ce nouveau rapport comme un périmètre comptable : chaque entrée, chaque sortie doit être explicable.

## Ce que Google regroupe exactement

Le lancement concerne les comptes disposant d'au moins **2 propriétés associées et vérifiées**, dont une propriété de plateforme. Les groupes sont créés automatiquement et le déploiement reste progressif. Il ne faut donc pas promettre cette vue à tous les clients dès ce soir. [Source : conditions du lancement](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights).

Le rapport présente un total de clics et d'impressions couvrant Search, Discover et Google News, ainsi qu'une vue dédiée aux fonctionnalités génératives. Cette dernière détaille la contribution des propriétés. Le total dépasse donc le seul site de l'entreprise. [Source : présentation du rapport](https://developers.google.com/search/blog/2026/12/search-generative-ai-insights).

Ma recommandation : bannir le titre « trafic du site » pour cette vue consolidée. Écrire « clics Google vers les propriétés de la marque » évite déjà une mauvaise discussion budgétaire.

## Une vérification perdue, et le total change de périmètre

Le détail le plus intéressant figure dans l'aide officielle. Lorsqu'une propriété perd sa vérification, elle reste dans le groupe, mais ses données sont exclues des graphiques et métriques agrégés jusqu'à nouvelle vérification. Sa présence dans la liste ne garantit donc pas sa présence dans le calcul. [Source : disponibilité des données](https://support.google.com/webmasters/answer/18965102).

Autre point à consigner : la fenêtre par défaut est de **28 jours**. Supprimer une propriété de Search Console la retire du groupe ; en ajouter une peut modifier sa composition. [Source : périodes et propriétés](https://support.google.com/webmasters/answer/18965102).

J'en tire une règle de travail : vérifier la composition avant d'interpréter la variation. Pas après avoir rédigé trois paragraphes sur une hypothétique baisse de visibilité.

## Exemple : une baisse de 25 % sans diagnostic SEO possible

Prenons un **exemple fictif**, uniquement pour comprendre le problème. Un relevé consolidé affiche 12 000 clics : 9 000 vers le site et 3 000 vers une chaîne vidéo. Lors du relevé suivant, la chaîne n'entre plus dans le calcul et le total disponible vaut 9 000.

L'écart arithmétique est de 3 000 clics, soit **25 %** du premier total. Cela ne suffit pas à conclure que le site a perdu du trafic. Dans cet exemple, son volume est identique.

Ce calcul n'est ni une mesure du lancement, ni une description du traitement historique des courbes par Google. Il illustre simplement pourquoi je refuse de comparer deux nombres sans connaître leur composition. Une soustraction correcte peut produire un diagnostic commercial faux.

## Le contrôle que je mettrais dans le reporting

Je commencerais par un petit relevé manuel, pas par un nouveau connecteur coûteux. Pour chaque période analysée, conserver la date du relevé, les propriétés présentes, leur état de vérification et les surfaces retenues.

Ensuite, je proposerais deux lectures distinctes au client. D'abord la vue consolidée, pour discuter de sa présence globale. Puis une comparaison à **périmètre constant**, limitée aux propriétés dont les données sont disponibles sur les deux périodes. Si cette comparaison n'est pas réalisable, l'indiquer franchement plutôt que reconstruire des valeurs au jugé.

Je garderais aussi une ligne séparée pour le site marchand. Dans notre exemple, une hausse des clics vidéo serait intéressante, mais je ne l'utiliserais pas comme preuve d'une hausse des visites sur les fiches produit. À chaque objectif son indicateur.

Dernier contrôle proposé : faire relire les intitulés par quelqu'un qui ne travaille pas en SEO. S'il comprend « visiteurs du site » quand le tableau dit « clics du groupe », le libellé est à reprendre.

Mon avis est simple : cette consolidation mérite sa place dans le reporting, à condition de conserver le détail qui permet de la contredire. Avant de chercher une explication algorithmique à une courbe, ouvrez la liste des propriétés et contrôlez leur vérification. C'est moins spectaculaire. C'est aussi une vérification beaucoup moins chère qu'un audit lancé sur une mauvaise comparaison.
