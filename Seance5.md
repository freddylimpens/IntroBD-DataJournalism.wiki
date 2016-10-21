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


<!-- FIXME : modify to work with datawrapper.de -->
## Collecte et fusion de données réelles

Suivez les étapes ci-dessous et répondez aux questions ci-après.

- aller sur https://ressources.data.sncf.com
- récupérer le jeu de données "Baromètre satisfaction client en gare"
- ouvrir le fichier excel, récupérer (c/c) les valeurs des 2 colonnes : nom de la gare, valeur de satisfaction globale
- créer un fichier csv et y coller ces 2 col.
- récupérer le fichier "referentiel gare voyageurs" sur data.sncf.com
- opérer la fusion des 2 datasets ainsi créés en choisissant pour chaque jeus de données la colonne donnant le nom des gares
- une fois la fusion effectuée, faite la requête SQL permettant de ne voir que les gares qui ont un chiffre de satisfaction


** Questions **

- Renseignez le lien vers la cartographie que vous avez réalisée, puis répondez aux questions suivantes:
- Trouver des représentations qui permettent de visualiser instantanément les gares ayant le meilleure indice de satisfaction. inspecter les résultat, et compter combien de résultats sont affichés par rapport aux nombres de gares pour lesquelles vous avez un chiffre de satisfaction.
- Que constatez-vous ? Pourquoi ? (aidez-vous de requêtes SQL pour compter les résultats)

** Pour aller plus loin **

* Récupérer sur DataSncf.com le tableau indiquant les gares disposant d'un piano
* reprenez les données reliant le nom des gares,leur localisation, et la valeur de satisfaction pour chacune d'elle. Proposez une fusion avec les données de présences de piano. Etudiez quelle est la meilleure fusion de table à faire pour permettre une comparaison plus aisée.
* visualiser ces données sur datawrapper.de
