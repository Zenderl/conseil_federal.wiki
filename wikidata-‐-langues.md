# wikidata langues

cette page fait référence au [carnet langues](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/wdt_langues.ipynb). ce carnet permet de voir la distribution des langues en fonction des différentes orientations politiques, ainsi que des époques. A défaut de pouvoir faire des distributions par cantons ou régions, nous avons proposé une analyse bivariée selon les 3 langues, et cela afin de voir s'il existe des attractions/répulsions en fonction des langues et pas que des partis politiques.

orientation par période, résidus pondérés
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/orientations_par_p%C3%A9riodes_.jpg)
Ce tableau représente les attractions/répulsion entre partis et périodes. Ce tableau a déjà été commenté sur une autre page, mais il nous semblait pertinent de le remettre afin de faire une progression dans l'analyse.

langues suivant les partis:
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/langues_par_parti.jpg)
Ce tableau permet de voir les écarts pondérés des langues suivant les partis politiques. Il est intéressant de voir que les plus fort écarts se trouve chez les francophones, avec une forte attraction pour la droite libérale et l'extrême gauche, cela peut s'expliquer par la présence des syndicats et de la gauche radicale à Genève ou sur le Canton de Neuchâtel suivant les périodes. De l'autre côté, on peut voir une attraction de la droite conservatrice et de l'extrême droite dans la région allémanique, ce qui peut s'expliquer par la prédominance de zones rurales, élément que l'on pourra essayer de conforter avec [le carnet sur les lieux de naissance](https://github.com/Zenderl/conseil_federal/wiki/wikidata-%E2%80%90-lieu-de-naissance)

orientation politique suivant la langue/périodes, résidus pondérés:
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/parti_p%C3%A9riode_langues_resid_ponderes.jpg)
Ce tableau, assez complet, permet de voir les attractions/répulsions des orientations politiques suivant les périodes et les langues. En lien avec la précédente analyse, on peut voir une forte attraction de l'extrême gauche chez les francophones durant l'entre-deux guerre et les 30 glorieuses.il est aussi intéressant de voir que les écologistes ont une attraction dès les 30 glorieuses tant pour les francophones que les allémaniques, ce qui peut montrer une distribution interrégionale.

# requêtes de travail
Cette requête permet d'aller chercher les données nécessaire à cette analyse. Elle requière par ailleurs deux jointures vers les tables pivots wdt_personnes_partis et wdt_personnes_langues. Nous avons aussi recours dans ce carnet au code des orientations politiques présentés dans la page sur [la distribution des partis](https://github.com/Zenderl/conseil_federal/wiki/Wikidata-%E2%80%90-distribution-des-partis).
```sparql
SELECT wp.personne_uri, wp.nom_prenom,  wg.genre_code AS genre_code, wp2.parti_code AS parti_code, wp2.parti_uri AS parti_uri,
 max(wp.annee_naissance) AS annee_naissance,
   max(wl.code_langue) AS langue
FROM 
    wdt_personnes wp
JOIN 
    wdt_personnes_langues wpl ON wp.id = wpl.fk_personne_id
JOIN 
    wdt_langues wl ON wl.id = wpl.fk_langue_id
JOIN 
    wdt_personnes_partis wpp ON wp.id = wpp.fk_personne_id
JOIN 
    wdt_partis wp2 ON wp2.id = wpp.fk_parti_id
JOIN 
    wdt_genre wg ON wp.fk_genre_id = wg.id
GROUP BY wp.personne_uri, nom_prenom;
```