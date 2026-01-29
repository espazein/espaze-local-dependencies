# PostgreSQL Docker

Run PostgreSQL locally with Docker (with username/password authentication).

## Credentials

- **Username:** `postgres` (default)
- **Password:** `postgrespassword` (default)
- **Database:** `postgres` (default)

Override any of these via `.env` or environment variables.

## Option 1: Docker Compose (recommended)

1. (Optional) Copy the example env file and customize:

   ```bash
   cp env.example .env
   # Edit .env to set POSTGRES_USER, POSTGRES_PASSWORD, POSTGRES_DB
   ```

2. Start PostgreSQL:

   ```bash
   docker compose up -d
   ```

3. Connect (with default credentials):

   ```bash
   psql -h localhost -p 5432 -U postgres -d postgres
   # Password: postgrespassword
   ```

## Option 2: Docker run

1. Build:

   ```bash
   docker build -t postgres-local .
   ```

2. Run:

   ```bash
   docker run -d --name postgres \
     -p 5432:5432 \
     -e POSTGRES_USER=postgres \
     -e POSTGRES_PASSWORD=postgrespassword \
     -e POSTGRES_DB=postgres \
     postgres-local
   ```

3. Connect:

   ```bash
   psql -h localhost -p 5432 -U postgres -d postgres
   ```

## Connection URL

Use this in your app (e.g. Spring `application.yml` or DATABASE_URL):

```
postgresql://postgres:postgrespassword@localhost:5432/postgres
```

Or set host, port, username, password, and database separately in your client config.

## Stop

**Docker Compose:**

```bash
docker compose down
```

**Docker run:**

```bash
docker stop postgres
docker rm postgres
```
