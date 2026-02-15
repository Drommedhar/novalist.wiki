# Lore (Encyclopedia)

Lore entries are dedicated files for organizing world-building knowledge — organizations, cultures, historical events, or any other reference material. Each lore entry is a Markdown file stored in the project's `Lore/` folder (or the World Bible's `Lore/` folder).

## Creating a Lore Entry

Use any of these methods:

- **Toolbar** → Add Lore
- **Command palette** → **Novalist: Add new lore entry**
- **Explorer** → Lore tab

The creation modal asks for:

| Field | Description |
|---|---|
| Name | Entry name (required) |
| Description | Brief description (optional) |
| Category | Organization, Culture, History, or Other |
| Template | Which template to use (if multiple exist) |
| Add to World Bible | Toggle to place in the shared folder |

## Lore Sheet View

Clicking a lore entry in the explorer (or running **Novalist: Open lore sheet view** with a lore file active) opens the structured form editor.

### Basic Information

| Field | Description |
|---|---|
| Name | Entry name |
| Category | Organization, Culture, History, or Other |
| Description | Free-text description |

### Images

Same functionality as character images:
- Drag-and-drop upload
- Image browser
- Thumbnail previews
- Duplicate detection via SHA-256

### Custom Properties

Typed key-value pairs with the same data types as other entities (Text, Integer, Boolean, Date, Enum, Timespan). Defined in the lore template.

### Free-Form Sections

User-defined Markdown sections for detailed notes, history, members, customs, etc.

### Saving and Editing

- **Save** writes changes to the Markdown file.
- **Edit Source** switches to raw Markdown.

## Mention Detection

When a lore entry's name appears in a chapter file, the context sidebar detects it and displays a card with the entry's category and description. This works the same way as character and location mention detection.

---

**Next:** [[Entity Templates]] — Controlling the structure of new entity files
