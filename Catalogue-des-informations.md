
Ce catalogue est composé d'une liste d'objets avec leurs propriétés et leurs relations. 

Dans ce fichier:

# Objets (avec propriétés) 

Le concept d'une "classe" signifie une classification d'individus partageant les mêmes propriétés. 


Questions:

* Peut-on observer des propriétés significatives au sein d'une classe témoignant d'un penchant pour le militantisme féministe ? 
* Quels types de formations ont été suivis par les signataires ? 
* Est-ce qu'il est possible d'extraire des zones géographiques précises qui seraient des pôles pour certaines manières de penser ? 

# Personne 
Cette clase comprend les signataires du manifeste de 1971. 

* nom
* date de naissance

# Institution 

* Nom / type
* année de début
* année de fin
* Discipline 

# Organisation
Cette classe correspond aux activités extracurriculaires exercées par les signataires. 

* Type (membre de..., magazine, etc...) 
* Cercles sociaux

# Lieu
Cette classe se réfère aux villes dans lesquelles les signataires ont vécu et la région dans laquelle elles se trouvent. L'objectif est de voir s'il existe des pôles de pensées "avant-gardistes". 

* villes
* pays

# Métier 

* Type 

## Relations entre objets 

* Relation entre personne et membre de sa famille : personne est parent de personne 
* Relation entre personne et organisation : personne est membre de organisation
* Relation entre personne et formation : personne a étudié telle discipline  
* Relation entre personne et métier : personne a pour métier 

### Conceptualisation des relations selon le modèle conceptuel 

* personne (pk_personne, nom, prenom, fk_date de naissance, notes)

* appellation (pk_appellation, pk_person, name, sources, notes)

* organisation (pk_organisation, nom, fk_lieu géographique, définition, notes)

* métier (pk_metier, nom, définition, notes)

* poursuite (pk_poursuite, fk_personne, fk_metier, fk_organisation,annee_de_debut, annee_de_fin)

* date de naissance (pk_date de naissance, date, fk_lieu géographique, notes)

* géographie (pk_géographie, nom, région, longitude, latitude, notes)

* relation_lieu_personne (pk_relation lp, fk_lieu, fk_personne)

* relation_personne_personne (pk_relation mp, fk_personne)

