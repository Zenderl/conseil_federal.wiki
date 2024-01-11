exemple de requetes SQL sur ma base de donnees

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