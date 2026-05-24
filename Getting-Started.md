# Getting Started

This guide walks you through running qqCMS locally from scratch.

---

## Prerequisites

| Requirement | Version |
|---|---|
| [Bun](https://bun.sh) | 1.3.10 or higher |
| Git | any recent version |
| Docker (optional) | for containerised deployment |

---

## 1. Clone the Repository

```bash
git clone https://github.com/qqCMS-Org/qqCMS.git
cd qqCMS
```

---

## 2. Install Dependencies

```bash
bun install
```

This installs packages for all workspaces (`apps/admin`, `apps/api`, `apps/web`, `packages/*`) in one step.

---

## 3. Configure Environment Variables

Copy the example file and fill in the required values:

```bash
cp apps/api/.env.example apps/api/.env
```

At minimum, set these three variables in `apps/api/.env`:

```env
JWT_SECRET=your-super-secret-key-at-least-32-chars
CORS_ORIGINS=http://localhost:3001,http://localhost:3002
ADMIN_LOGIN=admin
```

The admin password is **auto-generated on first run** — check the API startup logs for it.

See the full [Configuration](Configuration) reference for all variables.

---

## 4. Run the Development Servers

Open three terminals (or use a process manager) and run each app:

**Terminal 1 — API server:**
```bash
bun run dev --cwd apps/api
```

**Terminal 2 — Admin panel:**
```bash
bun run dev --cwd apps/admin
```

**Terminal 3 — Public site:**
```bash
bun run dev --cwd apps/web
```

Or run all at once with Turborepo:
```bash
bun run dev
```

<img width="600" alt="image" src="https://github.com/user-attachments/assets/6417957c-1db8-4ca1-a8c5-d15b8053cf04" />

---

## 5. First Login

1. Open the admin panel at **http://localhost:3001**
2. The login page appears automatically if you are not authenticated.
3. Enter the login from `ADMIN_LOGIN` (default: `admin`) and the auto-generated password printed in the API log.
4. Click **Sign in**.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/f1e7afa7-9078-4237-8d7e-239e7f0d6452" />

> **Tip:** After logging in for the first time, go to **Settings → Change password** to set your own password.

---

## 6. Open the Public Site

The public site runs at **http://localhost:3002**.

On first visit it redirects based on your browser's `Accept-Language` header and the languages configured in the admin panel. If no languages are configured yet, add one first — see [Languages](Languages).

<img width="600" alt="image" src="https://github.com/user-attachments/assets/68126545-10a0-4738-a15b-3fba02e34b7f" />
---

## Next Steps

- [Configuration](Configuration) — review all available environment variables
- [Admin Panel](Admin-Panel) — learn the admin interface
- [Managing Pages](Managing-Pages) — create your first page
- [Languages](Languages) — set up multilingual support
