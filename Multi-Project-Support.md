# Multi-Project Support

A single Obsidian vault can hold multiple novel projects. Each project has its own folder with independent chapters, characters, locations, and images. Per-project data — plot board, annotations, word-count goals, and relationship pairs — is stored separately and swapped automatically when you switch projects.

## Adding a Project

1. Go to **Settings → Novalist → Projects** and click **Add project**.
2. Enter a project name. Novalist creates the folder structure (`Characters/`, `Locations/`, `Chapters/`, `Images/`) inside the new project folder and switches to it automatically.

You can also add projects from the command palette or the explorer.

## Switching Projects

There are three ways to switch between projects:

- **Settings** — Open Settings → Novalist → Projects and select from the dropdown.
- **Command palette** — Run **Novalist: Switch project**. A modal lists all projects; click one to switch.
- **Project switcher modal** — The switcher shows all registered projects with a single click to activate.

When you switch, Novalist loads the target project's data (annotations, plot board, goals) and re-indexes its files.

## Renaming a Project

Rename from Settings or the command palette (**Novalist: Rename active project**):

- The vault folder is renamed on disk.
- All internal references — including annotation file paths — are updated automatically.

## Deleting a Project

Delete a project from Settings:

- The project entry is removed from Novalist's internal data.
- **The vault folder is left untouched** so no files are lost. You can delete the folder manually if desired.

## Migration

Existing single-project vaults are migrated automatically when Novalist loads — no manual action needed. The existing project becomes the first entry in the projects list.

---

**Next:** [[World Bible]] — Sharing characters, locations, and images across projects
