# Module helpers

Each cockpit module has its own helpers for reading/writing the configuration and execute actions.
All helpers are saved inside `/usr/libexec/nethserver/api/<controller_name>/` directory.

Helpers:
- create: create a new record and apply the configuration
- read: read the system status and the current configuration
- update { object }
- delete { key }
- validate { key }


- create { object }
```
  {"props":{"IpAddress":"192.168.5.205","Description":"nethvoice s viluppo"},"name":"yamakako.nethesis.it","type":"remote"}
```
- read { key }?
```
  { "name": "myobjectname" }
```
- update { object }
```
  {"props":{"IpAddress":"192.168.5.205","Description":"nethvoice sviluppo"},"name":"yamakako.nethesis.it","type":"remote"}
```
- delete { key }
```
  { "name": "myobjectname" }
```
- validate { key }
```
  {"props":{"IpAddress":"192.168.5.205","Description":"nethvoice sviluppo"},"name":"yamakako.nethesis.it","type":"remote"}
```

User example:

- /usr/libexec/nethserver/api/users/
  create { object }
  read { key }?
  update { object }
  delete { key }
  validate { key }



Each controller can have 3 helpers:
- `get`: read and report the status and the configuration of the modules
- `validate`: validate the input using syntax validators and system-wide validators
- `put`: update the database and execute the events

Each helper:
- must be an executable file, it can be written in any language depending on the task
  Example: `/usr/libexec/nethserver/openssh/read`.
- uses JSON format for input and output; the JSON can must be read as input from STDIN
- can use other helpers to execute multiple actions, the helpers must be placed in the same directory (eg. `/usr/libexec/nethserver/openssh/help1-read`)

## Output format

### get

The read help should output the status of the system related to module and the current configuration:
```
{
  "status" : { ... }
  "configuration": { ...}
}
```

Example for OpenSSH:
```
{
    "configuration": {
        "name": "sshd",
        "props": {
            "LoginGraceTime": "2m",
            "MaxAuthTries": "6",
            "PasswordAuthentication": "yes",
            "PermitRootLogin": "yes",
            "Protocol": "2",
            "TCPPort": "22",
            "UsePAM": "yes",
            "access": "green,red",
            "status": "enabled"
        },
        "type": "service"
    },
    "status": {
        "connections": [
            {
                "local": "192.168.5.246:ssh",
                "peer": "192.168.5.22:54478"
            }
        ]
    }
}
```

### validate

### put
Success message:
```
{
    state: "success",
}
```
Error: see https://nethserver.github.io/nethserver-cockpit/api_guidelines#errors


## i18n

The UI translation is performed client-side using.
Output from helpers should be translated following the system language (LANG) using dynamic strings

## Web interface interaction

The Javascript controller uses the `cockpit.spawn` method communicate with the backend.

Example:
```
process = cockpit.spawn("/usr/libexec/nethserver/nethserver-<module_name>/main", {
    "superuser": "require"
})
```

After spawning the process, the controller gather the standard output to track the task progress.

At the end, the process exit code will raise an error or a success.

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