# Story Validator

The Story Validator runs 26 rule-based checks across your manuscript and flags structural, continuity, and pacing issues. No AI required — all rules execute locally against your project data.

## Running the Validator

Three entry points are available:

- **Toolbar** — click the **Validate** (shield) button in the Views group.
- **Dashboard** — click **Run Validator** in the Story Health widget.
- **Command palette** — `Novalist: Validate story` (full project) or `Novalist: Validate chapter` (active chapter file only).

Results open in a full-screen modal with category tabs and severity controls.

## Finding Severities

| Severity | Meaning |
|---|---|
| **Error** | Likely breaks the story or violates a hard structural rule |
| **Warning** | Worth reviewing; may be intentional |
| **Info** | Stylistic note or suggestion |

## Rule Categories

### Timeline

| Rule | Severity | Description |
|---|---|---|
| Chapter without date | Warning | A chapter has no date set in its frontmatter |
| Scene without date | Info | A scene heading has no associated date |
| Date regression | Error | A chapter's date is earlier than the preceding chapter's date |
| Long gap | Warning | Gap between consecutive chapter dates exceeds 365 days |

### Characters

| Rule | Severity | Description |
|---|---|---|
| Orphan character | Warning | Character is mentioned in only one chapter |
| Long absence | Warning | Character has not appeared for five or more consecutive chapters |
| Missing role | Info | Character file has no role assigned |
| Unknown reference | Error | A character is mentioned in text but has no matching file in the project |

### Plotlines

| Rule | Severity | Description |
|---|---|---|
| Empty column | Info | A plot-board column is defined but contains no data in any chapter |
| Single-chapter plotline | Warning | A plot-board column has data in only one chapter |
| Unresolved plotline | Warning | A plot-board column has content that never resolves (last entry is non-empty) |

### Structure

| Rule | Severity | Description |
|---|---|---|
| Chapter without heading | Error | Chapter file contains no `# heading` |
| Chapter without scenes | Warning | Chapter has no `## scene` headings |
| Scene count imbalance | Warning | One chapter has significantly more scenes than average |
| No characters in chapter | Warning | No character mentions detected in character |
| No locations in chapter | Info | No location mentions detected in chapter |
| Short chapter | Info | Chapter word count is below 200 words |
| Long chapter | Info | Chapter word count exceeds 10 000 words |
| Missing act | Info | Chapter has no act assignment |

### Continuity

Continuity checks are powered by the AI assistant. They run only when the AI is enabled and the continuity rule is toggled on. Results are surfaced alongside rule-based findings. See [[AI Assistant]] for setup details.

### Pacing

| Rule | Severity | Description |
|---|---|---|
| Slow streak | Warning | Five or more consecutive scenes with intensity ≤ 0 |
| Low dialogue chapter | Info | Chapter dialogue ratio is below 5 % |
| High dialogue chapter | Info | Chapter dialogue ratio exceeds 80 % |
| Intensity spike | Warning | Adjacent scenes have an intensity difference greater than 8 |
| Flat arc | Warning | Story's overall intensity variation is below a minimum threshold |
| Climax drop | Warning | Word counts drop sharply near the final act |

## Using the Modal

The validator modal has three levels of controls:

1. **Category tabs** — All, Timeline, Characters, Plotlines, Structure, Continuity, Pacing. Switch tabs to focus on one category.
2. **Severity filters** — Toggle **Error**, **Warning**, and **Info** buttons to show or hide each level. Active filters are highlighted.
3. **Finding cards** — each card shows the severity icon, category badge, title, description, and any related entity names. Two action buttons appear per card:
   - **Go to** — opens the relevant chapter or scene file and scrolls the editor to the matching `## scene` heading.
   - **Dismiss** — silences the finding permanently. Dismissed findings are stored per-project and survive re-runs.

A **Show dismissed / Hide dismissed** toggle reveals all silenced findings so you can restore them.

## Dashboard Story Health Widget

The Dashboard shows a compact summary:

- Badge counts for errors, warnings, and info findings
- The top five findings by severity, each with a Go-to button
- A **Show all N findings…** link that opens the full validator modal

Run the validator from the **Run Validator** button in the same widget. The last-run timestamp is shown below the button.

## Tips

- Run the validator after finishing a first draft to identify structural gaps before revisions.
- Use **Validate chapter** during writing to check only the chapter you are working on — much faster than a full project run.
- Dismiss findings you disagree with or that reflect deliberate stylistic choices. Dismissed findings never reappear unless you restore them.
- Pacing rules require [[Scene Analysis]] data. If intensity values are `0` for all scenes, open each chapter at least once so the analysis cache is populated.

---

**Next:** [[Character Map]] — Interactive relationship graph
