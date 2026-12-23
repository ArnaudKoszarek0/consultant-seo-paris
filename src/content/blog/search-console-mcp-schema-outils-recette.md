---
title: "Search Console MCP : vérifier les outils avant le reporting"
description: "Deux outils MCP Search Console vérifiés le 23 décembre 2026. Schémas, limites et huit contrôles avant de connecter les rapports de vos clients."
date: "2026-12-23"
tags: ["seo", "actualite"]
---

Le 23 décembre 2026, nous avons interrogé l'adresse MCP de Search Console sur les serveurs de Google. Résultat : **deux outils déclarés**, `sites_list` et `query`. Pas de communiqué de lancement trouvé. Pas d'entrée Search Console dans la [liste officielle des produits MCP](https://docs.cloud.google.com/mcp/supported-products), consultée le même jour.

Mon sujet n'est pas de brancher un assistant supplémentaire. C'est de savoir ce qu'on peut réellement lui demander, sans confondre une interface accessible avec un service documenté pour la production.

## Deux outils annoncés, pas toute la Search Console

Notre contrôle a envoyé une requête JSON-RPC `tools/list` à l'[adresse hébergée par Google](https://searchconsole.googleapis.com/mcp). Cette découverte a fonctionné sans jeton d'accès. Elle expose un catalogue et des schémas techniques, pas les statistiques privées d'un site.

`sites_list` se présente comme un outil permettant de récupérer les propriétés accessibles au compte authentifié. `query` annonce la consultation des clics, impressions, CTR et positions. Les deux portent l'annotation `readOnlyHint: true`. Aucun outil d'inspection d'URL ni de gestion des sitemaps ne figure dans la réponse obtenue.

La limite du test est nette : **nous avons vérifié le catalogue, pas une extraction authentifiée**. Affirmer que tous les rapports fonctionnent serait aller plus loin que les preuves.

C'est déjà une distinction utile pour une agence. Un commercial peut promettre un assistant qui explique les performances. Il ne devrait pas vendre un audit complet d'indexation sur la seule présence de ces deux outils.

## Le piège discret : copier les paramètres de l'API

Le schéma renvoyé par l'endpoint emploie des valeurs en majuscules. Pour le type de recherche web, il déclare `WEB`. Pour les données finalisées, `FINAL`. Pour une dimension de page, `PAGE`. Source : réponse `tools/list` du serveur Google, relevée le 23 décembre.

La [référence REST Search Analytics](https://developers.google.com/webmaster-tools/v1/searchanalytics/query) documente de son côté `web`, `final` et `page`. Même intention, représentation différente. REST indique que `dataState` ignore la casse ; cela ne dispense pas de respecter les valeurs du schéma MCP.

Ne recopiez donc pas aveuglément un ancien corps JSON dans un appel MCP. Je recommande de construire une correspondance explicite entre les deux interfaces, puis de valider les arguments contre le schéma effectivement découvert. Un assistant qui improvise une valeur plausible n'a rien prouvé.

Autre détail : le catalogue annonce une limite de **25 000 lignes par requête**, avec 1 000 par défaut. L'API documentée précise qu'elle ne garantit pas toutes les lignes disponibles, mais les principales. Changer d'interface ne suffit pas à démontrer que cette limite disparaît.

## Ma recette avant de connecter un reporting client

Je propose une vérification en **huit contrôles**, à réaliser sur une propriété autorisée. Ce protocole est une recommandation, pas un benchmark déjà exécuté.

1. Enregistrer le catalogue d'outils, la date et les schémas reçus.
2. Vérifier que les deux outils attendus sont présents, sans supposer d'autres capacités.
3. Obtenir l'identifiant exact de propriété, plutôt que le reconstruire à partir du domaine.
4. Fixer une période ancienne de sept jours, pour éviter les données encore partielles.
5. Demander les clics quotidiens avec des paramètres explicites, puis reproduire la demande dans l'API documentée.
6. Refaire la comparaison avec un regroupement par page et le même mode d'agrégation.
7. Tester une deuxième page de résultats si la première atteint la limite choisie.
8. Conserver les réponses brutes et documenter tout écart avant de générer une synthèse.

Pour moi, la condition de passage est simple : aucun écart inexpliqué sur les clics comparés à périmètre identique. Si les paramètres diffèrent, on corrige le test. On ne demande pas au modèle de raconter pourquoi les chiffres seraient tout de même cohérents.

## Lecture seule ne veut pas dire données sans importance

Google distingue les autorisations de lecture et d'écriture dans sa [documentation OAuth Search Console](https://developers.google.com/webmaster-tools/v1/how-tos/authorizing). Pour un essai analytique, je retiens le périmètre `webmasters.readonly` et un compte limité aux propriétés nécessaires. L'annotation du catalogue ne remplace pas les droits accordés.

Avant toute connexion, je veux aussi savoir où partent les réponses : application cliente, fournisseur du modèle, journaux conservés. Lire des données commerciales reste un accès à encadrer.

**Ma position : tester ce MCP, oui ; remplacer immédiatement une chaîne de reporting vérifiée, non.** Gardez l'extraction documentée disponible. Le jour où un outil change de nom ou de schéma, votre rapport mensuel doit encore sortir avec des chiffres contrôlables.
