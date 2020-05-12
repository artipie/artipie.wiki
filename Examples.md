There are some repository configuration examples and use cases.

## Binary files storage

Create configuration file for repository, name it `myrepo.yml`:
```yaml
repo:
  type: rpm
  storage:
    type: fs
    path: /var/artipie/storage
```

Start Artipie server with this file. Now you can send HTTP PUT requests to `<hostname>/myrepo/<filename>` to upload binary file, e.g. `PUT localhost/myrepo/libsqlite3.so HTTP/1.1`, and `GET localhost/myrep/libsqlite3.so HTTP/1.1` to download it.

## Configure maven repository

Create configuration file for Artipie:
```yaml
repo:
  type: maven
  storage:
    type: fs
    path: /var/artipie/maven
```
and start Artipie server.

To publish add `distributionManagement` in your `pom.xml` (replace `localhost` with actual Artipie server address):
```xml
  <distributionManagement>
    <snapshotRepository>
      <id>artipie</id>
      <url>http://localhost/maven</url>
    </snapshotRepository>
    <repository>
      <id>artipie</id>
      <url>http://localhost/maven</url>
    </repository>
  </distributionManagement>
```
Then run `mvn deploy` from Maven project directory.

Then you'll be able to install from this repository. Add `repository` and `pluginRepository` to your `pom.xml` (alternatively configure it via `settings.xml`: https://maven.apache.org/guides/mini/guide-multiple-repositories.html):
```xml
  <pluginRepositories>
    <pluginRepository>
      <id>artipie</id>
      <name>artipie plugins</name>
      <url>http://localhost/maven</url>
    </pluginRepository>
  </pluginRepositories>
  <repositories>
    <repository>
      <id>artipie</id>
      <name>artipie builds</name>
      <url>http://localhost/maven</url>
    </repository>
  </repositories>
```
and build your project: `mvn install` (or `mvn install -U` to force download dependencies).

## Host RPM repository

Create new directory /var/artipie, directory for configuration files /var/artipie/repo and directory for RPM repository /var/artipie/centos. Put repository config file to /var/artipie/repo/centos.yaml:
```yaml
repo:
  type: rpm
  storage:
    type: fs
    path: /var/artipie/centos
```
Put all RPM packages to repository directory: /var/artipie/centos/centos.

*Optional*: generate metadata using https://github.com/artipie/rpm-adapter/ CLI tool.

Start Artipie Docker image:

```bash
docker run -v /var/artipie:/var/artipie artipie/artipie:latest
```

On client machine add local repository to the list of repos:
 - install yum-utils if needed: yum install yum-utils
 - add repository with command: yum-config-manager --add-repo=http://yourepo/
 - refresh the repo: yum upgrade all
 - download packages: yum install package-name

## Local NPM registry

Create NPM repository configuration file `npm.yaml` and start Artipie server with it:

```yaml
repo:
  type: npm
  storage:
    type: fs
    path: /tmp/artipie/data/npm
  permissions:  
    admin:
      - \*
    john:
      - deploy
      - delete
    jane:
      - deploy
    \*:
      - download
```

To publish your npm project use the following command:
```bash
npm publish --registry=http://localhost:8080/npm
```

## NPM proxy registry

Create NPM Proxy repository configuration file in `npm-proxy.yaml`:
```yaml
repo:
  type: npm-proxy
  path: npm-proxy
  storage:
    type: fs
    path: /tmp/artipie/data/npm-proxy
  settings:
    remote:
      url: https://registry.npmjs.org
```

To use it for downloading packages use the following command:
```bash
npm install --registry=http://localhost:8080/npm-proxy <package name>
```
or set it as a default repository:
```bash
npm set registry http://localhost:8080/npm-proxy
```

## Local Go registry
Create Go modules repository configuration file in `go-local.yaml`:
```yaml
repo:
  type: go
  storage:
    type: fs
    path: /tmp/artipie/data/go
  permissions:  
    admin:
      - \*
    \*:
      - download
```

To use it for installing packages add it to `GOPROXY` environment variable:
```bash
export GOPROXY="http://localhost:8080/go,https://proxy.golang.org,direct"
```
Go packages have to be located in the local repository by their names and versions, contain Go module and dependencies information in `.mod` and `.info` files. Here is an example for package `example.com/foo/bar` versions `0.0.1` and `0.0.2`:

```
/example.com
  /foo
    /bar
      /@v
        list
        v0.0.1.zip
        v0.0.1.mod
        v0.0.1.info
        v0.0.2.zip
        v0.0.2.mod
        v0.0.2.info
```
`list` is simple text file with list of the available versions. You can [go-adapter](https://github.com/artipie/go-adapter#how-it-works) to generate necessary files and layout for Go source code.