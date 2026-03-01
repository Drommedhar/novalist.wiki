# Plot Grid

The Plot Grid is a scene × plotline matrix for tracking which plotlines appear in which scenes and at what narrative beat. Open it from the toolbar, ribbon, or command palette (**Novalist: Open plot grid view**).

Rows are scenes grouped by act and chapter. Columns are plotlines, sorted by display order (set in the [[Plotlines View]]). Cells are stored per-project in the project's data file.

## Reading the Grid

Each cell represents the intersection of one scene (row) and one plotline (column). Possible states:

| State | Appearance | Meaning |
|---|---|---|
| Empty | Grey cell | This scene does not use this plotline's tag |
| Tagged | Colored dot | The scene has the tag, but no beat or note has been set |
| Beat set | Colored badge | A narrative beat has been assigned to this intersection |
| Note only | Dot + ◆ icon | A note is stored but no beat |

### Beat Labels

| Badge | Beat |
|---|---|
| **S** | Setup |
| **R** | Rising |
| **C** | Climax |
| **F** | Falling |
| **Res** | Resolution |

Beat backgrounds are color-coded: blue (setup), green (rising), red (climax), orange (falling), purple (resolution).

## Editing a Cell

Click a tagged or beat cell to open the cell editor popover:

- **Beat** dropdown — choose a beat status or leave blank.
- **Note** input — optional short note (max 200 characters). Press `Enter` to save, `Esc` to close without saving.
- **Save** — commit changes.
- **Clear** — remove all data from this cell.

Right-click any tagged cell for quick actions:
- **Clear beat** — remove the beat, keep the note.
- **Clear note** — remove the note, keep the beat.
- **Open scene** — navigate to the scene in the editor.

## Column Headers

Column headers show the plotline name, color dot, and a ⋮ menu:

- **Move up / Move down** — reorder the plotline (affects both this view and the Plotlines View).
- **Delete** — remove the plotline and all its grid data.

Click the name text directly to rename it inline.

## Act Groups

Scenes are grouped by act. Click the ▼/▶ toggle on an act group row to collapse or expand all scenes in that act.

## Density Toggle

The **Compact / Normal** button in the header toggles row height. Compact mode reduces row and column width for an overview of large projects.

---

**Next:** [[Context Sidebar]] — Chapter-aware reference panel
