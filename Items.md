# Items (Artifacts)

Items are significant objects you want to track across your story — a family heirloom, a magical weapon, a key plot device, or any artifact that plays a role in your narrative. Each item is a Markdown file stored in the project's `Items/` folder (or the World Bible's `Items/` folder).

## Creating an Item

Use any of these methods:

- **Toolbar** → Add Item
- **Command palette** → **Novalist: Add new item**
- **Explorer** → Items tab

The creation modal asks for:

| Field | Description |
|---|---|
| Name | Item name (required) |
| Description | Brief description (optional) |
| Template | Which template to use (if multiple exist) |
| Add to World Bible | Toggle to place in the shared folder |

## Item Sheet View

Clicking an item in the explorer (or running **Novalist: Open item sheet view** with an item file active) opens the structured form editor.

### Basic Information

| Field | Description |
|---|---|
| Name | Item name |
| Type | Category (e.g., Weapon, Artifact, Document, Jewelry) |
| Description | Free-text description |
| Origin | Where the item comes from or how it was created |

### Images

Same functionality as character images:
- Drag-and-drop upload
- Image browser
- Thumbnail previews
- Duplicate detection via SHA-256

### Custom Properties

Typed key-value pairs with the same data types as other entities (Text, Integer, Boolean, Date, Enum, Timespan). Defined in the item template.

### Free-Form Sections

User-defined Markdown sections for detailed notes, history, powers, significance, etc.

### Saving and Editing

- **Save** writes changes to the Markdown file.
- **Edit Source** switches to raw Markdown.

## Mention Detection

When an item's name appears in a chapter file, the context sidebar detects it and displays a card with the item's type and description. This works the same way as character and location mention detection.

---

**Next:** [[Lore]] — Creating lore/encyclopedia entries for world-building
