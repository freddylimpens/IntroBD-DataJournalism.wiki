# Notions de SQL
* `COUNT`: sert à comptabiliser les résultats d'une requête SQL
`SELECT COUNT(*) FROM satisfaction_globale   
WHERE satisfaction IS NOT NULL`  

* `AS` : "alias" pour une variable donnée:  
`SELECT (satisfaction_globale - 7.4) AS ecart, gare FROM sncf_2014_merge where satisfaction_globale is not null`

* `ORDER BY`:  
`SELECT gare, satisfaction_globale FROM sncf_2014_merge  
WHERE satisfaction_globale is not null ORDER BY satisfaction_globale DESC `

# Exercices avec données réelles

<!-- select COUNT(Intitulé_gare), Département from gares_sncf
GROUP BY (Département) -->

## Utilisation de données réelles

- Reprenez la base isf_population.sqlite
- Donnez la liste des 20 villes les plus peuplées
- Donnez la liste des 20 villes comptant le plus de contribuables de l'ISF
- donnez la liste des 100 villes concentrant le plus de redevables à l'ISF (calculez le nombre de redevables à l'ISF pour 1000 habitants). Exportez ce résultat dans un tableau CSV que vous allez visualiser

## Visualisation
-
- allez sur https://www.datawrapper.de
- créez une carte permettan de visualiser les 100 villes concentrant le plus la richesse
