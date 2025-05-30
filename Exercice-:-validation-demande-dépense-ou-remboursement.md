## Contexte
Dans le contexte d'une entreprise, les dépenses ou demandes de remboursement suivent plusieurs étapes de validation avant d'être acceptée ou rejetée. Chaque niveau de la hiérarchie peut soit valider la demande, soit la transmettre au niveau supérieur.

## Spécifications fonctionnelles :
Une demande de remboursement contient :
 * Le nom de l’employé
 * Le montant de la demande
 * Une description

Les différents niveaux de validation sont :
 * Responsable d’équipe : peut valider jusqu’à 100 €
 * Manager : peut valider jusqu’à 1 000 €
 * Directeur financier : peut valider au-delà

Si un niveau ne peut pas traiter la demande, il la transmet au suivant.

Le dernier maillon de la chaîne (le directeur financier) rejette la demande si elle dépasse un certain plafond (ex. : 10 000 €).