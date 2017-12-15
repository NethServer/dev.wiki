**Tested**
- [x] nethserver-nextcloud

**Not considered**
- ~~nethserver-collectd: sync /var/lib/collected~~
- ~~nethserver-cups~~
- ~~nethserver-dc~~
- ~~nethserver-letsencrypt~~
- ~~nethserver-nextcloud~~
- ~~nethserver-sssd~~ 
- ~~nethserver-directory~~
- ~~nethserver-ibays~~
- ~~nethserver-mail-server~~

**Test todo**
- [ ] nethserver-dnsmasq


- nethserver-getmail: sync download status ? (intermediate lock files)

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
- nethserver-antivirus: sync downloaded rules? (/var/lib/clamav)
- nethserver-samba-audit: sync log file? (save /var/log/smbaudit.log)
