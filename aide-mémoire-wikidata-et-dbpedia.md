# aide mémoire wikidata et dbpedia

## requête wikidata
cette requête permet de demandes des informations sur les propriétés de ma population.
dans le langage sparql il ne faut pas oublier de mettre un ? davant les propriétés et les conditions principale (_where_) sont encadrées par {...}
on indique aussi une limite, ce qui permet de contenir le nombre de résultat d'une requête.

Je n'ai pas encore tout compris dans la construction d'une requête, cette page est amenée à se remplir davantage
``` sparql
SELECT DISTINCT ?item ?itemLabel ?itemDescription ?birthYear ?gender ?genderLabel ?position ?positionLabel ?startYear ?startTime ?endTime  
where {
?item wdt:P31 wd:Q5; # Any instance of a human.
p:P39 ?statement.
?statement ps:P39 wd:Q18510612;
ps:P39 ?position;
pq:P580 ?startTime;
pq:P582 ?endTime.
?item wdt:P569 ?birthDate.
?item wdt:P21 ?gender
BIND(REPLACE(str(?startTime), "(.)([0-9]{4})(.)", "$2") AS ?startYear)
BIND(REPLACE(str(?birthDate), "(.)([0-9]{4})(.)", "$2") AS ?birthYear)

FILTER (?startYear > '1848')

SERVICE wikibase:label { bd:serviceParam wikibase:language "en" }
}
ORDER BY ?startYear
LIMIT 1500