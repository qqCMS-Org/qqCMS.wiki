# Configuration

All configuration is done through environment variables. No values are hardcoded.

---

## API Server (`apps/api`)

### Required Variables

These must be present at startup. The server will throw and refuse to start if any are missing.

| Variable | Description | Example |
|---|---|---|
| `JWT_SECRET` | Secret key for signing JWT tokens. **Minimum 32 characters.** | `a-very-long-random-secret-string` |
| `CORS_ORIGINS` | Comma-separated list of allowed origins (admin + web URLs). | `http://localhost:3001,http://localhost:3002` |

### Admin Credentials

Admin credentials are stored in the database, not in environment variables.

| Variable | Description | Default |
|---|---|---|
| `ADMIN_RESET_KEY` | Operational one-time reset trigger. When the non-empty value changes, startup deletes current credentials, generates a new password, prints it to logs, and stores the applied key. | `""` |

> The admin login is always initialized as `admin` on first run or reset. The password is auto-generated and printed to the API stdout once. After login, the admin UI forces a password change before normal work is available.
>
> In Dokploy, read this password from the live `api` container logs. The deployment/build log may finish before the application startup output is shown.

Operational reset flow:

1. Set `ADMIN_RESET_KEY` to a new non-empty value.
2. Redeploy the application.
3. Open the `api` container logs and copy the generated password.
4. Sign in as `admin` and complete the mandatory password change.

If you want to reuse the same reset key later, first deploy once with `ADMIN_RESET_KEY=` so the stored last-applied key becomes empty again.

### Optional Variables

| Variable | Description | Default |
|---|---|---|
| `DATABASE_URL` | PostgreSQL connection string. If not set, PGLite is used (local file). | *(PGLite)* |
| `UPLOAD_DIR` | Directory for uploaded media files. | `./uploads` |
| `PUBLIC_CLIENT_URL` | URL of the public website — used to trigger SSG rebuilds. | `http://localhost:3002` |
| `REVALIDATE_SECRET` | Shared secret sent with rebuild webhook calls. Must match `apps/web`. | — |
| `PORT` | Port the API listens on. | `3000` |
| `RUN_MIGRATIONS_ON_STARTUP` | Run DB migrations automatically at startup. Disable for multi-instance deploys. | `false` |
| `DEBUG` | Enable verbose debug logging. | `false` |
| `COOKIE_DOMAIN` | Shared cookie domain for cross-subdomain auth, for example `.example.com`. Leave empty for localhost or single-host setups. | `""` |
| `COOKIE_SECURE` | Whether auth cookies require HTTPS transport. Keep `true` on HTTPS deployments. Set `false` only for temporary HTTP-only deployments. | `true` in production, otherwise `false` |

If the admin and API run on Dokploy sibling subdomains, set `COOKIE_DOMAIN` to the shared parent domain. Example:

```env
COOKIE_DOMAIN=.54.36.179.215.nip.io
```

If that environment is still plain HTTP, set `COOKIE_SECURE=false` temporarily or the browser will ignore the auth cookie.

---

## Public Website (`apps/web`)

| Variable | Description | Example |
|---|---|---|
| `PUBLIC_API_URL` | API base URL visible to the browser. | `http://localhost:3000` |
| `REVALIDATE_SECRET` | Must match the same variable on the API side. Used to authenticate rebuild webhooks. | `some-random-secret` |

---

## Database Modes

### PGLite (default — no server required)

Leave `DATABASE_URL` unset. The API creates a local PostgreSQL-compatible database file at `apps/api/data/qqcms.db`.

```env
# DATABASE_URL not set → PGLite mode
```

This is the recommended mode for development and single-server deployments.

If the admin and API run on different subdomains, set `COOKIE_DOMAIN` to their shared parent domain so the auth cookie is visible to both hosts.

### PostgreSQL (production)

Set `DATABASE_URL` to a standard connection string:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/qqcms
```

No code changes are required — only this variable.

---

## `.env.example`

A ready-to-copy template lives at `apps/api/.env.example`:

```env
# Admin credentials
ADMIN_RESET_KEY=

# Debug logging
DEBUG=false

# JWT signing secret (min 32 chars)
JWT_SECRET=your-super-secret-jwt-key

# Allowed CORS origins (comma-separated)
CORS_ORIGINS=http://localhost:3001,http://localhost:3002

# Optional: switch to PostgreSQL
# DATABASE_URL=postgresql://user:pass@localhost:5432/qqcms

# Optional: media upload directory
# UPLOAD_DIR=./uploads

# Optional: public site URL for rebuild webhooks
# PUBLIC_CLIENT_URL=http://localhost:3002
# REVALIDATE_SECRET=your-revalidate-secret

# Optional: cross-subdomain auth cookie scope
# COOKIE_DOMAIN=.example.com

# Optional: disable secure cookies for temporary HTTP-only deployments
# COOKIE_SECURE=false
```

---

## Security Notes

- Never commit `.env` to version control — it is in `.gitignore` by default.
- Use a strong, random `JWT_SECRET` — at least 32 characters.
- In production, set `CORS_ORIGINS` to your actual HTTPS domains only.
- If the admin and API live on different subdomains, set `COOKIE_DOMAIN` to the shared parent domain.
- If a preview or temporary Dokploy setup is exposed only over plain HTTP, set `COOKIE_SECURE=false` or the browser will ignore the auth cookie.
