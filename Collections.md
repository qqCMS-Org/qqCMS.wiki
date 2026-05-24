# Collections

Collections let you define custom content structures — like a blog, team members, products, or FAQs — with typed fields. Each collection has a schema (fields) and any number of entries (records).

---

## Collections List

Navigate to **Collections** in the sidebar.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/1a31e9e2-8012-42ea-b7c3-8340c78b1dca" />

---

## Creating a Collection

1. Click **New Collection**.
2. Enter a **name** — a unique `snake_case` identifier, e.g. `blog_posts` or `team_members`.
3. Click **Create**.

<img width="251" alt="image" src="https://github.com/user-attachments/assets/a3d15316-28da-42e5-a2ef-7bb0335d84f3" />

The collection is created with no fields. Add fields next.

---

## Defining Fields

Open the collection and click **Add field** to define the data structure.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/9298d127-191b-4128-b8fe-cfbb7e005d31" />

### Field Properties

| Property | Description |
|---|---|
| **Name** | The field key, e.g. `title`, `published_at`. Must be unique within the collection. |
| **Type** | Data type — see table below. |
| **Required** | Whether this field must have a value in every entry. |
| **Unique** | Whether duplicate values are rejected across entries. |
| **Localised** | Whether the field value differs per language. |

### Supported Field Types

| Type | Stores |
|---|---|
| `text` | Short plain text |
| `richtext` | Rich-text content (TipTap JSON) |
| `number` | Numeric value |
| `boolean` | True / False toggle |
| `date` | Date value |
| `media` | Reference to a media file |
| `select` | One of a predefined set of options |

<img width="298" alt="image" src="https://github.com/user-attachments/assets/ca2eaf2d-ce48-45fa-9642-9f915f25b777" />

---

## Editing the Schema

### Renaming a Field

Click the edit icon on the field row and change the name. All existing entry data is automatically migrated to the new key name.

### Changing a Field Type

Click the edit icon and change the type. **Warning:** changing the type resets the value of that field in all existing entries to null to preserve data consistency.

### Deleting a Field

Click the delete icon on the field row. **Warning:** the corresponding key is set to null in all existing entries.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/a8f89139-3b28-493a-9dcb-90c47729e83a" />

---

## Managing Entries

Click the **Entries** tab (or the entries count badge) on any collection to view its records.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/b568a723-db6a-4f67-b6d7-177f54eec1b7" />

### Creating an Entry

1. Click **New Entry**.
2. Fill in each field according to its type.
3. For localised fields, use the language tabs to enter per-language values.
4. Click **Save**.

<img width="299" alt="image" src="https://github.com/user-attachments/assets/3683524e-8ed2-421c-ac31-d0e4fcc43e56" />

### Editing an Entry

Click the entry row to open the edit form. Make changes and click **Save**.

### Deleting an Entry

Click the delete icon on the entry row and confirm.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/87cf8201-ea61-42e9-93c0-6a7bd999a53b" />

---

## Tips

- Use `localised: true` on fields that should differ per language (e.g. title, body). Non-localised fields (e.g. publish date, featured image) share one value across all languages.
- Collections are accessible via the API at `GET /collections/:name/entries` — useful for headless usage from external frontends.
