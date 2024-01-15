# requêtes SQL - views
la présente page regroupe les requêtes SQL réalisées pour les views présentent sur mon fichier _base de données_. afin de compléter ce document, les requêtes sont documentées et commentées sur cette page. 

## question 1 sur les régions linguistiques et les partis politiques
cette requêtes permet d'interroger la base de données sur l'origine linguistique des élu.e.s et leur affiliation politique.
Pour ce faire, différentes _tables_ sont jointes, à savoir _membre_, _parti_politique_, _personne_, _naissance _et _lieu _. La table membre sert de pivot pour la requêtes car elle est, excepté pour la naissance, l'élément de ralliement dans le modèle conceptuel. ces jointures permettent ensuite de séléctionner uniquement les lieux dont la langue est le français et de grouper les individus selon leur nom, afin d'éviter des doublons. 
cela permet d'avoir facilement une vue d'ensemble sur les partis politiques dont font partient les élu.e.s francophones, pour aller plus loin dans le traitement des données et afin de faciliter l'analyse, nous pouvons appliquer la fonction _COUNT_ à cette requêtes. cette fonction, ainsi que d'autres assez récurrentes, sont regroupées dans une autre [page dédiées](https://github.com/Zenderl/conseil_federal/wiki/requ%C3%AAtes-SQL-%E2%80%90-requ%C3%AAtes-r%C3%A9currentes) sur ce wiki.

```sql
create view v_Q1_parti_politique_et_region_linguistique as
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

## question 2 sur la nécessité de passer par un mandat executif
cette requête permet de voir si tous les membres du Conseil fédéral ont nécessairement été membre d'un executif.
pour se faire, différentes _tables_ sont jointes, à savoir : _membre_ (qui sert à nouveau de point de pivot pour la requête), _organisation_, _personne_ et _parti_politique_. cela permet de renseigner sur les partis politiques, afin d'avoir un second élément de comparaison en plus du mandat executif, et sur les organisations politiques concernées. afin de traiter les données, on demande de présenter uniquement quand un individu a été membre d'un 'conseil_communal' ou 'conseil_etat'. il existe plusieurs manières de noter cette requêtes, dont la condition d'avoir un 'exeutif' tout en excluant le 'conseil fédéral', mais cette notation a été préféré car elle permet de ne pas faire d'exclusion, mais de noter plusieurs conditions avec la fonction _IN_. de nouveau, afin d'éviter les doublons, les résultats sont regroupés en fonction des organisations et des élu.e.s, il est toutefois important de mentionner que pour éviter les doublons nous avons perdu une partie de la précision, car nous ne renseignons plus les individus qui ont effectué plusieurs mandats non consecutifs.

``` sql
CREATE view v_Q2_presence_executif as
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

## question 3 sur la nécessité d'être passé.e par un mandat législatif au niveau national 
cette requêtes permet de renseigner si les individus ont nécessairement effectué un mandat dans un parlement national afin d'être au Conseil fédéral. cette information, avec la requête précédente, donnent davantage d'information sur le profil politique des élu.e.s, ces résultats peuvent également être interrogés selon d'autres conditions en se basant sur les _views_ présentes ici (cette fonctionnalité est également présente sur la seconde page du wiki dédiée aux requêtes SQL). 
Afin de réaliser cette requêtes, nous avons encore recours à des jointures entre différentes _tables_: _membre_, _organisation _et _personne_. les conditions exprimés ici se basent sur le niveau politique et la définition de l'organisation, cela permet de filtrer les données de la tables selon deux conditions ne se basant pas sur la même colonne de valeurs. comme pour les autres requêtes un groupement est fait entre organisations et élu.e.s afin d'éviter les doublons, il est à noter que la remarques sur le manque de précision renseignée pour la précédente requêtes est également valable ici.

``` sql
create view v_Q3_membres_parlements_nationaux as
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

## question 4 sur les similitudes entre les partis politiques et les mandats dans des executifs
cette requête permet de mettre en avant les liens entre les mandats dans des executifs et les partis politiques dont sont membres les individus afin de relever de potentielle similitudes selon les partis politiques. 
cela nécessite la présence de plusieurs jointures, à savoir: _membre_, _organisation_, _personne _et _parti_politique_. la fonction _left join_ notées avant la dernière table permet d'inclure des données mêmes quand leur valeurs sont nul, cela est particulièrement utile pour notre base de données si l'on souhaite inclure les fonctions spécifiques potentiellement exercées durant les mandats. Les conditions pour cette requêtes se basent sur la définition de l'organisation comme 'executif' tout en excluant les organisations 'conseil_fédéral'. un groupement, selon le parti politique, est également nécessaire afin d'éviter les doublons dans les résultats.

``` sql
CREATE view v_Q4_similitudes_entre_partis_politiques_et_carrière_politique_executif as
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

## question 5 sur les similitudes entre les degrés de formation et les mandats fédéraux
cette requêtes permet de renseigner sur le niveau et le domaine de formation des élu.e.s afin de voir s'il existe des similitudes tant au niveau des partis politique que des domaines de formation.
plusieurs jointures sont nécessaire pour cette requête: _personne _(qui sert de point de pivot entre les diffétentes _tables_ requises), _membre_, _formation_, _domaine_, _organisation _et _parti_politique_. les conditions ajoutées restent assez basiques et ne servent qu'à exclure des résultats les mandats au niveau national au 'conseil fédéral' afin de se concentrer uniquement sur les parlements. de nouveau plusieurs variantes pour noter ces conditions existent, mais afin d'améliorer mes compétences en SQL, j'ai fait le choix de varier les notations suivant les requêtes. un regroupement selon les élu.e.s est de nouveau nécessaire afin d'éviter les doublons, car plusieurs individus ont réalisé plusieurs mandats non-consecutifs ou ont siégé dans les deux parlements. ces informations sont toute à fait pertinente, mais au vu de la question posée ici, elles amèneraient des redondances ou alors une confusion dans l'analyse des résultats.

``` sql
CREATE view V_Q5_formation_mandats_federaux as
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


## exemple de la notation des requetes SQL pour le wiki
cet élément n'est pas une requête sur ma base de données, mais me sert d'aide mémoire pour la mise en forme des requêtes sur ce wiki. il faut mettre trois accents grave suivis de la mention 'sql' (cela permet de faire une mise en page couleur et semblable au logiciel de code), un retour à la ligne où est notée la requête, suivie d'un nouveau retour à la ligne où sont notés à nouveau tros accents graves

``` sql
select exemple
```