# Triumpha

### Consigne & contexte
A l'arrivée des jeux olympiques, on souhaite créer une API nous permettant de gérer la billetterie des jeux. On souhaite pouvoir s'inscrire à telle ou telle épreuve en tant que spectateur grâce à l'api. Depuis l'api, l'utilisateur peut se connecter et acheter des billets pour lui-même ou pour un groupe de personne. S'il achète ses billets par lot, une promotion est appliquée. L'utilisateur connecté a accès à l'historique de ses commandes. L'administrateur peut fermer ou ouvrir la réservation d'une épreuve, ajouter des billets, reporter un événement et annuler un événement. Une épreuve a lieu dans un stade, et elle ne peut pas avoir lieu si une autre épreuve est déjà prévue dans celui-ci. Si un événement est annulé, une ristourne est faite à toute personne qui a acheté un billet pour cet événement. Tout ajout de logique et règle métier sera le bienvenu.

En duo avec [@lucastreille](https://github.com/lucastreille)

### Fonctionnement
1. Vérifier que les informations de connexion BDD sont les bonnes (suivant votre configuration locale, les ports et le mot de passe ne sont pas les mêmes)
2. Installer la BDD disponible dans l'onglet [Ressources](https://github.com/Cxlxst/triumpha/wiki/Ressources)
3. Lancer votre serveur local (MAMP, XAMPP...)
4. Lancer le serveur Java. Il est possible de le faire depuis l'interface de votre IDE ou via le terminal avec la commande `mvn spring-boot:run`

### Routes Postman
Base de la route http://localhost:8080

[GET] /users → Affiche tous les utilisateurs enregistrés

[GET] /users/{uuid} → Affiche l'utilisateur lié à l'uuid

[POST] /auth/signup → Inscription, voilà un exemple pour le json à entrer dans le body

`{
    "name":"DOE",
    "firstname": "John",
    "email" : "john.doe@gmail.com",
    "mdp" : "YigkP3Xg!AEa1?yF"
}`

[POST] /auth/login → Connexion, voilà un exemple pour le json à entrer dans le body

`{
    "email": "john.doe@gmail.com",
    "password" : "YigkP3Xg!AEa1?yF"
}`

[POST] /events → Enregistre un évènement, voilà un exemple pour le json à entrer dans le body

`{
    "title": "Catch",
    "description": "Une description",
    "eventDate": "2024-05-16",
    "startHour": "09:00:00",
    "endHour": "17:00:00"
}`

[GET] /events → Affiche tous les évènements

[GET] /events{uuid} → Affiche l'évènement lié à l'uuid

[POST] /reservation → Enregistre une réservation, voilà un exemple pour le json à entrer dans le body

`{
    "title": "Réservation 1",
    "userUUID": "cc2d58e2-6be7-438f-b5ca-79bc4b545cd2",
    "eventUUID": "48e5a2b2-8474-4232-871d-84287ad046f8"
}`

[GET] /reservation → Affiche toutes les réservations