# Scene Analysis

Novalist automatically derives metadata for every scene without requiring any data entry. As you open a chapter file the plugin scans each scene's prose and computes a set of values. Results are cached by a SHA-256 hash of the scene text and recomputed only when the content changes.

## Detected Values

### POV Character

The most-likely point-of-view character, detected by comparing the density of first-person pronouns against named character mentions. If first-person pronouns dominate, the POV is flagged as _first-person narrator_. Otherwise the most-frequently-mentioned character is returned.

The source badge next to the value shows **Auto** (computed), **AI** (determined by the AI Assistant), or **Manual** (overridden by you). See [[AI Assistant#Scene Stats Detection]] for how AI-detected values work.

### Emotion

A single emotional tone classified from 15 possible values:

| Tone | Description |
|---|---|
| joy | Happiness, celebration, lightness |
| sadness | Grief, loss, sorrow |
| anger | Frustration, rage, conflict |
| fear | Dread, anxiety, unease |
| surprise | Shock, revelation, twist |
| anticipation | Build-up, suspense, longing |
| disgust | Revulsion, moral outrage |
| trust | Warmth, loyalty, security |
| love | Romantic or familial affection |
| grief | Deep mourning, despair |
| hope | Optimism, longing, possibility |
| tension | Unresolved conflict, standoff |
| humor | Comedy, wit, levity |
| melancholy | Quiet sadness, nostalgia |
| neutral | No dominant emotion detected |

Detection uses a built-in keyword lexicon covering both English and German. Each tone has a weighted set of trigger words; the tone with the highest cumulative score wins.

### Intensity

A numeric score from −10 to +10, where high positive values indicate fast-paced, high-energy scenes and low negative values indicate calm or subdued ones. The score is derived from four components:

- **Lexicon base weight** of the winning emotion (e.g. anger and fear score higher than trust and melancholy)
- **Action-verb density** — frequency of movement/conflict verbs, normalised by word count
- **Dialogue ratio** — higher dialogue pushes intensity up
- **Punctuation pressure** — density of `!`, `?`, and `…`

The Context Sidebar renders the score as a coloured bar (red for high positive, blue for high negative) and displays a **sparkline** graph of all scene intensities in the chapter, with the current scene highlighted by a larger dot.

### Conflict Types

Zero or more of the following flags, detected via role keywords and contextual mentions:

- **Internal** — self-doubt, reluctance, internal struggle
- **Interpersonal** — arguments, confrontations between characters
- **Societal** — references to law, oppression, or systemic forces
- **Environmental** — weather, disaster, hostile terrain
- **Supernatural** — magic, horror, otherworldly elements

### Tags

Inline hashtags present in the scene text (`#tag`) are extracted and displayed as chips, with the `#` prefix removed.

### Stats

| Metric | How computed |
|---|---|
| Word count | Space-delimited word tokens in scene text |
| Dialogue % | Words inside quotation marks ÷ total words |
| Avg sentence length | Word count ÷ sentence count (split on `.`, `!`, `?`) |

## Overrides

Any computed value can be overridden for a specific scene. Click the value label in the Context Sidebar to open the override input. Overrides are stored per-scene in the project data and survive file renames. The source badge changes to **Manual** to indicate an override is active.

AI-detected values use the same override mechanism but are saved separately with an **(ai)** badge. The priority order is **Manual > AI > Auto**.

To clear an override and revert to the computed value, click the **Reset** option next to the overridden field. Resetting clears both manual and AI overrides for that field.

## Where It Appears

The Scene Analysis section is rendered in the **[[Context Sidebar]]** when the cursor is inside a scene (`## heading`) block. It appears below the scene name and above the entity section.

---

**Next:** [[Story Validator]] — Rule-based plot consistency checker
