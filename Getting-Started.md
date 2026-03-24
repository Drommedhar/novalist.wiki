# Getting Started

## Installation

Install Novalist from the Obsidian Community Plugins browser:

1. Open **Settings → Community plugins → Browse**.
2. Search for **Novalist**.
3. Click **Install**, then **Enable**.

Alternatively, download the latest release from [GitHub](https://github.com/Drommedhar/novalist/releases) and place the `novalist` folder in your vault's `.obsidian/plugins/` directory.

## Startup Wizard

On first launch, Novalist opens a **Startup Wizard** that walks you through initial setup:

1. **Welcome screen** — introduces the four pillars: Characters, Locations, Chapters, and Smart Quotes.
2. **Setup screen** — configure a **project folder name** (defaults to `NovelProject`) and choose your preferred **dialogue language** for smart-quote auto-replacement.
3. **Confirmation screen** — Novalist creates the folder structure and you are ready to write.

The wizard creates six subfolders inside your project folder:

| Folder | Purpose |
|---|---|
| `Characters/` | Character files |
| `Locations/` | Location files |
| `Items/` | Item and artifact files |
| `Lore/` | Lore and encyclopedia files |
| `Chapters/` | Chapter files |
| `Images/` | Project images |

## Re-Running the Wizard

You can recreate the folder structure at any time:

- Open the command palette (`Ctrl/Cmd+P`) and run **Novalist: Initialize novel project structure**.

## First Steps After Setup

1. **Create a character** — Use the toolbar's **Add Character** button, the command palette, or the explorer's context menu.
2. **Create a location** — Same options as characters.
3. **Create a chapter** — The chapter appears in the `Chapters/` folder with frontmatter for ordering and status.
4. **Start writing** — Open the chapter file and write. Smart quotes replace typed characters automatically based on your language setting.
5. **Explore the sidebar** — Open a chapter and use the toolbar's **Sidebar** button. It scans your text for character, location, item, and lore mentions and shows reference cards.

## Novalist Root Folder

By default, Novalist places project folders and the World Bible directly in the vault root. If you prefer to keep them inside a subfolder (e.g., `Writing/`), set the **Novalist root folder** in Settings. All project paths and the World Bible path are resolved relative to this root.

---

**Next:** [[Multi-Project Support]] — Managing multiple novel projects in a single vault
