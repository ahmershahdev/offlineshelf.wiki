# Self-hosting

## What runs

| Service | Role |
|---|---|
| web | nginx: the site, rate limits, the only published port (127.0.0.1:8080) |
| api | Flask on gunicorn; runs migrations on start |
| worker | RQ: builds, exports, emails |
| scheduler | Hourly: monthly rebuilds, expired export cleanup, stalled job recovery |
| mariadb | Lists, versions, titles and IDs |
| redis | Queue and rate-limit counters |
| exports-data | Volume: HTML bundles and ZIM files, 7 days |

## Requirements

Docker 24+ with Compose v2, about 2 GB of RAM, 5 GB of disk plus room for exports, outbound HTTPS to `*.wikipedia.org`, `wikidata.org` and `wikimedia.org`.

## Install

```bash
git clone https://github.com/ahmershahdev/offlineshelf.git
cd offlineshelf
cp .env.example .env     # set OFFLINESHELF_SECRET_KEY and the MariaDB passwords
docker compose up -d --build
docker compose exec api python -m app.seed you@example.org   # optional example lists
```

Put a TLS proxy (Caddy, nginx, a load balancer) in front of port 8080, then set `OFFLINESHELF_ENV=prod` and `OFFLINESHELF_SITE_URL`. Settings: [[Configuration]].

## Prebuilt images

Every release publishes `ghcr.io/ahmershahdev/offlineshelf-api` and `ghcr.io/ahmershahdev/offlineshelf-web`. The worker and scheduler run the api image.

## Backups and updates

```bash
docker compose exec mariadb sh -c 'mariadb-dump -uroot -p"$MARIADB_ROOT_PASSWORD" offlineshelf' > offlineshelf.sql
git pull && docker compose up -d --build   # migrations run on start
```

The exports volume needs no backup: files expire in a week and can be made again from any version.

## Being a good Wikimedia neighbour

The client sends a User-Agent with a contact address, uses `maxlag`, backs off when servers are busy and makes one request at a time per worker. On a large public instance, change the contact address in `backend/app/wiki/client.py` to your own.
