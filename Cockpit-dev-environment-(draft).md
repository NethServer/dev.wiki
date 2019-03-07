To ease the UI development with VueJS, run VueJS compiler on NS.

Inspired by: https://github.com/cockpit-project/starter-kit

# Preliminary steps

Install nodejs 8 required by VueJS:

```
curl --silent --location https://rpm.nodesource.com/setup_8.x | sudo bash -
yum install nodejs gcc-c++ make
```

# Getting the source

Access your NethServer then use this commands to check out the source:

```
git clone https://github.com/NethServer/nethserver-firewall-base
```

# Building the source

```
cd nethserver-firewall-base/ui
npm install
npm install -D webpack-cli
```

# Enabling the cockpit module

For development, you usually want to run your module straight out of the git
tree. To do that, link that to the location were `cockpit-bridge` looks for packages:

```
mkdir -p ~/.local/share/cockpit
ln -s `pwd`/dist ~/.local/share/cockpit/nethserver-firewall-base
```

# Enable Vue watcher

If not present, add the following command inside `package.json`, under `scripts` section:
```
"vue-cli-service build --watch"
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

Make sure 

```
diff --git a/ui/package.json b/ui/package.json
index 8937b90..c6c70d0 100644
--- a/ui/package.json
+++ b/ui/package.json
@@ -3,6 +3,7 @@
   "version": "0.1.0",
   "private": true,
   "scripts": {
+    "watch": "vue-cli-service build --watch",
     "serve": "vue-cli-service serve",
     "build": "vue-cli-service build"
   },
```


