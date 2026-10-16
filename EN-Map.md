# 2D map and locations

[Français](FR-Map) · [English](EN-Map) · [Deutsch](DE-Map)

[← Contents](EN-Home)

Open the **2D view window** to locate points and zones without rotating around the island.

## Map controls

| Button | Purpose |
| --- | --- |
| Refresh | Updates the display. |
| Apply to project | Commits changes from this window. |
| Auto-refresh overlay | Updates markers automatically after changes. |
| Select | Returns to selection mode. |
| Move slot | Selects the mode for moving a special location. |
| Move spawn | Selects the mode for moving a spawn point. |
| Move GD object | Selects the mode for moving a GameData object. |
| Add slot / Add spawn | Adds a location or spawn point. |
| Zone top-left / Zone bottom-right | Sets the top-left or bottom-right corner of the zone. |
| Exit mode | Leaves the active editing mode. |

Select a mode, then use the map and selection information to place or move the item. Tables allow more precise coordinate entry.

## Display filters

- **ActiveMapRect**: active rectangular map bounds.
- **PlayableArea**: playable area.
- **Slots**: special locations, including some resource locations.
- **Spawns**: spawn points.
- **GameData objects**: objects stored in gameplay data.

Unchecking a filter hides its markers; it does not delete objects.

## Lists and applying changes

The **Slots** and **Spawns** groups provide **Add** and **Remove**. Select the correct row before removing it. **GameData objects** provides **Move GD**, **Reload**, and **Apply GD**.

After editing, use the relevant apply button and **Apply to project**. Refreshing the image is not a backup export. For visual placement of mines or coasts, the [GPU 3D view](EN-Objects) is usually easier.
