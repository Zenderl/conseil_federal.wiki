# Wikidata - distribution des partis
cette page permet de documenter le carnet jupyterlab sur la [distribution des partis](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/wdt_partis_genre_p%C3%A9riodes.ipynb) dans ma population. l'idée est de réaliser une variable qualitative univariée en premier lieu, puis bivariée en prenant en compte du genre. 

## variable qualitative bivariée - distribution des genres selon les partis et distributions des partis suivant les époques

### regroupement par partis et par période
Je commence par analyser les partis par périodes en proposant un regroupement par orientation (cf requête de travail). Cela me permet de proposer un tableau de contingence afin de voir les attractions ou répulsions dans ma population. Je réalise deux graphiques en interchangeant les valeurs sur les axes afin d'observer ma population à travers le prisme des périodes ou des partis.

graphique représentant les périodes selon les partis: 
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/partis_par_p%C3%A9riodes_bis.jpg)
Ce graphique permet de voir la distribution des périodes selon les partis et voir ainsi les évolutions au cour du XXe siècle. Par exemple, on peut voir des courbes inverses entre le centre qui passe de la 1e orientation politque jusqu'à la fin de la Seconde Guerre mondiale et de l'autre côté la droite libérale qui prend de plus en plus d'empleur dès les 30 glorieuses, en dépassant les 3% durant l'entre-deux guerre.

graphique représentant les partis selon les périodes : 
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/partis_par_p%C3%A9riodes_bis.jpg)
Ce graphe présente les même résultats mais de manière inversée en regardant cette fois les partis selon les périodes. On peut voir par exemple l'évolution de la gauche qui saprès une stabilisation se renforce fortement durant les 30 glorieuses, cela peut être mis en lien avec la force des syndicats et de la gauche jusqu'à la crise pétrolière, avec notamment l'augmentation du PS, tant au Conseil national ou au Conseil fédéral.

résidus pondérés :
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/partis_par_p%C3%A9riodes_%C3%A9carts_pond%C3%A9r%C3%A9s.jpg)
Ce tableau présente les attractions et répulsions entre les partis et les périodes. En soit, ce sont toujours les mêmes résultats, mais présentés de différentes manières. On peut voir très nettement la diminution du centre et de l'autre côté l'augmentation des écologistes.


### regroupement par genre et par orientation politique
Dans cette seconde partie, je m'intéresse à la répartition du genre suivant les partis politiques. Je ne prends pas tout de suite en compte la période, car il y a un biais avec le droit de vote des femmes qui n'arrive qu'en 1971. Mais ce biais à une limite car il ne tient pas compte de l'évolution de la répartition politique du parlement présentée dans les précédents tableaux.

genre par orientation politique : 
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/genre_par_parti.jpg)
ce tableau permet de voir la répartition des orientations politiques selon le genre. On peut voir par exemple la plus forte présence d'hommes à l'extrême droite à l'inverse des écologistes. Mais comme expliqué plus haut, l'absence de la tempolarisation amène un biais de lecture, dans la répartition du genre au centre par exemple.

tableau des écarts pondérés : 
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/partis_par_genre_%C3%A9carts_pond%C3%A9r%C3%A9s.jpg)
Ce tableau permet de mieux faire resortir les attractions/répulsions entre le genre et les orientations politiques. Pour revenir à l'exemple précédent, on vient clairement qu'il y a une forte attraction femme-écologiste et à l'inverse une répulsion femme-extrême droite.


# distribution des partis selon le genre/périodes et les orientations politique
ce [carnet](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/wdt_partis_genre_p%C3%A9riodes_plan_factoriel.ipynb) permet d'aller plus loin en mettant en regard la distribution selon les genres ET les  périodes face à l'orientation politique, avec notamment des plans factoriels. Les résultats permettent de faire la jonction entre les deux chapitres ci-dessus et de renforcer la complexité de l'analyse.

Diagramme des résidus pondérés:
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/genre_periode_parti_resid_ponderes.jpg)
ce tableau permet de représenter les attractions/répulsions entre les orientations politiques et le genre selon la période. Cela renforce l'analyse précédente entre la distribution homme/femme entre l'extrême droite et les écologistes. On peut voir durant la période des 30 glorieuses une attraction des hommes pour l'etrême droite alors que pour les femmes, il y a une répulsion à peu près du même ordre. De la même manière on a pu voir une grande diminution du centre durant la dernière période et une petite répulsion des femmes pour cette orientation. le tableau pondéré global permet de renforcer cette conclusion en voyant d'un côté une diminution du centre dès les 30 glorieuses et de l'autre une forte répulsion de la part des femmes dès 1976.

## requêtes de travail 

requête de base
cette requête permet de récupérer les données de la base de données, avec pour le coup plusieurs jointures, dont celle sur la table pivot wdt_personnes_partis.
``` sql
   SELECT parti_uri, parti_code, COUNT(*) as effectif
FROM 
    wdt_personnes wp
JOIN 
    wdt_personnes_partis wpp   ON wp.id = wpp.fk_personne_id
JOIN 
    wdt_partis wp2  ON wp2.id = wpp.fk_parti_id
GROUP BY parti_uri , parti_code
ORDER BY effectif DESC
```
regroupement par partis et périodes
```sparql
SELECT 
    wpp.fk_parti_id,
    wp.nom_prenom AS nom_prenom,
    wp2.parti_code AS parti_code,
    wg.genre_code AS genre_code,
    wp2.parti_uri AS parti_uri,
    wp.annee_naissance AS annee_naissance
FROM 
    wdt_personnes wp
JOIN 
    wdt_personnes_partis wpp ON wp.id = wpp.fk_personne_id
JOIN 
    wdt_partis wp2 ON wp2.id = wpp.fk_parti_id
JOIN 
    wdt_genre wg ON wp.fk_genre_id = wg.id
ORDER BY 
    wp.annee_naissance;
```
regroupement par genre et par orientation politique
```sparql
SELECT 
    wpp.fk_parti_id,
    wp.nom_prenom AS nom_prenom,
    wp2.parti_code AS parti_code,
    wg.genre_code AS genre_code,
    wp2.parti_uri AS parti_uri,
    wp.annee_naissance AS annee_naissance
FROM 
    wdt_personnes wp
JOIN 
    wdt_personnes_partis wpp ON wp.id = wpp.fk_personne_id
JOIN 
    wdt_partis wp2 ON wp2.id = wpp.fk_parti_id
JOIN 
    wdt_genre wg ON wp.fk_genre_id = wg.id
ORDER BY 
    wp.annee_naissance;
```

regroupement des partis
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
