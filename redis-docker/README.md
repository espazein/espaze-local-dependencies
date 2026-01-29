# Redis Docker

Run Redis locally with Docker (with password authentication).

## Credentials

- **Password:** `redispassword` (default)
- **Port:** 6379

Redis uses password-only auth; no username for the default connection. Override via `.env` or environment variables.

## Option 1: Docker Compose (recommended)

1. (Optional) Copy the example env file and customize:

   ```bash
   cp env.example .env
   # Edit .env to set REDIS_PASSWORD
   ```

2. Start Redis:

   ```bash
   docker compose up -d
   ```

3. Connect (with default password):

   ```bash
   redis-cli -a redispassword
   # Or: redis-cli then AUTH redispassword
   ```

## Option 2: Docker run

1. Build:

   ```bash
   docker build -t redis-local .
   ```

2. Run:

   ```bash
   docker run -d --name redis \
     -p 6379:6379 \
     -e REDIS_PASSWORD=redispassword \
     redis-local redis-server --requirepass redispassword
   ```

   Or use the image default and override password:

   ```bash
   docker run -d --name redis -p 6379:6379 redis-local redis-server --requirepass redispassword
   ```

3. Connect:

   ```bash
   redis-cli -a redispassword
   ```

## Connection URL

Use this in your app (e.g. Spring `application.yml` or REDIS_URL):

```
redis://:redispassword@localhost:6379
```

Or set host, port, and password separately in your client config.

## Stop

**Docker Compose:**

```bash
docker compose down
```

**Docker run:**

```bash
docker stop redis
docker rm redis
```
