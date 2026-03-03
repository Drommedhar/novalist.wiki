# Export

Export selected chapters to **EPUB**, **DOCX**, **PDF**, or **Markdown** format. Open the export view from the toolbar, ribbon, or command palette (**Novalist: Export novel**).

## Export Options

| Option | Description |
|---|---|
| Title | Novel title (appears on title page if included) |
| Author | Author name |
| Format | EPUB (e-book), DOCX (Word), PDF, or Markdown |
| Include title page | Whether to generate a title page at the beginning |
| Standard Manuscript Format | (DOCX / PDF only) Apply SMF formatting — see below |

## Standard Manuscript Format (SMF)

When exporting to DOCX or PDF, enable the **Standard Manuscript Format** toggle to produce output that follows the conventions expected by literary agents and publishers:

- **Font** — 12 pt Courier / Courier New (monospaced).
- **Line spacing** — double-spaced throughout.
- **Margins** — 1 inch on all sides.
- **Page header** — right-aligned running header: `Surname / TITLE / page number`.
- **Title page** — author name top-left, title and byline centered vertically. No decorative formatting.
- **Chapter headings** — centered, uppercase, no bold.

The SMF preset does not affect EPUB or Markdown exports.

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
4. **Scene headings become breaks** — `## heading` sections within chapters are converted to scene-break separators (`* * *`).

## Output Formats

### EPUB

An industry-standard e-book file. Compatible with e-readers, Calibre, Apple Books, and most e-book applications. Each chapter becomes a separate section in the EPUB spine.

### DOCX

A Microsoft Word document. Each chapter starts on a new page. With SMF enabled, the document uses Courier New, double spacing, and proper page headers.

### PDF

A self-contained PDF generated via pdf-lib. Includes proper pagination, chapter headings, scene breaks, and inline bold/italic. With SMF enabled, the output uses Courier, double spacing, 1-inch margins, and running page headers — ready for print submission.

### Markdown

A single Markdown file containing all selected chapters concatenated in order, separated by headings.

---

**Next:** [[StoryLine Compatibility]] — Interoperability with the StoryLine plugin
