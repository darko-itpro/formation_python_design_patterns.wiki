## Contexte
Vous devez créer un système de notifications pour une application. L'application peut envoyer des notifications via différents canaux : email, SMS, notifications push… Chaque type de notification a ses propres paramètres et comportements.

## Spécifications
Une classe de type `Notification` possède deux méthodes :
 * Une méthode `send(message: str, recipient: str)`. Cette méthode affichera le message
 * Une méthode `format_message(message: str)` qui retourne le message formaté. Cette méthode ajoutera la source de la notification au message.

Les paramètres du constructeur pour les différents types de notifications sont :
 * email :
   * Paramètres : `smtp_server` et `port`
   * `send()` : affiche "Email envoyé à {recipient} via {smtp_server}:{port} - {message}"
   * `format()` : ajoute "📧" au début du message
 * SMS :
   * Paramètres : `provider` et `api_key`
   * `send()` : affiche "SMS envoyé à {recipient} via {provider} - {message}"
   * `format()` : Limite le message à 160 caractères et ajoute "📱"
 * push :
   * Paramètres : `app_id` et `platform`
   * `send()` : "Push notification envoyée à {recipient} sur {platform} (app: {app_id}) - {message}"
   * `format()` : ajoute "🔔" au début du message

## Étapes
### Première version
Créez une classe `NotificationFactory` avec une méthode `create_notification(type: str)` qui retourne l'instance du bon type en fonction des types 'email', 'sms', ou 'push'. Chaque _type_ de notification sera créé avec des paramètres _par défaut_.

### Seconde version
Ajoutez la configuration de la notification à la méthode `create_notification(type: str, …)`.

### Ajoutons un manager
Créez une classe `NotificationManager` qui :
 * Stocke une liste de notifications configurées
 * A une méthode `add_notification_channel(type, **config)`
 * A une méthode `send_to_all(message, recipient)` qui envoie via tous les canaux

### Vers une délégation de la création
Créez une classe abstraite `NotificationService` avec :
 * Une méthode abstraite `create_notification()` (c'est la factory method)
 * Une méthode concrète `notify(message, recipient)` qui utilise `create_notification()`

Ensuite, implémentez trois services concrets :
 * EmailService : crée des EmailNotification
 * SMSService : crée des SMSNotification
 * PushService : crée des PushNotification