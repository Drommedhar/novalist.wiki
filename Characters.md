# Characters

Characters are one of the core entity types in Novalist. Each character is a Markdown file stored in the project's `Characters/` folder (or the World Bible's `Characters/` folder). Novalist provides a structured sheet view for editing character data without touching raw Markdown.

## Creating a Character

Use any of these methods:

- **Toolbar** → Add Character
- **Command palette** → **Novalist: Add new character**
- **Explorer** → Characters tab context actions

The creation modal asks for:

| Field | Description |
|---|---|
| Name | Character's first name (required) |
| Surname | Character's last name (optional) |
| Template | Which template to use (if multiple exist) |
| Add to World Bible | Toggle to place in the shared folder instead of the current project |

## Character Sheet View

Clicking a character in the explorer (or running **Novalist: Open character sheet view** with a character file active) opens the structured form editor. The sheet replaces the raw Markdown view with organized sections.

### Basic Information

| Field | Description |
|---|---|
| Name | First name |
| Surname | Last name |
| Gender | Free-text gender field |
| Age | Age or birthdate (depends on template age mode) |
| Role | Story role (Protagonist, Antagonist, Love Interest, etc.) |
| Group | Freeform label for family, faction, or any grouping. Used as the clustering key in the Character Map and in the explorer’s Group mode. |

When the template's age mode is set to **Date (Birthdate)**, the age field becomes a date picker. The character's computed age is displayed relative to the current chapter's or scene's date, using the configured interval unit (years, months, or days).

### Physical Attributes

| Field | Description |
|---|---|
| Eye color | e.g., Blue, hazel |
| Hair color | e.g., Black, auburn |
| Hair length | e.g., Shoulder-length, buzz cut |
| Height | e.g., 5'10, 178cm, tall |
| Build | e.g., Athletic, slender |
| Skin tone | e.g., Olive, fair, dark |
| Distinguishing features | e.g., Scar on left cheek |

### Images

Named image slots with:

- **Drag-and-drop upload** — Drop images onto the images area.
- **Image browser** — Click "Add image" to browse available images.
- **Thumbnail previews** — Images display inline with their assigned names.
- **Duplicate detection** — SHA-256 hashing prevents adding the same image twice.

### Relationships

Character-to-character links with labeled roles (e.g., "Sibling", "Mentor", "Enemy").

- An **inline suggester** helps pick existing characters when typing.
- When you add a relationship, Novalist **automatically prompts** you to define the inverse relationship on the target character (e.g., if A is "Parent" of B, you are asked what B is to A).
- Suggested relationship types based on existing pairs are shown for convenience.
- The **relationship pairs** data is stored per-project, so the suggested inverse labels improve over time.

### Custom Properties

Typed key-value pairs you can add and remove freely. Each property has a selectable data type:

| Type | Input Control | Description |
|---|---|---|
| Text | Text field | Free-form string |
| Integer | Number spinner | Whole numbers |
| Boolean | Toggle switch | True/false |
| Date | Date picker | ISO format (yyyy-mm-dd) |
| Enum | Dropdown | Choose from predefined options |
| Timespan | Date picker + computed label | A reference date whose interval to the current chapter/scene date is computed and displayed |

Data types are defined in the entity template. The sheet view renders the appropriate input control based on the type.

### Free-Form Sections

User-defined Markdown sections (e.g., "Backstory", "Notes", "Personality"). Add, rename, reorder, and remove sections freely. Content is stored as Markdown in the character file.

### Chapter Overrides

Chapter overrides let you track how a character changes over the course of the story.

1. Select an **act**, **chapter**, and optionally a **scene** from the dropdowns at the top of the overrides section.
2. Override any field for that specific point in the story.
3. The override cascade is: **scene → chapter → act → base data**. A scene-level override takes priority over a chapter-level one, which takes priority over an act-level one, which takes priority over the base character data.

Act-level overrides apply to all chapters within that act unless a more specific chapter or scene override exists.

Use cases:
- A character who changes hair color mid-story.
- A character who gains a scar in chapter 5.
- Tracking relationship changes over time.

### Saving and Editing

- **Save** button writes all changes to the underlying Markdown file.
- **Edit Source** switches to the raw Markdown editor.
- **Renaming** a character in the sheet automatically renames the underlying file.

## Migrating Family Groups from Relationships

If you set up character relationships (e.g., Mother, Father, Schwester) before the group field was introduced, you can auto-populate family groups from those relationships.

Run **Settings → Folder structure → Auto-assign family groups → Run migration** or use the command palette (**Novalist: Migrate character family groups from relationships**).

The migration:
- Scans every character’s relationship labels for family terms in English and German (mother, mom, mum, father, dad, vater, sohn, tochter, schwester, bruder, etc. — a full list is built-in).
- Groups connected characters into family clusters using a union-find algorithm.
- For each cluster, determines the family name from the most common surname or existing group label in that cluster.
- Assigns that family name as the **group** field for every character in the cluster that does not already have a group.

Only characters with no existing group are modified. Running the migration multiple times is safe.

---

**Next:** [[Locations]] — Creating locations and the location sheet
