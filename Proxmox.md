# Proxmox  

## Configuration du Proxmox

Mise en place de 3 proxmox sur un cluster.

Mise en place d'un trueNAS en NFS, il stocke les disques des VM et les ISOs

### Interfaces :
On a utilisé plusieurs switchs virtuels. Il était assez simple de les faire via l'interface graphique. Il faut d'habord créer un bridge sur le Proxmox avec l'interface physique. 
<details>

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/67206102/b4dfaa5e-24fb-4925-9ced-ce6cf430cd4d)
</details>

Ensuite il était possible d'installer ce switch virtuel sur une VM, afin que la VM ait une nouvelle interface.

Un détail intéressant était que les switchs virtuels qui étaient nommés de la même manière sur les Proxmox d'un même cluster étaient connectés. Ce qui permetait de migrer des VMs sans se soucier de la connectivité (*il faut être sûr que les switchs virtuels étaient bien connectés de la même manière*).

De plus ils éatient possible de créer des sous-interfaces afin d'avoir l'interface dans un VLAN. Il n'était pas possible de le faire via l'interface grphique, mais en configurant le fichier `/etc/network/interfaces`.

```
auto vmbr3.30
iface vmbr3.30 inet static
        address 192.168.3.4/24
        gateway 192.168.3.254
        bridge-stp off  
        bridge-fd 0
        bridge-vlan-aware yes
        bridge-vids 2-4094

auto vmbr3
iface vmbr3 inet manual
        bridge_ports eno4
#LAN
```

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