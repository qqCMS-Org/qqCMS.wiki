# Public Website

The public website (`apps/web`) is a **statically generated site** built with Astro. It fetches all content from the API at build time and outputs plain HTML files served at maximum speed.

---

## How It Works

```
Admin publishes content
        │
        ▼
API sends rebuild webhook → POST /api/revalidate (apps/web)
        │
        ▼
apps/web runs `astro build`
        │
        ▼
Fresh HTML pages are generated from the latest API data
        │
        ▼
Visitors see the updated content
```

The public site does not hit the API on every page view — content is baked into static HTML at build time. This makes it extremely fast and resilient to API downtime.

---

## Language Routing

All pages are served under a language prefix:

```
/en/about
/ru/about
/et/kontakt
```

When a visitor opens the root URL (`/`):
1. The server reads the `Accept-Language` header.
2. It matches the language against the active languages configured in the admin panel.
3. It redirects (302) to `/{matched-lang}/{homepage-slug}`.
4. If no match — redirects to the default language (first active language).

[IMAGE: Browser address bar showing /en/about after automatic language redirect]

---

## Language Switcher

The public site header contains a language switcher showing all active languages. Clicking a language navigates to the same page in the selected language:

```
/en/about  →  /ru/about
```

[IMAGE: Public site header with language switcher dropdown open showing available languages]

---

## Rebuild Webhook

Every time you publish content in the admin panel, the API server sends a `POST` request to the public site:

```
POST /api/revalidate
Header: x-revalidate-secret: <REVALIDATE_SECRET>
```

The public site verifies the secret and triggers a rebuild. To configure this:

1. Set `REVALIDATE_SECRET` to the same value on both the API and the web service.
2. Set `PUBLIC_CLIENT_URL` on the API to the public site's URL (e.g. `https://yoursite.com`).

See [Configuration](Configuration) for the full variable reference.

---

## Manual Rebuild

In local development, the public site does not auto-rebuild on content changes. Run a manual build:

```bash
bun run build --cwd apps/web
```

Or start the dev server for live preview (fetches from API on every request):

```bash
bun run dev --cwd apps/web
```

---

## Viewing the Public Site

- **Development:** http://localhost:3002
- **Production:** your configured domain

[IMAGE: Public site home page rendered in a browser with navigation, page content, and language switcher]

---

## On Render.com

Render.com provides a **deploy hook URL** per service. To trigger auto-deploys on content publish:

1. Copy the deploy hook URL from your Render service settings.
2. Set `PUBLIC_CLIENT_URL` on the API to this deploy hook URL.
3. Set `REVALIDATE_SECRET` to any shared secret on both services.

Every time you publish a page, the API calls the deploy hook and Render rebuilds the static site.

[IMAGE: Render.com deploy hook URL field in service settings]
