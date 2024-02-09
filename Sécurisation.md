# Sécurisation

## Configuration firewall

Rappel du schéma : 

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114411228/7151fda4-e0b1-4868-97f2-694976943ced)

### Zone WAN

<details>

<summary>Voir les détails</summary>

Voici les règles mises pour la zone WAN : 

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/53663921-f9c8-4ecf-a855-86eeaa6e4385)

Explications : 

- BLOCK ANY : Blocage par défaut des paquets IPV6 

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114411228/175c4f70-34ca-4cd4-84c9-637adf79fc78)

- OPENVPN : Autorisation des paquets ICMP et UDP vers le port 1194 du VPN

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114411228/cab01665-1cc9-4b5b-8194-79ec995d8287)

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114411228/edac1279-1abd-469d-b899-25e8fb172c7f)

- ALLOWED SERVICES : Autorisation des paquets HTTP (port 80) et HTTPS (port 443)

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114411228/b86511de-0940-44e4-acd1-5aeb4db1761a)

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114411228/3ab122c5-24b6-4665-b7ac-fc6a8205bec5)

</details>

### Zone VLAN-SERVER

Voici les règles mises pour la zone WAN
<details><summary> Config </summary> 

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/b0f546fe-25cf-4194-9346-c5b2ecec254e)
</details>

### Zone VLAN-DMZ

<details>

<summary> voir les détails </summary>

Voici les règles mises pour la zone DMZ: 

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/f741e2fc-f711-43ad-baab-ae96701c20e3)

Explications : 

- BLOCK ANY : Blocage par défaut des paquets IPV4 

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114411228/2b99cea9-982b-47bd-a0b0-d5f71369cb0b)

- DB et Syslog : Autorisation du web et ngninx vers la db (port 5432) et le monitoring (port 514 pour Syslog) 

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114411228/965dba93-9edd-4d06-9323-9173ad518c4e)

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114411228/92f2cdd9-48ad-43a1-b554-3ef1b2111173)

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114411228/53c91f89-ce69-4a21-b82e-d2c5426cc5af)

</details>

### Zone VLAN-LAN & VLAN_IT

Pour le VLAN_LAN & IT on a ouvert les ports pour pouvoir se connecter à l'AD. Voici la liste des ports ouverts avec son explication.

<details> <summary> voir les détails </summary>

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/c65e5819-a8a1-46f3-8ad5-25d55b4b5efa)
![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/f4fe6d47-a820-41ce-add5-dcdc50ae21a4)
![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/bae55510-3fe4-4dde-ba4a-d80537f4c7c2)
![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/4df96121-1ec6-4ff2-a4d1-ea89d32f8916)

</details>


- ### <details><summary> **Port 53:** </summary> ![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/4dbb768f-9be1-4ad5-8ff6-f122db435a3b)
</details>

   DNS
- ### <details><summary> **Port 80:** </summary> ![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/6df1516f-2c05-409f-a9c3-76914206a306)
</details>

   HTTP
- ### <details><summary> **Port 443:** </summary> ![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/c5cd863f-e47b-47d2-b8b6-1da5c62a3a54)
</details>

   HTTPS
- ### <details><summary> **Port 67-68:** </summary> ![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/09b7c66d-6758-462a-b16e-e9b0b90a656b)
</details>

   **Port 67:** Bootstrap protocol server. Utilisé par les serveurs DHCP pour communiquer les informations d'adressage aux clients DHCP distants [[RFC 951]](https://datatracker.ietf.org/doc/html/rfc951) 

   **Port 68:** Bootstrap protocol client. Utilisé par les machines client pour obtenir des informations d'adressage IP dynamique à partir d'un serveur DHCP.


- ### <details><summary> **Port 123:** </summary> ![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/f59339b1-d1b5-4d4b-8b66-03098b96f3cf)
</details>

   Network Time Protocol (NTP) - utilisé pour la synchronisation temporelle [ RFC 5905 ]

> [!IMPORTANT]
> *Éventuels risques liés à la sécurité :*
> Il fournit à la fois des informations et une voie d'attaque possible pour les intrus. Les informations recueillies peuvent inclure la disponibilité du système, le temps écoulé depuis la réinitialisation, le pkt du serveur de temps, les statistiques d'E/S et de mémoire et la liste des pairs NTP. Si un hôte est susceptible de modifier l'heure via ntp, un attaquant peut éventuellement :
> - 1) Exécuter des attaques par relecture en utilisant les tickets OTP et Kerberos capturés avant leur expiration.
> - 2) Arrêtez l'exécution des tâches cron liées à la sécurité ou faites-les s'exécuter à des moments incorrects.
> - 3) Rendre les journaux du système et d'audit peu fiables car le temps est modifiable.


- ### <details><summary> **Port 135:** </summary> ![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/a8db5042-b46c-4b87-8d0c-fa7eeab01d06)
</details>

   Le port 135 d'appel de procédure à distance (RPC) est utilisé dans les applications client/serveur (peut-être sur une seule machine) telles que les clients Exchange

- ### <details><summary> **Port 137-139:** </summary> ![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/78d99bc0-1e2a-4fd1-bdbd-7ca7721b3271)
</details>
   Port 137, 138, 139 NetBIOS

- ### <details><summary> **Port 445:** </summary> ![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/8efa9b8a-ba80-44ce-94c0-101489e5f30d)
</details>

   Le port TCP 445 est utilisé pour l'accès direct au réseau MS TCP/IP sans avoir besoin d'une couche NetBIOS. Le protocole SMB (Server Message Block) est utilisé pour le partage de fichiers sous Windows NT/2K/XP et versions ultérieures

- ### <details><summary> **Port 389:** </summary> ![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/aa548c46-f423-4d91-8453-3a3420d6264b)
</details>

   LDAP (Lightweight Directory Access Protocol) - un protocole Internet, utilisé par mon MS Active Directory, ainsi que certains programmes de messagerie pour rechercher des informations de contact sur un serveur.

- ### <details><summary> **Port 636:** </summary>![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/946bd88b-c586-41ba-adb9-5a86bc96c759)
</details>

   LDAPS - Protocole d'accès à l'annuaire léger sur TLS/SSL.

- ### <details><summary> **Port 88:** </summary>![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/33fac907-0caf-42cd-9aee-17e46bafde9e)
</details>

   KDC (Kerberos key distribution center) server.

- ### <details><summary> **Port 464:** </summary> ![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/bde4b93d-2e72-481d-ae9f-475aa1224038)
</details>

   Kerberos (v5)

- ### <details><summary> **Port 155:** </summary>![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/9af47d58-a1b9-4a9e-bf7e-8f9892c485ad)
</details>

   NetScaler pour utiliser l'authentification et les privilèges Active Directory

- ### <details><summary> **Port 49:** </summary>![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/dee1794e-1bf8-4b80-980e-77d7c72752db)
</details>

   TACACS Login Host Protocol

   Terminal Access Controller Access-Control System (TACACS) est un protocole d'authentification à distance utilisé pour communiquer avec un serveur d'authentification couramment utilisé dans les réseaux UNIX. TACACS permet à un serveur d'accès distant de communiquer avec un serveur d'authentification afin de déterminer si l'utilisateur a accès au réseau.


Heureusement que nous avons télécharger le fichier XML le vendredi matin car peu après vers 10h15, le FW a craché et une règle nous empêchait d'accéder à l'interface graphique. Il nous était donc impossible de modifier les règles de filtrage. Nous avons du remettre le FW au paramètre d'usine et donc le réinitialiser...

### IPSec

<details> <summary> Config </summary>

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92795126/a15a3889-182c-410c-af87-68275e51205f)

</details>
