# wikidata - propriétés
cette page permet de lister les propriétés de ma population, la [liste complète sous forme CSV](https://github.com/Zenderl/conseil_federal/blob/main/propri%C3%A9t%C3%A9s_CN.csv) est disponible sur l'onglet code. les propriétés sont répertoriées entre 1848 et 2019, pour la suite des analyses la période va peut-être changer, mais il me semblait important de lister l'ensemble de la période d'existence du Conseil national

Pour la suite du travail, je conserve uniquement les individus né.e.s entre 1900 et 2000 afin d'être sure d'avoir assez d'informations sur leurs propriétés (parti, langue, ...)

```spaqrl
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



| P | propLabel | eff |
|---|-----------|-----|
[propriétés_CN.csv](https://github.com/Zenderl/conseil_federal/files/15064446/proprietes_CN.csv)

compris comment réaliser un tableau, mais pas pour le remplir de manioère automatique
