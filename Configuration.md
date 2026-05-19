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

| Variable | Description | Default |
|---|---|---|
| `ADMIN_LOGIN` | Admin username used to seed the first account on first run. | `admin` |

> The admin password is **auto-generated on first run** and printed to the API stdout. Copy it from the logs. To change it later, use **Settings → Change password** in the admin panel.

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
ADMIN_LOGIN=admin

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
```

---

## Security Notes

- Never commit `.env` to version control — it is in `.gitignore` by default.
- Use a strong, random `JWT_SECRET` — at least 32 characters.
- In production, set `CORS_ORIGINS` to your actual HTTPS domains only.
- The bcrypt password hash for the admin contains `$` characters — avoid using shell variable interpolation when setting `ADMIN_PASSWORD_HASH` in Docker Compose. Set it directly in your deployment platform's environment configuration instead.
