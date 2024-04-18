# Triumpha

### Consigne & contexte
A l'arrivée des jeux olympiques, on souhaite créer une API nous permettant de gérer la billetterie des jeux. On souhaite pouvoir s'inscrire à telle ou telle épreuve en tant que spectateur grâce à l'api. Depuis l'api, l'utilisateur peut se connecter et acheter des billets pour lui-même ou pour un groupe de personne. S'il achète ses billets par lot, une promotion est appliquée. L'utilisateur connecté a accès à l'historique de ses commandes. L'administrateur peut fermer ou ouvrir la réservation d'une épreuve, ajouter des billets, reporter un événement et annuler un événement. Une épreuve a lieu dans un stade, et elle ne peut pas avoir lieu si une autre épreuve est déjà prévue dans celui-ci. Si un événement est annulé, une ristourne est faite à toute personne qui a acheté un billet pour cet événement. Tout ajout de logique et règle métier sera le bienvenu.

En duo avec [@lucastreille](https://github.com/lucastreille)

### Fonctionnement
1. Vérifier que les informations de connexion BDD sont les bonnes (suivant votre configuration locale, les ports et le mot de passe ne sont pas les mêmes)
2. Installer la BDD disponible dans l'onglet [Ressources](https://github.com/Cxlxst/triumpha/wiki/Ressources)
3. Lancer votre serveur local (MAMP, XAMPP...)
4. Lancer le serveur Java. Il est possible de le faire depuis l'interface de votre IDE ou via le terminal avec la commande `mvn spring-boot:run`
