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

code lieu de naissance 
```sparql
def code_lieu(lieu_naissance_uri):
    if lieu_naissance_uri == 'http://www.wikidata.org/entity/Q72':
        # zurich
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70115':
        # ollon
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q7133	':
        # grosswangen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69126':
        # möhlin
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64982':
        # fahrwangen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q40120':
        # luino
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68015':
        # roggwil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70586':
        # Lussery-Villars
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q10317':
        # fraubrunnen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q182806':
        # näfels
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68129':
        # olten
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q36378':
        # fribourg
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q807':
        # lausanne
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q1034':
        # bienne
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q78':
        # bâle
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q490':
        # milan
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69345':
        # neuchâtel
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65699':
        # Tschappina
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68277':
        # Buchs
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q4191':
        # lucerne
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70515':
        # rivaz
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67499':
        # herzogebuchsee
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68097':
        # davos
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64735':
        # bennwil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69111':
        # schleitheim
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67048':
        # grabs
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70090':
        # saint-croix
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q7024':
        # lugano
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q63979':
        # Versoix
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69191':
        # laufenburg
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68160':
        # vevey
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69535':
        # icogne
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q25607':
        # st-gall
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q63946':
        # yverdon-les-bains
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65125':
        # romanshorn
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q14547':
        # entlebuch
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69175':
        # eglisau
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67523':
        # biasca
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68124':
        # chx
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q43236':
        # avenches
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q486284':
        # heerbrugg
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q13209':
        # nidau
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q7131':
        # nottwil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q9125':
        # winterhur
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66688':
        # bolken
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q2841':
        # Bogota
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q661652':
        # engi
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q9009':
        # schaffouse
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68144':
        # zug
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q43195':
        # aigle
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q43195':
        # Gachnang
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q71':
        # genève
        a = 'V'    
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66775':
        # erschwil
        a = 'C'   
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q2546289':
        # plainpalais
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q27576':
        # wettingen
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67066':
        # hasle bei burgdorf
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69160':
        # bolligen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66819':
        # rüschlikon
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66411':
        # niederweningen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66442':
        # wölflinswil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68423':
        # andelfingen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67044':
        # muolen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q455496':
        # höngg
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64239':
        # staffelbach
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70':
        # bern
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66841':
        # bannwil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65415':
        # erlinsbach
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68155':
        # schwyz
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67501':
        # quinto
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66763':
        # Rechthalten
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67282':
        # urtenen-schönbühl
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69216':
        # künsacht
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65993':
        # schafisheim
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64156':
        # arbon
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69172':
        # hallau
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q63912':
        # glaris
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q63912':
        # glaris
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q63912':
        # Wald
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64533':
        # kienberg
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q28587':
        # hamadan
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66298':
        # walchwil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69085':
        # Samedan
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q209270':
        # appenzell
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69429':
        # lengnau
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69786':
        # raron
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68256':
        # porrentruy
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q90':
        # paris
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69639':
        # göschenen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69858':
        # schwadernau
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67544':
        # mallerey
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q2596602':
        # wüflingen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67489':
        # wiler
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q7083':
        # rothburg
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68752':
        # mathod
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q14584':
        # alberswil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66142':
        # deitingen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66908':
        # escholzmatt
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68347':
        # disentis
        a = 'C'
    else :
        return 'ALL'
    return a  
     ```