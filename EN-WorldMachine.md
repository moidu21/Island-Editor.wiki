# Importing a World Machine island

Anno1800IslandTool **46.273**

[Français](FR-WorldMachine) · [English](EN-WorldMachine) · [Deutsch](DE-WorldMachine)

The `Template_Iles_Anno_1800.tmd` template is included with the sources and beside the compiled program. **Open World Machine template** opens it in the application associated with TMD files. Configure biome and size, run a **Final Build**, then export all files from that result. Terrain includes secondary ridges, ravines and relief on rounded summits.

## Importing files

Keep `<name>.glb`, `<name>_weights.png` and `<name>_relief.png` from the same export in the same folder. Click **Import a World Machine island** and select the GLB. No starting island is required: a blank base is included. Relief must be a linear 16-bit monochrome image. Importing the raw GLB rereads the files and rebuilds the prepared package. Opening a project ZIP uses its saved sources and edits.

Metadata defines size, biome and sea level. Typical sizes are 192, 320, 384 and 768. Recognized sea levels range from 17 to 120 m; without this information the value is 20 m. Absolute heights follow `q × 460.8 / 65535 − SeaLevel`: sea level is applied once, without normalization or vertical scaling. The absolute World Machine ceiling is 140 m. Relief resolution must match the export; it is not restricted to 1025. Inconsistent metadata, relief or heights stop import with an explanation. An export without a relief file uses the mesh.

## Ground, edits and export

If the template also produces `<name>_surface.png`, keep it beside the GLB, weights and relief from the **same Final Build**. It supplies regional surface layers. If the importer reports mismatched dimensions or signatures, export the island files together again. Clear **Generate ground automatically on import** to use the template’s material weights. Enable it and record the seed to generate a biome variant on that terrain.

Normals and levels of detail are rebuilt from terrain data. Filtering suited to their resolution can reduce fine detail at a distance. Regeneration preserves mesh edits relative to reference relief, including rivers and coastal areas; it does not reimport raw relief during export. Reimporting an island replaces the terrain: use the project ZIP to continue editing.

Below the two World Machine buttons, **download World Machine from their website?** opens the [official download page](https://www.world-machine.com/download.php) in your browser.
