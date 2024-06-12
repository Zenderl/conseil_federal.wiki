# lieux de naissance, partis politique et périodes

cette page est dédiée aux résultats du [carnet sur les lieux de naissance](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/wdt_lieux_naissance.ipynb).

orientation politique suivant les périodes:¨
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/orientations_par_p%C3%A9riodes_.jpg)

distribution des lieux suivant les partis:
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/lieu_par_parti.jpg)

distribution des parti selon les périodes et les lieux: 
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/parti_p%C3%A9riode_lieu_resid_ponderes.jpg)

# formules de travail

formule générale pour aller chercher les infos dans la base de données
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