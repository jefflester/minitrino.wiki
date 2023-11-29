# Installation and Upgrades

## Overview

- [Installation and Upgrades](#installation-and-upgrades)
  - [Overview](#overview)
  - [Requirements](#requirements)
  - [Normal Installation](#normal-installation)
  - [Developer Installation](#developer-installation)
  - [Upgrades](#upgrades)
  - [Using Colima and Other Docker Contexts](#using-colima-and-other-docker-contexts)

## Requirements

- Docker Desktop >= 3.5
- Python >= 3.8
- Pip
- Linux / MacOS

## Normal Installation

Minitrino is available on PyPI and the library is available for public download
on GitHub. To install it, run:

```sh
pip install minitrino
minitrino -v lib-install
```

Using this installation method, the `LIB_PATH` variable will point to
`~/.minitrino/lib/`.

## Developer Installation

In the project's root directory, run `./install.sh` to install the Minitrino CLI
and test packages. If you encounter errors during installation, try running
`sudo -H ./install.sh -v`.

Using this installation method, the `LIB_PATH` variable will point to
`${REPO_DIRECTORY}/src/lib/`.

## Upgrades

To upgrade the Minitrino CLI, run:

```sh
pip install minitrino --upgrade
```

Each release has its own library. To upgrade the currently-installed library,
run:

```sh
minitrino -v lib-install
```

**Warning**: Installing the new library will overwrite all modules and snapshots
in the current library. If you have customized modules or snapshot files in
`lib/snapshots/`, make sure to take a backup of the `~/.minitrino/lib` directory
prior to running this command in order to persist your local changes.

## Using Colima and Other Docker Contexts

For users not operating on the default Docker Desktop context, the `DOCKER_HOST`
environment variable can be used to point to the desired context's `.sock` file,
e.g.:

```sh
echo 'export DOCKER_HOST="unix://${HOME}/.colima/default/docker.sock"' >> ~/.bash_profile
```
