# UI
* report
  * mail queue
  * mail quota
* config
  * domains
 filter
 mailbox
 limits and policy smtp
* email table
 user mailbox
 shared folders
 alias
* diagnostics
* log email
* getmail

blacklist: From
whitelist: To + From
dkim
guide for client config (port 587, etc)

# New features
* sender transport (sender based smarthost)
* antivirus signatures selection
* stats per domnin (mbox, quota, etc)
* guide to dns config (dkim spf)
* smtp sender restrictions
* blacklist per ip / network
* rate limit
* error in mailq queue

# todo

* getmail
* advanced props (helohost)

# Desired features

* email delivery viewer

# Links

* DMARC https://www.kitterman.com/dmarc/assistant.html
* DMARC https://domainaware.github.io/checkdmarc/


# Notes

* Donʼt do SPF/DKIM/DMARC checking on emails pulled from a remote mailbox
