# Export

Export selected chapters to **EPUB**, **DOCX**, or **Markdown** format. Open the export view from the toolbar, ribbon, or command palette (**Novalist: Export novel**).

## Export Options

| Option | Description |
|---|---|
| Title | Novel title (appears on title page if included) |
| Author | Author name |
| Format | EPUB (e-book), DOCX (Word), or Markdown |
| Include title page | Whether to generate a title page at the beginning |

## Selecting Chapters

The export view lists all chapters in order. You can:

- **Check individual chapters** to include them.
- **Select All** — include every chapter.
- **Select None** — deselect all chapters.

A counter shows how many chapters are selected (e.g., "Selected: 5 chapter(s)").

## Export Processing

During export, Novalist processes each chapter:

1. **Frontmatter is stripped** — YAML frontmatter blocks are removed from the output.
2. **Wikilinks are converted** — `[[Character Name]]` links become plain text ("Character Name").
3. **Chapters are sorted** — Exported in the order defined by the `order` frontmatter field.
4. **Scene headings are preserved** — `## heading` sections within chapters are rendered as sub-headings in the output.

## Output Formats

### EPUB

An industry-standard e-book file. Compatible with e-readers, Calibre, Apple Books, and most e-book applications. Each chapter becomes a separate section in the EPUB spine.

### DOCX

A Microsoft Word document. Each chapter starts on a new section. Scene headings are rendered as Heading 2. Suitable for submission to agents, editors, or publishers.

### Markdown

A single Markdown file containing all selected chapters concatenated in order, separated by headings.

---

**Next:** [[Settings Reference]] — Complete list of all configurable settings
