# Proxmox  

## Configuration du Proxmox

Mise en place de 3 proxmox sur un cluster.

Mise en place d'un trueNAS en NFS, il stocke les disques des VM et les ISOs

## VMs implémentées

1 VM Windows Server pour l'AD

1 VM PFsense

1 VM Ubuntu pour le Docker avec le Web et la DB

1 VM Ubuntu pour un serveur Nginx pour le reverse proxy

1 VM Ubuntu pour le monitoring

### Mise en place d'un ubuntu basique

On peut modifier l'adresse IP dans /etc/netplan/

```
network:
    ethernets:
        enp0s3:
            dhcp4: false
            addresses: [X.X.X.X/YY]
            gateway4: X.X.X.X
            nameservers:
              addresses: [8.8.8.8,...]
    version: 2
```

Une fois accès à internet, il faut lancer `apt update` puis `apt upgrade`