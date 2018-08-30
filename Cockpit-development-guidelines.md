# User interface

The Javascript controller uses the `cockpit.spwan` method communicate with the backend.

Example:
```
process = cockpit.spawn("/usr/libexec/nethserver/nethserver-<module_name>/main", {
    "superuser": "require"
})
```

After spawning the process, the controller gather the standard output to track the task progress.

At the end, the process exit code will raise an error or a success.

# Helpers

Each cockpit module has its own helper for reading/writing the configuration and execute actions.
All helpers are saved inside `/usr/libexec/nethserver/nethserver-<module_name>/` directory.

The helper must be an executable file named `main` and can be written in any language depending on the task.
Example: `/usr/libexec/nethserver/nethserver-openssh/main`.

Each helper:
- must be an executable file named `main` and can be written in any language depending on the task, like `/usr/libexec/nethserver/nethserver-openssh/main`
- uses JSON format for input and output; the JSON can be read as input from STDIN or a file
- 

There are 2 types of helpers:
- read
- write

The helper will read all data from the system and send 
- struttura
  Validazione (se WRITE) sia sintattica che di precondizione per l'esecuzione del task
  Lettura/scrittura del database (mediante API)
  Invoca altri micro-helper per eseguire le azioni (/usr/libexec/nethserver/nethserver-NOME_MODULO/help1-read,help2-write,help3-read)


- input
  3 tipologie
    STDIN (stringa JSON)
    File (formato JSON)

- output
  Formato JSON per il:
    successo: {
        state: "success",
        ...
    }
    errore: {
        state: "error",
        type: 'NotValid',
        message: 'Generic validation error reason',
        attributes: {
            'MyProp1': 'field-specific error reason',
            'MyProp2': 'other field-specific error reason'
        }
    }


i18n:
  Per la parte UI, sono staticamente tradotti lato client
  Per la parte Helper, sono tradotti usando LANG=lang di sistema, creando stringhe dinamiche

CLI:
  Un semplice wrapper che lista e permette di invocare gli helper
  es.
  nethserver --help
    Available modules:
      firewall
      users
      system
      ...
  ogni modulo è gestito dal suo helper che permette la scrittura e la lettura di prop, lanciare eventi e gestire template di config
wizard firewall

- hai una red? no (se no torni a configurarla)
- policy aperto/chiuso
  se chiuso, quali servizi vuoi aprire?

wizard prima config
- welcome
- restore
- hostname
- date e time
- security (limitare accesso a 980 e porta 22)
- network (gateway? si/no si-> scegli e configura red (eth o ppoe))
- review