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
| Auto-assign family groups | Button that scans relationship labels for family terms (EN/DE) and auto-populates the group field for characters with no group set. See [[Characters]] for details. | — |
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
| Enable chapter notes panel | Show a notes/outline panel on the left side of the editor for chapter files. See [[Chapter Notes Panel]]. | On |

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

## AI Assistant

| Setting | Description | Default |
|---|---|---|
| Enable AI Assistant | Master toggle for all AI features | Off |
| Provider | LLM backend — `Ollama (local)`, `GitHub Copilot`, or `llama.cpp (local)` | `Ollama (local)` |
| Analysis mode | `Per paragraph` (incremental caching) or `Whole chapter` (single prompt) | `Per paragraph` |

### Ollama Settings

| Setting | Description | Default |
|---|---|---|
| Server URL | Ollama API server address | `http://127.0.0.1:11434` |
| Model | Model to use for analysis and chat (auto-populated from server) | _(none)_ |
| Auto-manage model | Automatically load/unload the model when Novalist starts and stops | On |

### GitHub Copilot Settings

| Setting | Description | Default |
|---|---|---|
| Copilot CLI path | Path to the `copilot` executable | `copilot` |
| Copilot model | Model to use (leave empty for default) | _(default)_ |

### llama.cpp Settings

| Setting | Description | Default |
|---|---|---|
| Base URL | llama.cpp server address | `http://127.0.0.1:8080` |
| Executable path | Path to the llama.cpp server binary | _(empty)_ |
| Server arguments | Command-line arguments for the server (e.g. `-m /path/to/model.gguf --ctx-size 4096`). `--host` and `--port` are derived from the base URL automatically. | _(empty)_ |
| Auto-start server | Start the server on plugin load and stop it on close | Off |
| Model | Model name to request (free-text; leave empty to use the server's loaded model) | _(empty)_ |

### Analysis Checks

| Setting | Description | Default |
|---|---|---|
| Check references | Detect indirect entity mentions (pronouns, nicknames, relationship terms) | On |
| Check inconsistencies | Detect contradictions between text and entity data | On |
| Check suggestions | Detect unregistered entities that could be added | On |
| Check scene stats | Detect scene-level metadata (POV, Emotion, Intensity, Conflict) and save as AI overrides | On |

See [[AI Assistant]] for details on setting up each provider.

---

**Next:** [[Commands Reference]] — All command-palette entries
