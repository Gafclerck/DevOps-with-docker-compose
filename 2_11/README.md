# Exercise 2.11: Containerized Development Environment for BrainX

## Project Overview

**BrainX** is a full-stack learning platform composed of:
- **`brainx-api`**: A Django 6.1 + Django REST Framework + Channels backend. It requires **PostgreSQL 15+** (for `TIMESTAMPTZ`, partial unique indexes, `CONCURRENTLY` migrations, and `pg_trgm` trigram search) and **Redis** (for `channels_redis` WebSocket channel layers).
- **`brainx-web`**: A React 19 + TypeScript + Vite 6 single-page application.

Previously, the repository only included a production setup (`docker-compose.prod.yml`, `brainx-api/Dockerfile`, `Caddyfile`), while local development relied on running a host Python `.venv`, Node.js, and local database services manually.

## What Was Done

To make the entire development environment reproducible with a single command while preserving hot-reloading for code edits, I added:

1. **`brainx-web/.dockerignore`** — prevents host `node_modules`, `dist`, `.git`, and `.env` files from entering the Docker build context.
2. **`brainx-web/Dockerfile.dev`** — a development image based on `node:22-alpine` that installs npm dependencies and starts the Vite dev server bound to `0.0.0.0:5173`.
3. **`docker-compose.yml`** — orchestrates the full development stack on a dedicated bridge network (`brainx_dev_network`):
   - **`db` (`postgres:16-alpine`)**: Persists database files in a named volume (`brainx_dev_postgres:/var/lib/postgresql/data`), exposes `${POSTGRES_PORT:-5433}:5432` (avoiding port conflicts with any local host PostgreSQL on `5432`), and uses a `pg_isready` healthcheck.
   - **`redis` (`redis:7-alpine`)**: Provides the Redis channel layer backend with persistence (`brainx_dev_redis:/data`) and a `redis-cli ping` healthcheck.
   - **`api` (built from `./brainx-api/Dockerfile`)**: Reuses the Python 3.12 multi-stage image, overrides `entrypoint`/`command` to run migrations (`manage.py migrate --noinput`) and Django's auto-reloading development server (`manage.py runserver 0.0.0.0:8000`) with `config.settings.development`, console email output, and local file storage. Source code (`./brainx-api:/app`) and curriculum files (`./curriculum:/app/curriculum:ro`) are bind-mounted so code edits take effect immediately without rebuilding.
   - **`web` (built from `./brainx-web/Dockerfile.dev`)**: Bind-mounts `./brainx-web:/app` for Vite Hot Module Replacement (HMR) while preserving Linux container packages via an anonymous volume (`/app/node_modules`). Waits for the `api` healthcheck (`/api/v1/healthz/`) before starting.

## Configuration Files Added

### `brainx-web/Dockerfile.dev`

```dockerfile
FROM node:22-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
```

### `docker-compose.yml`

```yaml
services:
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB:-brainx}
      POSTGRES_USER: ${POSTGRES_USER:-brainx}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:-brainx}
    ports:
      - "${POSTGRES_PORT:-5433}:5432"
    volumes:
      - brainx_dev_postgres:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER:-brainx} -d ${POSTGRES_DB:-brainx}"]
      interval: 5s
      timeout: 5s
      retries: 10
    networks:
      - brainx_dev_network

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    ports:
      - "${REDIS_PORT:-6379}:6379"
    volumes:
      - brainx_dev_redis:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 5s
      retries: 10
    networks:
      - brainx_dev_network

  api:
    build:
      context: ./brainx-api
      dockerfile: Dockerfile
    restart: unless-stopped
    entrypoint: []
    command: >
      sh -c "python manage.py migrate --noinput &&
             python manage.py runserver 0.0.0.0:8000"
    ports:
      - "${API_PORT:-8000}:8000"
    volumes:
      - ./brainx-api:/app
      - ./curriculum:/app/curriculum:ro
    environment:
      DJANGO_SETTINGS_MODULE: config.settings.development
      SECRET_KEY: ${SECRET_KEY:-brainx-dev-secret-key-change-me}
      DEBUG: "True"
      DATABASE_URL: postgres://${POSTGRES_USER:-brainx}:${POSTGRES_PASSWORD:-brainx}@db:5432/${POSTGRES_DB:-brainx}
      CHANNEL_REDIS_URL: redis://redis:6379/0
      REDIS_URL: redis://redis:6379/0
      BRAINX_PUBLIC_BROWSING: "True"
      STORAGE_BACKEND: local
      EMAIL_BACKEND: django.core.mail.backends.console.EmailBackend
      FRONTEND_URL: http://localhost:${WEB_PORT:-5173}
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_healthy
    healthcheck:
      test: ["CMD-SHELL", "curl -f http://localhost:8000/api/v1/healthz/ || exit 1"]
      interval: 10s
      timeout: 5s
      retries: 10
      start_period: 15s
    networks:
      - brainx_dev_network

  web:
    build:
      context: ./brainx-web
      dockerfile: Dockerfile.dev
    restart: unless-stopped
    ports:
      - "${WEB_PORT:-5173}:5173"
    volumes:
      - ./brainx-web:/app
      - /app/node_modules
    environment:
      VITE_API_BASE_URL: http://localhost:${API_PORT:-8000}/api/v1
      VITE_PUBLIC_BROWSING: "true"
    depends_on:
      api:
        condition: service_healthy
    networks:
      - brainx_dev_network

volumes:
  brainx_dev_postgres:
  brainx_dev_redis:

networks:
  brainx_dev_network:
    driver: bridge
```

## Running and Verifying

Start the full development environment from the BrainX project root:

```bash
docker compose up -d --build --wait
```

Verify each service:
- **PostgreSQL**: `docker compose exec -T db pg_isready -U brainx -d brainx` -> `/run/postgresql:5432 - accepting connections`
- **Redis**: `docker compose exec -T redis redis-cli ping` -> `PONG`
- **API health & config**:
  - `curl http://localhost:8000/api/v1/healthz/` -> `{"status": "ok"}`
  - `curl http://localhost:8000/api/v1/config/` -> `{"public_browsing": true}`
- **Frontend**: `http://localhost:5173/` -> serves the React/Vite app (`HTTP 200 OK`) with HMR enabled.

Stop the stack while keeping database and Redis data in their named volumes:

```bash
docker compose down
```
