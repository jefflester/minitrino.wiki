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

## Why Starburst for the Base Image?

Starburst offers an enterprise version of Trino called [Starburst Enterprise
Platform](https://docs.starburst.io/latest/index.html) (SEP), and SEP images are
used as the base for Minitrino's image. There are a few reasons why it's
advantageous to use SEP as the base image––some personal and others
community-facing.

### Community: Comprehensive Plugin Support

Starburst offers almost all of the open source Trino plugins as part of its
distribution, and those plugins are free to be used without any licensing.

### Community: Accessible Entry Point

Trino can be complicated, especially for beginners. This tool provides a way for
them to quickly grasp the fundamentals at little or no cost (e.g. no cloud
expenses) and with a lower time commitment.

### Community: Growing User Base

The number of Starburst users continues to grow, and this tool can help them
test, experiment with, and learn almost any feature.

### Personal: Practicality and Familiarity

I work at Starburst, and my colleagues and I find this tool to be generally
useful.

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
