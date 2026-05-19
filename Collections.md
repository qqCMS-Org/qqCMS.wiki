# Collections

Collections let you define custom content structures — like a blog, team members, products, or FAQs — with typed fields. Each collection has a schema (fields) and any number of entries (records).

---

## Collections List

Navigate to **Collections** in the sidebar.

[IMAGE: Collections list page showing collection names and entry counts]

---

## Creating a Collection

1. Click **New Collection**.
2. Enter a **name** — a unique `snake_case` identifier, e.g. `blog_posts` or `team_members`.
3. Click **Create**.

[IMAGE: New collection dialog with the name input field]

The collection is created with no fields. Add fields next.

---

## Defining Fields

Open the collection and click **Add field** to define the data structure.

[IMAGE: Collection schema editor showing the fields list and Add field button]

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

[IMAGE: Add field panel with type dropdown open showing all available types]

---

## Editing the Schema

### Renaming a Field

Click the edit icon on the field row and change the name. All existing entry data is automatically migrated to the new key name.

### Changing a Field Type

Click the edit icon and change the type. **Warning:** changing the type resets the value of that field in all existing entries to null to preserve data consistency.

### Deleting a Field

Click the delete icon on the field row. **Warning:** the corresponding key is set to null in all existing entries.

[IMAGE: Field row with edit and delete icons visible]

---

## Managing Entries

Click the **Entries** tab (or the entries count badge) on any collection to view its records.

[IMAGE: Collection entries list with column headers matching the field names]

### Creating an Entry

1. Click **New Entry**.
2. Fill in each field according to its type.
3. For localised fields, use the language tabs to enter per-language values.
4. Click **Save**.

[IMAGE: New entry form with various field types filled in]

### Editing an Entry

Click the entry row to open the edit form. Make changes and click **Save**.

### Deleting an Entry

Click the delete icon on the entry row and confirm.

[IMAGE: Entry row with delete icon and confirmation dialog]

---

## Tips

- Use `localised: true` on fields that should differ per language (e.g. title, body). Non-localised fields (e.g. publish date, featured image) share one value across all languages.
- Collections are accessible via the API at `GET /collections/:name/entries` — useful for headless usage from external frontends.
