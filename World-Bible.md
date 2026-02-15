# World Bible

A World Bible is a shared folder whose characters, locations, items, lore, and images are available to **every project** in the vault. It is useful for book series or shared-universe stories where multiple projects reference the same cast and setting.

## Setup

The World Bible is enabled by default with the folder name `WorldBible`.

1. Go to **Settings → Novalist → Projects → World Bible**.
2. Configure the folder path (or leave the default).
3. Click **Initialize World Bible folders** to create the sub-folder structure (`Characters/`, `Locations/`, `Items/`, `Lore/`, `Images/`).

To disable the World Bible, clear the folder path field.

## Adding Entities to the World Bible

When creating a character, location, item, or lore entry, toggle **Add to World Bible** in the creation modal. The entity file is placed in the World Bible folder instead of the current project folder.

## Moving Entities

Right-click any character or location in the explorer to access move options:

- **Move to World Bible** — Relocates the entity from the current project to the shared folder.
- **Move to \<project\>** — Relocates a World Bible entity (or entity from another project) into a specific project.

If an entity with the same name already exists in the target folder, the move is blocked with a notice.

## How It Works

- World Bible entities appear **alongside project entities** in the explorer, sidebar, character map, and focus peek.
- A **WB** badge in the explorer distinguishes shared entities from project-local ones.
- Entity scanning, mention detection, word counting, and file lookups all search both the active project and the World Bible folder.

## Typical Use Cases

- A recurring protagonist who appears across a trilogy — keep them in the World Bible so all three book projects reference the same file.
- Shared locations like a city or world — define them once, use them everywhere.
- A central cast of characters for a series — changes to a World Bible character are reflected in every project.

---

**Next:** [[Project Explorer]] — Navigating chapters, characters, and locations
