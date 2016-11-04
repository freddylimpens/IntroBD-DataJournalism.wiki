# Ecriture dans une base de donnée SQL (2h)

Vous retrouverez les exemples ci-après dans le dossier `coursematerial`. Les instructions suivantes peuvent être exécutée dans n'importe quel environnement SQL dès lors qu'une base de donnée est créée (non couvert ici).

## Création d'une table
Le format à suivre est le suivant:

```sql
CREATE TABLE table_name
(
column_name1 data_type(size) constraint_name,
column_name2 data_type(size) constraint_name,
column_name3 data_type(size) constraint_name,
....
);
```

Un exemple :

```sql
CREATE TABLE etudiants_bd (
  id int,
  nom varchar(255),
  prenom varchar(255),
  email varchar(255)
);
```

## insertion de valeurs

```sql
INSERT INTO etudiants_bd
VALUES (1, 'bergson', 'henry', 'bergsonh@no-log.org')

INSERT INTO etudiants_bd (nom, email)
VALUES ('sartre', 'jps@gmail.com')
```

## Effacer des valeurs
```sql
DELETE FROM etudiants_cours_bd
WHERE nom LIKE 'sartre';
```

## Mise à jour des valeurs d'une ou plusieurs lignes

```sql
UPDATE etudiants_bd
SET id=2, prenom= 'jean paul'
WHERE nom LIKE 'sartre'
```

## Exercice de compréhension

Reprenez la base de données des précédentes séances.

- trouver les valeurs de population de la ville de 'VANDOEUVRE-LES-NANCY' et rajoutez les dans la table population
- trouver au moins 3 villes qui ont des redevables à l'ISF mais qui ne sont pas dans la table "population" (à faire pour l'entrainement chez vous)
- trouvez la valeur de population de la ville de Lille la plus à jour, et modifiez-la dans la table "population"

<!--

insert into population(dept,code_postal,commune,population)
values(21,21456,'VANDOEUVRE-LES-NANCY',235)

-->

<!-- FIXME : modify to work with datawrapper.de -->
## Exercice : Collecte et fusion de données réelles

Suivez les étapes ci-dessous et répondez aux questions ci-après.

- aller sur https://ressources.data.sncf.com
- récupérer le jeu de données "Baromètre satisfaction client en gare"
- ouvrir le fichier excel, récupérer (c/c) les valeurs des 2 colonnes : nom de la gare, valeur de satisfaction globale
- créer un fichier csv et y coller ces 2 col.
- récupérer le fichier "referentiel gare voyageurs" sur data.sncf.com
- utiliser un outils de conversion CSV to SQL pour générer le code SQL de chaque tableau (e.g [convertcsv.com](http://www.convertcsv.com/csv-to-sql.htm) ou [codebeautify.org/csv-to-sql-converter](http://codebeautify.org/csv-to-sql-converter))
- chargez ces 2 tableaux dans le client SQLiteMan en exécutant ligne à ligne les exports SQL générés précédemment
- opérer la fusion des 2 datasets ainsi créés en choisissant pour chaque jeux de données la colonne donnant le nom des gares
- effectuez une cartographie visualisant les gares ayant une valeur de satisfaction

** Questions **

- Renseignez le lien vers la cartographie que vous avez réalisée, puis répondez aux questions suivantes:
- Trouver des représentations qui permettent de visualiser instantanément les gares ayant le meilleure indice de satisfaction. inspecter les résultat, et compter combien de résultats sont affichés par rapport aux nombres de gares pour lesquelles vous avez un chiffre de satisfaction.
- Que constatez-vous ? Pourquoi ? (aidez-vous de requêtes SQL pour compter les résultats)

** Pour aller plus loin **

* Récupérer sur DataSncf.com le tableau indiquant les gares disposant d'un piano
* reprenez les données reliant le nom des gares,leur localisation, et la valeur de satisfaction pour chacune d'elle. Proposez une fusion avec les données de présences de piano. Etudiez quelle est la meilleure fusion de table à faire pour permettre une comparaison plus aisée.
* visualiser ces données sur datawrapper.de
