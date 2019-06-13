# Running Vue JS on the developer machine

## Start live build

The below command starts a compilation task that watch the filesystem for changes.
Any time the code changes the compiler will build the new files:
```
npm run watch
```

### Enable Vue watcher

If the command above doesn't work, you need to enable Vue watcher.

Add the following command inside `package.json`, under `scripts` section:
```
"watch":"vue-cli-service build --watch"
```
Example:
```json
{
  "name": "ui",
  "version": "0.1.0",
  "private": true,
  "scripts": {
    "watch": "vue-cli-service build --watch",
    "serve": "vue-cli-service serve",
    "build": "vue-cli-service build"
  },
  ...
}
```

## Use built files 

### sshfs 

Mount the `dist` directory from the NethServer machine using sshfs to access the developer machine.

Command example for an application (eg. nethserver-mail):
```
sshfs myuser@192.168.1.1:/home/myuser/projects/nethserver/nethserver-mail/ui/dist /usr/share/cockpit/nethserver-mail/ -o nonempty
```

Command example for the main `nethserver` application:
```
sshfs myuser@192.168.1.1:/home/myuser/projects/nethserver/nethserver/ui/dist /usr/share/cockpit/nethserver/ -o nonempty
ln -s /usr/share/cockpit/nethserver/manifest.json /root/.local/share/cockpit/nethserver
ln -s /usr/share/cockpit/nethserver/applications/ /root/.local/share/cockpit/nethserver
ln -s /usr/share/cockpit/nethserver/libs/ /root/.local/share/cockpit/nethserver
```

You can access your application using: `https://<server_address>:9090/nethserver-firewall-base`

### rsync

If you prefer to not use sshfs, just watch for changes and rsync the files from the developer workstation to the NethServer machine.

Example for the core package:
```
while inotifywait  index.html app.js ; do rsync -av index.html app.js 192.168.5.246:/usr/share/cockpit/nethserver/; done
```
## Content Security Policy (CSP)

To make this work, CSP must be disabled in Cockpit manifest because the live build uses inline JavaScript `eval`.
Otherwise use a browser extension to disable the CSP for the development server (see [Chrome extension](https://chrome.google.com/webstore/detail/disable-content-security/ieelmcmcagommplceebfedjlakkhpden))

Access Cockpit web interface at `https://<your_server>:9090`.