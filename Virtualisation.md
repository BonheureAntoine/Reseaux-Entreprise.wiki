# Concept

En relation avec notre schéma d'architecture, nous avons donc choisis d'arranger les 4 serveurs comme suit  : 

* 3 serveurs avec Proxmox qui vont servir d'hyperviseur pour les vm
* 1 serveur qui sert de True NAS pour le stockage partagé des vm

Les serveurs proxmox sont mis dans un cluster.
