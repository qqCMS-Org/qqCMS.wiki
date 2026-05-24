# Settings

The Settings section contains site-wide configuration and admin account management.

Navigate to **Settings** in the sidebar.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/9d558fcd-067d-40a4-b838-24651470a54f" />

---

## Change Password

To change the admin panel password:

1. Go to **Settings**.
2. Find the **Change password** section.
3. Enter your **current password**.
4. Enter a **new password** and confirm it.
5. Click **Update password**.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/aad7ddd9-09c1-4412-8c2a-a3439579db2b" />

> Passwords are stored as bcrypt hashes — neither the plaintext password nor the hash is written to the database. The hash is stored in the environment and the comparison happens entirely on the server.

---

## Site Settings

This section stores key-value options that apply to the whole site, such as the site name or default metadata.

<img width="600" src="https://github.com/user-attachments/assets/8d12f41c-f227-481c-953f-c4ecd84fe13d" />

Changes are saved immediately and trigger a public site rebuild so the new values are reflected in the static HTML.

---

## Rebuild

If the public site seems out of date, you can trigger a manual rebuild from Settings.

Click **Trigger rebuild** to send a rebuild webhook to the public site.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/b98fd7f8-5318-424b-84cf-142b08579840" />

> This does the same thing as publishing a page — it calls the `/api/revalidate` endpoint on the public site (`apps/web`). The static site regenerates and serves fresh content within seconds to a minute.
