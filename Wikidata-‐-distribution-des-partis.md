# Wikidata - distribution des partis
cette page permet de documenter le carnet jupyterlab sur la [distribution des partis](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/wdt_parti_name_exploration.ipynb) dans ma population. l'idée est de réaliser une variable qualitative univariée en premier lieu, puis bivariée en prenant en compte du genre. 

## variable qualitative univariée - nom du parti
le 1e test s'intéresse à la distribution de ma population suivant les différents partis. Pour ce faire, j'ai besoin d'aller chercher les propriétés relatives aux noms des partis sur ma base de données. Cette requête permet de récupérer des données pour les noms des partis et les dates de naissances. Je me base sur le carnet import_wikidata qui me sert de point de pivot pour toutes mes tables et données sur ma population.

``` sql
SELECT parti_uri, parti_code, COUNT(*) as effectif
FROM wdt_partis as wdt_pa
    join wdt_personnes as wdt_pe
    on (wdt_pa.id = wdt_pe.fk_parti_id)
GROUP BY parti_uri , parti_code
ORDER BY effectif DESC
```
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/effectif_par_parti.jpg)

## variable qualitative bivariée - distribution des genres selon les partis et distributions des partis suivant les époques

### regroupement par partis et par période
Je commence par analyser les partis par périodes en proposant un regroupement par orientation (cf requête de travail). Cela me permet de proposer un tableau de contingence afin de voir les attractions ou répulsions dans ma population. Je réalise deux graphiques en interchangeant les valeurs sur les axes afin d'observer ma population à travers le prisme des périodes ou des partis.

graphique selon les périodes : 
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/partis_par_p%C3%A9riodes.jpg)

graphique selon les regroupements de partis : 
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/partis_par_p%C3%A9riodes_bis.jpg)

tableau de contingence : 
_manque le graphe_

résidus pondérés :
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/partis_par_p%C3%A9riodes_%C3%A9carts_pond%C3%A9r%C3%A9s.jpg)

La création du carnet wikidata_import permet de ne pas aller rechercher des données sur wikidata, mais j'ai à ce moment-là juste besoin de faire un join entre mes deux tables.

### regroupement par genre et par orientation politique
Dans cette seconde partie, je m'intéresse à la répartition du genre suivant les partis politiques. Je ne prends pas en compte la période, car il y a un biais avec le droit de vote des femmes qui n'arrive qu'en 1971. Je préfère m'intéresser à la répartition des genres selon les orientations politiques

genre par orientation politique : 
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/genre_par_parti.jpg)

tableau des écarts pondérés : 
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/partis_par_genre_%C3%A9carts_pond.jpg)

## requêtes de travail 

### distribution des périodes
Ma population s'étend entre 1901 et 1996 pour les dates de naissances. Dans le cadre du carnet wdt_parti_name_exploration je propose une analyse temporelle des répartitions dans les partis politiques. Pour ce faire, j'ai établis différentes périodes, elles sont basées sur une distribution qualitatives et non sur une distribution ordonnées. 
- 1901-1914 > début du XXe siècle, la première guerre mondiale faisant office de point de rupture
- 1915-1929 > comprend la 1e guerre mondiale jusqu'au crash boursier de 1929
- 1930-1945 > comprend la crise économique des annnées 30' ainsi que la montée du faschisme jusqu'à la fin de la seconde guerre mondiale. J'ai souhaité lié ces deux éléments pour d'une part éviter de fragmenter trop mes périodes et d'autres parts car il me semblait y avoir une cohérence comme la montée du faschisme débute justement dans les années 30'
- 1946-1975 > comprend la période des trentes glorieuses, le choc pétrolier et la crise économique majeure qui s'en est suivie font office de point de rupture
- 1976-1996 > comprend la période post-trente glorieuses

### code_parti
cette formule du carnet permet de définir les colonnes pour le dataframe. cette version place dans autres tous les partis qui comprennent moins de 10 individus, c'est celle qui a été utilisé pour le carnet

