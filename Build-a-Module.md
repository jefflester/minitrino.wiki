# Build a Module (Tutorial)

The following example demonstrates the creation of a new catalog module for a
Postgres service.

## Overview

- [Build a Module (Tutorial)](#build-a-module-tutorial)
  - [Overview](#overview)
  - [Create the Module Directory](#create-the-module-directory)
  - [Add Trino Resources](#add-trino-resources)
  - [Add the Docker Compose YAML](#add-the-docker-compose-yaml)
  - [Add a Metadata File](#add-a-metadata-file)
  - [Add a Readme File](#add-a-readme-file)
  - [Review Progress](#review-progress)
  - [Configure the Docker Compose YAML File](#configure-the-docker-compose-yaml-file)
  - [Important Implementation Details: Paths and Labels](#important-implementation-details-paths-and-labels)
    - [Path References for Volumes and Build Contexts](#path-references-for-volumes-and-build-contexts)
    - [Minitrino Docker Labels](#minitrino-docker-labels)
  - [Test the New Catalog](#test-the-new-catalog)

## Create the Module Directory

Create the module's directory in the `lib/modules/catalog/` directory:

```sh
mkdir lib/modules/catalog/my-postgres/
cd lib/modules/catalog/my-postgres/
```

## Add Trino Resources

All resources for a module go inside of a `resources/` directory within the
module. Inside this directory, place Trino-specific resources into a `trino/`
directory, then mount the resources to the Trino container defined in the root
`docker-compose.yml` file.

```sh
mkdir -p resources/trino/
```

In the newly-created `resources/trino/` directory, add a properties file.

```sh
bash -c "cat << EOF > postgres.properties
connector.name=postgresql
connection-url=jdbc:postgresql://postgres:5432/minitrino
connection-user=admin
connection-password=trinoRocks15
EOF"
```

-----

**Note**: Passwords in default modules tend to be `trinoRocks15`. For
consistency throughout the library, it is recommended to use this as the
password of choice.

-----

## Add the Docker Compose YAML

In `lib/modules/catalog/my-postgres/`, add a Docker Compose file:

```sh
touch my-postgres.yml
```

Note the naming convention: `my-postgres.yml`. Giving the same root name of
"my-postgres" to both the parent directory `my-postgres/` and to the Docker
Compose file `my-postgres.yml` will allow Minitrino to find the new catalog
module.

Next, add an environment file for the Postgres container. Non-Trino resources
should go into their own directory, so create one for Postgres:

```sh
mkdir resources/postgres/
```

In the newly-created directory, add an environment file which will register the
variables in the Postgres container when it is provisioned:

```sh
bash -c "cat << EOF > postgres.env
POSTGRES_USER=admin
POSTGRES_PASSWORD=trinoRocks15
POSTGRES_DB=minitrino
EOF"
```

This file will initialize Postgres with a database `minitrino`, a user `trino`,
and a password `trinoRocks15`.

## Add a Metadata File

The `metadata.json` file exposes key information about the module. **It is
required for a module to work with the CLI.**

In `lib/modules/catalog/my-postgres/`, add a `metadata.json` file:

```sh
bash -c 'cat << EOF > metadata.json
{
  "description": "Creates a Postgres catalog using the standard Postgres connector.",
  "incompatibleModules": [],
  "dependentModules": [],
  "enterprise": false
}
EOF'
```

The keys in `metadata.json` are defined as follows:

- `description`: describes the module.
- `incompatibleModules`: restricts certain modules from being provisioned
alongside the module. The `*` wildcard is a supported convention if the module
is incompatible with all other modules.
- `dependentModules`: specifies which modules must be provisioned alongside the
target. Dependent modules will be automatically provisioned with the `provision`
command.
- `enterprise`: requires a Starburst license file (`starburstdata.license`).

The metadata file information can be exposed via the `modules` command.

## Add a Readme File

This step is not required for personal development, but it is required to commit
a module to the repository.

In `lib/modules/catalog/my-postgres/`, add a `readme.md` file:

```sh
touch readme.md
```

This file should contain an overview of the module.

## Review Progress

The resulting directory tree should look like this (from the
`lib/modules/catalog/` directory):

```sh
my-postgres
├── metadata.json
├── my-postgres.yml
├── readme.md
└── resources
    ├── postgres
    │   └── postgres.env
    └── trino
        └── postgres.properties
```

## Configure the Docker Compose YAML File

We will now define the `my-postgres.yml` Docker Compose file:

```yaml
version: '3.8'
services:

  trino:
    volumes:
      - ./modules/catalog/my-postgres/resources/trino/postgres.properties:/etc/starburst/catalog/postgres.properties

  postgres:
    image: postgres:${POSTGRES_VER}
    container_name: postgres
    env_file:
      - ./modules/catalog/my-postgres/resources/postgres/postgres.env
    labels:
      - com.starburst.tests=minitrino
      - com.starburst.tests.module.my-postgres=catalog-my-postgres

```

## Important Implementation Details: Paths and Labels

### Path References for Volumes and Build Contexts

Volumes mounted in Docker Compose files *are not relative to the Compose file
itself*, they are relative to the base `docker-compose.yml` file in the library
root. This is because the CLI extends Compose files, meaning that all path
references in child Compose files need to be relative to the positioning of the
parent Compose file.

Additional information can be found about extending Compose files in the [Docker
docs](https://docs.docker.com/compose/extends/#multiple-compose-files).

### Minitrino Docker Labels

All Minitrino Docker Compose files use project-specific labels. This associates
all created Docker objects to Minitrino and allows the CLI to target those
resources when executing commands.

Applying labels to the Trino container is typically unnecessary since they are
already applied in the parent Compose file **unless** the module is an extension
of the Trino container itself (i.e. the `biac` module). Labels should always be
applied to the following objects:

- Containers
- Named volumes
- Images built from a Dockerfile (see the library's root `docker-compose.yml`
  file for an example)

Labels should be defined in pairs of two. The naming convention is:

- The standard Minitrino resource label: `com.starburst.tests=minitrino`
- A module-specific resource label:
  `com.starburst.tests.module.${MODULE_NAME}=${MODULE_TYPE}-${MODULE_NAME}`
  - Module type can be one of: `admin`, `catalog`, or `security`
  - This applies a unique label to the module, allowing it to be isolated when
    necessary

In Compose files where multiple containers are defined, all containers should be
labeled with the same label sets (see the `hive` module for an example).

-----

**Note**: A named volume is defined explicitly in the Compose file, and these
should always have label sets applied to them. Below is an example of the
Compose file we just created with a named volume.

-----

```yaml
version: '3.8'
services:

  trino:
    volumes:
      - ./modules/catalog/my-postgres/resources/trino/postgres.properties:/etc/starburst/catalog/postgres.properties

  postgres:
    image: postgres:${POSTGRES_VER}
    container_name: postgres
    env_file:
      - ./modules/catalog/my-postgres/resources/postgres/postgres.env
    labels: # These labels are applied to the service/container
      - com.starburst.tests=minitrino
      - com.starburst.tests.module.my-postgres=catalog-my-postgres

volumes:
  postgres-data:
    labels: # These labels are applied to the named volume
      - com.starburst.tests=minitrino
      - com.starburst.tests.module.my-postgres=catalog-my-postgres
```

-----

**Note**: Certain modules will only extend the parent Trino container and do not
actually define any new services/containers. See the `biac` module for an
example of this. For these modules, the only label requirement is to add the
module-specific label to the Trino container in the relevant
`docker-compose.yml` file.

-----

## Test the New Catalog

Provision the new catalog with the CLI:

```sh
minitrino -v provision -m my-postgres
```

Open a shell session in the `trino` container and run some tests:

```sh
docker exec -it trino bash 
trino-cli
trino> show catalogs;
```
