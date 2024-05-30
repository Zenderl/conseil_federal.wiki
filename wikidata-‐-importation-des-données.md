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
``` sparql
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
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69635':
        # wassen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q659932':
        # luchsingen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q11935':
        # locarno
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68308':
        # bulle
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65775':
        # mosnang
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q662294':
        # hauteville
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69011':
        # muri
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69673':
        # faido
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64719':
        # laufelfingen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65924':
        # kappelen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67450':
        # Busswil bei Melchnau
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65649':
        # courtelary
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67048':
        # grabs
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q15815120':
        # hennens
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68230':
        # meyrin
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q52300':
        # bussigny
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65309':
        # menziken
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66390':
        # st-imier
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q818824':
        # maroua
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q661454':
        # linthal
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69665':
        # fluelen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68429':
        # Bossonnens
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65158':
        # stetten
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69595':
        # rheineck
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66781':
        # gaiserwald
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66996':
        # oberhof
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64957':
        # jonen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64961':
        # felsberg
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65381':
        # baldingen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64191':
        # walenstadt
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64077':
        # wil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q14628':
        # zell
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q14587':
        # dagmersellen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65981':
        # Krauchthal
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q589968':
        # wengen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q63986':
        # zofingen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64147':
        # visp/viège
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69765':
        # muri bei bern
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68286':
        # horgen
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70432':
        # hauterive
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66788':
        # wartau
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65455':
        # balsthal
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64990':
        # Oberentfelden
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67157':
        # moutier
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69774':
        # stafa
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70517':
        # st-aubin sauges
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64269':
        # untersiggenthal
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68899':
        # liddes
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64433':
        # Rottenschwil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67666':
        # saignelégier
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64250':
        # wiliberg
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q14274':
        # aarau
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68250':
        # rorschach
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q7138':
        # triengen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q15819953':
        # illhart
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q3572':
        # tunis
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64032':
        # uster
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q239':
        # bruxelles
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70078':
        # peseux
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66060':
        # Hauenstein-Ifenthal
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69445':
        # vufflens le chateau
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q15582':
        # brig
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69007':
        # chur
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q7149':
        # neudorf
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q63970':
        # herisau
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q63896':
        # delemont
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66228':
        # quarten
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65684':
        # sagogn
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q52694':
        # champvent
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q1380511':
        # glosersville
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q52697':
        # Chapelle-sur-Moudon
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67058':
        # Uetikon am See
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q15789302':
        # bonau
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64457':
        # birmenstorf
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69654':
        # Feusisberg
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68978':
        # thun
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66718':
        # leuggern
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68220':
        # oftringen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66087':
        # häggenschil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65093':
        # schluein
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65577':
        # roggwil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69507':
        # boudry
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q5465':
        # cap town
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69309':
        # la rippe
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69995':
        # sorengo
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67670':
        # lumino
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68445':
        # bure
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q668912':
        # chabrey
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64113':
        # aarberg
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70675':
        # pompaples
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q43195':
        # aigle
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67798':
        # plaffein
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69558':
        # savièse
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69961':
        # muralto
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69729':
        # Rapperswil-Jona
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67743':
        # novazzano
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69572':
        # saxon
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65200':
        # Hofstetten bei Brienz
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66702':
        # zwingen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q7123':
        # sursee
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q7102':
        # hochdorf
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64213':
        # ilanz
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q7145':
        # pfeffikon
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q60':
        # new-york
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68965':
        # solothurn
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64093':
        # locle
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68956':
        # martigny
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66218':
        # kandersteg
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69790':
        # cadenazzo
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67318':
        # berg
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69079':
        # scuol
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65508':
        # balgach
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67993':
        # bonfol
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q689575':
        # gampel
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67238':
        # lauperswil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68220':
        # oftringen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64108':
        # engelberg
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q63905':
        # kreuzlingen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70141':
        # balerna
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68297':
        # sierre
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65880':
        # belfaux
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q7133':
        # grosswangen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q2152101':
        # riedt
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70202':
        # moudon
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69726':
        # langenthal
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64920':
        # breil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q2444039':
        # torgon
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68471':
        # binn
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q689668':
        # salins
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66300':
        # langnau im emmental
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68281':
        # altstätten
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65506':
        # flawil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65009':
        # niedergösgen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64682':
        # pratval
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69448':
        # le paquier
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69436':
        # leukerbad
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69401':
        # morges
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q9093':
        # bülach
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65781':
        # berg im irchel
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q11737':
        # rüti bei büren
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64873':
        # illnau-effretikon
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69777':
        # gossau
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68063':
        # saint-prex
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70501':
        # Valeyres-sous-Rances
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67215':
        # messen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68290':
        # Affoltern am Albis
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65921':
        # Grossaffoltern
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q1781':
        # budapest
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q15241660':
        # rheinklingen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64630':
        # waldrirch
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q14592':
        # ettiswil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69517':
        # chatelet-saint-denis
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q63939':
        # baden
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64687':
        # titterten
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q660142':
        # hofen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q793951':
        # azmoos
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69256':
        # wilderswil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65957':
        # diemtigen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65658':
        # unterägeri
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q52743':
        # le chenit
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64027':
        # nyon
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q7151':
        # sempach
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66246':
        # vilters-wangs
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68305':
        # wetzikon
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69296':
        # alpnach
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q52699':
        # chateau d'oex
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q546':
        # trieste
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q14557':
        # romoos
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70169':
        # lalden
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68120':
        # frauenfeld
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65455':
        # balsthal
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q48320':
        # kobe
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q220':
        # rome
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66069':
        # muotathal
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65446':
        # schanïs
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64171':
        # uzwil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67499':
        # Herzogenbuchsee
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69235':
        # cham
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q869624':
        # mogelsberg
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65492':
        # wattenwil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68167':
        # sumiswald
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64482':
        # rothrist
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65732':
        # Sigriswil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66705':
        # bassecourt
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65102':
        # donat
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64752':
        # aristau
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68286':
        # horgen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69671':
        # gordola
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65071':
        # Mümliswil-Ramiswil 
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q22690':
        # Metz
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66949':
        # alterswil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69738':
        # pully
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69678':
        # belp
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68950':
        # einsieden
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68460':
        # stalden
        a = 'C'
    elif lieu_naissance_uri =='http://http://www.wikidata.org/entity/Q69619':
        # huttwil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q7135':
        # oberkirch
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q406':
        # istanbul
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66868':
        # Eggersriet
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67644':
        # rüderswil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66635':
        # Schattdorf
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q63964':
        # sarnen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q14559':
        # Schüpfheim
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64087':
        # baar
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67097':
        # unterseen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68136':
        # sion
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68311':
        # burgdorf
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q37149':
        # gstaad
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q7124':
        # RUSWIL
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q14571':
        # kriens
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q14577':
        # Udligenswil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q52298':
        # bursins
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q4225':
        # emmen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q8717':
        # seville
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70385':
        # auvergnier
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67217':
        # lüsslingen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68191':
        # bardonnex
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70418':
        # châtonnaye
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64099':
        # brugg
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q79815':
        # mulhouse
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69579':
        # Grimisuat
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68787':
        # sessa
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66580':
        # galgenen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q661499':
        # castasegna
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64044':
        # bellinzona
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q3130':
        # sydney
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q216972':
        # Uíge
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66554':
        # sissach
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64755':
        # Merenschwand
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69374':
        # wallisellen
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70317':
        # salgesch
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69233':
        # Münsterlingen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66601':
        # wattwil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68959':
        # thalwil
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q11939':
        # Stein am Rhein
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70503':
        # lignerolle
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q14570':
        # horw
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q628354':
        # fleurier
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q1780':
        # bratislava
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68248':
        # granges
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70708':
        # Schwarzenburg
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66208':
        # Frutigen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q7144':
        # rickenbach
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64627':
        # Männedorf
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q2254412':
        # schwarzsee
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67145':
        # bauma
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q117181':
        # elbistan
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q14552':
        # Flühli
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q689582':
        # La Tour-de-Trême
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q648':
        # Lilles
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66132':
        # Erlenbach im Simmental
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q132404':
        # bourges
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70557':
        # Denezy
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69530':
        # Chêne-Bougeries
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q1335':
        # Montevideo
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66532':
        # bubendorf
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69290':
        # génolier
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q12146':
        # basel-lndschaft
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68210':
        # Adliswil
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q1486':
        # buenos aires
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67951':
        # Dielsdorf
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66884':
        # Schönenwerd
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64051':
        # monthey
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68150':
        # altdorf
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q15788657':
        # billens
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q136217':
        # erzincan
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69819':
        # Dürrenroth
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q70133':
        # comano
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67679':
        # monteggio
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q10341':
        # jegenstorf
        a = 'C'
 elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64840':
        # gachnang
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q67272':
        # wald
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q7136':
        # mauensee
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64178':
        # maienfeld
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65120':
        # häfelfingen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68972':
        # liestal
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q14555':
        # hasle
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q65286':
        # hägglingen
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69718':
        # wädenswil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q31803316':
        # Staad SG	
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q66066':
        # wolfwil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q64912':
        # roveredo
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q340':
        # montreal
        a = 'E'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q69619':
        # huttwil
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q15730054':
        # glaris
        a = 'V'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q68972':
        # liestal
        a = 'C'
    elif lieu_naissance_uri =='http://www.wikidata.org/entity/Q29015165':
        # ilanz
        a = 'C'
    else :
        return 'ALL'
    return a  
     ```