## Spécifications
Vous devez modéliser la structure d'une entreprise où :
 * Un Employé peut être un salarié simple ou un manager (qui a des employés sous sa responsabilité).
 * Tous les employés ont un nom et un poste.
 * Tous doivent pouvoir être affichés hiérarchiquement.
 * Tous doivent avoir une méthode get_total_count() qui retourne le nombre total d'employés sous cette personne, récursivement (hors lui-même).

## Exemple
```
Alice (CEO)
  Bob (CTO)
    Marcel (CdP)
      Mike (Dev)
      Pauline (Dev)
    Carol (Dev)
    Dave (Dev)
  Eve (CFO)
    Frank (Comptable)
```