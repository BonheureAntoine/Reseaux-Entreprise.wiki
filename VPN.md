# VPN

## Configuration du VPN client to site pour les employés

Pour la configuration du VPN (OpenVPN), nous nous référons à ce [tutoriel](https://www.comparitech.com/blog/vpn-privacy/openvpn-server-pfsense/).

<details>
<summary> 
Création du CA (Autorité de Certification) avec les paramètres suivant : 

* Type de clé : RSA
* Taille de clé : 4096 bits
* Algorithme : SHA512
* Durée de validité : 365 jours

Avec le port 1194
</summary>

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114412816/8d879b52-d59d-49a7-a243-fe2b647b6937)

Donc grâce au CA créer précédemment, on peut créer un certificat pour le serveur et le client qui sont signés par le CA.

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114412816/561e6667-5cb5-4e07-bac2-3395940e3e7a)
</details>

<details>
<summary>
Création du serveur qui utilise le certificat du serveur
</summary>

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114412816/7e890fab-924d-446a-ab10-f4924eee3ae8)
</details>

<details>
<summary> 
Création des utilisateurs qui utilise le certificat du client
</summary>

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114412816/ce3d947e-690f-4374-b1b2-93de0fd233e1)
</details>

<details>
<summary> 
Installation du package 'openvpn-client-export' pour exporter la config en .ovpn pour les clients
</summary>

