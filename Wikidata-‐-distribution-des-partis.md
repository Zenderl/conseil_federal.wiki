# Wikidata - distribution des partis
cette page permet de documenter le carnet jupyterlab sur la distribution des partis dans ma population. l'idée est de réaliser une variable qualitative univariée en premier lieu, puis bivariée en prenant en compte la région linguistique ou le genre. 

## variable qualitative - nom du parti
le 1e test s'intéresse à la distribution de ma population suivant les différents partis. Pour ce faire, j'ai besoin d'aller chercher les propriétés relatives aux noms des partis sur wikidata (P102). Cette requête permet de récupérer des données pour les noms des partis et les dates de naissances.

``` sparql
SELECT DISTINCT ?item ?itemLabel ?parti ?partiLabel
        WHERE {
            { 
          {?item wdt:P39 wd:Q18510612} #p39 position held et Q18510612 pour conseil national
            UNION
            {?item wdt:P17 wd:Q39} # p17 country et Q39 switzerland, cet UNION permet de restreindre les résultats uniquement à la Suisse
              }
          
?item wdt:P31 wd:Q5;  # Any instance of a human.
     wdt:P569 ?birthDate;
     wdt:P102 ?parti.
          
        BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
        FILTER(xsd:integer(?year) > 1900 )
          
          SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
        } 
     ORDER BY ?year
```