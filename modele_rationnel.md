# modele rationnel

Le modele rationnel developpe sur SQLite Studio a ete fait en se basant sur les informations de [cette page](https://phn-wiki.ish-lyon.cnrs.fr/doku.php?id=intro_histoire_numerique:modele_logique)

* Personne (_pk_personne_, nom, prenom, canton_d'origine, sexe, date_de_mort)
* Dicastere (_pk_dicastere_, nom)
* Exercice (_pk_exercice_, date_debut, date_fin, fk_fonction_)
* Fonction (_pk_fonction_, nom, niveau)
* Lieu (_pk_lieu_, nom, canton, langue)
* Membre (_pk_membre_, date_debut, date_fin, fk_organisation, fk_dicastere, fk_personne_, fk_lieu, fk_exercice)
* Naissance (_pk_naissance_, date_de_naissance, fk_lieu_, fk_personne)
* Occupation (__pk_occupation, date_debut, date_fin, fk_metier, fk_personne)
* Organisation (_pk_organisation_, nom, definition, niveau_politique, fk_lieu_)
* formation (pk_formation, date_debut, date_fin_ fk_personne, fk_domaine)
* domaine (pk_domaine, nom, definition)
* metier (pk_metier, nom, definition, fk_groupe)
* groupe (pk_groupe, definition)
