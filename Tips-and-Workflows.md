# Tips and Workflows

Practical advice for getting the most out of Novalist.

## Setting Up a New Novel

1. Run the **Startup Wizard** (or re-run it from the command palette).
2. Choose your dialogue language for smart quotes.
3. Create your main characters first — even minimal entries (name + role) are useful because the sidebar and focus peek will pick them up.
4. Add a few locations to flesh out your world.
5. Create your first chapter and start writing.

## Organizing a Series

For a book series with recurring characters and locations:

1. Enable the **World Bible** (Settings → Projects → World Bible).
2. Click **Initialize World Bible folders** to create the shared folder structure.
3. Place shared characters and locations in the World Bible using the **Add to World Bible** toggle during creation.
4. Create a separate project for each book.
5. Each book project automatically sees all World Bible entities in the explorer, sidebar, and character map.

## Using Chapter Overrides Effectively

Character overrides are powerful for tracking character evolution:

- **Act-level overrides** — use for broad changes that span multiple chapters (e.g., a character's allegiance shifts in Act 2).
- **Chapter-level overrides** — use for specific events (e.g., a character gets injured in Chapter 7).
- **Scene-level overrides** — use for precise moments (e.g., a character's appearance changes mid-chapter during a transformation scene).

The cascade (scene → chapter → act → base) means you only need to override the fields that actually change.

## Plot Board Workflows

### Outlining

1. Start in **Board view** with acts as swim lanes.
2. Add note columns like "Conflict", "Resolution", "Emotional Arc".
3. Create chapters as cards and fill in notes.
4. Use **labels** to tag subplots (e.g., "Romance", "Mystery", "Character Arc").
5. Use **colors** to visually group related chapters.

### During Writing

1. Switch to **Table view** for a spreadsheet-like overview.
2. Track scenes within each chapter as sub-rows.
3. The **Context Sidebar** shows your plot board notes inline when you open a chapter, so your planning is always visible.

## Daily Writing Practice

1. Set a **daily word goal** in Settings (e.g., 1,000 words).
2. The statistics panel shows your daily progress as a percentage.
3. Novalist tracks your history for the last 30 days.
4. Set a **project word goal** to see overall progress toward your manuscript target.

## Using Templates for Different Character Types

Create templates for recurring character patterns:

- **Main character template** — all fields, all sections, chapter overrides enabled.
- **Minor character template** — only Name, Gender, Role, and a "Notes" section. No images, no overrides.
- **Fantasy character template** — standard fields plus custom properties like "Species" (Enum), "Magic Level" (Integer), "Date of Ascension" (Timespan).

Set the most-used template as **active** so it is pre-selected in the creation modal.

## Keyboard-Centric Workflow

Minimize mouse usage:

1. `Ctrl/Cmd+P` → type "Novalist" to see all commands.
2. Use "Add new character", "Add new chapter", "Switch project", etc. directly from the palette.
3. Smart quotes work automatically — just type `'` and Novalist handles the rest.
4. `Ctrl/Cmd+Enter` in plot board table cells to commit edits.

## Annotations for Self-Editing

Use inline annotations as a self-editing tool:

1. Write your first draft freely.
2. On a second pass, select passages and add comments like "Tighten this dialogue", "Research needed", "Foreshadowing for Ch. 12".
3. Address comments systematically and **resolve** them as you go.
4. Resolved threads are dimmed but preserved, giving you a history of your editing process.

## Snapshotting Before Rewrites

Use chapter snapshots as a safety net when making large changes:

1. Open the chapter you are about to rewrite.
2. Run **Novalist: Snapshot chapter** or right-click the chapter in the explorer → **Snapshot**.
3. Give it a descriptive name like "Before restructuring" or "Pre-edit v2".
4. Make your edits freely.
5. If you want to review what changed, open **View Snapshots**, select the snapshot, and click **Compare** to see a side-by-side diff.
6. If only a few lines need reverting, click individual diff rows to cherry-pick specific line changes instead of restoring everything.
7. If the rewrite did not work out entirely, click **Restore** to revert the full chapter to the snapshot content.

## Working with Dates and Timespans

If your story has a timeline:

1. Set **dates on chapters** (right-click → Edit chapter → Date field).
2. Set **dates on scenes** for more precision.
3. Use the **Birthdate age mode** on character templates — characters' ages are computed automatically relative to the chapter or scene date.
4. Use **Timespan custom properties** to track time-dependent attributes (e.g., "Days since imprisonment", "Years of training").

## Entity Linkification

In Obsidian's **reading/preview mode**, character and location names are automatically rendered as styled, clickable links. The entity index updates as your vault changes. This makes your manuscript interactive when reviewing it in preview mode.

## AI-Assisted Writing Workflows

### Setting Up AI Analysis

1. Enable the AI Assistant in **Settings → Novalist → AI Assistant**.
2. Choose your provider:
   - **Ollama**: install [Ollama](https://ollama.com), pull a model (`ollama pull llama3`), and select it in the model dropdown.
   - **GitHub Copilot**: install the Copilot CLI and verify it in settings.
   - **llama.cpp**: start the llama.cpp server with a model loaded and set the base URL in settings.
3. Open a chapter and click the **AI Analyse** button in the toolbar, or use the **Re-analyse** button in the context sidebar.

### Catching Inconsistencies Early

1. Enable **Auto-analyse** in the context sidebar's AI section.
2. As you write, the AI re-analyses the chapter 5 seconds after each edit.
3. Inconsistencies appear as **wavy red underlines** in the editor — hover to see details.
4. Fix the issue in your text or update the entity data, then dismiss the finding.

### Switching Models on the Fly

Both the AI Chat header and the Context Sidebar's AI section include a **Model** dropdown. Use it to switch between models without opening settings — for example, use a small fast model for routine analysis and a larger model for brainstorming in chat. The selection is saved globally and applies everywhere.

### Using AI Chat for Brainstorming

1. Open the AI Chat from the toolbar or command palette.
2. The AI automatically has context about all your characters, locations, items, lore, and the current chapter.
3. Ask for plot suggestions, dialogue ideas, or character development advice.
4. The AI can propose direct edits to your chapter — changes are applied automatically.
5. Use **Clear chat** to start a new conversation thread.

### Full Story Review

1. Run **Analyse full story with AI** from the toolbar or command palette.
2. The AI checks every chapter for inconsistencies and unregistered entity suggestions.
3. Review findings grouped by chapter in the results modal.
4. Click **Create** on suggestion findings to add missing entities directly from the results.

### Discovering Unlinked References

After analysis, reference findings identify places where characters are mentioned indirectly (e.g., "his wife", "the old man", "Captain"). Click **Insert wikilink** to convert these into proper `[[Character Name]]` links, improving your manuscript's cross-referencing.

## Using Novalist and StoryLine Together

Novalist and [StoryLine](https://github.com/PixeroJan/obsidian-storyline) share the same data format. With both plugins installed:

1. Use **Novalist** for character sheet management, chapter overrides, entity templates, AI analysis, inline annotations, items, lore, and export.
2. Use **StoryLine** for the corkboard, Kanban board, subway-map plotlines, and timeline views.
3. Edits in either plugin update the same underlying files — switch freely between them.

StoryLine preserves all `novalist_`-prefixed frontmatter fields it does not recognize, so round-tripping is safe. See [[StoryLine Compatibility]] for full details on shared formats and Novalist-only extensions.

## Finding Entities by Property

Use the **property filter** in the Characters or Locations tab of the Explorer to search across all entity files:

- Type `Eye Color: Blue` to list all characters with blue eyes.
- Type `Role: Protagonist` to find protagonists.
- Type `Type: Tavern` in the Locations tab to find taverns.
- Type just the key (e.g. `Build`) to list all entities that have that property set, regardless of value.

The filter matches built-in fields (name, gender, role, eye color, etc.) and any custom properties defined through templates.

## Spotting Absent Characters

Open any chapter and look at the **Mention Frequency** section in the Context Sidebar. Each character mentioned in the current chapter is shown with a heatmap row across all chapters. A warning badge appears when a character has been absent for three or more consecutive chapters, helping you identify potential continuity issues.

## Automatic Image Organization

When you paste or drop an image into a project file, Novalist automatically moves it to your configured `Images/` folder. It handles name collisions and preserves link integrity, keeping your project folder tidy.

---

**Back to:** [[Home]]
