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
