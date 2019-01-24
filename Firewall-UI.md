## Diagnostics
 - Conntrack list, delete, delete all
 - `iftop -t` (yum install iftop), with execRaw

## WAN
- Use provider name (`nslabel`) instead of provider id

## Traffic shaping
- Use provider name (`nslabel`) instead of provider id
- Show bindTo interfaces near class name

## Port forward
- Add support to comma-separated source port
- Disable destination port if souce port has range or commas
- Port forward action must be:
  - edit
  - enable/disable
  - duplicate
  - delete
- Port forward list order by source port
- Change group title with: `Destination: host-name (host-ip) host-description
- Add support to GRE protocol
- Permit WAN ip with checkbox
- Create services list with source port (https 443, smtp 25)
- On port forward list, associate service type to port ( ex. 25 (smtp) )

## yellow hints

* WAN: bandwidth parameters equals to zero




