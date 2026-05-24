# Languages

qqCMS has full multilingual support. Every page can be translated into any number of languages, and the public site routes visitors automatically based on their browser preferences.

Navigate to **Languages** in the sidebar.

<img width="600" src="https://github.com/user-attachments/assets/c40be32e-9659-4c28-b038-084ba2a21744" />

---

## How Languages Work

- Languages are stored as records in the database (code + label + active flag).
- Every page has a separate translation record for each configured language.
- The public site serves content under URL paths like `/en/about`, `/ru/about`, `/et/kontakt`.
- The first **active** language in the list acts as the **default language** — visitors whose browser language is not supported are redirected there.

---

## Adding a Language

1. Click **Add language**.
2. Enter the **code** — a two-letter ISO 639-1 code, e.g. `en`, `ru`, `de`, `et`.
3. Enter the **label** — the human-readable name shown in the language switcher, e.g. `English`, `Русский`, `Deutsch`.
4. Click **Add**.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/35c9439c-915d-4240-95ea-b4e473b9d973" />

After adding a language, every existing page will have an empty translation slot for it. Fill in the translations in the [page editor](Managing-Pages).

---

## Activating and Deactivating Languages

Toggle the **Active** switch next to any language to show or hide it on the public site.

- **Active** — the language appears in the public site's language switcher and its URLs are reachable.
- **Inactive** — the language is hidden from visitors but its translation data is preserved.

<img width="2559" height="1439" alt="image" src="https://github.com/user-attachments/assets/d4042699-200d-4800-8277-98e029e77e7c" />

---

## Reordering Languages

Drag languages to change their order. The **first active language** in the list is the default that users fall back to when their browser language is not matched.

[IMAGE: Language row being dragged to reorder with drag handle visible]

---

## Deleting a Language

Click the delete icon next to a language and confirm.

> **Warning:** Deleting a language removes all translation records for that language across all pages and collections. This action cannot be undone.

[IMAGE: Delete confirmation dialog for a language with warning about translation data loss]

---

## Public Site Language Routing

When a visitor opens the root URL (`/`):
1. The public site reads the browser's `Accept-Language` header.
2. It matches the preferred language against the active languages list.
3. It redirects to `/{lang}/{homepage-slug}`.
4. If no match is found, it redirects to the default language homepage.

The language switcher in the public site header allows visitors to manually switch to another active language at any time.

[IMAGE: Public site header showing language switcher dropdown with available languages]
