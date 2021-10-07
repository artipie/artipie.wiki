This page describes how to build and start Artipie server from sources.

## Pre-requirements

You'll need:
 - JDK-17 and JVM-17 or later
 - Maven-3.0+

## Build

Build Artipie jar with `mvn package` and copy dependencies to `target` using `mvn dependency:copy-dependencies`.

## Run

Then you have two options: 1) allow Artipie to generate default configuration files on initialization; 2) prepare configuration files by self.

If you go with second option, read https://github.com/artipie/artipie/wiki/Configuration page first.

Artipie expects main configuration file as `--config-file` CLI argument, if this file doesn't exist it generates default file and default layout structure in `/var/artipie` directory (**make sure user have access to this directory and can write files there**). The argument for `--config-file` could be any non-existing path where current user can write files.

To start Artipie use:
```bash
java -cp "target/artipie-1.0-SNAPSHOT.jar:target/dependency/*" \
  --add-opens java.base/java.util=ALL-UNNAMED \
  --add-opens java.base/java.security=ALL-UNNAMED \
  com.artipie.VertxMain --config-file=/tmp/artipie.yml --port=8080
```
After generating files, it'll print login and password for the default user and the link to access repositories.

## What's next

Check https://github.com/artipie/artipie/wiki/Configuration page to understand how to configure users and repositories.