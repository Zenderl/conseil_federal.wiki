# requêtes récurrentes 
la présente page permet de collecter les requêtes récurrentes utilisées dans l'exercice ainsi que celle plus complexe (que ce soit dans la logique de codage ou dans les jointures et conditions nécessaire).

## requête sur une view existente
cette requête me permet de questionner une requête existente afin de proposer d'autres conditions et de ne pas surcharger mon codage. dans le cas ci-dessous je me base sur la question 1 des élu.e.s francophone et je regarde dans ces individus quelle est la part de femme et quels sont leur partis.
Pour ce faire, la requête n'est pas complexe et ne nécessite pas de jointure, l'intérêt étant dans l'interrogation d'une requête existante plutôt que dans la création de jointure.

``` sql
select elu, epoque, parti_politique
from v_Q1_parti_politique_et_region_linguistique vqpperl 
where genre  = 'F'
order by epoque desc ; 
```

## requête sur les dates de naissance
cette requête permet d'indiquer des résultats en lien avec la date de naissance des individus. bien que cette formuke ne soit pas utilisée dans les requêtes de ce wiki, elle me semble pertinente à ajouter car elle questionne la logique de la base de données. comme indiqué dans le modèle relationnel, les dates de naissance sont considérées comme du text par le logiciel, ce qui signifie que la condition ne doit pas demander l'équivalence ('=') mais une valeur qu'y s'en approche grâce à la fonction 'like'

``` sql
SELECT p.nom, n.date_de_naissance 
from personne p 
  join naissance n 
  on (p.pk_personne= n.fk_personne)
  where n.date_de_naissance LIKE '1936%'
```

## requête pour compter un résultat
la requête ci-dessous permet d'ajouter la fonction 'count' et donc de faciliter l'analyse des résultats. cela permet de dire combien est-ce qu'il y a de degré de formation selon les mandats cantonaux. il est important de tenir compte du fait que les nombres donnés pour chaque mandat peuvent correspondre à la même personne si nous changeons d'un mandat législatif à un mandat executif. cette fonction est réellement pertinente dans son utilisation quand elle permet de compter des données en cours d'analyse, mais elle ne doit pas se substituer à l'analyse des données brutes.

``` sql
select COUNT(*) AS nombre, f.degre, o.nom as organisation
from personne p 
	join membre m 
	on (p.pk_personne=m.fk_personne)
	join formation f 
	on (p.pk_personne=f.fk_personne)
	join domaine d 
	on (f.fk_domaine=d.pk_domaine)
	join organisation o 
	on (m.fk_organisation=o.pk_organisation)
where o.niveau_politique='cantonal'
GROUP BY f.degre, organisation ;
order by p.nom DESC ;
```

## requête avec un 'left join' et 'or'
cette requête permet de renseigner sur la fonction 'left join' et dans l'exemple présent concernant les fonctions spécifiques réalisées durant les mandats aux parlements. cette fonction permet de renseigner la case, même si l'individu n'a pas eu de fonction durant son mandat, alors d'un 'join' ne renseignera que les valeurs non-nulles.
un second élément est intéressant à prendre en compte, il s'agit de la fonction 'or' qui permet de noter différentes conditions non-excluantes, ce qui pourrait se translittérer par "donne moi les organisations qui ont pour nom conseil national ou conseil des états ou diète".

``` sql
SELECT o.nom as organisation, p.nom as nom_elu, p.prenom as prenom_elu, m.annee_debut as epoque, e.annee_debut, f2.nom  
from membre m 
	join organisation o 
	on (m.fk_organisation=o.pk_organisation)
	join personne p 
	on (m.fk_personne=p.pk_personne)
	left join exercice e 
	on (m.fk_exercice=e.pk_exercice)
	left join fonction f2  
	on (e.fk_fonction=f2.pk_fonction)
where o.nom ='conseil_national' or o.nom ='conseil_des_etats' or o.nom ='diete'
GROUP BY organisation, nom_elu, prenom_elu -- permet de pas mettre de doublon d'organisations, mais attention on a pas d'infos claires sur l'époque
order by p.nom ASC
```

## indexe des conditions utiles
cela permet de retrouver facilement les conditions et leur notations en fonction des requêtes à préparer.
* where ='xx' cela permet de dire que l'on veut les valeurs qui sont égales aux éléments renseignés. a noter que quand les valeurs sont des chaines de caractères, il faut noter l'information entre des guillements simple, alors que s'il s'agit de nombre (valeur INTEGER) les guillemets ne sont pas utile.
* where xx AND yy cela permet de recentrer la condition sur le fait que le résulter doit obligatoirement contenir les deux éléments notés.
* where xx IN ('zz', 'hh') cela permet de rassembler dans la conditions plusieurs éléments, une des équivalence serait le OR mais quand il y a un grand nombre d'éléments inclus cette notation est plus simple à traiter dans le codage.
* order by ASC/DESC cela permet d'ordonner les résultats selon un ordre ascendant ou descendant à choix, ce qui permet un tris alphabétique pour des données textuelles ou chronologique pour des dates.
* group by xx cela permet d'éviter les doublons dans les résultats de la requêtes, par exemple quand un individu à été responsable de plusieurs dicastères différents durant son mandat au Conseil féféral.