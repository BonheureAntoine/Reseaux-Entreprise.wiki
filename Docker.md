# Configuration des conteneurs docker

Utilisation d'images Docker Node et postgres respectivement utilisé pour le serveur web et la base de données.

Connection entre la base de données et le serveur web grâce a docker-compose.

Le serveur web est dupliqué 10 fois, ils possèdent la même adresses IP mais les ports incrémentent de 3001 à 3010. Lors d'une modification dans un serveur web, les 10 seront modifié. Par exemple lors d'une commande `docker compose exec web [commande]` la commande sera appliquée sur les 10 serveurs.
