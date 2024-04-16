# mémento wikidata et dbpedia

## jupyterlab
quand on débute un carnet, il est important d'importer les librairies nécessaires aux requêtes. il faut ajouter à notre dossier local le document sparql_functions qui est importer dans les points de bases

``` sparql
from SPARQLWrapper import SPARQLWrapper, SPARQLWrapper2, JSON, TURTLE, XML, RDFXML

import pandas as pd
import matplotlib.pyplot as plt
import numpy as np

### Librairies déjà installées avec Python
import pprint
import csv
import sys

import sqlite3 as sql

import time
import datetime
from dateutil import parser

from importlib import reload
from shutil import copyfile

### Importer un module de fonctions crées ad hoc
##  ATTENTION : le fichier 'sparql_functions.py' doit se trouver 
#   dans un dossier qui se situe dans le chemin ('path') de recherche
#   vu par le présent carnet Jupyter afin que
#   l'importation fonctionne correctement

# Add parent directory to the path
sys.path.insert(0, '..')

### If you want to add the parent-parent directory,
sys.path.insert(0, '../..')


import sparql_functions as spqf
```

## requête wikidata
cette requête permet de demandes des informations sur les propriétés de ma population.
dans le langage sparql il ne faut pas oublier de mettre un ? davant les propriétés et les conditions principale (_where_) sont encadrées par {...}
on indique aussi une limite, ce qui permet de contenir le nombre de résultat d'une requête.

Je n'ai pas encore tout compris dans la construction d'une requête, cette page est amenée à se remplir davantage
``` sparql
SELECT DISTINCT ?item ?itemLabel ?itemDescription ?birthYear ?gender ?genderLabel ?position ?positionLabel ?startYear ?startTime ?endTime  
where {
?item wdt:P31 wd:Q5; # Any instance of a human.
p:P39 ?statement.
?statement ps:P39 wd:Q18510612;
ps:P39 ?position;
pq:P580 ?startTime;
pq:P582 ?endTime.
?item wdt:P569 ?birthDate.
?item wdt:P21 ?gender
BIND(REPLACE(str(?startTime), "(.)([0-9]{4})(.)", "$2") AS ?startYear)
BIND(REPLACE(str(?birthDate), "(.)([0-9]{4})(.)", "$2") AS ?birthYear)

FILTER (?startYear > '1950')

SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
}
ORDER BY ?startYear
LIMIT 1500
```

### requête pour la table person
cette requête permet de collecter les données pour créer une table personne pour ma population. Pour se faire, je vais chercher les conditions suivantes : item, nom, prénom, date de naissance, genre, genre uri
J'ai un problème avec la requête car

``` sparql
SELECT DISTINCT ?item ?nameLabel ?fisrtnameLabel  ?birthDate ?gender ?genderLabel
        WHERE {
            {
         
          {?item wdt:P39 wd:Q18510612} #p39 position held et Q18510612 pour conseil national
            UNION
            {?item wdt:P17 wd:Q39} # p17 country et Q39 switzerland
              }
          
          ?item wdt:P31 wd:Q5;  # Any instance of a human.
              wdt:P569 ?birthDate; # date de naissance 
                wdt:P734 ?name; # nom
                wdt:P735 ?fisrtname; # prénom
                wdt:P21 ?gender. #genre
        BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
        FILTER(xsd:integer(?year) > 1950 )
          
          SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
        } 
     ORDER BY ?year
```
### requête pour la table occupation
Cette requête permet de trouver les métiers de ma population
``` sparql
SELECT DISTINCT ?item ?occupation ?occupationLabel
        WHERE {
            {
         
          {?item wdt:P39 wd:Q18510612} #p39 position held et Q18510612 pour conseil national
            UNION
            {?item wdt:P17 wd:Q39} # p17 country et Q39 switzerland
              }
          
          ?item wdt:P31 wd:Q5;  # Any instance of a human.     
                wdt:P106 ?occupation; # occupation          
          SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
        } 
     ORDER BY ?year
```

### distribution naissance et genre
cette requête fait partie de l'exercice distribution des naissances. elle me permet de collecter les informations sur ma population en vue de réaliser des graphiques sur la répartition des naissances. il s'agit d'un exercice pour se familiariser avec l'analyse de données et les démarches à suivre. Pour mon travail, cette question n'a pas beaucoup de pertinence, car je ne propose pas une analyse de répartiton des naissances pour tous les individus, si on restreignait pour voir par région cela aurait plus de sens.
``` sparql
SELECT DISTINCT ?item  ?itemLabel  ?gender ?year
        WHERE {
            {
         
          {?item wdt:P39 wd:Q18510612} #p39 position held et Q18510612 pour conseil national
            UNION
            {?item wdt:P17 wd:Q39} # p17 country et Q39 switzerland, cet UNION permet de restreindre les résultats uniquement à la Suisse
              }
          
          ?item wdt:P31 wd:Q5;  # Any instance of a human.
              wdt:P569 ?birthDate;
                wdt:P21 ?gender. # cette condition est la plus intéressante car elle permet de faire le tri pour l'analyse
        BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
        FILTER(xsd:integer(?year) > 1950 )
          
          SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
        } 
     ORDER BY ?year
```