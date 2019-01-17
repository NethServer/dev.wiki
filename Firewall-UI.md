## Network
- [x] show subnet mask in CIDR notation
- [x] show gateway of red interfaces (details section or other way)
- [x] show gateway of green interface if there are no red networks 
- [x] show actual routing table (ip ro)
- [x] show link state for active interfaces
- [x] interface's label could be generated (multiWAN provider)
- [x] show a standard label name(customizable) when editing a new interface (e.g. green1)


### Actions to do automatically when a new red is created

- [x] create a provider with same label's name, if label is not provided, use `redX`
- [x] set a weigh equal to 1

## Firewall dashboard

- [x] network topology
- [x] provider status
- [x] number of: rules, port forwards, objects, source nat, routes, hosts (from arp scan), vpns
- [x] status of: web proxy, web filter, ips, fail2ban, hotspot, flashstart
- [x] number of connections for each protocol (from conntrack)

## WAN section

This section hosts the specific parameters of Internet connectivities : MultiWAN and bandwidth.
This section must allow editing of following parameters for each red:
* provider name (reuse nslabel parameter from network interface)
* Weight
* Upload bandwidth
* Download bandwidth

### yellow hints

* Provider name equal to standard
* bandwidth parameters equals to zero (only in traffic shaping?)


A separate box must allow to configure the Multiwan general parameters:

* mode
* control IPs
* fine configuration of the service (3 fields)
* email notify settings


## Traffic Shaping section
A separate section that shows service classes and allows to create new ones.

* If there are no classes (new install), present a wizard or button to create a default minimal configuration.

Show also:
- fireqos status
- 

Check if is it possible to define a service class for a specific interface/connectivity?

### yellow hints
* bandwidth parameters equals to zero



