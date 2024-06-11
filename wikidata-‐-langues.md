# wikidata langues

cette page fait référence au [carnet langues](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/wdt_langues.ipynb). ce carnet permet de voir la distribution des langues en fonction des différentes orientations politiques, ainsi que des époques.

orientation par période, résidus pondérés
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/orientations_par_p%C3%A9riodes_.jpg)

langues suivant les partis:
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/langues_par_parti.jpg)

orientation politique suivant la langue/périodes, résidus pondérés:
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/parti_p%C3%A9riode_langues_resid_ponderes.jpg)

# requêtes de travail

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