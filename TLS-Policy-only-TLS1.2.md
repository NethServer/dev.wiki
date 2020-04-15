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

## Example with httpd

`-SSLProtocol all -SSLv2 -SSLv3 `
`+SSLProtocol all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1`

We could test with .testss.sh it will restrict to only TLS1.2

- before

`TLSv1:     DHE-RSA-CAMELLIA256-SHA DHE-RSA-AES256-SHA ECDHE-RSA-AES256-SHA DHE-RSA-CAMELLIA128-SHA DHE-RSA-AES128-SHA ECDHE-RSA-AES128-SHA CAMELLIA128-SHA AES128-SHA`

`TLSv1.1:   DHE-RSA-CAMELLIA256-SHA DHE-RSA-AES256-SHA ECDHE-RSA-AES256-SHA DHE-RSA-CAMELLIA128-SHA DHE-RSA-AES128-SHA ECDHE-RSA-AES128-SHA CAMELLIA128-SHA AES128-SHA `

`TLSv1.2:   DHE-RSA-AES256-GCM-SHA384 DHE-RSA-AES256-SHA256 ECDHE-RSA-AES256-GCM-SHA384 ECDHE-RSA-AES256-SHA384 DHE-RSA-AES128-GCM-SHA256 DHE-RSA-AES128-SHA256 ECDHE-RSA-AES128-GCM-SHA256 ECDHE-RSA-AES128-SHA256 DHE-RSA-CAMELLIA256-SHA DHE-RSA-AES256-SHA ECDHE-RSA-AES256-SHA DHE-RSA-CAMELLIA128-SHA DHE-RSA-AES128-SHA ECDHE-RSA-AES128-SHA CAMELLIA128-SHA AES128-SHA `

- after 

`TLSv1.2:   DHE-RSA-AES256-GCM-SHA384 DHE-RSA-AES256-SHA256 ECDHE-RSA-AES256-GCM-SHA384 ECDHE-RSA-AES256-SHA384 DHE-RSA-AES128-GCM-SHA256 DHE-RSA-AES128-SHA256 ECDHE-RSA-AES128-GCM-SHA256 ECDHE-RSA-AES128-SHA256 DHE-RSA-CAMELLIA256-SHA DHE-RSA-AES256-SHA ECDHE-RSA-AES256-SHA DHE-RSA-CAMELLIA128-SHA DHE-RSA AES128-SHA ECDHE-RSA-AES128-SHA CAMELLIA128-SHA AES128-SHA `