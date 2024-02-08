# Projet réseau d'entreprise

## Equipe B

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92320485/9db3c033-991e-4902-82e1-22efba32b15b)

### Infos et liens

<details>
<summary> Membres du groupe </summary>

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/93054207/79596dde-8534-45ea-8c65-b57aec2b4459)
</details>

<!--[Discord](https://discord.com/invite/BtkGSvDw)-->
[Rapport du projet - overlief](https://www.overleaf.com/read/qztvxwwrdqnt#5dc24f)  
[Rôles et time-sheet - excel](https://docs.google.com/spreadsheets/d/12o_Zmh3Z5zGPDWVo-27BGfts5HSbF5J10KzDzFZLMQM/edit?usp=sharing)

* Nom de domaine : `bolt.mom`
* IP publique : `193.190.65.86`

# Introduction

## L’objet du projet

Vous êtes pour la plupart sur le point de partir en stage. Avant ce départ, nous vous proposons de réaliser un projet d’administration et de sécurisation réseau d’une semaine. Dans le cadre de ce projet, vous mettrez en pratique toute une série de notions qu’il n’était pas possible de travailler lors de séances d’exercices plus courtes.
A la fin de la semaine, nous espérons que vous serez fiers de votre travail. 

## L’encadrement

Ce projet est principalement encadré par M. Schalkwijk et Madame Vroman. 
Pour info, M. Batugowski et M. Verhelst participeront également à son évaluation et peuvent être des personnes ressources.
Les groupes
Les étudiants seront répartis en 2 sociétés (société A et société B). Chaque société se choisit un nom et un logo. Une idée (non obligatoire), le groupe A choisit un nom qui commence par A, le groupe B un nom qui commence par B. Un tirage au sort sera effectué pour la répartition dans les locaux.

## Le sujet

Vous formez l’équipe d’administrateurs réseaux et systèmes d’une société qui propose des formations en ligne.
Vous devez concevoir, installer, configurer, rendre accessible et protéger le réseau de votre entreprise en vous basant sur l’énoncé qui suit. 
La société offre un portail d’accès en ligne, une liste des formateurs et des formations proposés (regroupées par thèmes). Le système propose une solution professionnelle pour un suivi de ces formations en ligne. (Remarque : le sujet principal de ce projet étant l’administration réseau et la sécurité et non les sites web, ne consacrez pas « trop » de temps à l’élaboration du site web et de son contenu).
Les 2 entreprises (A et B), à termes, doivent être capables de communiquer l’une avec l’autre parce qu’elles appartiennent à la même multinationale. 
Vous avez carte blanche pour prendre toutes les initiatives qui vous paraissent judicieuses. Ce sont ces initiatives qui feront la différence.

# Services implémentés

## AD

- [ ] Différents groupes: `IT`, `personnel administratif`, `direction`, `secrétariat`, `équipe web`, `invités`
- [ ] Sauf `invités`, un home directory par user
- [ ] Un dossier partagé par département
- [ ] Partage de fichier "facile" d'utilisateur à utilisateur (indépendant des groupes)
- [ ] `Direction` peut voir l'ensemble des fichiers partagé
- [ ] Je site: "Choisissez avec soin les droits que vous accordez aux membres du staff informatique."
- [ ] Un compte par membre du groupe
- [ ] Partage de doc `IT` avec la doc et les scripts (doc = ReadMe)
- [ ] Tableau récap des droits d'accès
- [ ] Script: création, suppression(soft), etc. des users

## DHCP

- [X] Un DHCP sur l'AD pour les clients windows

## NTP

- [ ] Un serveur NTP utilisé par toutes les machines

## DNS

- [X] Un DNS publique (sur le pfsense) contenant les records pour:
* Le site web
- [ ] Un SOA interne (dans l'AD) pour les machines:
* Proxy web
* AD
* DB
* Monitoring

## Site WEB

- [X] Docker Web avec scalabilité horizontale
- [X] /!\ RGPD & sécurité
- [ ]

## DB

- [X] Une DB liée au site web

## Reverse proxy/load balancer

- [ ] Un reverse proxy qui redirige vers le site web
- [ ] Un load balancer qui répartit la charge sur plusieurs instances du site web

## Firewall

- [ ] Routing
- [ ] Règles de sécurité

## VPN

- [X] Un VPN pour l'accès au proxmox pour l'équipe

## Tunnel Inter site

- [ ] Un VPN site to site pour communiquer avec le site A

## Logging centralisé

- [ ] Syslog installé sur tout les services pertinents
- [ ] Serveur syslog

## Monitoring (Ressources server & réseaux)
## Tout service pertinent [Stretch goal]