
# Configuration d'une machine Nginx en tant que Reverse proxy‐load balancer:

Dans le dossier /etc/nginx/sites-enabled/, on a ajouté un fichier nommé "load-balancer" avec ceci:


```
upstream bolt {
    server 192.168.5.1:3001;
    #...
}

server {
    listen 80;

    location / {
        proxy_pass http://bolt;
    }
}
```
L'upstream "bolt" contiens l'ensemble des adresses contenant le site, sur lesquelles la charge sera répartie.

"proxy_pass" indique que le proxy redirige vers les adresses de l'upstream bolt.

"upstream" permet le load-balancing
"proxy_pass" permet de reverse_proxy

Il ne faut pas oublier de redemarrer le service nginx lors de chaque modification : "systemctl restart nginx"

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/93054207/87d49454-6763-4c32-8aa2-cb314dbb349c)
