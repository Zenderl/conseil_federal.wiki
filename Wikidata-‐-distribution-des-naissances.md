# Wikidata distribution des naissances

Le 1e exercice a effectuer demandait de faire une représentation et une distribution dans des graphiques de ma population suivant les dates de naissance et ensuite le genre. Le déroulement des différentes étapes se trouvent sur ce [carnet](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/wdt_distribution_naissances.ipynb) et ci-dessous se trouvent les tableaux graphiques ainsi que des commentaires sur la population et les résultats.

## distribution des naissances par périodes de 10ans et selon le genre
![naissances_distribution_10ans_genre (1)](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/naissances_distribution_10ans_genre.jpg)

Ce graphique représente la distribution de la population par genre et période de 10ans. Au vu de la période couverte par ma population (1900 à nos jours). On peut voir que la répartition de genre à tendance à s'applanir dans la dernière tranche (1980-1990). Il faut tenir compte pour les premières tranches que les femmes n'ont pas encore le droit de vote et que ce tableau représente les années de naissance et non une représentation d'une législature.

## distribution des naissances selon les périodes prédéfinies et selon le genre 
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/naissances_distribution_p%C3%A9riodes_genre.jpg)

## requêtes pour aller chercher les données dans mes tables

voici ci-dessous la requête de base que j'ai utilisé pour récupérer pour mes individus leur année de naissance ainsi que leur genre
```sparql
SELECT wp.id, wp.personne_uri, wp.nom_prenom as nom_prenom, wg.genre_uri,
 max(wp.annee_naissance) AS annee_naissance,
   max(wg.genre_code) AS genre
FROM 
    wdt_personnes wp
JOIN 
    wdt_genre wg ON wp.fk_genre_id = wg.id

GROUP BY 
    wp.id, 
    wp.personne_uri, 
    wp.nom_prenom, 
    wg.genre_uri;
```
