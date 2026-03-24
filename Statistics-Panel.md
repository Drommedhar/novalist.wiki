# Statistics Panel

The statistics panel is a persistent bottom bar on every chapter editor that shows real-time writing metrics. It updates as you type.

## File Statistics

Displayed inline in the bottom bar for the current file:

| Metric | Description |
|---|---|
| Word count | Total words in the current file |
| Character count | Total characters (with and without spaces) |
| Reading time | Estimated reading time |
| Readability score | Flesch-Kincaid (or equivalent) score with a color-coded level badge |

### Readability Levels

| Level | Description |
|---|---|
| Very Easy | Elementary school level |
| Easy | Middle school level |
| Moderate | High school level |
| Difficult | College level |
| Very Difficult | University / professional level |

Readability scoring supports multiple languages with **language-specific syllable counting**.

## Project Overview

Click the project overview section to expand a detailed breakdown:

| Metric | Description |
|---|---|
| Total words | Sum of words across all chapters |
| Total chapters | Number of chapter files |
| Total characters | Number of character files |
| Total locations | Number of location files |
| Average words/chapter | Mean chapter length |

### Per-Chapter Breakdown

The expanded view shows a table with:

- Chapter name
- Word count with a **bar chart** for visual comparison
- Readability badge

Chapters with scenes show **per-scene word counts** as indented sub-rows.

## Goal Progress

Two progress bars are displayed:

### Daily Word Goal

- Shows progress toward the configured daily target (default: 1,000 words).
- A baseline snapshot is taken at the start of each day.
- A **30-day rolling history** is maintained.
- Percentage display (e.g., "Daily 75%").

### Project Word Goal

- Shows progress toward the configured total target (default: 50,000 words).
- Percentage display (e.g., "Project 42%").

Configure both goals in **Settings → Novalist → Writing goals**.

## Daily Word Tracking

Novalist tracks how many words you write each day:

- A baseline word count is captured at the start of each day.
- New words written = current total − baseline.
- The daily history stores the last 30 days of data.
- The baseline persists across Obsidian restarts.

---

**Next:** [[Dashboard]] — Writing progress, goals, and story health
