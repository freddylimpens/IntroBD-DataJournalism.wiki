## Rappel des notions de bases en SQL
Les bases du mot clés "SELECT" et les différents opérateurs logiques:
* =  
```sql
SELECT population FROM world
WHERE name = 'Germany' 
``` 
!bien utiliser `''` pour les chaines de charactères
* opération sur les variables  
`` SELECT name, gdp/population FROM world
  WHERE area > 5000000 ``
* < >, combinaison avec les opérateurs logiques AND et OR:  
`` SELECT name , continent, gdp
  FROM world
  WHERE area < 2000
    AND gdp > 5000000000 ``

* LIKE, ILIKE (idem, insensible à la casse) avec l'expression `%` pour indiquer "n'importe quel charactères", ici n'importe quel nom commançant par "G":
`` SELECT name FROM world
  WHERE name ILIKE 'G%' ``  
!Attention! Certaines versions du langage SQL ne connaissent pas la commande `ILIKE` et dans ce cas la commande LIKE ignore la casse. 
* IN pour sélection de valeurs dans une liste:
`` SELECT name, population FROM world
  WHERE name IN ('Denmark', 'Finland', 'Norway', 'Sweden') ``

Détails et exercices en lignes sur http://sqlzoo.net/wiki/SELECT_basics (séance2) et sur http://sqlzoo.net/wiki/SQLZOO:SELECT_from_WORLD_Tutorial (séance3)
Vous êtes vivement encouragé-e-s à faire [le quizz](http://sqlzoo.net/wiki/SELECT_Quiz) pour valider vos acquis. Pour vous entrainer sur les notions basiques couvertes ici, vous trouverez dans [le dépôt de fichier](https://github.com/freddylimpens/IntroBD-DataJournalism) le corrigé pour le tutoriel suivant [SELECT from Nobel table](http://sqlzoo.net/wiki/SELECT_from_Nobel_Tutorial)

## Exercice sur CartoDB

* Récupérer sur DataSncf.com le tableau indiquant les gares disposant d'un piano, chargez le sur cartoDB
* reprenez la carte de la séance1 et ajouter un layer avec les données de présences de piano
* étudiez quelle est la meilleure fusion de table à faire pour permettre une comparaison plus aisée  