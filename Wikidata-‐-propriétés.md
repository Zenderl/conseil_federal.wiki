# wikidata - propriétés
cette page permet de lister les propriétés de ma population, la [liste complète sous forme CSV] est disponible sur l'onglet code

``` spaqrl
SELECT ?p ?propLabel ?eff
WHERE {
{
SELECT ?p  (count(*) as ?eff)
 WHERE {
  {?item  wdt:P39 wd:Q18510612} 
 ?item wdt:P31 wd:Q5; # Any instance of a human.
        wdt:P569 ?birthDate.
 ?item  ?p ?o.
 BIND(REPLACE(str(?birthDate), "(.*)([0-9]{4})(.*)", "$2") AS ?year)
 FILTER(xsd:integer(?year) > 1848 && xsd:integer(?year) < 2019)
 }
GROUP BY ?p 

}
?prop wikibase:directClaim ?p .

SERVICE wikibase:label { bd:serviceParam wikibase:language "en". } 
}  
ORDER BY DESC(?eff)
```