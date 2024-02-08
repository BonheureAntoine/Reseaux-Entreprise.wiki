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

## Sevice NTP

Modification de la Default Domain Policy  
Enable le "Windows NTP Client", "Windows NTP Server" et "Configure Windows NTP Client" 
