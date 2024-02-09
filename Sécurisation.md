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

### Config PfSense XML

<details>
<summary> 
Vous trouverez ci-dessous la configuration sous format XML de notre firewall.
</summary> 

```
<?xml version="1.0"?>
<pfsense>
	<version>23.3</version>
	<lastchange></lastchange>
	<system>
		<optimization>normal</optimization>
		<hostname>pfSense</hostname>
		<domain>bolt.mom</domain>
		<group>
			<name>all</name>
			<description><![CDATA[All Users]]></description>
			<scope>system</scope>
			<gid>1998</gid>
		</group>
		<group>
			<name>admins</name>
			<description><![CDATA[System Administrators]]></description>
			<scope>system</scope>
			<gid>1999</gid>
			<member>0</member>
			<priv>page-all</priv>
		</group>
		<user>
			<scope>user</scope>
			<descr></descr>
			<name>Anthony</name>
			<expires></expires>
			<dashboardcolumns>2</dashboardcolumns>
			<authorizedkeys></authorizedkeys>
			<ipsecpsk></ipsecpsk>
			<webguicss>pfSense.css</webguicss>
			<uid>2001</uid>
			<cert>65c24156ef558</cert>
			<bcrypt-hash>$2y$10$JiTHNi2s/ZUm/9fnEauXuej/34fQD0Vs470koarki.FOz3WSiKFp6</bcrypt-hash>
		</user>
		<user>
			<scope>user</scope>
			<bcrypt-hash>$2y$10$kwVkVE/95ZX4OtZEE/Jbz.c1I2EWFMXEuIvNjcmTNqbbhVDqDLz2u</bcrypt-hash>
			<descr><![CDATA[Moi]]></descr>
			<name>HE202122</name>
			<expires></expires>
			<dashboardcolumns>2</dashboardcolumns>
			<authorizedkeys></authorizedkeys>
			<ipsecpsk></ipsecpsk>
			<webguicss>pfSense.css</webguicss>
			<uid>2002</uid>
			<cert>65c24156ef558</cert>
		</user>
		<user>
			<name>admin</name>
			<descr><![CDATA[System Administrator]]></descr>
			<scope>system</scope>
			<groupname>admins</groupname>
			<uid>0</uid>
			<priv>user-shell-access</priv>
			<expires></expires>
			<dashboardcolumns>2</dashboardcolumns>
			<authorizedkeys></authorizedkeys>
			<ipsecpsk></ipsecpsk>
			<webguicss>pfSense.css</webguicss>
			<bcrypt-hash>$2y$10$3VHjZVoPKr1Vhp.ZDchbAufFz1Nkje0p0ybaTvd9Dvd4vfkwLpDw.</bcrypt-hash>
		</user>
		<nextuid>2003</nextuid>
		<nextgid>2000</nextgid>
		<timeservers>2.pfsense.pool.ntp.org</timeservers>
		<webgui>
			<protocol>http</protocol>
			<loginautocomplete></loginautocomplete>
			<ssl-certref>65c2300db7e0a</ssl-certref>
			<dashboardcolumns>2</dashboardcolumns>
			<althostnames></althostnames>
			<webguicss>pfSense.css</webguicss>
			<logincss>1e3f75;</logincss>
		</webgui>
		<disablenatreflection>yes</disablenatreflection>
		<disablesegmentationoffloading></disablesegmentationoffloading>
		<disablelargereceiveoffloading></disablelargereceiveoffloading>
		<ipv6allow></ipv6allow>
		<maximumtableentries>400000</maximumtableentries>
		<powerd_ac_mode>hadp</powerd_ac_mode>
		<powerd_battery_mode>hadp</powerd_battery_mode>
		<powerd_normal_mode>hadp</powerd_normal_mode>
		<bogons>
			<interval>monthly</interval>
		</bogons>
		<hn_altq_enable></hn_altq_enable>
		<already_run_config_upgrade></already_run_config_upgrade>
		<ssh></ssh>
		<timezone>Etc/UTC</timezone>
		<language>en_US</language>
		<dnsserver>1.1.1.1</dnsserver>
		<dnsallowoverride></dnsallowoverride>
	</system>
	<interfaces>
		<wan>
			<enable></enable>
			<if>vtnet0</if>
			<descr><![CDATA[WAN]]></descr>
			<spoofmac></spoofmac>
			<ipaddr>192.168.4.1</ipaddr>
			<subnet>24</subnet>
			<gateway></gateway>
			<ipaddrv6></ipaddrv6>
			<subnetv6></subnetv6>
			<gatewayv6></gatewayv6>
		</wan>
		<lan>
			<if>vtnet2</if>
			<enable></enable>
			<descr><![CDATA[LAN]]></descr>
			<ipaddr>192.168.11.254</ipaddr>
			<subnet>24</subnet>
			<spoofmac></spoofmac>
		</lan>
		<opt1>
			<descr><![CDATA[DMZ]]></descr>
			<if>vtnet1</if>
			<enable></enable>
			<ipaddr>192.168.5.254</ipaddr>
			<subnet>24</subnet>
			<spoofmac></spoofmac>
		</opt1>
		<opt2>
			<descr><![CDATA[SERVER]]></descr>
			<if>vtnet3</if>
			<enable></enable>
			<spoofmac></spoofmac>
			<ipaddr>192.168.2.254</ipaddr>
			<subnet>24</subnet>
		</opt2>
	</interfaces>
	<staticroutes></staticroutes>
	<dhcpd></dhcpd>
	<dhcpdv6></dhcpdv6>
	<snmpd>
		<syslocation></syslocation>
		<syscontact></syscontact>
		<rocommunity>public</rocommunity>
	</snmpd>
	<diag>
		<ipv6nat>
			<ipaddr></ipaddr>
		</ipv6nat>
	</diag>
	<syslog>
		<filterdescriptions>1</filterdescriptions>
		<nentries>500</nentries>
		<logcompressiontype>none</logcompressiontype>
		<format>rfc3164</format>
		<rotatecount></rotatecount>
		<remoteserver>192.168.2.4:514</remoteserver>
		<remoteserver2></remoteserver2>
		<remoteserver3></remoteserver3>
		<sourceip></sourceip>
		<ipproto>ipv4</ipproto>
		<logall></logall>
		<logconfigchanges>enabled</logconfigchanges>
		<enable></enable>
	</syslog>
	<filter>
		<rule>
			<id></id>
			<tracker>1707304242</tracker>
			<type>block</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<log></log>
			<descr></descr>
			<created>
				<time>1707304242</time>
				<username><![CDATA[admin@10.0.0.133 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707466992</time>
				<username><![CDATA[admin@192.168.6.38 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707323137</tracker>
			<type>block</type>
			<interface>wan</interface>
			<ipprotocol>inet6</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<log></log>
			<descr></descr>
			<created>
				<time>1707323137</time>
				<username><![CDATA[admin@192.168.6.26 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707388453</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707309730</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>icmp</protocol>
			<icmptype>any</icmptype>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<updated>
				<time>1707309730</time>
				<username><![CDATA[admin@192.168.4.100 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707309730</time>
				<username><![CDATA[admin@192.168.4.100 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707232796</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<network>wanip</network>
				<port>1194</port>
			</destination>
			<descr><![CDATA[Allow OpenVPN]]></descr>
			<updated>
				<time>1707232796</time>
				<username><![CDATA[admin@10.0.0.137 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707232796</time>
				<username><![CDATA[admin@10.0.0.137 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707408846</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<address>192.168.4.1</address>
				<port>53</port>
			</destination>
			<descr><![CDATA[Public vers DNS Public]]></descr>
			<created>
				<time>1707408846</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707409937</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707301915</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<address>192.168.5.1</address>
				<port>80</port>
			</destination>
			<log></log>
			<descr><![CDATA[Public vers DMZ]]></descr>
			<created>
				<time>1707301915</time>
				<username><![CDATA[admin@10.0.0.128 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707466979</time>
				<username><![CDATA[admin@192.168.6.38 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707301942</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>wanip</network>
			</source>
			<destination>
				<address>192.168.5.1</address>
				<port>443</port>
			</destination>
			<log></log>
			<descr><![CDATA[Public vers DMZ]]></descr>
			<created>
				<time>1707301942</time>
				<username><![CDATA[admin@10.0.0.128 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707466879</time>
				<username><![CDATA[admin@192.168.6.38 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<type>pass</type>
			<ipprotocol>inet</ipprotocol>
			<descr><![CDATA[Default allow LAN to any rule]]></descr>
			<interface>lan</interface>
			<tracker>0100000101</tracker>
			<source>
				<network>lan</network>
			</source>
			<destination>
				<any></any>
			</destination>
		</rule>
		<rule>
			<type>pass</type>
			<ipprotocol>inet6</ipprotocol>
			<descr><![CDATA[Default allow LAN IPv6 to any rule]]></descr>
			<interface>lan</interface>
			<tracker>0100000102</tracker>
			<source>
				<network>lan</network>
			</source>
			<destination>
				<any></any>
			</destination>
		</rule>
		<rule>
			<id></id>
			<tracker>1707408448</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>49</port>
			</destination>
			<descr><![CDATA[AD: 	TACACS Login Host Protocol]]></descr>
			<updated>
				<time>1707408448</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707408448</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707388438</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>53</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : DNS]]></descr>
			<created>
				<time>1707388438</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390523</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707401870</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>67-68</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD: DHCP ports]]></descr>
			<updated>
				<time>1707401870</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707401870</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707391327</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>80</port>
			</destination>
			<descr><![CDATA[HTTP]]></descr>
			<updated>
				<time>1707391327</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707391327</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707387864</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>88</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Kerberos]]></descr>
			<created>
				<time>1707387864</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390422</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707402684</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>123</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD: NTP]]></descr>
			<created>
				<time>1707402684</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707402700</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707422012</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>135</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Port RPC (appel proc&eacute;dures &agrave; distance &amp; exchange)]]></descr>
			<updated>
				<time>1707422012</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707422012</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707387085</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>137-139</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : NETBIOS pour File &amp; Print Sharing Windows]]></descr>
			<created>
				<time>1707387085</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390242</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707388262</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>155</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : NetScaler pour Auth et Privil&egrave;ges]]></descr>
			<created>
				<time>1707388262</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707408227</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707387786</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>389</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Protocole Internet utilis&eacute; par AD]]></descr>
			<created>
				<time>1707387786</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707464937</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707388536</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>443</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : HTTPS]]></descr>
			<created>
				<time>1707388536</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390550</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707387516</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>445</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Acc&egrave;s direct au r&eacute;seau MS TCP-IP]]></descr>
			<created>
				<time>1707387516</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390320</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707388133</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>464</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Kerberos V5]]></descr>
			<created>
				<time>1707388133</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390464</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707387661</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>636</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Acc&egrave;s L&eacute;ger sur TLS/SSL]]></descr>
			<created>
				<time>1707387661</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390350</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707408493</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>49</port>
			</destination>
			<descr><![CDATA[AD: 	TACACS Login Host Protocol]]></descr>
			<updated>
				<time>1707408493</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707408493</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390878</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>53</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : DNS]]></descr>
			<created>
				<time>1707388438</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707391036</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707401905</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>67-68</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD: DHCP ports]]></descr>
			<updated>
				<time>1707401905</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707401905</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707391394</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>80</port>
			</destination>
			<descr><![CDATA[HTTP]]></descr>
			<created>
				<time>1707391394</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707391419</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390875</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>88</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Kerberos]]></descr>
			<created>
				<time>1707387864</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707391004</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707402772</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>123</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD: NTP]]></descr>
			<updated>
				<time>1707402772</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707402772</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390871</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>135</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Port RPC (appel proc&eacute;dures &agrave; distance &amp; exchange)]]></descr>
			<created>
				<time>1707387304</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390958</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390870</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>137-139</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : NETBIOS pour File &amp; Print Sharing Windows]]></descr>
			<created>
				<time>1707387085</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390893</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707408240</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>155</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : NetScaler pour Auth et Privil&egrave;ges]]></descr>
			<updated>
				<time>1707408240</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707408240</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390874</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>389</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Protocole Internet utilis&eacute; par AD]]></descr>
			<created>
				<time>1707387786</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390995</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390879</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>443</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : HTTPS]]></descr>
			<created>
				<time>1707388536</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707391045</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390872</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>445</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Acc&egrave;s direct au r&eacute;seau MS TCP-IP]]></descr>
			<created>
				<time>1707387516</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390971</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390876</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>464</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Kerberos V5]]></descr>
			<created>
				<time>1707388133</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707391014</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390873</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>636</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Acc&egrave;s L&eacute;ger sur TLS/SSL]]></descr>
			<created>
				<time>1707387661</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390981</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707409792</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.0</address>
				<port>80</port>
			</destination>
			<descr><![CDATA[Autorisation au LAN site A &agrave; joindre le VLAN serveur du site B en HTTP]]></descr>
			<created>
				<time>1707409792</time>
				<username><![CDATA[admin@192.168.6.26 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707425118</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707409338</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>AD</address>
			</source>
			<destination>
				<address>10.0.0.0</address>
				<port>88</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation pour l&#039;AD &agrave; joindre le LAN du site A]]></descr>
			<created>
				<time>1707409338</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707422381</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707410070</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.0</address>
				<port>123</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation du LAN du site B &agrave; joindre le Vlan_Server du site A]]></descr>
			<created>
				<time>1707410070</time>
				<username><![CDATA[admin@192.168.6.26 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707422498</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707422147</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>135</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation du LAN du site B &agrave; se connecter &agrave; l&#039;AD du site A sur le port 135]]></descr>
			<created>
				<time>1707422147</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707465090</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707422739</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>137-139</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation du LAN du site A &agrave; joindre l&#039;AD au niveau du NETBIOS pour File &amp; Print Sharing Windows]]></descr>
			<updated>
				<time>1707422739</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707422739</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707422941</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>389</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation du VLAN su site A &agrave; joindre l&#039;AD du site B pour ce qui est du protocole Internet utilis&eacute; par AD]]></descr>
			<created>
				<time>1707422941</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707465102</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707423052</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>443</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation du LAN du site A &agrave; joindre l&#039;AD du site B en HTTPS]]></descr>
			<updated>
				<time>1707423052</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707423052</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707423464</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>445</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation du LAN du site A &agrave;. acc&eacute;der &agrave; l&#039;AD du site B concernant l&#039;acc&egrave;s direct au r&eacute;seau MS TCP-IP]]></descr>
			<updated>
				<time>1707423464</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707423464</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707424177</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>464</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation du LAN du site A &agrave; joindre l&#039;AD du site B sur le port de Kerberos V5]]></descr>
			<updated>
				<time>1707424177</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707424177</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707424527</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>636</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation au LAN du site A &agrave; joindre l&#039;AD sur le port LDAP 636 afin de permettre s&eacute;curiser les communications entre les clients LDAP su site A et l&#039;AD en chiffrant la session avec SSL]]></descr>
			<created>
				<time>1707424527</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707425294</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707464662</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>49</port>
			</destination>
			<descr><![CDATA[Autorisation au LAN du site B &agrave; joindre l&#039;AD du site A concernent le TACACS Login Host Protocol]]></descr>
			<updated>
				<time>1707464662</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707464662</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707464817</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>155</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation au LAN du site B &agrave; joindre le L&#039;AD du site A sur le port 155 concernent le NetScaler pour Auth et Privil&egrave;ges]]></descr>
			<updated>
				<time>1707464817</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707464817</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707383998</tracker>
			<type>pass</type>
			<interface>openvpn</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>icmp</protocol>
			<icmptype>any</icmptype>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<updated>
				<time>1707383998</time>
				<username><![CDATA[admin@192.168.4.100 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707383998</time>
				<username><![CDATA[admin@192.168.4.100 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707316638</tracker>
			<type>pass</type>
			<interface>openvpn</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<updated>
				<time>1707316638</time>
				<username><![CDATA[admin@192.168.4.100 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707316638</time>
				<username><![CDATA[admin@192.168.4.100 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707232733</tracker>
			<type>pass</type>
			<interface>openvpn</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<address>192.168.6.0/24</address>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[Allow OpenVPN]]></descr>
			<updated>
				<time>1707232733</time>
				<username><![CDATA[admin@10.0.0.137 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707232733</time>
				<username><![CDATA[admin@10.0.0.137 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707391297</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<updated>
				<time>1707391297</time>
				<username><![CDATA[admin@192.168.6.38 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707391297</time>
				<username><![CDATA[admin@192.168.6.38 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707406552</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>192.168.5.2</address>
			</source>
			<destination>
				<address>192.168.2.3</address>
				<port>5432</port>
			</destination>
			<log></log>
			<descr><![CDATA[Web vers DB]]></descr>
			<created>
				<time>1707406552</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707406691</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707407224</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>192.168.5.1</address>
			</source>
			<destination>
				<address>192.168.2.2</address>
				<port>514</port>
			</destination>
			<descr><![CDATA[Nginx vers monitoring]]></descr>
			<updated>
				<time>1707407224</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707407224</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707407235</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>192.168.5.2</address>
			</source>
			<destination>
				<address>192.168.2.2</address>
				<port>514</port>
			</destination>
			<descr><![CDATA[Web vers monitoring]]></descr>
			<created>
				<time>1707407235</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707407240</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707406346</tracker>
			<type>pass</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<updated>
				<time>1707406346</time>
				<username><![CDATA[admin@192.168.6.38 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707406346</time>
				<username><![CDATA[admin@192.168.6.38 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707420616</tracker>
			<type>pass</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>icmp</protocol>
			<icmptype>any</icmptype>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<updated>
				<time>1707420616</time>
				<username><![CDATA[admin@192.168.6.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707420616</time>
				<username><![CDATA[admin@192.168.6.10 (Local Database)]]></username>
			</created>
		</rule>
		<separator>
			<openvpn></openvpn>
			<wan>
				<sep0>
					<row>fr0</row>
					<text><![CDATA[BLOCK ANY]]></text>
					<color>bg-danger</color>
					<if>wan</if>
				</sep0>
				<sep1>
					<row>fr2</row>
					<text><![CDATA[OpenVPN]]></text>
					<color>bg-info</color>
					<if>wan</if>
				</sep1>
				<sep2>
					<row>fr4</row>
					<text><![CDATA[ALLOWED SERVICES]]></text>
					<color>bg-success</color>
					<if>wan</if>
				</sep2>
			</wan>
			<opt2></opt2>
			<lan>
				<sep0>
					<row>fr0</row>
					<text><![CDATA[Deny ]]></text>
					<color>bg-danger</color>
					<if>lan</if>
				</sep0>
				<sep1>
					<row>fr2</row>
					<text><![CDATA[Permit]]></text>
					<color>bg-success</color>
					<if>lan</if>
				</sep1>
				<sep2>
					<row>fr2</row>
					<text><![CDATA[VLAN_LAN]]></text>
					<color>bg-info</color>
					<if>lan</if>
				</sep2>
				<sep3>
					<row>fr16</row>
					<text><![CDATA[VLAN_IT]]></text>
					<color>bg-info</color>
					<if>lan</if>
				</sep3>
				<sep4>
					<row>fr30</row>
					<text><![CDATA[VPN SITE TO SITE]]></text>
					<color>bg-warning</color>
					<if>lan</if>
				</sep4>
			</lan>
			<opt1>
				<sep0>
					<row>fr0</row>
					<text><![CDATA[BLOCK ANY]]></text>
					<color>bg-danger</color>
					<if>opt1</if>
				</sep0>
				<sep1>
					<row>fr1</row>
					<text><![CDATA[PERMIT]]></text>
					<color>bg-success</color>
					<if>opt1</if>
				</sep1>
			</opt1>
			<enc0></enc0>
		</separator>
	</filter>
	<ipsec>
		<client></client>
		<phase1>
			<ikeid>1</ikeid>
			<iketype>ikev2</iketype>
			<interface>wan</interface>
			<remote-gateway>193.190.65.85</remote-gateway>
			<protocol>inet</protocol>
			<myid_type>myaddress</myid_type>
			<myid_data></myid_data>
			<peerid_type>peeraddress</peerid_type>
			<peerid_data></peerid_data>
			<encryption>
				<item>
					<encryption-algorithm>
						<name>aes256gcm</name>
						<keylen>128</keylen>
					</encryption-algorithm>
					<hash-algorithm>sha256</hash-algorithm>
					<prf-algorithm>sha256</prf-algorithm>
					<dhgroup>14</dhgroup>
				</item>
			</encryption>
			<lifetime>28800</lifetime>
			<rekey_time></rekey_time>
			<reauth_time></reauth_time>
			<rand_time></rand_time>
			<pre-shared-key>f94fcc306ea4e990a05cf8ec9ed4db6c29c3976184de6cb2b0ddce25</pre-shared-key>
			<private-key></private-key>
			<certref></certref>
			<pkcs11certref></pkcs11certref>
			<pkcs11pin></pkcs11pin>
			<caref></caref>
			<authentication_method>pre_shared_key</authentication_method>
			<descr><![CDATA[tunnel site B]]></descr>
			<nat_traversal>on</nat_traversal>
			<mobike>off</mobike>
			<startaction></startaction>
			<closeaction></closeaction>
			<dpd_delay>10</dpd_delay>
			<dpd_maxfail>5</dpd_maxfail>
		</phase1>
		<phase2>
			<ikeid>1</ikeid>
			<uniqid>65c4e450e4578</uniqid>
			<mode>tunnel</mode>
			<reqid>1</reqid>
			<localid>
				<type>lan</type>
			</localid>
			<remoteid>
				<type>network</type>
				<address>10.0.0.0</address>
				<netbits>24</netbits>
			</remoteid>
			<protocol>esp</protocol>
			<encryption-algorithm-option>
				<name>aes256gcm</name>
				<keylen>128</keylen>
			</encryption-algorithm-option>
			<pfsgroup>14</pfsgroup>
			<lifetime>3600</lifetime>
			<rekey_time></rekey_time>
			<rand_time></rand_time>
			<pinghost></pinghost>
			<keepalive>disabled</keepalive>
			<descr><![CDATA[P2-LAN du site A]]></descr>
		</phase2>
		<phase2>
			<ikeid>1</ikeid>
			<uniqid>65c4e7dda09be</uniqid>
			<mode>tunnel</mode>
			<reqid>2</reqid>
			<localid>
				<type>network</type>
				<address>192.168.2.0</address>
				<netbits>24</netbits>
			</localid>
			<remoteid>
				<type>network</type>
				<address>10.1.0.0</address>
				<netbits>24</netbits>
			</remoteid>
			<protocol>esp</protocol>
			<encryption-algorithm-option>
				<name>aes256gcm</name>
				<keylen>128</keylen>
			</encryption-algorithm-option>
			<pfsgroup>14</pfsgroup>
			<lifetime>3600</lifetime>
			<rekey_time></rekey_time>
			<rand_time></rand_time>
			<pinghost></pinghost>
			<keepalive>disabled</keepalive>
			<descr><![CDATA[P2-VLAN-SERVEUR site B]]></descr>
		</phase2>
	</ipsec>
	<aliases>
		<alias>
			<name>AD</name>
			<type>host</type>
			<address>192.168.2.1</address>
			<descr><![CDATA[AD quoi]]></descr>
			<detail><![CDATA[Entry added Thu, 08 Feb 2024 10:07:19 +0000]]></detail>
		</alias>
		<alias>
			<name>VLAN_LAN</name>
			<type>network</type>
			<address>192.168.1.0/24</address>
			<descr></descr>
			<detail><![CDATA[Entry added Thu, 08 Feb 2024 10:27:51 +0000]]></detail>
		</alias>
		<alias>
			<name>VLAN_IT</name>
			<type>network</type>
			<address>192.168.3.0/24</address>
			<descr></descr>
			<detail><![CDATA[Entry added Thu, 08 Feb 2024 11:02:02 +0000]]></detail>
		</alias>
	</aliases>
	<proxyarp></proxyarp>
	<cron>
		<item>
			<minute>*/1</minute>
			<hour>*</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/sbin/newsyslog</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>3</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/etc/rc.periodic daily</command>
		</item>
		<item>
			<minute>15</minute>
			<hour>4</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>6</wday>
			<who>root</who>
			<command>/etc/rc.periodic weekly</command>
		</item>
		<item>
			<minute>30</minute>
			<hour>5</hour>
			<mday>1</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/etc/rc.periodic monthly</command>
		</item>
		<item>
			<minute>1,31</minute>
			<hour>0-5</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 adjkerntz -a</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>3</hour>
			<mday>1</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_bogons.sh</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>1</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.dyndns.update</command>
		</item>
		<item>
			<minute>*/60</minute>
			<hour>*</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /usr/local/sbin/expiretable -v -t 3600 virusprot</command>
		</item>
		<item>
			<minute>30</minute>
			<hour>12</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_urltables</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>0</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_pkg_metadata</command>
		</item>
	</cron>
	<wol></wol>
	<rrd>
		<enable></enable>
	</rrd>
	<widgets>
		<sequence>system_information:col1:open:0,disks:col1:open:0,interfaces:col2:open:0,openvpn:col2:open:0</sequence>
		<period>10</period>
	</widgets>
	<openvpn>
		<openvpn-server>
			<vpnid>1</vpnid>
			<mode>server_tls_user</mode>
			<authmode>Local Database</authmode>
			<protocol>UDP4</protocol>
			<dev_mode>tun</dev_mode>
			<interface>wan</interface>
			<ipaddr></ipaddr>
			<local_port>1194</local_port>
			<description><![CDATA[Server VPN]]></description>
			<custom_options></custom_options>
			<tls>Iw0KIyAyMDQ4IGJpdCBPcGVuVlBOIHN0YXRpYyBrZXkNCiMNCi0tLS0tQkVHSU4gT3BlblZQTiBTdGF0aWMga2V5IFYxLS0tLS0NCmQzMjlmNmMxMDUyNDIxN2ZiNGRmYmEyMTNjN2RhODdiDQo4NTBiNGY2MmNjMjllZTA4MjJmYTg5MTU1MzM1NmM1OQ0KYzBkMmE4MmUwMjJmMGVjYjIyNDVjMTM0NWQzNmNmZDkNCjE0YWRhOTAzNWVkZWRiM2I3YjkzNzgyZGQ4NzcwOTc1DQo5OThjMmM1N2I3NjkyZmYwYjQ5YWVkNTU3ODZjMDlmMA0KNGFiNzMyOTc5MDYxZTNhZGZmODhiOWZlYjZlM2UwNTUNCmY3MzE3ZDRiNDBkNTY2YTM1MDM3OGI4ZDUxYjBmYTg3DQowNzk3ZDllNDJmNmRlMGI3N2Q3ZWJiNTEzNzAzYTAwNg0KZDI2MTM0Yzg3MjBkMTEyNmUwZjU0YWUzOGI2NjI0NjENCjM0NjNmNTJkY2U1NzI2YmQ0MjQ1YmQwYWE1YmYyMTIwDQo0YzIzNGVhNzM5OGMyMzU4NzA2MWFjY2VhZjRkMDE4MA0KYjI3Yjg5YjMxYTNjZWZjNmY3YTE4N2Y5MGEyN2I0ZDkNCmY2MTA3MDEwMTM3ZWQzYjczZWY1ZDVmYjI3Y2E1ZjViDQpjNDJlYTQ3YzkyZWNlMDAyNTE3NjJhOGViMWY3Y2UzYQ0KZTQ4ZDZkMGEyMjAzN2MxYmY3MWVmYWUzOTc3MzJkMDgNCjM1OGFkZWEwNzY3NmZjMzgwMTAxMjliZjU4ODE2NTM3DQotLS0tLUVORCBPcGVuVlBOIFN0YXRpYyBrZXkgVjEtLS0tLQ0K</tls>
			<tls_type>auth</tls_type>
			<tlsauth_keydir>default</tlsauth_keydir>
			<caref>65c240054696a</caref>
			<crlref></crlref>
			<ocspurl></ocspurl>
			<certref>65c2406e56851</certref>
			<dh_length>4096</dh_length>
			<ecdh_curve>none</ecdh_curve>
			<cert_depth>1</cert_depth>
			<strictusercn></strictusercn>
			<remote_cert_tls></remote_cert_tls>
			<data_ciphers_fallback>AES-256-CBC</data_ciphers_fallback>
			<digest>SHA512</digest>
			<engine>none</engine>
			<tunnel_network>192.168.6.0/24</tunnel_network>
			<tunnel_networkv6></tunnel_networkv6>
			<remote_network></remote_network>
			<remote_networkv6></remote_networkv6>
			<gwredir></gwredir>
			<gwredir6></gwredir6>
			<local_network>192.168.4.0/24,192.168.2.0/24,192.168.5.0/24</local_network>
			<local_networkv6></local_networkv6>
			<maxclients></maxclients>
			<connlimit></connlimit>
			<allow_compression>no</allow_compression>
			<compression></compression>
			<compression_push></compression_push>
			<passtos></passtos>
			<client2client></client2client>
			<dynamic_ip>yes</dynamic_ip>
			<topology>net30</topology>
			<serverbridge_dhcp></serverbridge_dhcp>
			<serverbridge_interface>none</serverbridge_interface>
			<serverbridge_routegateway></serverbridge_routegateway>
			<serverbridge_dhcp_start></serverbridge_dhcp_start>
			<serverbridge_dhcp_end></serverbridge_dhcp_end>
			<username_as_common_name><![CDATA[disabled]]></username_as_common_name>
			<udp_fast_io>yes</udp_fast_io>
			<exit_notify>none</exit_notify>
			<sndrcvbuf></sndrcvbuf>
			<netbios_enable></netbios_enable>
			<netbios_ntype>0</netbios_ntype>
			<netbios_scope></netbios_scope>
			<create_gw>v4only</create_gw>
			<verbosity_level>1</verbosity_level>
			<duplicate_cn></duplicate_cn>
			<data_ciphers>AES-256-GCM,AES-128-GCM,CHACHA20-POLY1305</data_ciphers>
			<ping_method>keepalive</ping_method>
			<keepalive_interval>10</keepalive_interval>
			<keepalive_timeout>60</keepalive_timeout>
			<ping_seconds>10</ping_seconds>
			<ping_push></ping_push>
			<ping_action>ping_restart</ping_action>
			<ping_action_seconds>60</ping_action_seconds>
			<ping_action_push></ping_action_push>
			<inactive_seconds>300</inactive_seconds>
		</openvpn-server>
	</openvpn>
	<dnshaper>
	</dnshaper>
	<unbound>
		<enable></enable>
		<dnssec></dnssec>
		<active_interface></active_interface>
		<outgoing_interface></outgoing_interface>
		<custom_options></custom_options>
		<hideidentity></hideidentity>
		<hideversion></hideversion>
		<dnssecstripped></dnssecstripped>
		<hosts>
			<host>www</host>
			<domain>bolt.mom</domain>
			<ip>193.190.65.86</ip>
			<descr><![CDATA[proxy record]]></descr>
			<aliases></aliases>
		</hosts>
	</unbound>
	<vlans>
		<vlan>
			<if>vtnet1</if>
			<tag>1</tag>
			<vlanif>vtnet1.1</vlanif>
		</vlan>
	</vlans>
	<qinqs></qinqs>
	<revision>
		<time>1707466992</time>
		<description><![CDATA[admin@192.168.6.38 (Local Database): Firewall: Rules - saved/edited a firewall rule.]]></description>
		<username><![CDATA[admin@192.168.6.38 (Local Database)]]></username>
	</revision>
	<gateways>
		<gateway_item>
			<interface>wan</interface>
			<gateway>192.168.4.254</gateway>
			<name>WANGW</name>
			<weight>1</weight>
			<ipprotocol>inet</ipprotocol>
			<descr><![CDATA[Interface wan Gateway]]></descr>
			<gw_down_kill_states></gw_down_kill_states>
		</gateway_item>
		<defaultgw4>WANGW</defaultgw4>
		<defaultgw6></defaultgw6>
	</gateways>
	<captiveportal></captiveportal>
	<dnsmasq></dnsmasq>
	<ntpd>
		<gps></gps>
	</ntpd>
	<cert>
		<refid>65c2300db7e0a</refid>
		<descr><![CDATA[GUI default (65c2300db7e0a)]]></descr>
		<type>server</type>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUViekNDQTFlZ0F3SUJBZ0lJYWNjT3pxdjV2OU13RFFZSktvWklodmNOQVFFTEJRQXdWakUwTURJR0ExVUUKQ2hNcmNHWlRaVzV6WlNCSFZVa2daR1ZtWVhWc2RDQlRaV3htTFZOcFoyNWxaQ0JEWlhKMGFXWnBZMkYwWlRFZQpNQndHQTFVRUF4TVZjR1pUWlc1elpTMDJOV015TXpBd1pHSTNaVEJoTUI0WERUSTBNREl3TmpFek1URTBNbG9YCkRUSTFNRE14TURFek1URTBNbG93VmpFME1ESUdBMVVFQ2hNcmNHWlRaVzV6WlNCSFZVa2daR1ZtWVhWc2RDQlQKWld4bUxWTnBaMjVsWkNCRFpYSjBhV1pwWTJGMFpURWVNQndHQTFVRUF4TVZjR1pUWlc1elpTMDJOV015TXpBdwpaR0kzWlRCaE1JSUJJakFOQmdrcWhraUc5dzBCQVFFRkFBT0NBUThBTUlJQkNnS0NBUUVBNWZ3d0FKdk1NendsCll5L2dQbi9lRjNTYmw4M1V4UEJZcnh4TVNaS2FtL0JmdDIrM3VUOGZ4bXRNQlpZeHluNVZ4b3pIZkZzYjYzTUgKTHBJWnNsVFl3bFVFSmk5dHRMcGNpeUNEbC9vZ0dmcEV4U0VPVXozVTM2OVovQ2E5MjJSR0tuakN0aEZvclhvbAp1L1BrS3VENnR4SXdmbVdjeWE5WjBIdmVBWWpVVklDQmJhVDdWaHhYOCtSWHk4Wi91WGZpUVRUdGNsWVp5YlQrClduRmN4MGN0TGk5cGI4OHFpc0t3U1FnQk90SENNZ3dzMTlQSDJSekcxQkZoN29mdVdaekJaZjk0d1VvUVBVZlAKOFB2Z1did0NRV0lxV0YyNlpIODBnVjdxQmxCTUU3eEdYQlE5VitDNnJpUFZnTFY1dktkVi82Z3JRM3FFQ2VKbwp4OTFLcVF2VDB3SURBUUFCbzRJQlB6Q0NBVHN3Q1FZRFZSMFRCQUl3QURBUkJnbGdoa2dCaHZoQ0FRRUVCQU1DCkJrQXdDd1lEVlIwUEJBUURBZ1dnTURNR0NXQ0dTQUdHK0VJQkRRUW1GaVJQY0dWdVUxTk1JRWRsYm1WeVlYUmwKWkNCVFpYSjJaWElnUTJWeWRHbG1hV05oZEdVd0hRWURWUjBPQkJZRUZDcFEweklSeVpET0hEZkNmYW5yWmIvegppdmFxTUc4R0ExVWRJd1JvTUdhaFdxUllNRll4TkRBeUJnTlZCQW9USzNCbVUyVnVjMlVnUjFWSklHUmxabUYxCmJIUWdVMlZzWmkxVGFXZHVaV1FnUTJWeWRHbG1hV05oZEdVeEhqQWNCZ05WQkFNVEZYQm1VMlZ1YzJVdE5qVmoKTWpNd01HUmlOMlV3WVlJSWFjY096cXY1djlNd0p3WURWUjBsQkNBd0hnWUlLd1lCQlFVSEF3RUdDQ3NHQVFVRgpCd01DQmdnckJnRUZCUWdDQWpBZ0JnTlZIUkVFR1RBWGdoVndabE5sYm5ObExUWTFZekl6TURCa1lqZGxNR0V3CkRRWUpLb1pJaHZjTkFRRUxCUUFEZ2dFQkFIS3gvUHh5NkFjQ2pHTkVXYVVGR0JuZFhDOWRoSUVObVJSNGh0K1EKSlBBSmRxamVGbmF3R3dUUHpVQ0RnS3RSWTJOMkxORDhmU2ZSdU1PWk5LamFwY0FUcDZnOXZIZmRMb0d4MVJoQgpBN1BublBMNkh3SDVvcXZtMWZFNFRtMmtXaGVaL3g0ZjVDM1k3a3F5WnViNVU3T2dGdmplN3lhc1hHamVLVlhGCmowckZ0cmVCSVlZRXJWeE51V3hEWkdDT3k4a3dJMDl2N09Wam1NTnlZdWhnREd0a0dNM3FzREdJakVuNXp5UEUKRG0yL1k2ZDJtU0pCS2FpYWIxZEtpNnRpMzlKc3VzUHdXcU1aMW9UNmk2S3dIV2wyMUdvSlVtTXUxVkpqV25vUgpLZEFjT21obHhQa1p3WE00b1Y1N2pGYXAxeGtmM0RxVm0wMjZ3emtSaDNlSmJsZz0KLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQo=</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCk1JSUV2QUlCQURBTkJna3Foa2lHOXcwQkFRRUZBQVNDQktZd2dnU2lBZ0VBQW9JQkFRRGwvREFBbTh3elBDVmoKTCtBK2Y5NFhkSnVYemRURThGaXZIRXhKa3BxYjhGKzNiN2U1UHgvR2Ewd0ZsakhLZmxYR2pNZDhXeHZyY3djdQpraG15Vk5qQ1ZRUW1MMjIwdWx5TElJT1graUFaK2tURklRNVRQZFRmcjFuOEpyM2JaRVlxZU1LMkVXaXRlaVc3CjgrUXE0UHEzRWpCK1paekpyMW5RZTk0QmlOUlVnSUZ0cFB0V0hGZno1RmZMeG4rNWQrSkJOTzF5VmhuSnRQNWEKY1Z6SFJ5MHVMMmx2enlxS3dyQkpDQUU2MGNJeURDelgwOGZaSE1iVUVXSHVoKzVabk1GbC8zakJTaEE5UjgvdworK0JadkFKQllpcFlYYnBrZnpTQlh1b0dVRXdUdkVaY0ZEMVg0THF1STlXQXRYbThwMVgvcUN0RGVvUUo0bWpICjNVcXBDOVBUQWdNQkFBRUNnZ0VBSTV0RVNVdlZ0UmI2U04xNEwrVDNHeFdNSTFnVU9YdG1sNUhmZzhLRldtQkEKU1hPcjg2dkF2U1VPaTR6aDM1Sm9zRWxLZDBmWnpqMnNYbnJ6TElkeldiNzAyZjZjMHc3SlZpYnVDTUVLYUVzMQppM21mTUtjUmhxSXM0ZHVUcUZ4aGVxRGdzSFNJaXRjdThXY0VxOWpTS0RiU09EZCtLMEdSTzdSNXZpNFRoWk5tCmhGSlpweW5BOVJzTklSSWVoaE9LTFMvNnd5bTZyNFdHYTJyeFJkb3B5ZUhCNkk2RzNMQkFCZXk4M3lvN1FKSXkKZFNGY0YydmhjOXowVkxTbnFucXN1SUxBWmI0TXZDNWpGd1VrbUk5YmVjZXp5MS9aY1NKKzRHMS9ReGhUVGErWApRbHJiSVBUVzNldGErMnpzTkczMk9uL0RPOURzakFoMHA0TTcwTjdUaFFLQmdRRDhzbEF0bEhMWkxzd1YrMlR3CjdOR09zTThncnBhUGdGeHY0YjQxd0hVbEhsdHBKaE0veFd5REpLRkNtNmNRYXFsTGErbmx0bnNVKzFJcjUvSGkKUS9CS3Z3azBCdGhDUnhKcWhXekVQbHptR2pKU1dxYzlFbnRVa25oQ1YxNm5LWlVtS29wcHV4NUJOdlFUZ3Y3bQprMEo0M1d4MXpiQk9qMGl4RWZqT0x3UjIzd0tCZ1FEby9kMzdYMmVkbXQ4YXQyakw2a0dHVW1QYnYzV1JpK2swCktTb2ZHTXgyOHJ5Qkd6eHhVYXBHeFpkMC9VWUNKN3JPeEoyWC9SMWdqNVRJQVMvcStxRjRlZ285bWRLd2t6MUcKR1ZjSVNJajZsOXg3RFpSQnJSa3VkdlYva0pPemtyNnZuZkFTdDk3WnViMFp6NWd1ZTg0SVdyWXZEbER1RUw4UgpBNlNMVHp3RmpRS0JnREw1TlRzOGlyNU10bFpvMDcvVnhaL25BcUV4RnFYejJyR204OXViNndXRnppS3p6NFk1CnFOMzdjWndpRWQwNTV0U1QvQ2FlWE0ycXRMU3VvUmhuWS8xdjg4ZE82aWpVZFY2UGM1VlNqeUxMZmdNbXpqMS8Ka09sS2NuL1BhQVNJV3RITUd3ZWcrMFZrZEcvTEtPZ1NKSUtGQisvcmdma1c1aTd4MVNLaVVXQTVBb0dBYUphRgpUakR1aDE0ZEpwWU1jZlVQUXVlN01jckpVUE9ZVkxUaDFxSEFMdWtaMjI3SmZDam5vZXRTNk01RTNmVE5zOEdvCjZMQlR2cVBWYXM2MW51cXhEeTdoWi9Pa0UyV1ZET0dWSXYvRWxaRVVCUno4WDFyL3djN2V0MHZFTWNqKzFrQzAKb3dKdEJCbVBuSVdHejk3OWh0eUppYWdJaGtWNEw0QU9IZ2NNYjRVQ2dZQUd5WndHaVlONVB6VytxcEZpYmFLVgpwWWp3NWZxd0VoeitOcjRrTEp1SklyWHB1ci9iclgxWTBTZWJnQ0ZmV08wUjYxS1Mzd1hnN2hodGpCTUhOb2ZVCkp0eEp0cWt0Vi8yNktaTVk5alNuYkwvQnJQMWIvU1lMcGNZQ1BlMnBBZ0ZxSFUvWW1yVzRQV3pyOEVQdlp3T2kKTm5pZ1dyKzJ0eHRHUGhobVkybnhKQT09Ci0tLS0tRU5EIFBSSVZBVEUgS0VZLS0tLS0K</prv>
	</cert>
	<cert>
		<refid>65c2406e56851</refid>
		<descr><![CDATA[My OpenVPN Server Certificate]]></descr>
		<type>server</type>
		<caref>65c240054696a</caref>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUV4RENDQTZ5Z0F3SUJBZ0lCQWpBTkJna3Foa2lHOXcwQkFRMEZBREFZTVJZd0ZBWURWUVFERkExTmVWOVAKY0dWdVZsQk9YME5CTUI0WERUSTBNREl3TmpFME1qRXpObG9YRFRJMU1ESXdOVEUwTWpFek5sb3dIREVhTUJnRwpBMVVFQXhRUlRYbGZUM0JsYmxaUVRsOVRaWEoyWlhJd2dnSWlNQTBHQ1NxR1NJYjNEUUVCQVFVQUE0SUNEd0F3CmdnSUtBb0lDQVFDdmlybFo5eU9rckZhRGMyWmNKTTVOenMyb3AxeW1QenhTTjltcW4yNytCUjg1YUhlNit6MEoKb2ppc0dDRCtUaktWVFdvbkVwQlZhWlVxQVZJLzZreFZqdTZWZHVGbTBUVlAvbkNpTU5CK1dCUGhiR2hXelhvbApCZDR4VkVFcDBvRElMTk92a3BTL1FzdGVrTXhkRFZVcE0zVXRWRGovOGljbGxPSytpKzlxZ1hmbWpDNFZXTE1lCnlxczBheVEveDE4WHE2VjY2MFpBSFU4SFhQUWpYc1E1U25jalZoc3JwRWYwU0FPRGJBVS85TmdmNlhEalBhbGoKRWljOXVScXdiK29iaVlZcWVWblJZMG9GV3FmcGxVdFpuK1poNWtMTWZSQ282U2hQc2NOZmlMUUV3Z29jeXREegpGOS9KblZYeVF4UFMyRDdhY3A0bS9xRnFDRjBCaG5sM3VjVDVZb3NDUW9LVHBqa21HQ1VVajhZVzQ2UWpsaHRLCmdwclM0eDBXeDFxelNrMHVCdTFCK2MzL2EwSTNyM2o0a3U1elFkcUFXU0poQ283TWRleXMxdVc4K2dtSnpiTTgKcjBzeGQzRjl4QTRlbHNlVUVRc2xuQTJSL3hmK041eUJzMTZvdWtyNWpneC80amcvR2ZXd2VTMHMxdjUzM0N3KwpRZEFsdm56eXBhTlA2WUw3cFBWN3F3L1JMUWdsVUpVa2VhUS84dUF4M3dZMzdTWVBROCs1bUNtZDVBYlJYcTNLClZtblJsUWJISjlsZ3oxWFdlNFNmZXkzMXBFUE5KZ1hBOC9TdzdKR1RiYjBYVHMrVHZwZW05eWFaY2tKQ0lIWEIKZ2RPWWlNUjhnYjZGMDVIUkR1eWNPcy9JV0RjUWtYSjFjRDBrTE1icHgySlV0d1I0N1g0Rmp3SURBUUFCbzRJQgpFekNDQVE4d0NRWURWUjBUQkFJd0FEQVJCZ2xnaGtnQmh2aENBUUVFQkFNQ0JrQXdDd1lEVlIwUEJBUURBZ1dnCk1ETUdDV0NHU0FHRytFSUJEUVFtRmlSUGNHVnVVMU5NSUVkbGJtVnlZWFJsWkNCVFpYSjJaWElnUTJWeWRHbG0KYVdOaGRHVXdIUVlEVlIwT0JCWUVGSkxrVHMvMGpDcnJxZmRPaFl5YVhjSUwyMWlZTUVjR0ExVWRJd1JBTUQ2QQpGTWlKZDgyeUwvYWhRaWNGNDRxRkhtVy9uaUhEb1J5a0dqQVlNUll3RkFZRFZRUURGQTFOZVY5UGNHVnVWbEJPClgwTkJnZ2hIR0NFaXZPSUtpVEFuQmdOVkhTVUVJREFlQmdnckJnRUZCUWNEQVFZSUt3WUJCUVVIQXdJR0NDc0cKQVFVRkNBSUNNQndHQTFVZEVRUVZNQk9DRVUxNVgwOXdaVzVXVUU1ZlUyVnlkbVZ5TUEwR0NTcUdTSWIzRFFFQgpEUVVBQTRJQkFRQ1VHRlVJMnZuOENWVFdPSmg3ZCtqdkxPV2xwY215bHpRRFBMUVU5RkJjNHdaM3I3NnI1TUhKCnNXVlhidUFxd09ZcjA3WEN2R3RWenhrbmhJc2xhY0RuN1YvanRtdVV0MGhqV0hibkJDOGFZa2h5ZDZ2bkFvWEgKWkg5a3pSQXBkNEdTRURHbzJVOXFSYmRzWS9hVmxuNFhockpyaElZTWhnV1h1VklzVXMyRkdhS2gvYTlFdjRkaApnbEFJdWRMbWhxWTBzOE5CMXBFdzBGN1oxaW5waXNqUnJRZExtMnlkQ3NZZmtTOGRQYlRFN1hMeHdWZUZoQ2VvCndzN0xBY29Gc1RFOURFRUt0dXNiMWk2YVZpQUNySlMwRnNPbkFjYjluTkI1WVI1K2VwdjQ4LzdTZkIvZ2NGcVYKTkRKbStCY052Qks4T0FHMm5yWHcwR1NTVW9FN0pURHkKLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQo=</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCk1JSUpRZ0lCQURBTkJna3Foa2lHOXcwQkFRRUZBQVNDQ1N3d2dna29BZ0VBQW9JQ0FRQ3ZpcmxaOXlPa3JGYUQKYzJaY0pNNU56czJvcDF5bVB6eFNOOW1xbjI3K0JSODVhSGU2K3owSm9qaXNHQ0QrVGpLVlRXb25FcEJWYVpVcQpBVkkvNmt4Vmp1NlZkdUZtMFRWUC9uQ2lNTkIrV0JQaGJHaFd6WG9sQmQ0eFZFRXAwb0RJTE5PdmtwUy9Rc3RlCmtNeGREVlVwTTNVdFZEai84aWNsbE9LK2krOXFnWGZtakM0VldMTWV5cXMwYXlRL3gxOFhxNlY2NjBaQUhVOEgKWFBRalhzUTVTbmNqVmhzcnBFZjBTQU9EYkFVLzlOZ2Y2WERqUGFsakVpYzl1UnF3YitvYmlZWXFlVm5SWTBvRgpXcWZwbFV0Wm4rWmg1a0xNZlJDbzZTaFBzY05maUxRRXdnb2N5dER6RjkvSm5WWHlReFBTMkQ3YWNwNG0vcUZxCkNGMEJobmwzdWNUNVlvc0NRb0tUcGprbUdDVVVqOFlXNDZRamxodEtncHJTNHgwV3gxcXpTazB1QnUxQitjMy8KYTBJM3IzajRrdTV6UWRxQVdTSmhDbzdNZGV5czF1VzgrZ21KemJNOHIwc3hkM0Y5eEE0ZWxzZVVFUXNsbkEyUgoveGYrTjV5QnMxNm91a3I1amd4LzRqZy9HZld3ZVMwczF2NTMzQ3crUWRBbHZuenlwYU5QNllMN3BQVjdxdy9SCkxRZ2xVSlVrZWFRLzh1QXgzd1kzN1NZUFE4KzVtQ21kNUFiUlhxM0tWbW5SbFFiSEo5bGd6MVhXZTRTZmV5MzEKcEVQTkpnWEE4L1N3N0pHVGJiMFhUcytUdnBlbTl5YVpja0pDSUhYQmdkT1lpTVI4Z2I2RjA1SFJEdXljT3MvSQpXRGNRa1hKMWNEMGtMTWJweDJKVXR3UjQ3WDRGandJREFRQUJBb0lDQUQ1emNJQ29zMVlNOTlSWk5GUFl4a3FaCkpjSjRGRGFTN2E5a2JqeE03MHhRM3l4cDFackFjaFVnME4rc3orUVpSdGFtRFh0c0Y4eERQVTJOM2NpZVh0emIKZGxiWFRkWnAzSGtpa01pcTdDbmV4T2ZnVFBpQXJwRklWcVdmRDNYRkRZcnBvNy9sT3FVV3FzcHdZanhDbDRjSwpad2dpM0FwMmlHWE80NklkbjZYNC9JS1pZWFczc2pYa3JXYi9MUXpCcmJ0NmxlczJrNjRRbjBLRDE5bFRpQ1RICnNMM3lEc1dHY3hEZG85NVlDa0FZSitHbWg4SlllQkFtYjY1K1VaZnVvTTkrTEN5bE1vYVROOHpTMVVUOUY2c0IKZjVGWnZXOEptV2syVmVDUVllejFjZkgxWkdxYzN4eDA1R2xTWDdiS0ZWM2dEL0JnY1pKMjZVOFRQWjlpeTRocgo0UXRBMjVOMVl1QUxPa0plUGtzTVUrbTNrVzk4ck5hMUpOZ1YvMS82N0ZGZDY4UWZQZ0IzY2F1S3JxNjdDdWtJCnZudlU5Zk9mUmRLT0NrN2RmTnplUlJVTjU5VEJYd0d3d2kwOHp4VVN5cFNoRjBsc3RPTGhua0JBR2gyWmlWVmEKVjdIK29SeVlPdXNJYU9LMW9yblBHeGU2d0VVOWh2aXRjY2JBN3BDQ2dQdE9zb0JRYWNQSHhhOERZWS9vMmhwRwpxSEwzeWpkVEhEalQ1ZkpxUkFNZmV5WDF2bVNBNlN6Y3NOSzBTRldkTmxNMUV6ZnloS0R4U3RlRElLY3IxTEZ6Cmg0VzJXelpUWkxEY2JZcXhDdG9hYjNvRFFoczdXb3FDdmVWVWNveHlOZWhjVjBiRndPVVF6K3hXZHZqWFg0UFQKaVhyMTZRdDVkYnFlTnlOUmlsTnBBb0lCQVFEeS9INE5MajQ5SlJraHRuVHJLS2pwWHkrZUtkU0NTZXZ5dGtvQQprZTJGcDNNanMzL0dWMUE2SHNLeGUvbUpFdnBybHRQcmkzellabm43QWhNdW90UW5WUEZ2VGRNR3I1UVllWVQrCmdmNWNnN2ZOeE03MnpFOU1xRlJ6ZzdJVC84OVZJRHNBU2owYmlRRFJOeWJtd2xEcTNPcExCZTVlQ0UxU0x6MDcKQzkydXg3b3FiNm5rQmQvY3JEYkJWU2htdktMdGZYb1c3cHZZSms4MTJiQThxODlLdjJHeVdBQkZSRXBPdXpkVwpVVnBKVnU1TElUZG1uNmVWektQYTN4VUZsT2dnRmVld1docGYybnVrQllHTTVXeER0NDRQdmhPSjB0SkJVdkJMCjBSbG1ZeGRFYUQ5UUNiVDVOb0c2Y1BQU3lRbUNKaVQxOXJ1S3R5N0JkMnFpNkZFSkFvSUJBUUM0OFlYYjByZnIKN3FZbjRhVC93NHdkc3JsY0IxVkdPUDRqTW9uUEdVakJKU3NremJ4TG5udjlwR09wYUJCM1NtcUhQczA3d0RiMwo0enFNSEoyR0V2VzdRUkVxUkF4ellqU0I3OWMvL0RWR2pORmtVa0N2bXlTK2sxK2lPZ1RsRnBjbkdPRWh4RGxQCnd5dkNTUXlxWENHRyt1WXVST0UrNVBFelV6d2Q4NllwSW1yM2tERldNSFYwQ3NIQlZIaHYrRGJnVjUyQURUTHoKelZ2OGdFa3MrNml4UzZFcEFxd21HbEpXeGV6QWJJSnBQQm02cldDU0pyKzJrSWVFUzYwdUZiQjlwV0dFQTdwOAp3UFVtd0tqNVBNeHNBOEFQaVBnajBxNkxkbnZNaW1rRnF3cFBqSjMxMnQranRCdmZneHdzN3dnT21RTzJLRGZUCjZ6aGNxa2lpMnYvWEFvSUJBUURyeEg3eWZ4bzQ3aFF5bC8xZVo3ZHRxY1JrYlNZYnZXcEp1UUtaQnY4M0hrRWsKTlBrWUZJUnR3SWNjKzdRbWd0bWxKMVk5U0wwOHBFSmJnYW5uS0dzK05yZUZUamdpVnA4V0dHTXBLQzBNeTJtLwpLT1hBcG9HVFdnbUhoQk40UUZDR3dwMDlMTXVhT2hjbTZhSy9hWEJtVXpDcTF2aHhHUkVkVzJUSU5EMUhaOWlGCmNJK2lCdWt1RDVPWmgrMkpzaU5NMk9Gcit0NFFueXRnanZib0I3VTlTL0dad0xXU2dDNnhzZ3FCb0xKQVV5OG8KaXZSY2lURnNzb0dTejc1d0Nnb3BoOWVsVCtnamRiVmVjMUUreXlWL2wwMHFqVDRjRHdtZ0JML1FjUFY2V1UrcwpPcEtrTUtiKzRScURNeklDSnJzcEk2WGRXeWloOGhoVjlHN3Qzd2t4QW9JQkFDRUszY3laaUV5NTFhdlliNzlXCmM2azJybEZYNmc5aXpWMENnWWFqME5EWlVDMENLUHNsdEtkcmdIYmE1ZDQ2U0hBamMwMlNtUCtPOUgzbCt1cmkKWms3dllCNjZDN050djAzYnlReGdoakExcG8rUzlvV3BaVlk3UkdIYWxkZE1Rdk0wU2J6YnJ4V21IQ0paSk04bgpLTUpSLzJBUzVGOTFUZmJLanpvV3R3QXdhd1lTR0E1N0YvRUVudnRvbVNBQUsrWEhJWmVvUkFzMURKTS9aRk9LCkh1aVdSNVBwSzFLZmIwaWJraUlMQVAzR1JCNkxMVzdQUjM5WnNTeWN6TE1vSXVFLzgvMC9JVWw2dkJJUlo5OG4KMHFvVnZYSEpHZlJraHRUWjlXSms5RUNULzRLWTcvdm1BQURpZy94YUUyV2Z5ME80YU9aWnB5ZlFwY0JBbUR1bwpmdjhDZ2dFQVJyZzdQQm9NUFQvb2RvL3g0YmloaTMxZVovVXRGeHI2ZktXeUFwUDlPTWhUMnFxMkxjZnYwRUVqCmFxUVRzb2R6TXAwMG9CRFIzMVVnV2tPdkVJUys0TUdlUG1DVHRzVVdZREZNV2VGZ3lybk1qd3JxS0tkajVsVUsKc0xmbWVBNTZkZHoyQTQ1V3pSZ3U3SU5pZlFzWjZQQjh5QVVRd1EwOG04bU4wVVZoOGVoeS9qZ09ieGt5OFB1Lwp2R1FjeFFma09yNFQxZFl2Ylk2S3hPUGtWWk5TOVBZam15dlpMRXFMYW5SNXVlaEN0SzFOWk4yeURXdGhIS0xiClpuUVU4TE5OV1dmTTFaYXdEemlMVWllWGdjTkUySE53TVBGdVVlbStheVQ4VzJVUDJWTjV1REhRUjV2U3cxeWcKZS9uUXFFRzZGdmE5U2VHRi9MVjBUVmRpcjhzR1N3PT0KLS0tLS1FTkQgUFJJVkFURSBLRVktLS0tLQo=</prv>
	</cert>
	<cert>
		<refid>65c24156ef558</refid>
		<descr><![CDATA[Anthony OpenVPN]]></descr>
		<type>user</type>
		<caref>65c240054696a</caref>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUVwVENDQTQyZ0F3SUJBZ0lCQXpBTkJna3Foa2lHOXcwQkFRMEZBREFZTVJZd0ZBWURWUVFERkExTmVWOVAKY0dWdVZsQk9YME5CTUI0WERUSTBNREl3TmpFME1qVXpNRm9YRFRJMU1ESXdOREUwTWpVek1Gb3dJakVnTUI0RwpBMVVFQXhRWFRYbGZUM0JsYmxad2JsOVZjMlZ5WDBGdWRHaHZibmt3Z2dJaU1BMEdDU3FHU0liM0RRRUJBUVVBCkE0SUNEd0F3Z2dJS0FvSUNBUUNrNk9yalVsc3F6Qlg3K2ErRzJHV3BGbWI3dEtibENuSjVpSVlPaENmdjl5cEsKa0ZSRHdkbEpmNks5bVhtTkR5bzNjbnF4YmI2L3VmbUFwZ3BOb0oxRm8xWVhxZVhta2RGQk14OU8wK2Y3SGUzTwovZnRaUzFhUnJLdmhtc21yU0pJaGlKS2J5Mi9SQkZmZS92ZnAxUGMwZkU2T3dDZ0J6TkI2Z3hXNElrQm9sTzVqClBSdjBCSytJajFiYjFLUTJkSWlMbEZxL3JqTTRKWUt2bkNhWFZvL1Q3Z1ZzOTFzL0VPYXVHWGJ0dU1MbW5YYTYKRjcvRFNBQ0xuNUN6VzU3Z1V4c1g5Tm1rK3pJcmdEOEJqNjhQZlVPMjhHVlBxdzluMkZkK3dOc3JUWTNmT1J0aAowNTB4SmRHZmNHYWM2cVlhTVdIZVR1YXNWN05sWWVNSDNURjZkbDBQSFZhWERLc1lUN1llNGtBTmpjNFNJZ2J0CnB5bFhmY3RIRngrSEtLUnc5VllwdldQcS9EaGluUG5rUVc5MitsN1lqMHp5U2J6V2htR0V1eDVVL2o4ejF4d0wKa3N6TVJXR1VXMjRSUGF0VHJHcjR3QTdtN1I0T3JTNFRHaFM5dFNnZGVoRVU5ZVdGWG5XSDQrTENhc0QveElwKwpSZG1talh2MThUUVR4MjRnWDFqTXpZZ1V6ZEpUZEVMeFlUaU9rSGdWM29Jb081MVNJdmhNVWNDV3d6ZnhuTllnCnMzWGJsck5kQURGMDlFRUZsaHFxQ3dwQ2wxdVdvME1ETHFCYUplU2thWlVmZUlrbURpLy9SUVplQjVtRVd3UnQKelVKcGZNTmFuRlZ2cmlraW1aYVAxRlRpc3BBaXg2UlpXTU10eTNWajB2T1YrQk9WODM1T0lNTXdvdXp5WXdJRApBUUFCbzRIdk1JSHNNQWtHQTFVZEV3UUNNQUF3Q3dZRFZSMFBCQVFEQWdYZ01ERUdDV0NHU0FHRytFSUJEUVFrCkZpSlBjR1Z1VTFOTUlFZGxibVZ5WVhSbFpDQlZjMlZ5SUVObGNuUnBabWxqWVhSbE1CMEdBMVVkRGdRV0JCUlcKZlEveWg2MXFSa1grMlg1Z0ZneFdqeUc5NERCSEJnTlZIU01FUURBK2dCVElpWGZOc2kvMm9VSW5CZU9LaFI1bAp2NTRodzZFY3BCb3dHREVXTUJRR0ExVUVBeFFOVFhsZlQzQmxibFpRVGw5RFFZSUlSeGdoSXJ6aUNva3dFd1lEClZSMGxCQXd3Q2dZSUt3WUJCUVVIQXdJd0lnWURWUjBSQkJzd0dZSVhUWGxmVDNCbGJsWndibDlWYzJWeVgwRnUKZEdodmJua3dEUVlKS29aSWh2Y05BUUVOQlFBRGdnRUJBSnRwOGxGQUlncGpUMDNGZnUzZlZaUFJwYzJBd0VxQQpnTjVnb2JNRCtFbU9tVVdia0JISmU4ZGJzdDlZR0E3SVllYjlkUmRWaWRuMVNxVHBnb0xZcXB4ZjhoUzJieXU2Ck1CRGZZTmt4UC83UUdvbEIvWFArWDNtOEFxMkw5bkpGYlpyeHFHY3FSekJxZXA4VHFkVFZEV3lwY0szVWJDK1oKVlY2SVo5UjN6NnFMN2c1QmhNL3BpcHh1VDQvY0YxeDl0elRmc3I2cy9JZStGcWpSdDZaNmJyU0p5eEV2bDg1ZApLdHlybVpFcG5idEVuai9HcCtuUEpvSGQ4bkwxM2xGVU1qQlAxM1pyMkI3cGxxZGZubC91TTV2N2VEOXA2V3JQCjg5UEhLaEExbFY1WWVUT0xwUE1sYWRjaDBmQ043MFV4WEhwSC9qcVlYYkxKWm5YaHNZWEZxWjA9Ci0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0K</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCk1JSUpRZ0lCQURBTkJna3Foa2lHOXcwQkFRRUZBQVNDQ1N3d2dna29BZ0VBQW9JQ0FRQ2s2T3JqVWxzcXpCWDcKK2ErRzJHV3BGbWI3dEtibENuSjVpSVlPaENmdjl5cEtrRlJEd2RsSmY2SzltWG1ORHlvM2NucXhiYjYvdWZtQQpwZ3BOb0oxRm8xWVhxZVhta2RGQk14OU8wK2Y3SGUzTy9mdFpTMWFSckt2aG1zbXJTSkloaUpLYnkyL1JCRmZlCi92ZnAxUGMwZkU2T3dDZ0J6TkI2Z3hXNElrQm9sTzVqUFJ2MEJLK0lqMWJiMUtRMmRJaUxsRnEvcmpNNEpZS3YKbkNhWFZvL1Q3Z1ZzOTFzL0VPYXVHWGJ0dU1MbW5YYTZGNy9EU0FDTG41Q3pXNTdnVXhzWDlObWsreklyZ0Q4QgpqNjhQZlVPMjhHVlBxdzluMkZkK3dOc3JUWTNmT1J0aDA1MHhKZEdmY0dhYzZxWWFNV0hlVHVhc1Y3TmxZZU1ICjNURjZkbDBQSFZhWERLc1lUN1llNGtBTmpjNFNJZ2J0cHlsWGZjdEhGeCtIS0tSdzlWWXB2V1BxL0RoaW5QbmsKUVc5MitsN1lqMHp5U2J6V2htR0V1eDVVL2o4ejF4d0xrc3pNUldHVVcyNFJQYXRUckdyNHdBN203UjRPclM0VApHaFM5dFNnZGVoRVU5ZVdGWG5XSDQrTENhc0QveElwK1JkbW1qWHYxOFRRVHgyNGdYMWpNellnVXpkSlRkRUx4CllUaU9rSGdWM29Jb081MVNJdmhNVWNDV3d6ZnhuTllnczNYYmxyTmRBREYwOUVFRmxocXFDd3BDbDF1V28wTUQKTHFCYUplU2thWlVmZUlrbURpLy9SUVplQjVtRVd3UnR6VUpwZk1OYW5GVnZyaWtpbVphUDFGVGlzcEFpeDZSWgpXTU10eTNWajB2T1YrQk9WODM1T0lNTXdvdXp5WXdJREFRQUJBb0lDQUF4a2lJcE92UlVwUXhtdGVOaGNXTDl0Ck5JNEQxR3J2N3d4ZEN4MzZKbm90Qzl1UW54UjhjOVRISjdheDJ1V1QxeXRWaWd6ZFgzRlBDNFgwZEYvREN5NloKaUxXOGljOWE4K3UvYU1IbXdNOHBQNTdIaldUM2VXajNIZStWVDBSMDdxNWdjZ3dOTExqN1o1TVZmQkh4ZENaWQpsUnE3TEFaK21zZ3FJNjZ6dkQxZnU4NXZZRE5sU3IrcmJlNlZPMFh3V2ZhTFRvcUxEOFJQWlZQSEcwdFNNUHJQCkwwOHlBNFJvdzcwZm9zVllsaVQ0Zmx5YnZraHhsOERtVzl4dXJURFViZnZONWJFMVExN3JnMUNkdUowa1g3dFcKczNaYU40MHBQK0lCb2piTjNEU0RPU0NQNDRjMi9WcksrcHNlTXg5U3lMVUpIdUtpc0pPVTJKZlZzb3N1YSszQQowMlQ1UkdoU0p5Y2JmQkJQSXNDYUVXeGpkaXJMNFV0dGFxNUFzb1N4d0liNW40YUtvRFdSOXlOekVOWDAxZUppCkErT0NPTzFSWXVCc2ZlSUhQR0RuOVlNd0Y5UVFjU0tHTytTMDlSNk5FeDlTVVFQNDE0WDFERHdySUd1YVZBdWgKbXJ4VlJEaXAyTjFhNTN0cXZyZFVHbllsV2JsRHZHUThkY3FmUFlwczloVEtTTUxRK21mTUdMa2x4dkNEVWpaLwpZdE5Cb2t4eHRqVnVnNWhlbWFaOStDcytGckl5THpDVUxkNm9UM1ZtZjFPVGwzTzcxREVZV3htaitYVUJBUndjCkVxZGJTUkhLOFJtYjllRGJtNnBpQkFidHlpSTlsK0pIcEVvUHFvRVd6Z0g4V3NJYjE0SVNFNFNnMFMxcWhhWkEKQ1ZKNDNmZEI3bzFndzdONFp4VnhBb0lCQVFEaU5VRTljRGcrZzNjaXdFNVI3enkxaXQ4eXFUYTFQdS8xb2MxUQpMeWJaczFPYXhCczB1SGcvN094UktxUW5sUGlUUjBpSkE2dGJDdWlPOHMzdGE2eitWcmdVZlRIRzdsdjVua3A2CmJ1RHZxbm5YWXM5NlZrTUhlN1JXUG9NbXZCanc1RmJ0MVFqdHJSdWI2bnFPK05FcTFCdVRWTGVsRlJjR1FObUMKOVZsU2tJM2pPNlpqb21PcnBpQ1pYYmZMRUo2WitwSnQ3dHBDeUplaGNKTHArK0dOQ2ZRYkxXZERHbURJRlB3dgpnQXBYQjdKMS9vN1JMNVlaN28rQ05OYXcxeWpIbkZHbCttSlIvbUFYSHdwSFVZRG1sUGJvRUVjM3BoZmhYR1c3CkpQOHVYUUNBNURPNVMvMTdTMDlyK3BpT3JXY3pQd3BhYVdacDFLcGZzV1c0UUlINUFvSUJBUUM2b1BTdFVjU0sKY1I4UGIxVUhhM1BRc3p3MEJFeU1QejBOVVQrZkl1N3I2RDVZd3RaZmN3T3JJNmw5bGpqN0IzV2pwSHhlYURWSgovd2k5TFd4L2VFdUZON25QV0xFWFQrQTBrVXpHSi9FWEFYTWpmdWYva1ZUS3Y0L1FwU3lJN2kxT1hkM0tmZHJpClZNSDBwNlM4QS9SeHpZNDIwSHJRTW5vSWE5RDBkM0dFYWNKMDg2VVBHM2ZrY2xYZjZycks0RlArakZWN0RwTWMKMEE1RG55Slp1alp4UnZCdzRyY2diZlZXdERWL1d0czZxNFlRRklXWi9qWkJScUFjdmpiZC9tY2txVUN6WmxJQQp3cmh3TkZHSzdFVVIzRkFUZEZxNzd2UU95VlpCL3ZQL1QxbXAvK3BhOUxtcmZmV3YralloVlIrZlhSYk93MGtRCnFlOTQzWmZEWm00N0FvSUJBUUNlWjVhUTlIV2VhU2RUUVlGVzVRWUpSdjgzbGNGR3VKVUcyRkJURjBISWIwaGIKZDNwcHQ4Z1ZVODdFbyt5aC96TDJ4NU1teDFnR2dDUU1ma0R3UWxlNUgzYjJlaGtTYWpZa0hkR2YzT2ROVFg3Vwo4azNDS0lmMXhJMnJXMGt5SmNQOVpKanZJU0NJZDVGKzVIc0FoWUxMMEE2alpFN1pubVFxTDkxaFZIaEJWaExXCkRoNWRaUWtRMlZ1NHFpVWJZVDcvS3JYQm4rSmRvK1J5MjhjMWJQb3Nic3p1L3lOeG5SWXE1bThXd0QzOVpkbDEKd1ZXM2JQQmFwbkQrU0F3VGVBZ0ppQkN3L3g0OHRyb0pWdVkydlA5YitQTFIzUnhSL3RCNE11RFdaWGtBdVlXeAp2SnZ2NVNQVFpCQncxK0plLzFUbVVQM3FCQ2NBY3pqL205VlVhbS9aQW9JQkFFdVQyd0pGVnI1cHlSWkxFN2dKCmY4RklsRnpNVU9PS3lJS1lJSmVsWWZRTy9SQ2M5b3Q0M0VkMkRiRmFJSUVvS0MrNDhOU2FodG9NZWRHQ2o2bWYKWVpYMVZ6M3N3T3FiNGtQbmc1dkxtUXFqLzZpa1AvZHpOMDlUL0QyV1prNmRoYU55eDlxMDFPdExQN0NBSTJvdwpmOUdHV00xQjZEcGY5cU5xWmhoYU5wSlU4ZmJDcEZsVjJsdWRJY0dvSVRUL1c0UjkrQy81V3dJVUQzSzdBd0lyCk10ajB6WElwbmRkNE1CNklwQkdMRGJUWXVWWFJ1YmovQmFHeHBDMS9xbUNFSWVqcTBkVFUzdWlIOG9FZDd0ZS8KanNrSTJ6VEZyZWpsZjlodEdJMXBYZzVLYUJrOEZmLzNreWtydlU4aW1NRXU0N3Q1eXo2NFB1S01ydm5YWXhveQpaUGtDZ2dFQUNBemh6RE4rbzhXREtoaTc0K2VxN0NJVmt4WEZBem9vL1ZlNC9LSGtKSmNLUWV0SEpOdkRyU1ovCnhCbEY4QmxSR21qWGFNUVc3SGV2dlp6ZElxWjM2WXdWSS9VL0xzUkQ0S0lWZCtnbTN5cFVIRjBlNEhxRHI2VkEKQUMreTkrWWdoYmJrUWdLdU1OcHFRMEZGVytYQzhUREp1ZnJ6UlRhUk5nNGVvNlhwS29leVliMGcxUlJMeitDRQpqaERrTEg4SHRBOHRWNkNFblZUZXpRcjlvdVdYQXBIeUgvOVl6RzhadXZlaGdUOEgzbXo0T3VzTHZMaldlMXlVCjg0dlZWTkg2ZG9UR0xxUmpJczMvVk8xUDJ1QmdQcUQ3andJdE1jNU1odGt1M3RJZG9hczAxWnBqM0s2aGw4VzcKdjU3UC85bHBWNTE4MDVFNUFIRk5GSFJJaWU2WjJRPT0KLS0tLS1FTkQgUFJJVkFURSBLRVktLS0tLQo=</prv>
	</cert>
	<ca>
		<refid>65c240054696a</refid>
		<descr><![CDATA[My Open VPN CA]]></descr>
		<trust>disabled</trust>
		<randomserial>disabled</randomserial>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tDQpNSUlET1RDQ0FpR2dBd0lCQWdJSVJ4Z2hJcnppQ29rd0RRWUpLb1pJaHZjTkFRRU5CUUF3R0RFV01CUUdBMVVFDQpBeFFOVFhsZlQzQmxibFpRVGw5RFFUQWVGdzB5TkRBeU1EWXhOREU1TlRCYUZ3MHpOREF5TURNeE5ERTVOVEJhDQpNQmd4RmpBVUJnTlZCQU1VRFUxNVgwOXdaVzVXVUU1ZlEwRXdnZ0VpTUEwR0NTcUdTSWIzRFFFQkFRVUFBNElCDQpEd0F3Z2dFS0FvSUJBUUNrSDZLdmF4UVoxZ0hya2RFK0QwdHcyYXRpVnQ4QVVOVVJlQlowKzgyYk9xN0llU2VZDQpzMElpV0kzc0tkUUQ4L2g2UDlKRXpVRU9vSmZqSE52b1JiOWJVU2FVVk5CaG1qVStXL3VHOEpkRHpkb1J6Szc0DQo4UHBUSEtZd0dGTnFaRG9ZUEdyTVlCc0NMRHRtNGZSaVVGNkltbVluNmI5Qm82cFpFYTlRVGRNN01lOGJxR25XDQpZNHE4M0x2SWd0N3hyNHVkZDVEVVloakZaYVBvZitwdmF3VnZYTG9BT2Z1MGJZd3o2WUkzUm1TTWdhUW5ocTMzDQpVNHJjZ3hsV2l1YjZHeWRKR0pFNnFaM2toVE4rK2x5QmtlaXViYWVoYk00eHRUbFFoS0dOU3ErOWpTVzZBZkRaDQpyOE5FMEJRdDVHSlgwS3dnQ2JYelNoZ3BxTlpDQ2dqZCs0ZWZBZ01CQUFHamdZWXdnWU13SFFZRFZSME9CQllFDQpGTWlKZDgyeUwvYWhRaWNGNDRxRkhtVy9uaUhETUVjR0ExVWRJd1JBTUQ2QUZNaUpkODJ5TC9haFFpY0Y0NHFGDQpIbVcvbmlIRG9SeWtHakFZTVJZd0ZBWURWUVFERkExTmVWOVBjR1Z1VmxCT1gwTkJnZ2hIR0NFaXZPSUtpVEFNDQpCZ05WSFJNRUJUQURBUUgvTUFzR0ExVWREd1FFQXdJQkJqQU5CZ2txaGtpRzl3MEJBUTBGQUFPQ0FRRUFKb1I4DQppMEY1ZjhvNWovMTM3VVFhYS9DK1VRSllyTkhlVnM5SjFrRjBZYmFwVitEZmJJL1djRHhiM3gxTGxCR0dRaUNMDQpjOGJtZ2ZPNlVqK0tNKzBQUE1SdHJNTFh4VnRpQ3V3d3FYOWJ3bmFDMzN0aUZsRWx0NkdFVkkyNk9vcjFkUUluDQpUcHFEV2Rxbng3M0VkMEdWWE83L2V0RkVSUXkyU05LenBYakJmT3h3RmRlcGZVOFBMa2ltQW83V2I5bkFMU0pGDQp3MHZQS0oyc2VVeGYxQUxYWEJJWXFJeDhZazBjejYzSDFhYWN4ZUhxWWU1ZTg5YTlpU1dyZWhWb1BrQmNNMlJ6DQpPM09JYm5jTEw2S0VSbDA2RDRpVHUwM0oxQ3ZjZUdmUkM0QjVCcjJwM040STh6SjM5OFE1M3RSZGxlVXBhTWhtDQoxMHBsbXFBQmc4ZzdIUG9lWkE9PQ0KLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQ0K</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tDQpNSUlFdkFJQkFEQU5CZ2txaGtpRzl3MEJBUUVGQUFTQ0JLWXdnZ1NpQWdFQUFvSUJBUUNrSDZLdmF4UVoxZ0hyDQprZEUrRDB0dzJhdGlWdDhBVU5VUmVCWjArODJiT3E3SWVTZVlzMElpV0kzc0tkUUQ4L2g2UDlKRXpVRU9vSmZqDQpITnZvUmI5YlVTYVVWTkJobWpVK1cvdUc4SmREemRvUnpLNzQ4UHBUSEtZd0dGTnFaRG9ZUEdyTVlCc0NMRHRtDQo0ZlJpVUY2SW1tWW42YjlCbzZwWkVhOVFUZE03TWU4YnFHbldZNHE4M0x2SWd0N3hyNHVkZDVEVVloakZaYVBvDQpmK3B2YXdWdlhMb0FPZnUwYll3ejZZSTNSbVNNZ2FRbmhxMzNVNHJjZ3hsV2l1YjZHeWRKR0pFNnFaM2toVE4rDQorbHlCa2VpdWJhZWhiTTR4dFRsUWhLR05TcSs5alNXNkFmRFpyOE5FMEJRdDVHSlgwS3dnQ2JYelNoZ3BxTlpDDQpDZ2pkKzRlZkFnTUJBQUVDZ2dFQUFWRklHSXlhTkp0S0dIVHJHLzI2Y003NXVDSGdNYzhuZ2Vya2tuVTlCR1lYDQpUSUI5UjhqVW12cjZaK0k2ZWZyWTVoZnUzVWtnN1hnSVhPaEZnQTRqU0FQaDJ4bjUvM2FWSlcvb01iTnE3cVMxDQo1ZkI3TTRBeFU5Z1M3cWUwNzdnQnA4aForcm82WUhuOUJoWk8zZ1VzOGVYOE5DYzRnKzBVSG4vc3ZuVmpGQUoxDQpuaUc3Tk5Ic3BLdk9QamJsZXUyVDhTcGtRY2J5RXZIcTR0VkMwYlhMSW9GUG1rTWxtWitWWUE1a1BaL2ZBdk1RDQprcFhBeVRCZThFZERMR3hXNkxUSHVoQ2Y3UldxaHRuVGFNaHgzMmROaVdmdVFJMk8xc3c2LzNmWVhXWHFCOG00DQoxVWU2c2NoM1JWOWdPT3ZJc29aY3QwQnU4U3JPdGtmZVExZytwaWNIbFFLQmdRRE54aTQ5dmVhS3JWM3VqODhXDQo0UHI2SmNrZWdEYmljNEdsVGFmbnJ2VzFKYXdjWWhNWjZLQUc5SmExa3IyT3VrT1U4NVlabXM0bjE0Ly8vVTB1DQpZZTVFUHAySFFBSW9LMms2YVBkUmVwSFJDdURqZlhYbitmNlpWVXZwVVF5V2h3dXRmeEN4SVpudHZWS1dNZkFNDQpFUktwWnczRlNheVoxNVJvSVVESk16TXh3d0tCZ1FETUx1b3JQbFN0MDlCK3JMQTdZS0FZMFgzR2t3bEZkU3hXDQpONEdFUC8xa3hqeTBOWUpJb1Fub2ZveUM5cmNrV1RBaHhFMGxHclNHWHdUSk5uRmgzRFVMc3Q0ZGNFVGVoMEdDDQpXZmFvQjR3cUxJc2gwYUI3cklNWW5DcnV6NHZrVVlrQWJhb1NYS3dxdzBVK1l4eEhJNGc0dW5mNk14cW9MSVlnDQpqczF2dnBqNDlRS0JnSE56ZDhwSVc2cis3aTdGSE9tM1BObFFqZkRBK3dvK3lFU1l0MVgwQWdPcXFWQWJicUFnDQp0bmh3am9ZOVdJRlYzRWtjQ2VFL3k5N3F3TzVkamdveUE5N2lTcnZ4bThReDV3NVFpa0o2eElsRzB6cVB6N0ZoDQp3QWtEcEYyNWpaaC9HSHcxU0lZNVZnWGZMUkQ3MzdURmQzVDRUdStjRUcwWVdUbTdQb0FrYTlyRkFvR0FJMmJpDQovUnB5amkwU2tsUVl2a0xUbjFuN1I4bklxcjFWTWFHd0dDRU1LMFBmMUpNT2dzOUJLNGw5alZ0L2g1TGJNSStiDQpuSnBUd0pTSy9PUXVwbndLeW50NTNYclF4aENIZ0RWZStlVk5IU2JaL01RZTRqS1lERlZQY0ZhVjk4RlhVcmF3DQo3VHdhTWRQbmxwaVNsNWNHa0dkc1UvbzJYZ0JTUlNUZFk4bVZObDBDZ1lBZm9RaFhXVDdJUmtldzZ1NVQyZzk0DQpGTGJsdGh1aTFydm5EYzJpdm9yV29acFArREsxUjVMdWE4eGF5UVIvYmlNM09kcVVqUmtxZnh1MTVjendJWms4DQpHek9MZC9uVTBZKy9sZnh1WE83YVBCNGtvblNidnhRTmVORjNRQ09ralNSYmVUc3lobGtpSER4ZWVySWhKcjdhDQpOemVjaE8za2R1QW9lSkdaY0Q1bzFnPT0NCi0tLS0tRU5EIFBSSVZBVEUgS0VZLS0tLS0NCg==</prv>
		<serial>3</serial>
	</ca>
	<ppps></ppps>
	<installedpackages>
		<package>
			<name>OpenVPN Client Export Utility</name>
			<internal_name>openvpn-client-export</internal_name>
			<descr><![CDATA[Allows a pre-configured OpenVPN Windows Client or Mac OS X&#039;s Viscosity configuration bundle to be exported directly from pfSense.]]></descr>
			<version>1.9.2</version>
			<configurationfile>openvpn-client-export.xml</configurationfile>
			<tabs>
				<tab>
					<name>Client Export</name>
					<tabgroup>OpenVPN</tabgroup>
					<url>/vpn_openvpn_export.php</url>
				</tab>
			</tabs>
			<include_file>/usr/local/pkg/openvpn-client-export.inc</include_file>
		</package>
		<package>
			<name>FRR</name>
			<internal_name>frr</internal_name>
			<descr><![CDATA[FRR routing daemon for BGP, OSPF, OSPF6 and RIP.&lt;br /&gt;
			&lt;strong&gt;Conflicts with Quagga OSPF and OpenBGPD; these packages cannot be installed at the same time.&lt;/strong&gt;]]></descr>
			<version>2.0.2_1</version>
			<configurationfile>frr.xml</configurationfile>
			<tabs>
				<tab>
					<text><![CDATA[Global Settings]]></text>
					<url>pkg_edit.php?xml=frr.xml</url>
					<active></active>
				</tab>
				<tab>
					<text><![CDATA[Access Lists]]></text>
					<url>pkg.php?xml=frr/frr_global_acls.xml</url>
				</tab>
				<tab>
					<text><![CDATA[Prefix Lists]]></text>
					<url>pkg.php?xml=frr/frr_global_prefixes.xml</url>
				</tab>
				<tab>
					<text><![CDATA[Route Maps]]></text>
					<url>pkg.php?xml=frr/frr_global_routemaps.xml</url>
				</tab>
				<tab>
					<text><![CDATA[Raw Config]]></text>
					<url>pkg_edit.php?xml=frr/frr_global_raw.xml</url>
				</tab>
				<tab>
					<text><![CDATA[[BFD]]]></text>
					<url>pkg_edit.php?xml=frr/frr_bfd.xml</url>
				</tab>
				<tab>
					<text><![CDATA[[BGP]]]></text>
					<url>pkg_edit.php?xml=frr/frr_bgp.xml</url>
				</tab>
				<tab>
					<text><![CDATA[[OSPF]]]></text>
					<url>pkg_edit.php?xml=frr/frr_ospf.xml</url>
				</tab>
				<tab>
					<text><![CDATA[[OSPF6]]]></text>
					<url>pkg_edit.php?xml=frr/frr_ospf6.xml</url>
				</tab>
				<tab>
					<text><![CDATA[[RIP]]]></text>
					<url>pkg_edit.php?xml=frr/frr_rip.xml</url>
				</tab>
				<tab>
					<text><![CDATA[Status]]></text>
					<url>/status_frr.php</url>
				</tab>
			</tabs>
			<include_file>/usr/local/pkg/frr.inc</include_file>
			<plugins>
				<item>
					<type>plugin_carp</type>
				</item>
				<item>
					<type>plugin_statusoutput</type>
				</item>
			</plugins>
		</package>
		<vpn_openvpn_export></vpn_openvpn_export>
		<menu>
			<name>FRR Global/Zebra</name>
			<section>Services</section>
			<configfile>frr.xml</configfile>
			<url>/pkg_edit.php?xml=frr.xml</url>
		</menu>
		<menu>
			<name>FRR BFD</name>
			<section>Services</section>
			<configfile>frr.xml</configfile>
			<url>/pkg_edit.php?xml=frr/frr_bfd.xml</url>
		</menu>
		<menu>
			<name>FRR BGP</name>
			<section>Services</section>
			<configfile>frr.xml</configfile>
			<url>/pkg_edit.php?xml=frr/frr_bgp.xml</url>
		</menu>
		<menu>
			<name>FRR OSPF</name>
			<section>Services</section>
			<configfile>frr.xml</configfile>
			<url>/pkg_edit.php?xml=frr/frr_ospf.xml</url>
		</menu>
		<menu>
			<name>FRR OSPF6</name>
			<section>Services</section>
			<configfile>frr.xml</configfile>
			<url>/pkg_edit.php?xml=frr/frr_ospf6.xml</url>
		</menu>
		<menu>
			<name>FRR RIP</name>
			<section>Services</section>
			<configfile>frr.xml</configfile>
			<url>/pkg_edit.php?xml=frr/frr_rip.xml</url>
		</menu>
		<menu>
			<name>FRR</name>
			<section>Status</section>
			<configfile>frr.xml</configfile>
			<url>/status_frr.php</url>
		</menu>
		<service>
			<name>FRR zebra</name>
			<rcfile>frr.sh</rcfile>
			<executable>zebra</executable>
			<description><![CDATA[FRR core/abstraction daemon]]></description>
		</service>
		<service>
			<name>FRR staticd</name>
			<rcfile>frr.sh</rcfile>
			<executable>staticd</executable>
			<description><![CDATA[FRR static route daemon]]></description>
		</service>
		<service>
			<name>FRR mgmtd</name>
			<rcfile>frr.sh</rcfile>
			<executable>mgmtd</executable>
			<description><![CDATA[FRR management daemon]]></description>
		</service>
		<service>
			<name>FRR bfdd</name>
			<rcfile>frr.sh</rcfile>
			<executable>bfdd</executable>
			<description><![CDATA[FRR BFD daemon]]></description>
		</service>
		<service>
			<name>FRR bgpd</name>
			<rcfile>frr.sh</rcfile>
			<executable>bgpd</executable>
			<description><![CDATA[FRR BGP routing daemon]]></description>
		</service>
		<service>
			<name>FRR ospfd</name>
			<rcfile>frr.sh</rcfile>
			<executable>ospfd</executable>
			<description><![CDATA[FRR OSPF routing daemon]]></description>
		</service>
		<service>
			<name>FRR ospf6d</name>
			<rcfile>frr.sh</rcfile>
			<executable>ospf6d</executable>
			<description><![CDATA[FRR OSPF6 routing daemon]]></description>
		</service>
		<service>
			<name>FRR ripd</name>
			<rcfile>frr.sh</rcfile>
			<executable>ripd</executable>
			<description><![CDATA[FRR RIP routing daemon]]></description>
		</service>
		<service>
			<name>FRR watchfrr</name>
			<rcfile>frr.sh</rcfile>
			<executable>watchfrr</executable>
			<description><![CDATA[FRR watchfrr watchdog daemon]]></description>
		</service>
		<frrospfd>
			<config>
				<enable>on</enable>
				<adjacencylog>on</adjacencylog>
				<routerid>4.4.4.4</routerid>
				<spfholdtime></spfholdtime>
				<spfdelay></spfdelay>
				<enablesnmpagentx></enablesnmpagentx>
				<defaultarea>0.0.0.0</defaultarea>
				<defaultareatype>none</defaultareatype>
				<row>
					<routevalue>192.168.6.0/24</routevalue>
					<routearea>0.0.0.0</routearea>
				</row>
				<row>
					<routevalue>192.168.4.0/24</routevalue>
					<routearea>0.0.0.0</routearea>
				</row>
				<row>
					<routevalue>192.168.9.0/24</routevalue>
					<routearea>0.0.0.0</routearea>
				</row>
				<row>
					<routevalue>192.168.5.0/24</routevalue>
					<routearea>0.0.0.0</routearea>
				</row>
				<redistributeconnectedsubnets></redistributeconnectedsubnets>
				<redistributeconnectedsubnets_metric></redistributeconnectedsubnets_metric>
				<redistributeconnectedsubnets_metrictype></redistributeconnectedsubnets_metrictype>
				<redistributeconnectedsubnets_routemap>none</redistributeconnectedsubnets_routemap>
				<redistributeconnectedsubnets_distlist>none</redistributeconnectedsubnets_distlist>
				<redistributekernel></redistributekernel>
				<redistributekernel_metric></redistributekernel_metric>
				<redistributekernel_metrictype></redistributekernel_metrictype>
				<redistributekernel_routemap>none</redistributekernel_routemap>
				<redistributekernel_distlist>none</redistributekernel_distlist>
				<redistributebgp></redistributebgp>
				<redistributebgp_metric></redistributebgp_metric>
				<redistributebgp_metrictype></redistributebgp_metrictype>
				<redistributebgp_routemap>none</redistributebgp_routemap>
				<redistributebgp_distlist>none</redistributebgp_distlist>
				<redistributerip></redistributerip>
				<redistributerip_metric></redistributerip_metric>
				<redistributerip_metrictype></redistributerip_metrictype>
				<redistributerip_routemap>none</redistributerip_routemap>
				<redistributerip_distlist>none</redistributerip_distlist>
				<redistributestatic></redistributestatic>
				<redistributestatic_metric></redistributestatic_metric>
				<redistributestatic_metrictype></redistributestatic_metrictype>
				<redistributestatic_routemap>none</redistributestatic_routemap>
				<redistributestatic_distlist>none</redistributestatic_distlist>
				<redistributedefaultroute></redistributedefaultroute>
				<redistributedefaultroute_always></redistributedefaultroute_always>
				<redistributedefaultroute_metric></redistributedefaultroute_metric>
				<redistributedefaultroute_metrictype></redistributedefaultroute_metrictype>
				<redistributedefaultroute_routemap>none</redistributedefaultroute_routemap>
				<rfc1583></rfc1583>
				<opaquelsa></opaquelsa>
				<referencebandwidth></referencebandwidth>
				<max_metric_administrative></max_metric_administrative>
				<max_metric_startup></max_metric_startup>
				<max_metric_shutdown></max_metric_shutdown>
				<writemultiplier></writemultiplier>
				<abrtype>cisco</abrtype>
			</config>
		</frrospfd>
		<frrospfdinterfaces>
			<config>
				<interface>wan</interface>
				<descr><![CDATA[OPSF_WAN]]></descr>
				<networktype></networktype>
				<passive></passive>
				<mtuignore></mtuignore>
				<metric></metric>
				<interfacearea>0.0.0.0</interfacearea>
				<acceptfilter></acceptfilter>
				<authtype></authtype>
				<password></password>
				<routerpriorityelections></routerpriorityelections>
				<retransmitinterval></retransmitinterval>
				<hellointervalinseconds></hellointervalinseconds>
				<deadtimer></deadtimer>
				<minimalhello></minimalhello>
				<bfdenable></bfdenable>
			</config>
			<config>
				<interface>ovpns1</interface>
				<descr><![CDATA[vpn server]]></descr>
				<networktype></networktype>
				<passive>on</passive>
				<mtuignore></mtuignore>
				<metric></metric>
				<interfacearea>0.0.0.0</interfacearea>
				<acceptfilter></acceptfilter>
				<authtype></authtype>
				<password></password>
				<routerpriorityelections></routerpriorityelections>
				<retransmitinterval></retransmitinterval>
				<hellointervalinseconds></hellointervalinseconds>
				<deadtimer></deadtimer>
				<minimalhello></minimalhello>
				<bfdenable></bfdenable>
			</config>
			<config>
				<interface>opt2</interface>
				<descr><![CDATA[SERVER]]></descr>
				<networktype></networktype>
				<passive>on</passive>
				<mtuignore></mtuignore>
				<metric></metric>
				<interfacearea>0.0.0.0</interfacearea>
				<acceptfilter></acceptfilter>
				<authtype></authtype>
				<password></password>
				<routerpriorityelections></routerpriorityelections>
				<retransmitinterval></retransmitinterval>
				<hellointervalinseconds></hellointervalinseconds>
				<deadtimer></deadtimer>
				<minimalhello></minimalhello>
				<bfdenable></bfdenable>
			</config>
			<config>
				<interface>opt1</interface>
				<descr><![CDATA[DMZ]]></descr>
				<networktype></networktype>
				<passive>on</passive>
				<mtuignore></mtuignore>
				<metric></metric>
				<interfacearea>0.0.0.0</interfacearea>
				<acceptfilter></acceptfilter>
				<authtype></authtype>
				<password></password>
				<routerpriorityelections></routerpriorityelections>
				<retransmitinterval></retransmitinterval>
				<hellointervalinseconds></hellointervalinseconds>
				<deadtimer></deadtimer>
				<minimalhello></minimalhello>
				<bfdenable></bfdenable>
			</config>
		</frrospfdinterfaces>
		<frrospfdareas>
			<config>
				<area>0.0.0.0</area>
				<descr><![CDATA[area ntw]]></descr>
				<type>none</type>
				<defaultcost></defaultcost>
				<shortcut>default</shortcut>
				<authtype></authtype>
				<row>
					<rangeprefix></rangeprefix>
					<rangecost></rangecost>
					<subprefix></subprefix>
				</row>
				<exportlist>none</exportlist>
				<importlist>none</importlist>
				<filterlist_out>none</filterlist_out>
				<filterlist_in>none</filterlist_in>
			</config>
		</frrospfdareas>
		<frr>
			<config>
				<enable>on</enable>
				<routerid></routerid>
				<password><![CDATA[Bolt-123]]></password>
				<passwordencrypt></passwordencrypt>
				<ignoreipsecrestart></ignoreipsecrestart>
				<carpstatusvid>none</carpstatusvid>
				<logging></logging>
				<pkgloglevel>0</pkgloglevel>
				<enablesnmpagentx></enablesnmpagentx>
				<row>
					<routevalue></routevalue>
					<routetarget>none</routetarget>
				</row>
				<nht>none</nht>
				<service_force_restart></service_force_restart>
			</config>
		</frr>
	</installedpackages>
	<sysctl>
		<item>
			<tunable>kern.ipc.maxsockbuf</tunable>
			<value>16777216</value>
			<descr><![CDATA[Maximum socket buffer size - set by FRR package]]></descr>
		</item>
	</sysctl>
	<shaper>
	</shaper>
	<nat></nat>
</pfsense>

```

