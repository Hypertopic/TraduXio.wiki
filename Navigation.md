Lors de la navigation au sein des œuvres et des traductions, différents cas peuvent apparaître. Les œuvres affichées dépendent de plusieurs critères :

- Cas 1 - Licence de l’œuvre originale.
- Cas 2 - Licence de la traduction.
- Cas 3 - L’œuvre possède-t-elle une traduction ou non ? (et l'utilisateur est-il authentifié?).

_**Cas 1 & 2 :**_
Si la licence est public, afficher l'oeuvre (ou la traduction) lors de la navigation.
Sinon non.

_**Cas 3 :**_
- Si l'utilisateur est authentifié, afficher toutes les œuvres, y compris celle n'ayant pas encore de traduction.
- Si l'utilisateur n'est pas authentifié, afficher uniquement les œuvres ayant déjà une traduction en cours.

**Exemple de scénario d'utilisation :**

Ajout d'une œuvre :
- 1 L'utilisateur enregistré ajoute une œuvre (texte, auteur, titre...).
- 2 Il précise alors la licence
- 3 Si la licence est publique et que l'utilisateur enregistré a commencé la traduction, alors l'oeuvre apparaît dans la navigation.

Cas alternatif au #3 : 
- Si la licence est privé, alors l’œuvre n'est visible que pour l'utilisateur enregistré.
- Si l'utilisateur enregistré n'a pas commencé la traduction, l’œuvre n’apparaît pas dans la navigation.


