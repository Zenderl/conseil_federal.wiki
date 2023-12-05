# modele conceptuel MCD, commentaire
ce document regroupe le commentaire de mon modele conceptuel en se basant sur le modele MCD importer sur github ainsi que mon [catalogue d'information](https://github.com/Zenderl/conseil_federal/wiki/catalogue-d'information). le MCD se divise entre les classe d'objet qui sont des persistent item (en rose dans le nodele conceptuel) et les classes temporalite qui sont des temporal entity (en vert dans le modele conceptuel). 

## Personne
tout être humain. Dans l'exercice present il s'agit des être humains composant ma population d'etude.

### Proprietes
nom, prenom le sexe, canton d'origine, pour certain.e.s la date de mort. Il s'agit d'une classe objet (persistent item)
par exemple : Baume-Schneider, Elisabeth, Jura

## Occupation
il s'agit de la durée durant laquelle une des personne aura exercée un metier

### proprietes 
date de debut et de fin dans cette profession, il sagit d'une classe temporelle (temporal entity). 
Par exemple: "Numan Droz a ete graveur entre 1859 et 1862"

## metier
Un métier ou tout autre type d'occupation.

### proprietes 
nom, definition. Il s'agit d'une classe objet (persistent item). Le metier est specifie dans une autre classe nommee groupe qui permet de regrouper les differentes professions, par exemple " Elisabeth Kopp et Ernest Zemp ont tous les deux eu un travail dans le groupe du droit".

## formation 
il s'agit de la durée durant laquelle une des personne aura suivie une formation et quel degre de diplome elle aura obtenue

### proprietes
date de debut, de fin et le degre du dipolme de cette formation, il sagit d'une classe temporelle (temporal entity). Par exemple: "Henry Druey a fait entre 1818 et 1820 une formation en droit et a obtenu un master."