# Getting started with Sequoia-HQ

## Prerequisites
Docker with Compose, Python 3 and Node.js (`make doctor` checks for them).

## Build
```bash
make install    # venv and web dependencies
make build      # Docker images
```

## Run
```bash
make run
make seed EMAIL=you@example.com
make logs
make stop
```

## Test
```bash
make test
make lint
```

`make docker-test` runs the tests with throw-away Postgres and MinIO containers.

## Troubleshooting
- `make run` prints LAN-IP URLs; use those rather than `localhost`, or the login cookie is split across two origins.
- The credentials in the Makefile are development defaults only.
