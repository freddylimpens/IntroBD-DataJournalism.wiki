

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

# Exercices d'application

<!-- FIXME : modify to work with datawrapper.de -->

## Collecte et fusion de données réelles

Suivez les étapes ci-dessous et répondez aux questions ci-après.

- aller sur https://ressources.data.sncf.com
- récupérer le jeu de données "Baromètre satisfaction client en gare"
- ouvrir le fichier excel, récupérer (c/c) les valeurs des 2 colonnes : nom de la gare, valeur de satisfaction globale
- créer un fichier csv et y coller ces 2 col.
- récupérer le fichier "referentiel gare voyageurs" sur data.sncf.com
- normalement le fichier est géocodé par rapport à la colonne "commune", sinon, le faire manuellement en cliquant sur le bouton orange "geo" a côté de la colonne the_geom
- opérer la fusion des 2 datasets ainsi créés en choisissant pour chaque jeus de données la colonne donnant le nom des gares
- une fois la fusion effectuée, faite la requête SQL permettant de ne voir que les gares qui ont un chiffre de satisfaction:  
`
SELECT * FROM voyageurs_merge WHERE satisfaction_globale IS NOT NULL
`

** Questions **

- Renseignez le lien vers la cartographie que vous avez réalisée, puis répondez aux questions suivantes:
- Trouver des représentations qui permettent de visualiser instantanément les gares ayant le meilleure indice de satisfaction. inspecter les résultat, et compter combien de résultats sont affichés par rapport aux nombres de gares pour lesquelles vous avez un chiffre de satisfaction.
- Que constatez-vous ? Pourquoi ? (aidez-vous de requêtes SQL pour compter les résultats)

## Visualisation


* Récupérer sur DataSncf.com le tableau indiquant les gares disposant d'un piano
* reprenez la carte de la séance1 et ajouter un layer avec les données de présences de piano
* étudiez quelle est la meilleure fusion de table à faire pour permettre une comparaison plus aisée  
