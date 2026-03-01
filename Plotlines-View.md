# Plotlines View

The Plotlines View is a story-thread tracker that maps your narrative plotlines across all scenes. Open it from the toolbar, ribbon, or command palette (**Novalist: Open plotlines view**).

Plotlines are discovered automatically from `#tags` used in scene metadata (parsed by the [[Scene Analysis]] engine). Each unique tag represents one plotline. Plotlines are stored in the project's data file alongside word-count goals and plot board data.

## Modes

Toggle between List and Subway Map from the mode bar at the top of the view.

### List Mode

One row per plotline. Each row shows:

- **Color swatch** — click to open a palette of 12 preset colors plus a hex picker.
- **Name** — editable inline. Press `Enter` or click away to save.
- **Tag pill** — shows the `#tag` that drives this plotline's scene detection.
- **Status badge** — click to cycle between `Active`, `Resolved`, and `Abandoned`.
- **Scene count** — total number of scenes tagged with this plotline.
- **Coverage bar** — percentage of all chapters that contain at least one scene for this plotline.
- **Description field** — optional freeform note, editable inline.
- **↑ / ↓ buttons** — reorder plotlines in the list.
- **✕ button** — remove the plotline entry. The scene text (`#tag`) is not changed.
- **Expand arrow** — reveals a grouped scene list with beat badges. Click any scene entry to navigate to it.

### Subway Map Mode

An SVG diagram with one horizontal lane per plotline. Scenes appear as stations, ordered by chapter. Station color reflects the plotline color; a short beat label (S / R / C / F / Res) is shown inside the station when a beat is set.

- Vertical dashed connectors link stations that occupy the same scene position across multiple plotlines.
- Chapter boundaries are drawn as vertical dividers with the chapter name above.
- Click a station to navigate to that scene in the editor.
- **Pan** — click and drag anywhere on the SVG canvas.
- **Zoom** — scroll wheel over the canvas.

## Toolbar Actions

| Button | Action |
|---|---|
| **List** / **Subway Map** | Toggle the view mode |
| **Sync from tags** | Scan all scene metadata and register any new `#tags` as plotlines. Reports how many were added and how many existing plotlines no longer appear in any scene (orphaned). |
| **Add plotline** | Open an inline form to create a plotline manually. Enter a name; the tag is derived as a lowercased, underscore-joined slug (e.g. `main plot` → `#main_plot`). |

## Orphaned Plotlines

A plotline is orphaned when its tag no longer appears in any scene's metadata. Orphaned plotlines remain in the list but are flagged. They can be deleted manually if the tag has been removed from all scenes.

---

**Next:** [[Plot Grid]] — Scene × plotline matrix for beat and note tracking
