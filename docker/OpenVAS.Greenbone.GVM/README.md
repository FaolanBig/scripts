# OpenVAS / Greenbone Vulnerability Management

Docker Compose configuration for the Greenbone Community Edition vulnerability management suite.

## Requirements

- Docker Engine
- Docker Compose v2
- At least 8 GB of free RAM
- 20 GB or more of free disk space
- Linux host recommended for full network-scanning capabilities

Scanning, feed initialization, database services, and concurrent scans require more resources. 16 GB RAM is recommended for comfortable use.

## Start

```bash
cd docker/OpenVAS.Greenbone.GVM
docker compose up -d
```

Initial feed data may take some time to download and process. View startup progress with:

```bash
docker compose logs -f
```

## Open the web interface

Open:

<http://127.0.0.1:9392>

The interface is bound to localhost only.

Set or change the administrator password after startup:

```bash
docker compose exec -u gvmd gvmd gvmd --user=admin --new-password='CHANGE_ME'
```

Replace `CHANGE_ME` before running the command.

## Stop

```bash
docker compose down
```

To also delete the downloaded feeds, database, and persistent data:

```bash
docker compose down -v
```

## Notes

- The suite requires outbound internet access to download vulnerability feeds.
- Raw network and packet-capture privileges are enabled for the scanner.
- Use only against systems that you own or are authorized to scan.
- Container images and feed data are large and may consume significant disk space.
