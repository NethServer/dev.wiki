## Diagnostics
 - Conntrack list, delete, delete all
 - `iftop -t` (yum install iftop), with execRaw
## Objects
- service: protocol TCPUDP not found in protocol list

## WAN
- ~Hide graph by default~
- speedtest: disable fireqos
- if active backup, highlight primary red
- ~Wan configuration same style as "Password policy" from Users page~
- ~Wan list closed by default: if IN/OUT is 0, add a warning symbol~
- Divert rules list ... where?

## Traffic shaping
- ~Hide graph by default~
- ~Show bindTo interfaces near class name~
- ~Classes: reduce line height (download and upload on same line)~
- QoS rules...where?

## Port forward
- Add support to comma-separated source port
- ~Disable destination port if soruce port has range or commas~
- ~Port forward action must be:~
  - ~edit~
  - ~enable/disable~
  - ~duplicate~
  - ~delete~
- ~Port forward list order by source port~
- ~Change group title with: `Destination: host-name (host-ip) host-description~
- ~Add support to GRE protocol~
- Permit WAN ip with checkbox
- ~Create services list with source port (https 443, smtp 25)~
- ~On port forward list, associate service type to port ( ex. 25 (smtp) )~

## yellow hints

# Firewall menu

- ~separate sNAT from port forwarding~

## Firewall Objects
- remove time conditions from firewall objects, put them in a separate section , they will be shared with content filter 
- Tab order:  Host (s) -  Host groups - Network (s) - IP Range - Zones - Services
- Allow add more hosts or network to one entry (alias)


## Firewall Rules
The aim is to allow admin to understand in the most simple way the rule flow

### Rule Creation Form

1. Source

  A radio button with
- Role (green, blue, orange, red, ~hotspot~, vpn , firewall) (ivpn?ovpn? it would be great;-))
- Obj :search on host(s)hostgrp,network(s), zone : if doesn't match allow to create a rule with a numeric value (ip address)

~Invert checkbox~

2. Destination (same as Source)
3. Services 

 A radio button with
- Standard services : search box with defined services, if not found allow creation of numeric service, or services range or multiport 

  ~Invert checkbox (only for this kind of services, not valid for DPI)~

- Applications (L7 filter): search box looking through DPI definitions (convert reject in drop if needed)

4. Rule Action (accept, reject, drop)
5. Log checkbox (add rule number in logs to make easier finding rule)
6. ~Quick rule (checkbox) -> rule acts on every connection, also on related and established~
7. Time condition
8. Description

#### For advanced view:
Allow to choose an interface for source and destination.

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
- ~If inverted ! sign before the source~
- Great to have : a separate colour for VPN remote hosts and networks (e.g. violet) + a special mark for "roadwarrior" hosts or "net to net" remote networks  (often in complex environments roadwarrior traffic is used to go to remote networks connected via ipsec or openvpn tunnes)


### Rule Action
- show quick 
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
It would be great for troubleshooting pourposes to permits enable log on all rules (temporary override) in order to find via firewall.log file what rule match a certain tipe of traffic




# Not firewall

- ~Try to remove application header~
- ~Move the "add shortcut" inside the dashboard or app list~
- category tag: where to place? (Security, Service or NethSecurity or NethService)


