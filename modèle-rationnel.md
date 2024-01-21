# modèle rationnel

Le modèle rationnel developpé sur SQLite Studio a été fait en se basant sur les informations de [cette page](https://phn-wiki.ish-lyon.cnrs.fr/doku.php?id=intro_histoire_numerique:modele_logique). Le but étant de les appliquer sur le [catalogue d'information](https://github.com/Zenderl/conseil_federal/wiki/catalogue-d'information) défini pour ce wiki. cela est possible grâce au [modèle conceptuel](https://github.com/Zenderl/conseil_federal/wiki/modele-conceptuel-(MCD),-commentaire) qui nous a permis de mieux se représenter la base de données à mettre en place et exploiter.

* Personne (_pk_personne_, nom, prenom, canton_d'origine, sexe, date_de_mort [TEXT, format ISO])
* Dicastere (_pk_dicastere_, nom)
* Exercice (_pk_exercice_, annee_debut [INTEGER], annee_fin [INTEGER], _fk_fonction_)
* Fonction (_pk_fonction_, nom, niveau)
* Lieu (_pk_lieu_, nom, canton, langue)
* Membre (_pk_membre_, annee_debut [INTEGER], annee_fin [INTEGER], fk_organisation, _fk_dicastere_, _fk_personne_, _fk_lieu_, _fk_exercice_, _fk_parti_politique_)
* Naissance (_pk_naissance_, date_de_naissance [TEXT, format ISO], _fk_lieu_, _fk_personne_)
* Occupation (__pk_occupation_, annee_debut [INTEGER], annee_fin [INTEGER], _fk_metier_, _fk_personne_)
* Organisation (_pk_organisation_, nom, definition, niveau_politique, _fk_lieu_)
* formation (_pk_formation_, annee_debut [INTEGER], annee_fin [INTEGER]_, _fk_personne_, _fk_domaine_)
* domaine (_pk_domaine_, nom, definition)
* metier (_pk_metier_, nom, definition, _fk_groupe_)
* groupe (_pk_groupe_, definition)
* parti_politique (_pk_parti_politique_, nom. definition, orientation_politique)
