---
title: "Google Business Profile : sécurisez vos alertes avant le 31 janvier"
description: "Google reporte la vérification Pub/Sub au 31 janvier 2027. Quels comptes contrôler pour éviter une interruption des notifications Business Profile ?"
date: "2026-12-15"
tags: ["seo", "actualite"]
---

Le **15 décembre 2026**, Google reporte au **31 janvier 2027** une échéance technique concernant les notifications Business Profile. Les intégrations doivent faire vérifier que leur topic Cloud Pub/Sub appartient au même projet Google Cloud que leur client OAuth. Sinon, la livraison des notifications vers les topics concernés sera interrompue. Le [journal officiel des API Business Profile](https://developers.google.com/my-business/content/latest-updates) confirme ce report.

Pour une agence qui centralise les alertes de ses établissements, le risque mérite un ticket maintenant. Mon avis : un tableau de suivi silencieux est bien plus dangereux qu'une erreur visible.

## Qui doit vérifier son installation ?

Cette annonce vise les **intégrations API utilisant Pub/Sub**, pas une nouvelle procédure de validation des fiches commerciales. Le [guide des notifications Google](https://developers.google.com/my-business/content/notification-setup) décrit notamment la remontée des nouveaux avis, des avis modifiés et des changements d'état d'un établissement.

Si votre suivi repose sur un prestataire, demandez-lui une preuve de conformité. Si vous exploitez votre propre connecteur, identifiez son responsable technique. Inutile de mobiliser tous les commerçants du réseau pour une opération qui relève de l'application.

L'enjeu SEO local est opérationnel : je veux savoir si l'équipe reçoit encore les événements qu'elle est censée traiter. L'annonce ne présente pas cette vérification comme un facteur de classement. Ne transformons pas un changement de sécurité en promesse de positions.

## Un délai supplémentaire, pas une exemption

Selon le [journal Google du 15 décembre](https://developers.google.com/my-business/content/latest-updates), le contrôle s'applique déjà aux configurations nouvelles ou modifiées. Pour les configurations existantes, la date limite passe du 15 décembre au 31 janvier.

Google demande de réenregistrer le réglage via `accounts.updateNotificationSetting`, avec `updateMask=pubsubTopic`, en utilisant les identifiants OAuth du projet propriétaire du topic. Une réponse `200 OK` valide cette propriété. L'erreur `400 INVALID_ARGUMENT`, accompagnée de `PUBSUB_TOPIC_NOT_IN_CALLER_PROJECT`, signale un décalage entre projets.

Je séparerais donc deux questions dans le ticket : la configuration est-elle acceptée, et les messages arrivent-ils effectivement dans notre outil ? Un développeur peut fermer la première sans avoir démontré la seconde.

## Deux projets ne nécessitent pas de tout déplacer

Le [guide Google des notifications interprojets](https://developers.google.com/my-business/content/cross-project-notifications) distingue le topic, qui doit être dans le projet du client OAuth, et les consommateurs des messages, qui peuvent rester ailleurs.

Google documente deux architectures : un abonnement situé dans le projet consommateur, ou un compte de service distant qui lit un abonnement du projet API. La migration proposée conserve l'ancien abonnement pendant le démarrage du nouveau, bascule les comptes Business Profile, puis attend le traitement des messages encore en transit avant de supprimer l'ancienne infrastructure.

Voilà le point à discuter avec l'équipe technique. Une séparation des projets n'est pas, à elle seule, une raison de reconstruire votre plateforme de gestion locale.

## Ma recette : contrôler six comptes avant généralisation

Je propose un lot de **6 comptes**, choisi pour couvrir vos configurations différentes. Ce nombre est une méthode de travail, pas une exigence Google. Prenez un compte historique, une intégration récente et les principaux prestataires concernés. Complétez avec les architectures réellement présentes chez vous.

Pour chacun, consignez quatre preuves :

- le projet propriétaire du client OAuth utilisé ;
- le nom complet du topic enregistré ;
- la réponse au réenregistrement, datée ;
- la réception puis le traitement d'un événement attendu.

Cela donne **24 points de contrôle** pour ce premier lot. Ne créez pas de faux avis pour tester. Préférez un événement légitime, documenté, puis rapprochez l'horodatage source de celui de votre outil. Notez séparément les comptes sans événement observable : ils restent à vérifier, pas automatiquement conformes.

La [référence de la méthode Google](https://developers.google.com/my-business/reference/notifications/rest/v1/accounts/updateNotificationSetting) précise qu'un compte ne dispose que d'un réglage de notification et d'un topic associé. Avant toute bascule, recensez donc les consommateurs existants. Je demanderais aussi une sauvegarde du réglage actuel et une procédure de retour documentée.

## Le livrable attendu avant fin janvier

Je ne demanderais pas un compte rendu de réunion. Je demanderais une liste : comptes vérifiés, comptes à migrer, réception démontrée ou encore non testée, responsable nommé.

Le report donne du temps pour travailler proprement. Utilisez-le pour prouver que les alertes arrivent, pas pour repousser le ticket au dernier vendredi de janvier.
