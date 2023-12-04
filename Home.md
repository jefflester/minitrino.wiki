<p align="center">
    <img alt="Minitrino Logo" src="img/minitrino-small.png" />
</p>

# Minitrino

A command line tool that makes it easy to run modular Trino environments
locally.

[![PyPI
version](https://badge.fury.io/py/minitrino.svg)](https://badge.fury.io/py/minitrino)
![CLI
Tests](https://github.com/jefflester/minitrino/actions/workflows/cli-tests.yml/badge.svg)
![Library
Tests](https://github.com/jefflester/minitrino/actions/workflows/lib-tests.yml/badge.svg)
[![Trino
Slack](https://img.shields.io/static/v1?logo=slack&logoColor=959DA5&label=Slack&labelColor=333a41&message=join%20conversation&color=3AC358)](https://trinodb.io/slack.html)

## Project Overview

Minitrino's library is built around Docker Compose files and utilizes Docker's
ability to [extend Compose
files](https://docs.docker.com/compose/extends/#multiple-compose-files).

The Starburst Trino container is defined in the `docker-compose.yml` file at the
library root, and all other containers look up in the directory tree to
reference the parent Trino container.

The library structure:

```txt
lib/
├── docker-compose.yml
├── image
│   ├── Dockerfile
│   └── src
│       ├── etc
│       │   └── starburst
│       │       └── catalog
│       └── scripts
├── minitrino.env
├── modules
│   ├── admin
│   ├── catalog
│   ├── resources
│   └── security
├── snapshots
└── version
```

The [`image`
directory](https://github.com/jefflester/minitrino/tree/master/src/lib/image)
contains the Dockerfile and related source code to build a Starburst image ideal
for local testing.

## Quick Start

To learn more about the CLI and underlying library, visit the following wiki
pages:

- [Installation and
  Upgrades](https://github.com/jefflester/minitrino/wiki/Installation-and-Upgrades)
- [Workflow
  Examples](https://github.com/jefflester/minitrino/wiki/Workflow-Examples)
- [Environment Variables and
  Config](https://github.com/jefflester/minitrino/wiki/Environment-Variables-and-Config)
- [Build a Module](https://github.com/jefflester/minitrino/wiki/Build-a-Module)
