Cette page a pour objectif d'expliciter le fonctionnement des URI au sein de la seconde version de TraduXio.


### /
La racine (/) pointe directement sur la page d'accueil [Maquette](https://utt.mybalsamiq.com/projects/traduxio/Accueil)


### /tour
Pointe sur le guide [Maquette](https://utt.mybalsamiq.com/projects/traduxio/Guide - 1)
Si besoin, un niveau inférieur donnera l'étape dans le guide : **/tour/1** **/tour/2** etc.


### /works
Pointe sur la liste des oeuvres [Maquette](https://utt.mybalsamiq.com/projects/traduxio/Oeuvres%20-%201)


### /concordance?q=Lune&l=french
Pointe sur la concordance du mot "Lune" dans la langue française [Maquette](https://utt.mybalsamiq.com/projects/traduxio/Concordance)

### /work/3dadz42
Pointe sur l'oeuvre définie par l'UUID 3dadz42 [Maquette](https://utt.mybalsamiq.com/projects/traduxio/Voir%20les%20traductions%20-%201)
#### /work/3dadz42#FrançoisJ
Pointe sur l'oeuvre avec la traduction de FrançoisJ ouverte.
#### /work/3dadz42#FrançoisJ&JoséR
Pointe sur l'oeuvre avec la traduction de FrançoisJ ouverte mais aussi celle de JoséR.

#### Cas particuliers
* Concernant la création d'une nouvelle traduction, le système générera un UUID et pointera directement sur **/work/azeaze221** en mode édition/nouvelle traduction.
* Concernant l'édition d'une traduction existante, ce sera un mode qui ne changera pas l'URI.
* Concernant le choix de licence, ce sera un mode qui ne changera pas l'URI.

### /abuse
Pointe sur la page pour signaler un abus [Maquette](https://utt.mybalsamiq.com/projects/traduxio/Signaler%20un%20abus)

#### /mytranslations 
Pointe sur la page contenant la liste des textes sur lesquels l'utilisateur a travaillé ou travaille actuellement. 