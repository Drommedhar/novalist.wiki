# StoryLine Compatibility

Novalist is fully compatible with [StoryLine](https://github.com/PixeroJan/obsidian-storyline), a dedicated scene-planning and story-structuring plugin for Obsidian. Both plugins can coexist in the same vault, reading and writing the same project files without conflicts. A Novalist project is a valid StoryLine project and vice versa.

## How the Bridge Works

StoryLine's source repository is embedded in Novalist as a **git submodule** at `vendor/storyline`. At build time, a `@storyline/models/*` TypeScript path alias lets Novalist import StoryLine's canonical model types directly:

| StoryLine Type | Purpose |
|---|---|
| `Scene` | Scene data model with status, POV, emotion, intensity, tags, timeline mode |
| `Character` | Character data model with relations, roles, custom fields |
| `StoryLocation` | Location data model with parent/child hierarchy and type |
| `StoryWorld` | Top-level world container with geography, culture, politics, etc. |
| `StoryLineProject` | Project file metadata (acts, chapters, labels, filter presets) |
| `PlotGridData` | Plot grid / board cell data |

Novalist **extends** these types with its own fields (prefixed `novalist_`) rather than duplicating them. For example, `NovalistScene extends Scene` adds `novalist_chapterId`, `novalist_dialogueRatio`, and other analysis metadata. Because the types are inherited, every file Novalist writes uses the exact YAML frontmatter schema StoryLine expects.

A pre-build script (`scripts/sync-storyline.mjs`) pins the submodule to the latest tagged StoryLine release and validates that all expected model files are present, so type compatibility is verified on every build.

## Shared Data Formats

### Scenes

Both plugins store scenes as individual Markdown files with `type: scene` in YAML frontmatter. The frontmatter includes:

- `title`, `act`, `chapter`, `sequence` — structural position
- `pov`, `characters`, `location` — cast and setting
- `status` — one of `idea`, `outlined`, `draft`, `written`, `revised`, `final`
- `emotion`, `intensity`, `conflict`, `tags` — narrative metadata
- `storyDate`, `storyTime` — story timeline
- `timeline_mode`, `timeline_strand` — non-linear narrative support
- `setup_scenes`, `payoff_scenes` — foreshadowing links
- `notes`, `created`, `modified` — housekeeping

Scene body text lives below the frontmatter.

### Characters

Character files use `type: character` frontmatter with:

- `name`, `age`, `role`, `tagline`, `nickname`, `occupation`
- `image` — single portrait path
- `personality`, `internalMotivation`, `externalMotivation`, `strengths`, `flaws`, `fears`
- `relations[]` — rich relationship array with `{category, type, target}` covering 45+ typed relationship fields across family, romantic, professional, social, and other categories
- `custom` — key-value map for physical attributes (eye color, hair color, height, etc.) and user-defined properties

Novalist adds `novalist_chapterOverrides` (per-chapter character state tracking), `novalist_templateId` (entity template binding), and `novalist_images` (multi-image support). StoryLine ignores these fields.

### Locations

Location files use `type: location` frontmatter. Top-level containers use `type: world` to represent full world entities (geography, culture, politics, magic/technology, etc.). The `parent` field establishes a location hierarchy. Both plugins render and navigate this same hierarchy.

### Projects

A project is a `.md` file with `type: storyline` frontmatter containing defined acts, chapters, and labels. The project owns a subfolder tree:

```
MyNovel/
  MyNovel.md             ← project file (type: storyline)
  Scenes/                ← per-scene .md files
  Characters/            ← per-character .md files
  Locations/             ← per-location/world .md files
  Items/                 ← Novalist-only
  Lore/                  ← Novalist-only
  Images/
  System/                ← per-project settings
    plotgrid.json
    board.json
    stats.json
    characters.json
    plotlines.json
    timeline.json
```

### System Folder

Per-project data (plot grid layout, tag colors, aliases, corkboard positions, writing tracker) is stored in JSON files inside a `System/` folder within the project directory. Both plugins use this convention.

## Novalist-Only Extensions

These features exist only in Novalist. StoryLine ignores the corresponding files and frontmatter fields:

| Extension | Details |
|---|---|
| **Items** (`type: item`) | Artifact/object tracking with name, type, origin, description, images, custom properties, and free-form sections |
| **Lore** (`type: lore`) | Encyclopedia entries with name, category, description, images, custom properties, and sections |
| **Chapter overrides** | Per-act/chapter/scene character state snapshots (`novalist_chapterOverrides`) |
| **Entity templates** | Template definitions controlling which fields and sections appear when creating entities (`novalist_templateId`) |
| **Multi-image support** | Multiple named image slots per entity (`novalist_images`) |
| **Inline annotations** | Google Docs-style comment threads on chapter text |
| **Scene analysis metadata** | Dialogue ratio, average sentence length, punctuation intensity (`novalist_dialogueRatio`, etc.) |

All Novalist-only frontmatter fields use the `novalist_` prefix to avoid namespace collisions. StoryLine encounters these fields as unknown YAML keys and preserves them unchanged.

## Migration from Legacy Novalist Format

Older Novalist projects use a different format: one file per chapter (with scenes as `## ` headings), `## CharacterSheet` / `## LocationSheet` blocks, and all project data in `data.json`. A built-in **migration wizard** converts these projects to the StoryLine-compatible format:

1. **Chapters → Scenes** — Each `## ` heading in a chapter file becomes its own scene file in the `Scenes/` folder with full YAML frontmatter. Status values are mapped from the old five-stage pipeline to StoryLine's six-stage pipeline.
2. **Characters** — `## CharacterSheet` key-value blocks are converted to `type: character` YAML frontmatter. Relationship strings are mapped to StoryLine's typed `relations[]` array using a built-in mapping table covering 100+ role labels in English and German.
3. **Locations** — `## LocationSheet` blocks become `type: location` or `type: world` YAML frontmatter. Top-level parent locations are automatically promoted to world entities.
4. **Items & Lore** — Converted to `type: item` / `type: lore` YAML frontmatter.
5. **Project file** — A StoryLine-compatible project `.md` file and `System/` folder are created.

The migration is a one-time operation. A backup snapshot is recommended before running it.

## Practical Coexistence

You can install both Novalist and StoryLine in the same vault simultaneously:

- **Edits in either plugin propagate instantly.** Reorder scenes in StoryLine's board and they appear in the new order in Novalist's explorer. Change a character's role in Novalist's sheet and it updates in StoryLine's character view.
- **StoryLine views work natively.** Board, timeline, storyline (plotlines), character, statistics, and location views all read the same scene and entity files that Novalist creates.
- **No data loss.** StoryLine preserves `novalist_`-prefixed fields it does not recognize, so round-tripping through both plugins is safe.
- **Separate settings.** Each plugin maintains its own `data.json` for plugin-level configuration. Per-project data in `System/` is shared.

### Typical workflow

1. Use Novalist for character sheet management, chapter overrides, AI analysis, inline annotations, and export.
2. Use StoryLine for the corkboard, Kanban board, subway-map plotlines, and timeline views.
3. Both plugins update the same underlying files — switch freely between them.

---

**Next:** [[Settings Reference]] — Complete list of all configurable settings
