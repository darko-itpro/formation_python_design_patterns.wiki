## Contexte
Créeer un système de modération automatique de messages dans une plate-forme de discussion.

## Spécifications
Vous développez un système de modération de messages pour une plateforme de discussion. Lorsqu’un utilisateur envoie un message, il passe par plusieurs filtres successifs :
 * Filtre Profanités : détecte et bloque les mots interdits
 * Filtre Longueur : rejette les messages trop longs (ex. > 280 caractères)
 * Filtre Lien : rejette les messages contenant des liens non autorisés
 * Modération Humaine (optionnelle, dernier maillon) : peut être appelée si aucun filtre ne prend de décision, ou pour les cas "limites"

Chaque filtre peut :
 * Accepter le message et passer au suivant
 * Rejeter le message avec une justification (et stopper la chaîne)
 * Ou, s’il ne peut pas décider, passer la main au suivant.