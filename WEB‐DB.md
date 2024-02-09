# WEB-DB

## Architecture Web
On a utiliser une VM se situant dans un PROXMOX. Dans cette VM on utilise Portainer qui permet de gèrer des conteneurs Docker. 
![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92597536/8bbfc713-e994-4b69-8e80-6ffb0668c0db)


## Configuration du serveur web

Le serveur web utilisant Next.js contient également un rate limiter créer avec Upstash. Il limite plus de 5 connections au backend en moins de 10 secondes.
Le serveur web permet de se connecter soit avec un mot de passe et une adresse mail soit avec Google ou alors Github. L'authentification à double facteurs est opérationelle et envoie un mail avec un code à entrer après avoir écrit son mot de passe.

Le site possède des formations qui permettent d'apprendre des tonnes de choses.

## Authentification
On utilise la librairie open-source Auth.js qui permet de gérer le flow d'authentification plus rapidement et facilement.

Auth.js vient de base avec :
- Cookies signés, préfixés et server-only.
- Protection CSRF intégrée
- Ne dépend pas de JavaScript côté client
- Sessions JWT chiffrées

On a implémenté : 
- Login, register
- Lors du register, on envoie un email de vérification pour vérifier l'identité de la personne.
- un système de password reset qui envoie un mail pour reset le mot de passe
- OAuth avec google, github
- Authentification à double facteur
- rate-limiter


## Schéma DB
![prisma-erd](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/116266177/283e9d4d-c5e0-4e5f-9ae8-5881cc0059ef)


## Configuration de la DB en lien avec le serveur web

Le base de données est liées grâce à un docker-compose.yml décrit dans la section [Docker](https://github.com/BonheureAntoine/Reseaux-Entreprise/wiki/Docker).

La base de données utilise un volume persistant qui permet, malgré un reboot de Docker ou la mise hors tension de cette base de données, de garder les données. Lors de l'initialisation du volume pour la db ou a chaque changement de DB, il faut exécuter la commande : ```npx prisma db push``` sur un des conteneurs web. Elle permet de mettre à jour le schéma de la DB.



