# Wikidata diatribution des naissances

Le 1e exercice a effectuer demandait de faire une représentation et une distribution dans des graphiques de ma population suivant les dates de naissance et ensuite le genre. Le déroulement des différentes étapes se trouvent sur ce [document](https://github.com/Zenderl/conseil_federal/blob/main/data/conseil_national_import.db) et ci-dessous se trouvent les tableaux graphiques ainsi que des commentaires sur la population et les résultats.

## distribution des naissances par périodes de 10ans et selon le genre
![naissances_distribution_10ans_genre](https://github.com/Zenderl/conseil_federal/assets/147406985/d5f320a9-d346-49e7-9afa-631b7a1bc5d3)
Ce graphique représente la distribution de la population par genre et période de 10ans. Au vu de la période couverte par ma population (1950 à nos jours), il a été décidé de faire directement des coupures par 10ans et non par décennies de 25ans. On peut voir que la répartition de genre à tendance à s'applanir dans la dernière tranche (1980-1990). Il faut tenir compte pour les premières tranches que les femmes n'ont pas encore le droit de vote et que ce tableau représente les années de naissance et non une représentation d'une législature.

### distribution naissance et genre
cette requête permet de collecter les informations sur ma population en vue de réaliser des graphiques sur la répartition des naissances. Elle a servi de base au graphique ci-dessus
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