![image](https://github.com/a-kalin0/Projet-Secu/assets/114412816/9f6227e9-e8ca-41b1-924c-99d8ee146fe7)
</details>

<details>
<summary>Fichier de configuration OpenVPN du client </summary>

```
dev tun
persist-tun
persist-key
data-ciphers AES-256-GCM:AES-128-GCM:CHACHA20-POLY1305:AES-256-CBC
data-ciphers-fallback AES-256-CBC
auth SHA512
tls-client
client
resolv-retry infinite
remote 193.190.65.86 1194 udp4
nobind
verify-x509-name "My_OpenVPN_Server" name
auth-user-pass
remote-cert-tls server
explicit-exit-notify

<ca>
-----BEGIN CERTIFICATE-----
MIIDOTCCAiGgAwIBAgIIRxghIrziCokwDQYJKoZIhvcNAQENBQAwGDEWMBQGA1UE
AxQNTXlfT3BlblZQTl9DQTAeFw0yNDAyMDYxNDE5NTBaFw0zNDAyMDMxNDE5NTBa
MBgxFjAUBgNVBAMUDU15X09wZW5WUE5fQ0EwggEiMA0GCSqGSIb3DQEBAQUAA4IB
DwAwggEKAoIBAQCkH6KvaxQZ1gHrkdE+D0tw2atiVt8AUNUReBZ0+82bOq7IeSeY
s0IiWI3sKdQD8/h6P9JEzUEOoJfjHNvoRb9bUSaUVNBhmjU+W/uG8JdDzdoRzK74
8PpTHKYwGFNqZDoYPGrMYBsCLDtm4fRiUF6ImmYn6b9Bo6pZEa9QTdM7Me8bqGnW
Y4q83LvIgt7xr4udd5DUYhjFZaPof+pvawVvXLoAOfu0bYwz6YI3RmSMgaQnhq33
U4rcgxlWiub6GydJGJE6qZ3khTN++lyBkeiubaehbM4xtTlQhKGNSq+9jSW6AfDZ
r8NE0BQt5GJX0KwgCbXzShgpqNZCCgjd+4efAgMBAAGjgYYwgYMwHQYDVR0OBBYE
FMiJd82yL/ahQicF44qFHmW/niHDMEcGA1UdIwRAMD6AFMiJd82yL/ahQicF44qF
HmW/niHDoRykGjAYMRYwFAYDVQQDFA1NeV9PcGVuVlBOX0NBgghHGCEivOIKiTAM
BgNVHRMEBTADAQH/MAsGA1UdDwQEAwIBBjANBgkqhkiG9w0BAQ0FAAOCAQEAJoR8
i0F5f8o5j/137UQaa/C+UQJYrNHeVs9J1kF0YbapV+DfbI/WcDxb3x1LlBGGQiCL
c8bmgfO6Uj+KM+0PPMRtrMLXxVtiCuwwqX9bwnaC33tiFlElt6GEVI26Oor1dQIn
TpqDWdqnx73Ed0GVXO7/etFERQy2SNKzpXjBfOxwFdepfU8PLkimAo7Wb9nALSJF
w0vPKJ2seUxf1ALXXBIYqIx8Yk0cz63H1aacxeHqYe5e89a9iSWrehVoPkBcM2Rz
O3OIbncLL6KERl06D4iTu03J1CvceGfRC4B5Br2p3N4I8zJ398Q53tRdleUpaMhm
10plmqABg8g7HPoeZA==
-----END CERTIFICATE-----
</ca>
<cert>
-----BEGIN CERTIFICATE-----
MIIEpTCCA42gAwIBAgIBAzANBgkqhkiG9w0BAQ0FADAYMRYwFAYDVQQDFA1NeV9P
cGVuVlBOX0NBMB4XDTI0MDIwNjE0MjUzMFoXDTI1MDIwNDE0MjUzMFowIjEgMB4G
A1UEAxQXTXlfT3BlblZwbl9Vc2VyX0FudGhvbnkwggIiMA0GCSqGSIb3DQEBAQUA
A4ICDwAwggIKAoICAQCk6OrjUlsqzBX7+a+G2GWpFmb7tKblCnJ5iIYOhCfv9ypK
kFRDwdlJf6K9mXmNDyo3cnqxbb6/ufmApgpNoJ1Fo1YXqeXmkdFBMx9O0+f7He3O
/ftZS1aRrKvhmsmrSJIhiJKby2/RBFfe/vfp1Pc0fE6OwCgBzNB6gxW4IkBolO5j
PRv0BK+Ij1bb1KQ2dIiLlFq/rjM4JYKvnCaXVo/T7gVs91s/EOauGXbtuMLmnXa6
F7/DSACLn5CzW57gUxsX9Nmk+zIrgD8Bj68PfUO28GVPqw9n2Fd+wNsrTY3fORth
050xJdGfcGac6qYaMWHeTuasV7NlYeMH3TF6dl0PHVaXDKsYT7Ye4kANjc4SIgbt
pylXfctHFx+HKKRw9VYpvWPq/DhinPnkQW92+l7Yj0zySbzWhmGEux5U/j8z1xwL
kszMRWGUW24RPatTrGr4wA7m7R4OrS4TGhS9tSgdehEU9eWFXnWH4+LCasD/xIp+
RdmmjXv18TQTx24gX1jMzYgUzdJTdELxYTiOkHgV3oIoO51SIvhMUcCWwzfxnNYg
s3XblrNdADF09EEFlhqqCwpCl1uWo0MDLqBaJeSkaZUfeIkmDi//RQZeB5mEWwRt
zUJpfMNanFVvrikimZaP1FTispAix6RZWMMty3Vj0vOV+BOV835OIMMwouzyYwID
AQABo4HvMIHsMAkGA1UdEwQCMAAwCwYDVR0PBAQDAgXgMDEGCWCGSAGG+EIBDQQk
FiJPcGVuU1NMIEdlbmVyYXRlZCBVc2VyIENlcnRpZmljYXRlMB0GA1UdDgQWBBRW
fQ/yh61qRkX+2X5gFgxWjyG94DBHBgNVHSMEQDA+gBTIiXfNsi/2oUInBeOKhR5l
v54hw6EcpBowGDEWMBQGA1UEAxQNTXlfT3BlblZQTl9DQYIIRxghIrziCokwEwYD
VR0lBAwwCgYIKwYBBQUHAwIwIgYDVR0RBBswGYIXTXlfT3BlblZwbl9Vc2VyX0Fu
dGhvbnkwDQYJKoZIhvcNAQENBQADggEBAJtp8lFAIgpjT03Ffu3fVZPRpc2AwEqA
gN5gobMD+EmOmUWbkBHJe8dbst9YGA7IYeb9dRdVidn1SqTpgoLYqpxf8hS2byu6
MBDfYNkxP/7QGolB/XP+X3m8Aq2L9nJFbZrxqGcqRzBqep8TqdTVDWypcK3UbC+Z
VV6IZ9R3z6qL7g5BhM/pipxuT4/cF1x9tzTfsr6s/Ie+FqjRt6Z6brSJyxEvl85d
KtyrmZEpnbtEnj/Gp+nPJoHd8nL13lFUMjBP13Zr2B7plqdfnl/uM5v7eD9p6WrP
89PHKhA1lV5YeTOLpPMladch0fCN70UxXHpH/jqYXbLJZnXhsYXFqZ0=
-----END CERTIFICATE-----
</cert>
<key>
-----BEGIN PRIVATE KEY-----
MIIJQgIBADANBgkqhkiG9w0BAQEFAASCCSwwggkoAgEAAoICAQCk6OrjUlsqzBX7
+a+G2GWpFmb7tKblCnJ5iIYOhCfv9ypKkFRDwdlJf6K9mXmNDyo3cnqxbb6/ufmA
pgpNoJ1Fo1YXqeXmkdFBMx9O0+f7He3O/ftZS1aRrKvhmsmrSJIhiJKby2/RBFfe
/vfp1Pc0fE6OwCgBzNB6gxW4IkBolO5jPRv0BK+Ij1bb1KQ2dIiLlFq/rjM4JYKv
nCaXVo/T7gVs91s/EOauGXbtuMLmnXa6F7/DSACLn5CzW57gUxsX9Nmk+zIrgD8B
j68PfUO28GVPqw9n2Fd+wNsrTY3fORth050xJdGfcGac6qYaMWHeTuasV7NlYeMH
3TF6dl0PHVaXDKsYT7Ye4kANjc4SIgbtpylXfctHFx+HKKRw9VYpvWPq/DhinPnk
QW92+l7Yj0zySbzWhmGEux5U/j8z1xwLkszMRWGUW24RPatTrGr4wA7m7R4OrS4T
GhS9tSgdehEU9eWFXnWH4+LCasD/xIp+RdmmjXv18TQTx24gX1jMzYgUzdJTdELx
YTiOkHgV3oIoO51SIvhMUcCWwzfxnNYgs3XblrNdADF09EEFlhqqCwpCl1uWo0MD
LqBaJeSkaZUfeIkmDi//RQZeB5mEWwRtzUJpfMNanFVvrikimZaP1FTispAix6RZ
WMMty3Vj0vOV+BOV835OIMMwouzyYwIDAQABAoICAAxkiIpOvRUpQxmteNhcWL9t
NI4D1Grv7wxdCx36JnotC9uQnxR8c9THJ7ax2uWT1ytVigzdX3FPC4X0dF/DCy6Z
iLW8ic9a8+u/aMHmwM8pP57HjWT3eWj3He+VT0R07q5gcgwNLLj7Z5MVfBHxdCZY
lRq7LAZ+msgqI66zvD1fu85vYDNlSr+rbe6VO0XwWfaLToqLD8RPZVPHG0tSMPrP
L08yA4Row70fosVYliT4flybvkhxl8DmW9xurTDUbfvN5bE1Q17rg1CduJ0kX7tW
s3ZaN40pP+IBojbN3DSDOSCP44c2/VrK+pseMx9SyLUJHuKisJOU2JfVsosua+3A
02T5RGhSJycbfBBPIsCaEWxjdirL4Uttaq5AsoSxwIb5n4aKoDWR9yNzENX01eJi
A+OCOO1RYuBsfeIHPGDn9YMwF9QQcSKGO+S09R6NEx9SUQP414X1DDwrIGuaVAuh
mrxVRDip2N1a53tqvrdUGnYlWblDvGQ8dcqfPYps9hTKSMLQ+mfMGLklxvCDUjZ/
YtNBokxxtjVug5hemaZ9+Cs+FrIyLzCULd6oT3Vmf1OTl3O71DEYWxmj+XUBARwc
EqdbSRHK8Rmb9eDbm6piBAbtyiI9l+JHpEoPqoEWzgH8WsIb14ISE4Sg0S1qhaZA
CVJ43fdB7o1gw7N4ZxVxAoIBAQDiNUE9cDg+g3ciwE5R7zy1it8yqTa1Pu/1oc1Q
LybZs1OaxBs0uHg/7OxRKqQnlPiTR0iJA6tbCuiO8s3ta6z+VrgUfTHG7lv5nkp6
buDvqnnXYs96VkMHe7RWPoMmvBjw5Fbt1QjtrRub6nqO+NEq1BuTVLelFRcGQNmC
9VlSkI3jO6ZjomOrpiCZXbfLEJ6Z+pJt7tpCyJehcJLp++GNCfQbLWdDGmDIFPwv
gApXB7J1/o7RL5YZ7o+CNNaw1yjHnFGl+mJR/mAXHwpHUYDmlPboEEc3phfhXGW7
JP8uXQCA5DO5S/17S09r+piOrWczPwpaaWZp1KpfsWW4QIH5AoIBAQC6oPStUcSK
cR8Pb1UHa3PQszw0BEyMPz0NUT+fIu7r6D5YwtZfcwOrI6l9ljj7B3WjpHxeaDVJ
/wi9LWx/eEuFN7nPWLEXT+A0kUzGJ/EXAXMjfuf/kVTKv4/QpSyI7i1OXd3Kfdri
VMH0p6S8A/RxzY420HrQMnoIa9D0d3GEacJ086UPG3fkclXf6rrK4FP+jFV7DpMc
0A5DnyJZujZxRvBw4rcgbfVWtDV/Wts6q4YQFIWZ/jZBRqAcvjbd/mckqUCzZlIA
wrhwNFGK7EUR3FATdFq77vQOyVZB/vP/T1mp/+pa9LmrffWv+jYhVR+fXRbOw0kQ
qe943ZfDZm47AoIBAQCeZ5aQ9HWeaSdTQYFW5QYJRv83lcFGuJUG2FBTF0HIb0hb
d3ppt8gVU87Eo+yh/zL2x5Mmx1gGgCQMfkDwQle5H3b2ehkSajYkHdGf3OdNTX7W
8k3CKIf1xI2rW0kyJcP9ZJjvISCId5F+5HsAhYLL0A6jZE7ZnmQqL91hVHhBVhLW
Dh5dZQkQ2Vu4qiUbYT7/KrXBn+Jdo+Ry28c1bPosbszu/yNxnRYq5m8WwD39Zdl1
wVW3bPBapnD+SAwTeAgJiBCw/x48troJVuY2vP9b+PLR3RxR/tB4MuDWZXkAuYWx
vJvv5SPTZBBw1+Je/1TmUP3qBCcAczj/m9VUam/ZAoIBAEuT2wJFVr5pyRZLE7gJ
f8FIlFzMUOOKyIKYIJelYfQO/RCc9ot43Ed2DbFaIIEoKC+48NSahtoMedGCj6mf
YZX1Vz3swOqb4kPng5vLmQqj/6ikP/dzN09T/D2WZk6dhaNyx9q01OtLP7CAI2ow
f9GGWM1B6Dpf9qNqZhhaNpJU8fbCpFlV2ludIcGoITT/W4R9+C/5WwIUD3K7AwIr
Mtj0zXIpndd4MB6IpBGLDbTYuVXRubj/BaGxpC1/qmCEIejq0dTU3uiH8oEd7te/
jskI2zTFrejlf9htGI1pXg5KaBk8Ff/3kykrvU8imMEu47t5yz64PuKMrvnXYxoy
ZPkCggEACAzhzDN+o8WDKhi74+eq7CIVkxXFAzoo/Ve4/KHkJJcKQetHJNvDrSZ/
xBlF8BlRGmjXaMQW7HevvZzdIqZ36YwVI/U/LsRD4KIVd+gm3ypUHF0e4HqDr6VA
AC+y9+YghbbkQgKuMNpqQ0FFW+XC8TDJufrzRTaRNg4eo6XpKoeyYb0g1RRLz+CE
jhDkLH8HtA8tV6CEnVTezQr9ouWXApHyH/9YzG8ZuvehgT8H3mz4OusLvLjWe1yU
84vVVNH6doTGLqRjIs3/VO1P2uBgPqD7jwItMc5Mhtku3tIdoas01Zpj3K6hl8W7
v57P/9lpV51805E5AHFNFHRIie6Z2Q==
-----END PRIVATE KEY-----
</key>
key-direction 1
<tls-auth>
#
# 2048 bit OpenVPN static key
#
-----BEGIN OpenVPN Static key V1-----
d329f6c10524217fb4dfba213c7da87b
850b4f62cc29ee0822fa891553356c59
c0d2a82e022f0ecb2245c1345d36cfd9
14ada9035ededb3b7b93782dd8770975
998c2c57b7692ff0b49aed55786c09f0
4ab732979061e3adff88b9feb6e3e055
f7317d4b40d566a350378b8d51b0fa87
0797d9e42f6de0b77d7ebb513703a006
d26134c8720d1126e0f54ae38b662461
3463f52dce5726bd4245bd0aa5bf2120
4c234ea7398c23587061acceaf4d0180
b27b89b31a3cefc6f7a187f90a27b4d9
f6107010137ed3b73ef5d5fb27ca5f5b
c42ea47c92ece00251762a8eb1f7ce3a
e48d6d0a22037c1bf71efae397732d08
358adea07676fc38010129bf58816537
-----END OpenVPN Static key V1-----
</tls-auth>
```
</details>


## Configuration du VPN site to site

**REMARQUE** : L'équipe A n'ayant pas pu réaliser cette partie, nous avons du utiliser des adresses fictif pour le LAN et VLAN Server du site A. Nous n'avons pu compléter la phase 1, 2 et les règles sur notre firewall. De ce faite, nous avons était obliger de réaliser une simulation sur GNS3 avec deux FW et 2 sites distants. N'ayant aucuns services dans la simulation, nous avons pu tester que le protocole ICMP (Ping) entre les deux sites.   

<details>
<summary> 
Voici le schéma utilisé pour la simulation sur GNS3
</summary>

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92320485/3c743971-17a6-4ffb-944f-2693a8b534f1)

