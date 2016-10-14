# Notions de SQL
* `COUNT`: sert à comptabiliser les résultats d'une requête SQL
`SELECT COUNT(*) FROM satisfaction_globale   
WHERE satisfaction IS NOT NULL`  

* `AS` : "alias" pour une variable donnée:  
`SELECT (satisfaction_globale - 7.4) AS ecart, gare FROM sncf_2014_merge where satisfaction_globale is not null`

* `ORDER BY`:  
`SELECT gare, satisfaction_globale FROM sncf_2014_merge  
WHERE satisfaction_globale is not null ORDER BY satisfaction_globale DESC `

* `GROUP BY`:


# Exercices avec données réelles


## Utilisation de données réelles

- Reprenez la base isf_population.sqlite
- Donnez la liste des 20 villes les plus peuplées
- Donnez la liste des 20 villes comptant le plus de contribuables de l'ISF
- donnez la liste des 50 villes concentrant le plus de redevables à l'ISF (calculez le nombre de redevables à l'ISF pour 1000 habitants).
- Exportez ce dernier résultat dans un tableau CSV que vous allez visualiser:
    - depuis SQLiteMan, au dessus du tableau de résultat cliquez sur "Instantané de Table"
    - une fenêtre s'ouvre: cliquez maintenant sur "Exportez les données"
    - cochez "Exporter vers un fichier", puis choisissez un emplacement pour ce fichier  CSV
    - Ouvrez le fichier avec un éditeur de texte
    - Analyser la forme des résultats exportés: tout est par défaut considéré comme "chaine de charactère", même les valeurs numériques. Faite la transformation nécessaire à l'aide des fonction "recherche/remplacer". Attention aux espaces indésirables et assurez-vous que les données ont la forme:

```
string,num
valeur1,24
valeur2,37

```

## Visualisation

Vous allez créer une carte permettant de visualiser les 50 villes concentrant le plus la richesse, en mettant en évidence par la couleur ou la taille des points les différences entre les villes retenues dans cet échantillon

- allez sur https://www.datawrapper.de
- choisissez "create a map" de type "Symbol map"
- choisissez la france dans la liste des fonds de carte proposés
- ajoutez vos données "import your dataset"
- votre jeu de donnée n'est pas encore géolocalisé par Latitude et Longitude; vous allez le géocoder par le nom de lieu. Choisissez donc l'option appropriée
- téléversez votre fichier, et choisissez la bonne colonne pour la correspondance avec le nom de lieu
- Vérifier que le géocodage est bon en visualisant les points sur la carte. Sinon, recommencez depuis la 1ère étape
- vous pouvez aussi choisir de "mapper" la taille ou la couleur des points sur une des colommnes; choisissez la colonne la plus pertinente
- continuer en ajustant les paramètres de visualisation, notamment la graduation des couleurs en fonction de la valeur de concentration de richesse
- ajustez également la légende pour afficher au survol des points la nom de la commune et la valeur de concentration de richesse


## Pour aller plus loin

- Trouver la requête permettant de cumuler le nombre de redevables à l'ISF par département puis par région. Utilisez la function SUM et le mot clé GROUP BY.
- exporter ces 2 tableaux et faites en une visualisation sur datawrapper.de
