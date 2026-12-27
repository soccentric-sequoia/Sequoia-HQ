# Sequoia-HQ

## Overview
Sequoia-HQ is the cloud fleet-management application: a Python API and agent gateway with a Vue web frontend, backed by PostgreSQL, MinIO, Redis and Keycloak through Docker Compose. The project describes itself as still in planning.

## How it fits
![How Sequoia-HQ fits in](docs/diagrams/system.drawio.svg)

Its agent gateway serves a gRPC AgentLink interface for devices. No Sequoia repository was found to implement a client for it, so it is shown unconnected.

## Getting started
See [Getting started](docs/getting-started.md).
Background and earlier notes: [overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
