**Tested**
- [x] nethserver-nextcloud
- [x] nethserver-mysql
- [x] nethserver-postgresql Sync applications that uses postgresql:
- [x] nethserver-webtop5
- [x] nethserver-mattermost
- [x] nethserver-webtop5
    - z-push state not synced
- [ ] nethserver-dnsmasq
- [x] nethserver-squidguard: sync downloaded blacklists (save /var/squidGuard)
- [x] nethserver-pulledpork: sync downloaded rules (/etc/suricata/rules)
- [ ] nethserver-antivirus: sync downloaded rules (/var/lib/clamav)
- [ ] nethserver-samba-audit: sync log file (save /var/log/smbaudit.log)
- [ ] nethserver-freepbx (Requires nethserver-freepbx > 14.0.3, because backup restore was broken)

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

**Not supported**
- ~~nethserver-evebox~~ (add backup first)
- ~~nethserver-getmail~~ (add backup of /var/lib/getmail)
- ~~nethserver-ntopng~~
