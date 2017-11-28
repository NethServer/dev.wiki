NethServer hotsync aims to reduce downtime in case of failure.
Normally, when an hardware damage occurs, time needed to restore service is:

1. Fix/buy another server: from 4h to 2 days
2. Install OS: 30 minutes
3. Restore backup: from 10 minutes to 8 hours

In summary, users are able to start working again with data from tha night before failure after few hours/days.
Using hotsync, time 1 and 3 are 0, 2 is 5 minutes (time to activate spare server). Users are able to start working again in few minutes, using data from few minutes before

Terminology:

SERVER is the production system
SPARE is the spare server

1. SPARE is switched on, with an IP address different than SERVER
2. every N minutes, SERVER makes a backup on SPARE
3. An alert is generated in case of error

How to activate a SPARE

1. switch off SERVER if it's on
2. login to SPARE and launch the activation command

The activation command
- launch yum install and yum update
- chk import mysql/postgres/ldap
- launch an event that expand all templates and reboot

## Current implementation components
### hotsync-setup
- configure ssh passwordless access from SERVER to SPARE

### hotsync
- is a shell script that is launched by cron every 15 minutes
- uses a lockfile to ensure that only one instance at time is executed
- creates a list of file to include and exclude from rsync (using backup-data configuration and hotsync own logic)
- launch backup on SERVER
- launch an rsync that copy listed files from SERVER to SPARE

### hotsync-spare-packages
- executed on SPARE, extract from SERVER configuration backup the list of packages to install and install them



## Current implementation configuration

Setup 10.0.0.2 as SPARE, using 222 as ssh port

```
 [root@server]# config setprop hotsync RemoteHost 10.0.0.2
 [root@server]# config setprop hotsync RemoteSSHPort 22
 [root@server]# config setprop hotsync role master
 [root@server]# signal-event nethserver-hotsync-update
```

Exchange ssh keys

```
 [root@server]# hotsync-setup
```

Set role as "spare" on SPARE
``` 
 [root@spare]# config setprop hotsync role spare
 [root@spare]# signal-event nethserver-hotsync-update

```

If mysql is installed, it will be synced by default. To disable mysql syncing
```
 [root@server]# config setprop hotsync mysql disabled
 [root@server]# signal-event nethserver-hotsync-update
```

- sync is done every 15 minutes
- if something fails, root is notified with an email
- you can check files that will be copied on the next sync using command `hotsync --dry-run`


## Restore
To put in SPARE in production
- switch off SERVER
- from NethGUI, restore configuration backup (data are already synced)

Manual operation needed to put SPARE in production:
- connect modem to spare
- connect backup HD to spare
- connect router

To put again in production original server, configure it as SPARE, sync it, switch off current SERVER and restore configuration backup.

## TODO

- allow change of sync time
- sync of KVM virtual machines
  - [virt-backup.pl](http://repo.firewall-services.com/misc/virt/virt-backup.pl)?
- mysql replication?
- missing update from 6 to 7
- better alarms and monitoring
- try lsync

## Application to sync

List of all application in NethServer. Many of them should just work, but maybe a few need some work
- nethserver-backup-config
- nethserver-backup-data
- nethserver-base
- nethserver-cgp
- nethserver-collectd
- nethserver-createiso
- nethserver-cups
- nethserver-dc.x86_64 
- nethserver-dc-debuginfo.x86_64 
- nethserver-diagtools
- nethserver-firewall-base
- nethserver-getmail
- nethserver-hosts
- nethserver-httpd
- nethserver-httpd-admin
- nethserver-letsencrypt
- nethserver-lightsquid
- nethserver-lsm
- nethserver-mock
- nethserver-net-snmp
- nethserver-nextcloud
- nethserver-nut
- nethserver-phonehome
- nethserver-php
- nethserver-release
- nethserver-smartd
- nethserver-squidguard
- nethserver-vsftpd
- nethserver-webtop5
- nethserver-yum
- nethserver-c-icap
- nethserver-dnsmasq
- nethserver-ejabberd
- nethserver-evebox
- nethserver-freepbx
- nethserver-ipsec-tunnels
- nethserver-janus
- nethserver-lang-cs
- nethserver-lang-de
- nethserver-lang-el
- nethserver-lang-en
- nethserver-lang-es
- nethserver-lang-fr
- nethserver-lang-hu
- nethserver-lang-it
- nethserver-lang-nl
- nethserver-lang-pt
- nethserver-lang-ro
- nethserver-lang-ru
- nethserver-lang-sr
- nethserver-lang-sv
- nethserver-lang-tr
- nethserver-lib
- nethserver-libvirt
- nethserver-memcached
- nethserver-mysql
- nethserver-ntopng
- nethserver-ntp
- nethserver-openvpn
- nethserver-owncloud
- nethserver-p3scan
- nethserver-postgresql
- nethserver-pulledpork
- nethserver-redis
- nethserver-register
- nethserver-restore-data
- nethserver-samba
- nethserver-snort
- nethserver-spamd
- nethserver-squid
- nethserver-squidclamav
- nethserver-sssd
- nethserver-suricata
- nethserver-tomcat
- nethserver-unbound
- nethserver-unixODBC
- nethserver-xinetd
- nethserver-antivirus
- nethserver-devtools
- nethserver-directory
- nethserver-duc
- nethserver-firewall-base-ui
- nethserver-httpd-proxypass
- nethserver-hylafax
- nethserver-iaxmodem
- nethserver-ibays
- nethserver-mail-common
- nethserver-mail-filter
- nethserver-mail-server
- nethserver-mail-smarthost
- nethserver-ndpi
- nethserver-nethvoice14
- nethserver-openssh
- nethserver-phonebook-mysql
- nethserver-rh-php56-php-fpm
- nethserver-roundcubemail
- nethserver-samba-audit
- nethserver-virtualhosts
- nethserver-avahi
- nethserver-nethforge-release