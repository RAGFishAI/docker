# RAGfish Self-Hosted

Run RAGfish on your own machine or server with Docker Compose. RAGfish lets you build AI assistants that answer questions from your documents, spreadsheets, PostgreSQL and MySQL databases, and Notion pages.

Everything RAGfish needs is defined in `docker-compose.yml`. There is no separate `.env` file to set up.

## Requirements

- [Docker](https://docs.docker.com/get-docker/) with Docker Compose v2 (the `docker compose` command)
- An OpenAI API key
- Port `8011` available on the host

## Quick start

### 1. Start RAGfish

Clone this repository and start the services:

```bash
git clone https://github.com/RAGFishAI/docker.git ragfish
cd ragfish
docker compose up -d --wait
```

Run all `docker compose` commands in this guide from that folder.

On the first start, RAGfish creates its database schema, enables the data source plugins, and generates its secrets.

### 2. Create the admin account

Open [http://localhost:8011](http://localhost:8011). On the first visit, RAGfish shows the setup screen.

1. Enter your name, email, phone number, and a password, then click **Next**.
2. Choose your language, country, and timezone, then click **Create account**.

RAGfish signs you in automatically. Later visits open the regular sign-in page. Each installation has one admin account, and public sign-up is disabled.

> Create this account before you expose RAGfish to the internet. Until setup is complete, anyone who can reach the server can create it.

### 3. Add your OpenAI key

Open the user menu, choose **Settings**, and enter your OpenAI API key in **AI Model Settings**.

The key is used for chat, indexing, and OCR, and is stored encrypted in the database.

The API is available at `http://localhost:8011/api`, and interactive API docs are at [http://localhost:8011/api/docs](http://localhost:8011/api/docs).

## Services

| Service | Image | Purpose |
|---|---|---|
| `ragfish` | `ragfishai/ragfish:0.1.0` | Web app, API, and background indexing worker |
| `postgres` | `postgres:16-alpine` | Users, assistants, settings, and other application data |
| `redis` | `redis:7-alpine` | Queue for indexing jobs |
| `qdrant` | `qdrant/qdrant:v1.18.0` | Vector storage for search |

Only `ragfish` is reachable from outside Docker. Postgres, Redis, and Qdrant communicate over the private Compose network.

## Common commands

```bash
docker compose ps                  # Show service status
docker compose logs -f ragfish     # Follow application logs
docker compose restart ragfish     # Restart the application
docker compose stop                # Stop all services
docker compose down                # Stop and remove containers (data is kept)
```

## Data

Compose creates a `volumes/` folder next to `docker-compose.yml` on the first start. Your data stays there when containers are stopped, removed, or upgraded.

```text
volumes/
├── postgres/   # Application database
├── redis/      # Indexing queue
├── qdrant/     # Search vectors
├── uploads/    # Uploaded files
└── data/       # Spreadsheet data and generated secrets (.secrets/)
```

> Keep `volumes/` private. It contains your data and secrets, so do not commit it to Git.

### Back up and restore

Back up the whole `volumes/` folder together. The encryption key in `volumes/data/.secrets/` is needed to read the API keys and credentials saved in the database.

```bash
docker compose stop
sudo tar -czf ragfish-backup.tar.gz volumes
docker compose start
```

To restore, stop the stack, replace `volumes/` with the contents of the backup, and start it again:

```bash
docker compose down
sudo rm -rf volumes
sudo tar -xzf ragfish-backup.tar.gz
docker compose up -d --wait
```

On macOS with Docker Desktop, you can usually leave out `sudo`.

### Start over

This permanently deletes all RAGfish data:

```bash
docker compose down
sudo rm -rf volumes
```

## Upgrade

`docker-compose.yml` pins a specific RAGfish version. Back up `volumes/` first, then get the latest compose file, pull the new image, and recreate the containers:

```bash
git pull
docker compose pull
docker compose up -d --wait
```

Database migrations run automatically when RAGfish starts.

## Configuration

The defaults work without changes. To customize a setting, edit the `environment` section of the `ragfish` service in `docker-compose.yml` and apply it:

```bash
docker compose up -d --wait
```

`docker compose restart` does not pick up changes to `docker-compose.yml`.

### Port

To use a different port on the host, change only the first number. For example, this serves RAGfish on port `8080`:

```yaml
    ports:
      - "8080:8011"
```

### Settings you may want to change

| Variable | Default | Description |
|---|---|---|
| `LOG_LEVEL` | `info` | `debug`, `info`, or `error` |
| `RAG_TOP_K` | `5` | Number of text chunks retrieved per question |
| `EMBEDDING_CHUNK_SIZE` | `1000` | Size of each text chunk when indexing |
| `EMBEDDING_CHUNK_OVERLAP` | `200` | Overlap between neighboring chunks |

These optional settings can be added to the same `environment` section:

| Variable | Default | Description |
|---|---|---|
| `MAX_FILE_UPLOAD_SIZE` | `40` | Maximum file upload size in MB |
| `FILE_QUEUE_CONCURRENCY` | `3` | Number of indexing jobs that run in parallel |
| `FILE_JOB_ATTEMPTS` | `3` | Attempts per indexing job |
| `BASE_URL` | Same origin | Public URL shown in the API docs |

### Secrets

`JWT_SECRET` and `SETTINGS_ENCRYPTION_KEY` are generated on the first start and saved in `volumes/data/.secrets/`.

To supply your own, add them to the `environment` section before the first start. `SETTINGS_ENCRYPTION_KEY` must be 64 hexadecimal characters, which you can generate with `openssl rand -hex 32`.

Changing `JWT_SECRET` later signs everyone out. Changing `SETTINGS_ENCRYPTION_KEY` makes previously saved API keys and credentials unreadable.

### Settings to leave as they are

- `DB_*`, `REDIS_URL`, and `QDRANT_URL` connect RAGfish to the bundled services.
- `DB_INIT_SCHEMA` creates the schema on an empty database and has no effect after that.
- `QDRANT_VECTOR_SIZE` and `QDRANT_DISTANCE` must match the embedding model.
- `UPLOAD_DIR` and `SPREADSHEET_DB_PATH` point to the mounted folders. Changing them can put data outside `volumes/`.
- `APP_MODE` keeps the installation in single-account standalone mode.

If you want a different database password, change `POSTGRES_PASSWORD` before the first start. The `ragfish` service uses the same value automatically.

## Running on a server

Put RAGfish behind a reverse proxy such as Nginx or Caddy and serve it over HTTPS. The web app calls the API at `/api` on the same domain, so no URL configuration is needed.

- Serve RAGfish at the root of a domain, such as `https://ragfish.example.com`. Subpaths like `https://example.com/ragfish` are not supported.
- Forward the original `Host` header and the `X-Forwarded-For` header. Sign-in can fail if the host is not forwarded.
- Allow request bodies at least as large as your upload limit.

Example Nginx configuration:

```nginx
server {
    listen 443 ssl;
    server_name ragfish.example.com;

    # ssl_certificate and ssl_certificate_key go here

    client_max_body_size 50m;

    location / {
        proxy_pass http://127.0.0.1:8011;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 300s;
        proxy_buffering off;
    }
}
```

When the proxy runs on the same host, bind RAGfish to localhost so that traffic has to go through the proxy:

```yaml
    ports:
      - "127.0.0.1:8011:8011"
```

## Troubleshooting

**A service does not start.** Check its status and logs with `docker compose ps` and `docker compose logs ragfish`.

**Port 8011 is already in use.** Stop the other program or [change the host port](#port).

**The sign-in page appears instead of the setup screen.** The admin account already exists. Sign in with it, or [start over](#start-over) if you no longer need the data.

**Sign-in fails behind a reverse proxy.** Make sure the proxy forwards the `Host` or `X-Forwarded-Host` header.

**Uploads fail with `413 Request Entity Too Large`.** Raise the body size limit on your reverse proxy.

**A database on the host is unreachable from RAGfish.** Inside the container, `localhost` refers to the container itself. Use an address the container can reach. On Docker Desktop, `host.docker.internal` points to the host.
