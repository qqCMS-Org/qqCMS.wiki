# Deployment

qqCMS ships with a `Dockerfile` and `docker-compose.yml` that build and run all three services — API, Admin, and Web.

---

## Architecture

| Container | App | Default Port |
|---|---|---|
| `qqcms-api` | `apps/api` (Elysia API) | `3000` |
| `qqcms-admin` | `apps/admin` (Astro SSR admin panel) | `4321` |
| `qqcms-web` | `apps/web` (Astro SSR public site) | `3002` |

All three are built from a single multi-target `Dockerfile` using the monorepo context.

> **`PUBLIC_API_URL` is baked in at build time.** Vite inlines `import.meta.env.PUBLIC_*` variables during `bun run build`. Set `PUBLIC_API_URL` before building — it must be the browser-accessible URL of the API (your public domain or IP).

---

## Deploying with Dokploy (recommended)

[Dokploy](https://dokploy.com) is a self-hosted PaaS that supports Compose Applications. It manages builds, restarts, and a Traefik reverse proxy automatically.

### Step 1 — Create a Compose Application

1. Open Dokploy → **Applications** → **Create Application** → choose **Compose**.
2. Set the **repository** to `qqCMS-Org/qqCMS`.
3. Set the **branch** to your deployment branch (e.g. `main`).
4. Set the **Compose path** to `docker-compose.yml`.

[IMAGE: Dokploy compose application creation screen with repository and branch fields filled in]

### Step 2 — Set Environment Variables

In Dokploy, open the application → **Environment** tab. Add all required variables.

> Set `PUBLIC_API_URL` here — Dokploy passes it to Docker as a build arg so it gets correctly inlined into the admin and web builds.

**Required variables:**

| Variable | Description | Example |
|---|---|---|
| `JWT_SECRET` | JWT signing secret, min 32 chars | `a-very-long-random-string` |
| `PUBLIC_API_URL` | Public browser-accessible API URL | `https://api.yoursite.com` |

**Optional variables (have defaults):**

| Variable | Description | Default |
|---|---|---|
| `CORS_ORIGINS` | Comma-separated admin + web URLs | `http://localhost:3001` |
| `PUBLIC_CLIENT_URL` | Public web service URL (for rebuild webhook) | `http://localhost:3001` |
| `REVALIDATE_SECRET` | Shared secret for rebuild webhooks | _(empty)_ |
| `ADMIN_RESET_KEY` | Set a new non-empty value to force admin credential regeneration on startup | `""` |
| `COOKIE_DOMAIN` | Shared cookie domain for cross-subdomain auth | _(empty)_ |
| `COOKIE_SECURE` | Require HTTPS for auth cookies | `true` in production, otherwise `false` |

[IMAGE: Dokploy environment variables tab with all required fields filled in]

> For production, always set `CORS_ORIGINS`, `PUBLIC_CLIENT_URL`, and `REVALIDATE_SECRET` even though they are technically optional.
>
> If `admin` and `api` use different subdomains, also set `COOKIE_DOMAIN` to the shared parent domain. Example: `.example.com`.
>
> If the deployment is exposed only over plain HTTP, set `COOKIE_SECURE=false` temporarily. Otherwise the browser will ignore the auth cookie and login/password reset flows will appear broken.

### Step 3 — Assign Domains

In Dokploy, open each service and assign a domain via the **Domains** tab. Traefik handles SSL and routing automatically.

| Service | Suggested domain |
|---|---|
| `api` | `api.yoursite.com` |
| `admin` | `admin.yoursite.com` |
| `web` | `yoursite.com` |

[IMAGE: Dokploy domains tab showing three services each with their domain configured]

After assigning domains, make sure `CORS_ORIGINS` and `PUBLIC_API_URL` match the real HTTPS URLs.

### Step 4 — Deploy

Click **Deploy** in Dokploy. It will:
1. Clone the repo.
2. Run `docker compose up --build` with the env vars you set (including passing `PUBLIC_API_URL` as a build arg).
3. Build all three images — takes 2–5 minutes on first run.
4. Start the containers.

[IMAGE: Dokploy deploy log showing build progress for all three services]

### Step 5 — Get the Admin Password

On the first deployment the API auto-generates an admin password and prints it to stdout. Open the **Logs** tab for the application, select the `api` container, and look for:

```
ℹ️  [INFO ] Admin credentials generated (first run):
ℹ️  [INFO ]   Login:    admin
ℹ️  [INFO ]   Password: xK9mP2...
ℹ️  [INFO ] Save them now — they will not be shown again.
```

Copy the password and log in at `https://admin.yoursite.com`.

[IMAGE: Dokploy logs tab with the auto-generated admin password line highlighted]

> After logging in, go to **Settings → Change password** to set a permanent password.
>
> In Dokploy, prefer the live container **Logs** tab over the deployment/build log. The password is emitted by the running `api` container during startup, so it may not appear in the build output.

### Step 6 — Reset Admin Credentials Without Shell Access

If the password is lost, you do not need shell access to the container:

1. Open the Dokploy environment variables for the application.
2. Set `ADMIN_RESET_KEY` to a new non-empty value.
3. Ensure your `docker-compose.yml` passes `ADMIN_RESET_KEY` into the `api` service environment. If the compose file does not map that variable, changing it in Dokploy UI alone will not reach the container.
4. Redeploy the compose application.
5. Open the live **Logs** tab, select the `api` container, and read the newly generated password from startup logs.
6. Log in and complete the forced password change flow.

If you want to reuse the same reset key value later, first set `ADMIN_RESET_KEY=` and redeploy once. That persists an empty last-applied key so the same non-empty value can trigger a future reset again.

For sibling subdomains such as `admin.<host>.nip.io` and `api.<host>.nip.io`, also set:

```env
COOKIE_DOMAIN=.<host>.nip.io
```

If Dokploy is still exposed only over plain HTTP, also set:

```env
COOKIE_SECURE=false
```

Without these cookie settings, login may appear to succeed but the browser will not keep the auth cookie, so the forced password change flow will fail immediately after sign-in.

### Step 7 — Updating to a New Version

1. Open the application in Dokploy.
2. Click **Redeploy** (or configure auto-deploy on push in the **Git** tab).

Dokploy rebuilds the images and restarts the containers. Volumes are preserved.

[IMAGE: Dokploy redeploy button on the application overview page]

---

## Volumes

The `docker-compose.yml` creates two named volumes that persist across restarts and redeployments:

| Volume | Mounted at | Purpose |
|---|---|---|
| `pglite_data` | `/app/apps/api/data` | PGLite database file |
| `uploads` | `/app/apps/api/uploads` | Uploaded media files |

> **Never delete these volumes** unless you want to wipe the database and all uploaded media.

---

## Switching to PostgreSQL

To use an external PostgreSQL server instead of the default PGLite:

1. Provision a PostgreSQL database.
2. Add `DATABASE_URL` in the environment:
   ```
   DATABASE_URL=postgresql://user:password@host:5432/qqcms
   ```
3. Add `RUN_MIGRATIONS_ON_STARTUP=true` for the first deployment to auto-create the schema.
4. Remove or disable `RUN_MIGRATIONS_ON_STARTUP` for subsequent deployments if you run multiple API replicas.

No code changes required.

---

## Manual Docker Compose (without Dokploy)

If you run Docker Compose directly on a server:

### 1. Export environment variables

```bash
export JWT_SECRET=your-super-secret-jwt-key-min-32-chars
export CORS_ORIGINS=https://admin.yoursite.com,https://yoursite.com
export PUBLIC_API_URL=https://api.yoursite.com
export PUBLIC_CLIENT_URL=https://yoursite.com
export REVALIDATE_SECRET=some-random-secret
export ADMIN_RESET_KEY=
export COOKIE_DOMAIN=.yoursite.com
```

### 2. Build and start

```bash
docker compose up -d --build
```

### 3. Get admin password

```bash
docker compose logs api | grep "Admin credentials generated"
```

### 4. Update

```bash
git pull
docker compose up -d --build
```

---

## Reverse Proxy (manual setup)

If you are not using Dokploy's built-in Traefik, put all three services behind Nginx or Caddy:

| Service | Internal address | Public URL |
|---|---|---|
| `api` | `http://api:3000` | `https://api.yoursite.com` |
| `admin` | `http://admin:4321` | `https://admin.yoursite.com` |
| `web` | `http://web:3002` | `https://yoursite.com` |

Remember to update `CORS_ORIGINS` to match your final HTTPS domains.
