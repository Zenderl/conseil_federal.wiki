# wikidata spatialisation

cette page est dédiée au [carnet sur la spatialisation des lieux de naissance](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/wdt_spatialisation_naissances.ipynb). cette page permet de voir la distribution et l'évolution des lieux de naissance dans le temps. Aucune analyse en fonction du genre, du partis ou de la langue n'est proposées. L'intérêt de cette analyse repose principalement sur la création de carte et de closter suivant les périodes. Il est important de noter que les délimitations des frontières dans la carte interractive sont relativement approximative, à défaut d'avoir pu importer une carte plus détaillée, comme celle de la 1e analyse.

## résultats de l'analyse
Dans la perspective d'une analyse des distributons des individus selon leur lieux de naissance afin de les mettre en comparaison avec les autres carnets, nous avons exclu de l'analyse les lieux de naissance à l'étranger. Cela permet surtout d'avoir des résultats en suisse plus précis.

distribution des lieux de naissance
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/spatialisation.jpg)
Cette carte distribue par points, sans représenté par des closter les effectifs, les lieux de naissance à travers la Suisse. on peut voir une forte distribution sur l'ensemble du plateau de Gennève à St-Gall, avec un renforcement dès le canton de Berne.Dela même manière on peut voir en Valais que la plupart des individus se concentrent dans les vallées et assez peu en haut-valais, idem pour le Tessin. cette carte peut être mis en lien avec les deux carnets sur les langues et les lieux de naissance, afin de rajouter dans l'analyse la dimension des orientations politiques. Il y a notamment un biais dans cette carte car la distribution des lieux de naissance dépend aussi du nombre d'élu.e.s par canton, cela explique pourquoi est-ce qu'il y a davantage d'individus entre Berne et St-Gall et pourquoi les Grison sont si dersertés.


distribution des lieux de naissance dans le temps:
cette [carte html interractive ](https://zenderl.github.io/conseil_federal/notebooks_jupyter/wikidata_exploration/images/lieu_naissance_points.html) permet de représenter l'évolution des lieux de naissance en fonction des périodes, cela peut être mis en lien avec [la page sur les langues](https://github.com/Zenderl/conseil_federal/wiki/wikidata-%E2%80%90-langues). Il faut par contre être attentif à l'évolution des effectifs, la dernière période propose des closter relativement réduits, ce qui peut s'expliquer la moyenne d'âge élevée du Conseil national, afin de résoudre ce biais, il faudrait pouvoir analyser la distribution selon les mandats.
Il est intéressant de voir l'évolution entre l'entre-deux guerre et la Seconde Guerre mondiale où dans le Canton du Valais. Durant l'entre-deux guerre, les naissances ont davantage lieu vers Brig ou dans le haut-valais, alors que dès 1930 les naissances se renforcent dans les vallées centrales.

## requête de travail
les requêtes nécaissaire pour cette analyse font appelle aux coordonnées géographiques transformées ensuite en lattitute/longitude. La seconde requête se base sur une nouvelle table créée exprès pour cette analyse afin de ne pas mélanger les données nécessaire pour l'analyse sur les lieux de naissance.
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