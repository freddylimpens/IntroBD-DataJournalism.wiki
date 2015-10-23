## Notions de SQL couvertes en cours

* `COUNT`: sert à comptabiliser les résultats d'une requête SQL
`SELECT COUNT(*) FROM satisfaction_globale   
WHERE satisfaction IS NOT NULL`  

* `AS` : "alias" pour une variable donnée:  
`SELECT (satisfaction_globale - 7.4) AS ecart, gare FROM sncf_2014_merge where satisfaction_globale is not null`

* `ORDER BY`:  
`SELECT gare, satisfaction_globale FROM sncf_2014_merge  
WHERE satisfaction_globale is not null ORDER BY satisfaction_globale DESC `

## Analyse et publications de données
### Rappels de statistiques
Révisions de notions statistiques:
* moyenne
* médiane
* écart-type
* étendue  

###Interprétation sur jeu de données Satisfaction globale SNCF
* Calculer les valeurs ci-dessus sur tableur avec les valeurs de satisfaction globales des gares SNCF.
* Sur CartoDB, avec un jeu de données fusionnant la satisfaction et la présence ou non de piano dans les gares, vérifier si il y a une corrélation entre une *bonne* satisfaction (selon les critères discutés ci-dessu) et la présence d'un piano: Peut-on dire que:
* parmis les gares qui ont un piano, y'en a t'il plus qui sont satisfaisantes ou non satisfaisantes ?
* il y a corrélation entre la présence d'un piano et une bonne satisfaction ? 
