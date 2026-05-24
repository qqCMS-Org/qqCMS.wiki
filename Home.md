# qqCMS — User Guide

**qqCMS** is a lightweight, type-safe, multilingual headless CMS built on a modern stack (Bun, Astro, Elysia, Drizzle ORM). It ships with an admin panel, a public website engine, and a REST API — all in one monorepo.

<img width="600" alt="admin-dashboard" src="https://github.com/user-attachments/assets/fad385dc-d803-4fd6-acf8-95aff5abd04b" />

---

## Quick Navigation

| Topic | Description |
|---|---|
| [Getting Started](Getting-Started) | Install and run qqCMS locally |
| [Configuration](Configuration) | Environment variables reference |
| [Admin Panel Overview](Admin-Panel) | Navigate the admin interface |
| [Managing Pages](Managing-Pages) | Create, edit, and publish pages |
| [Collections](Collections) | Build custom content structures |
| [Media Library](Media-Library) | Upload and manage files |
| [Navigation](Navigation) | Manage site header links |
| [Languages](Languages) | Add multilingual support |
| [Settings](Settings) | Site-wide settings |
| [Deployment](Deployment) | Docker and Dokploy guide |
| [Public Website](Public-Website) | How the public site is served |

---

## How qqCMS Works

```
┌──────────────┐       REST API         ┌──────────────┐
│  Admin Panel │ ─────────────────────► │   API Server │
│  (Astro SSR) │                        │   (Elysia)   │
└──────────────┘                        └──────┬───────┘
                                               │  Drizzle ORM
                                               ▼
                                        ┌──────────────┐
                                        │   PGLite DB  │
                                        │ (PostgreSQL) │
                                        └──────┬───────┘
                                               │  rebuild webhook
                                               ▼
                                        ┌──────────────┐
                                        │ Public Site  │
                                        │ (Astro SSG)  │
                                        └──────────────┘
```

- The **Admin Panel** (`apps/admin`) is where you manage all content.
- The **API Server** (`apps/api`) stores data and serves it to both the admin and the public site.
- The **Public Site** (`apps/web`) is a statically generated website rebuilt whenever you publish content.

---

## Key Features

- **Single-admin authentication** — credentials are stored in the database, generated on first run or reset, and secured with JWT + httpOnly cookies
- **Multilingual pages** — add any number of languages; every page has per-language translations
- **Block-based editor** — rich-text content via TipTap with image support
- **Collections** — define custom data structures with typed fields and manage entries
- **Media Library** — upload images, PDFs, videos; reuse across all content
- **Navigation management** — build header menus with ordering support
- **Static site generation** — the public site is rebuilt automatically on every publish
- **Docker-ready** — single `docker-compose.yml` spins up all three services
