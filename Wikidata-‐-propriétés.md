# wikidata - propriétés
cette page permet de lister les propriétés de ma population, la [liste complète sous forme CSV](https://github.com/Zenderl/conseil_federal/blob/main/propri%C3%A9t%C3%A9s_CN.csv) est disponible sur l'onglet code. les propriétés sont répertoriées entre 1848 et 2019, pour la suite des analyses la période va peut-être changer, mais il me semblait important de lister l'ensemble de la période d'existence du Conseil national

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
compris comment réaliser un tableau, mais pas pour le remplir de manioère automatique

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/LZender/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/LZender/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator: ;}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


http://www.wikidata.org/prop/direct/P39,position   held,3098
--




</body>

</html>

