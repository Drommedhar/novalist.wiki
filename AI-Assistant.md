# AI Assistant

Novalist integrates with local and cloud LLMs to provide chapter analysis, entity detection, consistency checking, and an interactive writing chat. All AI features are opt-in and disabled by default.

> **Disclaimer**: While Novalist provides a bridge to LLMs, it neither condones nor condemns the use of AI in writing. Any changes made by AI must be reviewed and checked. Novalist is not responsible for anything that happens as a result of using this feature.

## Providers

Three LLM backends are supported:

| Provider | Description |
|---|---|
| **Ollama (local)** | Connects to a local [Ollama](https://ollama.com) server via HTTP. Models run entirely on your machine. |
| **GitHub Copilot** | Uses the Copilot CLI over the Agent Client Protocol (ACP). Requires a GitHub Copilot subscription and the `copilot` CLI installed. |
| **llama.cpp (local)** | Connects to a local [llama.cpp](https://github.com/ggml-org/llama.cpp) server via its OpenAI-compatible HTTP API. Models run entirely on your machine. |

Select a provider in **Settings → Novalist → AI Assistant → Provider**.

## Visibility

All AI-related UI elements are **hidden when the AI Assistant is disabled** in settings:

- The **AI tab** in the toolbar is not rendered.
- The **AI Assistant section** in the context sidebar is not rendered.
- The **AI Chat** view is automatically closed if it was open.
- The **AI commands** (Analyse chapter, Analyse full story, Open AI chat) are removed from the command palette.

Toggling AI back on restores all elements.

## Chapter Analysis

Analyse a single chapter for entity references, inconsistencies, and suggestions. Run it from the toolbar AI tab, the context sidebar, or the command palette (**Novalist: Analyse chapter with AI**).

### Analysis Modes

| Mode | Behavior |
|---|---|
| **Per paragraph** | Splits the chapter into paragraphs and analyses each one individually. Supports incremental caching — unchanged paragraphs reuse previous results on re-analysis. |
| **Whole chapter** | Sends the entire chapter text as a single prompt. No caching. |

Set the mode in **Settings → Novalist → AI Assistant → Analysis mode**.

### Finding Types

The AI produces three types of findings:

| Type | Description | Editor decoration |
|---|---|---|
| **Reference** | Indirect entity mentions — pronouns, relationship terms, nicknames, titles | Solid underline |
| **Inconsistency** | Contradictions between the chapter text and entity data | Wavy red underline |
| **Suggestion** | Unregistered entities that could be added to your project | Dashed green underline |

Each finding type can be individually enabled or disabled in settings.

### Analysis Modal

The single-chapter analysis modal shows:

- A **tab bar** to filter by finding type (All / References / Inconsistencies / Suggestions).
- A **progress indicator** with progress bar and count during analysis.
- **Finding cards** with a color-coded badge, title, description, excerpt quote, and entity info.
- **Actions per finding**:
  - **Insert wikilink** (reference findings) — wraps the first unlinked mention in `[[…]]`.
  - **Create** (suggestion findings) — opens the matching entity creation modal with name and description pre-filled.
  - **Dismiss** — removes the finding from the list.

### Scene Stats Detection

When analysing a scene (a `## heading` block inside a chapter), the AI can also determine scene-level metadata:

- **POV** — the point-of-view character for the scene.
- **Emotion** — the dominant emotional tone (one of the 15 predefined emotions; see [[Scene Analysis]]).
- **Intensity** — narrative intensity from −10 to +10.
- **Conflict** — a short description of the central conflict or tension.

Detected values are saved as **AI overrides** and appear in the [[Scene Analysis]] panel with an **(ai)** source badge. They sit between manual overrides and auto-detected values in priority:

1. **Manual** — always wins if set.
2. **AI** — used when no manual override exists.
3. **Auto** — fallback heuristic detection.

Resetting a field clears both the manual and AI overrides, reverting to auto-detection.

This check can be toggled independently via **Settings → Novalist → AI Assistant → Check scene stats**.

### Editor Highlights

After analysis completes, findings with excerpts are matched to positions in the editor and highlighted inline:

- **Hover** over a highlighted range to see a peek card with the finding details.
- The peek card includes the same action buttons (Create, Dismiss) as the modal.
- Highlights update automatically when the document changes.

## Full Story Analysis

Analyse every chapter in sequence. Open it from the toolbar AI tab or the command palette (**Novalist: Analyse full story with AI**).

- Only **inconsistencies** and **suggestions** are checked (references are skipped for performance).
- A **progress bar** shows overall progress with chapter count, percentage, and ETA.
- A **Cancel** button lets you abort mid-analysis.
- Results are grouped by chapter with a summary line showing total inconsistency and suggestion counts.

## AI Chat

An interactive chat sidebar for discussing your novel with the AI. Open it from the toolbar AI tab or the command palette (**Novalist: Open AI chat**).

### Model Selector

The chat header includes an inline **Model** dropdown that mirrors the model setting from the settings page. You can switch models on the fly without leaving the chat:

- **Ollama** — the dropdown lists all models available on the local Ollama server.
- **GitHub Copilot** — the dropdown lists available Copilot models, plus a **(default)** option.
- **llama.cpp** — shows the configured model name. Change it in settings since the server does not expose a model list.

Changing the model here updates the global setting immediately, so the sidebar AI section and analysis commands also use the new model.

### Context Awareness

The AI chat automatically has access to:

- **All entity data** — characters, locations, items, and lore entries with their full details, relationships, and custom properties.
- **Override cascade** — entity data reflects act, chapter, and scene overrides for the currently open chapter.
- **Chapter text** — the full text of the active chapter, with line numbers for precise editing.

A status bar shows which chapter is providing context. The context updates when you switch files.

### Streaming & Thinking

- Responses are **streamed** token-by-token as the AI generates them.
- Models that support chain-of-thought reasoning show a **collapsible "Thinking" section** above the response with the model's reasoning process.

### File Editing

The AI can propose direct edits to your chapter text. When the AI suggests changes, they are automatically applied to the file and an "[edits applied]" badge appears in the chat. Edits use a line-range replacement system that references the line numbers shown in the AI's context.

### Session Management

- Conversation history is **persisted** across view opens and Obsidian restarts.
- Click **Clear chat** to reset the conversation and start fresh. This also clears server-side history when using Copilot.
- Use the **Stop** button to cancel an in-flight generation.

### Empty State

When no messages exist, the chat shows a prompt explaining that the AI has access to all your entities and the current chapter.

## Context Sidebar Integration

The context sidebar includes an **AI Assistant** section at the bottom when AI is enabled:

- **Model selector** — a dropdown identical to the one in AI Chat, letting you switch models without opening settings.
- **Auto-analyse toggle** — when active, the chapter is re-analysed automatically 5 seconds after each edit (debounced).
- **Re-analyse button** — triggers a fresh analysis manually.
- **Finding tabs** — All (with count) / Inconsistencies (with count) / Suggestions (with count).
- **Finding cards** — same as the analysis modal, with Create and Dismiss actions.

Reference findings from AI analysis are **merged into the sidebar's entity mention lists** rather than shown as separate cards. Characters, locations, items, and lore entries discovered by the AI appear alongside regex-found mentions.

## Ollama Setup

1. Install [Ollama](https://ollama.com) and pull a model (e.g., `ollama pull llama3`).
2. Start the Ollama server (it runs on `http://127.0.0.1:11434` by default).
3. In Novalist settings, enable the AI Assistant, set the provider to **Ollama (local)**, and select your model from the dropdown.
4. Optionally enable **Auto-manage model** to have Novalist load and unload the model automatically.

The settings panel shows a live **server status** indicator (Online / Offline) and provides **Load model** / **Unload model** buttons for manual GPU memory management.

## GitHub Copilot Setup

1. Install the [Copilot CLI](https://docs.github.com/en/copilot/managing-copilot/configure-personal-settings/using-github-copilot-in-the-command-line) and authenticate.
2. In Novalist settings, enable the AI Assistant and set the provider to **GitHub Copilot**.
3. Optionally specify a custom path to the `copilot` executable if it is not on your system PATH.
4. Optionally select a specific model from the dropdown, or leave it as **(default)**.

The settings panel includes a **Verify** button to check that the Copilot CLI is accessible, and a **Copilot status** indicator showing whether it is ready.

## llama.cpp Setup

1. Download and build [llama.cpp](https://github.com/ggml-org/llama.cpp), or grab a pre-built release.
2. In Novalist settings, enable the AI Assistant and set the provider to **llama.cpp (local)**.
3. Set the **Base URL** to your server address (default `http://127.0.0.1:8080`).
4. Set the **Executable path** to the `llama-server` binary (e.g. `C:\llama.cpp\build\bin\llama-server.exe`).
5. Enter **Server arguments** — at minimum `-m /path/to/model.gguf`. The `--host` and `--port` flags are derived from the base URL automatically, so you don't need to include them unless you want to override them. Other flags like `--ctx-size`, `--gpu-layers`, etc. can be added here.
6. Optionally enable **Auto-start server** to have Novalist launch the server automatically on plugin load and shut it down on close.
7. Optionally enter a **Model name** if the server hosts multiple models or you want to target a specific one. This is a free-text field since the server does not expose a model list.

The settings panel shows a **server status** indicator (Online / Offline), **Start server** / **Stop server** buttons for manual process management, and a **Verify** button that checks the server's `/health` endpoint.

---

**Next:** [[Export]] — Exporting to EPUB, DOCX, and Markdown
