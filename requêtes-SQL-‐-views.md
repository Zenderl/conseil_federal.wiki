# requêtes SQL - views
la présente page regroupe les requêtes SQL réalisées pour les views présentent sur mon fichier 

question 1 sur les régions linguistiques et les partis politiques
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

question 2 sur la nécessité de passer par un mandat executif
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

question 3 sur la nécessité d'être passé.e par un mandat législatif au niveau national 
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

question 4 sur les similitudes entre les partis politiques et les mandats dans des executifs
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

question 5 sur les similitudes entre les degrés de formation et les mandats fédéraux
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


exemple de la notio des requetes SQL pour le wiki
``` sql
select exemple
```