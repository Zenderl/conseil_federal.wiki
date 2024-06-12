# wikidata spatialisation

cette page est dédiée au [carnet sur la spatialisation des lieux de naissance](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/wdt_spatialisation_naissances.ipynb).

## résultats de l'analyse
les cartes, dues à la taille du fichier, se présente sous des fichiers html

distribution des lieux de naissance:
[carte html interractive ](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/lieu_naissance_points_test.html)
[carte HTML](file:///C:/Users/LZender/Documents/Travail/unine/histoire/humanit%C3%A9s%20num%C3%A9riques/conseil_federal/notebooks_jupyter/wikidata_exploration/images/lieu_naissance_points_test.html)


évolution des lieux de naissance
>> pblm dans la fonction

## requête de travail

récupération des coordonnées géographiques et les localités
```sparql
SELECT ws.lieu_naissance_uri , ws.lieu_naissance, COUNT(*) eff, MAX(ws.lieu_coord) geo_coord
FROM wdt_spatialisation ws 
-- il y a des erreurs dans Wikidata
WHERE ws.lieu_coord LIKE 'Point(%'
GROUP BY ws.lieu_naissance_uri, ws.lieu_naissance
-- exclut les valeurs vides
HAVING LENGTH(MAX(ws.lieu_coord)) > 7
ORDER BY eff DESC
```

récupération des coordonnées avec les années de naissance
```sparql
SELECT wp.annee_naissance ,ws.lieu_naissance_uri , ws.lieu_naissance , ws.lieu_coord  AS geo_coord
FROM wdt_spatialisation ws 
join wdt_personnes wp on wp.fk_spatialisation_id = ws.id 
-- il y a des erreurs dans Wikidata
WHERE ws.lieu_coord LIKE 'Point(%'
```