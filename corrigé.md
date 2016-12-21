# Requêtes sur les tables isf, population et idh

Basée sur la base de données[ isf_population.sqlite](https://github.com/freddylimpens/IntroBD-DataJournalism/blob/master/example_data/isf_population.sqlite)

```sql
select commune, ((nb_redevables*1000)/population) as concentration_richess from isf_population
group by commune
order by concentration_richess Desc
limit 50

select commune , region , departement , sum(nb_redevables) as cr from isf_france
group by region
order by cr desc

```

Fusion à 3 tables

```sql

select population.commune, isf_france.nb_redevables, population.population,  isf_france.nb_redevables*1000/population.population, idh_npdc.idh
from population JOIN isf_france, idh_npdc
ON isf_france.commune LIKE population.commune and isf_france.commune like idh_npdc.nom_commune
order by idh desc
```

Trouvez les villes avec redevables ISF qui n'ont pas de valeur de population

```sql
select isf_france.commune, population.commune, isf_france.nb_redevables, population.population
from isf_france LEFT JOIN population  
ON isf_france.commune LIKE population.commune
where population is null
```

# Requêtes sur les données Gares Sncf

voir dossier [example_data/gares_sncf-satisfaction-pinao](https://github.com/freddylimpens/IntroBD-DataJournalism/tree/master/example_data/gares_sncf-satisfaction-pinao)
