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

### requêtes de travail
cette formule du carnet permet de définir les colonnes pour le dataframe. cette version place dans autres tous les partis qui comprennent moins de 10 individus

``` sparql
def code_parti(p_uri):
    if p_uri == 'http://www.wikidata.org/entity/Q303745':
        # PS
        a = 'PS'
    elif g_uri =='http://www.wikidata.org/entity/Q385258':
        # UDC
        a = 'UDC'
    elif g_uri =='http://www.wikidata.org/entity/Q13850128':
        # PRD
        a = 'PRD'
    elif g_uri =='http://www.wikidata.org/entity/Q659461':
        # PDC
        a = 'PRD'
    elif g_uri =='http://www.wikidata.org/entity/Q659739':
        # Les Verts
        a = 'Verts'
    elif g_uri =='http://www.wikidata.org/entity/Q202638':
        # PLR
        a = 'PLR'
    elif g_uri =='http://www.wikidata.org/entity/Q667785':
        # PLS
        a = 'PLS'
    elif g_uri =='http://www.wikidata.org/entity/Q550295':
        # alliance des indépendants
        a = 'IND'
    elif g_uri =='http://www.wikidata.org/entity/Q545900':
        # PVL
        a = 'PVL'
    elif g_uri =='http://www.wikidata.org/entity/Q100934025':
        # le centre
        a = 'LC'
    elif g_uri =='http://www.wikidata.org/entity/Q151768':
        # parti bourgeois démocrate
        a = 'PBD'
    elif g_uri =='http://www.wikidata.org/entity/Q477228':
        # parti des paysans et artisans indépendants
        a = 'PAI'
    elif g_uri =='http://www.wikidata.org/entity/Q667718':
        # parti évangélique suisse
        a = 'PEV'
    else:
        # genre autre
        a = 'A'
    return a 
```