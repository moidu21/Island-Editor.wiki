# Troubleshooting and quick reference

[Français](FR-Help) · [English](EN-Help) · [Deutsch](DE-Help)

[← Contents](EN-Home)

## Common issues

| Situation | What to check |
| --- | --- |
| No project loaded | Open an island or archive before using the editors. |
| Painting does not change the project | Enable painting, select an editable view, and click **Apply to project** afterwards. |
| Topology only changes the image | Use **Update image from topology**, then **Apply to project**. |
| A trading post cannot be placed | Check the coast indicator and lines, as well as slope, space, and access to water. |
| Coasts missing after a size or footprint change | Check registered coasts and redefine sections suited to the new shore. |
| Natural appearance seems absent in the editor | Tintmaps appear after applying; new private normalmaps must be judged in the game. |
| Mountains are still angular | Textures change the surface, not the mesh silhouette. |
| No white summits | Whitening targets high rocky peaks in moderate, not plains, grass, or other biomes. |
| White surfaces or missing textures in game | Check the complete data folder, mod paths, and that all files come from the same export. |
| A pattern repeats | Material textures repeat. Tint variations do not replace actual terrain shape. |
| Slow preview | Lower texture quality, enable economy mode, disable water animation, or hide scenery. |
| Long export | Read the log and wait for the current step. Large islands require more processing and memory. |
| Edits disappeared | Check that you validated and exported them. Closing without validation discards pending changes. |

## Useful gestures

| Context | Gesture |
| --- | --- |
| GPU 3D navigation | Left/right drag: rotate; hold middle button: pan; wheel: zoom. |
| Terrain brush | Hold the left button and paint. |
| GPU 3D history | Ctrl+Z / Ctrl+Y. |
| Scenery | Wheel: rotation; Ctrl+wheel: size. |
| Mines | Wheel: orientation. |
| 2D material map | Right-click: sample; Ctrl+wheel: zoom. |
| 3D material view | Ctrl+right-click: sample. |

## Small glossary

- **Biome**: environment and surface family, such as moderate.
- **Footprint**: the island’s occupied shape within the map.
- **LOD**: a level of detail used to represent terrain.
- **Materialset**: a collection of available island materials.
- **Tintmap**: a map of colour and brightness across the island.
- **Normalmap**: a texture that creates the appearance of small relief under lighting.
- **Slot**: a special gameplay location; in a painted cell, the same word means a mixture component.
- **Spawn**: an appearance point.

## Reporting a problem

Include the editor version, biome, approximate island size, steps taken, and displayed message. Add a screenshot and a test project if possible. For rendering issues, compare editor and game views with similar framing.
