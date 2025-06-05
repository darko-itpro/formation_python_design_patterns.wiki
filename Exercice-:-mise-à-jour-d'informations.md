Nous allons reprendre [l'exercice sur le système de fichiers](https://github.com/darko-itpro/formation_python_design_patterns/wiki/Exercice-:-Syst%C3%A8me-de-gestion-de-fichiers).

Chaque `folder` possède une taille correspondante à la somme des tailles des éléments. Plutôt que de calculer cette taille à chaque fois, il faut _la mettre en cache_ dans l'objet. Mais un élément peut être rajouté à l'arborescence. Il faut alors mettre cette valeur à jour.

Modifiez le modèle pour que la taille du répertoire soit mise à jour ainsi que celle de tous les répertoires parent.