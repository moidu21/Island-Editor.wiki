# Create an island from World Machine

Anno1800IslandTool **46.191**

[Français](FR-WorldMachine) · [English](EN-WorldMachine) · [Deutsch](DE-WorldMachine)

[← Home](EN-Home)

## Open the template

In the sidebar, click **Open World Machine template**. No island needs to be open. This opens `Template_Iles_Anno_1800.tmd`, beside the executable, using the application associated with `.tmd` files. Install World Machine first; if the association is missing, open the template from World Machine.

Use **Save As** in World Machine to preserve the original template, configure the island, then run **Final Build**.

## Prepare the two files

Keep the two exported files together:

| File | Example | Purpose |
| --- | --- | --- |
| `<name>.glb` | `MonIle.glb` | Terrain geometry and embedded images. |
| `<name>_weights.png` | `MonIle_weights.png` | Material weights and size/biome metadata. |

Place them beside the template and program if desired. The picker starts in the program folder, but another folder can be selected. If you rename an export, rename both files consistently.

## Import without a starting island

1. Click **Import a World Machine island**, immediately below the template button.
2. Select the GLB by name. The matching PNG is found in the same folder.
3. If a project is open, a warning appears before replacing it. Save it first if you want to keep your work.
4. Wait for the processing message to finish. The new island is prepared and validated separately.
5. Open **Terrain and objects** to add coasts, resources, trees and scenery.
6. Use **Save ZIP**, then **Export for the game**. See [Saving and exporting](EN-Export).

A blank 192 m base is included as `WorldMachineEmptyBase.zip`. You do not need to open an island from the game. Keep this file with the program. Import adapts the base to the GLB size and rebuilds terrain data, normals, colours and masks. Objects and coasts from an earlier island are not carried over.

## Automatic name, size and biome

The internal name comes from the filename, for example **MonIle**. Spaces, accents and earlier underscores are preserved. Use a Windows-compatible name of 1–64 characters; reserved names are rejected. Material references and files use this name.

The sidebar button uses the PNG biome directly: **Old World**, **New World**, **Arctic** or **Enbesa**. Supported sizes are **192, 320, 384, 768 and 2040 m**. GLB dimensions must match the declared size within rounding tolerance.

The editor checks both copies of the metadata in reserved PNG pixels. One valid copy is sufficient; conflicting valid copies cause an error. Reserved pixels are removed from the working copy before weight conversion, with orientation corrected once. The original GLB and PNG remain unchanged.

**Version 46.191 creates no JSON beside the GLB.** No JSON needs to be prepared. Metadata is applied to the project; JSON files from earlier versions are not automatically deleted.

## Results and checks

Source sea level is 20 m. Heights are shifted to Anno’s sea level without vertical stretching. Incompatible terrain is rejected rather than resized. The footprint follows emerged land with a coastal margin; an entirely submerged island is rejected.

| Data | Result |
| --- | --- |
| Weights | Biome material distribution: grass, rock, sand, or snow and ice. |
| Colours | Tints modulate Anno materials; the result is not an exact reproduction of the GLB rendering. |
| Normals | Geometric normals are retained; fine detail comes from Anno materials. |
| Roughness, metal and occlusion | Source data is preserved, but not reproduced identically in the terrain rendering. |

Check building areas, create coasts and test in the game. Topology painting can replace imported weights; do not rerun it if you wish to retain their distribution. Copy the export’s `data` folder into the mod too, preserving its structure.

## Older exports and errors

The older GLB + `weights_raw.png` pair remains supported through its biome markers. Import under **Terrain and objects → Project** remains available for prepared packages and enriched GLBs; that workflow starts from an open island and provides its own name and biome settings.

If import fails, check that both files belong to the same completed Final Build and have matching names. Missing or invalid weights, conflicting size or biome, and incompatible heights block import. The open project is replaced only after successful import and validation.
