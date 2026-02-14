# Character Map

The character map is an interactive graph visualization of character relationships. Open it from the toolbar, ribbon, or command palette (**Novalist: Open character map**).

## Visualization

Powered by [Cytoscape.js](https://js.cytoscape.org/), the map renders characters as nodes and relationships as edges.

### Nodes

- **Sized by role** — more prominent story roles get larger nodes.
- **Colored by role** — colors match the role colors configured in Settings.
- **Family clusters** — characters sharing the same surname are grouped into visual clusters.

### Edges

- **Labeled** — each edge shows the relationship role (e.g., "Sibling", "Mentor").
- **Merged** — multiple relationships between the same pair are combined into a single edge with all role labels.
- **Mutual relationships** — when three or more characters share the same relationship (e.g., three siblings), connections are collapsed into a shared hub node to reduce visual clutter.

## Interaction

- **Pan** — click and drag on the background.
- **Zoom** — scroll to zoom in/out.
- **Drag nodes** — click and drag a node to rearrange its position.
- **Click a node** — opens that character's file.
- **Refresh** — click the refresh button to reload the graph with current data.

## Data Sources

The map reads character relationships from all character files in:
- The active project's `Characters/` folder
- The World Bible's `Characters/` folder (if enabled)

---

**Next:** [[Inline Annotations]] — Google Docs-style comment threads
