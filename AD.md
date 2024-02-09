## Détails des groupes
| Nom | scope | type |
| --- | --- | --- |
| IT | global | security |
| personnel administratif | global | security |
| direction | global | security |
| secrétariat | global | security | 
| équipe web | global | security |
| invités | universal | distribution |

<details>
<summary> Réflexions </summary>

**Type de groupes:**  
*IT, personnel administratif, direction, secrétariat, équipe web:* Security
Justification : Ces groupes nécessitent probablement des autorisations spécifiques pour accéder à certaines ressources. En les définissant comme groupes de sécurité, vous pourrez gérer de manière précise les autorisations d'accès aux dossiers partagés, aux applications, etc.

*Invités:* Distribution
Justification : Les groupes de distribution sont généralement utilisés pour la gestion des listes de diffusion ou d'envoi de messages électroniques. Si le groupe "Invités" est destiné à des fins de communication et n'a pas besoin de droits d'accès particuliers, le type de groupe Distribution serait plus approprié.

**Scopes de groupe:**  
*IT, personnel administratif, direction, secrétariat, équipe web:* Global
Justification: Ces groupes semblent spécifiques à un domaine et seront probablement utilisés pour regrouper des utilisateurs du même domaine. En les définissant comme groupes globaux, vous pouvez les utiliser dans d'autres domaines du même espace de noms AD si nécessaire.

*Invités:* Universall
Justification : Si le groupe "Invités" doit être utilisé dans différents domaines de la forêt, le scope universel permet une gestion centralisée dans des environnements complexes avec plusieurs domaines.

</details>

## Service DNS



## Sevice NTP

Création d'une nouvelle GPO nommée "NTP server" et ajout du domain controller dans le panneau "Security Filtering" de la console GPO car il détient le role de "PDC Emulator"

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/115146900/17c22af8-9646-4e63-9e57-ae11bc46d6a2)

<details>
<summary>Configuration du client NTP</summary>  

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/115146900/6afd2103-0749-4b9a-af8e-2987ab01c0ed)

</details>  

[Tutoriel NTP server suivi](https://learn.microsoft.com/en-us/services-hub/unified/health/remediation-steps-ad/configure-the-root-pdc-with-an-authoritative-time-source-and-avoid-widespread-time-skew)

## Service DHCP

Le service DHCP a été utilisé pour donner des adresses aux machines du VLAN-LAN

[Tutoriel DHCP suivi pour windows server](https://serverspace.io/fr/support/help/how-to-configure-a-dhcp-server-in-windows-server-2016/#:~:text=DHCP%20est%20un%20protocole%20de,et%20lib%C3%A8re%20les%20adresses%20inutilis%C3%A9es.)