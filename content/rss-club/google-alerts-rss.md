---
title: Google Alerts et flux RSS
description: En utilisant les motifs des recherches Google avancées, il est possible de créer des alertes sur mesure auxquelles s’abonner par flux RSS.
date: 2026-12-15
---

Vous lisez probablement ce billet par flux RSS vu qu’il fait partie du [RSS Club](/rss-club/).

Si vous possédez un compte Google, vous pouvez créer des [alertes](https://www.google.ch/alerts?hl=fr).
Par défaut, elles sont envoyées à une adresse mail.

Mais, bonne nouvelle, vous pouvez aussi créer un flux RSS dans le champ *Envoyer à*.

## Configuration standard

En général, j’utilise la configuration:

- fréquence: une fois par jour maximum
- sources: automatique
- langue: français
- région: toutes les régions
- nombre de résultats: seulement les meilleurs résultats

## Configuration agressive

Si la veille doit être rapide et complète:

- fréquence: quand le cas se présente
- langue: toutes les langues
- nombre de résultats: tous les résultats

## Création de la requête

Tout l’enjeu de l’histoire, c’est de créer un motif de recherche efficace.
Le truc tout simple, c’est:

```
église protestante
```

Mais c’est courir le risque de recevoir plein de résultats erronés, parce que les pages comprennent un ou l’autre mot (ou les deux).

Il vaut donc la peine de raffiner un peu, par exemple:

```
"église protestante"
```

qui ne prendra en compte que les 2 mots ensemble (grâce aux guillemets).

Avec l’opérateur `|` (ou), ça devient vraiment intéressant avec les 4 expressions possibles:

```
"(église|paroisse) (protestante|réformée)"
```

Le mieux serait de créer quelque chose de plus universel avec la prise en compte des pluriels (et l’opérateur `OR` semble plus fiable que `|`).
L’expression suivante prend en compte 16 cas théoriques, avec les pluriels mal accordés:

```
"(église OR églises OR paroisse OR paroisses) (protestante OR protestantes OR réformée OR réformées)"
```

Et là, je dispose d’une [URL de flux RSS](https://www.google.ch/alerts/feeds/18109434014819604878/4345081698833414392) qui correspond à 4 recherches.

Vous pouvez bien entendu utiliser cette URL, tout en sachant que je peux la modifier en tout temps ou la supprimer.
La meilleure solution est donc de vous créer vos expressions de recherche.

Un truc intéressant, c’est de rechercher une expression, mais pas sur tous les sites.
Un exemple, rechercher toutes les pages qui portent à la fois EREN et Église (les majuscules ne sont pas prises en compte), mais pas sur le site eren.ch:

```
(église AND eren) -site:eren.ch
```

Vous avez compris, le truc, c’est comme pour les recherches Google avancées.
Mais avec l’idée de disposer d’un flux RSS sur mesure et évolutif.

----

Je suis prêt à vous aider à créer des recherches spécifiques.
Et je suis preneur de vos trucs et astuces si vous avez inventé une alerte pertinente.
