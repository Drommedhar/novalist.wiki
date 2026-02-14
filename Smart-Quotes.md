# Smart Quotes

Novalist replaces typed characters with language-appropriate typographic equivalents as you write. This ensures your manuscript uses proper quotation marks and punctuation without manual effort.

## Language Presets

Eleven built-in presets plus a fully customizable mode:

| Preset | Opening Quote | Closing Quote |
|---|---|---|
| German (guillemets) | » | « |
| German (low-high) | „ | " |
| English (curly) | " | " |
| French (guillemets) | «  | » (with non-breaking spaces) |
| Spanish (guillemets) | « | » |
| Italian (guillemets) | « | » |
| Portuguese (guillemets) | « | » |
| Russian (guillemets) | « | » |
| Polish (low-high) | „ | " |
| Czech (low-high) | „ | " |
| Slovak (low-high) | „ | " |
| Custom | User-defined | User-defined |

## Common Replacements

Every preset includes these universal replacements:

| You type | Replaced with |
|---|---|
| `--` | — (em dash) |
| `...` | … (ellipsis) |

## Configuration

1. Go to **Settings → Novalist → Auto replacements**.
2. Select a **Language** preset, or choose **Custom** to define your own pairs.
3. In Custom mode, you can add, edit, and remove replacement pairs with four fields:
   - **Start token** — the typed character(s) to match at the start of a quote
   - **End token** — the typed character(s) to match at the end of a quote
   - **Start replacement** — what to insert for the start token
   - **End replacement** — what to insert for the end token

## Smart Behavior

- **Frontmatter-aware** — replacements do not trigger inside YAML frontmatter blocks.
- **Auto-paired quote handling** — works correctly with Obsidian's automatic quote pairing (when you type `'`, Obsidian inserts `''` and Novalist replaces both appropriately).
- Replacements happen in real-time as you type, with no post-processing step.

---

**Next:** [[Toolbar]] — One-click access to all major actions
