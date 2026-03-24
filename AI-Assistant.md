# AI Assistant

Novalist integrates with local and cloud LLMs to provide chapter analysis, scene-stat enrichment, full-manuscript review, and an interactive writing chat. All AI features are opt-in and disabled by default.

> **Disclaimer**: AI output should be reviewed before you accept it. Novalist provides the integration layer, not editorial guarantees.

## Providers

Two LLM backends are supported:

| Provider | Description |
|---|---|
| **LM Studio (local)** | Connects to an [LM Studio](https://lmstudio.ai) server via its OpenAI-compatible API. Configure the server URL, optional API token, and model inside Novalist. |
| **GitHub Copilot** | Uses the Copilot CLI over the Agent Client Protocol (ACP). Requires a GitHub Copilot subscription and the `copilot` CLI installed. |

Select a provider in **Settings → Novalist → AI Assistant → Provider**.

## Visibility

All AI-related UI elements are hidden when the AI Assistant is disabled:

- The **AI** tab in the toolbar is not rendered.
- The **AI Assistant** section in the context sidebar is not rendered.
- The **AI Chat** view is closed automatically.
- AI commands are unavailable until the assistant is enabled and configured.

## Chapter Analysis

Analyse a single chapter for entity references, inconsistencies, suggestions, and optional scene-stat overrides. Run it from the toolbar AI tab, the context sidebar, or the command palette (**Novalist: Analyse chapter with AI**).

### Analysis Modes

| Mode | Behavior |
|---|---|
| **Per paragraph** | Splits the chapter into paragraphs and analyses each one individually. Unchanged paragraphs reuse cached results on re-analysis. |
| **Whole chapter** | Sends the full chapter in a single prompt for maximum narrative context. |

The default mode is **Whole chapter**.

### Finding Types

The AI produces three finding types:

| Type | Description | Editor decoration |
|---|---|---|
| **Reference** | Indirect or contextual entity mentions — pronouns, relationship terms, nicknames, titles | Solid underline |
| **Inconsistency** | Contradictions between chapter text and entity data | Wavy red underline |
| **Suggestion** | Unregistered entities that could be added to the project | Dashed green underline |

Settings let you enable or disable:

- **Check references**
- **Check inconsistencies**
- **Check suggestions**
- **Detect scene stats**
- **AI-only references** — disables the built-in regex mention scanner and relies on AI for all entity reference detection

### Analysis Modal

The single-chapter analysis modal includes:

- A **tab bar** for All / References / Inconsistencies / Suggestions
- A **progress indicator** during analysis
- **Finding cards** with badge, title, description, excerpt, and entity info
- **Actions** such as **Insert wikilink**, **Create**, and **Dismiss**

### Scene Stats Detection

When **Detect scene stats** is enabled, the AI can determine:

- POV
- Emotion
- Intensity
- Conflict

These values are stored as AI overrides for the scene and appear alongside the built-in heuristic scene analysis.

### Editor Highlights

After analysis completes, findings with matched excerpts are highlighted inline in the editor. Hover a highlight to open a detail card with the same actions available in the modal.

## Story Review

**Story Review** analyses chapters sequentially. Open it from the toolbar AI tab or the command palette (**Novalist: Analyse full story with AI**).

- References are skipped for performance
- A progress bar shows chapter count, percentage, and ETA
- Results are grouped by chapter
- The run can be cancelled mid-analysis

## Consistency Check

**Consistency Check** is a separate full-manuscript review available from the toolbar's **AI: Consistency Check** button.

- Sends all chapters in a single cross-story request
- Includes cached chapter-analysis findings as extra context
- Stores the last result per project and restores it when reopened
- Focuses on cross-chapter inconsistencies and missing entities

## AI Chat

The AI Chat sidebar is an interactive workspace for discussing your novel with the model. Open it from the toolbar AI tab or the command palette (**Novalist: Open AI chat**).

### Model Selector

The chat header includes an inline **Model** dropdown:

- **LM Studio** — lists models currently available from the configured LM Studio server
- **GitHub Copilot** — lists available Copilot models plus a **(default)** option

Changing the model here updates the global AI setting immediately.

### Context Awareness

The AI chat automatically receives:

- All character, location, item, and lore data
- Act, chapter, and scene override state for the active chapter
- The full text of the active chapter, with line numbers for precise edits

A status bar shows which chapter is currently providing context.

### Streaming, Thinking, and Editing

- Responses stream token by token
- Models that emit reasoning text show it in a collapsible **Thinking** section
- The AI can propose structured edits to the active chapter file, and accepted edits are applied automatically

### Session Management

- Conversation history is persisted in local storage across view opens and restarts
- **Clear chat** resets the conversation and clears the server-side session when supported
- **Stop** cancels an in-flight generation

## Context Sidebar Integration

The context sidebar includes an **AI Assistant** section when AI is enabled:

- **Model selector** — identical to the AI Chat selector
- **Auto-analyse toggle** — re-runs analysis 5 seconds after edits
- **Re-analyse button** — triggers a fresh analysis manually
- **Finding tabs** — All / Inconsistencies / Suggestions
- **Finding cards** — same actions as the analysis modal

Reference findings are merged into the sidebar's entity mention lists rather than shown as separate cards.

## LM Studio Setup

1. Start an LM Studio server with a model available.
2. In Novalist settings, enable the AI Assistant and set the provider to **LM Studio (local)**.
3. Set the **LM Studio server URL** if needed. The default is `http://localhost:1234`.
4. Optionally enter an **API token** for authenticated servers.
5. Click **Verify**, refresh the model list, and select the model you want to use.

The settings panel also exposes **Load model** and **Unload model** buttons plus generation controls such as temperature, context length, top-p, min-p, frequency penalty, and repeat-last-n.

## GitHub Copilot Setup

1. Install the [Copilot CLI](https://docs.github.com/en/copilot/managing-copilot/configure-personal-settings/using-github-copilot-in-the-command-line) and authenticate.
2. In Novalist settings, enable the AI Assistant and set the provider to **GitHub Copilot**.
3. Optionally set a custom path to the `copilot` executable.
4. Optionally choose a specific Copilot model, or leave it on **(default)**.

The settings panel includes **Verify** and **Refresh** controls for Copilot availability and model discovery.

---

**Next:** [[Export]] — Exporting to EPUB, DOCX, PDF, and Markdown
