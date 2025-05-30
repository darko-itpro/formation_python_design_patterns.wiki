## Contexte
Vous devez créer un système de notifications pour une application. L'application peut envoyer des notifications via différents canaux : email, SMS, notifications push… Chaque type de notification a ses propres paramètres et comportements.

## Spécifications
Une classe de type `Notification` possède deux méthodes :
 * Une méthode `send(message: str, recipient: str)`. Cette méthode affichera le message
 * Une méthode `format_message(message: str)` qui retourne le message formaté. Cette méthode ajoutera la source de la notification au message.

Les paramètres du constructeur pour les différents types de notifications sont :
 * email : `smtp_server` et `port`
 * SMS : `provider` et `api_key`
 * push : `app_id` et `platform`

## Étapes
Créez une classe `NotificationFactory` avec une méthode `create_notification(type: str)` qui retourne l'instance du bon type en fonction des types 'email', 'sms', ou 'push'.

Ajoutez la configuration de la notification à la méthode précédente.