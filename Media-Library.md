# Media Library

The Media Library is where you upload and manage all files used in your site — images, PDFs, videos, and more.

Navigate to **Media** in the sidebar.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/931c3f74-9fea-4100-b367-003b64d8ccc2" />

---

## Uploading Files

1. Click **Upload** in the top-right corner.
2. Select one or more files from your device.
3. The files upload immediately and appear in the library.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/1e0e7a46-5732-41a4-a80b-f4065152a813" />

Alternatively, you can drag and drop files directly onto the library grid.

<img width="349" alt="image" src="https://github.com/user-attachments/assets/5ef75770-ee6c-455e-b0ff-ff492ae36f6b" />

### Allowed File Types

| Category | Formats |
|---|---|
| Images | JPEG, PNG, GIF, WebP, SVG |
| Documents | PDF |
| Video | MP4, WebM |
| Audio | MP3, WAV |

### Size Limit

Maximum file size is **10 MB** per file. Files exceeding this limit are rejected with an error message.

<img width="343" alt="image" src="https://github.com/user-attachments/assets/98ed23e8-f5b7-4dc6-abcc-67be1cf5a3a1" />

---

## Browsing Files

Files are displayed in a grid. Each tile shows:
- A preview thumbnail (for images)
- File name
- File size

<img width="167" alt="image" src="https://github.com/user-attachments/assets/a15b2001-41ea-4dcc-9935-bba9bec7b6d0" />

Click any tile to open the file details panel, where you can see the full URL and copy it.

<img width="600"z alt="image" src="https://github.com/user-attachments/assets/c0d10f82-449d-4b04-a1cb-264a0ae70bb0" />

---

## Using Files in Content

When editing a page or a collection entry with a rich-text or media field, click the **Image** button in the TipTap toolbar (or the media field picker). A compact media picker opens inside the editor.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/4c2e9b7c-f6db-4406-b9d4-7023ec37803f" />

Select a file to insert it. The public URL is stored in the content, and the file is served at `/uploads/<uuid>.<ext>`.

---

## Deleting Files

1. Click the file tile to open the detail panel.
2. Click **Delete**.

> Deleting a file removes it from disk and the database. Any content that references the deleted file's URL will show a broken image. Make sure the file is not in use before deleting.

<img width="165" alt="image" src="https://github.com/user-attachments/assets/1886a674-b7bf-4e06-afe6-8f0cc2140d21" />`

---

## File Storage

Files are stored on the server's local filesystem under the `UPLOAD_DIR` directory (default: `apps/api/uploads/`).

In Docker deployments, the `uploads/` directory is mounted as a named volume so files persist across container restarts. See [Deployment](Deployment) for details.
