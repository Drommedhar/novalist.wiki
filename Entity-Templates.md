# Entity Templates

Templates control the structure of new character, location, item, and lore files. Each template defines which fields, sections, images, relationships, and custom properties are included when an entity is created.

## Overview

A built-in **Default** template ships with all standard fields enabled. You can create additional templates for different character archetypes, location types, item categories, or lore entry types.

Templates are managed in **Settings → Novalist → Character templates**, **Location templates**, **Item templates**, and **Lore templates**.

## Character Templates

A character template configures:

| Option | Description |
|---|---|
| Fields | Which standard fields to include (Gender, Age, Role, Eye Color, Hair Color, Hair Length, Height, Build, Skin Tone, Distinguishing Features) |
| Default values | Pre-filled values for each field |
| Relationships | Whether to include the relationships section |
| Images | Whether to include the images section |
| Chapter overrides | Whether to include the chapter overrides section |
| Custom properties | Typed property definitions with data types and defaults |
| Sections | Free-form Markdown sections with default content |
| Age mode | `Number` (plain text) or `Date (Birthdate)` with automatic age computation |
| Age interval unit | When age mode is Date: `Years`, `Months`, or `Days` |

## Location Templates

A location template configures:

| Option | Description |
|---|---|
| Fields | Which standard fields to include (Type, Description) |
| Default values | Pre-filled values for each field |
| Images | Whether to include the images section |
| Custom properties | Typed property definitions |
| Sections | Free-form Markdown sections |

## Item Templates

An item template configures:

| Option | Description |
|---|---|
| Fields | Which standard fields to include (Type, Description, Origin) |
| Default values | Pre-filled values for each field |
| Images | Whether to include the images section |
| Custom properties | Typed property definitions |
| Sections | Free-form Markdown sections |

## Lore Templates

A lore template configures:

| Option | Description |
|---|---|
| Fields | Which standard fields to include (Category, Description) |
| Default values | Pre-filled values for each field |
| Images | Whether to include the images section |
| Custom properties | Typed property definitions |
| Sections | Free-form Markdown sections |

## Managing Templates

### Creating a Template

1. Go to **Settings → Character templates** (or Location / Item / Lore templates).
2. Click **Add template**.
3. Enter a name and configure fields, properties, and sections.
4. Click **Save**.

### Duplicating a Template

Click the **Duplicate** button next to any template. A copy is created with "(copy)" appended to the name.

### Editing a Template

Click **Edit** to open the template editor. Changes affect newly created entities; existing entities are updated via merge (see below).

### Deleting a Template

Click **Delete**. Built-in templates (Default) can be edited but not deleted.

### Setting the Active Template

Click **Set active** on the template you want to use by default. The active template is pre-selected in the creation dialog. When multiple templates exist, a dropdown appears in the creation modal so you can choose a different one.

## Custom Property Types

Templates define typed custom properties. Each property has:

| Setting | Description |
|---|---|
| Key | Property name (used as the label in the sheet) |
| Type | Data type: Text, Integer, Boolean, Date (ISO), Enum, or Timespan |
| Default value | Initial value when the entity is created |
| Enum options | For Enum type: list of allowed string values |
| Interval unit | For Timespan type: Years, Months, or Days |

### Timespan Properties

A Timespan property stores a reference date. When displayed in the character sheet, the interval between this date and the selected chapter or scene date is computed and shown automatically (e.g., "3 years", "47 days").

This is useful for tracking time-dependent attributes like "time since injury" or "years of training."

## Template Propagation

A `TemplateId` is stored in each generated entity file. When you open a sheet view:

- Missing custom properties and sections from the associated template are **automatically merged in**.
- This means template changes propagate to existing entities — if you add a new section to a template, it appears in all entities using that template the next time they are opened.
- Existing data is never overwritten; only missing definitions are added.

---

**Next:** [[Chapters, Scenes, and Acts]] — Organizing your manuscript
