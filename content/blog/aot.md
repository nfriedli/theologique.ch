---
title: Bravo à l’AOT pour son prix mais pas pour son site
description: L’Atelier Œcuménique de Théologie de Genève est excellent mais son site est problématique. Il est malheureux de se desservir pour quelques détails techniques.
date: 2026-11-23
images: 
- https://cdn.pixabay.com/photo/2023/08/12/22/18/calvin-college-8186528_1280.jpg
aliases: ["/aot/"]
---

Le [Prix Oecumenica](https://agck.ch/fr/prix-oecumenica/) vient d’être [décerné à l’AOT](https://epg.ch/blog/prix-oecumenica-2026-decerne-aot/) (Atelier Œcuménique de Théologie) de Genève.
D’après tout le bien que j’ai toujours entendu de cette institution, c’est amplement mérité.
Bravo!

Je me suis donc rendu sur le site de l’AOT que je n’avais plus visité depuis longtemps.
En navigant, je me suis aperçu que l’URL ne changeait pas.
C’est pour le moins suspect.

## Cohabitation de sites

En réalité, la page d’accueil de l’AOT est double, c’est un «bricolage».
Techniquement, c’est assez clair:

- la page <https://www.aotge.ch/> ce n’est en réalité qu’un «cadre transparent» (iframe)
- qui affiche <https://aotge.clubdesk.com/>

C’est une astuce que je ne recommande pas du tout pour le référencement.
Surtout qu’il existe encore de nombreuses pages de l’ancien site en ligne et référencées.

On en trouve une liste facilement avec une recherche de type [`site:aotge.ch`](https://www.google.com/search?q=site%3Aaotge.ch).
Que se passe-t-il si je m’inscris avec ce [formulaire](https://www.aotge.ch/site/pre-inscription.php)?
Je n’en sais rien.

En continuant ma navigation, je trouve un autre [site créé pour les 50 ans de l’association](https://aotge50.wixsite.com/50ansaot).
C’est peu clair, même si ce site précis a une autre fonction que l’on peut comprendre.

## Problèmes concrets

Évidemment, ces remarques sont assez techniques, et il n’est pas certain que les recherches de type `site:aotge.ch` soient fréquentes.
Mais il est facile de tomber sur des contenus caducs sans faire de recherches spécifiques.

Avec, par exemple `anne carron aot`, je tombe sur un extrait IA (intelligence artificielle) dans la SERP (page des résultats de recherche de Google) qui me dit:

> Anne Carron est présidente de l’Atelier Œcuménique de Théologie (AOT) à Genève.
>
> **Rôle à l’AOT:** Elle préside le comité de l’Atelier Œcuménique de Théologie (AOT), après y avoir suivi le parcours de formation théologique de deux ans.

Pourtant, sur la [page actuelle](https://aotge.clubdesk.com/association) qui présente le comité, je ne l’y trouve plus.
Alors qu’elle est bien présente sur la [page historique](https://www.aotge.ch/site/comite.php).

Là, on n’est plus dans des recherches spécifiques, mais des usages concrets et basiques de Google et compagnie.

Si j’essaie une requête encore plus simple (`aot geneve`), j’obtiens la bonne page d’accueil.
Mais aussi toute une liste de liens directs qui sont caducs.
Ils sont tous issus du répertoire `www.aotge.ch/site/`, c’est-à-dire de l’ancien site.

L’IA de Google Gemini, quand je demande «Qui préside l’AOT de Genève?», me dit:

> L’Atelier Œcuménique de Théologie (AOT) de Genève est présidé par Robin Bleeker (protestant), secondé par Monika Storni en tant que vice-présidente.

Ce qui est correct.
Mais elle me dit aussi, dans la même réponse:

> Par ailleurs, la codirection pédagogique de l’institution est assurée conjointement par: 
>
> - Georgette Gribi (codirectrice protestante)   
> - Le Père Bruno Füglistaller sj (codirecteur catholique)  

Ce qui est faux!

## Conclusion

Techniquement, tout cela n’est pas très difficile à corriger. 
Il suffit de faire du site généré chez ClubDesk un vrai site sans `iframe`.
Comme son contenu est bon, c’est parfait.
Et surtout de désindexer (via la Google Search Console) et supprimer l’ancien site en redirigeant les vieilles URL.

Ce que je dis depuis 10+ années, c’est qu’il faut absolument des **données cohérentes en ligne**.
C’est nécessaire pour les internautes, les moteurs de recherche et, désormais, les IA génératives.
Rendre justice au bon travail d’une association, c’est aussi lui donner toutes ses chances sur le web.

J’en profite pour rappeler que **ce que je vois n’est pas la réalité de ce qui est en ligne**.
Les moteurs de recherche et les IA voient plus que moi, mieux que moi, autre chose que moi.
Comme ce sont ces outils qui renvoient aujourd’hui la majorité des réponses aux internautes, nous avons besoin de plus de clarté.
Sans tarder.