</details>

<details>
<summary> Config Pfsense </summary>

```
<?xml version="1.0"?>
<pfsense>
	<version>23.3</version>
	<lastchange></lastchange>
	<system>
		<optimization>normal</optimization>
		<hostname>pfSense</hostname>
		<domain>bolt.mom</domain>
		<group>
			<name>all</name>
			<description><![CDATA[All Users]]></description>
			<scope>system</scope>
			<gid>1998</gid>
		</group>
		<group>
			<name>admins</name>
			<description><![CDATA[System Administrators]]></description>
			<scope>system</scope>
			<gid>1999</gid>
			<member>0</member>
			<priv>page-all</priv>
		</group>
		<user>
			<scope>user</scope>
			<descr></descr>
			<name>Anthony</name>
			<expires></expires>
			<dashboardcolumns>2</dashboardcolumns>
			<authorizedkeys></authorizedkeys>
			<ipsecpsk></ipsecpsk>
			<webguicss>pfSense.css</webguicss>
			<uid>2001</uid>
			<cert>65c24156ef558</cert>
			<bcrypt-hash>$2y$10$JiTHNi2s/ZUm/9fnEauXuej/34fQD0Vs470koarki.FOz3WSiKFp6</bcrypt-hash>
		</user>
		<user>
			<scope>user</scope>
			<bcrypt-hash>$2y$10$kwVkVE/95ZX4OtZEE/Jbz.c1I2EWFMXEuIvNjcmTNqbbhVDqDLz2u</bcrypt-hash>
			<descr><![CDATA[Moi]]></descr>
			<name>HE202122</name>
			<expires></expires>
			<dashboardcolumns>2</dashboardcolumns>
			<authorizedkeys></authorizedkeys>
			<ipsecpsk></ipsecpsk>
			<webguicss>pfSense.css</webguicss>
			<uid>2002</uid>
			<cert>65c24156ef558</cert>
		</user>
		<user>
			<name>admin</name>
			<descr><![CDATA[System Administrator]]></descr>
			<scope>system</scope>
			<groupname>admins</groupname>
			<uid>0</uid>
			<priv>user-shell-access</priv>
			<dashboardcolumns>2</dashboardcolumns>
			<authorizedkeys></authorizedkeys>
			<ipsecpsk></ipsecpsk>
			<webguicss>pfSense.css</webguicss>
			<bcrypt-hash>$2y$10$2UyEYqImAbByMTc7YmIi8uau10j5cq/YoI9ua73n4cCfPt9xH8bsG</bcrypt-hash>
			<expires></expires>
		</user>
		<nextuid>2003</nextuid>
		<nextgid>2000</nextgid>
		<timeservers>2.pfsense.pool.ntp.org</timeservers>
		<webgui>
			<protocol>http</protocol>
			<loginautocomplete></loginautocomplete>
			<ssl-certref>65c2300db7e0a</ssl-certref>
			<dashboardcolumns>2</dashboardcolumns>
			<althostnames></althostnames>
			<webguicss>pfSense.css</webguicss>
			<logincss>1e3f75;</logincss>
		</webgui>
		<disablenatreflection>yes</disablenatreflection>
		<disablesegmentationoffloading></disablesegmentationoffloading>
		<disablelargereceiveoffloading></disablelargereceiveoffloading>
		<ipv6allow></ipv6allow>
		<maximumtableentries>400000</maximumtableentries>
		<powerd_ac_mode>hadp</powerd_ac_mode>
		<powerd_battery_mode>hadp</powerd_battery_mode>
		<powerd_normal_mode>hadp</powerd_normal_mode>
		<bogons>
			<interval>monthly</interval>
		</bogons>
		<hn_altq_enable></hn_altq_enable>
		<already_run_config_upgrade></already_run_config_upgrade>
		<ssh></ssh>
		<timezone>Etc/UTC</timezone>
		<language>en_US</language>
		<dnsserver>1.1.1.1</dnsserver>
		<dnsallowoverride></dnsallowoverride>
		<pkg_repo_conf_path>/usr/local/etc/pfSense/pkg/repos/pfSense-repo-2.7.2.conf</pkg_repo_conf_path>
	</system>
	<interfaces>
		<wan>
			<enable></enable>
			<if>vtnet0</if>
			<descr><![CDATA[WAN]]></descr>
			<spoofmac></spoofmac>
			<ipaddr>192.168.4.1</ipaddr>
			<subnet>24</subnet>
			<gateway></gateway>
			<ipaddrv6></ipaddrv6>
			<subnetv6></subnetv6>
			<gatewayv6></gatewayv6>
		</wan>
		<lan>
			<if>vtnet2</if>
			<enable></enable>
			<descr><![CDATA[LAN]]></descr>
			<ipaddr>192.168.11.254</ipaddr>
			<subnet>24</subnet>
			<spoofmac></spoofmac>
		</lan>
		<opt1>
			<descr><![CDATA[DMZ]]></descr>
			<if>vtnet1</if>
			<enable></enable>
			<ipaddr>192.168.5.254</ipaddr>
			<subnet>24</subnet>
			<spoofmac></spoofmac>
		</opt1>
		<opt2>
			<descr><![CDATA[SERVER]]></descr>
			<if>vtnet3</if>
			<enable></enable>
			<spoofmac></spoofmac>
			<ipaddr>192.168.2.254</ipaddr>
			<subnet>24</subnet>
		</opt2>
	</interfaces>
	<staticroutes></staticroutes>
	<dhcpd></dhcpd>
	<dhcpdv6></dhcpdv6>
	<snmpd>
		<syslocation></syslocation>
		<syscontact></syscontact>
		<rocommunity>public</rocommunity>
	</snmpd>
	<diag>
		<ipv6nat>
			<ipaddr></ipaddr>
		</ipv6nat>
	</diag>
	<syslog>
		<filterdescriptions>1</filterdescriptions>
		<nentries>500</nentries>
		<logcompressiontype>none</logcompressiontype>
		<format>rfc3164</format>
		<rotatecount></rotatecount>
		<remoteserver>192.168.2.4:514</remoteserver>
		<remoteserver2></remoteserver2>
		<remoteserver3></remoteserver3>
		<sourceip></sourceip>
		<ipproto>ipv4</ipproto>
		<logall></logall>
		<logconfigchanges>enabled</logconfigchanges>
		<enable></enable>
	</syslog>
	<filter>
		<rule>
			<id></id>
			<tracker>1707309730</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>icmp</protocol>
			<icmptype>any</icmptype>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<updated>
				<time>1707309730</time>
				<username><![CDATA[admin@192.168.4.100 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707309730</time>
				<username><![CDATA[admin@192.168.4.100 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707232796</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<network>wanip</network>
				<port>1194</port>
			</destination>
			<descr><![CDATA[Allow OpenVPN]]></descr>
			<updated>
				<time>1707232796</time>
				<username><![CDATA[admin@10.0.0.137 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707232796</time>
				<username><![CDATA[admin@10.0.0.137 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707408846</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<address>192.168.4.1</address>
				<port>53</port>
			</destination>
			<descr><![CDATA[Public vers DNS Public]]></descr>
			<created>
				<time>1707408846</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707409937</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707301915</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<any></any>
			</source>
			<destination>
				<address>192.168.5.1</address>
				<port>80</port>
			</destination>
			<log></log>
			<descr><![CDATA[Public vers DMZ]]></descr>
			<created>
				<time>1707301915</time>
				<username><![CDATA[admin@10.0.0.128 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707466979</time>
				<username><![CDATA[admin@192.168.6.38 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707301942</tracker>
			<type>pass</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>wanip</network>
			</source>
			<destination>
				<address>192.168.5.1</address>
				<port>443</port>
			</destination>
			<log></log>
			<descr><![CDATA[Public vers DMZ]]></descr>
			<created>
				<time>1707301942</time>
				<username><![CDATA[admin@10.0.0.128 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707466879</time>
				<username><![CDATA[admin@192.168.6.38 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707476305</tracker>
			<type>block</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<network>wanip</network>
			</source>
			<destination>
				<any></any>
			</destination>
			<log></log>
			<descr><![CDATA[Block telnet]]></descr>
			<created>
				<time>1707476305</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707479226</time>
				<username><![CDATA[admin@192.168.6.58 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707323137</tracker>
			<type>block</type>
			<interface>wan</interface>
			<ipprotocol>inet6</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<log></log>
			<descr></descr>
			<created>
				<time>1707323137</time>
				<username><![CDATA[admin@192.168.6.26 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707388453</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707304242</tracker>
			<type>block</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<log></log>
			<descr></descr>
			<created>
				<time>1707304242</time>
				<username><![CDATA[admin@10.0.0.133 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707466992</time>
				<username><![CDATA[admin@192.168.6.38 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707475218</tracker>
			<type>block</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<address>172.16.0.0/12</address>
			</source>
			<destination>
				<any></any>
			</destination>
			<log></log>
			<descr><![CDATA[Block private network unused]]></descr>
			<created>
				<time>1707475218</time>
				<username><![CDATA[admin@192.168.6.26 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707475264</time>
				<username><![CDATA[admin@192.168.6.26 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707475249</tracker>
			<type>block</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<address>127.0.0.0/8</address>
			</source>
			<destination>
				<any></any>
			</destination>
			<log></log>
			<descr><![CDATA[block loopback]]></descr>
			<created>
				<time>1707475249</time>
				<username><![CDATA[admin@192.168.6.26 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707475276</time>
				<username><![CDATA[admin@192.168.6.26 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707475303</tracker>
			<type>block</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<address>224.0.0.0/3</address>
			</source>
			<destination>
				<any></any>
			</destination>
			<log></log>
			<descr><![CDATA[Block multicast]]></descr>
			<updated>
				<time>1707475303</time>
				<username><![CDATA[admin@192.168.6.26 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707475303</time>
				<username><![CDATA[admin@192.168.6.26 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707475589</tracker>
			<type>block</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<address>192.0.2.0/24</address>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[block doc network]]></descr>
			<created>
				<time>1707475589</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707475604</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707475666</tracker>
			<type>block</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<address>255.255.255.255</address>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[Block broadcast]]></descr>
			<updated>
				<time>1707475666</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707475666</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707475686</tracker>
			<type>block</type>
			<interface>wan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<address>0.0.0.0</address>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[block invalid IP]]></descr>
			<updated>
				<time>1707475686</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707475686</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707408448</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>49</port>
			</destination>
			<descr><![CDATA[AD: 	TACACS Login Host Protocol]]></descr>
			<updated>
				<time>1707408448</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707408448</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707388438</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>53</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : DNS]]></descr>
			<created>
				<time>1707388438</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390523</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707401870</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>67-68</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD: DHCP ports]]></descr>
			<updated>
				<time>1707401870</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707401870</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707391327</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>80</port>
			</destination>
			<descr><![CDATA[HTTP]]></descr>
			<updated>
				<time>1707391327</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707391327</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707387864</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>88</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Kerberos]]></descr>
			<created>
				<time>1707387864</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390422</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707402684</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>123</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD: NTP]]></descr>
			<created>
				<time>1707402684</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707402700</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707422012</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>135</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Port RPC (appel proc&eacute;dures &agrave; distance &amp; exchange)]]></descr>
			<updated>
				<time>1707422012</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707422012</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707387085</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>137-139</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : NETBIOS pour File &amp; Print Sharing Windows]]></descr>
			<created>
				<time>1707387085</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390242</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707388262</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>155</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : NetScaler pour Auth et Privil&egrave;ges]]></descr>
			<created>
				<time>1707388262</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707408227</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707387786</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>389</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Protocole Internet utilis&eacute; par AD]]></descr>
			<created>
				<time>1707387786</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707464937</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707388536</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>443</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : HTTPS]]></descr>
			<created>
				<time>1707388536</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390550</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707387516</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>445</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Acc&egrave;s direct au r&eacute;seau MS TCP-IP]]></descr>
			<created>
				<time>1707387516</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390320</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707388133</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>464</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Kerberos V5]]></descr>
			<created>
				<time>1707388133</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390464</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707387661</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>AD</address>
				<port>636</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Acc&egrave;s L&eacute;ger sur TLS/SSL]]></descr>
			<created>
				<time>1707387661</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390350</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707408493</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>49</port>
			</destination>
			<descr><![CDATA[AD: 	TACACS Login Host Protocol]]></descr>
			<updated>
				<time>1707408493</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707408493</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390878</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>53</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : DNS]]></descr>
			<created>
				<time>1707388438</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707391036</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707401905</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>67-68</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD: DHCP ports]]></descr>
			<updated>
				<time>1707401905</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707401905</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707391394</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>80</port>
			</destination>
			<descr><![CDATA[HTTP]]></descr>
			<created>
				<time>1707391394</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707391419</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390875</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>88</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Kerberos]]></descr>
			<created>
				<time>1707387864</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707391004</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707402772</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>123</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD: NTP]]></descr>
			<updated>
				<time>1707402772</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707402772</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390871</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>135</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Port RPC (appel proc&eacute;dures &agrave; distance &amp; exchange)]]></descr>
			<created>
				<time>1707387304</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390958</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390870</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>137-139</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : NETBIOS pour File &amp; Print Sharing Windows]]></descr>
			<created>
				<time>1707387085</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390893</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707408240</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>155</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : NetScaler pour Auth et Privil&egrave;ges]]></descr>
			<updated>
				<time>1707408240</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707408240</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390874</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>389</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Protocole Internet utilis&eacute; par AD]]></descr>
			<created>
				<time>1707387786</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390995</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390879</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>443</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : HTTPS]]></descr>
			<created>
				<time>1707388536</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707391045</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390872</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>445</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Acc&egrave;s direct au r&eacute;seau MS TCP-IP]]></descr>
			<created>
				<time>1707387516</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390971</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390876</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>464</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Kerberos V5]]></descr>
			<created>
				<time>1707388133</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707391014</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707390873</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_IT</address>
			</source>
			<destination>
				<address>AD</address>
				<port>636</port>
			</destination>
			<log></log>
			<descr><![CDATA[AD : Acc&egrave;s L&eacute;ger sur TLS/SSL]]></descr>
			<created>
				<time>1707387661</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707390981</time>
				<username><![CDATA[admin@192.168.6.22 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707409792</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.0</address>
				<port>80</port>
			</destination>
			<descr><![CDATA[Autorisation au LAN site A &agrave; joindre le VLAN serveur du site B en HTTP]]></descr>
			<created>
				<time>1707409792</time>
				<username><![CDATA[admin@192.168.6.26 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707425118</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707409338</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>AD</address>
			</source>
			<destination>
				<address>10.0.0.0</address>
				<port>88</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation pour l&#039;AD &agrave; joindre le LAN du site A]]></descr>
			<created>
				<time>1707409338</time>
				<username><![CDATA[admin@192.168.6.14 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707422381</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707410070</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.0</address>
				<port>123</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation du LAN du site B &agrave; joindre le Vlan_Server du site A]]></descr>
			<created>
				<time>1707410070</time>
				<username><![CDATA[admin@192.168.6.26 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707422498</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707422147</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>135</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation du LAN du site B &agrave; se connecter &agrave; l&#039;AD du site A sur le port 135]]></descr>
			<created>
				<time>1707422147</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707465090</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707422739</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>137-139</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation du LAN du site A &agrave; joindre l&#039;AD au niveau du NETBIOS pour File &amp; Print Sharing Windows]]></descr>
			<updated>
				<time>1707422739</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707422739</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707422941</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>389</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation du VLAN su site A &agrave; joindre l&#039;AD du site B pour ce qui est du protocole Internet utilis&eacute; par AD]]></descr>
			<created>
				<time>1707422941</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707465102</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707423052</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>443</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation du LAN du site A &agrave; joindre l&#039;AD du site B en HTTPS]]></descr>
			<updated>
				<time>1707423052</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707423052</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707423464</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>445</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation du LAN du site A &agrave;. acc&eacute;der &agrave; l&#039;AD du site B concernant l&#039;acc&egrave;s direct au r&eacute;seau MS TCP-IP]]></descr>
			<updated>
				<time>1707423464</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707423464</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707424177</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>464</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation du LAN du site A &agrave; joindre l&#039;AD du site B sur le port de Kerberos V5]]></descr>
			<updated>
				<time>1707424177</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707424177</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707424527</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>636</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation au LAN du site A &agrave; joindre l&#039;AD sur le port LDAP 636 afin de permettre s&eacute;curiser les communications entre les clients LDAP su site A et l&#039;AD en chiffrant la session avec SSL]]></descr>
			<created>
				<time>1707424527</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707425294</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707464662</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>49</port>
			</destination>
			<descr><![CDATA[Autorisation au LAN du site B &agrave; joindre l&#039;AD du site A concernent le TACACS Login Host Protocol]]></descr>
			<updated>
				<time>1707464662</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707464662</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707464817</tracker>
			<type>pass</type>
			<interface>lan</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>VLAN_LAN</address>
			</source>
			<destination>
				<address>10.1.0.1</address>
				<port>155</port>
			</destination>
			<log></log>
			<descr><![CDATA[Autorisation au LAN du site B &agrave; joindre le L&#039;AD du site A sur le port 155 concernent le NetScaler pour Auth et Privil&egrave;ges]]></descr>
			<updated>
				<time>1707464817</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707464817</time>
				<username><![CDATA[admin@192.168.6.18 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<type>pass</type>
			<ipprotocol>inet</ipprotocol>
			<descr><![CDATA[Default allow LAN to any rule]]></descr>
			<interface>lan</interface>
			<tracker>0100000101</tracker>
			<source>
				<network>lan</network>
			</source>
			<destination>
				<any></any>
			</destination>
		</rule>
		<rule>
			<type>pass</type>
			<ipprotocol>inet6</ipprotocol>
			<descr><![CDATA[Default allow LAN IPv6 to any rule]]></descr>
			<interface>lan</interface>
			<tracker>0100000102</tracker>
			<source>
				<network>lan</network>
			</source>
			<destination>
				<any></any>
			</destination>
		</rule>
		<rule>
			<id></id>
			<tracker>1707478578</tracker>
			<type>pass</type>
			<interface>enc0</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<address>192.168.2.1</address>
			</destination>
			<descr><![CDATA[IPSec vers AD]]></descr>
			<updated>
				<time>1707478578</time>
				<username><![CDATA[admin@192.168.6.58 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707478578</time>
				<username><![CDATA[admin@192.168.6.58 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707383998</tracker>
			<type>pass</type>
			<interface>openvpn</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>icmp</protocol>
			<icmptype>any</icmptype>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<updated>
				<time>1707383998</time>
				<username><![CDATA[admin@192.168.4.100 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707383998</time>
				<username><![CDATA[admin@192.168.4.100 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707316638</tracker>
			<type>pass</type>
			<interface>openvpn</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<updated>
				<time>1707316638</time>
				<username><![CDATA[admin@192.168.4.100 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707316638</time>
				<username><![CDATA[admin@192.168.4.100 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707232733</tracker>
			<type>pass</type>
			<interface>openvpn</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<address>192.168.6.0/24</address>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr><![CDATA[Allow OpenVPN]]></descr>
			<updated>
				<time>1707232733</time>
				<username><![CDATA[admin@10.0.0.137 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707232733</time>
				<username><![CDATA[admin@10.0.0.137 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707406552</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>192.168.5.2</address>
			</source>
			<destination>
				<address>192.168.2.3</address>
				<port>5432</port>
			</destination>
			<log></log>
			<descr><![CDATA[Web vers DB]]></descr>
			<created>
				<time>1707406552</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707406691</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707407235</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp</protocol>
			<source>
				<address>192.168.5.2</address>
			</source>
			<destination>
				<address>192.168.2.2</address>
				<port>514</port>
			</destination>
			<log></log>
			<descr><![CDATA[Web vers monitoring]]></descr>
			<created>
				<time>1707407235</time>
				<username><![CDATA[admin@192.168.6.42 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707477608</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707391297</tracker>
			<type>pass</type>
			<interface>opt1</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<created>
				<time>1707391297</time>
				<username><![CDATA[admin@192.168.6.38 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707478000</time>
				<username><![CDATA[admin@192.168.6.58 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707477459</tracker>
			<type>pass</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>tcp/udp</protocol>
			<source>
				<address>192.168.2.2</address>
			</source>
			<destination>
				<address>192.168.5.2</address>
				<port>514</port>
			</destination>
			<log></log>
			<descr><![CDATA[Nginx vers monitoring]]></descr>
			<created>
				<time>1707477459</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</created>
			<updated>
				<time>1707477641</time>
				<username><![CDATA[admin@192.168.6.6 (Local Database)]]></username>
			</updated>
		</rule>
		<rule>
			<id></id>
			<tracker>1707406346</tracker>
			<type>pass</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<updated>
				<time>1707406346</time>
				<username><![CDATA[admin@192.168.6.38 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707406346</time>
				<username><![CDATA[admin@192.168.6.38 (Local Database)]]></username>
			</created>
		</rule>
		<rule>
			<id></id>
			<tracker>1707420616</tracker>
			<type>pass</type>
			<interface>opt2</interface>
			<ipprotocol>inet</ipprotocol>
			<tag></tag>
			<tagged></tagged>
			<max></max>
			<max-src-nodes></max-src-nodes>
			<max-src-conn></max-src-conn>
			<max-src-states></max-src-states>
			<statetimeout></statetimeout>
			<statetype><![CDATA[keep state]]></statetype>
			<os></os>
			<protocol>icmp</protocol>
			<icmptype>any</icmptype>
			<source>
				<any></any>
			</source>
			<destination>
				<any></any>
			</destination>
			<descr></descr>
			<updated>
				<time>1707420616</time>
				<username><![CDATA[admin@192.168.6.10 (Local Database)]]></username>
			</updated>
			<created>
				<time>1707420616</time>
				<username><![CDATA[admin@192.168.6.10 (Local Database)]]></username>
			</created>
		</rule>
		<separator>
			<openvpn></openvpn>
			<wan>
				<sep0>
					<row>fr0</row>
					<text><![CDATA[OpenVPN]]></text>
					<color>bg-info</color>
					<if>wan</if>
				</sep0>
				<sep1>
					<row>fr2</row>
					<text><![CDATA[ALLOWED SERVICES]]></text>
					<color>bg-success</color>
					<if>wan</if>
				</sep1>
				<sep2>
					<row>fr5</row>
					<text><![CDATA[BLOCK ANY]]></text>
					<color>bg-danger</color>
					<if>wan</if>
				</sep2>
			</wan>
			<opt2></opt2>
			<lan>
				<sep0>
					<row>fr0</row>
					<text><![CDATA[Permit]]></text>
					<color>bg-success</color>
					<if>lan</if>
				</sep0>
				<sep1>
					<row>fr0</row>
					<text><![CDATA[VLAN_LAN]]></text>
					<color>bg-info</color>
					<if>lan</if>
				</sep1>
				<sep2>
					<row>fr14</row>
					<text><![CDATA[VLAN_IT]]></text>
					<color>bg-info</color>
					<if>lan</if>
				</sep2>
				<sep3>
					<row>fr28</row>
					<text><![CDATA[VPN SITE TO SITE]]></text>
					<color>bg-warning</color>
					<if>lan</if>
				</sep3>
				<sep4>
					<row>fr40</row>
					<text><![CDATA[Deny ]]></text>
					<color>bg-danger</color>
					<if>lan</if>
				</sep4>
			</lan>
			<opt1>
				<sep0>
					<row>fr0</row>
					<text><![CDATA[PERMIT]]></text>
					<color>bg-success</color>
					<if>opt1</if>
				</sep0>
				<sep1>
					<row>fr2</row>
					<text><![CDATA[BLOCK ANY]]></text>
					<color>bg-danger</color>
					<if>opt1</if>
				</sep1>
			</opt1>
			<enc0></enc0>
		</separator>
	</filter>
	<ipsec>
		<client></client>
		<phase1>
			<ikeid>1</ikeid>
			<iketype>ikev2</iketype>
			<interface>wan</interface>
			<remote-gateway>193.190.65.85</remote-gateway>
			<protocol>inet</protocol>
			<myid_type>myaddress</myid_type>
			<myid_data></myid_data>
			<peerid_type>peeraddress</peerid_type>
			<peerid_data></peerid_data>
			<encryption>
				<item>
					<encryption-algorithm>
						<name>aes256gcm</name>
						<keylen>128</keylen>
					</encryption-algorithm>
					<hash-algorithm>sha256</hash-algorithm>
					<prf-algorithm>sha256</prf-algorithm>
					<dhgroup>14</dhgroup>
				</item>
			</encryption>
			<lifetime>28800</lifetime>
			<rekey_time></rekey_time>
			<reauth_time></reauth_time>
			<rand_time></rand_time>
			<pre-shared-key>f94fcc306ea4e990a05cf8ec9ed4db6c29c3976184de6cb2b0ddce25</pre-shared-key>
			<private-key></private-key>
			<certref></certref>
			<pkcs11certref></pkcs11certref>
			<pkcs11pin></pkcs11pin>
			<caref></caref>
			<authentication_method>pre_shared_key</authentication_method>
			<descr><![CDATA[tunnel site B]]></descr>
			<nat_traversal>on</nat_traversal>
			<mobike>off</mobike>
			<startaction></startaction>
			<closeaction></closeaction>
			<dpd_delay>10</dpd_delay>
			<dpd_maxfail>5</dpd_maxfail>
		</phase1>
		<phase2>
			<ikeid>1</ikeid>
			<uniqid>65c4e450e4578</uniqid>
			<mode>tunnel</mode>
			<reqid>1</reqid>
			<localid>
				<type>lan</type>
			</localid>
			<remoteid>
				<type>network</type>
				<address>10.0.0.0</address>
				<netbits>24</netbits>
			</remoteid>
			<protocol>esp</protocol>
			<encryption-algorithm-option>
				<name>aes256gcm</name>
				<keylen>128</keylen>
			</encryption-algorithm-option>
			<pfsgroup>14</pfsgroup>
			<lifetime>3600</lifetime>
			<rekey_time></rekey_time>
			<rand_time></rand_time>
			<pinghost></pinghost>
			<keepalive>disabled</keepalive>
			<descr><![CDATA[P2-LAN du site A]]></descr>
		</phase2>
		<phase2>
			<ikeid>1</ikeid>
			<uniqid>65c4e7dda09be</uniqid>
			<mode>tunnel</mode>
			<reqid>2</reqid>
			<localid>
				<type>network</type>
				<address>192.168.2.0</address>
				<netbits>24</netbits>
			</localid>
			<remoteid>
				<type>network</type>
				<address>10.1.0.0</address>
				<netbits>24</netbits>
			</remoteid>
			<protocol>esp</protocol>
			<encryption-algorithm-option>
				<name>aes256gcm</name>
				<keylen>128</keylen>
			</encryption-algorithm-option>
			<pfsgroup>14</pfsgroup>
			<lifetime>3600</lifetime>
			<rekey_time></rekey_time>
			<rand_time></rand_time>
			<pinghost></pinghost>
			<keepalive>disabled</keepalive>
			<descr><![CDATA[P2-VLAN-SERVEUR site B]]></descr>
		</phase2>
	</ipsec>
	<aliases>
		<alias>
			<name>AD</name>
			<type>host</type>
			<address>192.168.2.1</address>
			<descr><![CDATA[AD quoi]]></descr>
			<detail><![CDATA[Entry added Thu, 08 Feb 2024 10:07:19 +0000]]></detail>
		</alias>
		<alias>
			<name>VLAN_LAN</name>
			<type>network</type>
			<address>192.168.1.0/24</address>
			<descr></descr>
			<detail><![CDATA[Entry added Thu, 08 Feb 2024 10:27:51 +0000]]></detail>
		</alias>
		<alias>
			<name>VLAN_IT</name>
			<type>network</type>
			<address>192.168.3.0/24</address>
			<descr></descr>
			<detail><![CDATA[Entry added Thu, 08 Feb 2024 11:02:02 +0000]]></detail>
		</alias>
	</aliases>
	<proxyarp></proxyarp>
	<cron>
		<item>
			<minute>*/1</minute>
			<hour>*</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/sbin/newsyslog</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>3</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/etc/rc.periodic daily</command>
		</item>
		<item>
			<minute>15</minute>
			<hour>4</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>6</wday>
			<who>root</who>
			<command>/etc/rc.periodic weekly</command>
		</item>
		<item>
			<minute>30</minute>
			<hour>5</hour>
			<mday>1</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/etc/rc.periodic monthly</command>
		</item>
		<item>
			<minute>1,31</minute>
			<hour>0-5</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 adjkerntz -a</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>3</hour>
			<mday>1</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_bogons.sh</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>1</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.dyndns.update</command>
		</item>
		<item>
			<minute>*/60</minute>
			<hour>*</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /usr/local/sbin/expiretable -v -t 3600 virusprot</command>
		</item>
		<item>
			<minute>30</minute>
			<hour>12</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_urltables</command>
		</item>
		<item>
			<minute>1</minute>
			<hour>0</hour>
			<mday>*</mday>
			<month>*</month>
			<wday>*</wday>
			<who>root</who>
			<command>/usr/bin/nice -n20 /etc/rc.update_pkg_metadata</command>
		</item>
	</cron>
	<wol></wol>
	<rrd>
		<enable></enable>
		<category>left=system-processor&amp;right=&amp;resolution=300&amp;timePeriod=-1d&amp;startDate=&amp;endDate=&amp;startTime=0&amp;endTime=0&amp;graphtype=line&amp;invert=true&amp;refresh-interval=0</category>
	</rrd>
	<widgets>
		<sequence>system_information:col1:open:0,disks:col1:open:0,interfaces:col2:open:0,openvpn:col2:open:0</sequence>
		<period>10</period>
	</widgets>
	<openvpn>
		<openvpn-server>
			<vpnid>1</vpnid>
			<mode>server_tls_user</mode>
			<authmode>Local Database</authmode>
			<protocol>UDP4</protocol>
			<dev_mode>tun</dev_mode>
			<interface>wan</interface>
			<ipaddr></ipaddr>
			<local_port>1194</local_port>
			<description><![CDATA[Server VPN]]></description>
			<custom_options></custom_options>
			<tls>Iw0KIyAyMDQ4IGJpdCBPcGVuVlBOIHN0YXRpYyBrZXkNCiMNCi0tLS0tQkVHSU4gT3BlblZQTiBTdGF0aWMga2V5IFYxLS0tLS0NCmQzMjlmNmMxMDUyNDIxN2ZiNGRmYmEyMTNjN2RhODdiDQo4NTBiNGY2MmNjMjllZTA4MjJmYTg5MTU1MzM1NmM1OQ0KYzBkMmE4MmUwMjJmMGVjYjIyNDVjMTM0NWQzNmNmZDkNCjE0YWRhOTAzNWVkZWRiM2I3YjkzNzgyZGQ4NzcwOTc1DQo5OThjMmM1N2I3NjkyZmYwYjQ5YWVkNTU3ODZjMDlmMA0KNGFiNzMyOTc5MDYxZTNhZGZmODhiOWZlYjZlM2UwNTUNCmY3MzE3ZDRiNDBkNTY2YTM1MDM3OGI4ZDUxYjBmYTg3DQowNzk3ZDllNDJmNmRlMGI3N2Q3ZWJiNTEzNzAzYTAwNg0KZDI2MTM0Yzg3MjBkMTEyNmUwZjU0YWUzOGI2NjI0NjENCjM0NjNmNTJkY2U1NzI2YmQ0MjQ1YmQwYWE1YmYyMTIwDQo0YzIzNGVhNzM5OGMyMzU4NzA2MWFjY2VhZjRkMDE4MA0KYjI3Yjg5YjMxYTNjZWZjNmY3YTE4N2Y5MGEyN2I0ZDkNCmY2MTA3MDEwMTM3ZWQzYjczZWY1ZDVmYjI3Y2E1ZjViDQpjNDJlYTQ3YzkyZWNlMDAyNTE3NjJhOGViMWY3Y2UzYQ0KZTQ4ZDZkMGEyMjAzN2MxYmY3MWVmYWUzOTc3MzJkMDgNCjM1OGFkZWEwNzY3NmZjMzgwMTAxMjliZjU4ODE2NTM3DQotLS0tLUVORCBPcGVuVlBOIFN0YXRpYyBrZXkgVjEtLS0tLQ0K</tls>
			<tls_type>auth</tls_type>
			<tlsauth_keydir>default</tlsauth_keydir>
			<caref>65c240054696a</caref>
			<crlref></crlref>
			<ocspurl></ocspurl>
			<certref>65c2406e56851</certref>
			<dh_length>4096</dh_length>
			<ecdh_curve>none</ecdh_curve>
			<cert_depth>1</cert_depth>
			<strictusercn></strictusercn>
			<remote_cert_tls></remote_cert_tls>
			<data_ciphers_fallback>AES-256-CBC</data_ciphers_fallback>
			<digest>SHA512</digest>
			<engine>none</engine>
			<tunnel_network>192.168.6.0/24</tunnel_network>
			<tunnel_networkv6></tunnel_networkv6>
			<remote_network></remote_network>
			<remote_networkv6></remote_networkv6>
			<gwredir></gwredir>
			<gwredir6></gwredir6>
			<local_network>192.168.4.0/24,192.168.2.0/24,192.168.5.0/24</local_network>
			<local_networkv6></local_networkv6>
			<maxclients></maxclients>
			<connlimit></connlimit>
			<allow_compression>no</allow_compression>
			<compression></compression>
			<compression_push></compression_push>
			<passtos></passtos>
			<client2client></client2client>
			<dynamic_ip>yes</dynamic_ip>
			<topology>net30</topology>
			<serverbridge_dhcp></serverbridge_dhcp>
			<serverbridge_interface>none</serverbridge_interface>
			<serverbridge_routegateway></serverbridge_routegateway>
			<serverbridge_dhcp_start></serverbridge_dhcp_start>
			<serverbridge_dhcp_end></serverbridge_dhcp_end>
			<username_as_common_name><![CDATA[disabled]]></username_as_common_name>
			<udp_fast_io>yes</udp_fast_io>
			<exit_notify>none</exit_notify>
			<sndrcvbuf></sndrcvbuf>
			<netbios_enable></netbios_enable>
			<netbios_ntype>0</netbios_ntype>
			<netbios_scope></netbios_scope>
			<create_gw>v4only</create_gw>
			<verbosity_level>1</verbosity_level>
			<duplicate_cn></duplicate_cn>
			<data_ciphers>AES-256-GCM,AES-128-GCM,CHACHA20-POLY1305</data_ciphers>
			<ping_method>keepalive</ping_method>
			<keepalive_interval>10</keepalive_interval>
			<keepalive_timeout>60</keepalive_timeout>
			<ping_seconds>10</ping_seconds>
			<ping_push></ping_push>
			<ping_action>ping_restart</ping_action>
			<ping_action_seconds>60</ping_action_seconds>
			<ping_action_push></ping_action_push>
			<inactive_seconds>300</inactive_seconds>
		</openvpn-server>
	</openvpn>
	<dnshaper>
	</dnshaper>
	<unbound>
		<enable></enable>
		<dnssec></dnssec>
		<active_interface></active_interface>
		<outgoing_interface></outgoing_interface>
		<custom_options></custom_options>
		<hideidentity></hideidentity>
		<hideversion></hideversion>
		<dnssecstripped></dnssecstripped>
		<hosts>
			<host>www</host>
			<domain>bolt.mom</domain>
			<ip>193.190.65.86</ip>
			<descr><![CDATA[proxy record]]></descr>
			<aliases></aliases>
		</hosts>
	</unbound>
	<vlans>
		<vlan>
			<if>vtnet1</if>
			<tag>1</tag>
			<vlanif>vtnet1.1</vlanif>
		</vlan>
	</vlans>
	<qinqs></qinqs>
	<revision>
		<time>1707479226</time>
		<description><![CDATA[admin@192.168.6.58 (Local Database): Firewall: Rules - saved/edited a firewall rule.]]></description>
		<username><![CDATA[admin@192.168.6.58 (Local Database)]]></username>
	</revision>
	<gateways>
		<gateway_item>
			<interface>wan</interface>
			<gateway>192.168.4.254</gateway>
			<name>WANGW</name>
			<weight>1</weight>
			<ipprotocol>inet</ipprotocol>
			<descr><![CDATA[Interface wan Gateway]]></descr>
			<gw_down_kill_states></gw_down_kill_states>
		</gateway_item>
		<defaultgw4>WANGW</defaultgw4>
		<defaultgw6></defaultgw6>
	</gateways>
	<captiveportal></captiveportal>
	<dnsmasq></dnsmasq>
	<ntpd>
		<gps></gps>
	</ntpd>
	<cert>
		<refid>65c2300db7e0a</refid>
		<descr><![CDATA[GUI default (65c2300db7e0a)]]></descr>
		<type>server</type>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUViekNDQTFlZ0F3SUJBZ0lJYWNjT3pxdjV2OU13RFFZSktvWklodmNOQVFFTEJRQXdWakUwTURJR0ExVUUKQ2hNcmNHWlRaVzV6WlNCSFZVa2daR1ZtWVhWc2RDQlRaV3htTFZOcFoyNWxaQ0JEWlhKMGFXWnBZMkYwWlRFZQpNQndHQTFVRUF4TVZjR1pUWlc1elpTMDJOV015TXpBd1pHSTNaVEJoTUI0WERUSTBNREl3TmpFek1URTBNbG9YCkRUSTFNRE14TURFek1URTBNbG93VmpFME1ESUdBMVVFQ2hNcmNHWlRaVzV6WlNCSFZVa2daR1ZtWVhWc2RDQlQKWld4bUxWTnBaMjVsWkNCRFpYSjBhV1pwWTJGMFpURWVNQndHQTFVRUF4TVZjR1pUWlc1elpTMDJOV015TXpBdwpaR0kzWlRCaE1JSUJJakFOQmdrcWhraUc5dzBCQVFFRkFBT0NBUThBTUlJQkNnS0NBUUVBNWZ3d0FKdk1NendsCll5L2dQbi9lRjNTYmw4M1V4UEJZcnh4TVNaS2FtL0JmdDIrM3VUOGZ4bXRNQlpZeHluNVZ4b3pIZkZzYjYzTUgKTHBJWnNsVFl3bFVFSmk5dHRMcGNpeUNEbC9vZ0dmcEV4U0VPVXozVTM2OVovQ2E5MjJSR0tuakN0aEZvclhvbAp1L1BrS3VENnR4SXdmbVdjeWE5WjBIdmVBWWpVVklDQmJhVDdWaHhYOCtSWHk4Wi91WGZpUVRUdGNsWVp5YlQrClduRmN4MGN0TGk5cGI4OHFpc0t3U1FnQk90SENNZ3dzMTlQSDJSekcxQkZoN29mdVdaekJaZjk0d1VvUVBVZlAKOFB2Z1did0NRV0lxV0YyNlpIODBnVjdxQmxCTUU3eEdYQlE5VitDNnJpUFZnTFY1dktkVi82Z3JRM3FFQ2VKbwp4OTFLcVF2VDB3SURBUUFCbzRJQlB6Q0NBVHN3Q1FZRFZSMFRCQUl3QURBUkJnbGdoa2dCaHZoQ0FRRUVCQU1DCkJrQXdDd1lEVlIwUEJBUURBZ1dnTURNR0NXQ0dTQUdHK0VJQkRRUW1GaVJQY0dWdVUxTk1JRWRsYm1WeVlYUmwKWkNCVFpYSjJaWElnUTJWeWRHbG1hV05oZEdVd0hRWURWUjBPQkJZRUZDcFEweklSeVpET0hEZkNmYW5yWmIvegppdmFxTUc4R0ExVWRJd1JvTUdhaFdxUllNRll4TkRBeUJnTlZCQW9USzNCbVUyVnVjMlVnUjFWSklHUmxabUYxCmJIUWdVMlZzWmkxVGFXZHVaV1FnUTJWeWRHbG1hV05oZEdVeEhqQWNCZ05WQkFNVEZYQm1VMlZ1YzJVdE5qVmoKTWpNd01HUmlOMlV3WVlJSWFjY096cXY1djlNd0p3WURWUjBsQkNBd0hnWUlLd1lCQlFVSEF3RUdDQ3NHQVFVRgpCd01DQmdnckJnRUZCUWdDQWpBZ0JnTlZIUkVFR1RBWGdoVndabE5sYm5ObExUWTFZekl6TURCa1lqZGxNR0V3CkRRWUpLb1pJaHZjTkFRRUxCUUFEZ2dFQkFIS3gvUHh5NkFjQ2pHTkVXYVVGR0JuZFhDOWRoSUVObVJSNGh0K1EKSlBBSmRxamVGbmF3R3dUUHpVQ0RnS3RSWTJOMkxORDhmU2ZSdU1PWk5LamFwY0FUcDZnOXZIZmRMb0d4MVJoQgpBN1BublBMNkh3SDVvcXZtMWZFNFRtMmtXaGVaL3g0ZjVDM1k3a3F5WnViNVU3T2dGdmplN3lhc1hHamVLVlhGCmowckZ0cmVCSVlZRXJWeE51V3hEWkdDT3k4a3dJMDl2N09Wam1NTnlZdWhnREd0a0dNM3FzREdJakVuNXp5UEUKRG0yL1k2ZDJtU0pCS2FpYWIxZEtpNnRpMzlKc3VzUHdXcU1aMW9UNmk2S3dIV2wyMUdvSlVtTXUxVkpqV25vUgpLZEFjT21obHhQa1p3WE00b1Y1N2pGYXAxeGtmM0RxVm0wMjZ3emtSaDNlSmJsZz0KLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQo=</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCk1JSUV2QUlCQURBTkJna3Foa2lHOXcwQkFRRUZBQVNDQktZd2dnU2lBZ0VBQW9JQkFRRGwvREFBbTh3elBDVmoKTCtBK2Y5NFhkSnVYemRURThGaXZIRXhKa3BxYjhGKzNiN2U1UHgvR2Ewd0ZsakhLZmxYR2pNZDhXeHZyY3djdQpraG15Vk5qQ1ZRUW1MMjIwdWx5TElJT1graUFaK2tURklRNVRQZFRmcjFuOEpyM2JaRVlxZU1LMkVXaXRlaVc3CjgrUXE0UHEzRWpCK1paekpyMW5RZTk0QmlOUlVnSUZ0cFB0V0hGZno1RmZMeG4rNWQrSkJOTzF5VmhuSnRQNWEKY1Z6SFJ5MHVMMmx2enlxS3dyQkpDQUU2MGNJeURDelgwOGZaSE1iVUVXSHVoKzVabk1GbC8zakJTaEE5UjgvdworK0JadkFKQllpcFlYYnBrZnpTQlh1b0dVRXdUdkVaY0ZEMVg0THF1STlXQXRYbThwMVgvcUN0RGVvUUo0bWpICjNVcXBDOVBUQWdNQkFBRUNnZ0VBSTV0RVNVdlZ0UmI2U04xNEwrVDNHeFdNSTFnVU9YdG1sNUhmZzhLRldtQkEKU1hPcjg2dkF2U1VPaTR6aDM1Sm9zRWxLZDBmWnpqMnNYbnJ6TElkeldiNzAyZjZjMHc3SlZpYnVDTUVLYUVzMQppM21mTUtjUmhxSXM0ZHVUcUZ4aGVxRGdzSFNJaXRjdThXY0VxOWpTS0RiU09EZCtLMEdSTzdSNXZpNFRoWk5tCmhGSlpweW5BOVJzTklSSWVoaE9LTFMvNnd5bTZyNFdHYTJyeFJkb3B5ZUhCNkk2RzNMQkFCZXk4M3lvN1FKSXkKZFNGY0YydmhjOXowVkxTbnFucXN1SUxBWmI0TXZDNWpGd1VrbUk5YmVjZXp5MS9aY1NKKzRHMS9ReGhUVGErWApRbHJiSVBUVzNldGErMnpzTkczMk9uL0RPOURzakFoMHA0TTcwTjdUaFFLQmdRRDhzbEF0bEhMWkxzd1YrMlR3CjdOR09zTThncnBhUGdGeHY0YjQxd0hVbEhsdHBKaE0veFd5REpLRkNtNmNRYXFsTGErbmx0bnNVKzFJcjUvSGkKUS9CS3Z3azBCdGhDUnhKcWhXekVQbHptR2pKU1dxYzlFbnRVa25oQ1YxNm5LWlVtS29wcHV4NUJOdlFUZ3Y3bQprMEo0M1d4MXpiQk9qMGl4RWZqT0x3UjIzd0tCZ1FEby9kMzdYMmVkbXQ4YXQyakw2a0dHVW1QYnYzV1JpK2swCktTb2ZHTXgyOHJ5Qkd6eHhVYXBHeFpkMC9VWUNKN3JPeEoyWC9SMWdqNVRJQVMvcStxRjRlZ285bWRLd2t6MUcKR1ZjSVNJajZsOXg3RFpSQnJSa3VkdlYva0pPemtyNnZuZkFTdDk3WnViMFp6NWd1ZTg0SVdyWXZEbER1RUw4UgpBNlNMVHp3RmpRS0JnREw1TlRzOGlyNU10bFpvMDcvVnhaL25BcUV4RnFYejJyR204OXViNndXRnppS3p6NFk1CnFOMzdjWndpRWQwNTV0U1QvQ2FlWE0ycXRMU3VvUmhuWS8xdjg4ZE82aWpVZFY2UGM1VlNqeUxMZmdNbXpqMS8Ka09sS2NuL1BhQVNJV3RITUd3ZWcrMFZrZEcvTEtPZ1NKSUtGQisvcmdma1c1aTd4MVNLaVVXQTVBb0dBYUphRgpUakR1aDE0ZEpwWU1jZlVQUXVlN01jckpVUE9ZVkxUaDFxSEFMdWtaMjI3SmZDam5vZXRTNk01RTNmVE5zOEdvCjZMQlR2cVBWYXM2MW51cXhEeTdoWi9Pa0UyV1ZET0dWSXYvRWxaRVVCUno4WDFyL3djN2V0MHZFTWNqKzFrQzAKb3dKdEJCbVBuSVdHejk3OWh0eUppYWdJaGtWNEw0QU9IZ2NNYjRVQ2dZQUd5WndHaVlONVB6VytxcEZpYmFLVgpwWWp3NWZxd0VoeitOcjRrTEp1SklyWHB1ci9iclgxWTBTZWJnQ0ZmV08wUjYxS1Mzd1hnN2hodGpCTUhOb2ZVCkp0eEp0cWt0Vi8yNktaTVk5alNuYkwvQnJQMWIvU1lMcGNZQ1BlMnBBZ0ZxSFUvWW1yVzRQV3pyOEVQdlp3T2kKTm5pZ1dyKzJ0eHRHUGhobVkybnhKQT09Ci0tLS0tRU5EIFBSSVZBVEUgS0VZLS0tLS0K</prv>
	</cert>
	<cert>
		<refid>65c2406e56851</refid>
		<descr><![CDATA[My OpenVPN Server Certificate]]></descr>
		<type>server</type>
		<caref>65c240054696a</caref>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUV4RENDQTZ5Z0F3SUJBZ0lCQWpBTkJna3Foa2lHOXcwQkFRMEZBREFZTVJZd0ZBWURWUVFERkExTmVWOVAKY0dWdVZsQk9YME5CTUI0WERUSTBNREl3TmpFME1qRXpObG9YRFRJMU1ESXdOVEUwTWpFek5sb3dIREVhTUJnRwpBMVVFQXhRUlRYbGZUM0JsYmxaUVRsOVRaWEoyWlhJd2dnSWlNQTBHQ1NxR1NJYjNEUUVCQVFVQUE0SUNEd0F3CmdnSUtBb0lDQVFDdmlybFo5eU9rckZhRGMyWmNKTTVOenMyb3AxeW1QenhTTjltcW4yNytCUjg1YUhlNit6MEoKb2ppc0dDRCtUaktWVFdvbkVwQlZhWlVxQVZJLzZreFZqdTZWZHVGbTBUVlAvbkNpTU5CK1dCUGhiR2hXelhvbApCZDR4VkVFcDBvRElMTk92a3BTL1FzdGVrTXhkRFZVcE0zVXRWRGovOGljbGxPSytpKzlxZ1hmbWpDNFZXTE1lCnlxczBheVEveDE4WHE2VjY2MFpBSFU4SFhQUWpYc1E1U25jalZoc3JwRWYwU0FPRGJBVS85TmdmNlhEalBhbGoKRWljOXVScXdiK29iaVlZcWVWblJZMG9GV3FmcGxVdFpuK1poNWtMTWZSQ282U2hQc2NOZmlMUUV3Z29jeXREegpGOS9KblZYeVF4UFMyRDdhY3A0bS9xRnFDRjBCaG5sM3VjVDVZb3NDUW9LVHBqa21HQ1VVajhZVzQ2UWpsaHRLCmdwclM0eDBXeDFxelNrMHVCdTFCK2MzL2EwSTNyM2o0a3U1elFkcUFXU0poQ283TWRleXMxdVc4K2dtSnpiTTgKcjBzeGQzRjl4QTRlbHNlVUVRc2xuQTJSL3hmK041eUJzMTZvdWtyNWpneC80amcvR2ZXd2VTMHMxdjUzM0N3KwpRZEFsdm56eXBhTlA2WUw3cFBWN3F3L1JMUWdsVUpVa2VhUS84dUF4M3dZMzdTWVBROCs1bUNtZDVBYlJYcTNLClZtblJsUWJISjlsZ3oxWFdlNFNmZXkzMXBFUE5KZ1hBOC9TdzdKR1RiYjBYVHMrVHZwZW05eWFaY2tKQ0lIWEIKZ2RPWWlNUjhnYjZGMDVIUkR1eWNPcy9JV0RjUWtYSjFjRDBrTE1icHgySlV0d1I0N1g0Rmp3SURBUUFCbzRJQgpFekNDQVE4d0NRWURWUjBUQkFJd0FEQVJCZ2xnaGtnQmh2aENBUUVFQkFNQ0JrQXdDd1lEVlIwUEJBUURBZ1dnCk1ETUdDV0NHU0FHRytFSUJEUVFtRmlSUGNHVnVVMU5NSUVkbGJtVnlZWFJsWkNCVFpYSjJaWElnUTJWeWRHbG0KYVdOaGRHVXdIUVlEVlIwT0JCWUVGSkxrVHMvMGpDcnJxZmRPaFl5YVhjSUwyMWlZTUVjR0ExVWRJd1JBTUQ2QQpGTWlKZDgyeUwvYWhRaWNGNDRxRkhtVy9uaUhEb1J5a0dqQVlNUll3RkFZRFZRUURGQTFOZVY5UGNHVnVWbEJPClgwTkJnZ2hIR0NFaXZPSUtpVEFuQmdOVkhTVUVJREFlQmdnckJnRUZCUWNEQVFZSUt3WUJCUVVIQXdJR0NDc0cKQVFVRkNBSUNNQndHQTFVZEVRUVZNQk9DRVUxNVgwOXdaVzVXVUU1ZlUyVnlkbVZ5TUEwR0NTcUdTSWIzRFFFQgpEUVVBQTRJQkFRQ1VHRlVJMnZuOENWVFdPSmg3ZCtqdkxPV2xwY215bHpRRFBMUVU5RkJjNHdaM3I3NnI1TUhKCnNXVlhidUFxd09ZcjA3WEN2R3RWenhrbmhJc2xhY0RuN1YvanRtdVV0MGhqV0hibkJDOGFZa2h5ZDZ2bkFvWEgKWkg5a3pSQXBkNEdTRURHbzJVOXFSYmRzWS9hVmxuNFhockpyaElZTWhnV1h1VklzVXMyRkdhS2gvYTlFdjRkaApnbEFJdWRMbWhxWTBzOE5CMXBFdzBGN1oxaW5waXNqUnJRZExtMnlkQ3NZZmtTOGRQYlRFN1hMeHdWZUZoQ2VvCndzN0xBY29Gc1RFOURFRUt0dXNiMWk2YVZpQUNySlMwRnNPbkFjYjluTkI1WVI1K2VwdjQ4LzdTZkIvZ2NGcVYKTkRKbStCY052Qks4T0FHMm5yWHcwR1NTVW9FN0pURHkKLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQo=</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCk1JSUpRZ0lCQURBTkJna3Foa2lHOXcwQkFRRUZBQVNDQ1N3d2dna29BZ0VBQW9JQ0FRQ3ZpcmxaOXlPa3JGYUQKYzJaY0pNNU56czJvcDF5bVB6eFNOOW1xbjI3K0JSODVhSGU2K3owSm9qaXNHQ0QrVGpLVlRXb25FcEJWYVpVcQpBVkkvNmt4Vmp1NlZkdUZtMFRWUC9uQ2lNTkIrV0JQaGJHaFd6WG9sQmQ0eFZFRXAwb0RJTE5PdmtwUy9Rc3RlCmtNeGREVlVwTTNVdFZEai84aWNsbE9LK2krOXFnWGZtakM0VldMTWV5cXMwYXlRL3gxOFhxNlY2NjBaQUhVOEgKWFBRalhzUTVTbmNqVmhzcnBFZjBTQU9EYkFVLzlOZ2Y2WERqUGFsakVpYzl1UnF3YitvYmlZWXFlVm5SWTBvRgpXcWZwbFV0Wm4rWmg1a0xNZlJDbzZTaFBzY05maUxRRXdnb2N5dER6RjkvSm5WWHlReFBTMkQ3YWNwNG0vcUZxCkNGMEJobmwzdWNUNVlvc0NRb0tUcGprbUdDVVVqOFlXNDZRamxodEtncHJTNHgwV3gxcXpTazB1QnUxQitjMy8KYTBJM3IzajRrdTV6UWRxQVdTSmhDbzdNZGV5czF1VzgrZ21KemJNOHIwc3hkM0Y5eEE0ZWxzZVVFUXNsbkEyUgoveGYrTjV5QnMxNm91a3I1amd4LzRqZy9HZld3ZVMwczF2NTMzQ3crUWRBbHZuenlwYU5QNllMN3BQVjdxdy9SCkxRZ2xVSlVrZWFRLzh1QXgzd1kzN1NZUFE4KzVtQ21kNUFiUlhxM0tWbW5SbFFiSEo5bGd6MVhXZTRTZmV5MzEKcEVQTkpnWEE4L1N3N0pHVGJiMFhUcytUdnBlbTl5YVpja0pDSUhYQmdkT1lpTVI4Z2I2RjA1SFJEdXljT3MvSQpXRGNRa1hKMWNEMGtMTWJweDJKVXR3UjQ3WDRGandJREFRQUJBb0lDQUQ1emNJQ29zMVlNOTlSWk5GUFl4a3FaCkpjSjRGRGFTN2E5a2JqeE03MHhRM3l4cDFackFjaFVnME4rc3orUVpSdGFtRFh0c0Y4eERQVTJOM2NpZVh0emIKZGxiWFRkWnAzSGtpa01pcTdDbmV4T2ZnVFBpQXJwRklWcVdmRDNYRkRZcnBvNy9sT3FVV3FzcHdZanhDbDRjSwpad2dpM0FwMmlHWE80NklkbjZYNC9JS1pZWFczc2pYa3JXYi9MUXpCcmJ0NmxlczJrNjRRbjBLRDE5bFRpQ1RICnNMM3lEc1dHY3hEZG85NVlDa0FZSitHbWg4SlllQkFtYjY1K1VaZnVvTTkrTEN5bE1vYVROOHpTMVVUOUY2c0IKZjVGWnZXOEptV2syVmVDUVllejFjZkgxWkdxYzN4eDA1R2xTWDdiS0ZWM2dEL0JnY1pKMjZVOFRQWjlpeTRocgo0UXRBMjVOMVl1QUxPa0plUGtzTVUrbTNrVzk4ck5hMUpOZ1YvMS82N0ZGZDY4UWZQZ0IzY2F1S3JxNjdDdWtJCnZudlU5Zk9mUmRLT0NrN2RmTnplUlJVTjU5VEJYd0d3d2kwOHp4VVN5cFNoRjBsc3RPTGhua0JBR2gyWmlWVmEKVjdIK29SeVlPdXNJYU9LMW9yblBHeGU2d0VVOWh2aXRjY2JBN3BDQ2dQdE9zb0JRYWNQSHhhOERZWS9vMmhwRwpxSEwzeWpkVEhEalQ1ZkpxUkFNZmV5WDF2bVNBNlN6Y3NOSzBTRldkTmxNMUV6ZnloS0R4U3RlRElLY3IxTEZ6Cmg0VzJXelpUWkxEY2JZcXhDdG9hYjNvRFFoczdXb3FDdmVWVWNveHlOZWhjVjBiRndPVVF6K3hXZHZqWFg0UFQKaVhyMTZRdDVkYnFlTnlOUmlsTnBBb0lCQVFEeS9INE5MajQ5SlJraHRuVHJLS2pwWHkrZUtkU0NTZXZ5dGtvQQprZTJGcDNNanMzL0dWMUE2SHNLeGUvbUpFdnBybHRQcmkzellabm43QWhNdW90UW5WUEZ2VGRNR3I1UVllWVQrCmdmNWNnN2ZOeE03MnpFOU1xRlJ6ZzdJVC84OVZJRHNBU2owYmlRRFJOeWJtd2xEcTNPcExCZTVlQ0UxU0x6MDcKQzkydXg3b3FiNm5rQmQvY3JEYkJWU2htdktMdGZYb1c3cHZZSms4MTJiQThxODlLdjJHeVdBQkZSRXBPdXpkVwpVVnBKVnU1TElUZG1uNmVWektQYTN4VUZsT2dnRmVld1docGYybnVrQllHTTVXeER0NDRQdmhPSjB0SkJVdkJMCjBSbG1ZeGRFYUQ5UUNiVDVOb0c2Y1BQU3lRbUNKaVQxOXJ1S3R5N0JkMnFpNkZFSkFvSUJBUUM0OFlYYjByZnIKN3FZbjRhVC93NHdkc3JsY0IxVkdPUDRqTW9uUEdVakJKU3NremJ4TG5udjlwR09wYUJCM1NtcUhQczA3d0RiMwo0enFNSEoyR0V2VzdRUkVxUkF4ellqU0I3OWMvL0RWR2pORmtVa0N2bXlTK2sxK2lPZ1RsRnBjbkdPRWh4RGxQCnd5dkNTUXlxWENHRyt1WXVST0UrNVBFelV6d2Q4NllwSW1yM2tERldNSFYwQ3NIQlZIaHYrRGJnVjUyQURUTHoKelZ2OGdFa3MrNml4UzZFcEFxd21HbEpXeGV6QWJJSnBQQm02cldDU0pyKzJrSWVFUzYwdUZiQjlwV0dFQTdwOAp3UFVtd0tqNVBNeHNBOEFQaVBnajBxNkxkbnZNaW1rRnF3cFBqSjMxMnQranRCdmZneHdzN3dnT21RTzJLRGZUCjZ6aGNxa2lpMnYvWEFvSUJBUURyeEg3eWZ4bzQ3aFF5bC8xZVo3ZHRxY1JrYlNZYnZXcEp1UUtaQnY4M0hrRWsKTlBrWUZJUnR3SWNjKzdRbWd0bWxKMVk5U0wwOHBFSmJnYW5uS0dzK05yZUZUamdpVnA4V0dHTXBLQzBNeTJtLwpLT1hBcG9HVFdnbUhoQk40UUZDR3dwMDlMTXVhT2hjbTZhSy9hWEJtVXpDcTF2aHhHUkVkVzJUSU5EMUhaOWlGCmNJK2lCdWt1RDVPWmgrMkpzaU5NMk9Gcit0NFFueXRnanZib0I3VTlTL0dad0xXU2dDNnhzZ3FCb0xKQVV5OG8KaXZSY2lURnNzb0dTejc1d0Nnb3BoOWVsVCtnamRiVmVjMUUreXlWL2wwMHFqVDRjRHdtZ0JML1FjUFY2V1UrcwpPcEtrTUtiKzRScURNeklDSnJzcEk2WGRXeWloOGhoVjlHN3Qzd2t4QW9JQkFDRUszY3laaUV5NTFhdlliNzlXCmM2azJybEZYNmc5aXpWMENnWWFqME5EWlVDMENLUHNsdEtkcmdIYmE1ZDQ2U0hBamMwMlNtUCtPOUgzbCt1cmkKWms3dllCNjZDN050djAzYnlReGdoakExcG8rUzlvV3BaVlk3UkdIYWxkZE1Rdk0wU2J6YnJ4V21IQ0paSk04bgpLTUpSLzJBUzVGOTFUZmJLanpvV3R3QXdhd1lTR0E1N0YvRUVudnRvbVNBQUsrWEhJWmVvUkFzMURKTS9aRk9LCkh1aVdSNVBwSzFLZmIwaWJraUlMQVAzR1JCNkxMVzdQUjM5WnNTeWN6TE1vSXVFLzgvMC9JVWw2dkJJUlo5OG4KMHFvVnZYSEpHZlJraHRUWjlXSms5RUNULzRLWTcvdm1BQURpZy94YUUyV2Z5ME80YU9aWnB5ZlFwY0JBbUR1bwpmdjhDZ2dFQVJyZzdQQm9NUFQvb2RvL3g0YmloaTMxZVovVXRGeHI2ZktXeUFwUDlPTWhUMnFxMkxjZnYwRUVqCmFxUVRzb2R6TXAwMG9CRFIzMVVnV2tPdkVJUys0TUdlUG1DVHRzVVdZREZNV2VGZ3lybk1qd3JxS0tkajVsVUsKc0xmbWVBNTZkZHoyQTQ1V3pSZ3U3SU5pZlFzWjZQQjh5QVVRd1EwOG04bU4wVVZoOGVoeS9qZ09ieGt5OFB1Lwp2R1FjeFFma09yNFQxZFl2Ylk2S3hPUGtWWk5TOVBZam15dlpMRXFMYW5SNXVlaEN0SzFOWk4yeURXdGhIS0xiClpuUVU4TE5OV1dmTTFaYXdEemlMVWllWGdjTkUySE53TVBGdVVlbStheVQ4VzJVUDJWTjV1REhRUjV2U3cxeWcKZS9uUXFFRzZGdmE5U2VHRi9MVjBUVmRpcjhzR1N3PT0KLS0tLS1FTkQgUFJJVkFURSBLRVktLS0tLQo=</prv>
	</cert>
	<cert>
		<refid>65c24156ef558</refid>
		<descr><![CDATA[Anthony OpenVPN]]></descr>
		<type>user</type>
		<caref>65c240054696a</caref>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tCk1JSUVwVENDQTQyZ0F3SUJBZ0lCQXpBTkJna3Foa2lHOXcwQkFRMEZBREFZTVJZd0ZBWURWUVFERkExTmVWOVAKY0dWdVZsQk9YME5CTUI0WERUSTBNREl3TmpFME1qVXpNRm9YRFRJMU1ESXdOREUwTWpVek1Gb3dJakVnTUI0RwpBMVVFQXhRWFRYbGZUM0JsYmxad2JsOVZjMlZ5WDBGdWRHaHZibmt3Z2dJaU1BMEdDU3FHU0liM0RRRUJBUVVBCkE0SUNEd0F3Z2dJS0FvSUNBUUNrNk9yalVsc3F6Qlg3K2ErRzJHV3BGbWI3dEtibENuSjVpSVlPaENmdjl5cEsKa0ZSRHdkbEpmNks5bVhtTkR5bzNjbnF4YmI2L3VmbUFwZ3BOb0oxRm8xWVhxZVhta2RGQk14OU8wK2Y3SGUzTwovZnRaUzFhUnJLdmhtc21yU0pJaGlKS2J5Mi9SQkZmZS92ZnAxUGMwZkU2T3dDZ0J6TkI2Z3hXNElrQm9sTzVqClBSdjBCSytJajFiYjFLUTJkSWlMbEZxL3JqTTRKWUt2bkNhWFZvL1Q3Z1ZzOTFzL0VPYXVHWGJ0dU1MbW5YYTYKRjcvRFNBQ0xuNUN6VzU3Z1V4c1g5Tm1rK3pJcmdEOEJqNjhQZlVPMjhHVlBxdzluMkZkK3dOc3JUWTNmT1J0aAowNTB4SmRHZmNHYWM2cVlhTVdIZVR1YXNWN05sWWVNSDNURjZkbDBQSFZhWERLc1lUN1llNGtBTmpjNFNJZ2J0CnB5bFhmY3RIRngrSEtLUnc5VllwdldQcS9EaGluUG5rUVc5MitsN1lqMHp5U2J6V2htR0V1eDVVL2o4ejF4d0wKa3N6TVJXR1VXMjRSUGF0VHJHcjR3QTdtN1I0T3JTNFRHaFM5dFNnZGVoRVU5ZVdGWG5XSDQrTENhc0QveElwKwpSZG1talh2MThUUVR4MjRnWDFqTXpZZ1V6ZEpUZEVMeFlUaU9rSGdWM29Jb081MVNJdmhNVWNDV3d6ZnhuTllnCnMzWGJsck5kQURGMDlFRUZsaHFxQ3dwQ2wxdVdvME1ETHFCYUplU2thWlVmZUlrbURpLy9SUVplQjVtRVd3UnQKelVKcGZNTmFuRlZ2cmlraW1aYVAxRlRpc3BBaXg2UlpXTU10eTNWajB2T1YrQk9WODM1T0lNTXdvdXp5WXdJRApBUUFCbzRIdk1JSHNNQWtHQTFVZEV3UUNNQUF3Q3dZRFZSMFBCQVFEQWdYZ01ERUdDV0NHU0FHRytFSUJEUVFrCkZpSlBjR1Z1VTFOTUlFZGxibVZ5WVhSbFpDQlZjMlZ5SUVObGNuUnBabWxqWVhSbE1CMEdBMVVkRGdRV0JCUlcKZlEveWg2MXFSa1grMlg1Z0ZneFdqeUc5NERCSEJnTlZIU01FUURBK2dCVElpWGZOc2kvMm9VSW5CZU9LaFI1bAp2NTRodzZFY3BCb3dHREVXTUJRR0ExVUVBeFFOVFhsZlQzQmxibFpRVGw5RFFZSUlSeGdoSXJ6aUNva3dFd1lEClZSMGxCQXd3Q2dZSUt3WUJCUVVIQXdJd0lnWURWUjBSQkJzd0dZSVhUWGxmVDNCbGJsWndibDlWYzJWeVgwRnUKZEdodmJua3dEUVlKS29aSWh2Y05BUUVOQlFBRGdnRUJBSnRwOGxGQUlncGpUMDNGZnUzZlZaUFJwYzJBd0VxQQpnTjVnb2JNRCtFbU9tVVdia0JISmU4ZGJzdDlZR0E3SVllYjlkUmRWaWRuMVNxVHBnb0xZcXB4ZjhoUzJieXU2Ck1CRGZZTmt4UC83UUdvbEIvWFArWDNtOEFxMkw5bkpGYlpyeHFHY3FSekJxZXA4VHFkVFZEV3lwY0szVWJDK1oKVlY2SVo5UjN6NnFMN2c1QmhNL3BpcHh1VDQvY0YxeDl0elRmc3I2cy9JZStGcWpSdDZaNmJyU0p5eEV2bDg1ZApLdHlybVpFcG5idEVuai9HcCtuUEpvSGQ4bkwxM2xGVU1qQlAxM1pyMkI3cGxxZGZubC91TTV2N2VEOXA2V3JQCjg5UEhLaEExbFY1WWVUT0xwUE1sYWRjaDBmQ043MFV4WEhwSC9qcVlYYkxKWm5YaHNZWEZxWjA9Ci0tLS0tRU5EIENFUlRJRklDQVRFLS0tLS0K</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tCk1JSUpRZ0lCQURBTkJna3Foa2lHOXcwQkFRRUZBQVNDQ1N3d2dna29BZ0VBQW9JQ0FRQ2s2T3JqVWxzcXpCWDcKK2ErRzJHV3BGbWI3dEtibENuSjVpSVlPaENmdjl5cEtrRlJEd2RsSmY2SzltWG1ORHlvM2NucXhiYjYvdWZtQQpwZ3BOb0oxRm8xWVhxZVhta2RGQk14OU8wK2Y3SGUzTy9mdFpTMWFSckt2aG1zbXJTSkloaUpLYnkyL1JCRmZlCi92ZnAxUGMwZkU2T3dDZ0J6TkI2Z3hXNElrQm9sTzVqUFJ2MEJLK0lqMWJiMUtRMmRJaUxsRnEvcmpNNEpZS3YKbkNhWFZvL1Q3Z1ZzOTFzL0VPYXVHWGJ0dU1MbW5YYTZGNy9EU0FDTG41Q3pXNTdnVXhzWDlObWsreklyZ0Q4QgpqNjhQZlVPMjhHVlBxdzluMkZkK3dOc3JUWTNmT1J0aDA1MHhKZEdmY0dhYzZxWWFNV0hlVHVhc1Y3TmxZZU1ICjNURjZkbDBQSFZhWERLc1lUN1llNGtBTmpjNFNJZ2J0cHlsWGZjdEhGeCtIS0tSdzlWWXB2V1BxL0RoaW5QbmsKUVc5MitsN1lqMHp5U2J6V2htR0V1eDVVL2o4ejF4d0xrc3pNUldHVVcyNFJQYXRUckdyNHdBN203UjRPclM0VApHaFM5dFNnZGVoRVU5ZVdGWG5XSDQrTENhc0QveElwK1JkbW1qWHYxOFRRVHgyNGdYMWpNellnVXpkSlRkRUx4CllUaU9rSGdWM29Jb081MVNJdmhNVWNDV3d6ZnhuTllnczNYYmxyTmRBREYwOUVFRmxocXFDd3BDbDF1V28wTUQKTHFCYUplU2thWlVmZUlrbURpLy9SUVplQjVtRVd3UnR6VUpwZk1OYW5GVnZyaWtpbVphUDFGVGlzcEFpeDZSWgpXTU10eTNWajB2T1YrQk9WODM1T0lNTXdvdXp5WXdJREFRQUJBb0lDQUF4a2lJcE92UlVwUXhtdGVOaGNXTDl0Ck5JNEQxR3J2N3d4ZEN4MzZKbm90Qzl1UW54UjhjOVRISjdheDJ1V1QxeXRWaWd6ZFgzRlBDNFgwZEYvREN5NloKaUxXOGljOWE4K3UvYU1IbXdNOHBQNTdIaldUM2VXajNIZStWVDBSMDdxNWdjZ3dOTExqN1o1TVZmQkh4ZENaWQpsUnE3TEFaK21zZ3FJNjZ6dkQxZnU4NXZZRE5sU3IrcmJlNlZPMFh3V2ZhTFRvcUxEOFJQWlZQSEcwdFNNUHJQCkwwOHlBNFJvdzcwZm9zVllsaVQ0Zmx5YnZraHhsOERtVzl4dXJURFViZnZONWJFMVExN3JnMUNkdUowa1g3dFcKczNaYU40MHBQK0lCb2piTjNEU0RPU0NQNDRjMi9WcksrcHNlTXg5U3lMVUpIdUtpc0pPVTJKZlZzb3N1YSszQQowMlQ1UkdoU0p5Y2JmQkJQSXNDYUVXeGpkaXJMNFV0dGFxNUFzb1N4d0liNW40YUtvRFdSOXlOekVOWDAxZUppCkErT0NPTzFSWXVCc2ZlSUhQR0RuOVlNd0Y5UVFjU0tHTytTMDlSNk5FeDlTVVFQNDE0WDFERHdySUd1YVZBdWgKbXJ4VlJEaXAyTjFhNTN0cXZyZFVHbllsV2JsRHZHUThkY3FmUFlwczloVEtTTUxRK21mTUdMa2x4dkNEVWpaLwpZdE5Cb2t4eHRqVnVnNWhlbWFaOStDcytGckl5THpDVUxkNm9UM1ZtZjFPVGwzTzcxREVZV3htaitYVUJBUndjCkVxZGJTUkhLOFJtYjllRGJtNnBpQkFidHlpSTlsK0pIcEVvUHFvRVd6Z0g4V3NJYjE0SVNFNFNnMFMxcWhhWkEKQ1ZKNDNmZEI3bzFndzdONFp4VnhBb0lCQVFEaU5VRTljRGcrZzNjaXdFNVI3enkxaXQ4eXFUYTFQdS8xb2MxUQpMeWJaczFPYXhCczB1SGcvN094UktxUW5sUGlUUjBpSkE2dGJDdWlPOHMzdGE2eitWcmdVZlRIRzdsdjVua3A2CmJ1RHZxbm5YWXM5NlZrTUhlN1JXUG9NbXZCanc1RmJ0MVFqdHJSdWI2bnFPK05FcTFCdVRWTGVsRlJjR1FObUMKOVZsU2tJM2pPNlpqb21PcnBpQ1pYYmZMRUo2WitwSnQ3dHBDeUplaGNKTHArK0dOQ2ZRYkxXZERHbURJRlB3dgpnQXBYQjdKMS9vN1JMNVlaN28rQ05OYXcxeWpIbkZHbCttSlIvbUFYSHdwSFVZRG1sUGJvRUVjM3BoZmhYR1c3CkpQOHVYUUNBNURPNVMvMTdTMDlyK3BpT3JXY3pQd3BhYVdacDFLcGZzV1c0UUlINUFvSUJBUUM2b1BTdFVjU0sKY1I4UGIxVUhhM1BRc3p3MEJFeU1QejBOVVQrZkl1N3I2RDVZd3RaZmN3T3JJNmw5bGpqN0IzV2pwSHhlYURWSgovd2k5TFd4L2VFdUZON25QV0xFWFQrQTBrVXpHSi9FWEFYTWpmdWYva1ZUS3Y0L1FwU3lJN2kxT1hkM0tmZHJpClZNSDBwNlM4QS9SeHpZNDIwSHJRTW5vSWE5RDBkM0dFYWNKMDg2VVBHM2ZrY2xYZjZycks0RlArakZWN0RwTWMKMEE1RG55Slp1alp4UnZCdzRyY2diZlZXdERWL1d0czZxNFlRRklXWi9qWkJScUFjdmpiZC9tY2txVUN6WmxJQQp3cmh3TkZHSzdFVVIzRkFUZEZxNzd2UU95VlpCL3ZQL1QxbXAvK3BhOUxtcmZmV3YralloVlIrZlhSYk93MGtRCnFlOTQzWmZEWm00N0FvSUJBUUNlWjVhUTlIV2VhU2RUUVlGVzVRWUpSdjgzbGNGR3VKVUcyRkJURjBISWIwaGIKZDNwcHQ4Z1ZVODdFbyt5aC96TDJ4NU1teDFnR2dDUU1ma0R3UWxlNUgzYjJlaGtTYWpZa0hkR2YzT2ROVFg3Vwo4azNDS0lmMXhJMnJXMGt5SmNQOVpKanZJU0NJZDVGKzVIc0FoWUxMMEE2alpFN1pubVFxTDkxaFZIaEJWaExXCkRoNWRaUWtRMlZ1NHFpVWJZVDcvS3JYQm4rSmRvK1J5MjhjMWJQb3Nic3p1L3lOeG5SWXE1bThXd0QzOVpkbDEKd1ZXM2JQQmFwbkQrU0F3VGVBZ0ppQkN3L3g0OHRyb0pWdVkydlA5YitQTFIzUnhSL3RCNE11RFdaWGtBdVlXeAp2SnZ2NVNQVFpCQncxK0plLzFUbVVQM3FCQ2NBY3pqL205VlVhbS9aQW9JQkFFdVQyd0pGVnI1cHlSWkxFN2dKCmY4RklsRnpNVU9PS3lJS1lJSmVsWWZRTy9SQ2M5b3Q0M0VkMkRiRmFJSUVvS0MrNDhOU2FodG9NZWRHQ2o2bWYKWVpYMVZ6M3N3T3FiNGtQbmc1dkxtUXFqLzZpa1AvZHpOMDlUL0QyV1prNmRoYU55eDlxMDFPdExQN0NBSTJvdwpmOUdHV00xQjZEcGY5cU5xWmhoYU5wSlU4ZmJDcEZsVjJsdWRJY0dvSVRUL1c0UjkrQy81V3dJVUQzSzdBd0lyCk10ajB6WElwbmRkNE1CNklwQkdMRGJUWXVWWFJ1YmovQmFHeHBDMS9xbUNFSWVqcTBkVFUzdWlIOG9FZDd0ZS8KanNrSTJ6VEZyZWpsZjlodEdJMXBYZzVLYUJrOEZmLzNreWtydlU4aW1NRXU0N3Q1eXo2NFB1S01ydm5YWXhveQpaUGtDZ2dFQUNBemh6RE4rbzhXREtoaTc0K2VxN0NJVmt4WEZBem9vL1ZlNC9LSGtKSmNLUWV0SEpOdkRyU1ovCnhCbEY4QmxSR21qWGFNUVc3SGV2dlp6ZElxWjM2WXdWSS9VL0xzUkQ0S0lWZCtnbTN5cFVIRjBlNEhxRHI2VkEKQUMreTkrWWdoYmJrUWdLdU1OcHFRMEZGVytYQzhUREp1ZnJ6UlRhUk5nNGVvNlhwS29leVliMGcxUlJMeitDRQpqaERrTEg4SHRBOHRWNkNFblZUZXpRcjlvdVdYQXBIeUgvOVl6RzhadXZlaGdUOEgzbXo0T3VzTHZMaldlMXlVCjg0dlZWTkg2ZG9UR0xxUmpJczMvVk8xUDJ1QmdQcUQ3andJdE1jNU1odGt1M3RJZG9hczAxWnBqM0s2aGw4VzcKdjU3UC85bHBWNTE4MDVFNUFIRk5GSFJJaWU2WjJRPT0KLS0tLS1FTkQgUFJJVkFURSBLRVktLS0tLQo=</prv>
	</cert>
	<ca>
		<refid>65c240054696a</refid>
		<descr><![CDATA[My Open VPN CA]]></descr>
		<trust>disabled</trust>
		<randomserial>disabled</randomserial>
		<crt>LS0tLS1CRUdJTiBDRVJUSUZJQ0FURS0tLS0tDQpNSUlET1RDQ0FpR2dBd0lCQWdJSVJ4Z2hJcnppQ29rd0RRWUpLb1pJaHZjTkFRRU5CUUF3R0RFV01CUUdBMVVFDQpBeFFOVFhsZlQzQmxibFpRVGw5RFFUQWVGdzB5TkRBeU1EWXhOREU1TlRCYUZ3MHpOREF5TURNeE5ERTVOVEJhDQpNQmd4RmpBVUJnTlZCQU1VRFUxNVgwOXdaVzVXVUU1ZlEwRXdnZ0VpTUEwR0NTcUdTSWIzRFFFQkFRVUFBNElCDQpEd0F3Z2dFS0FvSUJBUUNrSDZLdmF4UVoxZ0hya2RFK0QwdHcyYXRpVnQ4QVVOVVJlQlowKzgyYk9xN0llU2VZDQpzMElpV0kzc0tkUUQ4L2g2UDlKRXpVRU9vSmZqSE52b1JiOWJVU2FVVk5CaG1qVStXL3VHOEpkRHpkb1J6Szc0DQo4UHBUSEtZd0dGTnFaRG9ZUEdyTVlCc0NMRHRtNGZSaVVGNkltbVluNmI5Qm82cFpFYTlRVGRNN01lOGJxR25XDQpZNHE4M0x2SWd0N3hyNHVkZDVEVVloakZaYVBvZitwdmF3VnZYTG9BT2Z1MGJZd3o2WUkzUm1TTWdhUW5ocTMzDQpVNHJjZ3hsV2l1YjZHeWRKR0pFNnFaM2toVE4rK2x5QmtlaXViYWVoYk00eHRUbFFoS0dOU3ErOWpTVzZBZkRaDQpyOE5FMEJRdDVHSlgwS3dnQ2JYelNoZ3BxTlpDQ2dqZCs0ZWZBZ01CQUFHamdZWXdnWU13SFFZRFZSME9CQllFDQpGTWlKZDgyeUwvYWhRaWNGNDRxRkhtVy9uaUhETUVjR0ExVWRJd1JBTUQ2QUZNaUpkODJ5TC9haFFpY0Y0NHFGDQpIbVcvbmlIRG9SeWtHakFZTVJZd0ZBWURWUVFERkExTmVWOVBjR1Z1VmxCT1gwTkJnZ2hIR0NFaXZPSUtpVEFNDQpCZ05WSFJNRUJUQURBUUgvTUFzR0ExVWREd1FFQXdJQkJqQU5CZ2txaGtpRzl3MEJBUTBGQUFPQ0FRRUFKb1I4DQppMEY1ZjhvNWovMTM3VVFhYS9DK1VRSllyTkhlVnM5SjFrRjBZYmFwVitEZmJJL1djRHhiM3gxTGxCR0dRaUNMDQpjOGJtZ2ZPNlVqK0tNKzBQUE1SdHJNTFh4VnRpQ3V3d3FYOWJ3bmFDMzN0aUZsRWx0NkdFVkkyNk9vcjFkUUluDQpUcHFEV2Rxbng3M0VkMEdWWE83L2V0RkVSUXkyU05LenBYakJmT3h3RmRlcGZVOFBMa2ltQW83V2I5bkFMU0pGDQp3MHZQS0oyc2VVeGYxQUxYWEJJWXFJeDhZazBjejYzSDFhYWN4ZUhxWWU1ZTg5YTlpU1dyZWhWb1BrQmNNMlJ6DQpPM09JYm5jTEw2S0VSbDA2RDRpVHUwM0oxQ3ZjZUdmUkM0QjVCcjJwM040STh6SjM5OFE1M3RSZGxlVXBhTWhtDQoxMHBsbXFBQmc4ZzdIUG9lWkE9PQ0KLS0tLS1FTkQgQ0VSVElGSUNBVEUtLS0tLQ0K</crt>
		<prv>LS0tLS1CRUdJTiBQUklWQVRFIEtFWS0tLS0tDQpNSUlFdkFJQkFEQU5CZ2txaGtpRzl3MEJBUUVGQUFTQ0JLWXdnZ1NpQWdFQUFvSUJBUUNrSDZLdmF4UVoxZ0hyDQprZEUrRDB0dzJhdGlWdDhBVU5VUmVCWjArODJiT3E3SWVTZVlzMElpV0kzc0tkUUQ4L2g2UDlKRXpVRU9vSmZqDQpITnZvUmI5YlVTYVVWTkJobWpVK1cvdUc4SmREemRvUnpLNzQ4UHBUSEtZd0dGTnFaRG9ZUEdyTVlCc0NMRHRtDQo0ZlJpVUY2SW1tWW42YjlCbzZwWkVhOVFUZE03TWU4YnFHbldZNHE4M0x2SWd0N3hyNHVkZDVEVVloakZaYVBvDQpmK3B2YXdWdlhMb0FPZnUwYll3ejZZSTNSbVNNZ2FRbmhxMzNVNHJjZ3hsV2l1YjZHeWRKR0pFNnFaM2toVE4rDQorbHlCa2VpdWJhZWhiTTR4dFRsUWhLR05TcSs5alNXNkFmRFpyOE5FMEJRdDVHSlgwS3dnQ2JYelNoZ3BxTlpDDQpDZ2pkKzRlZkFnTUJBQUVDZ2dFQUFWRklHSXlhTkp0S0dIVHJHLzI2Y003NXVDSGdNYzhuZ2Vya2tuVTlCR1lYDQpUSUI5UjhqVW12cjZaK0k2ZWZyWTVoZnUzVWtnN1hnSVhPaEZnQTRqU0FQaDJ4bjUvM2FWSlcvb01iTnE3cVMxDQo1ZkI3TTRBeFU5Z1M3cWUwNzdnQnA4aForcm82WUhuOUJoWk8zZ1VzOGVYOE5DYzRnKzBVSG4vc3ZuVmpGQUoxDQpuaUc3Tk5Ic3BLdk9QamJsZXUyVDhTcGtRY2J5RXZIcTR0VkMwYlhMSW9GUG1rTWxtWitWWUE1a1BaL2ZBdk1RDQprcFhBeVRCZThFZERMR3hXNkxUSHVoQ2Y3UldxaHRuVGFNaHgzMmROaVdmdVFJMk8xc3c2LzNmWVhXWHFCOG00DQoxVWU2c2NoM1JWOWdPT3ZJc29aY3QwQnU4U3JPdGtmZVExZytwaWNIbFFLQmdRRE54aTQ5dmVhS3JWM3VqODhXDQo0UHI2SmNrZWdEYmljNEdsVGFmbnJ2VzFKYXdjWWhNWjZLQUc5SmExa3IyT3VrT1U4NVlabXM0bjE0Ly8vVTB1DQpZZTVFUHAySFFBSW9LMms2YVBkUmVwSFJDdURqZlhYbitmNlpWVXZwVVF5V2h3dXRmeEN4SVpudHZWS1dNZkFNDQpFUktwWnczRlNheVoxNVJvSVVESk16TXh3d0tCZ1FETUx1b3JQbFN0MDlCK3JMQTdZS0FZMFgzR2t3bEZkU3hXDQpONEdFUC8xa3hqeTBOWUpJb1Fub2ZveUM5cmNrV1RBaHhFMGxHclNHWHdUSk5uRmgzRFVMc3Q0ZGNFVGVoMEdDDQpXZmFvQjR3cUxJc2gwYUI3cklNWW5DcnV6NHZrVVlrQWJhb1NYS3dxdzBVK1l4eEhJNGc0dW5mNk14cW9MSVlnDQpqczF2dnBqNDlRS0JnSE56ZDhwSVc2cis3aTdGSE9tM1BObFFqZkRBK3dvK3lFU1l0MVgwQWdPcXFWQWJicUFnDQp0bmh3am9ZOVdJRlYzRWtjQ2VFL3k5N3F3TzVkamdveUE5N2lTcnZ4bThReDV3NVFpa0o2eElsRzB6cVB6N0ZoDQp3QWtEcEYyNWpaaC9HSHcxU0lZNVZnWGZMUkQ3MzdURmQzVDRUdStjRUcwWVdUbTdQb0FrYTlyRkFvR0FJMmJpDQovUnB5amkwU2tsUVl2a0xUbjFuN1I4bklxcjFWTWFHd0dDRU1LMFBmMUpNT2dzOUJLNGw5alZ0L2g1TGJNSStiDQpuSnBUd0pTSy9PUXVwbndLeW50NTNYclF4aENIZ0RWZStlVk5IU2JaL01RZTRqS1lERlZQY0ZhVjk4RlhVcmF3DQo3VHdhTWRQbmxwaVNsNWNHa0dkc1UvbzJYZ0JTUlNUZFk4bVZObDBDZ1lBZm9RaFhXVDdJUmtldzZ1NVQyZzk0DQpGTGJsdGh1aTFydm5EYzJpdm9yV29acFArREsxUjVMdWE4eGF5UVIvYmlNM09kcVVqUmtxZnh1MTVjendJWms4DQpHek9MZC9uVTBZKy9sZnh1WE83YVBCNGtvblNidnhRTmVORjNRQ09ralNSYmVUc3lobGtpSER4ZWVySWhKcjdhDQpOemVjaE8za2R1QW9lSkdaY0Q1bzFnPT0NCi0tLS0tRU5EIFBSSVZBVEUgS0VZLS0tLS0NCg==</prv>
		<serial>3</serial>
	</ca>
	<ppps></ppps>
	<installedpackages>
		<package>
			<name>OpenVPN Client Export Utility</name>
			<internal_name>openvpn-client-export</internal_name>
			<descr><![CDATA[Allows a pre-configured OpenVPN Windows Client or Mac OS X&#039;s Viscosity configuration bundle to be exported directly from pfSense.]]></descr>
			<version>1.9.2</version>
			<configurationfile>openvpn-client-export.xml</configurationfile>
			<tabs>
				<tab>
					<name>Client Export</name>
					<tabgroup>OpenVPN</tabgroup>
					<url>/vpn_openvpn_export.php</url>
				</tab>
			</tabs>
			<include_file>/usr/local/pkg/openvpn-client-export.inc</include_file>
		</package>
		<package>
			<name>FRR</name>
			<internal_name>frr</internal_name>
			<descr><![CDATA[FRR routing daemon for BGP, OSPF, OSPF6 and RIP.&lt;br /&gt;
			&lt;strong&gt;Conflicts with Quagga OSPF and OpenBGPD; these packages cannot be installed at the same time.&lt;/strong&gt;]]></descr>
			<version>2.0.2_1</version>
			<configurationfile>frr.xml</configurationfile>
			<tabs>
				<tab>
					<text><![CDATA[Global Settings]]></text>
					<url>pkg_edit.php?xml=frr.xml</url>
					<active></active>
				</tab>
				<tab>
					<text><![CDATA[Access Lists]]></text>
					<url>pkg.php?xml=frr/frr_global_acls.xml</url>
				</tab>
				<tab>
					<text><![CDATA[Prefix Lists]]></text>
					<url>pkg.php?xml=frr/frr_global_prefixes.xml</url>
				</tab>
				<tab>
					<text><![CDATA[Route Maps]]></text>
					<url>pkg.php?xml=frr/frr_global_routemaps.xml</url>
				</tab>
				<tab>
					<text><![CDATA[Raw Config]]></text>
					<url>pkg_edit.php?xml=frr/frr_global_raw.xml</url>
				</tab>
				<tab>
					<text><![CDATA[[BFD]]]></text>
					<url>pkg_edit.php?xml=frr/frr_bfd.xml</url>
				</tab>
				<tab>
					<text><![CDATA[[BGP]]]></text>
					<url>pkg_edit.php?xml=frr/frr_bgp.xml</url>
				</tab>
				<tab>
					<text><![CDATA[[OSPF]]]></text>
					<url>pkg_edit.php?xml=frr/frr_ospf.xml</url>
				</tab>
				<tab>
					<text><![CDATA[[OSPF6]]]></text>
					<url>pkg_edit.php?xml=frr/frr_ospf6.xml</url>
				</tab>
				<tab>
					<text><![CDATA[[RIP]]]></text>
					<url>pkg_edit.php?xml=frr/frr_rip.xml</url>
				</tab>
				<tab>
					<text><![CDATA[Status]]></text>
					<url>/status_frr.php</url>
				</tab>
			</tabs>
			<include_file>/usr/local/pkg/frr.inc</include_file>
			<plugins>
				<item>
					<type>plugin_carp</type>
				</item>
				<item>
					<type>plugin_statusoutput</type>
				</item>
			</plugins>
		</package>
		<vpn_openvpn_export></vpn_openvpn_export>
		<menu>
			<name>FRR Global/Zebra</name>
			<section>Services</section>
			<configfile>frr.xml</configfile>
			<url>/pkg_edit.php?xml=frr.xml</url>
		</menu>
		<menu>
			<name>FRR BFD</name>
			<section>Services</section>
			<configfile>frr.xml</configfile>
			<url>/pkg_edit.php?xml=frr/frr_bfd.xml</url>
		</menu>
		<menu>
			<name>FRR BGP</name>
			<section>Services</section>
			<configfile>frr.xml</configfile>
			<url>/pkg_edit.php?xml=frr/frr_bgp.xml</url>
		</menu>
		<menu>
			<name>FRR OSPF</name>
			<section>Services</section>
			<configfile>frr.xml</configfile>
			<url>/pkg_edit.php?xml=frr/frr_ospf.xml</url>
		</menu>
		<menu>
			<name>FRR OSPF6</name>
			<section>Services</section>
			<configfile>frr.xml</configfile>
			<url>/pkg_edit.php?xml=frr/frr_ospf6.xml</url>
		</menu>
		<menu>
			<name>FRR RIP</name>
			<section>Services</section>
			<configfile>frr.xml</configfile>
			<url>/pkg_edit.php?xml=frr/frr_rip.xml</url>
		</menu>
		<menu>
			<name>FRR</name>
			<section>Status</section>
			<configfile>frr.xml</configfile>
			<url>/status_frr.php</url>
		</menu>
		<service>
			<name>FRR zebra</name>
			<rcfile>frr.sh</rcfile>
			<executable>zebra</executable>
			<description><![CDATA[FRR core/abstraction daemon]]></description>
		</service>
		<service>
			<name>FRR staticd</name>
			<rcfile>frr.sh</rcfile>
			<executable>staticd</executable>
			<description><![CDATA[FRR static route daemon]]></description>
		</service>
		<service>
			<name>FRR mgmtd</name>
			<rcfile>frr.sh</rcfile>
			<executable>mgmtd</executable>
			<description><![CDATA[FRR management daemon]]></description>
		</service>
		<service>
			<name>FRR bfdd</name>
			<rcfile>frr.sh</rcfile>
			<executable>bfdd</executable>
			<description><![CDATA[FRR BFD daemon]]></description>
		</service>
		<service>
			<name>FRR bgpd</name>
			<rcfile>frr.sh</rcfile>
			<executable>bgpd</executable>
			<description><![CDATA[FRR BGP routing daemon]]></description>
		</service>
		<service>
			<name>FRR ospfd</name>
			<rcfile>frr.sh</rcfile>
			<executable>ospfd</executable>
			<description><![CDATA[FRR OSPF routing daemon]]></description>
		</service>
		<service>
			<name>FRR ospf6d</name>
			<rcfile>frr.sh</rcfile>
			<executable>ospf6d</executable>
			<description><![CDATA[FRR OSPF6 routing daemon]]></description>
		</service>
		<service>
			<name>FRR ripd</name>
			<rcfile>frr.sh</rcfile>
			<executable>ripd</executable>
			<description><![CDATA[FRR RIP routing daemon]]></description>
		</service>
		<service>
			<name>FRR watchfrr</name>
			<rcfile>frr.sh</rcfile>
			<executable>watchfrr</executable>
			<description><![CDATA[FRR watchfrr watchdog daemon]]></description>
		</service>
		<frrospfd>
			<config>
				<enable>on</enable>
				<adjacencylog>on</adjacencylog>
				<routerid>4.4.4.4</routerid>
				<spfholdtime></spfholdtime>
				<spfdelay></spfdelay>
				<enablesnmpagentx></enablesnmpagentx>
				<defaultarea>0.0.0.0</defaultarea>
				<defaultareatype>none</defaultareatype>
				<row>
					<routevalue>192.168.6.0/24</routevalue>
					<routearea>0.0.0.0</routearea>
				</row>
				<row>
					<routevalue>192.168.4.0/24</routevalue>
					<routearea>0.0.0.0</routearea>
				</row>
				<row>
					<routevalue>192.168.9.0/24</routevalue>
					<routearea>0.0.0.0</routearea>
				</row>
				<row>
					<routevalue>192.168.5.0/24</routevalue>
					<routearea>0.0.0.0</routearea>
				</row>
				<redistributeconnectedsubnets></redistributeconnectedsubnets>
				<redistributeconnectedsubnets_metric></redistributeconnectedsubnets_metric>
				<redistributeconnectedsubnets_metrictype></redistributeconnectedsubnets_metrictype>
				<redistributeconnectedsubnets_routemap>none</redistributeconnectedsubnets_routemap>
				<redistributeconnectedsubnets_distlist>none</redistributeconnectedsubnets_distlist>
				<redistributekernel></redistributekernel>
				<redistributekernel_metric></redistributekernel_metric>
				<redistributekernel_metrictype></redistributekernel_metrictype>
				<redistributekernel_routemap>none</redistributekernel_routemap>
				<redistributekernel_distlist>none</redistributekernel_distlist>
				<redistributebgp></redistributebgp>
				<redistributebgp_metric></redistributebgp_metric>
				<redistributebgp_metrictype></redistributebgp_metrictype>
				<redistributebgp_routemap>none</redistributebgp_routemap>
				<redistributebgp_distlist>none</redistributebgp_distlist>
				<redistributerip></redistributerip>
				<redistributerip_metric></redistributerip_metric>
				<redistributerip_metrictype></redistributerip_metrictype>
				<redistributerip_routemap>none</redistributerip_routemap>
				<redistributerip_distlist>none</redistributerip_distlist>
				<redistributestatic></redistributestatic>
				<redistributestatic_metric></redistributestatic_metric>
				<redistributestatic_metrictype></redistributestatic_metrictype>
				<redistributestatic_routemap>none</redistributestatic_routemap>
				<redistributestatic_distlist>none</redistributestatic_distlist>
				<redistributedefaultroute></redistributedefaultroute>
				<redistributedefaultroute_always></redistributedefaultroute_always>
				<redistributedefaultroute_metric></redistributedefaultroute_metric>
				<redistributedefaultroute_metrictype></redistributedefaultroute_metrictype>
				<redistributedefaultroute_routemap>none</redistributedefaultroute_routemap>
				<rfc1583></rfc1583>
				<opaquelsa></opaquelsa>
				<referencebandwidth></referencebandwidth>
				<max_metric_administrative></max_metric_administrative>
				<max_metric_startup></max_metric_startup>
				<max_metric_shutdown></max_metric_shutdown>
				<writemultiplier></writemultiplier>
				<abrtype>cisco</abrtype>
			</config>
		</frrospfd>
		<frrospfdinterfaces>
			<config>
				<interface>wan</interface>
				<descr><![CDATA[OPSF_WAN]]></descr>
				<networktype></networktype>
				<passive></passive>
				<mtuignore></mtuignore>
				<metric></metric>
				<interfacearea>0.0.0.0</interfacearea>
				<acceptfilter></acceptfilter>
				<authtype></authtype>
				<password></password>
				<routerpriorityelections></routerpriorityelections>
				<retransmitinterval></retransmitinterval>
				<hellointervalinseconds></hellointervalinseconds>
				<deadtimer></deadtimer>
				<minimalhello></minimalhello>
				<bfdenable></bfdenable>
			</config>
			<config>
				<interface>ovpns1</interface>
				<descr><![CDATA[vpn server]]></descr>
				<networktype></networktype>
				<passive>on</passive>
				<mtuignore></mtuignore>
				<metric></metric>
				<interfacearea>0.0.0.0</interfacearea>
				<acceptfilter></acceptfilter>
				<authtype></authtype>
				<password></password>
				<routerpriorityelections></routerpriorityelections>
				<retransmitinterval></retransmitinterval>
				<hellointervalinseconds></hellointervalinseconds>
				<deadtimer></deadtimer>
				<minimalhello></minimalhello>
				<bfdenable></bfdenable>
			</config>
			<config>
				<interface>opt2</interface>
				<descr><![CDATA[SERVER]]></descr>
				<networktype></networktype>
				<passive>on</passive>
				<mtuignore></mtuignore>
				<metric></metric>
				<interfacearea>0.0.0.0</interfacearea>
				<acceptfilter></acceptfilter>
				<authtype></authtype>
				<password></password>
				<routerpriorityelections></routerpriorityelections>
				<retransmitinterval></retransmitinterval>
				<hellointervalinseconds></hellointervalinseconds>
				<deadtimer></deadtimer>
				<minimalhello></minimalhello>
				<bfdenable></bfdenable>
			</config>
			<config>
				<interface>opt1</interface>
				<descr><![CDATA[DMZ]]></descr>
				<networktype></networktype>
				<passive>on</passive>
				<mtuignore></mtuignore>
				<metric></metric>
				<interfacearea>0.0.0.0</interfacearea>
				<acceptfilter></acceptfilter>
				<authtype></authtype>
				<password></password>
				<routerpriorityelections></routerpriorityelections>
				<retransmitinterval></retransmitinterval>
				<hellointervalinseconds></hellointervalinseconds>
				<deadtimer></deadtimer>
				<minimalhello></minimalhello>
				<bfdenable></bfdenable>
			</config>
			<config>
				<interface>lan</interface>
				<descr><![CDATA[LAN]]></descr>
				<networktype></networktype>
				<passive></passive>
				<mtuignore></mtuignore>
				<metric></metric>
				<interfacearea>0.0.0.0</interfacearea>
				<acceptfilter></acceptfilter>
				<authtype></authtype>
				<password></password>
				<routerpriorityelections></routerpriorityelections>
				<retransmitinterval></retransmitinterval>
				<hellointervalinseconds></hellointervalinseconds>
				<deadtimer></deadtimer>
				<minimalhello></minimalhello>
				<bfdenable></bfdenable>
			</config>
		</frrospfdinterfaces>
		<frrospfdareas>
			<config>
				<area>0.0.0.0</area>
				<descr><![CDATA[area ntw]]></descr>
				<type>none</type>
				<defaultcost></defaultcost>
				<shortcut>default</shortcut>
				<authtype></authtype>
				<row>
					<rangeprefix></rangeprefix>
					<rangecost></rangecost>
					<subprefix></subprefix>
				</row>
				<exportlist>none</exportlist>
				<importlist>none</importlist>
				<filterlist_out>none</filterlist_out>
				<filterlist_in>none</filterlist_in>
			</config>
		</frrospfdareas>
		<frr>
			<config>
				<enable>on</enable>
				<routerid></routerid>
				<password><![CDATA[Bolt-123]]></password>
				<passwordencrypt></passwordencrypt>
				<ignoreipsecrestart></ignoreipsecrestart>
				<carpstatusvid>none</carpstatusvid>
				<logging></logging>
				<pkgloglevel>0</pkgloglevel>
				<enablesnmpagentx></enablesnmpagentx>
				<row>
					<routevalue></routevalue>
					<routetarget>none</routetarget>
				</row>
				<nht>none</nht>
				<service_force_restart></service_force_restart>
			</config>
		</frr>
		<frrglobalacls></frrglobalacls>
		<frrglobalprefixes></frrglobalprefixes>
	</installedpackages>
	<sysctl>
		<item>
			<tunable>kern.ipc.maxsockbuf</tunable>
			<value>16777216</value>
			<descr><![CDATA[Maximum socket buffer size - set by FRR package]]></descr>
		</item>
	</sysctl>
	<shaper>
	</shaper>
	<nat>
		<separator></separator>
	</nat>
</pfsense>
```
</details>