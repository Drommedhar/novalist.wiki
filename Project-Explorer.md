# Project Explorer

The project explorer is a specialized file explorer in the left panel with five tabs: **Chapters**, **Characters**, **Locations**, **Items**, and **Lore**. Open it from the toolbar, ribbon icon, or the command palette (**Novalist: Open custom explorer**).

## Chapters Tab

Chapters are listed in order, grouped by act when acts are defined. Unassigned chapters appear in a separate "Unassigned" section.

### Features

- **Drag and drop** — Reorder chapters by dragging. The `order` frontmatter field is updated automatically.
- **Status icons** — Each chapter displays a progress icon:
  - ○ Outline
  - ◔ First Draft
  - ◑ Revised
  - ◕ Edited
  - ● Final
- **Scenes** — Scenes within each chapter appear as nested sub-items.
- **Act grouping** — When acts are defined, chapters are grouped under collapsible act headers.

### Context Menu (Right-Click)

- **Edit chapter** — Change name, order, status, act, and date.
- **Add scene** — Create a new `## heading` scene inside the chapter.
- **Assign to act** / **Remove from act** — Place the chapter under an act.
- **Delete** — Remove the chapter file.

Right-click a **scene** to edit its name and date.

Right-click an **act header** to rename or delete the act.

### Add Act

An **Add act** button at the top of the chapters tab lets you create new acts.

## Characters Tab

Characters are grouped by role with collapsible sections (e.g., Protagonist, Antagonist, Supporting).

### Features

- **Drag between groups** — Drag a character to a different role group to reassign their role.
- **Multi-select** — Hold `Ctrl` or `Shift` and click to select multiple characters.
- **Gender badges** — Each character shows a gender badge with configurable colors (set in Settings → Gender colors).
- **Property filter** — A search bar at the top lets you filter characters by any built-in or custom property. Type a query in `Key: Value` format (e.g. `Eye Color: Blue`, `Role: Protagonist`). Omit the value to list all characters where the property is set. Results update as you type.

### Context Menu (Right-Click)

- **Delete** — Remove the character file.
- **Move to World Bible** / **Move to \<project\>** — Relocate the entity.

## Locations Tab

A simple navigable list of all location files.

- **Click** to open a location in its sheet view.
- **Right-click** to delete or move the location.
- **Property filter** — The same filter bar is available here, supporting built-in fields like `Type` and any custom properties (e.g. `Type: Tavern`).

## Items Tab

A navigable list of all item/artifact files across the project and World Bible.

- **Click** to open an item in its sheet view.
- **Right-click** to delete or move the item.
- **Property filter** — Filter by built-in fields like `Type` or any custom properties.

## Lore Tab

A navigable list of all lore/encyclopedia entries.

- **Click** to open a lore entry in its sheet view.
- **Right-click** to delete or move the entry.
- **Property filter** — Filter by built-in fields like `Category` or any custom properties.

---

**Next:** [[Characters]] — Creating characters, the character sheet, and chapter overrides
