---
title: "GitHub Pages et SEO : gardez l’hébergement, choisissez votre domaine"
description: "John Mueller invite à distinguer GitHub Pages et domaine github.io. Comment choisir son adresse et vérifier les projets concernés sans promesse SEO."
date: "2026-12-30"
tags: ["seo", "actualite"]
---

Dans la veille SEO de ce **30 décembre 2026**, un échange de John Mueller mérite mieux qu'un titre alarmiste sur GitHub. Le sujet : un site publié sur GitHub Pages dont le propriétaire signale un sitemap illisible par Google. La [réponse originale sur Reddit](https://www.reddit.com/r/SEO/comments/1yvn062/sitemap_refuses_to_be_read_by_google/) invite à envisager un domaine personnel, tout en conservant le même hébergement.

Ma lecture : **ne confondez pas le service qui publie vos fichiers avec l'adresse sur laquelle vous construisez votre visibilité**. Acheter un serveur ailleurs serait ici une réponse précipitée.

## Ce que Mueller dit, et ce qu'il ne démontre pas

Mueller explique que des contenus douteux hébergés sur les domaines GitHub peuvent conduire Google à davantage de prudence. Il évoque un sitemap potentiellement inutilisé, voire non lu. Il relève aussi un problème de nom : « asbestos removal » correspond à une recherche concurrentielle qui ne décrit pas vraiment cette page de fan. Ces deux remarques figurent dans son [commentaire public](https://www.reddit.com/r/SEO/comments/1yvn062/sitemap_refuses_to_be_read_by_google/).

Je n'en déduirais ni une pénalité générale contre GitHub Pages, ni une garantie d'indexation après achat d'un domaine. L'échange ne fournit aucun test comparatif permettant de mesurer cet effet. Vendre une hausse de trafic sur cette base serait inventer un résultat.

## Garder GitHub Pages, changer l'adresse publique

La [documentation officielle GitHub](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages) confirme qu'un domaine personnalisé peut remplacer l'adresse par défaut. Elle accepte le domaine racine comme les sous-domaines. Pas besoin de refaire le site pour cette seule raison.

Pour un nouveau portfolio professionnel ou une documentation appelée à durer, je choisirais donc l'adresse définitive avant de diffuser les premiers liens. Pour un site existant, je demanderais d'abord son historique de trafic et la liste des pages réellement utiles. Une remarque sur Reddit ne justifie pas, à elle seule, de bouleverser un site qui fonctionne.

L'arbitrage que je proposerais au client est simple : souhaitons-nous seulement publier ce projet, ou voulons-nous développer une présence durable sous un nom que nous contrôlons ? Les deux objectifs sont légitimes. Ils ne demandent pas forcément la même décision.

## Le détail oublié : les autres dépôts

GitHub documente un comportement à vérifier avant toute bascule : le domaine personnalisé d'un site utilisateur ou d'organisation s'applique par défaut aux sites de projets du même compte. Un dépôt peut disposer de son propre domaine pour remplacer ce comportement. C'est précisé dans la section [utilisation sur plusieurs dépôts](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/about-custom-domains-and-github-pages#using-a-custom-domain-across-multiple-repositories).

Voilà où je concentrerais la recette. Pas uniquement sur la page d'accueil.

Je propose un échantillon de **12 URL** : l'accueil, trois pages importantes et huit pages réparties entre les projets publiés. Ce nombre est une méthode de contrôle, pas une statistique Google. Pour chaque adresse, relever l'ancienne URL, la destination attendue, la destination obtenue et le résultat HTTP. Cela donne **48 valeurs à vérifier** avant de déclarer le changement terminé.

Si le compte contient moins de douze pages, contrôlez-les toutes. Si certains projets sont confidentiels ou indépendants, faites valider leur adresse par leur responsable avant de toucher au réglage global.

## Configurer dans le bon ordre

GitHub recommande d'abord de vérifier la propriété du domaine, puis de l'ajouter au dépôt avant de configurer le pointage DNS. Sa [procédure de configuration](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site) indique que la propagation DNS peut prendre jusqu'à **24 heures**. Pour un sous-domaine, le CNAME doit viser l'adresse du compte GitHub Pages, sans le nom du dépôt.

Autre point distinct : la vérification de propriété se réalise au niveau du compte ou de l'organisation, pas dans les paramètres du dépôt. GitHub demande de conserver l'enregistrement TXT pour maintenir cette vérification. La [procédure de vérification](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/verifying-your-custom-domain-for-github-pages) explique aussi son rôle contre la réutilisation du domaine par un autre utilisateur GitHub.

Je prévoirais donc un responsable nommé pour le domaine et un autre pour la publication, même si c'est la même personne. Puis je conserverais les résultats de recette avec la date du changement.

**Mon avis : garder un hébergement pratique est parfaitement défendable.** Ce que je refuse, c'est de présenter son nom comme un raccourci SEO. Décidez de votre adresse, vérifiez les projets qu'elle affecte, puis mesurez les résultats. Pas de promesse d'indexation automatique.
