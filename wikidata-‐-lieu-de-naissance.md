# lieux de naissance, partis politique et périodes

cette page est dédiée aux résultats du [carnet sur les lieux de naissance](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/wdt_lieux_naissance.ipynb). Elle permet d'analyser la distribution entre les zones de villes et de campagnes tant en fonction des périodes que des orientations politiques. Pour aller plus loin, il serait intéressant d'ajouter une analyse en fonction des langues.

orientation politique suivant les périodes:
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/orientations_par_p%C3%A9riodes_.jpg)
Nous commençons à nouveau par les résultats pondérés des partis en fonction des périodes afin de proposer une progression de l'analyse.

distribution des lieux suivant les partis:
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/lieu_par_parti.jpg)
Ce tableau permet de voir les attractions/répulsions entre les orientations politiques et les lieux. On peut voir des résultats assez antagonistes entre ville-campagne, comme par exemple avec le centre ou la droite libérale, cela peut s'expliquer par la composition socio-professionnelle des différents lieux. Mais il est surtout intéressant de voir une stabilisation ville-campagne pour les écologistes, avec une très légère attraction pour la ville. Cela permet de voir que les valeurs écologistes ont aussi des échos dans les zones rurales.

distribution des parti selon les périodes et les lieux: 
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/parti_p%C3%A9riode_lieu_resid_ponderes.jpg)
Ce tableau représente les résultats pondérés des orientations politiques suivant les périodes et lieux. Ce tableau est plus complet que le précédent, on peut voir ainsi la diminution d'attraction du centre, qui jusqu'à l'entre-deux guerre présente une attraction tant ville que campagne, dès les 30 glorieuses, notamment dans les villes où la droite libérale et les écologistes vont prendre le dessus et potentiellement récupérer cet électorat. On faire la même analyse avec la progression des écologistes depuis les 30 glorieuses. Il est intéressant de voir par contre une stabilisation, excepté pour la campagne durant les 30 glorieuses, de la gauche tant dans les villes que campagnes, même si dès 1946 on voit une attraction un peu plus forte pour les villes.

# formules de travail

formule générale pour aller chercher les infos dans la base de données. Plusieurs jointures sont nécessaire, ainsi que la table pivot wdt_personnes_partis.
```sparql
SELECT wp.personne_uri, wp.nom_prenom,  wg.genre_code AS genre_code, wp2.parti_code AS parti_code, wp2.parti_uri AS parti_uri,
 max(wp.annee_naissance) AS annee_naissance,
   max(wln.code_lieu) AS lieu
FROM 
    wdt_personnes wp
JOIN 
    wdt_lieu_naissance wln ON wln.id = wp.fk_lieu_naissance_id 
JOIN 
    wdt_personnes_partis wpp ON wp.id = wpp.fk_personne_id
JOIN 
    wdt_partis wp2 ON wp2.id = wpp.fk_parti_id
JOIN 
    wdt_genre wg ON wp.fk_genre_id = wg.id
    
GROUP BY wp.personne_uri, nom_prenom;
```