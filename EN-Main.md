# Main window

[Français](FR-Main) · [English](EN-Main) · [Deutsch](DE-Main)

[← Contents](EN-Home)

The main window provides access to the editors and the project summary. Drag the divider below the log to change its height.

## Main buttons

| Button | Purpose |
| --- | --- |
| Open a game island | Select an island from the game installation. |
| Open ZIP archive | Load a compatible archive or resume your work. |
| GPU 3D terrain editor | Edit terrain and the island footprint, and place objects. |
| Material editor | Paint grass, rock, sand, and other surfaces. |
| 2D view window | View and move locations and points on a map. |
| Regenerate texts | Update description files from the project data. This does not export the project. |
| Export ZIP | Save an editable working archive. |
| Export compiled island | Prepare files in the format used by the game. |

## Data tabs

These tables complement the visual tools. Beginners can focus on the GPU 3D view and the material editor.

| Tab | What the controls do |
| --- | --- |
| PropGrid (RD3D) | **Add / Remove** manages scenery references and instances. **Clear instances** removes the instance list. **Apply PropGrid** commits it. |
| GroundObjects | Manages ground objects and vegetation. Apply additions and removals with the tab’s apply button. |
| GameData objects | **Reload** reads the project again. **Add**, **Duplicate**, and **Remove** edit the list; **Apply GameData** commits changes. |
| Slots | **Add slot**, **Remove slot**, and **Apply slots** manage special locations. |
| Areas / Zones | Manages the playable area, areas, and spawn points. **Apply zones** commits the data. |
| Editing | Manages the internal name, dimensions, and project references. **Apply metadata** commits changes; **Reload fields** discards unapplied entries. |
| Raw text editing | **Apply text** replaces the selected section with your text. **Reload text** reads its current version. Leave this tab alone unless you understand these files. |

**Clear all and apply** removes the relevant PropGrid scenery, ground objects, GameData objects, and slots. It does not merely clear the display.

## Size and biome

**MapSize** is the map size. Changing it may affect the footprint and existing coasts. Export a backup first, then inspect the terrain and the coast indicator.

To choose island surfaces, use **Island → Material set / biome** in the GPU 3D view. Changing a material set alone does not change the rules or resources of the game session.