``` sparql
def code_parti(p_uri):
    if p_uri == 'http://www.wikidata.org/entity/Q303745':
        # Parti socialiste
        a = 'PS'
    elif p_uri =='http://www.wikidata.org/entity/Q385258':
        # Union démocratique du centre
        a = 'UDC'
    elif p_uri =='http://www.wikidata.org/entity/Q13850128':
        # Parti radical démocrate
        a = 'PRD'
    elif p_uri =='http://www.wikidata.org/entity/Q659461':
        # Parti démocrate chrétien
        a = 'PRD'
    elif p_uri =='http://www.wikidata.org/entity/Q659739':
        # Les Verts
        a = 'Verts'
    elif p_uri =='http://www.wikidata.org/entity/Q202638':
        # Parti libéral radical
        a = 'PLR'
    elif p_uri =='http://www.wikidata.org/entity/Q667785':
        # Parti libéral suisse
        a = 'PLS'
    elif p_uri =='http://www.wikidata.org/entity/Q550295':
        # alliance des indépendants
        a = 'ALL_IND'
    elif p_uri =='http://www.wikidata.org/entity/Q545900':
        # PVL
        a = 'PVL'
    elif p_uri =='http://www.wikidata.org/entity/Q100934025':
        # le centre
        a = 'LC'
    elif p_uri =='http://www.wikidata.org/entity/Q151768':
        # parti bourgeois démocrate
        a = 'PBD'
    elif p_uri =='http://www.wikidata.org/entity/Q477228':
        # parti des paysans et artisans indépendants
        a = 'PAI'
    elif p_uri =='http://www.wikidata.org/entity/Q667718':
        # parti évangélique suisse
        a = 'PEV'
    else:
        # genre autre
        a = 'A'
    return a 
```

