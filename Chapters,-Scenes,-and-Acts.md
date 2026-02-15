# Chapters, Scenes, and Acts

Novalist organizes your manuscript into a three-level hierarchy: **Acts** (optional) → **Chapters** → **Scenes**.

## Chapters

Each chapter is a Markdown file in the project's `Chapters/` folder. Chapters have frontmatter fields that Novalist manages automatically.

### Creating a Chapter

- **Toolbar** → Add Chapter
- **Command palette** → **Novalist: Add new chapter**
- **Explorer** → right-click context menu

The creation modal asks for a **name** and assigns the next available **order** number.

### Chapter Frontmatter

Novalist manages the following frontmatter fields:

| Field | Description |
|---|---|
| `name` | Display name |
| `order` | Sort position (integer) |
| `status` | Progress status |
| `act` | Act assignment (optional) |
| `date` | Chapter date for timespan calculations (optional) |

### Chapter Status

Track writing progress with five status levels:

| Status | Icon | Description |
|---|---|---|
| Outline | ○ | Initial planning |
| First Draft | ◔ | First pass written |
| Revised | ◑ | Structural revision done |
| Edited | ◕ | Line editing complete |
| Final | ● | Ready for publication |

Change status via:
- The **chapter status dropdown** in the toolbar (visible when editing a chapter file).
- Right-click → **Edit chapter** in the explorer.

### Reordering Chapters

Drag and drop chapters in the explorer to reorder them. The `order` frontmatter field is updated automatically for all affected chapters.

### Editing Chapter Metadata

Right-click a chapter in the explorer and select **Edit chapter** to change name, order, status, act, and date in a modal.

### Chapter Dates

Chapters can carry an optional date (stored in frontmatter). This date is used for:
- **Timespan custom properties** — Computing the interval between a reference date and the chapter date.
- **Birthdate age mode** — Computing a character's age at the time of the chapter.

## Scenes

Scenes are subsections within a chapter file, defined by `## heading` (H2) Markdown headings.

### Creating a Scene

- **Command palette** → **Novalist: Add new scene** (while editing a chapter)
- **Explorer** → right-click a chapter → **Add scene**

A modal prompts for the scene name. Novalist appends the `## heading` to the chapter file.

### Scene Features

- Scene names appear **nested under their chapter** in the explorer.
- Scenes are shown as **sub-rows** in the plot board.
- **Character sheet overrides** can target a specific scene for fine-grained character tracking.
- Each scene can carry its own **date** (stored in chapter frontmatter). Right-click a scene in the explorer to edit its name and date.

### Scene Dates

When a scene has a date, timespan and birthdate calculations use the scene date instead of the chapter date for more precise tracking within a chapter.

## Acts

Acts are an optional grouping layer above chapters.

### Creating an Act

Click the **Add act** button at the top of the Explorer's Chapters tab, or use the command palette (**Novalist: Add new act**).

### Assigning Chapters to Acts

- Right-click a chapter → **Assign to act** → select an act.
- Or drag chapters between act groups in the explorer.
- To remove a chapter from an act: right-click → **Remove from act**.

### Act Display

- In the explorer, chapters are grouped under collapsible act headers. Unassigned chapters appear in a separate "Unassigned" section.
- In the plot board's board view, acts serve as swim lanes.

### Managing Acts

Right-click an act header in the explorer to:
- **Rename act** — Change the act's name.
- **Delete act** — Remove the act. Chapters previously in that act become unassigned.

### Act-Level Overrides

Character sheet overrides can target an act. An act-level override applies to all chapters within that act unless a more specific chapter or scene override exists.

---

**Next:** [[Chapter Snapshots]] — Versioning chapters before rewrites with side-by-side comparison
