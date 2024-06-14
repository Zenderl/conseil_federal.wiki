# wikidata - propriétés
cette page permet de lister les propriétés de ma population, la [liste complète sous forme CSV](https://github.com/Zenderl/conseil_federal/blob/main/propri%C3%A9t%C3%A9s_CN.csv) est disponible sur l'onglet code. les propriétés sont répertoriées entre 1848 et 2019, il semblait important de lister l'ensemble de la période d'existence du Conseil national. Pour la suite du travail, je conserve uniquement les individus né.e.s entre 1900 et 2000 afin d'être sure d'avoir assez d'informations sur leurs propriétés (parti, langue, ...) et pouvoir ainsi proposer une analyse pertinente.

## propriétés de ma population 
Les points ci-dessous détaille les proprités sur les quelles nous avons souhaité nous baser au début du projet pour faire ma base de données et ensuite les analyses. Pour chacun des éléments un commentaire est ajouté afin d'expliquer ce qui a pu être réalisé et utilisé.

Pour ce projet nous allons avoir besoin ...
### de disposer d'une analyse de distribution de variables qualitatives dans le temps
On peut voir l'évolution des représentant.e.s par parti dans le temps
on a besoin des propriétés suivantes
* nom des parti P102
* nom de l'individu P734
* prénom de l'individu P735
* date de naissance P569 
> pour l'ensemble de la base de données, il a été préféré de tirer le label/nom de la propriété P31 'item', cela permet de réunir en une données l'identité des individus.

### d'une ou plus analyses bivariées
Un exemple d'analyse bivariée serait de voir la répartition des femmes suivant les partis
on a besoin des propriétés suivantes 
* genre P21
* nom du parti P102
* nom P734
* prénom P735
* date de naissance P569
> comme pour le point précédent, il a été choisi de se baser sur l'item pour l'identité des individus, mais sinon cette analyse a pu être réalisée

Un autre exemple serait de voir la répartition des partis selon les cantons
on a besoin des propriétés suivantes 
* nom P734
* prénom P735
* nom du parti P102
* **canton** essayer de mettre pe electoral district P768
* langue P1412 (si on veut aller plus loin)
* date de naissance P569 
> comme défini juste en dessous, la mention des cantons et même des districts éléctoraux ne sont pas disponible dans le wikidata de mes individus. Cette analyse a donc dû être contournée pour s'intéresser plutôt à la répartition des régions linguistiques

Si j'utilise que wikidata pour trouver des données, je peux remplacer l'analyse par canton en regardant la répartition linguistique suivant le parti.
on a besoin des propriétés suivantes
* nom P734
* prénom P735
* nom du parti P102
* langue P1412
*date de naissance P569

### de connaître des relations directes entre personnes (ex.: étudiant/élève de ou semblable)
On peut essayer de voir qui était membre avec qui au Conseil national. c'est faible comme analyse, mais on est sur qu'il y a les données sur wikidata
on a besoin des propriétés suivantes
* nom P734
* prénom P735
* date de début P580
* date de fin P582
* mandat au CN P39
* date de naissance P569 
> cette analyse n'a pas pu être réalisée car, comme expliqué dans le [wikidata introduction](https://github.com/Zenderl/conseil_federal/wiki/wikidata--%E2%80%90-introduction) il n'y a pas de données pour les dates des mandats..

### de connaître des appartenance à des organisations
On peut regarder la participation à une organisation léguilative cantonale ou à un executif cantonal
on a besoin des propriétés suivantes 
* nom P734
* prénom P735
* mandat/occupation P39 (position held)
* **type de mandat**
* **canton** (est-ce que c'est important ou ca complique trop)
* date de naissance P569
> le problème c'est que wikidata ne donne pas d'infos sur les occupations politiques autres que conseil fédéral ou conseil national puor plus de 50% de la population. Sans sortir des bases de données de wikidata, cette analyse n'est pas pertinente dans les résultats qu'elle peut proposer.


## requêtes de travail
cette requête sparql permet de lister les propriétés de ma population sur wikidata et ainsi pouvoir confronter mes propositions d'analyse avec les propriétés disponible.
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


Tableau des propriétés correspondant au CSV
|p                                         |propLabel                                                  |eff |
|------------------------------------------|-----------------------------------------------------------|----|
|http://www.wikidata.org/prop/direct/P39   |position held                                              |3098|
|http://www.wikidata.org/prop/direct/P106  |occupation                                                 |3068|
|http://www.wikidata.org/prop/direct/P27   |country of citizenship                                     |2311|
|http://www.wikidata.org/prop/direct/P569  |date of birth                                              |2310|
|http://www.wikidata.org/prop/direct/P735  |given name                                                 |2300|
|http://www.wikidata.org/prop/direct/P31   |instance of                                                |2266|
|http://www.wikidata.org/prop/direct/P21   |sex or gender                                              |2265|
|http://www.wikidata.org/prop/direct/P1307 |Swiss parliament ID                                        |2022|
|http://www.wikidata.org/prop/direct/P214  |VIAF ID                                                    |1941|
|http://www.wikidata.org/prop/direct/P734  |family name                                                |1885|
|http://www.wikidata.org/prop/direct/P227  |GND ID                                                     |1816|
|http://www.wikidata.org/prop/direct/P6231 |BDELIS ID                                                  |1799|
|http://www.wikidata.org/prop/direct/P570  |date of death                                              |1545|
|http://www.wikidata.org/prop/direct/P902  |HDS ID                                                     |1536|
|http://www.wikidata.org/prop/direct/P102  |member of political party                                  |1533|
|http://www.wikidata.org/prop/direct/P937  |work location                                              |1527|
|http://www.wikidata.org/prop/direct/P19   |place of birth                                             |1524|
|http://www.wikidata.org/prop/direct/P1412 |languages spoken, written or signed                        |1500|
|http://www.wikidata.org/prop/direct/P2671 |Google Knowledge Graph ID                                  |1159|
|http://www.wikidata.org/prop/direct/P18   |image                                                      |1152|
|http://www.wikidata.org/prop/direct/P701  |Dodis ID                                                   |1133|
|http://www.wikidata.org/prop/direct/P1559 |name in native language                                    |1004|
|http://www.wikidata.org/prop/direct/P7859 |WorldCat Identities ID (superseded)                        |984 |
|http://www.wikidata.org/prop/direct/P10632|OpenSanctions ID                                           |968 |
|http://www.wikidata.org/prop/direct/P1321 |place of origin (Switzerland)                              |925 |
|http://www.wikidata.org/prop/direct/P20   |place of death                                             |713 |
|http://www.wikidata.org/prop/direct/P373  |Commons category                                           |650 |
|http://www.wikidata.org/prop/direct/P213  |ISNI                                                       |498 |
|http://www.wikidata.org/prop/direct/P69   |educated at                                                |430 |
|http://www.wikidata.org/prop/direct/P646  |Freebase ID                                                |381 |
|http://www.wikidata.org/prop/direct/P269  |IdRef ID                                                   |338 |
|http://www.wikidata.org/prop/direct/P856  |official website                                           |329 |
|http://www.wikidata.org/prop/direct/P7902 |Deutsche Biographie (GND) ID                               |324 |
|http://www.wikidata.org/prop/direct/P244  |Library of Congress authority ID                           |317 |
|http://www.wikidata.org/prop/direct/P9352 |Portrait Archive ID                                        |249 |
|http://www.wikidata.org/prop/direct/P8474 |lobbywatch.ch ID of a member of the Swiss parliament       |228 |
|http://www.wikidata.org/prop/direct/P1006 |Nationale Thesaurus voor Auteursnamen ID                   |205 |
|http://www.wikidata.org/prop/direct/P1344 |participant in                                             |175 |
|http://www.wikidata.org/prop/direct/P3368 |Prabook ID                                                 |167 |
|http://www.wikidata.org/prop/direct/P1207 |NUKAT ID                                                   |157 |
|http://www.wikidata.org/prop/direct/P463  |member of                                                  |133 |
|http://www.wikidata.org/prop/direct/P268  |Bibliothèque nationale de France ID                        |128 |
|http://www.wikidata.org/prop/direct/P108  |employer                                                   |117 |
|http://www.wikidata.org/prop/direct/P551  |residence                                                  |117 |
|http://www.wikidata.org/prop/direct/P1284 |Munzinger person ID                                        |116 |
|http://www.wikidata.org/prop/direct/P101  |field of work                                              |107 |
|http://www.wikidata.org/prop/direct/P8189 |National Library of Israel J9U ID                          |104 |
|http://www.wikidata.org/prop/direct/P103  |native language                                            |103 |
|http://www.wikidata.org/prop/direct/P2163 |FAST ID                                                    |102 |
|http://www.wikidata.org/prop/direct/P3065 |RERO ID (obsolete)                                         |100 |
|http://www.wikidata.org/prop/direct/P9113 |Patrinum ID                                                |93  |
|http://www.wikidata.org/prop/direct/P1331 |PACE member ID                                             |92  |
|http://www.wikidata.org/prop/direct/P3987 |SHARE Catalogue author ID                                  |85  |
|http://www.wikidata.org/prop/direct/P40   |child                                                      |84  |
|http://www.wikidata.org/prop/direct/P22   |father                                                     |75  |
|http://www.wikidata.org/prop/direct/P140  |religion or worldview                                      |74  |
|http://www.wikidata.org/prop/direct/P1889 |different from                                             |73  |
|http://www.wikidata.org/prop/direct/P691  |NL CR AUT ID                                               |71  |
|http://www.wikidata.org/prop/direct/P2002 |X username                                                 |69  |
|http://www.wikidata.org/prop/direct/P119  |place of burial                                            |68  |
|http://www.wikidata.org/prop/direct/P166  |award received                                             |68  |
|http://www.wikidata.org/prop/direct/P6424 |affiliation string                                         |66  |
|http://www.wikidata.org/prop/direct/P1442 |image of grave                                             |64  |
|http://www.wikidata.org/prop/direct/P512  |academic degree                                            |62  |
|http://www.wikidata.org/prop/direct/P7293 |PLWABN ID                                                  |59  |
|http://www.wikidata.org/prop/direct/P8750 |Unione Romana Biblioteche Scientifiche ID                  |59  |
|http://www.wikidata.org/prop/direct/P9918 |Kallías ID                                                 |53  |
|http://www.wikidata.org/prop/direct/P12458|Parsifal cluster ID                                        |51  |
|http://www.wikidata.org/prop/direct/P26   |spouse                                                     |48  |
|http://www.wikidata.org/prop/direct/P10553|IxTheo authority ID                                        |47  |
|http://www.wikidata.org/prop/direct/P8687 |social media followers                                     |45  |
|http://www.wikidata.org/prop/direct/P5019 |Brockhaus Enzyklopädie online ID                           |44  |
|http://www.wikidata.org/prop/direct/P3889 |Swiss Federal Archives ID                                  |43  |
|http://www.wikidata.org/prop/direct/P2600 |Geni.com profile ID                                        |41  |
|http://www.wikidata.org/prop/direct/P1038 |relative                                                   |40  |
|http://www.wikidata.org/prop/direct/P4293 |PM20 folder ID                                             |40  |
|http://www.wikidata.org/prop/direct/P10677|Winterthur Glossar ID                                      |40  |
|http://www.wikidata.org/prop/direct/P648  |Open Library ID                                            |36  |
|http://www.wikidata.org/prop/direct/P3373 |sibling                                                    |36  |
|http://www.wikidata.org/prop/direct/P185  |doctoral student                                           |34  |
|http://www.wikidata.org/prop/direct/P1416 |affiliation                                                |33  |
|http://www.wikidata.org/prop/direct/P8034 |Vatican Library VcBA ID                                    |32  |
|http://www.wikidata.org/prop/direct/P485  |archives at                                                |31  |
|http://www.wikidata.org/prop/direct/P11249|KBR person ID                                              |30  |
|http://www.wikidata.org/prop/direct/P1343 |described by source                                        |29  |
|http://www.wikidata.org/prop/direct/P8974 |SAPA ID                                                    |29  |
|http://www.wikidata.org/prop/direct/P10527|documentation files at                                     |29  |
|http://www.wikidata.org/prop/direct/P1276 |Dictionnaire du Jura ID                                    |28  |
|http://www.wikidata.org/prop/direct/P3602 |candidacy in election                                      |26  |
|http://www.wikidata.org/prop/direct/P396  |SBN author ID                                              |25  |
|http://www.wikidata.org/prop/direct/P1695 |NLP ID (old)                                               |25  |
|http://www.wikidata.org/prop/direct/P1015 |NORAF ID                                                   |24  |
|http://www.wikidata.org/prop/direct/P1971 |number of children                                         |24  |
|http://www.wikidata.org/prop/direct/P410  |military rank                                              |22  |
|http://www.wikidata.org/prop/direct/P509  |cause of death                                             |21  |
|http://www.wikidata.org/prop/direct/P1280 |CONOR.SI ID                                                |21  |
|http://www.wikidata.org/prop/direct/P6379 |has works in the collection                                |20  |
|http://www.wikidata.org/prop/direct/P271  |NACSIS-CAT author ID                                       |18  |
|http://www.wikidata.org/prop/direct/P641  |sport                                                      |18  |
|http://www.wikidata.org/prop/direct/P1196 |manner of death                                            |18  |
|http://www.wikidata.org/prop/direct/P11496|CiNii Research ID                                          |18  |
|http://www.wikidata.org/prop/direct/P949  |National Library of Israel ID (old)                        |17  |
|http://www.wikidata.org/prop/direct/P1017 |Vatican Library ID (former scheme)                         |16  |
|http://www.wikidata.org/prop/direct/P5731 |Angelicum ID                                               |16  |
|http://www.wikidata.org/prop/direct/P345  |IMDb ID                                                    |15  |
|http://www.wikidata.org/prop/direct/P2949 |WikiTree person ID                                         |15  |
|http://www.wikidata.org/prop/direct/P7763 |copyright status as a creator                              |15  |
|http://www.wikidata.org/prop/direct/P1477 |birth name                                                 |14  |
|http://www.wikidata.org/prop/direct/P1801 |plaque image                                               |14  |
|http://www.wikidata.org/prop/direct/P5008 |on focus list of Wikimedia project                         |14  |
|http://www.wikidata.org/prop/direct/P6770 |Swiss National Sound Archives ID                           |14  |
|http://www.wikidata.org/prop/direct/P1291 |Association Authors of Switzerland ID (former scheme)      |13  |
|http://www.wikidata.org/prop/direct/P2348 |time period                                                |13  |
|http://www.wikidata.org/prop/direct/P3630 |Babelio author ID                                          |13  |
|http://www.wikidata.org/prop/direct/P3762 |openMLOL author ID                                         |13  |
|http://www.wikidata.org/prop/direct/P5306 |LONSEA ID                                                  |13  |
|http://www.wikidata.org/prop/direct/P5739 |Pontificia Università della Santa Croce ID                 |13  |
|http://www.wikidata.org/prop/direct/P8286 |Olympedia people ID                                        |13  |
|http://www.wikidata.org/prop/direct/P9046 |A*dS Encyclopedia ID                                       |13  |
|http://www.wikidata.org/prop/direct/P135  |movement                                                   |12  |
|http://www.wikidata.org/prop/direct/P4432 |AKL Online artist ID                                       |12  |
|http://www.wikidata.org/prop/direct/P9029 |Viceversa Letteratura author ID                            |12  |
|http://www.wikidata.org/prop/direct/P910  |topic's main category                                      |11  |
|http://www.wikidata.org/prop/direct/P1741 |GTAA ID                                                    |11  |
|http://www.wikidata.org/prop/direct/P2732 |Persée author ID                                           |11  |
|http://www.wikidata.org/prop/direct/P10168|Zürich Herbaria collector ID                               |11  |
|http://www.wikidata.org/prop/direct/P935  |Commons gallery                                            |10  |
|http://www.wikidata.org/prop/direct/P1005 |Portuguese National Library author ID                      |10  |
|http://www.wikidata.org/prop/direct/P6104 |maintained by WikiProject                                  |10  |
|http://www.wikidata.org/prop/direct/P8179 |Canadiana Name Authority ID                                |10  |
|http://www.wikidata.org/prop/direct/P8349 |Proleksis enciklopedija ID                                 |10  |
|http://www.wikidata.org/prop/direct/P9371 |FranceArchives agent ID                                    |10  |
|http://www.wikidata.org/prop/direct/P2013 |Facebook username                                          |9   |
|http://www.wikidata.org/prop/direct/P6886 |writing language                                           |9   |
|http://www.wikidata.org/prop/direct/P25   |mother                                                     |8   |
|http://www.wikidata.org/prop/direct/P184  |doctoral advisor                                           |8   |
|http://www.wikidata.org/prop/direct/P434  |MusicBrainz artist ID                                      |8   |
|http://www.wikidata.org/prop/direct/P1255 |HelveticArchives ID                                        |8   |
|http://www.wikidata.org/prop/direct/P1253 |BCU Ecrivainsvd ID                                         |8   |
|http://www.wikidata.org/prop/direct/P2003 |Instagram username                                         |8   |
|http://www.wikidata.org/prop/direct/P11182|UOM ID                                                     |8   |
|http://www.wikidata.org/prop/direct/P349  |NDL Authority ID                                           |7   |
|http://www.wikidata.org/prop/direct/P866  |Perlentaucher ID                                           |7   |
|http://www.wikidata.org/prop/direct/P1315 |NLA Trove people ID                                        |7   |
|http://www.wikidata.org/prop/direct/P1362 |Theaterlexikon der Schweiz ID                              |7   |
|http://www.wikidata.org/prop/direct/P1580 |University of Barcelona authority ID (former scheme)       |7   |
|http://www.wikidata.org/prop/direct/P1871 |CERL Thesaurus ID                                          |7   |
|http://www.wikidata.org/prop/direct/P53   |family                                                     |6   |
|http://www.wikidata.org/prop/direct/P245  |Union List of Artist Names ID                              |6   |
|http://www.wikidata.org/prop/direct/P860  |e-archiv.li ID                                             |6   |
|http://www.wikidata.org/prop/direct/P973  |described at URL                                           |6   |
|http://www.wikidata.org/prop/direct/P1375 |NSK ID                                                     |6   |
|http://www.wikidata.org/prop/direct/P1368 |National Library of Latvia ID                              |6   |
|http://www.wikidata.org/prop/direct/P3430 |SNAC ARK ID                                                |6   |
|http://www.wikidata.org/prop/direct/P5508 |archINFORM person/group ID                                 |6   |
|http://www.wikidata.org/prop/direct/P6634 |LinkedIn personal profile ID                               |6   |
|http://www.wikidata.org/prop/direct/P7305 |Online PWN Encyclopedia ID                                 |6   |
|http://www.wikidata.org/prop/direct/P8851 |CONOR.SR ID                                                |6   |
|http://www.wikidata.org/prop/direct/P9037 |BHCL UUID                                                  |6   |
|http://www.wikidata.org/prop/direct/P9720 |fotoCH photographer ID                                     |6   |
|http://www.wikidata.org/prop/direct/P54   |member of sports team                                      |5   |
|http://www.wikidata.org/prop/direct/P109  |signature                                                  |5   |
|http://www.wikidata.org/prop/direct/P409  |Libraries Australia ID                                     |5   |
|http://www.wikidata.org/prop/direct/P802  |student                                                    |5   |
|http://www.wikidata.org/prop/direct/P950  |National Library of Spain ID                               |5   |
|http://www.wikidata.org/prop/direct/P1417 |Encyclopædia Britannica Online ID                          |5   |
|http://www.wikidata.org/prop/direct/P1447 |Sports-Reference.com Olympic athlete ID (archived)         |5   |
|http://www.wikidata.org/prop/direct/P3348 |National Library of Greece ID                              |5   |
|http://www.wikidata.org/prop/direct/P3360 |Nobel Prize People Nomination ID                           |5   |
|http://www.wikidata.org/prop/direct/P4985 |TMDB person ID                                             |5   |
|http://www.wikidata.org/prop/direct/P6275 |copyright representative                                   |5   |
|http://www.wikidata.org/prop/direct/P6107 |Winterthur Glossar URL (DEPRECATED)                        |5   |
|http://www.wikidata.org/prop/direct/P7699 |National Library of Lithuania ID                           |5   |
|http://www.wikidata.org/prop/direct/P9984 |CANTIC ID                                                  |5   |
|http://www.wikidata.org/prop/direct/P10832|WorldCat Entities ID                                       |5   |
|http://www.wikidata.org/prop/direct/P11686|University of Barcelona authority ID                       |5   |
|http://www.wikidata.org/prop/direct/P451  |unmarried partner                                          |4   |
|http://www.wikidata.org/prop/direct/P535  |Find a Grave memorial ID                                   |4   |
|http://www.wikidata.org/prop/direct/P650  |RKDartists ID                                              |4   |
|http://www.wikidata.org/prop/direct/P781  |SIKART ID                                                  |4   |
|http://www.wikidata.org/prop/direct/P906  |SELIBR ID                                                  |4   |
|http://www.wikidata.org/prop/direct/P2268 |Musée d'Orsay artist ID                                    |4   |
|http://www.wikidata.org/prop/direct/P2605 |ČSFD person ID                                             |4   |
|http://www.wikidata.org/prop/direct/P2963 |Goodreads author ID                                        |4   |
|http://www.wikidata.org/prop/direct/P3365 |Treccani ID                                                |4   |
|http://www.wikidata.org/prop/direct/P4342 |Store norske leksikon ID                                   |4   |
|http://www.wikidata.org/prop/direct/P5034 |National Library of Korea ID                               |4   |
|http://www.wikidata.org/prop/direct/P5587 |Libris-URI                                                 |4   |
|http://www.wikidata.org/prop/direct/P6706 |De Agostini ID                                             |4   |
|http://www.wikidata.org/prop/direct/P8168 |FactGrid item ID                                           |4   |
|http://www.wikidata.org/prop/direct/P8313 |Den Store Danske ID                                        |4   |
|http://www.wikidata.org/prop/direct/P8081 |WBIS ID                                                    |4   |
|http://www.wikidata.org/prop/direct/P8795 |Diamond Catalogue ID for persons and organisations         |4   |
|http://www.wikidata.org/prop/direct/P9097 |American Academy in Rome ID                                |4   |
|http://www.wikidata.org/prop/direct/P8849 |CONOR.BG ID                                                |4   |
|http://www.wikidata.org/prop/direct/P10351|Turin University student ID                                |4   |
|http://www.wikidata.org/prop/direct/P12098|Kinobox person ID                                          |4   |
|http://www.wikidata.org/prop/direct/P549  |Mathematics Genealogy Project ID                           |3   |
|http://www.wikidata.org/prop/direct/P886  |Lexicon istoric retic ID                                   |3   |
|http://www.wikidata.org/prop/direct/P1581 |official blog URL                                          |3   |
|http://www.wikidata.org/prop/direct/P2031 |work period (start)                                        |3   |
|http://www.wikidata.org/prop/direct/P2383 |CTHS person ID                                             |3   |
|http://www.wikidata.org/prop/direct/P2799 |BVMC person ID                                             |3   |
|http://www.wikidata.org/prop/direct/P2843 |Benezit ID                                                 |3   |
|http://www.wikidata.org/prop/direct/P3280 |BAnQ authority ID                                          |3   |
|http://www.wikidata.org/prop/direct/P3901 |ADAGP artist ID                                            |3   |
|http://www.wikidata.org/prop/direct/P4663 |DACS ID (former)                                           |3   |
|http://www.wikidata.org/prop/direct/P5645 |Académie française award winner ID                         |3   |
|http://www.wikidata.org/prop/direct/P5504 |RISM ID                                                    |3   |
|http://www.wikidata.org/prop/direct/P7444 |Rijksmuseum Research Library authority ID                  |3   |
|http://www.wikidata.org/prop/direct/P7929 |Roglo person ID                                            |3   |
|http://www.wikidata.org/prop/direct/P9493 |artist files at                                            |3   |
|http://www.wikidata.org/prop/direct/P10013|SNSF person ID                                             |3   |
|http://www.wikidata.org/prop/direct/P10302|Film.ru person ID                                          |3   |
|http://www.wikidata.org/prop/direct/P10347|World Economic Forum ID                                    |3   |
|http://www.wikidata.org/prop/direct/P10706|DACS ID (2022)                                             |3   |
|http://www.wikidata.org/prop/direct/P800  |notable work                                               |2   |
|http://www.wikidata.org/prop/direct/P968  |email address                                              |2   |
|http://www.wikidata.org/prop/direct/P1050 |medical condition                                          |2   |
|http://www.wikidata.org/prop/direct/P1066 |student of                                                 |2   |
|http://www.wikidata.org/prop/direct/P1185 |Rodovid ID                                                 |2   |
|http://www.wikidata.org/prop/direct/P1273 |CANTIC ID (former scheme)                                  |2   |
|http://www.wikidata.org/prop/direct/P1399 |convicted of                                               |2   |
|http://www.wikidata.org/prop/direct/P1448 |official name                                              |2   |
|http://www.wikidata.org/prop/direct/P1449 |nickname                                                   |2   |
|http://www.wikidata.org/prop/direct/P1472 |Commons Creator page                                       |2   |
|http://www.wikidata.org/prop/direct/P1556 |zbMATH author ID                                           |2   |
|http://www.wikidata.org/prop/direct/P1953 |Discogs artist ID                                          |2   |
|http://www.wikidata.org/prop/direct/P2032 |work period (end)                                          |2   |
|http://www.wikidata.org/prop/direct/P2397 |YouTube channel ID                                         |2   |
|http://www.wikidata.org/prop/direct/P2604 |Kinopoisk person ID                                        |2   |
|http://www.wikidata.org/prop/direct/P2639 |Filmportal ID                                              |2   |
|http://www.wikidata.org/prop/direct/P3171 |Olympic.org athlete ID (archived)                          |2   |
|http://www.wikidata.org/prop/direct/P3222 |NE.se ID                                                   |2   |
|http://www.wikidata.org/prop/direct/P3219 |Encyclopædia Universalis ID                                |2   |
|http://www.wikidata.org/prop/direct/P3919 |contributed to creative work                               |2   |
|http://www.wikidata.org/prop/direct/P4033 |Mastodon address                                           |2   |
|http://www.wikidata.org/prop/direct/P4114 |ADK member ID                                              |2   |
|http://www.wikidata.org/prop/direct/P4223 |Treccani's Enciclopedia Italiana ID                        |2   |
|http://www.wikidata.org/prop/direct/P4862 |Amazon author ID                                           |2   |
|http://www.wikidata.org/prop/direct/P4927 |Invaluable.com person ID                                   |2   |
|http://www.wikidata.org/prop/direct/P4955 |MR Author ID                                               |2   |
|http://www.wikidata.org/prop/direct/P5375 |BIU Santé person ID                                        |2   |
|http://www.wikidata.org/prop/direct/P5370 |Entomologists of the World ID                              |2   |
|http://www.wikidata.org/prop/direct/P5815 |Olympics.com athlete ID                                    |2   |
|http://www.wikidata.org/prop/direct/P6404 |Treccani's Dizionario di Storia ID                         |2   |
|http://www.wikidata.org/prop/direct/P6872 |has written for                                            |2   |
|http://www.wikidata.org/prop/direct/P6677 |OpenEdition Books author ID                                |2   |
|http://www.wikidata.org/prop/direct/P6722 |FemBio ID                                                  |2   |
|http://www.wikidata.org/prop/direct/P7369 |National Library of Chile ID                               |2   |
|http://www.wikidata.org/prop/direct/P7400 |LibraryThing author ID                                     |2   |
|http://www.wikidata.org/prop/direct/P7208 |Liber Liber author ID                                      |2   |
|http://www.wikidata.org/prop/direct/P7545 |askArt person ID                                           |2   |
|http://www.wikidata.org/prop/direct/P7578 |DUC ID                                                     |2   |
|http://www.wikidata.org/prop/direct/P7704 |Europeana entity                                           |2   |
|http://www.wikidata.org/prop/direct/P7848 |Frick Art Reference Library Artist File ID                 |2   |
|http://www.wikidata.org/prop/direct/P7982 |Hrvatska enciklopedija ID                                  |2   |
|http://www.wikidata.org/prop/direct/P8094 |GeneaStar person ID                                        |2   |
|http://www.wikidata.org/prop/direct/P8406 |Grove Art Online ID                                        |2   |
|http://www.wikidata.org/prop/direct/P8852 |facial hair                                                |2   |
|http://www.wikidata.org/prop/direct/P8902 |Archives at Yale agent ID                                  |2   |
|http://www.wikidata.org/prop/direct/P9164 |Svenska Institutet i Rom ID                                |2   |
|http://www.wikidata.org/prop/direct/P9178 |Biblioteca Franco Serantini ID                             |2   |
|http://www.wikidata.org/prop/direct/P9179 |Biblioteca Iglesia Nacional Española en Roma ID            |2   |
|http://www.wikidata.org/prop/direct/P9247 |Pontifical University of Salamanca ID                      |2   |
|http://www.wikidata.org/prop/direct/P9251 |Cyprus University of Technology ID                         |2   |
|http://www.wikidata.org/prop/direct/P10141|Academy of Athens authority ID                             |2   |
|http://www.wikidata.org/prop/direct/P10299|Leopoldina member ID (new)                                 |2   |
|http://www.wikidata.org/prop/direct/P11239|DFK Paris person ID                                        |2   |
|http://www.wikidata.org/prop/direct/P11710|LIBRA Unine ID                                             |2   |
|http://www.wikidata.org/prop/direct/P12086|WikiKids ID                                                |2   |
|http://www.wikidata.org/prop/direct/P12483|PMB – Personen der Moderne Basis person ID                 |2   |
|http://www.wikidata.org/prop/direct/P12582|Oxford Reference overview ID                               |2   |
|http://www.wikidata.org/prop/direct/P12597|museum-digital person ID                                   |2   |
|http://www.wikidata.org/prop/direct/P12607|droitne.ch author ID                                       |2   |
|http://www.wikidata.org/prop/direct/P94   |coat of arms image                                         |1   |
|http://www.wikidata.org/prop/direct/P136  |genre                                                      |1   |
|http://www.wikidata.org/prop/direct/P241  |military branch                                            |1   |
|http://www.wikidata.org/prop/direct/P361  |part of                                                    |1   |
|http://www.wikidata.org/prop/direct/P413  |position played on team / speciality                       |1   |
|http://www.wikidata.org/prop/direct/P495  |country of origin                                          |1   |
|http://www.wikidata.org/prop/direct/P496  |ORCID iD                                                   |1   |
|http://www.wikidata.org/prop/direct/P598  |commander of (DEPRECATED)                                  |1   |
|http://www.wikidata.org/prop/direct/P607  |conflict                                                   |1   |
|http://www.wikidata.org/prop/direct/P611  |religious order                                            |1   |
|http://www.wikidata.org/prop/direct/P723  |Digitale Bibliotheek voor de Nederlandse Letteren author ID|1   |
|http://www.wikidata.org/prop/direct/P737  |influenced by                                              |1   |
|http://www.wikidata.org/prop/direct/P1053 |ResearcherID                                               |1   |
|http://www.wikidata.org/prop/direct/P1146 |World Athletics athlete ID                                 |1   |
|http://www.wikidata.org/prop/direct/P1153 |Scopus author ID                                           |1   |
|http://www.wikidata.org/prop/direct/P1233 |Internet Speculative Fiction Database author ID            |1   |
|http://www.wikidata.org/prop/direct/P1248 |KulturNav-ID                                               |1   |
|http://www.wikidata.org/prop/direct/P1263 |NNDB people ID                                             |1   |
|http://www.wikidata.org/prop/direct/P1258 |Rotten Tomatoes ID                                         |1   |
|http://www.wikidata.org/prop/direct/P1266 |AlloCiné person ID                                         |1   |
|http://www.wikidata.org/prop/direct/P1285 |Munzinger Sport number                                     |1   |
|http://www.wikidata.org/prop/direct/P1299 |depicted by                                                |1   |
|http://www.wikidata.org/prop/direct/P1296 |Gran Enciclopèdia Catalana ID (former scheme)              |1   |
|http://www.wikidata.org/prop/direct/P1309 |EGAXA ID                                                   |1   |
|http://www.wikidata.org/prop/direct/P1317 |floruit                                                    |1   |
|http://www.wikidata.org/prop/direct/P1327 |partner in business or sport                               |1   |
|http://www.wikidata.org/prop/direct/P1340 |eye color                                                  |1   |
|http://www.wikidata.org/prop/direct/P1367 |Art UK artist ID                                           |1   |
|http://www.wikidata.org/prop/direct/P1409 |Cycling Archives cyclist ID                                |1   |
|http://www.wikidata.org/prop/direct/P1411 |nominated for                                              |1   |
|http://www.wikidata.org/prop/direct/P1617 |BBC Things ID                                              |1   |
|http://www.wikidata.org/prop/direct/P1635 |religious name                                             |1   |
|http://www.wikidata.org/prop/direct/P1663 |ProCyclingStats cyclist ID                                 |1   |
|http://www.wikidata.org/prop/direct/P1711 |British Museum person or institution ID                    |1   |
|http://www.wikidata.org/prop/direct/P1728 |AllMusic artist ID                                         |1   |
|http://www.wikidata.org/prop/direct/P1766 |place name sign                                            |1   |
|http://www.wikidata.org/prop/direct/P1819 |genealogics.org person ID                                  |1   |
|http://www.wikidata.org/prop/direct/P1884 |hair color                                                 |1   |
|http://www.wikidata.org/prop/direct/P1890 |CCAB ID                                                    |1   |
|http://www.wikidata.org/prop/direct/P1977 |Les Archives du spectacle person ID                        |1   |
|http://www.wikidata.org/prop/direct/P1988 |Le Delarge artist ID                                       |1   |
|http://www.wikidata.org/prop/direct/P2005 |Catalogus Professorum Halensis ID                          |1   |
|http://www.wikidata.org/prop/direct/P2019 |AllMovie person ID                                         |1   |
|http://www.wikidata.org/prop/direct/P2042 |Artsy artist ID                                            |1   |
|http://www.wikidata.org/prop/direct/P2041 |National Gallery of Victoria artist ID                     |1   |
|http://www.wikidata.org/prop/direct/P2048 |height                                                     |1   |
|http://www.wikidata.org/prop/direct/P2067 |mass                                                       |1   |
|http://www.wikidata.org/prop/direct/P2091 |World Rowing ID                                            |1   |
|http://www.wikidata.org/prop/direct/P2174 |Museum of Modern Art artist ID                             |1   |
|http://www.wikidata.org/prop/direct/P2168 |Swedish Film Database person ID                            |1   |
|http://www.wikidata.org/prop/direct/P2191 |Vegetti Catalog of Fantastic Literature NILF ID            |1   |
|http://www.wikidata.org/prop/direct/P2252 |National Gallery of Art artist ID                          |1   |
|http://www.wikidata.org/prop/direct/P2280 |Austrian Parliament ID                                     |1   |
|http://www.wikidata.org/prop/direct/P2418 |Structurae person ID                                       |1   |
|http://www.wikidata.org/prop/direct/P2456 |DBLP author ID                                             |1   |
|http://www.wikidata.org/prop/direct/P2481 |Elite Prospects player ID                                  |1   |
|http://www.wikidata.org/prop/direct/P2538 |Nationalmuseum Sweden ID                                   |1   |
|http://www.wikidata.org/prop/direct/P2607 |BookBrainz author ID                                       |1   |
|http://www.wikidata.org/prop/direct/P2650 |interested in                                              |1   |
|http://www.wikidata.org/prop/direct/P2734 |Unz Review author ID                                       |1   |
|http://www.wikidata.org/prop/direct/P2750 |Photographers’ Identities Catalog ID                       |1   |
|http://www.wikidata.org/prop/direct/P2767 |JudoInside judoka ID                                       |1   |
|http://www.wikidata.org/prop/direct/P2772 |FIS alpine skier ID                                        |1   |
|http://www.wikidata.org/prop/direct/P2850 |Apple Music artist ID (U.S. version)                       |1   |
|http://www.wikidata.org/prop/direct/P2868 |subject has role                                           |1   |
|http://www.wikidata.org/prop/direct/P2924 |Great Russian Encyclopedia Online ID (old version)         |1   |
|http://www.wikidata.org/prop/direct/P3361 |PictoRight ID code                                         |1   |
|http://www.wikidata.org/prop/direct/P3413 |Leopoldina member ID (superseded)                          |1   |
|http://www.wikidata.org/prop/direct/P3618 |base salary                                                |1   |
|http://www.wikidata.org/prop/direct/P3453 |IPI base code                                              |1   |
|http://www.wikidata.org/prop/direct/P3684 |Driver Database driver ID                                  |1   |
|http://www.wikidata.org/prop/direct/P3847 |Open Library subject ID                                    |1   |
|http://www.wikidata.org/prop/direct/P3887 |KVAB member ID                                             |1   |
|http://www.wikidata.org/prop/direct/P3888 |Boijmans artist ID                                         |1   |
|http://www.wikidata.org/prop/direct/P3782 |Artnet artist ID                                           |1   |
|http://www.wikidata.org/prop/direct/P3965 |Bridgeman artist ID                                        |1   |
|http://www.wikidata.org/prop/direct/P3980 |Unifrance person ID                                        |1   |
|http://www.wikidata.org/prop/direct/P4012 |Semantic Scholar author ID                                 |1   |
|http://www.wikidata.org/prop/direct/P4081 |BHL creator ID                                             |1   |
|http://www.wikidata.org/prop/direct/P4124 |Who's Who in France biography ID                           |1   |
|http://www.wikidata.org/prop/direct/P4343 |WBPLN author ID                                            |1   |
|http://www.wikidata.org/prop/direct/P4145 |Athenaeum person ID                                        |1   |
|http://www.wikidata.org/prop/direct/P4177 |Finnish National Gallery artist ID                         |1   |
|http://www.wikidata.org/prop/direct/P4200 |Christie's creator ID                                      |1   |
|http://www.wikidata.org/prop/direct/P4369 |Cairn author ID                                            |1   |
|http://www.wikidata.org/prop/direct/P4399 |Itaú Cultural ID                                           |1   |
|http://www.wikidata.org/prop/direct/P4439 |MNCARS artist ID                                           |1   |
|http://www.wikidata.org/prop/direct/P4619 |National Library of Brazil ID                              |1   |
|http://www.wikidata.org/prop/direct/P4629 |Online Books Page author ID                                |1   |
|http://www.wikidata.org/prop/direct/P4491 |Isidore scholar ID                                         |1   |
|http://www.wikidata.org/prop/direct/P4514 |Africultures person ID                                     |1   |
|http://www.wikidata.org/prop/direct/P4534 |EUTA person ID                                             |1   |
|http://www.wikidata.org/prop/direct/P4666 |CineMagia person ID                                        |1   |
|http://www.wikidata.org/prop/direct/P4759 |Luminous-Lint ID                                           |1   |
|http://www.wikidata.org/prop/direct/P4772 |compArt person ID                                          |1   |
|http://www.wikidata.org/prop/direct/P4992 |DBA ID                                                     |1   |
|http://www.wikidata.org/prop/direct/P5271 |Saint Louis Art Museum person ID                           |1   |
|http://www.wikidata.org/prop/direct/P5617 |Evene ID                                                   |1   |
|http://www.wikidata.org/prop/direct/P5421 |Trading Card Database person ID                            |1   |
|http://www.wikidata.org/prop/direct/P5419 |NYRB contributor ID                                        |1   |
|http://www.wikidata.org/prop/direct/P5489 |artist-info artist ID                                      |1   |
|http://www.wikidata.org/prop/direct/P5570 |NooSFere author ID                                         |1   |
|http://www.wikidata.org/prop/direct/P5597 |Artcyclopedia artist ID                                    |1   |
|http://www.wikidata.org/prop/direct/P5882 |Muziekweb performer ID                                     |1   |
|http://www.wikidata.org/prop/direct/P6002 |WikiArt ID                                                 |1   |
|http://www.wikidata.org/prop/direct/P6178 |Dimensions author ID                                       |1   |
|http://www.wikidata.org/prop/direct/P6295 |ARTIC artist ID                                            |1   |
|http://www.wikidata.org/prop/direct/P6578 |MutualArt artist ID                                        |1   |
|http://www.wikidata.org/prop/direct/P6645 |Stedelijk Museum Amsterdam ID                              |1   |
|http://www.wikidata.org/prop/direct/P6385 |Krugosvet article                                          |1   |
|http://www.wikidata.org/prop/direct/P6394 |ELNET ID                                                   |1   |
|http://www.wikidata.org/prop/direct/P6802 |related image                                              |1   |
|http://www.wikidata.org/prop/direct/P6812 |AntWiki article ID                                         |1   |
|http://www.wikidata.org/prop/direct/P6821 |Uppsala University Alvin ID                                |1   |
|http://www.wikidata.org/prop/direct/P6844 |abART person ID                                            |1   |
|http://www.wikidata.org/prop/direct/P6698 |Japan Search name ID                                       |1   |
|http://www.wikidata.org/prop/direct/P7502 |Golden ID                                                  |1   |
|http://www.wikidata.org/prop/direct/P7666 |Visuotinė lietuvių enciklopedija ID                        |1   |
|http://www.wikidata.org/prop/direct/P7847 |DigitaltMuseum ID                                          |1   |
|http://www.wikidata.org/prop/direct/P7918 |Médias 19 ID                                               |1   |
|http://www.wikidata.org/prop/direct/P7800 |bauhaus.community ID                                       |1   |
|http://www.wikidata.org/prop/direct/P8214 |curriculum vitae URL                                       |1   |
|http://www.wikidata.org/prop/direct/P8235 |LiederNet composer ID                                      |1   |
|http://www.wikidata.org/prop/direct/P8317 |Philadelphia Museum of Art entity ID                       |1   |
|http://www.wikidata.org/prop/direct/P8547 |BHF author ID                                              |1   |
|http://www.wikidata.org/prop/direct/P9049 |ICCD agent ID                                              |1   |
|http://www.wikidata.org/prop/direct/P9081 |SEARCH on line catalogue ID                                |1   |
|http://www.wikidata.org/prop/direct/P8854 |Salzburgwiki ID                                            |1   |
|http://www.wikidata.org/prop/direct/P8879 |Kinorium person ID                                         |1   |
|http://www.wikidata.org/prop/direct/P9415 |ÖCV Biolex ID                                              |1   |
|http://www.wikidata.org/prop/direct/P9212 |Dizionario biografico online degli anarchici italiani ID   |1   |
|http://www.wikidata.org/prop/direct/P8990 |World Rowing UUID                                          |1   |
|http://www.wikidata.org/prop/direct/P8992 |1914-1918-Online ID                                        |1   |
|http://www.wikidata.org/prop/direct/P9463 |MovieMeter person ID                                       |1   |
|http://www.wikidata.org/prop/direct/P9534 |Biblioteche della Custodia di Terra Santa a Gerusalemme ID |1   |
|http://www.wikidata.org/prop/direct/P9670 |ZKM person ID                                              |1   |
|http://www.wikidata.org/prop/direct/P9682 |Gutenberg Biographics ID                                   |1   |
|http://www.wikidata.org/prop/direct/P9556 |LTit person ID                                             |1   |
|http://www.wikidata.org/prop/direct/P9627 |Romanistenlexikon ID                                       |1   |
|http://www.wikidata.org/prop/direct/P9791 |ASEE person ID                                             |1   |
|http://www.wikidata.org/prop/direct/P9871 |INAPP author ID                                            |1   |
|http://www.wikidata.org/prop/direct/P9885 |Bing entity ID                                             |1   |
|http://www.wikidata.org/prop/direct/P9880 |Festivaletteratura person ID                               |1   |
|http://www.wikidata.org/prop/direct/P10031|Enciclopedia di Roma person ID                             |1   |
|http://www.wikidata.org/prop/direct/P10069|Tabakalera ID                                              |1   |
|http://www.wikidata.org/prop/direct/P10297|Google Arts & Culture entity ID                            |1   |
|http://www.wikidata.org/prop/direct/P10372|Offizielle Deutsche Charts person ID                       |1   |
|http://www.wikidata.org/prop/direct/P10227|National Library of Ireland ID                             |1   |
|http://www.wikidata.org/prop/direct/P10480|symogih.org ID                                             |1   |
|http://www.wikidata.org/prop/direct/P10780|Radio France person ID                                     |1   |
|http://www.wikidata.org/prop/direct/P10861|Springer Nature person ID                                  |1   |
|http://www.wikidata.org/prop/direct/P10902|FirstCycling rider ID                                      |1   |
|http://www.wikidata.org/prop/direct/P10925|Galleria Recta artist ID                                   |1   |
|http://www.wikidata.org/prop/direct/P11825|LiteraturPort autorenlexikon ID                            |1   |
|http://www.wikidata.org/prop/direct/P12385|Gran Enciclopèdia Catalana ID                              |1   |
|http://www.wikidata.org/prop/direct/P12141|Fondazione Fiera ID                                        |1   |