cette seconde version détaille tous les partis obtenus dans la population
``` sparql
def code_parti(p_uri):
    if p_uri == 'http://www.wikidata.org/entity/Q303745':
        # PS
        a = 'PS'
    elif p_uri =='http://www.wikidata.org/entity/Q385258':
        # UDC
        a = 'UDC'
    elif p_uri =='http://www.wikidata.org/entity/Q13850128':
        # PRD
        a = 'PRD'
    elif p_uri =='http://www.wikidata.org/entity/Q659461':
        # PDC
        a = 'PRD'
    elif p_uri =='http://www.wikidata.org/entity/Q659739':
        # Les Verts
        a = 'Verts'
    elif p_uri =='http://www.wikidata.org/entity/Q202638':
        # PLR
        a = 'PLR'
    elif p_uri =='http://www.wikidata.org/entity/Q667785':
        # PLS
        a = 'PLS'
    elif p_uri =='http://www.wikidata.org/entity/Q550295':
        # alliance des indépendants
        a = 'ALL_IND'
    elif p_uri =='http://www.wikidata.org/entity/Q545900':
        # PVL
        a = 'PVL'
    elif p_uri =='http://www.wikidata.org/entity/Q100934025':
        # le centre
        a = 'LC'
    elif p_uri =='http://www.wikidata.org/entity/Q151768':
        # parti bourgeois démocrate
        a = 'PBD'
    elif p_uri =='http://www.wikidata.org/entity/Q477228':
        # parti des paysans et artisans indépendants
        a = 'PAI'
    elif p_uri =='http://www.wikidata.org/entity/Q667718':
        # parti évangélique suisse
        a = 'PEV'
    elif p_uri =='http://www.wikidata.org/entity/Q661771':
        # parti suisse du travail
        a = 'PST'
    elif p_uri =='http://www.wikidata.org/entity/Q660046':
        # démocrates suisse ou action nationale
        a = 'DS'
    elif p_uri =='http://www.wikidata.org/entity/Q668101':
        # ligue des Tessinois
        a = 'lega'
    elif p_uri =='http://www.wikidata.org/entity/Q2145393':
        # mouvement républicain
        a = 'MR'
    elif p_uri =='http://www.wikidata.org/entity/Q667836':
        # union démocratique fédérale
        a = 'UDF'
    elif p_uri =='http://www.wikidata.org/entity/Q681843':
        # parti démocrate suisse
        a = 'PDS'
    elif p_uri =='http://www.wikidata.org/entity/Q667725':
        # parti chrétien social
        a = 'PDC'
    elif p_uri =='http://www.wikidata.org/entity/Q663580':
        # mouvement citoyens genevois
        a = 'MCG'
    elif p_uri =='http://www.wikidata.org/entity/Q362949':
        # organisation progressistes de Suisse
        a = 'POCH'
    elif p_uri =='http://www.wikidata.org/entity/Q327591':
        # indépendant
        a = 'IND'
    elif p_uri =='http://www.wikidata.org/entity/Q13124':
        # parti libéral démocrate
        a = 'FDP'
    elif p_uri =='http://www.wikidata.org/entity/Q684909':
        # collection fédérale Eidgenössische Sammlung
        a = 'CF'
    elif p_uri =='http://www.wikidata.org/entity/Q677491':
        # mouvement socio-libéral
        a = 'SLB'
    elif p_uri =='http://www.wikidata.org/entity/Q672946':
        # parti suisse de la liberté
        a = 'PSL'
    elif p_uri =='http://www.wikidata.org/entity/Q672926':
        # front national
        a = 'FN'
    elif p_uri =='http://www.wikidata.org/entity/Q3366732':
        # parti socialiste autonome
        a = 'PSA'
    elif p_uri =='http://www.wikidata.org/entity/Q3366188':
        # parti chrétien-social indépendant
        a = 'PCSI'
    elif p_uri =='http://www.wikidata.org/entity/Q286683':
        # solidaritéS
        a = 'Sol'
    elif p_uri =='http://www.wikidata.org/entity/Q255650':
        # la Gauche alternative linke
        a = 'AL'
    elif p_uri =='http://www.wikidata.org/entity/Q20012603':
        # ensemble à gauche
        a = 'EaG'
    elif p_uri =='http://www.wikidata.org/entity/Q13142801':
        # Neue Front
        a = 'NeF'
    elif p_uri =='http://www.wikidata.org/entity/Q1254507':
        # alliance verte et sociale bernoise, grünes bündnis
        a = 'GB'
    elif p_uri =='http://www.wikidata.org/entity/Q1186111':
        # demokratisch-soziale partei
        a = 'PDC'
    elif p_uri =='http://www.wikidata.org/entity/Q1084149':
        # parti chrétien-social d'obwald
        a = 'PCS'
    elif p_uri =='http://www.wikidata.org/entity/Q10594788':
        # action nationale pour le peuple et la patrie
        a = 'NA'
    return a 
```
### regroupement des partis
si on ne fait pas de regroupement des parti, la répartition par périodes est rendu illisible au vu du nombre de parti. Je dois donc grouper les partis suivant des catégories plus globales, car 37 variables c'est trop. Je propose donc de délimiter les partis suivant une variable quantitatives nominales allant de l'extrême gauche à l'extrême droite en laissant à chaque fois une valeur "indépendants" pour les partis difficilement classable (les indépendants par exemple)

Je me base sur les informations de wikidata pour proposer le code de distribution, orientation_code. Même en se basant sur les informations wikidata, il y a une distance à prendre par rapport aux résultats surtout car l'évolution des partis suivant les périodes est assez différentes.

