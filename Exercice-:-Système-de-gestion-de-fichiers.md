## Contexte
Vous devez créer un système de gestion de fichiers simplifié qui peut gérer des éléments du système de fichiers, c'est à dire des fichiers à proprement parler et des dossiers contenant d'autres fichiers ou dossiers.

## Spécifications
Un fichier (`file`) sera un objet qui possède un nom et une taille.

Un dossier (`folder`) sera un objet qui possède les mêmes propriétés qu'un fichier mais qui permet également l'ajout et la suppression d'un élément. Il possède donc également une collection d'éléments. La taille du dossier est la taille de tous les éléments qu'il contient.

Pour une première version, nom et taille peuvent être des paramètres du constructeur si pertinent.

Ajouter à ces deux types une méthode `display(indent=0)` qui permet un affichage de la structure selon l'exemple suivant :
```
root/
│
├── file1.txt (10 Ko)
├── file2.txt (20 Ko)
└── folder1/
    ├── file3.txt (15 Ko)
    └── folder2/
        └── file4.txt (30 Ko)
```

Assurez-vous que vous pouvez traiter cet arbre à partir d'un nœud.

Pouvez-vous proposer une évolution permettant de charger une arborescence réelle ?

(optionnel) Si nous avons vu la bibliothèque Rich et en particulier le [type Tree](https://rich.readthedocs.io/en/stable/tree.html), l'utiliser pour l'affichage. La signature sera alors différente.