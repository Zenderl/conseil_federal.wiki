# wikidata introduction

![conseil_national_diagram](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/conseil_national_diagram.png)


## présentation du projet et de la population
Le semestre de printemps 24 propose de faire de l'analyse de données en se basant sur la même population que le semestre d'automne 23. Dans mon cas, la population est trop faible pour que cela fonctionne et je me suis rabattue sur les membres du Conseil national né.e.s entre 1900 et 2000 (suivant les données disponibles). J'ai mis une limite à 1900, car depuis cette date je suis sure d'avoir assez d'informations et propriétés pour mes individus, par exemple l'appartenance à un parti politique n'est pas toujours représenté pour les individus antérieurs à cette date. Pour se faire, je me base sur wikidata, l'exercice devrait aussi se faire avec dbpedia mais je n'ai pas réussi à trouver des résultats pour ma population.

### informations sur la population

## création des bases de données
pour faciliter le travail et éviter de complexifier les différents carnets d'analyses, j'ai choisi de créer un carnet qui servirait de pivot pour toutes les recherches en important à un seul endroit les différents éléments nécessaire. les différentes étapes de travail sont décrites dans [ce carnet](notebooks_jupyter/wikidata_exploration/import_wikidata.ipynb), il est amené à évoluer en fonction des analyses réalisées et du développement de la base de données du Conseil national

cette requête a servit de base pour aller chercher sur wikidata les informations sur ma population.
``` sparql
SELECT DISTINCT ?item  ?itemLabel  ?gender ?birthYear ?partiUri
        WHERE {
            {
         
          {?item wdt:P39 wd:Q18510612} #p39 position held et Q18510612 pour conseil national
            UNION
            {?item wdt:P17 wd:Q39} # p17 country et Q39 switzerland
         
              }
          
          ?item wdt:P31 wd:Q5;  # Any instance of a human.
              wdt:P569 ?birthDate;
                wdt:P21 ?gender;
                wdt:P102 ?partiUri;
        BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?birthYear)
        FILTER(xsd:integer(?birthYear) > 1900 )

          SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
        } 
     ORDER BY ?birthYear
```

### nettoyage des données
Après avoir récupérer les données de ma population, il était important de pouvoir les nettoyer afin d'en faciliter la lecture et l'analyse. cela c'est présenté d'une part par la transformation des données en str pour les naissances en integer et d'autres part par la création de code pour les partis et le genre. ces codes permettent de faciliter la lecture et pour les partis en particulier d'être sur d'avoir un nom/code référencé dans la base de données. 

voilà la formule pour la transformation des chaines de caractères en integer 
``` sparql
def annee_naissance_int(annee_naissance):
    return int(annee_naissance)
```

voilà la formule utilisé pour coder le genre. le A permet de regrouper tous les individus ne s'identifiant ni homme ou femme. il n'y a actuellement aucune donnée de ce type pour ma population, mais comme la source de ma base de données est en constante évolution, j'ai déjà prévu un code qui prendrait en compte cette éventualité. 
``` sparql
 def code_genre(genre_uri):
    if genre_uri == 'http://www.wikidata.org/entity/Q6581097':
        # genre masculin
        a = 'M'
    elif genre_uri =='http://www.wikidata.org/entity/Q6581072':
        # genre féminin
        a = 'F'
    else :
        return 'A'
    return a  
```

Pour le code des partis, il se trouve sur la page de ce github dédié à son carnet.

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

