# Module helpers

Each cockpit module has its own helper for reading/writing the configuration and execute actions.
All helpers are saved inside `/usr/libexec/nethserver/nethserver-<module_name>/` directory.

The helper must be an executable file named `main` and can be written in any language depending on the task.
Example: `/usr/libexec/nethserver/nethserver-openssh/main`.

Each helper:
- must be an executable file named `main` and can be written in any language depending on the task, like `/usr/libexec/nethserver/nethserver-openssh/main`
- uses JSON format for input and output; the JSON can be read as input from STDIN or a file
- can write or read information
- must validate the input before executing any write operation (like executing a command or changing the esmith db)
- if needed, must execute the events if the write operation terminate with success
- can use other helpers to execute multiple actions, the helpers must be places in the same directory of the `main` component (eg. `/usr/libexec/nethserver/nethserver-openssh/help1-read`)

## Output format

Success:
```
{
    state: "success",
    ...
}
```
Error: see https://nethserver.github.io/nethserver-cockpit/api_guidelines#errors


## i18n

The UI translation is performed client-side using.
Output from helpers should be translated following the system language (LANG) using dynamic strings

## Web interface interaction

The Javascript controller uses the `cockpit.spwan` method communicate with the backend.

Example:
```
process = cockpit.spawn("/usr/libexec/nethserver/nethserver-<module_name>/main", {
    "superuser": "require"
})
```

After spawning the process, the controller gather the standard output to track the task progress.

At the end, the process exit code will raise an error or a success.

## Wrapper

(Nice to have).

A wrapper should be able to list and launch all helpers.

Example:
```
nethserver --help
    Available modules:
      firewall
      users
      system
      ...
```

# Wizard ideas

Each complex module should have its own wizard to guide the user into the first configuration.

## Firewall

- if the server doesn't have a red interface, force the user to do it
- show the default policy (everything allowed/blocked)
- if selected policy is blocked, give a list of well-known services that should be allowed

## First configuration- welcome

- restore backup
- set hostname
- set date e time
- security level, limit access to port 980 and 22
- if the server should be a gateway, configure the red interface (ethernet or pppoe)
- review the configuration before apply