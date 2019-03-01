# Wizard ideas

Each complex module should have its own wizard to guide the user into the first configuration.

## Firewall

- if the server doesn't have a red interface, force the user to do it
- show the default policy (everything allowed/blocked)
- if selected policy is blocked, give a list of well-known services that should be allowed

## First configuration

- welcome
- restore backup
- set hostname
- set date e time
- security level, limit access to port 980 and 22
- if the server should be a gateway, configure the red interface (ethernet or pppoe)
- review the configuration before apply

***

## Networks improvements
### Route sections
Some part of the route can be not visible (e.g. netmask), need too much scroll if routes are many
Improve space management on routes section 
* if possible one rule for row would be great
* if not possible having rules grouped by gateway could be an improvement
* verify that every route is clearly displayed

### Zones
* Display zones in the network section is very useful, even only in read mode.


_Hint for the future_ : For better clarity, it may make sense to move zone management (create/delete) in the _network_ section instead of _firewall objects_.

 Probably it's not easy/possible because zones now are part of _firewall_ sections whereas network is part of _core_ section


### Details
Sometimes see all details together can be useful, I' d like to have a button "Expand all details" 


### Improvements on "more info" section
* show mac address near interface name (without the need of click in more info section)
* move "more" info inside "details" section
* Calculate public IP,reverse e country only on red interfaces

### Bridge -Bond
* Permit to create a bond or bridge on an already defined zone

