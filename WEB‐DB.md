# Architecture Web
On a utiliser une VM se situant dans un PROXMOX. Dans cette VM on utilise Portainer qui permet de gèrer des conteneurs Docker. 

# Configuration du serveur web

Le serveur web utilisant Next.js contient également un rate limiter créer avec Upstash. Il limite plus de 5 connections au backend en moins de 10 secondes.

# Configuration de la DB en lien avec le serveur web

La base de données utilise un volume persistant qui permet, malgré un reboot de Docker ou la mise hors tension de cette base de données, de garder les données.