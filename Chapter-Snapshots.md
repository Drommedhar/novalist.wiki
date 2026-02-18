# Chapter Snapshots

Snapshot a chapter before a major rewrite and compare versions side-by-side. Every chapter can have an unlimited number of snapshots; each one captures the full prose content at a point in time.

## Creating a Snapshot

Take a snapshot to preserve the current state of a chapter's content.

- **Command palette** → **Novalist: Snapshot chapter** (requires a chapter file to be active).
- **Explorer** → right-click a chapter → **Snapshot**.
- **Snapshot list modal** → click the **New Snapshot** button at the bottom.

A modal asks for a descriptive name (e.g. "Before restructuring", "Pre-edit backup"). The snapshot is saved to the project's `Snapshots/` folder as a Markdown file with embedded metadata.

## Viewing Snapshots

Open the snapshot list for any chapter to browse, compare, restore, or delete snapshots.

- **Command palette** → **Novalist: View chapter snapshots** (requires a chapter file to be active).
- **Explorer** → right-click a chapter → **View Snapshots**.

The list shows all snapshots for the selected chapter sorted by date, newest first. Each entry displays the snapshot name and creation timestamp. Three actions are available for each snapshot: **Compare**, **Restore**, and **Delete**.

## Comparing Versions

Click **Compare** on any snapshot to open a side-by-side diff view:

- The **left column** shows the snapshot content.
- The **right column** shows the current chapter content.
- **Added lines** are highlighted in green on the right.
- **Removed lines** are highlighted in red on the left.
- **Modified lines** show word-level highlights so you can see exactly what changed within a line.
- **Unchanged lines** appear on both sides.

A summary bar at the top shows the count of added, removed, modified, and unchanged lines.

### Line-Level Restore

Click any highlighted diff row to apply that single change to the current chapter without restoring the entire snapshot. This lets you cherry-pick individual lines from an older version. The diff re-renders automatically after each line change so the view stays up to date.

## Restoring a Snapshot

Click **Restore** to replace the chapter's current body with the snapshot content. The chapter's frontmatter (name, order, status, act, date) is preserved — only the prose content is replaced.

Restoring does not delete the snapshot, so you can restore the same snapshot multiple times or take a new snapshot before restoring to create a safety net.

## Deleting a Snapshot

Click **Delete** on a snapshot entry in the list view. The snapshot file is moved to trash following Obsidian's file deletion preference.

## Chapter Renames

Snapshots are linked to chapters by an internal identifier (GUID). When you rename a chapter, all of its snapshots are updated automatically so they continue to appear in the correct snapshot list.

## Storage

Snapshots are stored as regular Markdown files in a `Snapshots/` folder at the root of your project. Each file is named `<Chapter> - <Snapshot Name> (YYYY-MM-DD HH-MM).md` and contains frontmatter with the chapter GUID, chapter name, snapshot name, and creation timestamp, followed by the chapter content at the time of the snapshot.

You can browse the `Snapshots/` folder directly in Obsidian's file explorer if needed, but managing snapshots through the Novalist UI is recommended.

---

**Next:** [[Plot Board]] — Visual story-mapping with board and table views
