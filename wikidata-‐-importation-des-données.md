# wikidata - importation des données

Afin de simplifier les analyses sur ma population, j'ai choisi de créer un [carnet jupyterlab](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/import_wikidata.ipynb) dédié à la récupération de mes données sur wikidata, leur nettoyage et la création de tables dans ma base squlite studio. ce carnet est amené à évoluer au fur et à mesure de mon travail et des propriétés dont j'aurai besoin.

ce carnet fonctionne de manière très détaillé et par étapes afin de faciliter la reproduction de tables suivant d'autres propriétés. Ce carnet me permet également de faire de manière automatique les liens des fk entre mes différentes tables

Cette requête fonctionne comme le pieds de pivot de ma base de données et permet d'aller chercher les priorités dont j'ai besoin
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