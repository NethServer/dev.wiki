# Running Vue JS on the developer machine

## Enable Vue watcher

If not present, add the following command inside `package.json`, under `scripts` section:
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

## Start live build

The below command starts a compilation task that watch the filesystem for changes.
Any time the code changes the compiler will build the new files:
```
npm run watch
```

## Use built files

### sshfs 

Mount the `dist` directory from the NethServer machine using sshfs to access the developer machine.

Command example (to be executed on the NethServer machine):
```
sshfs myuser@192.168.1.1:/home/myuser/projects/nethserver/nethserver-mail/ui/dist /usr/share/cockpit/nethserver-mail/ -o nonempty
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

# Running VueJS on NethServer

If you do not have a Linux machine as development environment, you can also build your code directly on NethServer, but this is **NOT recommended**.

Inspired by: https://github.com/cockpit-project/starter-kit

## Install the dependencies

Install nodejs 8 required by VueJS:

```
curl --silent --location https://rpm.nodesource.com/setup_8.x | sudo bash -
yum install nodejs gcc-c++ make git
```

## Get the source

Clone the application repository:
```
git clone https://github.com/NethServer/nethserver-firewall-base
```

## Build the source

Install all npm requirements:

```
cd nethserver-firewall-base/ui
npm install
npm install -D webpack-cli
npm run build
```

For development, you usually want to run your module straight out of the git
tree. To do that, link that to the location were `cockpit-bridge` looks for packages:

```
mkdir -p ~/.local/share/cockpit
ln -sf `pwd`/dist ~/.local/share/cockpit/nethserver-firewall-base
```

Access Cockpit web interface at `https://<your_server>:9090`.