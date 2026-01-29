# Elasticsearch Docker

Run Elasticsearch locally with Docker (with username/password authentication).

## Credentials

- **Username:** `elastic` (built-in superuser)
- **Password:** Set via `ELASTIC_PASSWORD` (see below)

## Option 1: Docker Compose (recommended)

1. Copy the example env file and set your password:

   ```bash
   cp env.example .env
   # Edit .env and set ELASTIC_PASSWORD=your-secure-password
   ```

2. Start Elasticsearch:

   ```bash
   docker compose up -d
   ```

3. Test with auth:

   ```bash
   curl -u elastic:your-secure-password http://localhost:9200
   ```

## Option 2: Docker run

1. Build:

   ```bash
   docker build -t elasticsearch-local .
   ```

2. Run (set your password; required when security is enabled):

   ```bash
   docker run -d --name elasticsearch \
     -p 9200:9200 -p 9300:9300 \
     -e ELASTIC_PASSWORD=your-secure-password \
     elasticsearch-local
   ```

3. Test:

   ```bash
   curl -u elastic:your-secure-password http://localhost:9200
   ```

## Connection URL

Use this in your app (e.g. Atlas `application.yml`):

```
http://elastic:your-secure-password@localhost:9200
```

Or set host, port, username, and password separately in your client config.

## Stop

**Docker Compose:**

```bash
docker compose down
```

**Docker run:**

```bash
docker stop elasticsearch
docker rm elasticsearch
```
