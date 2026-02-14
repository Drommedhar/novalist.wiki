# Context Sidebar

The context sidebar is a right-panel view that updates automatically when you open a chapter file. It provides at-a-glance reference information about the characters and locations mentioned in the current chapter. Open it from the toolbar, ribbon icon, or command palette (**Novalist: Open context sidebar**).

## How It Works

1. **Open a chapter file** in the editor.
2. The sidebar **scans the chapter text** for mentions of your characters and locations.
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

## Scene Awareness

When your cursor is inside a scene (an `## heading` section), the sidebar:

- Shows the **current scene name**.
- Applies the **most specific matching override** for character data, using the scene-level override if one exists.

## Plot Board Integration

When the plot board has data for the current chapter, the sidebar also shows filled plot board columns inline — giving you context about your planned notes without switching to the plot board.

## Quick Actions

The sidebar includes an **actions section** with buttons for:

- Add character
- Add location
- Add chapter

This provides convenient access to creation functions while reviewing your chapter context.

---

**Next:** [[Character Map]] — Interactive relationship graph
