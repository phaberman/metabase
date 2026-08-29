# Metabase (Docker Compose)

Local Metabase setup running on Postgres 16, via Docker Compose. Built/tested on Apple Silicon (arm64).

## Prerequisites

- [Docker](https://docs.docker.com/get-docker/) and Docker Compose (bundled with Docker Desktop)

## Setup

1. Clone the repo:
   ```bash
   git clone https://github.com/phaberman/metabase.git
   cd metabase
   ```

2. Create your `.env` file from the example:
   ```bash
   cp .env.example .env
   ```

3. Edit `.env` and set your own values:
   ```env
   POSTGRES_USER=metabase
   POSTGRES_PASSWORD=change_me
   POSTGRES_DB=metabase
   MB_DB_PORT=5432
   ```

   > **Note:** Postgres only reads `POSTGRES_USER`/`POSTGRES_PASSWORD`/`POSTGRES_DB` the *first* time the database volume is initialized. If you change these after the volume already exists, Postgres won't pick up the change — you'd need to remove the volume (and lose data) or update the password manually inside Postgres.

## Running it

Start everything in the background:
```bash
docker compose up -d
```

Check status:
```bash
docker compose ps
```

Both `metabase-db` and `metabase` should show `healthy` after a minute or so.

Then open Metabase at:
```
http://localhost:3000
```

## Stopping it

```bash
docker compose down
```

This stops and removes the containers but **keeps your data** (stored in named Docker volumes).

> ⚠️ Never run `docker compose down -v` unless you actually want to delete your data — the `-v` flag removes the volumes too.

## Data persistence

Data is stored in two named volumes:
- `metabase-db-data` — Postgres database (dashboards, questions, users, settings)
- `metabase-plugins` — Metabase plugins directory

To inspect or back them up:
```bash
docker volume ls
docker volume inspect metabase_metabase-db-data
```

Quick backup:
```bash
docker run --rm -v metabase_metabase-db-data:/data -v $(pwd):/backup alpine tar czf /backup/metabase-db-backup.tar.gz -C /data .
```

## Troubleshooting

- **Logs:** `docker compose logs -f metabase` or `docker compose logs -f metabase-db`
- **Confirm `.env` is being read:** `docker compose config` — you should see actual values substituted in, not literal `${VAR}` placeholders.
- **Metabase won't start / unhealthy:** usually means it's still waiting on Postgres — check `metabase-db` logs first.
