# Getting started

[Français](FR-Start) · [English](EN-Start) · [Deutsch](DE-Start)

[← Contents](EN-Home)

This guide covers Anno1800IslandTool **46.273**, from opening an island to exporting it for the game.

## Installation and language

On 64-bit Windows, extract the **entire** ZIP into one folder and open `Anno1800IslandTool.UI.exe`. If **.NET Desktop Runtime 8 (x64)** is available, the language selection opens immediately. If prompted, choose **Download and install** to get the signed installer from Microsoft. The editor opens after installation. **Close** exits the launcher. If Windows requests a restart, open the editor again afterwards.

Choose **Français**, **English**, **Deutsch**, or **Auto OS**. The 3D view uses Direct3D 11.

## Create a World Machine island

To edit an existing island, follow the workflow below. For a new World Machine island, use the sidebar button **Import a World Machine island** directly; no starting island needs to be opened. Keep `Template_Iles_Anno_1800.tmd` and `WorldMachineEmptyBase.zip` with the program. See [World Machine](EN-WorldMachine).

## Open an island

| Control | Purpose |
| --- | --- |
| Open a game island | Find an island inside your game installation archives. |
| Browse… | Select the game folder when needed. |
| Search for islands | Reload the catalog for the selected folder. |
| Open selected island | Prepare and load the selected island. |
| Interpret an extracted island | Open island files you have already extracted. |
| Open ZIP archive | Resume an exported project or open a compatible island archive. A compiled island is converted first. |

The search field filters the island list. The log shows the current operation. You do not need to extract the entire game to use the island browser or the natural terrain appearance option.

## Your first workflow

1. Open an island as your starting project.
2. In **Terrain and objects**, edit the terrain or import your own surface.
3. Select the biome and check the island footprint.
4. Validate the terrain.
5. In **Materials**, paint if needed and use **Apply to project**. Preserve imported World Machine weights when desired.
6. Add buildable coasts and useful objects.
7. Check the preview and export a working ZIP.
8. Use **Export for the game** to prepare the game files.

Importing an OBJ replaces terrain in the open project; it does not open a complete island project. Materials from the 3D file are not imported.

## Three different steps

- **Preview** shows a result or a pending placement.
- **Apply / Validate** commits changes to the currently open project.
- **Export** writes files to disk so you can keep your work or use it in the game.

Applying to the project does not replace exporting. Closing a view does not undo operations that have already been applied, such as adding a coast.

## Game folder and island catalogue

Steam or Ubisoft installation is detected automatically on first launch. If it cannot be found, select the game folder manually. Preparation loads resources for scenery, mines, textures and the world map. Later launches reuse the cache.

Island paths are indexed during initial resource preparation. The list appears automatically when opening the game-island selector. The catalog is saved on disk and reused while the game archives remain unchanged. Complete island files are extracted only after selecting an island.

Use the **Coasts** and **Existing buildings** columns to choose an island. The former identifies coasts intended for a trading post. The latter includes buildings placed for quests or third parties. Check the coastline of your copy before exporting.

[Regions and navigation](EN-Regions) · [World Machine import](EN-WorldMachine)
