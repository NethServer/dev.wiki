## Diagnostics
 - Conntrack list, delete, delete all
 - `iftop -t` (yum install iftop), with execRaw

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
- ~Add support to comma-separated source port~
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

# Not firewall

- ~Try to remove application header~
- ~Move the "add shortcut" inside the dashboard or app list~
- category tag: where to place? (Security, Service or NethSecurity or NethService)


