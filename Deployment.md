# Deployment

qqCMS ships with a `Dockerfile` and `docker-compose.yml` that build and run all three services — API, Admin, and Web.

---

## Architecture

| Container | App | Default Port |
|---|---|---|
| `qqcms-api` | `apps/api` (Elysia API) | `3000` |
| `qqcms-admin` | `apps/admin` (Astro SSR admin panel) | `3001` |
| `qqcms-web` | `apps/web` (Astro SSG public site) | `3002` |

All three are built from a single multi-target `Dockerfile` using the monorepo context.

---

## Quick Start with Docker Compose

### 1. Set Environment Variables

Create a `.env` file at the repo root (used by Docker Compose) or set them in your deployment platform:

```env
JWT_SECRET=your-super-secret-jwt-key-min-32-chars
CORS_ORIGINS=https://admin.yoursite.com,https://yoursite.com
ADMIN_LOGIN=admin
REVALIDATE_SECRET=some-random-secret
PUBLIC_CLIENT_URL=https://yoursite.com
```

> Do not put `ADMIN_PASSWORD_HASH` in a `${VAR}` expression inside `docker-compose.yml`. Set it as a direct passthrough (`- ADMIN_PASSWORD_HASH`) to avoid bcrypt `$` characters being misinterpreted by Docker Compose variable interpolation.

### 2. Build and Start

```bash
docker compose up -d --build
```

[IMAGE: Terminal output showing Docker Compose building all three images and containers starting]

### 3. Check Logs

On first startup the API prints the auto-generated admin password:

```bash
docker compose logs api
```

Look for a line like:
```
[qqCMS] Admin account created. Password: xK9mP2...
```

Copy this password and use it to log in.

[IMAGE: Docker Compose logs with the generated admin password line highlighted]

---

## Volumes

The `docker-compose.yml` creates two named volumes:

| Volume | Mounted at | Purpose |
|---|---|---|
| `pglite_data` | `/app/apps/api/data` | PGLite database file |
| `uploads` | `/app/apps/api/uploads` | Uploaded media files |

These volumes persist across container restarts and updates. Never delete them unless you want to wipe the database and media files.

---

## Deploying with Dokploy

[Dokploy](https://dokploy.com) is a self-hosted PaaS that supports Compose Applications directly.

1. Create a new **Compose Application** in Dokploy.
2. Set the repository to `qqCMS-Org/qqCMS` and the branch to your deployment branch.
3. Set the Compose file path to `docker-compose.yml`.
4. Add the required environment variables in the Dokploy environment editor:
   - `JWT_SECRET`
   - `CORS_ORIGINS` (use your actual domain names)
   - `ADMIN_LOGIN`
   - `REVALIDATE_SECRET`
   - `PUBLIC_CLIENT_URL`
5. Deploy.

[IMAGE: Dokploy compose application settings panel with environment variables filled in]

> Keep `DATABASE_URL` unset to use the default PGLite mode. To switch to an external PostgreSQL server, add `DATABASE_URL=postgresql://...`.

---

## Switching to PostgreSQL

To use an external PostgreSQL server instead of PGLite:

1. Provision a PostgreSQL database.
2. Set `DATABASE_URL` in your environment:
   ```env
   DATABASE_URL=postgresql://user:password@host:5432/qqcms
   ```
3. Set `RUN_MIGRATIONS_ON_STARTUP=true` on the first deployment to create the schema automatically.
4. Disable `RUN_MIGRATIONS_ON_STARTUP` in subsequent deployments if you run multiple API replicas.

No code changes are required.

---

## Updating

To update to a newer version:

```bash
git pull
docker compose up -d --build
```

Docker Compose rebuilds the images from the latest source and restarts the containers. Volumes are preserved.

[IMAGE: Terminal running docker compose up --build showing fresh builds and containers restarting]

---

## Reverse Proxy

In production, put all three services behind a reverse proxy (Nginx, Caddy, Traefik) and assign them subdomains or paths:

| Service | Suggested URL |
|---|---|
| Admin panel | `https://admin.yoursite.com` |
| Public site | `https://yoursite.com` |
| API | `https://api.yoursite.com` (or internal-only) |

Update `CORS_ORIGINS` to the actual HTTPS URLs after your domains are set up.
