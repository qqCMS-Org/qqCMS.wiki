# Media Library

The Media Library is where you upload and manage all files used in your site — images, PDFs, videos, and more.

Navigate to **Media** in the sidebar.

[IMAGE: Media Library grid view showing uploaded images and files with names and sizes]

---

## Uploading Files

1. Click **Upload** in the top-right corner.
2. Select one or more files from your device.
3. The files upload immediately and appear in the library.

[IMAGE: Upload button and the file picker dialog]

Alternatively, you can drag and drop files directly onto the library grid.

[IMAGE: Drag-and-drop zone highlighted while a file is being dragged over it]

### Allowed File Types

| Category | Formats |
|---|---|
| Images | JPEG, PNG, GIF, WebP, SVG |
| Documents | PDF |
| Video | MP4, WebM |
| Audio | MP3, WAV |

### Size Limit

Maximum file size is **10 MB** per file. Files exceeding this limit are rejected with an error message.

[IMAGE: Error toast message showing file size exceeded]

---

## Browsing Files

Files are displayed in a grid. Each tile shows:
- A preview thumbnail (for images)
- File name
- File size

[IMAGE: Grid tile for an image file showing thumbnail, name, and size]

Click any tile to open the file details panel, where you can see the full URL and copy it.

[IMAGE: File detail panel on the right side showing URL, dimensions, and copy button]

---

## Using Files in Content

When editing a page or a collection entry with a rich-text or media field, click the **Image** button in the TipTap toolbar (or the media field picker). A compact media picker opens inside the editor.

[IMAGE: Media picker modal inside the TipTap editor with file grid]

Select a file to insert it. The public URL is stored in the content, and the file is served at `/uploads/<uuid>.<ext>`.

---

## Deleting Files

1. Click the file tile to open the detail panel.
2. Click **Delete**.
3. Confirm in the dialog.

> Deleting a file removes it from disk and the database. Any content that references the deleted file's URL will show a broken image. Make sure the file is not in use before deleting.

[IMAGE: Delete confirmation dialog for a media file]

---

## File Storage

Files are stored on the server's local filesystem under the `UPLOAD_DIR` directory (default: `apps/api/uploads/`).

In Docker deployments, the `uploads/` directory is mounted as a named volume so files persist across container restarts. See [Deployment](Deployment) for details.
