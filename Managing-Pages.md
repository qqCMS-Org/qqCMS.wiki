# Managing Pages

Pages are the primary content unit in qqCMS. Each page has a URL slug, optional homepage flag, and per-language translations containing rich-text content.

---

## Pages List

Navigate to **Pages** in the sidebar to see all pages.

[IMAGE: Pages list showing page titles, slugs, status badges, and action buttons]

The list shows:
- **Title** — from the first configured language
- **Slug** — the URL path segment (e.g. `about`)
- **Status** — `Draft`, `Published`, or `Has Draft` (published with pending draft changes)
- **Homepage** — a flag icon if this page is set as the site homepage

---

## Creating a Page

1. Click **New Page** in the top-right corner.
2. Enter a **slug** — a URL-safe identifier, e.g. `about-us`. Must be unique and lowercase.
3. Optionally check **Set as homepage** if this should be the landing page.
4. Click **Create**.

[IMAGE: New page dialog with slug field and homepage checkbox]

> The page is created with `draft` status. No content is saved yet — you must add translations next.

---

## Editing a Page

Click the page title or the edit icon to open the page editor.

[IMAGE: Page editor with language tabs at the top and TipTap editor below]

### Language Tabs

The top of the editor shows a tab for each configured language. Click a tab to switch to editing that language's translation.

[IMAGE: Language tabs showing EN, RU, ET tabs]

### Fields

| Field | Description |
|---|---|
| **Title** | Page title shown in the browser tab and SEO. |
| **Content** | Rich-text body of the page using the TipTap editor. |

### TipTap Editor

The content editor supports:

- Headings (H1–H6)
- Bold, italic, underline
- Bullet and numbered lists
- Block quotes
- Inline images (from the Media Library)
- Links

[IMAGE: TipTap toolbar with formatting buttons highlighted]

To insert an image, click the **Image** button in the toolbar. A media picker opens where you can select an existing file or upload a new one.

[IMAGE: Media picker modal showing uploaded images grid]

---

## Draft and Publish Flow

qqCMS uses a **draft/publish** model. Content changes are saved as a draft and only go live when you explicitly publish the page.

### Saving a Draft

Click **Save draft** to save your current work without publishing. The page status changes to `Has Draft` (or stays `Draft` if never published).

[IMAGE: Save draft button and status indicator]

### Publishing

Click **Publish** to promote the draft to live content. The public site automatically rebuilds after publishing.

[IMAGE: Publish button with confirmation]

> Publishing triggers a rebuild webhook to the public website. The static site will regenerate within seconds to a minute depending on your hosting.

### Discarding a Draft

If you want to revert to the last published version, click **Discard draft**. All unpublished changes are lost.

[IMAGE: Discard draft button with warning dialog]

---

## Setting a Homepage

Any page can be designated as the homepage. When a visitor opens the root URL (`/`), they are redirected to the homepage in their preferred language.

1. Open the page you want to set as homepage.
2. Enable **Set as homepage** in the page settings panel.
3. Save and publish.

Only one page can be the homepage at a time. Setting a new homepage automatically removes the flag from the previous one.

[IMAGE: Page settings panel with homepage toggle enabled]

---

## Changing the Slug

1. Open the page editor.
2. Click the **slug field** at the top.
3. Edit and save.

> Changing a slug updates the URL of the published page. If you have external links pointing to the old URL, they will break. The public site rebuilds automatically after the change.

---

## Deleting a Page

1. Go to the Pages list.
2. Click the delete icon (trash) on the row.
3. Confirm in the dialog.

> Deleting a page removes all its translations permanently. This action cannot be undone.

[IMAGE: Delete confirmation dialog for a page]
