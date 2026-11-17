# Importing a World Machine island

Anno1800IslandTool **46.221**

The `Template_Iles_Anno_1800.tmd` template bundled with both the sources and the program prepares files for the editor. Open it using the editor button, configure the biome and size, then run a **Final Build** before exporting all files from the same result.

## Files and relief

Keep the GLB, weight textures and `relief.png` together in their folder. Select the GLB using **Import a World Machine island**. A 16-bit grayscale relief PNG is detected automatically when present and preserves more detail than the mesh alone. Older exports without relief remain supported.

Template metadata defines size, biome and sea level. Typical sizes are 192, 320, 384 and 768. Recognized sea levels range from 17 to 120 m; older exports without this information use 20 m. Relief conversion is `q × 460.8 / 65535 − SeaLevel`. The absolute World Machine ceiling is 140 m: do not normalize the image to fill its entire range. Relief resolution must match the export; it is not restricted to 1025.

Recognized but corrupted metadata, conflicting copies, relief inconsistent with the GLB, or out-of-range heights stop the import with an explanation. Heights are not automatically rescaled to hide these errors.

## Ground and saving

**Generate ground automatically on import** distributes materials according to biome and relief. A seed reproduces a variant. Clear this option to retain World Machine weights. Variations combine large, medium and small patches; coastal and underwater areas are protected.

Detailed relief rebuilds levels of detail and normals. Edits are preserved relative to the reference surface. Save a project ZIP to retain editable data. To use relief missing from an earlier import, import the island again with the corresponding file.

Next: [Exporting for the game](EN-Export) · [Creating a region](EN-Regions)


## World Machine template and relief — 46.221

The bundled template is updated with secondary ridges, wider ravines and relief on rounded summits. Import the **raw GLB** alongside `<name>_weights.png` and `<name>_relief.png` from the **same export**, in the same folder. Relief uses linear 16-bit grayscale. Import rereads the files and rebuilds the prepared package; opening an older project intentionally preserves its saved sources and edits.

Heights are absolute: `q × 460.8 / 65535 − seaLevel`, with no normalization or vertical scaling. Distant meshes and height pages are filtered according to their resolution, so fine details can be attenuated at a distance. Filtering remains unchanged in this version. Regeneration preserves mesh edits relative to the reference relief rather than reimporting the raw relief on export. Reimporting an island starts a new import and should not be used to update an already edited project.
