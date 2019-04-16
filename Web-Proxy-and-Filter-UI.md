Actual situation:
-----------------
3 menù item:
- Web proxy stats (report)
- Web content filter (gateway)
  - General
  - Profiles
  - Filters
  - Times
  - Custom categories
  - Blacklists
  - Antivirus
- Web proxy (gateway)
  - Proxy
  - Domains, Hosts, Sites without Proxy
  - Rules
  - Cache

Redesign
--------
8 menù items
 - Dashboard (stats)

 - Proxy, general configuration (actually in Proxy and Cache), Bypass (source and destination), destinations are: sites, domains, ip, cidr, fw objects not in green; source are host,ip or cidr if not authenticated, users and groups otherwise.
   - safe ports
   - proxy port 
   - Useful to have an "info" (like the one in network) that shows  trusted networks (they are allowed to use the proxy)
   - Message when save in auth or manual mode -> suggested to create block rule for http and https traffic 


 - Proxy rules

 - Filter
   - general configs (actually in General with Antivirus)
   - Profiles (crud via wizard (name, who, create or select filters (select categories), times) )
 - Categories (show pre-defined categories urls or create custom)

 - Logs
 - About