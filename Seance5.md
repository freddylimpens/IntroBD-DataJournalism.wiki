Séance 5
----------

## Rappels de notions de SQL

[Using_SUM,_Count,_MAX,_DISTINCT_and_ORDER_BY](http://sqlzoo.net/wiki/Using_SUM,_Count,_MAX,_DISTINCT_and_ORDER_BY)


## Fusion de données

Pour ce faire on utilise le mot clé JOIN

http://sqlzoo.net/wiki/SELECT_.._JOIN

```SQL

select population.commune, isf_france.nb_redevables, population.population
from population  JOIN isf_france
ON isf_france.commune LIKE population.commune
```

** Exercice **

Réalisez cette requête et observer la différence intrduite par l'usage de `LEFT JOIN`; essayez en alternant les positions du nom des tables autour du mot clé `LEFT JOIN`


## Exercices d'application

**Reprise de la séance précédente**

reprendre les données decrites dans l'exercice de [la séance 3&4](Séance3&4.md)

- Trouver la requête permettant de cumuler le nombre de redevables à l'ISF par département puis par région. Utilisez la function SUM et le mot clé GROUP BY.
- Proposez une fusion entre la table Indice de développement humain "idh_npdc" et la table "population". Y'a t'il une corrélation possible ? Modifiez la requête pour appuyer votre démonstration.
- Même exercice avec les tables "isf_population" et "idh_npdc".

- Parmis les résultats ci-dessus, choisissez-en 2 que vous visualiserez en carte ou en tableau sur datawrapper.de
-
