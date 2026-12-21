*Regarde les fonctions 2 et 3.*

*Quand rien ne correspond, l'une renvoie un tableau vide et l'autre renvoie null. Ce n'est pas une incohérence : c'est une distinction que tu retrouveras mardi prochain, quand il faudra choisir entre répondre 200 avec une liste vide, ou répondre 404.*

*Tu l'expliqueras dans ton rendu.*

La fonction 2 utilise la fonction native JavaScript **filter()** qui renvoie un tableau vide si la propriété recherchée n'existe pas, alors que la fonction 3 utilise la fonction native JavaScript **find()** qui, elle,  retourne un type *undefined* en cas de résultat inconnu. Type que l'on modifie en *null* en utilisant l'opérateur `??` afin de satisfaire au test qui exige `toBeNull` en cas d'absence de correspondance de résultat.

La fonction 2 recherche une donnée dans un tableau et retourne un tableau de résultat, même si celui-ci est vide.
La fonction 3 recherche un type de donnée défini, si aucun élément ne correspond elle ne retourne pas de résultat mais *undefind* ; devenu *null*.

**Notes d'analyse :**
```
Ce qui m'a demandé le plus de réflexion a été de me remémorer la syntaxe JavaScript correcte en plus des actions des différentes fonctions natives. Puis, de décomposer la fonction à créer, d'envisager les différentes hypothèses et cas limites selon les contraintes de l'exercice pour répondre aux tests correspondants.
J'ai laissé le bonus A, je n'ai pas trouvé d'explications dans la documentation MDN concernant l'utilisation de reduce() comme accumulateur d'occurrences dans un tableau d'objets. 
```