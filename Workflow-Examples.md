# Workflow Examples

Minitrino is best suited for local Trino development and testing. This project
is not intended for usage on a large scale, and is intentionally designed to
limit the Trino deployment to a single coordinator container.

## Overview

- [Workflow Examples](#workflow-examples)
  - [Overview](#overview)
  - [CLI Examples](#cli-examples)
    - [Provision an Environment](#provision-an-environment)
    - [Modify Files in a Running Container](#modify-files-in-a-running-container)
    - [Shut Down an Environment](#shut-down-an-environment)
    - [Remove Minitrino Resources](#remove-minitrino-resources)
    - [Snapshot a Customized Module](#snapshot-a-customized-module)
    - [Point to a License File for Enterprise Modules](#point-to-a-license-file-for-enterprise-modules)
  - [Modify the Trino `config.properties` and `jvm.config` Files](#modify-the-trino-configproperties-and-jvmconfig-files)
    - [Method One: Environment Variables](#method-one-environment-variables)
    - [Method Two: Bootstrap Scripts](#method-two-bootstrap-scripts)
  - [Bootstrap Scripts](#bootstrap-scripts)

## CLI Examples

### Provision an Environment

Provision the `postgres` module with a specific [SEP
version](https://docs.starburst.io/latest/release.html):

```sh
minitrino -v -e STARBURST_VER=${VER} provision -m postgres
```

Provision the `iceberg` and `oauth2` modules:

```sh
minitrino -v provision -m postgres -m oauth2
```

Append the running environment with the `hive` module:

```sh
minitrino -v provision -m postgres -m oauth2 -m hive
```

All environments expose the Starburst service on `localhost:8080`, meaning you
can visit the web UI directly, or you can connect external clients, such as
DBeaver, to the `localhost` service.

The `trino` container can be directly accessed via:

```sh
docker exec -it trino bash 
```

### Modify Files in a Running Container

You can modify files inside a running container. For example:

```sh
docker exec -it trino bash 
echo "io.trino=DEBUG" >> /etc/starburst/log.properties
exit
docker restart trino
```

### Shut Down an Environment

```sh
minitrino down
```

To skip graceful shutdown and stop all containers immediately, run:

```sh
minitrino down --sig-kill
```

### Remove Minitrino Resources

Remove all Minitrino images:

```sh
minitrino remove --images
```

Remove images from a specific module:

```sh
minitrino remove --images \
  --label com.starburst.tests.module.${MODULE}=${MODULE_TYPE}-${MODULE}
```

Where `${MODULE_TYPE}` is one of: `admin`, `catalog`, `security`.

Remove all Minitrino volumes:

```sh
minitrino remove --volumes
```

Remove volumes from a specific module:

```sh
minitrino remove --volumes \
  --label com.starburst.tests.module.${MODULE}=${MODULE_TYPE}-${MODULE}
```

### Snapshot a Customized Module

Users designing and customizing their own modules can persist them with the
`snapshot` command. For example, if a user modifies the `hive` module, they can
persist their changes by running:

```sh
minitrino snapshot --name ${SNAPSHOT_NAME} -m hive
```

By default, the snapshot file is placed in
`${LIB_PATH}/${SNAPSHOT_NAME}.tar.gz`. The snapshot can be saved to a different
directory by passing the `--directory` option to the `snapshot` command.

### Point to a License File for Enterprise Modules

```sh
minitrino -e LIC_PATH=/path/to/starburstdata.license provision -m insights
```

## Modify the Trino `config.properties` and `jvm.config` Files

Many modules may change the Trino container's `config.properties` and
`jvm.config` files. There are two supported ways to modify these files.

### Method One: Environment Variables

Minitrino has special support for two Trino-specific environment variables:
`CONFIG_PROPERTIES` and `JVM_CONFIG`. Below is an example of setting these
variables in a Docker Compose file:

```yaml
trino:
  environment:
    CONFIG_PROPERTIES: |-
      insights.jdbc.url=jdbc:postgresql://postgresdb:5432/insights
      insights.jdbc.user=admin
      insights.jdbc.password=password
      insights.persistence-enabled=true
    JVM_CONFIG: |-
      -Xlog:gc:/var/log/sep-gc-%t.log:time:filecount=10
```

### Method Two: Bootstrap Scripts

The `config.properties` and `jvm.config` files can also be modified directly
with a [bootstrap script](#bootstrap-scripts).

## Bootstrap Scripts

Minitrino supports container bootstrap scripts. These scripts **do not replace**
the entrypoint (or default command) for a given container. The script is copied
from the Minitrino library to the container, executed, and then removed from the
container. Containers are restarted after each bootstrap script execution.

If a bootstrap script has already executed in a container, Minitrino will not
re-execute the bootstrap script *unless the contents of the script have
changed*. The is useful after running `minitrino down --keep` (which does not
remove unnamed container volumes), so that the subsequent `provision` command
will not re-execute the same bootstrap script(s).

If a bootstrap script is updated, it is recommended to destroy and re-provision
the Minitrino environment.

To add a bootstrap script, add a `resources/bootstrap/` directory in any given
module, create a shell script, and then reference the script name in the Compose
YAML file via the `MINITRINO_BOOTSTRAP` environment variable:

```yaml
version: '3.8'
services:

  trino:
    environment:
      MINITRINO_BOOTSTRAP: bootstrap.sh
```

See the `elasticsearch` module for an example of a module that uses a bootstrap
script.
