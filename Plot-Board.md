# Plot Board

The plot board is a visual story-mapping tool for outlining narrative structure, organizing scenes, and tracking plot threads. Open it from the toolbar, ribbon, or command palette (**Novalist: Open plot board**).

## View Modes

The plot board has two view modes, toggled from the header toolbar:

### Board View (Default)

A **Kanban-style** layout:

- **Acts** serve as swim lanes (vertical columns).
- **Chapters** appear as draggable cards within each lane.
- Each card shows:
  - Chapter status icon
  - Scene count
  - Assigned labels (as colored badges)
  - Notes preview
  - Color stripe (if a color is assigned)
- **Drag and drop** cards to reorder chapters within an act or move them between acts.
- **Collapsible act lanes** — click the act header to collapse/expand.

### Table View

A **spreadsheet-style** layout:

- Chapters as rows, user-defined columns as spreadsheet columns.
- Scenes appear as indented sub-rows with their own editable cells.
- Click a cell to edit its content.
- `Ctrl/Cmd+Enter` to commit a cell edit.
- Double-click a column header to rename it.

## Columns (Notes)

Columns represent structured note fields (e.g., "Conflict", "Resolution", "Character Arc", "Setting").

### Managing Columns

- Click **+ add column** in the header toolbar.
- Enter a column name and click **Add**.
- Right-click a column header (in table view) to **move left**, **move right**, or **delete** the column.

Column data is stored per-chapter (and per-scene), so each chapter/scene has its own cell content for each column.

## Labels

Create named, color-coded labels for categorizing cards (e.g., "Subplot A", "Foreshadowing", "Flashback").

### Managing Labels

1. Click **Manage labels** in the header toolbar.
2. Add labels with a name and color.
3. Remove labels you no longer need.

### Assigning Labels

Right-click a card in board view → **Assign labels** → toggle labels on/off. Label badges appear on cards and table rows.

## Color-Coding

Right-click a card and select **Set color** to assign one of eight preset colors. A color stripe appears on the card (board view) or row (table view) for at-a-glance subplot identification.

To remove the color, right-click → **Clear color**.

## Notes Editing

### Board View

Right-click a card → **Edit notes** to open a notes editor overlay. The overlay shows all note columns (and per-scene notes) in one place. Click **Save** to commit.

### Table View

Cells are inline-editable. Click a cell to type, `Ctrl/Cmd+Enter` to save.

## Drag-and-Drop (Board View)

- Drag chapter cards between act lanes to reassign their act and reorder them.
- The drop position is indicated by a highlight above or below existing cards.
- Chapter frontmatter is updated automatically.

## Opening Chapters

Right-click a card → **Open chapter** to navigate directly to the chapter file.

---

**Next:** [[Timeline]] — Chronological view of acts, chapters, scenes, and manual events
