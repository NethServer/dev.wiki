# Server usage
1. local delivery (to mailbox)
2. relay to other system

# Work Patterns (sysadmin daily operations)
1. new email address
2. new alias
3. view group members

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

- blacklist: From
- whitelist: To + From
- dkim
- guide for client config (port 587, etc)

# New features
* sender transport (sender based smarthost)
* antivirus signatures selection
* stats per domnin (mbox, quota, etc)
* guide to dns config (dkim spf)
* smtp sender restrictions
* blacklist per ip / network
* rate limit
* error in mailq queue
* dynamic group distribution list
* mailboxes "private" addresses
* Custom Postfix myhostname (ns8)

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
* <u>p3scan is deprecated</u>

# Cockpit UI

* Dashboard
* Mail queue (Queue status table, actions: resend, delete )
  - show error status from mailq
* Filter (as Nethgui) + ~~p3scan~~ + throughput chart
* Send (?)
  - advanced props (helohost)
  - SMTP access/relay policies
  - Link to system smarthost
  - Sender validation
  - User-specific smarthost (future) 
* Domains (Domains+DKIM+disclaimer)
* Mailboxes (user/group/public mailbox)
  - "Root can log in as another user" (dovecot master user)
  - global settings (IMAP, POP3, encrypt, global quota, global spam retention)
  - expand mailbox -> inbound aliases
  - for users only: quota usage, mail retriever/getmail
  - for groups, choose delivery type: copy or shared (as ns6)
* Mail addresses (aliases)
  - expand alias -> recipients list
* Connectors configuration
* Settings (?)
  - Cfg queue params: lifetime, qsize
  - Always Bcc
* Log
* About