      Bug founds
    • [DOM] Found 2 elements with non-unique id #modalCreateVhost-ni: (More info: https://goo.gl/9p2vKq) <input data-v-b50de13a type=​"text" id=​"modalCreateVhost-ni" class=​"form-control">​ <input data-v-b50de13a disabled=​"disabled" type=​"text" id=​"modalCreateVhost-ni" class=​"form-control"> fixed​
    • Icon style should be similar to others → remove apache official logo
      
Virtual hosts

        ◦ Label review: "actions" and "lists, "edit" must have the first capital letter
        ◦ The "Password" should have a button with an “eye” icon to display and hide the field
        ◦ When editing the default vhost: Uncaught (in promise) 

        ◦ Creation form:
            ▪ the key should be calculated by the API and hidden to the user since it doesn’t give any usefull info to the user (API example: https://github.com/NethServer/nethserver-squid/blob/master/api/proxy/create#L39)
            ▪ Display "Virtual host names" as first field (maybe add a “+” button add multiple host names or a simple text-area)
            ▪ Advanced: Allow access, require HTTP authentication, SSL encrypted, root directory listing 
            ▪ FTP: move away from the main dialog. A new dialog to set the password is needed. Report if the virtual host has FTP access enabled in the Virtual Host list. For now, move it under Advanced section.
            ▪ Remove "User name" for FTP access and HTTP authentication -(in the future we could add an extra “User” field to customize the authentication). If FTP or HTTP auth is enabled, display the user in the Virtual Host list
            ▪ DNS record creation will be automatic, the user should be informed with a text-info (see public mailbox page)
            ▪ On virtual host delete, inform the user that the DNS alias will not be deleted
        ◦ The empty state doesn't have the same look and feel of other pages (see https://www.patternfly.org/pattern-library/communication/empty-state/)

Reverse proxy
        ◦ Unify path and virtual host type on a single form: the user shouldn’t see any difference
        ◦ The reverse proxy page is lacking the feature check: the page is available even if nethserver-httpd-proxypass is not installed (to be decided)
        ◦ Label review: "actions" and "lists, "edit" must have the first capital letter
        ◦ The empty state doesn't have the same look and feel of other pages (see https://www.patternfly.org/pattern-library/communication/empty-state/)
        ◦ Let’s try to create a minimal form:
            ▪ Source: it could be /path or domain. Add the “i” button to display the supported syntax
            ▪ Destination URL (instead of Target URL?)
            ▪ Create a “live label” which displays the mapping between source and destination something like “/path” → “http://...”
            ▪ Description
            ▪ Non-editable field should be hidden
            ▪ Advanced: allow from CIDR, certificate selection, accept invalid SSL, forward http header
            ▪ DNS record creation will be automatic, the user should be informed with a text-info (see public mailbox page)
            ▪ On reverse proxy delete, inform the user that the DNS alias will not be deleted


Dashboard: 
        ◦ Pie chart: unify all types into 3 categories (running, idle, spare). If possible transform the pie chart to a gauge where the maximum is read from workers status output 
        ◦ Statistics: ok,use a big number with a small measure uni
        ◦ Informations: display as counters (see samba or proxy dashboard)
        ◦ General idea: try to refactor a bit to have a more uniform look&feel
      
About e Logs: OK
