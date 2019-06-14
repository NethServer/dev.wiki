### Bug founds

- Icon style should be similar to others → ~~remove apache official logo~~ stephdl20190606
      
### Virtual hosts

- ~~Label review: "actions" and "lists, "edit" must have the initial letter capitalized~~ stephdl
- ~~The "Password" should have a button with an “eye” icon to display and hide the field~~ stephdl 20190603
- ~~When editing the default vhost: Uncaught (in promise)~~ (stephdl 20190527)

- Creation form:
     - ~~the key should be calculated by the API and hidden to the user since it doesn’t give any useful info to the user (API example: https://github.com/NethServer/nethserver-squid/blob/master/api/proxy/create#L39)~~ stephdl 20190606
     - Display "Virtual host names" as the first field (maybe add a “+” button add multiple host names or a ~~simple text-area~~ stephdl 20190606)
     - ~~Advanced: Allow access, require HTTP authentication, SSL encrypted, root directory listing~~ stephdl20190528
     - FTP: move away from the main dialog. A new dialog to set the password is needed. Report if the virtual host has FTP access enabled in the Virtual Host list. ~~For now, move it under Advanced section~~ stephdl20190528
     - Remove "User name" for FTP access and HTTP authentication (in the future we could add an extra “User” field to customize the authentication).  ~~FTP or HTTP auth is enabled, display a corresponding icon in the Virtual Host list~~ stephdl 20190606

     - ~~DNS record creation will be automatic, the user should be informed with a text-info (see public mailbox page)~~ STEPHDL 20190528
     - ~~On virtual host delete, inform the user that the DNS alias will not be deleted~~ stephdl 20190528

- ~~The empty state doesn't have the same look and feel of other pages (see https://www.patternfly.org/pattern-library/communication/empty-state/)~~ default vhost is alway here stephdl 20190606

### Reverse proxy
- ~~Unify path and virtual host type on a single form: the user shouldn’t see any difference~~ stephdl 20190610
- ~~The reverse proxy page is lacking the feature check: the page is available even if nethserver-httpd-proxypass is not installed (to be decided)~~ now proxypass UI is installed all the time
- ~~Label review: "actions" and "lists, "edit" must have the initial letter capitalized~~ stephdl 20190610
- ~~The empty state doesn't have the same look and feel of other pages (see https://www.patternfly.org/pattern-library/communication/empty-state/)~~ stephdl 20190610
-  Let’s try to create a minimal form:
    - ~~Source: it could be /path or domain. Add the “i” button to display the supported syntax~~ stephdl 201906
    - ~~Destination URL (instead of Target URL?)~~ stephdl 201906
    - Create a “live label” which displays the mapping between source and destination something like “/path” → “http://...”
    - Description
    - ~~Non-editable field should be hidden~~
    - ~~Advanced: allow from CIDR, certificate selection, accept invalid SSL, forward http header~~ stephdl 20190611
    - ~~textarea for ValidFrom~~ stephdl 20190611
    - ~~DNS record creation will be automatic, the user should be informed with a text-info (see public mailbox page)~~ stephdl 20190610
    - ~~On reverse proxy delete, inform the user that the DNS alias will not be deleted~~ stephdl 20190610


### Dashboard: 
- ~~Pie chart: unify all types into 3 categories (running, idle, spare)~~ (stephdl 20190528). If possible transform the pie chart to a gauge where the maximum is read from workers status output 
- ~~Statistics: ok, use a big number with a small measure uni~~ stephdl 20190613
- ~~Information: display as counters (see samba or proxy dashboard)~~ stephdl 20190613
- General idea: try to refactor a bit to have a more uniform look&feel
      
### About e Logs: OK