</details>

Nous avons choisi comme 
- Adresse fictive pour le LAN du site A : `10.0.0.0`
- Adresse fictive pour le VLAN Server du site A : `10.1.0.0`
- Adresse fictive de l'AD du site A : `10.1.0.1`

Pour la configuration du VPN Site-to-Site(IPsec), nous nous référons à ce [tutoriel](https://www.provya.net/?d=2020/02/11/08/22/01-pfsense-configurer-un-vpn-ipsec-site-a-site).

Nous allons permettre uniquement les requêtes du LAN du site A qui vont vers l'AD du site B et inversement. Si les employés du site A vont dans l'entreprise B, ils devront toujours avoir accès à leurs comptes et leurs mails au sein de l'entreprise.

<details>
<summary> 
Configuration de la Phase 1
</summary>

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92320485/e7d0da84-9a10-4489-b567-a3f14cfed4ba)

</details>

<details>
<summary> 
Configuration de la Phase 2
</summary>

Phase 2 du LAN
![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92320485/2100bb7b-6860-4f62-95f5-e6183bef00e7)
![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92320485/1f749050-dc77-4b6a-927f-4635e073c8df)

Phase 2 du VLAN Server
![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114411228/0bb74ae3-89a6-47a4-b531-708ce175e69b)
![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92320485/d70a3e07-cb4a-4b42-b1b5-18bda3beff3e)
</details>

<details>
<summary> 
Règles de filtrage 
</summary>
Règle de filtrage dans la simulation GNS3

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92320485/5dd382e0-9470-4bbe-a348-172185a94400)
![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92320485/2da9190b-27b7-4751-a33a-e3673f03effa)


Règle de filtrage sur le firewall

Comme nous avons une dizaine de règles à appliquer et que nous devons les dupliquer sur l'interface "LAN" et l'interface "IPSec" pour que le tunnel VPN fonctionne. Mr. Schalkwijk nous a autoriser à les écrires uniquement sur une interface. Nous avons donc choisi l'interface LAN où la source est le site B (notre entreprise) et la destination est le site A (l'entreprise A).

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114411228/2c2ce7ec-2d12-4d47-9788-26a702042741)

</details>

<details>
<summary> 
Voici la preuve que le tunnel de la simulation sur GNS3 fonctionne. 

Nous arrivons à pinguer le client du site B depuis le client du site A.
</summary>

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/92320485/ec5ebfab-5fd9-42a1-a710-3e933aba7dd9)

</details>
