# Distribution des naissances

Ce [carnet](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/wdt_distribution_naissances.ipynb) présente l'analyse des distributions des naissances de manière bivariées en utilisant à chaque fois le genre comme complément d'analyse.
Cette page présente les différents graphes obtenus avec un commentaire de lecture, ainsi que la requête nécessaire pour aller récupérer les données nécéssaire dans la table de données.

## distribution des naissances par périodes de 10ans et selon le genre
![naissances_distribution_10ans_genre (1)](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/naissances_distribution_10ans_genre.jpg)

Ce graphique représente la distribution de la population par genre et période de 10ans. Au vu de la période couverte par ma population (1900 à nos jours). On peut voir que la répartition de genre à tendance à s'applanir dans la dernière tranche (1980-1990). Il faut tenir compte pour les premières tranches que les femmes n'ont pas encore le droit de vote et que ce tableau représente les années de naissance et non une représentation d'une législature.

## distribution des naissances selon les périodes prédéfinies et selon le genre 
![](https://github.com/Zenderl/conseil_federal/blob/main/notebooks_jupyter/wikidata_exploration/images/naissances_distribution_p%C3%A9riodes_genre.jpg)

Ce graphe représente une répartition des naissances suivant les périodes définies dans la [page d'introduction](https://github.com/Zenderl/conseil_federal/wiki/wikidata--%E2%80%90-introduction). On peut, comme dans le graphe précédent, une augmentation des individus et une augmentation des femmes dans la périodes des 30 glorieuses. Cette augmentation peut s'expliquer entre autres par le baby-boom et le fait que les femmes obtiennent le droit de vote en 1971 et que les premières à siéger sont pour une majorité née durant le baby-boom ou dans l'entre-deux guerre. L'applatissement des écarts hommes/femmes dans la dernière periode peut s'expliquer par une augmentation des femmes en politique issues des post 30 glorieuses. Et de l'autre côté, cette dernière période contient le moins d'individus, ce qui permet de voir le vieillissement de nos institutions où [la moyenne d'âge des membres tourne autour de 52ans dans la dernière légilstature](https://fr.wikipedia.org/wiki/Conseil_national_(Suisse))

## requêtes pour aller chercher les données dans mes tables

voici ci-dessous la requête de base que j'ai utilisé pour récupérer pour mes individus leur année de naissance ainsi que leur genre. cette requête ne nécessite qu'une seule jointure avec la table des genres.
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
