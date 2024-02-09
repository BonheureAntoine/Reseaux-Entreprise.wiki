# Rsyslog

## Ubuntu server
### Install Rsyslog

Installation des dépendences Rsyslog:

`apt install rsyslog`

Vérifier avec:

`rsyslogd -v`

Vous obtenez:
(Si il y a des différences ce n'est pas grave)

```
rsyslogd 8.32.0, compiled with:
	PLATFORM:				x86_64-pc-linux-gnu
	PLATFORM (lsb_release -d):		
	FEATURE_REGEXP:				Yes
	GSSAPI Kerberos 5 support:		Yes
	FEATURE_DEBUG (debug build, slow code):	No
	32bit Atomic operations supported:	Yes
	64bit Atomic operations supported:	Yes
	memory allocator:			system default
	Runtime Instrumentation (slow code):	No
	uuid support:				Yes
	systemd support:			Yes
	Number of Bits in RainerScript integers: 64

See http://www.rsyslog.com for more information.
```

Vérifier le status du service Rsyslog

`systemctl status rsyslog` ou `service rsyslog status`

Vous obtenez:
Le plus important dans ce résultat `Active: active (running)`

```
? rsyslog.service - System Logging Service
   Loaded: loaded (/lib/systemd/system/rsyslog.service; enabled; vendor preset: enabled)
   Active: active (running) since Tue 2019-10-22 04:28:55 UTC; 1min 31s ago
     Docs: man:rsyslogd(8)
           http://www.rsyslog.com/doc/
 Main PID: 724 (rsyslogd)
    Tasks: 4 (limit: 1114)
   CGroup: /system.slice/rsyslog.service
           ??724 /usr/sbin/rsyslogd -n

Oct 22 04:28:53 ubuntu1804 systemd[1]: Starting System Logging Service...
Oct 22 04:28:54 ubuntu1804 rsyslogd[724]: imuxsock: Acquired UNIX socket '/run/systemd/journal/syslog' (fd 3) from systemd.  [v8.32.0]
Oct 22 04:28:54 ubuntu1804 rsyslogd[724]: rsyslogd's groupid changed to 106
Oct 22 04:28:54 ubuntu1804 rsyslogd[724]: rsyslogd's userid changed to 102
Oct 22 04:28:54 ubuntu1804 rsyslogd[724]:  [origin software="rsyslogd" swVersion="8.32.0" x-pid="724" x-info="http://www.rsyslog.com"] start
Oct 22 04:28:55 ubuntu1804 systemd[1]: Started System Logging Service.
```

<details open>
<summary>Si cela n'est pas le cas:</summary>

Il faut restart le service rsyslog:

`systemctl restart rsyslog`
</details>

### Configure Rsyslog Server

Modifier le fichier de configuration: `nano /etc/rsyslog.conf`

Il faut modifier des lignes:

Décommenter:
* module(load="imudp")
* input(type="imudp" port="514")
* module(load="imtcp")
* input(type="imtcp" port="514")

Ajouter:
(Soit l'ip de la machine cliente qui envoie les logs)
(Soit le sous-réseaux des machines clientes qui envoient les logs)
(Soit le domaine des machines clientes qui envoient les logs)

* ```$AllowedSender TCP, 127.0.0.1```
* ```$AllowedSender UDP, 127.0.0.1```

OU
* ```$AllowedSender TCP, 192.168.0.0/24```
* ```$AllowedSender UDP, 192.168.0.0/24```

OU
* ```$AllowedSender TCP, *.example.com ```
* ```$AllowedSender UDP, *.example.com```

Pour terminer dans le fichier de configuration de rsyslog server

Cette commande réparti les logs dans les bons dossiers

```
$template remote-incoming-logs, "/var/log/%HOSTNAME%/%PROGRAMNAME%.log"
*.* ?remote-incoming-logs
```

Il faut restart le service rsyslog

`systemctl restart rsyslog`

Pour vérifier que votre fichier de configuration fonctionne:

`rsyslogd -f /etc/rsyslog.conf -N1`

Vous obtenez:

```
rsyslogd: version 8.32.0, config validation run (level 1), master config /etc/rsyslog.conf
rsyslogd: End of config validation run. Bye.
```

Vérifier que TPC et UDP fonctionne et peuvent recevoir

`netstat -4altunp | grep 514`

Vous obtenez:

```
tcp        0      0 0.0.0.0:514             0.0.0.0:*               LISTEN      1332/rsyslogd       
udp        0      0 0.0.0.0:514             0.0.0.0:*                           1332/rsyslogd
```

### Configure Rsyslog Client

Modifier le fichier de configuration: `nano /etc/rsyslog.conf`

Il faut ajouter des lignes:

!!!Attention!!! Ip dois être changer en fonction de l'ip du server log

```
### Enable sending of logs over UDP add the following line:

*.* @ip:514


### Enable sending of logs over TCP add the following line:

*.* @@ip:514

### Set disk queue when rsyslog server will be down:

$ActionQueueFileName queue
$ActionQueueMaxDiskSpace 1g
$ActionQueueSaveOnShutdown on
$ActionQueueType LinkedList
$ActionResumeRetryCount -1
```

Il faut restart le service rsyslog:

`systemctl restart rsyslog`

### View Client Log

Pour voir les logs des différents servers dans le server de monitoring. Ils sont triés par dossiers qui s'appele par le Hostname de la machine. Dans ces dossiers il y a des fichiers de logs qui 'appele par nom de programme:

Montre le Hostname `ls /var/log`

Montre les fichiers de logs `ls /var/log/%HOSTNAME%` 


## Windows server

### Installer le Windows RSyslog Agent 
Le site internet: https://www.rsyslog.com/windows-agent/windows-agent-download/

<details open>
<summary>Prendre toutes les dépendances (Complète) ou le client avec l'option (Custom) </summary>

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114523210/f40bf19d-7584-4208-b3f8-1b1431dec8b6)
</details>

Aller jusqu'à la fin de l'installation

### La configuration

Ouvrir le programme. Dans l'arborescence aller dans `RulesSets > Default Ruleset > ForwardSyslog > Actions > Rsyslog` 
![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114523210/a45666d9-5465-457f-903b-73646f3d3a64)

<details open>
<summary>Dans ce page, il faut changer le `Syslog Server` avec ip du server log et garder le port 514.</summary>

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114523210/166b3127-182f-46b1-8f3e-360c50e5f1fc)
</details>


<details open>
<summary>!!! Enregistrer au deux endroits!!!</summary>

![image](https://github.com/BonheureAntoine/Reseaux-Entreprise/assets/114523210/3f9fdbf2-d0ae-4339-860a-3ff64888ad6c)
</details>

Attention cette pratique aura pour but de menttre tous les logs dans le même fichier