# Context Sidebar

The context sidebar is a right-panel view that updates automatically when you open a chapter file. It provides at-a-glance reference information about the characters, locations, items, and lore entries mentioned in the current chapter. Open it from the toolbar, ribbon icon, or command palette (**Novalist: Open context sidebar**).

## How It Works

1. **Open a chapter file** in the editor.
2. The sidebar **scans the chapter text** for mentions of your characters, locations, items, and lore entries.
3. It displays **cards** with key details for each mentioned entity.

## Character Cards

Each detected character shows:

- Role
- Gender
- Age (computed from birthdate if applicable)
- Relationships
- Chapter-specific information (if overrides exist)
- Physical attributes

Character data reflects the **full override cascade**: scene → chapter → act → base data.

## Location Cards

Each detected location shows:
- Type
- Description

## Item Cards

Each detected item/artifact shows:
- Type
- Description

## Lore Cards

Each detected lore entry shows:
- Category
- Description

## Scene Awareness

When your cursor is inside a scene (an `## heading` section), the sidebar:

- Shows the **current scene name**.
- Applies the **most specific matching override** for character data, using the scene-level override if one exists.

## Plot Board Integration

When the plot board has data for the current chapter, the sidebar also shows filled plot board columns inline — giving you context about your planned notes without switching to the plot board.

## Mention Frequency

Below the plot board section, the sidebar displays a **Mention Frequency** heatmap for every character mentioned in the current chapter. Each row shows one character and a grid of colored cells — one per chapter in the project:

- **Filled cells** (accent color) indicate the character is mentioned in that chapter.
- **Empty cells** (border color) indicate the character is absent.
- The **current chapter** cell is outlined for orientation.
- A **warning badge** appears next to the character name when they have been absent for three or more consecutive chapters, helping you spot characters who may have been forgotten.

The graph is read-only and updates whenever you open a different chapter or the vault changes.

## AI Assistant

When the AI Assistant is enabled in settings, the sidebar includes an **AI Assistant** section at the bottom. The entire section is hidden when AI is disabled.

- **Model selector** — an inline dropdown to switch the active LLM model without leaving the sidebar. Lists LM Studio models or Copilot models depending on the selected provider. Changes apply globally.
- **Auto-analyse toggle** — when active, the chapter is re-analysed automatically 5 seconds after each edit (debounced). Unchanged paragraphs reuse cached results for faster incremental analysis.
- **Re-analyse button** — triggers a fresh analysis, clearing all paragraph caches.
- **Finding tabs** — All (with count) / Inconsistencies (with count) / Suggestions (with count).
- **Finding cards** — each card shows a color-coded badge, title, description, blockquote excerpt, and entity info. Actions include **Create** (for suggestions) and **Dismiss**.

Reference findings are not shown as separate cards. Instead, entities discovered by AI references are **merged into the normal entity mention lists**. When **AI-only references** is disabled they appear alongside regex-found mentions; when it is enabled, they become the primary source of mention data.

After analysis completes, findings with excerpts are highlighted inline in the editor. Hover over a highlight to see a peek card with details and actions.

See [[AI Assistant]] for full details on AI analysis features.

## Quick Actions

The sidebar includes an **actions section** with buttons for:

- Add character
- Add location
- Add chapter

This provides convenient access to creation functions while reviewing your chapter context.

---

**Next:** [[Scene Analysis]] — Automatic scene metadata detection
