# MPTCP

How to transform a NethServer on a MPTCP server.

## Install on NethServer

Make sure the system is fully updated:
```
yum update -y
```

Configure extra repositories:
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
```

Remove standard tools:
```
rpm -e --nodeps iproute net-tools
```

Install kernel and mptcp tools:
```
yum --disablerepo=base --enablerepo=bintray-cpaasch-rpm,mptcp install  net-tools-mptcp_v0.94 kernel
yum --disablerepo=base,bintray-cpaasch-rpm --enablerepo=mptcp install iproute
yum --enablerepo=mptcp install shadowsocks-libev glorytun

wget -O /usr/local/bin/multipath https://www.openmptcprouter.com/server/multipath
chmod 755 /usr/local/bin/multipath
```

Set mptcp kernel as default and reboot: 
```
grub2-set-default 0 && reboot
```

## Configuration

### Glorytun
```
mkdir -p /etc/glorytun/tun0
cat <<EOF>/etc/glorytun/tun0/env
PORT=65001
DEV=tun0
SERVER=true
MPTCP=true
IPV6=true
OPTIONS="chacha20 retry count -1 const 50000 timeout 40000 keepalive count 5 idle 60 interval 2 buffer-size 65500 multiqueue"
EOF

echo MYSECRET  > /etc/glorytun/tun0/key
touch /etc/glorytun/tun0/post.sh
chmod a+x /etc/glorytun/tun0/post.sh
systemctl start glorytun@tun0

```

## Sources 

- iproute: https://copr-be.cloud.fedoraproject.org/results/kenjiro/iproute-mptcp/fedora-20-x86_64/iproute-0.88-2.fc21/iproute-0.88-2.fc20.x86_64.rpm
- linux-atm: https://github.com/gsanchietti/linux-atm-rpm
- glorytun: https://github.com/gsanchietti/glorytun-rpm
- shadowsocks-libev: https://copr-be.cloud.fedoraproject.org/results/librehat/shadowsocks/epel-7-x86_64/00761770-shadowsocks-libev/


## Not supported

- simple-obfs
- glorytun-udp
