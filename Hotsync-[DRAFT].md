NethServer hotsync aims to reduce downtime in case of failure.
Normally, when a hardware damage occurs, the time needed to restore service is:

1. Fix/buy another server: from 4h to 2 days
2. Install OS: 30 minutes
3. Restore backup: from 10 minutes to 8 hours

In summary, users are able to start working again with data from the night before failure after a few hours/days.
Using hotsync, time 1 and 3 are 0, 2 is 5 minutes (time to activate spare server). Users are able to start working again in few minutes, using data from a few minutes before the crash.

Terminology:

MASTER is the production system
SLAVE is the spare server

1. SLAVE is switched on, with an IP address different than MASTER
2. every N minutes, MASTER makes a backup on SLAVE
3. An alert is generated in case of error

How to activate a SLAVE

1. switch off MASTER if it's on
2. login to SLAVE and launch the activation command

The activation command
- ~~launch yum install and yum update~~
- chk import mysql/postgres/ldap
- launch an event that expands all templates and reboot

## Current implementation components
### hotsync-setup
- configure ssh passwordless access from MASTER to SLAVE

### hotsync
- is a shell script that is launched by cron every 15 minutes
- uses a lockfile to ensure that only one instance at a time is executed
- creates a list of file to include and exclude from rsync (using backup-data configuration and hotsync own logic)
- launch backup on MASTER
- launch an rsync that copy listed files from MASTER to SLAVE

### hotsync-spare-packages
- executed on SLAVE, extract from MASTER configuration backup the list of packages to install and install them



## Current implementation configuration

Setup 10.0.0.2 as SLAVE. In this example, port 222 is used as ssh port. Default is 22 and if your ssh port is 22, you can skip `config setprop hotsync RemoteSSHPort 222` setprop

```
 [root@server]# config setprop hotsync RemoteHost 10.0.0.2
 [root@server]# config setprop hotsync RemoteSSHPort 222
 [root@server]# config setprop hotsync role master
 [root@server]# signal-event nethserver-hotsync-update
```

Exchange ssh keys

```
 [root@server]# hotsync-setup
```

Set role as "spare" on SLAVE
``` 
 [root@spare]# config setprop hotsync role spare
 [root@spare]# signal-event nethserver-hotsync-update

```

If mysql is installed, it will be synced by default. To disable mysql sync
```
 [root@server]# config setprop hotsync mysql disabled
 [root@server]# signal-event nethserver-hotsync-update
```

- sync is done every 15 minutes
- if something fails, root is notified with an email
- you can check files that will be copied on the next sync using command `hotsync --dry-run`


## Restore
To put in SLAVE in production
- switch off MASTER
- from NethGUI, restore configuration backup (data are already synced)

Manual operation needed to put SLAVE in production:
- connect modem to spare
- connect backup HD to spare
- connect router

To put again in production original server, configure it as SLAVE, sync it, switch off current MASTER and restore configuration backup.

## TODO

- ~~PostgreSQL~~ nethserver-postgresql and nethserver-postgresql94 doesn't have a backup, but application that uses pgsql have it. 
  - nethserver-webtop 
  - nethserver-mattermost **DONE** https://github.com/Stell0/nethserver-hotsync/tree/pgsql

- ~~allow change of sync time~~ useless
- sync of KVM virtual machines
  - [virt-backup.pl](http://repo.firewall-services.com/misc/virt/virt-backup.pl)?
- ~~mysql replication~~ you can disable mysql sync and configure replication manually
- alarms and monitoring
- ~~try lsync~~ tried in firewall HA, it isn't reliable
- ~~try rsyncd~~ weak authentication, no encryption (see man rsyncd.conf). Since we are moving sensitive data, this is not acceptable
- ~~try nbd~~ nbd seems to be unadaptable in this scenario
- try to invert logic: SLAVE connect to MASTER instead of MASTER connect to SLAVE
- add pluggable scripts **DONE** https://github.com/Stell0/nethserver-hotsync/tree/scripts

## Application to sync

List of all application in NethServer. Many of them should just work, but maybe a few need some work

- nethserver-backup-config
- nethserver-backup-data
- nethserver-base
- nethserver-cgp
- nethserver-cockpit
- nethserver-collectd
- nethserver-createiso
- nethserver-cups
- nethserver-dc
- nethserver-diagtools
- nethserver-firewall-base
- nethserver-getmail
- nethserver-hosts
- nethserver-httpd
- nethserver-httpd-admin
- nethserver-letsencrypt
- nethserver-lightsquid
- nethserver-lsm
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
- nethserver-c-icap
- nethserver-dnsmasq
- nethserver-don-debuginfo
- nethserver-ejabberd
- nethserver-evebox
- nethserver-freepbx
- nethserver-ipsec-tunnels
- nethserver-janus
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
- nethserver-openssh
- nethserver-phonebook-mysql
- nethserver-rh-php56-php-fpm
- nethserver-roundcubemail
- nethserver-samba-audit
- nethserver-virtualhosts
- webtop5-core
- webtop5-libs
- webtop5-zpush
- letsencrypt.sh
- nethserver-avahi
- nethserver-don
- nethserver-nethforge-release
