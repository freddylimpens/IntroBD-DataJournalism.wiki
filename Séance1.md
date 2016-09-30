# Séance 1. (2x2h) Collecter et Manipuler des données

Dans cette séance nous allons aborder la notion de données en explorant tout d'abord le monde de l'open data et des possibilités que cette tendance apporte. Nous aborderons ensuite les premières notions de représentation des données avant d'introduire un outils permettant de les manipuler et de les visualiser.  

## Les bases de données relationnelles
Une base de données est un dispositif technologique permettant de stocker et récupérer des données brutes. Sur internet, les informations délivrées *aux clients* (votre navigateur) par un *serveur* (ceux de Facebook, Google, Lemonde.fr, Wikipedia.fr, etc.) proviennent toujours d'une base de données:  
![](http://static.commentcamarche.net/www.commentcamarche.net/pictures/bdd-images-basecs.gif)  

 > **Intermède participatif** : Les bases de données sont présentes partout. Donner des exemples de domaines d'activités où dont utilisés des DB et pour quel type de données.  

Cette vision est cependant très schématique, le terme *"base de données"* étant très générique, car les bases de données sont maintenant organisés en des architectures très complexes et distribuées dans ce qu'on appelle le "cloud computing".

Malgré ces évolutions récentes, une base de donnée reste définie par son modèle de données détaillant les liens entre ses éléments à l'aide de "tableaux", exactement comme ceux que vous manipuler dans un logiciel de feuille de calcul. On les appelle plus souvent "tables" dans le jargon. Une table peut représenter par exemple un aspect d'une "entité" du modèle ou une "relation" entre les différentes entités. C'est précisément l'exploitation et la manipulation de ces relations que permettent les bases de données dites "relationnelles", inventées dans les années 70:

![](https://upload.wikimedia.org/wikipedia/commons/thumb/4/4c/Relational_key_SVG.svg/300px-Relational_key_SVG.svg.png)  

Tout repose ici sur l'usage d'une "clé unique" qui identifie chaque entité (ici des personnes que l'on décrit à travers différentes tables: une pour l'identité, une autre pour les coordonnées téléphoniques).   

Les bases de données relationnelles sont encore aujourd'hui incontournables et sont au coeur de nombreux logiciels très répandues comme WordPress, Drupal, WikiMedia, etc. et au coeur de nombreux sites web (libération.fr, tous les blogs, wikipedia.org, etc.). Cependant, de nouveaux formats et technologies de base de données sont apparues dans les années 90 afin d'optimiser la "portabilité" des données, c'est à dire le transfert aisé d'un serveur à un autre: XML, JSON, etc.

**En résumé**

- Les bases de données relationnelles sont une technologie utilisée pour "servir" les données à d'autres machines au sein d'un réseau (interne ou Internet).
- Les données de ces bases peuvent être publiées sous différents formats.  Nous allons voir que ces formats de données plus statiques sont utilisés pour diffuser des données, dans un mouvement encore en plein essor: l'OPEN DATA.

## Open Data et format de publication des données

Voyons d'abord quelques exemples de dépôts de données ouvertes (Open Data), puis nous passerons en revue les principaux format de représentation des données.

### Exemples de jeux de données

Exploration des différents jeux de données disponibles: sites institutionnels, opendata, etc.

- [**Data.Gouv.Fr**](https://www.data.gouv.fr). Exemples:  
- Répartition géographique des contribuables de l'Impot sur les grandes Fortunes [ISF en France](https://www.data.gouv.fr/fr/datasets/impot-de-solidarite-sur-la-fortune/)  
- Résultats des élections: [Présidentielles 2012](https://www.data.gouv.fr/fr/datasets/election-presidentielle-2012-resultats-572126/), Départementales, etc.  

- [DataFrance](http://datafrance.info/?utm_source=datagouv&utm_medium=datagouv&utm_campaign=reuse-global)  
- [**OPenData.EU**](https://open-data.europa.eu)
- **Sncf**: https://ressources.data.sncf.com/explore/  
Exemples:[Satisfaction Clients dans les gares](https://ressources.data.sncf.com/explore/dataset/barometre-client/?tab=metas), [Pianos dans les gares](https://ressources.data.sncf.com/explore/dataset/gares-pianos/)  

- **Nord - Pas de Calais** : http://opendata.nordpasdecalais.fr/  
donnnées "sociales" intéressantes par ex. [Développement Humain communal (IDH-4) pour l'année 2009](http://opendata.nordpasdecalais.fr/dataset/indicateur-de-developpement-humain-communal-idh-4-en-2009/resource/e0efab89-5e40-4d59-8b78-280a3edcff47)
- **Ville d'Issy les Moulinaux** : https://data.issy.com  

- [**INSEE**](http://www.insee.fr/fr/bases-de-donnees/): stat globales, données démographiques, stats économiques, etc.

- Données "citoyennes" [NosDonnées.fr](http://www.nosdonnees.fr/dataset)

Différents formats sont utilisés dans le domaine de l'OpenData. NOus avons vu ensemble cette séance.

### le .CSV (Comma Separated Value)

C'est un format texte, i.e ouvrable dans n'importe quel bon éditeur texte puisqu'il n'inclue pas de mise en forme à la différence des formats   traitement de text (ODT, DOC, etc). Un fichier CSV est essentiellement un tableau dans lequel:

- les valeurs pour les différentes colonnes sont séparés par un signe que l'on choisit la 1ère fois que l'on enregistre le fichier. Un conseil: éviter de choisir la `,` car en France c'est le signe qui sépare les décimales des nombres, donc il y a risque de se retrouver avec 2 colonnes différentes pour les entiers et le décimales d'un nombre à virgule, ex: 12,5 => 12 et 5 dans 2 colonnes séparées. Un signe couramment employé est le `;` ou la tabulation
- la 1ère ligne donne le nom des colonnes  

### le .XLS:

Le format Excel pour un tableur est très diffusé. Attention il faut très souvent retraiter ce format et extraire les données des feuillets en autant de fichier .CSV pour une exploitation des données.

### JSON (JavaScript Object Notation)
On sort de la représentation de type "tableau", mais le .JSON est le format d'échange de données sur le Web par excellence, car c'est un format utilisable par des "machines" (une application Web par exemple). En JSON, les données sont représentées sous forme "d'objets" ayant différents "champs" décrivant les propriétés de chaque item. La grande différence avec les tableaux c'est qu'un champ peut être décrit avec plusieurs "sous-champs", ce qui se traduit plus difficilement avec un tableau.

## Notions de bases en SQL
Les bases du mot clés "SELECT" et les différents opérateurs logiques:
* =  
```sql
SELECT population FROM world
WHERE name = 'Italy'
```
!bien utiliser `''` pour les chaines de charactères

* opération sur les variables

```sql
SELECT ville, revenu/population FROM communes
  WHERE population > 1000 

SELECT ville, revenu/1000 FROM communes
  WHERE departement = 'Nord'

```

* < >, combinaison avec les opérateurs logiques AND et OR:  

```sql
 SELECT people, income, population, gdp
  FROM data
  WHERE income < 2000
    AND gdp > 5000000000

    SELECT people, income, population, gdp
     FROM data
     WHERE population > 100000000
       OR gdp> 20000000
```

* `LIKE, ILIKE` (idem, insensible à la casse) avec l'expression `%` pour indiquer "n'importe quel charactères", ici n'importe quel nom commançant par "G":
```sql
 SELECT name FROM world
  WHERE name ILIKE 'G%'

  SELECT name FROM world
   WHERE name ILIKE '%Republic%'

```  
!Attention! Certaines versions du langage SQL ne connaissent pas la commande `ILIKE` et dans ce cas la commande LIKE ignore la casse.

* `IN` pour sélection de valeurs dans une liste:
```sql
 SELECT name, population FROM world
  WHERE name IN ('Denmark', 'Finland', 'Norway', 'Sweden') 
```



## Exercices d'application

- http://sqlzoo.net/wiki/SELECT_basics
- http://sqlzoo.net/wiki/SELECT_from_WORLD_Tutorial
