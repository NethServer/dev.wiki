We are analysing to remove TLS 1.0 and TLS 1.1 that suffer some vulnerabilities some years, even if we could mitigate them. We have started a discussion on the [community forum](https://community.nethserver.org/t/tls-policy-vs-pci-compliance/12843), the purpose is to propose only TLS1.2 by a newer TLS policy, but The sysadmin will enable it on his own by a dropdown.

we have some documentation available, one from redhat (check each services): https://access.redhat.com/articles/1462183

https://bettercrypto.org/

## Services 

The event `tls-policy-save` changes the tls protocol or the allowed cipher list of several services. Each service needs to implement their changes from its configuration files listed below.


- nethserver-directory

an [action](https://github.com/NethServer/nethserver-directory/blob/master/root/etc/e-smith/events/actions/nethserver-directory-tlspolicy) update the TLS by ldapmodify

- nethserver-mail


`etc/dovecot/dovecot.conf`
We use a similar list of cipher than httpd

`/etc/postfix/main.cf`
We provide a `may` configuration for compatibility, maybe we do not use tls if the remote server cannot use it. We use a similar list of cipher than httpd

- ejabberd

`/etc/ejabberd/ejabberd.yml`
We use a similar list of cipher than httpd

- nethserver-httpd

`/etc/httpd/conf.d/nethserver.conf`
see test below 

- nethserver-httpd-admin

`/etc/httpd/admin-conf/httpd.conf`
This policy has a more restricted cipher list than the httpd one, but we still use TLS1.1 and TLS 1.0

- mattermost (the createlinks expand the configuration zz_mattermost.conf) FIXME: why ?

`  /etc/httpd/conf.d/zz_mattermost.conf`

## Example with httpd

```
-SSLProtocol all -SSLv2 -SSLv3
+SSLProtocol all -SSLv2 -SSLv3 -TLSv1 -TLSv1.1
```

We could test with .testss.sh it will restrict to only TLS1.2, we can see that we have a limited cipher list allowed, it is something that could block old ssl client to communicate with the httpd server (cf the list of client) 

- before

`TLSv1:     DHE-RSA-CAMELLIA256-SHA DHE-RSA-AES256-SHA ECDHE-RSA-AES256-SHA DHE-RSA-CAMELLIA128-SHA DHE-RSA-AES128-SHA ECDHE-RSA-AES128-SHA CAMELLIA128-SHA AES128-SHA`

`TLSv1.1:   DHE-RSA-CAMELLIA256-SHA DHE-RSA-AES256-SHA ECDHE-RSA-AES256-SHA DHE-RSA-CAMELLIA128-SHA DHE-RSA-AES128-SHA ECDHE-RSA-AES128-SHA CAMELLIA128-SHA AES128-SHA `

`TLSv1.2:   DHE-RSA-AES256-GCM-SHA384 DHE-RSA-AES256-SHA256 ECDHE-RSA-AES256-GCM-SHA384 ECDHE-RSA-AES256-SHA384 DHE-RSA-AES128-GCM-SHA256 DHE-RSA-AES128-SHA256 ECDHE-RSA-AES128-GCM-SHA256 ECDHE-RSA-AES128-SHA256 DHE-RSA-CAMELLIA256-SHA DHE-RSA-AES256-SHA ECDHE-RSA-AES256-SHA DHE-RSA-CAMELLIA128-SHA DHE-RSA-AES128-SHA ECDHE-RSA-AES128-SHA CAMELLIA128-SHA AES128-SHA `

- after 

`TLSv1.2:   DHE-RSA-AES256-GCM-SHA384 DHE-RSA-AES256-SHA256 ECDHE-RSA-AES256-GCM-SHA384 ECDHE-RSA-AES256-SHA384 DHE-RSA-AES128-GCM-SHA256 DHE-RSA-AES128-SHA256 ECDHE-RSA-AES128-GCM-SHA256 ECDHE-RSA-AES128-SHA256 DHE-RSA-CAMELLIA256-SHA DHE-RSA-AES256-SHA ECDHE-RSA-AES256-SHA DHE-RSA-CAMELLIA128-SHA DHE-RSA AES128-SHA ECDHE-RSA-AES128-SHA CAMELLIA128-SHA AES128-SHA `

### Client able to communicate with TLS1.2

```
 Android 4.2.2                No connection
 Android 4.4.2                TLSv1.2 DHE-RSA-AES256-GCM-SHA384, 2048 bit DH  
 Android 5.0.0                TLSv1.2 DHE-RSA-AES128-GCM-SHA256, 2048 bit DH  
 Android 6.0                  TLSv1.2 DHE-RSA-AES128-GCM-SHA256, 2048 bit DH  
 Android 7.0                  TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384, 256 bit ECDH (P-256)
 Android 8.1 (native)         TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384, 256 bit ECDH (P-256)
 Android 9.0 (native)         TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384, 256 bit ECDH (P-256)
 Chrome 65 Win 7              TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384, 256 bit ECDH (P-256)
 Chrome 73 (Win 10)           TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384, 256 bit ECDH (P-256)
 Firefox 62 Win 7             TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384, 256 bit ECDH (P-256)
 Firefox 66 (Win 8.1/10)      No connection
 IE 6 XP                      No connection
 IE 7 Vista                   No connection
 IE 8 Win 7                   No connection
 IE 8 XP                      No connection
 IE 11 Win 7                  TLSv1.2 DHE-RSA-AES256-GCM-SHA384, 2048 bit DH  
 IE 11 Win 8.1                TLSv1.2 DHE-RSA-AES256-GCM-SHA384, 2048 bit DH  
 IE 11 Win Phone 8.1          TLSv1.2 ECDHE-RSA-AES128-SHA256, 256 bit ECDH (P-256)
 IE 11 Win 10                 TLSv1.2 DHE-RSA-AES256-GCM-SHA384, 2048 bit DH  
 Edge 15 Win 10               TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384, 256 bit ECDH (P-256)
 Edge 17 (Win 10)             TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384, 256 bit ECDH (P-256)
 Opera 60 (Win 10)            TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384, 256 bit ECDH (P-256)
 Safari 9 iOS 9               TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384, 256 bit ECDH (P-256)
 Safari 9 OS X 10.11          TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384, 256 bit ECDH (P-256)
 Safari 10 OS X 10.12         TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384, 256 bit ECDH (P-256)
 Apple ATS 9 iOS 9            TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384, 256 bit ECDH (P-256)
 Tor 17.0.9 Win 7             No connection
 Java 6u45                    No connection
 Java 7u25                    No connection
 Java 8u161                   TLSv1.2 DHE-RSA-AES256-GCM-SHA384, 2048 bit DH  
 Java 9.0.4                   TLSv1.2 DHE-RSA-AES256-GCM-SHA384, 2048 bit DH  
 OpenSSL 1.0.1l               TLSv1.2 DHE-RSA-AES256-GCM-SHA384, 2048 bit DH  
 OpenSSL 1.0.2e               TLSv1.2 DHE-RSA-AES256-GCM-SHA384, 2048 bit DH  
 OpenSSL 1.1.0j (Debian)      TLSv1.2 DHE-RSA-AES256-GCM-SHA384, 2048 bit DH  
 OpenSSL 1.1.1b (Debian)      TLSv1.2 DHE-RSA-AES256-GCM-SHA384, 2048 bit DH  
 Thunderbird (60.6)           TLSv1.2 ECDHE-RSA-AES256-GCM-SHA384, 256 bit ECDH (P-256)
```

### Progress or not for security

We have increased the security of connection however testssl.sl still complains that we use cipher 128 and 256 bits

` Average: SEED + 128+256 Bit CBC ciphers       offered`

` LUCKY13 (CVE-2013-0169), experimental     potentially VULNERABLE, uses cipher block chaining (CBC) ciphers with TLS. Check patches`
