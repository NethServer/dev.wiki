**Tested**
- [x] nethserver-nextcloud
- [x] nethserver-mysql
- [x] nethserver-postgresql Sync applications that uses postgresql:
- [x] nethserver-webtop5
- [x] nethserver-mattermost
- [x] nethserver-webtop5
    - z-push state not synced
- [ ] nethserver-dnsmasq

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
- ~~nethserver-libvirt~~

**Test todo**

- [ ] nethserver-squidguard: sync downloaded blacklists (save /var/squidGuard)
- [ ] nethserver-freepbx (config mysql and sqlite)
- [ ] nethserver-pulledpork: sync downloaded rules (/etc/suricata/rules)
- [ ] nethserver-antivirus: sync downloaded rules (/var/lib/clamav)
- [ ] nethserver-samba-audit: sync log file (save /var/log/smbaudit.log)
- ~~[ ] nethserver-evebox: dump evebox db? (add to backup data (sqlite ?))~~ not supported
- ~~[ ] nethserver-getmail: sync download status ? (considerate intermediate lock files): (not supported) backup of /var/lib/getmail ?~~
- ~~[ ] nethserver-ntopng: sync ntopng data? (not supported)~~
