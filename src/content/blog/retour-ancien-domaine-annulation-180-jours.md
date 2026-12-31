---
title: "Retour à l'ancien domaine : annuler ne suffit pas"
description: "Revenir à son ancien domaine après un an : délai de 180 jours, redirections inversées et contrôle des pages créées depuis la première migration."
date: "2026-12-31"
tags: ["seo", "actualite"]
---

# Retour à l'ancien domaine : annuler une migration ne rembobine pas Google

Dans ma veille du **31 décembre 2026**, une [discussion sur le retour à un ancien domaine](https://www.reddit.com/r/bigseo/comments/1yrmh6m/domain_migration_back_and_forth/) pose un problème concret. Son auteur explique avoir quitté un domaine de 15 ans, exploité le nouveau pendant un an, puis fait marche arrière. Il demande comment préserver ses positions. Ce témoignage ne démontre aucun résultat SEO. Il permet surtout de poser la bonne question : revient-on sur une déclaration administrative ou lance-t-on une nouvelle migration ?

Je séparerais les deux avant de toucher au serveur. Le mot « annulation » rassure. Trop, parfois.

## Les 180 jours concernent la demande, pas une sauvegarde des positions

Google permet d'annuler une demande de changement d'adresse pendant **180 jours** après sa soumission. La [documentation Search Console](https://support.google.com/webmasters/answer/9370220?hl=fr) décrit aussi une action de l'outil sur cette durée : priorité au nouveau site pour l'exploration, l'indexation et certains signaux de canonicalisation.

Ce délai ne signifie pas que Google conserve un bouton de restauration de votre trafic. C'est ma lecture opérationnelle de cette documentation : une fenêtre administrative ne constitue pas une garantie commerciale.

Un retour décidé après un an dépasse cette fenêtre. Je le préparerais comme un nouveau déménagement, avec un état de départ actualisé. Reprendre le tableau de correspondance d'il y a douze mois sans le contrôler serait, à mon avis, une mauvaise économie.

## Annuler dans Search Console ne suffit pas

La procédure officielle demande de retirer les anciennes redirections 301, d'installer des 301 du nouveau site vers l'ancien, puis d'annuler le déplacement dans la propriété d'origine. Google précise que des redirections maintenues peuvent continuer à orienter son traitement malgré l'annulation. [Source : procédure d'annulation Google](https://support.google.com/webmasters/answer/9370220?hl=fr#cancel).

Prenons un exemple fictif. A était le domaine historique, B celui du changement de marque. Pour revenir à A, je veux vérifier deux choses séparément : A sert effectivement le contenu attendu ; B conduit vers ce contenu. Je refuse une validation limitée à la page d'accueil.

Le piège serait de demander au prestataire de « remettre l'ancien site ». Quelle version ? Avec quelles pages ? Et que deviennent les contenus publiés uniquement sur B pendant l'année écoulée ?

## Le vrai travail porte sur ce qui a changé depuis le départ

Google demande de préparer une correspondance entre les anciennes adresses et leurs destinations. Son [guide des migrations](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes?hl=fr) inclut aussi les images et les documents téléchargeables dans les éléments à déplacer.

Pour un retour, je construirais trois listes :

- les pages présentes avant le premier départ, toujours utiles aujourd'hui ;
- les pages créées sur B, sans équivalent historique sur A ;
- les pages supprimées ou fusionnées depuis la première migration.

Cette séparation est ma méthode de préparation, pas une consigne nouvelle de Google. Elle oblige l'équipe à prendre une décision éditoriale pour chaque cas au lieu d'inverser aveuglément un fichier de redirections.

Je commencerais par **20 URL prioritaires**, choisies selon leur contribution commerciale et leur diversité : produits, catégories, articles, documents. Pour chacune, cinq éléments à relever : adresse actuelle, destination prévue, réponse HTTP finale, contenu effectivement présent et canonique déclarée. Cela donne **100 vérifications**, un échantillon proposé, pas un seuil officiel ni un audit complet.

## Une ancienne adresse ne dispense pas du traitement d'une migration

Google explique que le déplacement est traité URL par URL et nécessite une visite des anciennes et nouvelles adresses. Pour un site de taille moyenne, l'affichage progressif des nouvelles URL peut prendre plusieurs semaines ou davantage. [Source : déroulement d'une migration Google](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes?hl=fr#overview).

Je n'annoncerais donc aucune date de récupération des positions. Je fixerais plutôt des rendez-vous de contrôle, avec les mêmes pages suivies avant et après bascule. Ce calendrier servirait à repérer les erreurs, pas à fabriquer une promesse de reprise.

Autre précaution documentée : Google recommande de changer une chose à la fois, plutôt que de cumuler domaine, CMS et présentation. [Source : bonnes pratiques de migration](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes?hl=fr#best-practices).

Mon avis est net : **revenir doit résoudre un problème identifié**. Une marque abandonnée, une décision commerciale corrigée, un domaine devenu inadapté : cela se discute. Une courbe décevante sans diagnostic ne suffit pas. Avant de repartir vers A, je veux une réponse écrite : pourquoi cette destination est-elle meilleure pour l'entreprise, et qu'avons-nous vérifié pour ne pas répéter le premier départ ?
