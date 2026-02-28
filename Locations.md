# Locations

Locations are the second core entity type in Novalist. Each location is a Markdown file stored in the project's `Locations/` folder (or the World Bible's `Locations/` folder).

## Creating a Location

Use any of these methods:

- **Toolbar** → Add Location
- **Command palette** → **Novalist: Add new location**
- **Explorer** → Locations tab context actions

The creation modal asks for:

| Field | Description |
|---|---|
| Name | Location name (required) |
| Description | Brief description (optional) |
| Parent | Another location to nest this one under (optional; the hierarchy is reflected in the explorer tree) |
| Template | Which template to use (if multiple exist) |
| Add to World Bible | Toggle to place in the shared folder |

## Location Sheet View

Clicking a location in the explorer (or running **Novalist: Open location sheet view** with a location file active) opens the structured form editor.

### Basic Information

| Field | Description |
|---|---|
| Name | Location name |
| Type | Category (e.g., City, Building, Forest, Ship) |
| Parent | Another location that this location belongs to. Builds the tree hierarchy shown in the explorer. Autocomplete suggests existing locations; cycle detection prevents invalid chains. |
| Description | Free-text description of the location |

### Images

Same functionality as character images:
- Drag-and-drop upload
- Image browser
- Thumbnail previews
- Duplicate detection via SHA-256

### Custom Properties

Typed key-value pairs with the same data types as characters (Text, Integer, Boolean, Date, Enum, Timespan). Defined in the location template.

### Free-Form Sections

User-defined Markdown sections for detailed notes, history, atmosphere descriptions, etc.

### Saving and Editing

- **Save** writes changes to the Markdown file.
- **Edit Source** switches to raw Markdown.

---

**Next:** [[Items]] — Tracking significant objects and artifacts
