# Correction_exercice5

## 1. Enoncer
<p> Exercice 5 - Créez en une seule commande l’arborescence : projet_scolaire/maths projet_scolaire/sciences - Dans maths, créez un fichier equations.txt avec : x^2 + y^2 = z^2 - Dans sciences, créez un fichier experiences.txt avec : eau + huile = séparation - Renommez equations.txt en geometrie.txt. - Déplacez experiences.txt dans maths. - Supprimez le dossier sciences (car il est vide). </p>

## 2. Reponses

- mkdir -p projet_scolaire/maths projet_scolaire/sciences : pour créer un arborescence en une seule commande<br>
- cd projet_scolaire/maths : pour entrer dans le dossier maths<br>
- touch equations.txt : pour créer un fichier text <br>
- echo "x^2 + y^2 = z^2" > equations.tx : pour mettre le contenu dans le fichier <br>
- cd .. pour revenir au dossier projet_scolaire <br> 
- cd sciences : pour entrer de dossier sciences <br>
- touch experience.txt : pour créer un fichier text dans le dossier sciences <br>
- echo "eau + huile = séparation" > experience.txt : pour ajouter le contenu "eau + huile = séparation" dans le fichier<br>
- cd .. : pour remonter de deux pas c'est a dire retourner dans le dossier parent qui est projet_scolaire <br>
- en suite j'ai fait cd maths pour entrer dans le dossier maths<br>
- mv equations.txt geometrie.txt. : pour renommer le fichien en geometrie.txt <br>
- cd .. : remonter en arriere <br>
- cd sciences : entrer dans le dossier <br>
- mv experiences.txt ../maths : pour déplacer le fichier experiences.txt dans le dossier maths<br>
- rmdir sciences pour supprimer le dossier sciences

## 3. En resumer voici la capture d'écran qui resume tout ce qu'on a fait dans le terminal

![ la capture d'ecrain de l'exercice 5](/Capture%20d’écran%20exercice5.png)
