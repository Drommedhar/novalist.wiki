# Chapter Snapshots

Snapshot a chapter before a major rewrite and compare versions side-by-side.

## Creating a Snapshot

Take a snapshot to preserve the current state of a chapter's content.

- **Command palette** → **Novalist: Snapshot chapter** (requires a chapter file to be active).
- **Explorer** → right-click a chapter → **Snapshot**.

A modal asks for a descriptive name (e.g. "Before restructuring", "Pre-edit backup"). The snapshot is saved to the project's `Snapshots/` folder as a Markdown file with embedded metadata.

## Viewing Snapshots

Open the snapshot list for any chapter to browse, compare, restore, or delete snapshots.

- **Command palette** → **Novalist: View chapter snapshots** (requires a chapter file to be active).
- **Explorer** → right-click a chapter → **View Snapshots**.

The list shows all snapshots for the selected chapter sorted by date, newest first. Each entry displays the snapshot name and creation timestamp.

## Comparing Versions

Click **Compare** on any snapshot to open a side-by-side diff view:

- The **left column** shows the snapshot content.
- The **right column** shows the current chapter content.
- **Added lines** are highlighted in green on the right.
- **Removed lines** are highlighted in red on the left.
- **Unchanged lines** appear on both sides.

A summary bar at the top shows the count of added, removed, and unchanged lines.

## Restoring a Snapshot

Click **Restore** to replace the chapter's current body with the snapshot content. The chapter's frontmatter (name, order, status, act, date) is preserved — only the prose content is replaced.

Restoring does not delete the snapshot, so you can restore the same snapshot multiple times or take a new snapshot before restoring to create a safety net.

## Deleting a Snapshot

Click **Delete** on a snapshot entry in the list view. The snapshot file is moved to trash following Obsidian's file deletion preference.

## Storage

Snapshots are stored as regular Markdown files in a `Snapshots/` folder at the root of your project. Each snapshot file contains frontmatter with the chapter name, snapshot name, and creation timestamp, followed by the chapter content at the time of the snapshot.

You can browse the `Snapshots/` folder directly in Obsidian's file explorer if needed, but managing snapshots through the Novalist UI is recommended.

---

**Next:** [[Plot Board]] — Visual story-mapping with board and table views
