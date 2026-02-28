# Focus Peek

Focus Peek displays inline detail cards when you hover over character or location names in the editor. It gives you instant reference information without switching away from your writing.

## How It Works

1. **Hover** your cursor over a character or location name in the editor.
2. After a **short delay**, an inline card appears showing the entity's details.
3. The card disappears when you move the cursor away — unless you pin it.

## Card Contents

### Character Cards

- Portrait / first image
- Name and surname
- Role and gender
- **Group** pill (shown when a group is assigned)
- Age (computed from birthdate if applicable)
- Physical attributes (eyes, hair, height, build, skin, distinguishing features)
- Relationships
- Custom properties

### Location Cards

- First image
- Name and type
- **Parent location** pill (shown when the location has a parent)
- **Sub-location count** pill (shown when the location has children)
- Description
- Custom properties

## Override Cascade

Character data displayed in the peek card applies the **full override cascade**: scene → chapter → act → base data. If you are writing in Chapter 5, Scene 2, and the character has a scene-2 override, that override is what you see.

## Pinning

Click the **pin button** (📌) to keep the card visible while you continue writing. A pinned card stays on screen even when the cursor moves elsewhere. Click the pin again or the close button to dismiss it.

## Navigation

- **Click character links** inside a peek card to navigate to that character's peek card, with **breadcrumb back-navigation** to return.
- Click **Open file** to open the entity's file in the editor.

## Resizing

The peek card is resizable by dragging its edges. It opens with a stable default size, remembers your custom size across sessions, and inherits the current editor font size. Resizing changes only layout dimensions; it does not scale text size. The section content area expands to fill available height as the card is resized.

If you want to clear the saved custom size, use **Settings → Novalist → Focus Peek size → Reset size**.

---

**Next:** [[Statistics Panel]] — Real-time writing metrics and goal tracking
