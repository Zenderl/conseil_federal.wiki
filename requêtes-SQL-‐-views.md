# requêtes SQL - views
la présente page regroupe les requêtes SQL réalisées pour les views présentent sur mon fichier _base de données_. afin de compléter ce document, les requêtes sont documentées et commentées sur cette page. 

## question 1 sur les régions linguistiques et les partis politiques
cette requêtes permet d'interroger la base de données sur l'origine linguistique des élu.e.s et leur affiliation politique.
Pour ce faire, différentes _tables_ sont jointes, à savoir _membre_, _parti_politique_, _personne_, _naissance _et _lieu _. La table membre sert de pivot pour la requêtes car elle est, excepté pour la naissance, l'élément de ralliement dans le modèle conceptuel. ces jointures permettent ensuite de séléctionner uniquement les lieux dont la langue est le français et de grouper les individus selon leur nom, afin d'éviter des doublons. 
cela permet d'avoir facilement une vue d'ensemble sur les partis politiques dont font partient les élu.e.s francophones, pour aller plus loin dans le traitement des données et afin de faciliter l'analyse, nous pouvons appliquer la fonction _COUNT_ à cette requêtes. cette fonction, ainsi que d'autres assez récurrentes, sont regroupées dans une autre [page dédiées](https://github.com/Zenderl/conseil_federal/wiki/requ%C3%AAtes-SQL-%E2%80%90-requ%C3%AAtes-r%C3%A9currentes) sur ce wiki.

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


```sql
select p.nom as elu, l.langue, p2.nom as parti_politique, m.annee_debut as epoque, p.sexe as genre
from membre m 
	join parti_politique p2
	on (m.fk_parti_politique=p2.pk_parti_politique)
	join personne p 
	on (m.fk_personne=p.pk_personne)
	join naissance n 
	on (n.fk_personne=p.pk_personne)
	join lieu l 
	on (n.fk_lieu =l.pk_lieu)
where l.langue ='FR'
group by elu
order by parti_politique DESC ;
```
|parti_politique|organisation    |nom_elu        |prenom_elu       |canton_d'origine|
|---------------|----------------|---------------|-----------------|----------------|
|PAI            |conseil_etat    |gnagi          |rudolf           |bern            |
|PDC            |conseil_communal|merz           |hans-rudolf      |argovie         |
|PDC            |conseil_communal|bonvin         |roger            |valais          |
|PDC            |conseil_communal|egli           |alphons          |lucerne         |
|PDC            |conseil_etat    |musy           |jean-marie       |fribourg        |
|PDC            |conseil_etat    |schobinger     |joseph_anton     |bern            |
|PLS            |conseil_communal|ador           |gustave          |geneve          |
|PLS            |conseil_etat    |ador           |gustave          |geneve          |
|PLS            |conseil_etat    |ador           |gustave          |geneve          |
|PRD            |conseil_communal|kopp           |elisabeth        |zurich          |
|PRD            |conseil_etat    |droz           |numa             |neuchatel       |
|PRD            |conseil_etat    |druey          |daniel_henri     |vaud            |
|PRD            |conseil_communal|couchepin      |pascal           |valais          |
|PRD            |conseil_communal|chevallaz      |georges-andre    |vaud            |
|PRD            |syndic          |chevallaz      |georges-andre    |vaud            |
|PRD            |conseil_etat    |obrecht        |hermann          |soleure         |
|PRD            |conseil_communal|obrecht        |hermann          |soleure         |
|PRD            |conseil_etat    |pioda          |giovanni_battista|tessin          |
|PRD            |conseil_etat    |pioda          |giovanni_battista|tessin          |
|PRD            |conseil_etat    |challet-venel  |jean-jacques     |geneve          |
|PRD            |conseil_etat    |franscini      |stefano          |tessin          |
|PRD            |conseil_etat    |franscini      |stefano          |tessin          |
|PS             |conseil_etat    |baume_schneider|elisabeth        |jura            |
|PS             |conseil_communal|spuhler        |willy            |zurich          |
|PS             |conseil_communal|graber         |pierre           |neuchatel       |
|PS             |syndic          |graber         |pierre           |neuchatel       |
|PS             |conseil_communal|graber         |pierre           |neuchatel       |
|PS             |conseil_etat    |graber         |pierre           |neuchatel       |
|UDC            |conseil_etat    |widmer-schlumpf|eveline          |zurich          |
|UDC            |conseil_communal|blocher        |christophe       |schaffouse      |


## question 2 sur la nécessité de passer par un mandat executif
cette requête permet de voir si tous les membres du Conseil fédéral ont nécessairement été membre d'un executif.
pour se faire, différentes _tables_ sont jointes, à savoir : _membre_ (qui sert à nouveau de point de pivot pour la requête), _organisation_, _personne_ et _parti_politique_. cela permet de renseigner sur les partis politiques, afin d'avoir un second élément de comparaison en plus du mandat executif, et sur les organisations politiques concernées. afin de traiter les données, on demande de présenter uniquement quand un individu a été membre d'un 'conseil_communal' ou 'conseil_etat'. il existe plusieurs manières de noter cette requêtes, dont la condition d'avoir un 'executif' tout en excluant le 'conseil fédéral', mais cette notation a été préféré car elle permet de ne pas faire d'exclusion, mais de noter plusieurs conditions avec la fonction _IN_. de nouveau, afin d'éviter les doublons, les résultats sont regroupés en fonction des organisations et des élu.e.s, il est toutefois important de mentionner que pour éviter les doublons nous avons perdu une partie de la précision, car nous ne renseignons plus les individus qui ont effectué plusieurs mandats non consecutifs.

``` sql
select  p.nom as nom_elu, p.prenom as prenom_elu, p2.nom as parti_politique, o.nom as organisation, m.annee_debut as debut_mandat, m.annee_fin as fin_mandat
from membre m 
	join organisation o 
	on (m.fk_organisation=o.pk_organisation)
	join personne p 
	on (m.fk_personne=p.pk_personne)
	join parti_politique p2
	on (m.fk_parti_politique=p2.pk_parti_politique)
where o.nom IN ('conseil_communal', 'conseil_etat')
group by nom_elu, organisation
order by nom_elu;
```
|nom_elu|prenom_elu      |parti_politique|organisation     |debut_mandat|fin_mandat|
|-------|----------------|---------------|-----------------|------------|----------|
|ador   |gustave         |PLS            |conseil_communal |1870        |1878      |
|ador   |gustave         |PLS            |conseil_etat     |1879        |1880      |
|baume_schneider|elisabeth       |PS             |conseil_etat     |2003        |2015      |
|blocher|christophe      |UDC            |conseil_communal |1974        |1978      |
|bonvin |roger           |PDC            |conseil_communal |1948        |1962      |
|challet-venel|jean-jacques    |PRD            |conseil_etat     |1858        |1864      |
|chevallaz|georges-andre   |PRD            |conseil_communal |1949        |1957      |
|couchepin|pascal          |PRD            |conseil_communal |1968        |1998      |
|droz   |numa            |PRD            |conseil_etat     |1871        |1876      |
|druey  |daniel_henri    |PRD            |conseil_etat     |1831        |1848      |
|egli   |alphons         |PDC            |conseil_communal |1963        |1967      |
|franscini|stefano         |PRD            |conseil_etat     |1837        |1845      |
|gnagi  |rudolf          |PAI            |conseil_etat     |1952        |1965      |
|graber |pierre          |PS             |conseil_communal |1934        |1945      |
|graber |pierre          |PS             |conseil_etat     |1962        |1970      |
|kopp   |elisabeth       |PRD            |conseil_communal |1970        |1979      |
|merz   |hans-rudolf     |PDC            |conseil_communal |            |1967      |
|musy   |jean-marie      |PDC            |conseil_etat     |1912        |1920      |
|obrecht|hermann         |PRD            |conseil_communal |1917        |1935      |
|obrecht|hermann         |PRD            |conseil_etat     |1909        |1917      |
|pioda  |giovanni_battista|PRD            |conseil_etat     |1842        |1849      |
|schobinger|joseph_anton    |PDC            |conseil_etat     |1874        |1908      |
|spuhler|willy           |PS             |conseil_communal |1942        |1959      |
|widmer-schlumpf|eveline         |UDC            |conseil_etat     |1998        |2004      |


## question 3 sur la nécessité d'être passé.e par un mandat législatif au niveau national 
cette requêtes permet de renseigner si les individus ont nécessairement effectué un mandat dans un parlement national afin d'être au Conseil fédéral. cette information, avec la requête précédente, donnent davantage d'information sur le profil politique des élu.e.s, ces résultats peuvent également être interrogés selon d'autres conditions en se basant sur les _views_ présentes ici (cette fonctionnalité est également présente sur la seconde page du wiki dédiée aux requêtes SQL). 
Afin de réaliser cette requêtes, nous avons encore recours à des jointures entre différentes _tables_: _membre_, _organisation _et _personne_. les conditions exprimés ici se basent sur le niveau politique et la définition de l'organisation, cela permet de filtrer les données de la tables selon deux conditions ne se basant pas sur la même colonne de valeurs. comme pour les autres requêtes un groupement est fait entre organisations et élu.e.s afin d'éviter les doublons, il est à noter que la remarques sur le manque de précision renseignée pour la précédente requêtes est également valable ici.

``` sql
SELECT  p.nom as nom_elu, p.prenom as prenom_elu, o.nom as organisation, m.annee_debut as epoque
from membre m 
	join organisation o 
	on (m.fk_organisation=o.pk_organisation)
	join personne p 
	on (m.fk_personne=p.pk_personne)
where o.niveau_politique ='national' AND  o.definition ='legislatif'
GROUP BY organisation, nom_elu, prenom_elu 
order by p.nom ASC  ;
```
|nom_elu|prenom_elu      |organisation   |epoque           |
|-------|----------------|---------------|-----------------|
|ador   |gustave         |conseil_des_etats|1878             |
|ador   |gustave         |conseil_national|1889             |
|baume_schneider|elisabeth       |conseil_des_etats|2019             |
|blocher|christophe      |conseil_national|1979             |
|bonvin |roger           |conseil_national|1955             |
|calonder|felix           |conseil_des_etats|1899             |
|challet-venel|jean-jacques    |conseil_national|1857             |
|chevallaz|georges-andre   |conseil_national|1959             |
|couchepin|pascal          |conseil_national|1979             |
|droz   |numa            |conseil_des_etats|1872             |
|druey  |daniel_henri    |diete          |1832             |
|egli   |alphons         |conseil_des_etats|1975             |
|franscini|stefano         |conseil_national|1848             |
|franscini|stefano         |diete          |1841             |
|gnagi  |rudolf          |conseil_national|1953             |
|graber |pierre          |conseil_national|1963             |
|kopp   |elisabeth       |conseil_national|1979             |
|leuthard|doris           |conseil_national|1999             |
|merz   |hans-rudolf     |conseil_des_etats|1997             |
|minger |rudolf          |conseil_national|1919             |
|musy   |jean-marie      |conseil_national|1914             |
|obrecht|hermann         |conseil_national|1917             |
|ogi    |adolf           |conseil_national|1979             |
|pioda  |giovanni_battista|conseil_des_etats|1854             |
|pioda  |giovanni_battista|conseil_national|1848             |
|pioda  |giovanni_battista|diete          |1844             |
|schobinger|joseph_anton    |conseil_national|1888             |
|spuhler|willy           |conseil_des_etats|1955             |
|spuhler|willy           |conseil_national|1938             |
|traugott_wahlen|friedrich       |conseil_des_etats|1942             |
|villiger|kaspar          |conseil_des_etats|1987             |
|villiger|kaspar          |conseil_national|1982             |
|weber  |max             |conseil_national|1939             |
|zemp   |joseph          |conseil_des_etats|1871             |
|zemp   |joseph          |conseil_national|1872             |


## question 4 sur les similitudes entre les partis politiques et les mandats dans des executifs
cette requête permet de mettre en avant les liens entre les mandats dans des executifs et les partis politiques dont sont membres les individus afin de relever de potentielle similitudes selon les partis politiques. 
cela nécessite la présence de plusieurs jointures, à savoir: _membre_, _organisation_, _personne _et _parti_politique_. la fonction _left join_ notées avant la dernière table permet d'inclure des données mêmes quand leur valeurs sont nul, cela est particulièrement utile pour notre base de données si l'on souhaite inclure les fonctions spécifiques potentiellement exercées durant les mandats. Les conditions pour cette requêtes se basent sur la définition de l'organisation comme 'executif' tout en excluant les organisations 'conseil_fédéral'. un groupement, selon le parti politique, est également nécessaire afin d'éviter les doublons dans les résultats.

``` sql
select p2.nom as parti_politique, o.nom as organisation, p.nom as nom_elu, p.prenom as prenom_elu, p."canton_d'origine" as "canton_d'origine"
from membre m 
	join organisation o 
	on (m.fk_organisation=o.pk_organisation)
	join personne p 
	on (m.fk_personne=p.pk_personne)
	left join parti_politique p2
	on (m.fk_parti_politique=p2.pk_parti_politique)
where o.definition = 'executif'
AND o.nom != 'conseil_federal'
order by parti_politique;
```
|parti_politique|organisation    |nom_elu        |prenom_elu       |canton_d'origine|
|---------------|----------------|---------------|-----------------|----------------|
|PAI            |conseil_etat    |gnagi          |rudolf           |bern            |
|PDC            |conseil_communal|merz           |hans-rudolf      |argovie         |
|PDC            |conseil_communal|bonvin         |roger            |valais          |
|PDC            |conseil_communal|egli           |alphons          |lucerne         |
|PDC            |conseil_etat    |musy           |jean-marie       |fribourg        |
|PDC            |conseil_etat    |schobinger     |joseph_anton     |bern            |
|PLS            |conseil_communal|ador           |gustave          |geneve          |
|PLS            |conseil_etat    |ador           |gustave          |geneve          |
|PLS            |conseil_etat    |ador           |gustave          |geneve          |
|PRD            |conseil_communal|kopp           |elisabeth        |zurich          |
|PRD            |conseil_etat    |droz           |numa             |neuchatel       |
|PRD            |conseil_etat    |druey          |daniel_henri     |vaud            |
|PRD            |conseil_communal|couchepin      |pascal           |valais          |
|PRD            |conseil_communal|chevallaz      |georges-andre    |vaud            |
|PRD            |syndic          |chevallaz      |georges-andre    |vaud            |
|PRD            |conseil_etat    |obrecht        |hermann          |soleure         |
|PRD            |conseil_communal|obrecht        |hermann          |soleure         |
|PRD            |conseil_etat    |pioda          |giovanni_battista|tessin          |
|PRD            |conseil_etat    |pioda          |giovanni_battista|tessin          |
|PRD            |conseil_etat    |challet-venel  |jean-jacques     |geneve          |
|PRD            |conseil_etat    |franscini      |stefano          |tessin          |
|PRD            |conseil_etat    |franscini      |stefano          |tessin          |
|PS             |conseil_etat    |baume_schneider|elisabeth        |jura            |
|PS             |conseil_communal|spuhler        |willy            |zurich          |
|PS             |conseil_communal|graber         |pierre           |neuchatel       |
|PS             |syndic          |graber         |pierre           |neuchatel       |
|PS             |conseil_communal|graber         |pierre           |neuchatel       |
|PS             |conseil_etat    |graber         |pierre           |neuchatel       |
|UDC            |conseil_etat    |widmer-schlumpf|eveline          |zurich          |
|UDC            |conseil_communal|blocher        |christophe       |schaffouse      |


## question 5 sur les similitudes entre les degrés de formation et les mandats fédéraux
cette requêtes permet de renseigner sur le niveau et le domaine de formation des élu.e.s afin de voir s'il existe des similitudes tant au niveau des partis politique que des domaines de formation.
plusieurs jointures sont nécessaire pour cette requête: _personne _(qui sert de point de pivot entre les diffétentes _tables_ requises), _membre_, _formation_, _domaine_, _organisation _et _parti_politique_. les conditions ajoutées restent assez basiques et ne servent qu'à exclure des résultats les mandats au niveau national au 'conseil fédéral' afin de se concentrer uniquement sur les parlements. de nouveau plusieurs variantes pour noter ces conditions existent, mais afin d'améliorer mes compétences en SQL, j'ai fait le choix de varier les notations suivant les requêtes. un regroupement selon les élu.e.s est de nouveau nécessaire afin d'éviter les doublons, car plusieurs individus ont réalisé plusieurs mandats non-consecutifs ou ont siégé dans les deux parlements. ces informations sont toute à fait pertinente, mais au vu de la question posée ici, elles amèneraient des redondances ou alors une confusion dans l'analyse des résultats.

``` sql
select p.nom as elu, pp.nom as parti_politique, f.degre, d.nom as domaine, o.nom as organisation
from personne p 
	join membre m 
	on (p.pk_personne=m.fk_personne)
	join formation f 
	on (p.pk_personne=f.fk_personne)
	join domaine d 
	on (f.fk_domaine=d.pk_domaine)
	join organisation o 
	on (m.fk_organisation=o.pk_organisation)
	join parti_politique pp 
	on (m.fk_parti_politique =pp.pk_parti_politique) 
where o.niveau_politique='national' AND  o.nom !='conseil_federal' 
group by elu 
order by degre DESC ;
```
|elu|parti_politique |degre          |domaine          |organisation|
|---|----------------|---------------|-----------------|------------|
|villiger|PRD             |master         |ingenieur        |conseil_national|
|schobinger|PDC             |master         |architecture     |conseil_national|
|pioda|PRD             |master         |droit            |diete       |
|leuthard|PDC             |master         |droit            |conseil_national|
|kopp|PRD             |master         |droit            |conseil_national|
|graber|PS              |master         |droit            |conseil_national|
|gnagi|PAI             |master         |droit            |conseil_national|
|druey|PRD             |master         |droit            |diete       |
|couchepin|PRD             |master         |droit            |conseil_national|
|challet-venel|PRD             |master         |enseignement     |conseil_national|
|bonvin|PDC             |master         |ingenieur        |conseil_national|
|baume_schneider|PS              |master         |sciences_economique_sociale|conseil_des_etats|
|ador|PLS             |master         |droit            |conseil_des_etats|
|calonder|PRD             |dotorat        |droit            |conseil_des_etats|
|zemp|PDC             |doctorat       |droit            |conseil_national|
|weber|PS              |doctorat       |economie         |conseil_national|
|traugott_wahlen|PAI             |doctorat       |agriculture      |conseil_des_etats|
|spuhler|PS              |doctorat       |economie         |conseil_national|
|musy|PDC             |doctorat       |droit            |conseil_national|
|merz|PRD             |doctorat       |politique        |conseil_des_etats|
|egli|PDC             |doctorat       |droit            |conseil_des_etats|
|chevallaz|PRD             |doctorat       |lettres          |conseil_national|
|ogi|UDC             |diplome_professionnel|commerce         |conseil_national|
|obrecht|PRD             |diplome_professionnel|enseignement     |conseil_national|
|blocher|UDC             |diplome_professionnel|agriculture      |conseil_national|
|droz|PRD             |apprentissage  |graveur          |conseil_des_etats|


## exemple de la notation des requetes SQL pour le wiki
cet élément n'est pas une requête sur ma base de données, mais me sert d'aide mémoire pour la mise en forme des requêtes sur ce wiki. il faut mettre trois accents grave suivis de la mention 'sql' (cela permet de faire une mise en page couleur et semblable au logiciel de code), un retour à la ligne où est notée la requête, suivie d'un nouveau retour à la ligne où sont notés à nouveau tros accents graves

``` sql
select exemple
```