``` sparql
def orientation_code(o_uri):
    if o_uri == 'http://www.wikidata.org/entity/Q303745':
        # PS
        a = 'gauche'
    elif o_uri =='http://www.wikidata.org/entity/Q385258':
        # UDC
        a = 'extreme_droite'
    elif o_uri =='http://www.wikidata.org/entity/Q13850128':
        # PRD
        a = 'droite_liberale'
    elif o_uri =='http://www.wikidata.org/entity/Q659461':
        # PDC
        a = 'centre'
    elif o_uri =='http://www.wikidata.org/entity/Q659739':
        # Les Verts
        a = 'ecologiste'
    elif o_uri =='http://www.wikidata.org/entity/Q202638':
        # PLR
        a = 'droite_liberale'
    elif o_uri =='http://www.wikidata.org/entity/Q667785':
        # PLS
        a = 'droite_liberale'
    elif o_uri =='http://www.wikidata.org/entity/Q550295':
        # alliance des indépendants
        a = 'independant'
    elif o_uri =='http://www.wikidata.org/entity/Q545900':
        # PVL
        a = 'droite_liberale'
    elif o_uri =='http://www.wikidata.org/entity/Q100934025':
        # le centre
        a = 'centre'
    elif o_uri =='http://www.wikidata.org/entity/Q151768':
        # parti bourgeois démocrate
        a = 'centre'
    elif o_uri =='http://www.wikidata.org/entity/Q477228':
        # parti des paysans et artisans indépendants
        a = 'extreme_droite'
    elif o_uri =='http://www.wikidata.org/entity/Q667718':
        # parti évangélique suisse
        a = 'droite_conservatrice'
    elif o_uri =='http://www.wikidata.org/entity/Q661771':
        # parti suisse du travail
        a = 'extreme_gauche'
    elif o_uri =='http://www.wikidata.org/entity/Q660046':
        # démocrates suisse ou action nationale
        a = 'extreme_droite'
    elif o_uri =='http://www.wikidata.org/entity/Q668101':
        # ligue des Tessinois
        a = 'extreme_droite'
    elif o_uri =='http://www.wikidata.org/entity/Q2145393':
        # mouvement républicain
        a = 'droite_conservatrice'
    elif o_uri =='http://www.wikidata.org/entity/Q667836':
        # union démocratique fédérale
        a = 'droite_conservatrice'
    elif o_uri =='http://www.wikidata.org/entity/Q681843':
        # parti démocrate suisse
        a = 'extreme_droite'
    elif o_uri =='http://www.wikidata.org/entity/Q667725':
        # parti chrétien social
        a = 'centre'
    elif o_uri =='http://www.wikidata.org/entity/Q663580':
        # mouvement citoyens genevois
        a = 'extreme_droite'
    elif o_uri =='http://www.wikidata.org/entity/Q362949':
        # organisation progressistes de Suisse
        a = 'extreme_gauche'
    elif o_uri =='http://www.wikidata.org/entity/Q327591':
        # indépendant
        a = 'independant'
    elif o_uri =='http://www.wikidata.org/entity/Q13124':
        # parti libéral démocrate
        a = 'droite_liberale'
    elif o_uri =='http://www.wikidata.org/entity/Q684909':
        # collection fédérale Eidgenössische Sammlung
        a = 'extreme_droite'
    elif o_uri =='http://www.wikidata.org/entity/Q677491':
        # mouvement socio-libéral
        a = 'droite_conservatrice'
    elif o_uri =='http://www.wikidata.org/entity/Q672946':
        # parti suisse de la liberté
        a = 'extreme_droite'
    elif o_uri =='http://www.wikidata.org/entity/Q672926':
        # front national
        a = 'extreme_droite'
    elif o_uri =='http://www.wikidata.org/entity/Q3366732':
        # parti socialiste autonome
        a = 'gauche'
    elif o_uri =='http://www.wikidata.org/entity/Q3366188':
        # parti chrétien-social indépendant
        a = 'droite_conservatrice'
    elif o_uri =='http://www.wikidata.org/entity/Q286683':
        # solidaritéS
        a = 'extreme_gauche'
    elif o_uri =='http://www.wikidata.org/entity/Q255650':
        # la Gauche alternative linke
        a = 'gauche'
    elif o_uri =='http://www.wikidata.org/entity/Q20012603':
        # ensemble à gauche
        a = 'extreme_gauche'
    elif o_uri =='http://www.wikidata.org/entity/Q13142801':
        # Neue Front
        a = 'extreme_droite'
    elif o_uri =='http://www.wikidata.org/entity/Q1254507':
        # alliance verte et sociale bernoise, grünes bündnis
        a = 'ecologiste'
    elif o_uri =='http://www.wikidata.org/entity/Q1186111':
        # demokratisch-soziale partei
        a = 'centre'
    elif o_uri =='http://www.wikidata.org/entity/Q1084149':
        # parti chrétien-social d'obwald
        a = 'droite_conservatrice'
    elif o_uri =='http://www.wikidata.org/entity/Q10594788':
        # action nationale pour le peuple et la patrie
        a = 'extreme_droite'
    else :
        # orientation autre
        a = 'A'
    return a 
```
