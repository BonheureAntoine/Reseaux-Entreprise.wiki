# Conteneurs Docker

## Conteneurs Dockers pour le web

On utilise Portainer qui permet de gérer plus facilement la mise en place automatique des services Docker. Portainer est configuré pour qu'il check toutes les 5 minutes s'il y a un nouveau push dans le Github du projet et s'il en trouve un, il pull et mets à jour les conteneurs.
Dans Portainer, on à indiqué toutes les variables d'environnements qui ne sont évidemment pas sur le Github pour des raisons de sécurité. 

Ces conteneurs Docker se trouve dans un docker-compose.yml pour facilité la liaison des services.

Dans ce docker-compose qui se nomme default, on crée un réseau qui a pour sous-réseau 10.0.0.0/24. On utilise ce sous-réseau pour eviter toute confusion avec le réseau internet externe.

Utilisation d'images Docker Node et postgres respectivement utilisé pour le serveur web et la base de données.

### Conteneurs Next.js

On laisse le docker-compose gérer les addresses IP des conteneurs web qui n'ont pas besoin d'être utilisées par après.
Le serveur web est dupliqué 2 fois, ils possèdent la même adresses IP mais les ports incrémentent de 3001 à 3002. Lors d'une modification dans un serveur web, les 2 seront modifié. Par exemple lors d'une commande `docker compose exec web [commande]` la commande sera appliquée sur les 2 serveurs.

### Conteneurs Postgres
Pour que les conteneurs réussissent a se connecter à la base de données, il faut qu'elle ai un port et une adresse IP fixe. Ils sont donc décrits dans le docker-compose.yml. 


# Portainer

On a mis en place un container Portainer pour gérer, pull et déployer la partie web depuis le repository github. On utilise le gitOps proposé par portainer pour pull et déployer automatiquement le docker-compose.yml sans downtime.