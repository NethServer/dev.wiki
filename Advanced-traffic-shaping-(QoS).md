## Goal

Improve current QoS implementation for better incoming and outgoing bandwidth control.
The new implementation should at least have the same features of the old one.
A commonly requested feature is also to limit and reserve the bandwith for specific host or protocol, examples:
- 1Mb/s reserved for VoIP
- 10Mb/s maximum speed for HTTP downloads

## Steps 

- [x] Replace Shorewall `Simple` traffic shaping with external script
  ```
  config setprop firewall tc Yes
  touch /etc/shorewall/tcstart
  chmod a+x /etc/shorewall/tcstart
  signal-event firewall-adjust
  ```
- [x] Use tc-gen to create QoS rules
- [x] Evaluate if tc-gen can be replaced by FireQOS **FireQOS is far better than tc-gen**
- [x] Create a default set of rules for commonly used TCP TOS
  
  Initial implementation here: https://github.com/NethServer/nethserver-firewall-base/tree/complex-tc
  - [x] Custom class creation
  - [x] Prevent starvation: `TCPriority`
  - [x] Add linklayer options: `TCLinklayer`
  - [x] Add special voip class option: `TCVoipPriority`
  - [x] Correctly handle rule priorities
  - [X] Tune default class for existing rules with high and low prio + `TCTosOptimization`
  - [x] Migrate old configuration
  - [x] Disable ethernet offloading `ethtool -K ethX tso off gso off gro off`
  - [x] Test with multi-WAN
  - [x] Upgrade UI
  - [ ] Update README
  - [ ] Implement UI for class management

- [x] Add support for rules using on markers
- [x] Add support for rules using NDPI markers

## Tools

### Install tc-gen

```
cd /tmp
wget https://github.com/hkbakke/tc-gen/archive/master.tar.gz
tar xvzf master.tar.gz
mv tc-gen-master/src/tc-gen /sbin/
```

**Shorewall configuration**
```
echo "fireqos clear_all_qos" > /etc/shorewall/tcstart
echo "fireqos start" >> /etc/shorewall/tcstart
```


### Install FireQOS

```
yum install https://github.com/firehol/packages/releases/download/2017-10-14-1440/firehol-3.1.5-1.el7.centos.noarch.rpm --enablerepo=cr
```

### Install netdata
```
yum install https://github.com/firehol/packages/releases/download/2017-10-14-1440/netdata-1.7.0-1.el6.x86_64.rpm
sed -i 's/localhost/0.0.0.0/' /etc/netdata/netdata.conf
systemctl start netdata
config set fw_netdata service access private status enabled TCPPort 19999
signal-event firewall-adjust
```

Access: `http://<servername>:19999/`


## References

QoS scripts:
- https://github.com/hkbakke/tc-gen
- https://github.com/firehol/firehol/wiki/FireQOS 
- FireQOS RPMS: https://github.com/firehol/packages/releases
- FireQOS tutorial: https://github.com/firehol/firehol/wiki/FireQOS-Tutorial

TOS:
- https://en.wikipedia.org/wiki/Type_of_service
- https://www.savvius.com/networking-glossary/tcp_ip_overview/ip/ip_tos/
- https://www.tucny.com/Home/dscp-tos
- http://www.rhyshaden.com/ipdgram.htm

Community:
- https://community.nethserver.org/t/nethserver-vs-pfsense-qos/8580/18
