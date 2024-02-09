# DNS

## Configuration du DNS interne  
Voir AD


## Configuration du DNS externe sur pfsense
![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/93054207/c5d5a466-413c-49b4-a072-0d9d33432b7b)
![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/93054207/4ff7bbc1-0149-461e-804a-61e20b0a9d22)
![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/93054207/309c3d14-87ba-4dc5-83c9-ec002ba581af)


Il était prévu d'avoir un DNS externe est placé sur le firewall, celui-ci contiens uniquement le record redirigeant vers le reverse-proxy. C'est plus efficasse que de mettre en place tout un dns pour uniquement un record. Au final nous utilisons le dns de l'hébergeur du nom de domaine, car l'autre option ne marche pas.
