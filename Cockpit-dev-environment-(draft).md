To ease the UI development with VueJS, run VueJS compiler on NS.

Inspired by: https://github.com/cockpit-project/starter-kit

## Preliminary steps

Install nodejs 8 required by VueJS:

```
curl --silent --location https://rpm.nodesource.com/setup_8.x | sudo bash -
yum install nodejs gcc-c++ make
```

## Create cockpit directory


npm install
npm install -D webpack-cli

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


