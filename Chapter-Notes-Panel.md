# Chapter Notes Panel

The chapter notes panel is a fixed-width sidebar that appears on the left side of the CodeMirror editor when you are editing a chapter file. It lets you keep an outline, draft summaries, or any working notes for each chapter and scene directly alongside the text you are writing.

## Overview

The panel automatically detects the headings in the open file:

- **H1 headings** (chapter titles) get a chapter-level note card.
- **H2 headings** (scene titles) each get their own scene-level note card.

Cards scroll in sync with the editor so the relevant notes always appear next to their heading, regardless of how long the chapter is.

Notes are stored in plugin data keyed by the chapter's GUID (from frontmatter), so they survive file renames without data loss.

## Enabling and Toggling

- The panel is enabled by default. Disable it globally in **Settings → Novalist → Enable chapter notes panel**.
- Toggle it on and off for the current session with the **`Toggle chapter notes panel`** command (command palette or toolbar).

## Editing Notes

1. Click any note card body to enter edit mode — a textarea opens with the current note content.
2. Edit the text (supports Markdown).
3. **Save**: press `Ctrl+Enter` (Windows/Linux) or `Cmd+Enter` (macOS), or click **Save**, or click outside the textarea (auto-saves on blur).
4. **Cancel**: press `Escape` or click **Cancel** to discard changes.

Saved notes are rendered as Markdown in read mode.

## Collapsing Cards

Click the chevron button in the card header to collapse or expand a card. This only affects the panel display; the note content is preserved.

## Moving Chapter Content to Notes

The **Move content to notes** button (arrow icon in the chapter card header) — or the command **`Move chapter content to notes`** — extracts prose from the current chapter file into the notes panel:

1. A confirmation modal appears. Check **Create a snapshot before moving** (on by default) to save a [[Chapter Snapshots|snapshot]] of the current file first.
2. Confirm. Novalist reads every heading and collects the prose directly beneath it:
   - Content under the H1 heading goes to the chapter note.
   - Content under each H2 heading goes to the corresponding scene note.
3. The chapter file is rewritten to contain only frontmatter and headings — all prose is moved to notes.

> **This cannot be undone.** Use the snapshot option to preserve the original content.

### Move All Chapters

The command **`Move all chapter content to notes`** runs the same extraction for every chapter in the project in one step. The confirmation modal shows the total chapter count and offers the same snapshot option.

## Data Storage

Chapter notes are stored inside the plugin's `data.json` file, within per-project data. They are not written to the chapter files themselves and do not appear in exported output.

## Tips

- Use the chapter note card for a scene-by-scene summary or beat sheet, and the scene note cards for moment-to-moment reminders while writing that scene.
- Move fully drafted but heavily revised sections into notes to keep the file clean while retaining the original prose for reference.
- Combine with [[Chapter Snapshots]] to version your file before a major restructure and keep the original prose accessible for comparison.

---

**Next:** [[Plot Board]] — Visual story-mapping with board and table views
