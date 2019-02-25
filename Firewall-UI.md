## Diagnostics
 - Conntrack list, delete, delete all
 - `iftop -t` (yum install iftop), with execRaw

## WAN
- if active backup, highlight primary red
- Add divert rules list

## Traffic shaping
- Add QoS rules

## Port forward
- Permit WAN ip with checkbox
- ~Permit use of firewall object in "allow from" field~

## yellow hints

## Firewall Objects
- ~~Allow add more hosts or network to one entry (alias)~~
- ~When creating an object on rule, propagate the object usage~


## Firewall Rules
The aim is to allow admin to understand in the most simple way the rule flow

### Rule Creation Form

1. Source

A search box looking through objects and roles:
- Roles (green, blue, orange, red, ~hotspot~, vpn , firewall) (ivpn?ovpn? it would be great;-))
**role Any not present anymore!**
- Obj :search on host(s)hostgrp,network(s), zone : if doesn't match allow to create a rule with a numeric value (ip address)

2. Destination (same as Source): this should be filtered based on Source selection
3. Services 

A search box looking through :
- Standard services : search box with defined services, if not found allow creation of numeric service, or services range or multiport 

- Applications (L7 filter)-> Show only DROP action in rule action

4. Rule Action (accept, reject, drop)
5. Description

#### Advanced
6. Log checkbox (add rule number in logs to make easier finding rule)
7. Time conditions
8. Allow to choose an interface for source and destination (?)

Inverted source/dest/object not allowed to ensure more readability and avoid unwanted behavior


#### Validation

- check if source and destination belong to the same zone

#### Read

- policies


### Rule List

- each rule must have the following fields in this order:
1. Rule id
2. Source
3. Rule action
4. Destination
5. Service 
6. Description
7. Action (edit, delete...)

Drag and drop will be used to change rules order

### Rule id
Rule number

### Source
- If Role : font of same color of the role - Mouseover show Network and label (s) if present
- If Host /Network/range : font of same color of the role the object belong  - Mouseover : specifications on ip addresses , descriptions ...
- use a switch to enable advanced view of source/dest (need a good cpu)

- Great to have : a separate colour for VPN remote hosts and networks (e.g. violet) + a special mark for "roadwarrior" hosts or "net to net" remote networks  (often in complex environments roadwarrior traffic is used to go to remote networks connected via ipsec or openvpn tunnes)



### Rule Action
- show log if enabled
- show action on green or red with an icon (es. arrow)

### Destination

same as source

### Service 
- Show service as name and protocol/port, trunk to a limited number of characters - mouseover show details (es: show full service , e.g. multiports...)
- Show time condition if present

### Description
-Show a description of service
### Action (edit, delete...)
- default: edit
- others: disable/enable, copy, delete - use icons instead of (or together with) text  where possible

### Others:
It would be great for troubleshooting purposes to permits enable log on all rules (temporary override) in order to find via firewall.log file what rule match a certain type of traffic

## Firewall services Rules
A separate section that shows rules for services of firewall itself (e.g. httpd-admin, ssh, dnsmasq and so on...)

-The list must show all firewall services rules (like the tab network service of the actual neth-gui)
-The user can create its own rules only for specific firewall service

### Firewall Rules creation

1. Source

A search box looking through :
- Roles (green, blue, orange, red, ~hotspot~, vpn , firewall) (ivpn?ovpn? it would be great;-))
**role Any not presente anymore!**
- don't show firewall zone if possible as source
- Obj :search on host(s)hostgrp,network(s), zone : if doesn't match allow to create a rule with a numeric value (ip address)



2. Destination : destination is always the firewall

3. Services 

A search box looking only through firewall services (the only ones defined in the "Services")
Don't allow to create new services nor to choose through "standard" services

4. Rule Action (accept, reject, drop)
5. Description

#### Advanced
6. Log checkbox (add rule number in logs to make easier finding rule)
7. Time conditions
8. Allow to choose an interface for source and destination (?)

#### API

The modification API should maintain a copy of the original db before the rules are applied.
The same db could be used to revert the configuration after apply.

## General settings

Configure following options:
- ExternalPing
- MACValidation
- MACValidationPolicy
- Policy
- NFQ (?)

The API should also take care of:
- ~set the "modified" flag do display the "Apply rules" button inside the UI~



# Not firewall

- category tag: where to place? (Security, Service or NethSecurity or NethService)


