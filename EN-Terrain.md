# GPU 3D terrain

[Français](FR-Terrain) · [English](EN-Terrain) · [Deutsch](DE-Terrain)

[← Contents](EN-Home)

Open **GPU 3D terrain editor** from the main window. **Active tool** determines what a left click does. The help text underneath explains the current gestures.

## Move the view

In navigation mode, drag with the left or right button to rotate, hold the middle mouse button to pan, and scroll to zoom. **Top**, **Isometric**, and **Frame** quickly restore a useful view.

## Terrain and brush

| Tool or setting | Effect |
| --- | --- |
| Raise terrain | Raises the painted area. |
| Lower terrain | Lowers the painted area. |
| Smooth terrain | Softens height differences; with a target height, moves the ground towards that level. |
| Flatten | Sets the area to the target height. Without a target, uses the first point touched. |
| Pick height | Remembers the height at the clicked point. |
| Use this height | Uses the entered value as the target height. |
| Clear target height | Returns to operation without a stored height. |
| Radius | Size of the affected area. |
| Strength | Amount of change. Start gently. |
| Pattern | Brush shape: circle, square, diamond, star, or irregular. |
| Soft edge | Softens the edge of raising, lowering, and smoothing strokes. |

Hold the left button and move the mouse to paint. **Undo / Redo** and **Ctrl+Z / Ctrl+Y** use the available history before applying or validating.

## Import your terrain

In **Island → Import OBJ / glTF terrain**, use **Load OBJ / glTF / GLB mesh**.

- **Fit X/Z to active footprint** adapts the width and length to the island.
- **Source sea level** specifies the water level in your file. Leave it empty to use the expected reference or zero.
- Model textures are not imported. Paint materials afterwards.
- Excessive heights may be reduced proportionally to fit the game format.

Export a backup before replacing terrain.

## Draw the footprint

The footprint is the shape occupied by the island within the map.

| Control | Effect |
| --- | --- |
| Add island area | Draws an extension with the brush. |
| Remove island area | Marks an area for removal when applied. |
| Fine extension | Raises only the drawn shape and leaves the rest underwater. |
| New land height | Height used for the added land. |
| Apply footprint | Commits the drawn shape. |
| Cancel drawing | Discards the unapplied drawing. |
| Create and load maximum extension | Prepares the largest extension allowed by the project dimensions. |

## Settings and validation

**Level of detail (LOD)** selects the displayed level. **Rebuild merged mesh** reloads that surface. **Frame maximum boundary (grey)** shows the map limits.

**Repair close-range rendering seams** addresses terrain breaks seen up close on an edited island. Export the complete island afterwards; this is not an appearance filter.

- **Validate all terrain** commits edits and pending placements while keeping the editor open.
- **Validate and close — ready for export** commits and closes the view.
- **Close without validating edits** discards pending edits. Previously applied operations remain in the project.

To change rock appearance without changing its shape, use [materials](EN-Materials) and [natural appearance](EN-Appearance), rather than terrain brushes.
