# OpenVAS / Greenbone Vulnerability Management

These Docker Compose configurations run the Greenbone Community Edition
vulnerability management suite. `compose.yaml` uses Docker-managed volumes;
`docker-compose.yml` uses host-mounted `/srv` storage for LXC and matches the
current Greenbone Community Edition 24.10 service layout.

## Requirements

- Docker Engine and Docker Compose v2
- At least 8 GB RAM; 16 GB or more is recommended
- 20 GB or more of free disk space
- Linux host or LXC container with the required scanning capabilities

## Storage and startup

For Docker-managed volumes, from the repository directory:

```bash
cd docker/OpenVAS.Greenbone.GVM
export COMPOSE_FILE=compose.yaml
docker compose up -d
```

### LXC storage layout

The LXC Compose file uses these host paths:

- `/srv/compose` - stores `docker-compose.yml` and an optional `.env` file
- `/srv/config/openvas` - OpenVAS scanner configuration
- `/srv/config/nginx/configs` - generated nginx configuration
- `/srv/config/nginx/certs` - generated nginx certificates
- `/srv/data/gvm` - feeds, GSA data, scanner logs, and Unix socket directories
- `/srv/db/pg-gvm` - PostgreSQL data
- `/srv/db/pg-gvm-postgresql-socket` - PostgreSQL Unix socket

Create the directories and ensure Docker can read or write them:

```bash
sudo mkdir -p /srv/{compose,config,data/gvm,db}
sudo mkdir -p /srv/config/{openvas,nginx/configs,nginx/certs}
sudo mkdir -p /srv/data/gvm/{vulnerability-tests,notus,scap,cert,data-objects/gvmd,gpg,redis,gvmd,gsa,openvas-log,gvmd-socket,ospd-openvas-socket}
sudo mkdir -p /srv/db/pg-gvm /srv/db/pg-gvm-postgresql-socket
```

Place `docker-compose.yml` in `/srv/compose/docker-compose.yml`, then start it:

```bash
cd /srv/compose
docker compose pull
docker compose up -d
```

Initial feed downloads, certificate generation, migrator database setup, and
GSA setup can take some time:

```bash
docker compose logs -f
```

## Web interface

The web interface is bound to loopback only:

- HTTP: <http://127.0.0.1:9392>
- HTTPS: <https://127.0.0.1:443>

Set or change the administrator password:

```bash
docker compose exec -u gvmd gvmd gvmd --user=admin --new-password='CHANGE_ME'
```

Replace `CHANGE_ME` before running the command.

## Stop

```bash
docker compose down
```

For the Docker-managed volume configuration, delete the downloaded feeds,
database, and persistent data with `docker compose down -v`.

For the LXC configuration, data under `/srv/data`, `/srv/config`, and
`/srv/db` remains after shutdown. To delete all persisted scanner and database
data:

```bash
sudo rm -rf /srv/data/gvm /srv/config/openvas /srv/config/nginx /srv/db/pg-gvm /srv/db/pg-gvm-postgresql-socket
```

## Notes

- Docker requires outbound internet access for feed and image downloads.
- The scanner has `NET_ADMIN` and `NET_RAW` capabilities.
- Container images and feed data are large and may consume significant disk space.
- Scan only systems you own or are authorized to assess.
