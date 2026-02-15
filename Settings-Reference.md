# Settings Reference

All Novalist settings are accessible via **Settings → Novalist**.

## Projects

| Setting | Description | Default |
|---|---|---|
| Active project | Select which project to work on | First project |
| Novalist root folder | Optional subfolder inside the vault where all Novalist folders are placed. Leave empty to use the vault root. | _(empty)_ |
| World Bible folder | Root folder for shared entities across projects | `WorldBible` |
| Focus Peek size | Button that clears saved Focus Peek card dimensions and restores default size on next open | Default card size |
| Auto-reveal Novalist Explorer | Automatically switch the left sidebar to the Novalist Explorer when opening a project file. Disable this to keep another sidebar panel active. | On |

## Folder Structure

These settings define the subfolder names used within each project folder.

| Setting | Description | Default |
|---|---|---|
| Project path | Root vault folder for the novel project | `NovelProject` |
| Character folder | Subfolder name for character files | `Characters` |
| Location folder | Subfolder name for location files | `Locations` |
| Item folder | Subfolder name for item/artifact files | `Items` |
| Lore folder | Subfolder name for lore/encyclopedia files | `Lore` |
| Chapter folder | Subfolder name for chapter files | `Chapters` |
| Image folder | Subfolder name for project images | `Images` |

## Auto Replacements

| Setting | Description | Default |
|---|---|---|
| Language | Auto-replacement language preset for smart quotes | `de-low` (German low-high) |
| Auto-replacements | Editable token → replacement pairs (only in Custom mode) | Language-dependent |

See [[Smart Quotes]] for details on available presets.

## Formatting

| Setting | Description | Default |
|---|---|---|
| Book paragraph spacing | Adds printed-book-style spacing between paragraphs in edit mode | Off |

## Annotations

| Setting | Description | Default |
|---|---|---|
| Enable annotations | Toggle the inline comment/annotation system | On |

See [[Inline Annotations]] for details.

## Writing Goals

| Setting | Description | Default |
|---|---|---|
| Daily word goal | Target number of words to write per day | 1,000 |
| Project word goal | Target total word count for the entire novel | 50,000 |

See [[Statistics Panel]] for details on goal tracking.

## Entity Templates

| Setting | Description | Default |
|---|---|---|
| Character templates | Define which fields, sections, and options new character files include | One built-in `Default` template |
| Location templates | Define which fields, sections, and options new location files include | One built-in `Default` template |
| Item templates | Define which fields, sections, and options new item files include | One built-in `Default` template |
| Lore templates | Define which fields, sections, and options new lore files include | One built-in `Default` template |
| Active character template | Pre-selected template when creating a character | `Default` |
| Active location template | Pre-selected template when creating a location | `Default` |
| Active item template | Pre-selected template when creating an item | `Default` |
| Active lore template | Pre-selected template when creating a lore entry | `Default` |

See [[Entity Templates]] for details on creating and managing templates.

## Appearance

| Setting | Description | Default |
|---|---|---|
| Role colors | Color picker for each character role (Protagonist, Antagonist, etc.) | Auto-discovered from existing characters |
| Gender colors | Color picker for each gender value | Auto-discovered from existing characters |

Role and gender colors appear in the explorer badges, character map nodes, and other UI elements. Colors are auto-discovered as you create characters with new roles or genders. Use **Restore default color** to reset a color to its automatic value.

---

**Next:** [[Commands Reference]] — All command-palette entries
