# Configuration du reverse proxy


# Configuration du load balancer


Configuration de Nginx :

Dans le dossier /etc/nginx/sites-enabled/, on a ajouté un fichier "load-balancer.conf" avec ceci:


```
upstream bolt {
    server localhost:3000;  # Remplacez localhost:3000 par les adresses et ports de vos instances Next.js
    server localhost:3001;
    server localhost:3002;
    server localhost:3003;
}

server {
    listen 80;

    location / {
        proxy_pass http://bolt;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```
L'upstream "bolt" contiens l'ensemble des adresses contenant le site, sur lesquelles la charge sera répartie.

"proxy_pass" indique que le proxy redirige vers les adresses de l'upstream bolt.

"upstream" permet le load-balancing
"proxy_pass" permet de reverse_proxy

Il ne faut pas oublier de redemarrer le service nginx lors de chaque modification : "systemctl restart nginx"