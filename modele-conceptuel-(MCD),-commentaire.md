# modele conceptuel MCD, commentaire
ce document regroupe le commentaire de mon modèle conceptuel en se basant sur le modèle MCD importer sur github ainsi que mon [catalogue d'information](https://github.com/Zenderl/conseil_federal/wiki/catalogue-d'information). le MCD se divise entre les classe d'objet qui sont des _persistent item_ (en rose dans le modèle conceptuel) et les classes temporelle qui sont des _temporal entity_ (en vert dans le modèle conceptuel). les différentes classes sont reliées entre elles par des relations basées sur le mode 0..n > 1. dans la plupart des cas, les relations partent d'une classe temporelle vers une classe d'objet, cela permet de mieux concevoir le rôle de pivot qu'occupe ces classes temporelles. il y a néanmoins une exception avec les classes _metier_ et _groupe_ qui font une relation entre deux classes d'objets.

![MCD](https://github.com/Zenderl/conseil_federal/assets/147406985/d36036bb-f12b-4c3e-8855-dc73e252e644)

***

## Personne
tout être humain. Dans l'exercice présent il s'agit des être humains composant la population d'étude. cela permet de notifier les informations de base sur les individus étudié.e.s afin de définir des critères de bases.

> ### Proprietes
nom, prénom, sexe, canton d'origine, pour certain.e.s la date de mort. Il s'agit d'une classe objet (persistent item)
par exemple "Elisabeth Baume-Schneider est une femme et vient du Jura"

## naissance
il s'agit d'indiquer la date de naissance d'un.e individu, cela permet de définir les époques étudiées. 
cette classe temporelle est en relation avec la classe _personne_ et la classe _lieu_ afin de pouvoir renseigner la date et le lieu de naissance

> ### proprietes
date de naissance, il sagit d'une classe temporelle (temporal entity). 
Par exemple "Jean-Daniel Druey est né le 12 avril 1799"

## lieu
cette classe permet de notifier les lieux auxquels sont lié.e.s les individus que ce soit par leur naissance ou leur engagement dans un mandat politique. cela permet egalement de renseigner sur les régions linguistiques représentées au Conseil fédéral.

> ### proprietes
nom, canton, langue,  il s'agit d'une classe objet (persistent item), 
par exemple " Eveline Widmer-Schlumpf est née à Felsberg dans le canton des Grison, région allémanique"

## Occupation
il s'agit de la durée durant laquelle une des personne aura exercée un metier. Cela permet de voir les progressions professionnels des individus suivant les époques.
cette classe temporelle est en relation avec les classes _personne_ et _metier_ afin de renseigner la durée d'occupation d'un certain métier. cette classe permet d'être le point de jonction entre deux classe d'objets.

> ### proprietes 
année de début et de fin dans cette profession, il sagit d'une classe temporelle (temporal entity). 
Par exemple "Numan Droz a ete graveur entre 1859 et 1862".

## metier
Un métier ou tout autre type d'occupation. cela permet de faire une ébauche de CV des individus et voir leur parcours professionnel. 
cette classe d'objets est en relation avec la classe _groupe_ qui permet de spécifier le métier en question et d'en permettre une meilleure classification.

> ### proprietes 
nom, définition. Il s'agit d'une classe objet (persistent item).
par exemple " Ruth Dreifuss a eu différents métiers, comme assistante universitaire à l'UNIGE ou secretaire centrale à l'USS".

## groupe
il s'agit de renseigner le type de métier que font les individus afin d'obtenir une valeur comparable. cela permet de définir les types de métiers représentés au Conseil fédéral.

> ### proprietes
définition, il s'agit d'une classe objet (persistent item). 
Par exemple " Herman Obrecht, greffier et Joseph Anton Schobinger, architecte, travaillent tous les deux dans une administration publique".

## formation 
il s'agit de la durée durant laquelle une des personne aura suivie une formation et quel degré de diplôme elle aura obtenue. cela permet d'établir une représentation des niveaux de formation obtenus par les membres du Conseil fédéral.
cette classe temporelle est en relation avec les classes _personne_ et _domaine_, elle permet d'être le point de jonction entre une formation et une personne en renseignant sur sa durée.

> ### proprietes
année de début, de fin et le degré du diplôme de cette formation, il sagit d'une classe temporelle (temporal entity). Par exemple "Henry Druey a fait entre 1818 et 1820 une formation en droit et a obtenu un master."

## domaine
il s'agit des domaines de formation, cela permet de noter le nom et d'ajouter des informations sur la formation. comme pour les groupes de métier, cela permet d'établir des comparaisons entre les différentes formation afin d'avoir des données comparables.

> ### proprietes
nom, définition, il s'agit d'une classe objet (persistent item). 
par exemple "Numa Droz s'est forme comme graveur dans l'horlogerie."

## membre
il s'agit d'une des deux classes les plus centrales dans le MCD, elle permet de renseigner sur les différents mandats et les fonctions propres à ces mandats. 
en tant que classe centrale de ce MCD, elle a plusieurs relations avec des classes d'objets afin de renseigner sur les différents mandats ou fonctions exercé.e.s par un individus. dans les relations on retrouve les classes _dicastere_, _organisation_ et _parti_politique_.

> ### proprietes
année début, année fin, il s'agit d'une classe temporelle (temporal entity). 
par exemple "Elisabeth Kopp a ete conseillere communale entre 1871 et 1876"

## organisation
cette classe d'objet permet de répertorier les différentes organisations politiques dont font partie les individus, ainsi que les lieux de ces différentes organisations.

> ### proprietes
nom, définition, niveau politique, il s'agit d'une classe objet (persistent item). 
par exemple " Jean-Marie Musy a été membre du Parlement cantonal du canton de Fribourg".

## dicastere
il s'agit d'une classe permettant de renseigner sur les dicastères et leur membres au Conseil fédéral. cela permet de voir les similarités des postes occupés suivant les partis représentés ou les époques.

> ### proprietes
nom,  il s'agit d'une classe objet (persistent item)
par exemple " Gustave Ador a occupé le dicastère politique fédéral lors de son mandat au Conseil fédéral"

## parti politique
il s'agit de renseigner sur le parti politique (ou les partis) auquel un individu a appartenu durant sa carrière. sans information sur l'année d'engagement ou de fin, nous avons noté généralement comme date de début la première mention politique (mandat ou jeunesse) et la date de fin avec la mort de la personne, sauf information contraire.

> ### proprietes
nom, définition, orientation politique,  il s'agit d'une classe objet (persistent item)
par exemple "Stefano Franscini a été membre du PRD, parti de centre-gauche a centre-droite"

## exercice
il s'agit d'indiquer la durée d'une fonction spécifique occupée par un.e individu lors d'un mandat politique. Cela permet de visualiser les différentes fonctions et leur niveau politique, voir évolution, occupées par une personne.
cette classe temporelle est en relation avec les classes _membre_ et _fonction_ permettant ainsi de complexifier le profil d'un individu en y rajoutant la durée des fonctions exercées selon les mandats.

> ### proprietes
années début et de fin, il s'agit d'une classe temporelle (temporal entity).
par exemple " Rudolf Gagni a été président de la Confédération entre 1976-77 et secrétaire nationale du PAI entre 1946-52".

## fonction
cette classe permet d'indiquer les différentes fonctions exercée par un.e individu lors d'un mandat politique. cela donne l'occasion de pouvoir renseigner sur les liens entre postes à responsabilité et mandats politiques.

> ### proprietes
nom, niveau, il s'agit d'une classe objet (persistent item).
par exemple " Pierre Graber a été président du Conseil national"

