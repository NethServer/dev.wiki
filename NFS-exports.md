Create a module to exports shared using NFS protocol.

Data could be saved inside `/var/lib/nethserver/exports`. NFS shares should be separated from both ibays and virtual hosts.
  
## Manual procedure
```
yum install nfs-utils nfs4-acl-tools -y
```

Enable services:

```        
config set rpcbind service status enabled access green TCPPort 111 UDPPort 111

mkdir -p /etc/e-smith/db/configuration/defaults/rpcbind
echo "service" > /etc/e-smith/db/configuration/defaults/rpcbind/type
echo "enabled" > /etc/e-smith/db/configuration/defaults/rpcbind/status
echo "green" > /etc/e-smith/db/configuration/defaults/rpcbind/access
echo "111" > /etc/e-smith/db/configuration/defaults/rpcbind/TCPPort
echo "111" > /etc/e-smith/db/configuration/defaults/rpcbind/UDPPort

config set nfs-server service status enabled access green TCPPorts 2049,20048

mkdir -p /etc/e-smith/db/configuration/defaults/nfs-server
echo "service" > /etc/e-smith/db/configuration/defaults/nfs-server/type
echo "enabled" > /etc/e-smith/db/configuration/defaults/nfs-server/status
echo "green" > /etc/e-smith/db/configuration/defaults/nfs-server/access
echo "2049,20048" > /etc/e-smith/db/configuration/defaults/nfs-server/TCPPorts

systemctl enable rpcbind
systemctl enable nfs-server
systemctl start rpcbind
systemctl start nfs-server

signal-event firewall-adjust
```

Add export paths to ``/etc/export``:
```
# vi /etc/exports

/var/lib/nethserver/exports/test1 192.168.10.0/24(rw,sync,no_root_squash,no_all_squash)
```

Finally:
```
exportfs -a
```

Remember to include everything inside the backup
