# Fusion de tables et reprise des éléments SQL déjà couverts (2x2h)

## NOtion de clé primaire "Primary Key"
Notion pivot dans la modélisation SQL, elle permet d'identifier de manière unique un enregistrement(une ligne) dans un tableau. On choisit comme clé primaire généralement un identifiant dont la forme est facilement "controlable":

* une référence dont la génération suit une règle précise, exemple: les 3 première lettre du prénom + le nom séparé par un `_` pour un tableau recensant des personnes.
* un identifiant sous forme d'un nombre entier, incrémenté automatiquement: c'est l'option généralement choisie, car simple et incluse dans de nombreuses variantes du langage SQL.

**Exemple** Création d'une table avec ID comme clé primaire et auto-incrémentée:**

```sql
CREATE TABLE Persons
(
**ID int NOT NULL AUTO_INCREMENT,**
LastName varchar(255) NOT NULL,
FirstName varchar(255),
Address varchar(255),
City varchar(255),
** PRIMARY KEY (ID) **
)
```

**Exemple 2** En SQLite (avec le logiciel de BD SQLiteMan e.g):

```sql
CREATE TABLE etudiants_bd (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  nom  varchar(255),
  prenom varchar(255),
  email varchar(255)
);
``` 

** Intérêt ** si on ajoute 2 fois les mêmes valeurs, on aura 2 ids différents ce qui simplifie la suppression des doublons. Ce principe est normalement systématique dans toute base SQL bien formée.

## Contrainte d'unicité

Si on souhaite cependant éviter à tout prix d'avoir certaines valeurs en double (un email par exemple), on peut rajouter la contrainte `UNIQUE`:

```sql
CREATE TABLE etudiants_bd (
  id INTEGER PRIMARY KEY,
  nom varchar(255),
  prenom varchar(255),
  email varchar(255) UNIQUE
);
```

Maintenant, si j'ajoute une ligne avec le code suivant:

```sql
INSERT INTO etudiants_bd (nom, prenom, email)
VALUES ('bergson', 'henry', 'bergsonh@no-log.org')
```

Et que plus tard, j'ajoute à nouveau un enregistrement avec le même email (sans le prénom par exemple):
```sql
INSERT INTO etudiants_bd (nom, email)
VALUES ('bergson', 'bergsonh@no-log.org')
```
Alors j'aurai un message d'erreur du type:
```
Query Error: UNIQUE constraint failed: etudiants_bd.email
```

## Reprise des tables existantes
L'objectif est de faire une fusion entre 2 tables afin de pouvoir retrouver le nom de la commune associée à un nom de gare dans notre table de satisfaction globale.

* Table de satisfaction des gares
* Table de références des gares SNCF de France

**Exercice:**    
Reprenez ces 2 tables dans le logiciel de Base de données en effectuant une conversion depuis la table CSV vers le code SQL correspondant (vous pouvez utiliser e.g le site [convertcsv](http://www.convertcsv.com/csv-to-sql.htm))

## Fusion de tables

### Fusion simple
Si on prend la table rassemblant les emails des étudiants de notre cours Programmation Créative:
```sql
CREATE TABLE prog_crea_etu (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  email varchar(255) UNIQUE
);
```
On peut récupérer les noms prénoms des étudiants qui suivent le cours Programmation Créative:

```sql
select etudiants_bd.nom, etudiants_bd.prenom, etudiants_bd.email
FROM etudiants_bd
INNER JOIN prog_crea_etu
ON etudiants_bd.email = prog_crea_etu.email
```
Si on fait un export CSV, on pourra avoir les données suivantes:

```csv
"nom", "prenom", "email"
"bergson", "henry", "bergsonh@no-log.org"
"cash", "johnny", "cash@gmail.com"
"kuti", "fela", "fela@kuti.com"

```

### Application données SNCF
Refaite de la même manière, la fusion de table qui permettait d'avoir une table avec les données suivantes à partir des tables de satisfaction globale et de références des gares SNCF:

- Nom de gare
- commune de la gare
- mesure de satisfaction globale de la gare

<!--
```sql
SELECT satisfaction_gares_sncf.Satisfaction_globale, gares_sncf.Commune, satisfaction_gares_sncf.Gare
FROM satisfaction_gares_sncf
INNER JOIN gares_sncf
ON Gare LIKE Intitulé_gare
```
-->

## TP
Sur la thématique de votre choix, construisez 2 tables sur SQLiteMan comportant des données  complémentaires. Proposer une fusion, exportez-la dans une table CSV