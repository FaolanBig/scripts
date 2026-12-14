# OpenVAS / Greenbone Vulnerability Management

This Docker Compose stack runs the Greenbone Community Edition vulnerability
management suite.

## LXC storage layout

The Compose file uses these host paths:

- `/srv/compose` - stores `docker-compose.yml` and an optional `.env` file
- `/srv/config` - read-only configuration data
- `/srv/data/gvm` - scanner data and Unix socket directories
- `/srv/db/pg-gvm` - PostgreSQL data
- `/srv/db/pg-gvm-postgresql-socket` - PostgreSQL Unix socket

Create the directories and ensure Docker can read or write them:

```bash
sudo mkdir -p /srv/{compose,config,data/gvm,db}
sudo mkdir -p /srv/data/gvm/{vulnerability-tests,notus,scap,cert,data-objects,gpg,redis,gvmd,gvmd-socket,ospd-openvas-socket}
sudo mkdir -p /srv/db/pg-gvm /srv/db/pg-gvm-postgresql-socket
```

Place this Compose file in `/srv/compose/docker-compose.yml`.

## Requirements

- Docker Engine and Docker Compose v2
- At least 8 GB RAM; 16 GB or more is recommended
- 20 GB or more of free disk space
- Linux host or LXC container with the required capabilities

## Start

```bash
cd /srv/compose
docker compose up -d
```

Initial feed downloads and database setup can take some time:

```bash
docker compose logs -f
```

## Web interface

Open <http://127.0.0.1:9392>. The service is bound to loopback only.

Set or change the administrator password:

```bash
docker compose exec -u gvmd gvmd gvmd --user=admin --new-password='CHANGE_ME'
```

Replace `CHANGE_ME` before running the command.

## Stop

```bash
docker compose down
```

The data under `/srv/data` and `/srv/db` remains after shutdown. To delete all
persisted scanner and database data:

```bash
sudo rm -rf /srv/data/gvm /srv/db/pg-gvm /srv/db/pg-gvm-postgresql-socket
```

## Notes

- Docker requires outbound internet access for feed and image downloads.
- The scanner has `NET_ADMIN` and `NET_RAW` capabilities.
- Scan only systems you own or are authorized to assess.
