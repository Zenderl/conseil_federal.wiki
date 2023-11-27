# modele rationnel

Le modèle rationnel développé sur SQLite Studio a été fait en se basant sur les informations de [cette page](https://phn-wiki.ish-lyon.cnrs.fr/doku.php?id=intro_histoire_numerique:modele_logique)

* Personne (_pk_personne_, Pnom, Pprenom, Pcanton_d'origine, Psexe, Pdate_de_mort, _fk_naissance, fk_occupation_)
* Dicastere (_pk_dicastere_, Dnom)
* Exercice (_pk_exercice_, Edate_debut, Edate_fin, _fk_membre, fk_fonction_)
* Fonction (_pk_fonction_, Fnom, Fniveau)
* Lieu (_pk_lieu_, Lnom, Lcanton, Llangue)
* Membre (_pk_membre_, Mdate_debut, Mdate_fin, _fk_organisation, fk_dicastere, fk_personne_)
* Naissance (_pk_naissance_, Ndate_de_naissance, _fk_lieu_)
* Occupation professionnelle (__pk_occupation_professionnelle_, OCformation, OCoccupation, OCdiplome)
* Organisation (_pk_organisation_, ORnom, ORdefinition, ORniveau_politique, _fk_type, fk_lieu_)
* Type (_pk_type_, Tdefinition)