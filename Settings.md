# Settings

The Settings section contains site-wide configuration and admin account management.

Navigate to **Settings** in the sidebar.

[IMAGE: Settings page with sections for site options and account management]

---

## Change Password

To change the admin panel password:

1. Go to **Settings**.
2. Find the **Change password** section.
3. Enter your **current password**.
4. Enter a **new password** and confirm it.
5. Click **Update password**.

[IMAGE: Change password form with current password, new password, and confirm password fields]

> Passwords are stored as bcrypt hashes — neither the plaintext password nor the hash is written to the database. The hash is stored in the environment and the comparison happens entirely on the server.

---

## Site Settings

This section stores key-value options that apply to the whole site, such as the site name or default metadata.

[IMAGE: Site settings form with text fields for site name and other options]

Changes are saved immediately and trigger a public site rebuild so the new values are reflected in the static HTML.

---

## Rebuild

If the public site seems out of date, you can trigger a manual rebuild from Settings.

Click **Trigger rebuild** to send a rebuild webhook to the public site.

[IMAGE: Trigger rebuild button with a spinner shown while rebuild is in progress]

> This does the same thing as publishing a page — it calls the `/api/revalidate` endpoint on the public site (`apps/web`). The static site regenerates and serves fresh content within seconds to a minute.
