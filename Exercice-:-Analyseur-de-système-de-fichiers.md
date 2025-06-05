## Contexte
Vous devez développer un système d'analyse d'arborescence de fichiers qui permet d'appliquer différentes opérations sur une structure de répertoires et fichiers en utilisant le pattern Visiteur.
Nous allons reprendre [l'exercice sur la gestion de fichiers](https://github.com/darko-itpro/formation_python_design_patterns/wiki/Exercice-:-Syst%C3%A8me-de-gestion-de-fichiers).

## Structure de base
Créez une classe abstraite `FileSystemVisitor` qui possède deux méthodes : `visit_file(self, file: File) -> None` et `visit_directory(self, directory: Directory)`.

Ajoutez une méthode `accept(self, visitor: FileSystemVisitor)` aux classes représentant les éléments du système de fichiers. Cette méthode déclenche la méthode correspondante du `FileSystemVisitor` (`visit_file` ou `visit_directory`).

## Implémentations
Créez une classe `SizeCalculatorVisitor` qui calcul la taille de l'arborescence à partir d'un nœud. Cette classe possède une méthode `get_total_size(self) -> int` pour retourner la taille.

## Autres visiteurs :
 * FileCounterVisitor : Compte le nombre de fichiers par extension (.py, .txt, .jpg, etc.)
 * DuplicateFinderVisitor : Identifie les fichiers ayant le même nom dans l'arborescence
 * CleanupReportVisitor : Génère un rapport des fichiers temporaires (.tmp, .bak) ou volumineux (> seuil)
 * SecurityAuditVisitor : Détecte les fichiers avec des extensions potentiellement dangereuses (.exe, .bat, .sh)