## Problems

- [x] IO errors
```
delete_in_dir(var/lib/nethserver)
IO error encountered -- skipping file deletion
```
- [ ] nethserver-dnsmasq: sync /var/lib/nethserver/dnsmasq/dnsmasq.lease ?


## Description

NethServer hotsync aims to reduce downtime in case of failure.
Normally, when a hardware damage occurs, the time needed to restore service is:

1. fix/buy another server: from 4h to 2 days
2. install OS: 30 minutes
3. restore backup: from 10 minutes to 8 hours

In summary, users are able to start working again with data from the night before failure after a few hours/days.
Using hotsync, time 1 and 3 are 0, 2 is 5 minutes (time to activate spare server). Users are able to start working again in few minutes, using data from a few minutes before the crash.

## Terminology

MASTER is the production system
SLAVE is the spare server

1. SLAVE is switched on, with an IP address different than MASTER
2. Every N minutes, MASTER makes a backup on SLAVE
3. An alert is generated in case of error

## How to activate a SLAVE

1. switch off MASTER if it's on
2. login to SLAVE and launch the activation command

The activation command
- ~~launch yum install and yum update~~
- chk import mysql/postgres/ldap
- launch an event that expands all templates and reboot


## Components

### 1. hotsync
- is a shell script that is launched by cron every 15 minutes
- uses a lockfile to ensure that only one instance at a time is executed
- creates a list of files to be included and another one to be excluded from rsync (using backup-data configuration and hotsync own logic)
- launch backup on MASTER
- launch an rsync that copy listed files from MASTER to SLAVE in a secure manner using stunnel
- if something fails, root is notified with an email
- you can check files that will be copied on the next sync using command `hotsync --dry-run`

### 2. hotsync-spare-packages
- executed on SLAVE, extracts from MASTER configuration backup the list of packages to install and install them

### 3. plugins

It is possible to customize hotsync adding all kind of data through the use of *plugins*.
The directory of plugins is /etc/hotsync.d.
Executable files in this directory, are executed before the sync.

*INCLUDE_FILE* and *EXCLUDE_FILE* are the files that contain the list of files to
include and to exclude to/from hotsync. Those two variables are passed as arguments
to the scripts of this directory when they are executed.

If you want to add files to the sync, append them to the INCLUDE_FILE. Append them to EXCLUDE_FILE to remove from the sync.

## Installation

On both MASTER and SLAVE, install nethserver-hotsync
```
# yum install nethserver-hotsync
```

## Configuration

### Slave configuration

```
[root@slave]# config setprop rsyncd password <PASSWORD>
[root@slave]# config setprop hotsync role slave
[root@slave]# config setprop hotsync MasterHost <MASTER_IP>
[root@slave]# signal-event nethserver-hotsync-update
```

### Master configuration

```
[root@master]# config setprop rsyncd password <PASSWORD>
[root@master]# config setprop hotsync role master
[root@master]# config setprop hotsync SlaveHost <SLAVE_IP>
[root@master]# signal-event nethserver-hotsync-update
```
The \<PASSWORD\> must to be the same on master and slave.

If mysql or postgresql are installed, they will be synced by default. To disable databases sync
```
[root@master]# config setprop hotsync databases disabled
[root@master]# signal-event nethserver-hotsync-update
```







## Restore: put SLAVE in production

- [ ] switch off MASTER
- [ ] from bash execute:
```
# hotsync-slave
```
- [ ] from NethGUI restore the configuration backup (data are already synced)

Manual operation needed to put SLAVE in production:
- connect modem to spare
- connect backup HD to spare
- connect router

To put again in production original server, configure it as SLAVE, sync it, switch off current MASTER and restore configuration backup.

## TODO

- [x] save lastsync timestamp to view in web gui
- [x] all package list
- ~~PostgreSQL~~ nethserver-postgresql and nethserver-postgresql94 doesn't have a backup, but application that uses pgsql have it. 
  - [x] nethserver-webtop 
  - [x] nethserver-mattermost

- [ ] ~~allow change of sync time~~ useless
- [ ] sync of KVM virtual machines
  - [virt-backup.pl](http://repo.firewall-services.com/misc/virt/virt-backup.pl)?
- [ ] ~~mysql replication~~ you can disable mysql sync and configure replication manually
- [ ] alarms and monitoring
- [ ] ~~try lsync~~ tried in firewall HA, it isn't reliable
- [x] rsyncd+stunnel instead of ssh
- [ ] ~~try nbd~~ nbd seems to be unadaptable in this scenario
- [ ] ~~try to invert logic: SLAVE connect to MASTER instead of MASTER connect to SLAVE~~
- [x] add pluggable scripts
- [ ] check if https://github.com/NethServer/nethserver-hotsync/blob/master/root/etc/e-smith/events/actions/nethserver-hotsync-load-mysql-tables is still useful and refactor

## Application to sync

List of all application in NethServer. Many of them should just work, but maybe a few need some work

- ~~nethserver-collectd: sync /var/lib/collected?~~
- ~~nethserver-cups~~
- ~~nethserver-dc~~ test in depth
- nethserver-getmail: sync download status ? (intermediate lock files)
- ~~nethserver-letsencrypt~~
- ~~nethserver-nextcloud~~
- nethserver-squidguard: sync downloaded blacklists? (save /var/squidGuard)
- nethserver-webtop5: sync z-push state? (save zpush status)
- nethserver-dnsmasq: sync dhcp leases? (save lease file)
- nethserver-evebox: dump evebox db? (add to backup data (sqlite ?))
- nethserver-freepbx (config mysql and sqlite)
- nethserver-libvirt
- [x] nethserver-mysql
- nethserver-ntopng: sync ntopng data? (no backup)
- [x] nethserver-postgresql Sync applications that uses postgresql:
  - [x] nethserver-webtop5
  - [x] nethserver-mattermost
- nethserver-pulledpork: sync downloaded rules? (/etc/suricata/rules)
- ~~nethserver-sssd~~ 
- nethserver-antivirus: sync downloaded rules? (/var/lib/clamav)
- ~~nethserver-directory~~
- ~~nethserver-ibays~~
- ~~nethserver-mail-server~~
- nethserver-samba-audit: sync log file? (save /var/log/smbaudit.log)

