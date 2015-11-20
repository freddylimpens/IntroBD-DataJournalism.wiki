# Fusion de tables et reprise des éléments SQL déjà couverts (2x2h)

## NOtion de clé primaire "Primary Key"
Notion pivot dans la modélisation SQL, elle permet d'identifier de manière unique un enregistrement(une ligne) dans un tableau. On choisit comme clé primaire généralement un identifiant dont la forme est facilement "controlable":

* une référence dont la génération suit une règle précise, exemple: les 3 première lettre du prénom + le nom séparé par un `_` pour un tableau recensant des personnes.
* un identifiant sous forme d'un nombre entier, incrémenté automatiquement: c'est l'option généralement choisie, car simple et incluse dans le langage SQL




## Reprise des tables existantes
L'objectif est toujours de faire une fusion entre 2 tables afin de pouvoir retrouver la commune associée à un nom de gare dans notre table de satisfaction globale.

* Table de satisfaction des gares
* Table de références des gares SNCF de France

**Exercice:**    
Reprenez ces 2 tables dans le logiciel de Base de données en effectuant une conversion depuis la table CSV vers le code SQL correspondant
 
```sql

SELECT satisfaction_gares_sncf.Satisfaction_globale, gares_sncf.Commune, satisfaction_gares_sncf.Gare
FROM satisfaction_gares_sncf
INNER JOIN gares_sncf
ON Gare LIKE Intitulé_gare

```