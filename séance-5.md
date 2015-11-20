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