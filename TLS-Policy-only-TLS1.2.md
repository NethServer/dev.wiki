We are analysing to remove TLS 1.0 and TLS 1.1 that suffer some vulnerabilities some years, even if we could mitigate them. We have started a discussion on the [community forum](https://community.nethserver.org/t/tls-policy-vs-pci-compliance/12843)

We have several services that the event `tls-policy-save` changes the tls protocol or the allowed cipher list


- nethserver-directory

an [action](https://github.com/NethServer/nethserver-directory/blob/master/root/etc/e-smith/events/actions/nethserver-directory-tlspolicy) update the TLS by ldapmodify

- nethserver-mail

`etc/dovecot/dovecot.conf`
`/etc/postfix/main.cf`

- ejabberd

`/etc/ejabberd/ejabberd.yml`

- nethserver-httpd

`/etc/httpd/conf.d/nethserver.conf`

- nethserver-httpd-admin

`/etc/httpd/admin-conf/httpd.conf`

- mattermost (the createlinks expand the configuration zz_mattermost.conf) FIXME: why ?

`  /etc/httpd/conf.d/zz_mattermost.conf`
