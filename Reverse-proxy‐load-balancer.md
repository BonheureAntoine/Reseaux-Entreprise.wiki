# Configuration du reverse proxy


# Configuration du load balancer


Configuration de Nginx :
Une fois Nginx installé, vous devez configurer les fichiers de configuration pour définir les règles de redirection. Voici un exemple de configuration pour votre cas :

    Créez un fichier de configuration pour votre site dans le répertoire /etc/nginx/sites-available/ (vous pouvez nommer le fichier comme vous le souhaitez, par exemple my-site).
    Ouvrez ce fichier dans un éditeur de texte et ajoutez la configuration suivante :
upstream nextjs_servers {
    server localhost:3000;  # Remplacez localhost:3000 par les adresses et ports de vos instances Next.js
    server localhost:3001;
    server localhost:3002;
    server localhost:3003;
}

server {
    listen 80;

    location / {
        proxy_pass http://nextjs_servers;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}

Assurez-vous de remplacer les adresses et les ports (localhost:3000, localhost:3001, etc.) par les adresses et ports réels de vos instances Next.js.

Activer le site :
cp sites-available to sites-enabled

Redémarrage de Nginx :
Après avoir configuré Nginx, redémarrez le service pour appliquer les modifications en utilisant la commande suivante :
sudo systemctl restart nginx

Maintenant, Nginx agira comme un reverse proxy et redirigera le trafic entrant vers vos instances Next.js. Vous pouvez tester en accédant à l'adresse IP de votre machine à partir d'un navigateur.