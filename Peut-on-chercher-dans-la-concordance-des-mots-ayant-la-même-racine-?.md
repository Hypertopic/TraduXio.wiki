## État actuel 

Pour certaines langues, le système recherche tous les mots ayant la même racine que le mot recherché. 
Cela n'est pas forcément l'effet souhaité, de plus la recherche est fortement ralentit.

_Exemple en français :_
![organis](http://i.imgur.com/sn8yGer.png)

Dans ce premier exemple, le mot recherché ("organis") n'existe pas mais possède une racine. La recherche devrait donc renvoyé tous contenant "organis".

![organisation](http://i.imgur.com/DRuXL1u.png)
Dans ce second exemple, la concordance des mots ayant la même racine fonctionne lorsque le mot est complet.

_Exemple en grec ancien :_

On remarque le même problème pour une autre langue que le français comme ci-dessous pour le grec ancien. 

![ca](http://i.imgur.com/SQxkZkl.png)

![ca2](http://i.imgur.com/gRqqtTV.png)

## État souhaité
On souhaite que le système recherche le mot exact et/ou les déclinaisons de ce mot. 

Par exemple pour le mot "organisation" : 
* Le système recherche aussi le mot "organisant"

Pour la racine "organis" :
* Le système recherche toutes les déclinaisons, comme "organiser", "organisation", "organisant"...

![organis_2](http://i.imgur.com/NcS3sN4.png)

L'exemple montre ce que devrait renvoyer la recherche de concordance pour la racine "organis"
