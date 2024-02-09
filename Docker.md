# Conteneurs Docker

## Conteneurs Dockers pour le web

Utilisation d'images Docker Node et postgres respectivement utilisé pour le serveur web et la base de données.

Ces conteneurs Docker se trouve dans un docker-compose.yml pour facilité la liaison des services.

Le serveur web est dupliqué 2 fois, ils possèdent la même adresses IP mais les ports incrémentent de 3001 à 3002. Lors d'une modification dans un serveur web, les 2 seront modifié. Par exemple lors d'une commande `docker compose exec web [commande]` la commande sera appliquée sur les 2 serveurs.
