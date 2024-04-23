# wikidata introduction

## présentation du projet et de la population
Le semestre de printemps 24 propose de faire de l'analyse de données en se basant sur la même population que le semestre d'automne 23. Dans mon cas, la population est trop faible pour que cela fonctionne et je me suis rabattue sur les membres du Conseil national né.e.s entre 1900 et 2000 (suivant les données disponibles). J'ai mis une limite à 1900, car depuis cette date je suis sure d'avoir assez d'informations et propriétés pour mes individus, par exemple l'appartenance à un parti politique n'est pas toujours représenté pour les individus antérieurs à cette date. Pour se faire, je me base sur wikidata, l'exercice devrait aussi se faire avec dbpedia mais je n'ai pas réussi à trouver des résultats pour ma population.

### informations sur la population

## création des bases de données
pour faciliter le travail et éviter de complexifier les différents carnets d'analyses, j'ai choisi de créer un carnet qui servirait de pivot pour toutes les recherches en important à un seul endroit les différents éléments nécessaire. les différentes étapes de travail sont décrites dans [ce carnet](notebooks_jupyter/wikidata_exploration/import_wikidata.ipynb), il est amené à évoluer en fonction des analyses réalisées et du développement de la base de données du Conseil national

## propriétés de ma population
est-ce qu'il est nécessaire pour les analyses de mettre le nom/prénom des individu ou est-ce que leur ID suffit ?
dans le même genre, est-ce qu'il est pertinent de noter la date de naissance ou la langue ?
Je ne trouve pas d'infos dans wikidata sur la formation (certains on un lieu de formation mais c'est pas la majorité) ou l'occupation de ma population (ils sont presque tous mis comme politicien), ainsi que sur leur canton d'origine (ce sont les localités d'origine qui sont indiquées). ce manque de données peut me poser problème pour les analyses bivariées sur la répartition par canton, mais je peux voir pour me consacrer uniquement à la répartition par genre qui est documentée.

### de disposer d'une analyse de distribution de variables qualitatives dans le temps
On peut voir l'évolution des représentant.e.s par parti dans le temps
on a besoin des propriétés suivantes
* nom des parti P102
* date de début P580 (et date de fin P582 ?)
* nom P734
* prénom P735


### d'une ou plus analyses bivariées
Un exemple d'analyse bivariée serait de voir la répartition des femmes suivant les partis
on a besoin des propriétés suivantes 
* genre P21
* nom du parti P102
* nom P734
* prénom P735
* (date de naissance P569 ?)

Un autre exemple serait de voir la répartition des partis selon les cantons
on a besoin des propriétés suivantes 
* nom P734
* prénom P735
* nom du parti P102
* **canton** essayer de mettre pe electoral district P768
* langue P1412 (si on veut aller plus loin)

Si j'utilise que wikidata pour trouver des données, je peux remplacer l'analyse par canton en regardant la répartition linguistique suivant le parti.
on a besoin des propriétés suivantes
* nom P734
* prénom P735
* nom du parti P102
* langue P1412

### de connaître des relations directes entre personnes (ex.: étudiant/élève de ou semblable)
On peut essayer de voir qui était membre avec qui au Conseil national. c'est faible comme analyse, mais on est sur qu'il y a les données sur wikidata
on a besoin des propriétés suivantes
* nom P734
* prénom P735
* date de début P580
* date de fin P582
* mandat au CN P39

### de connaître des appartenance à des organisations
On peut regarder la participation à une organisation léguilative cantonale ou à un executif cantonal
on a besoin des propriétés suivantes 
* nom P734
* prénom P735
* mandat/occupation P39 (position held)
* **type de mandat**
* **canton** (est-ce que c'est important ou ca complique trop)
le problème c'est que wikidata ne donne pas d'infos sur les occupations politiques autres que conseil fédéral ou conseil national

### analyses multivariées

Un exemple d'analyse bivariée serait de voir la répartition des femmes suivant les partis et la région linguistique
on a besoin des propriétés suivantes 
* genre P21
* nom du parti P102
* nom P734
* prénom P735
* langue P1412
* (date de naissance P569 ?)

