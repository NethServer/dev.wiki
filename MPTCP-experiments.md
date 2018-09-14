# MPTCP

How to transform a NethServer on a MPTCP server.

## Install on NethServer
Commands:
```
cat <<EOF> /etc/yum.repos.d/bintray-cpaasch-rpm.repo
[bintray-cpaasch-rpm]
name=bintray-cpaasch-rpm
baseurl=https://dl.bintray.com/cpaasch/rpm
gpgcheck=0
repo_gpgcheck=0
enabled=0
priority=1
EOF

cat <<EOF> /etc/yum.repos.d/mptcp.repo
[mptcp]
name=mptcp - nethservice
baseurl=https://nethservice.nethesis.it/mptcp/
gpgcheck=0
repo_gpgcheck=0
enabled=0
priority=1
EOF

rpm -e --nodeps iproute net-tools
yum --disablerepo=base --enablerepo=bintray-cpaasch-rpm,mptcp install  net-tools-mptcp_v0.94 kernel
yum --disablerepo=base,bintray-cpaasch-rpm --enablerepo=mptcp install iproute
grub2-set-default 0 && reboot
yum --enablerepo=mptcp install shadowsocks-libev glorytun

wget -O /usr/local/bin/multipath https://www.openmptcprouter.com/server/multipath
chmod 755 /usr/local/bin/multipath
```
## Sources 
## Not supported

- simple-obfs
- glorytun-udp
