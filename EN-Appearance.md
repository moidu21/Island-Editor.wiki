# Natural appearance and preview

Anno1800IslandTool **46.223**

[Français](FR-Appearance) · [English](EN-Appearance) · [Deutsch](DE-Appearance)

[← Contents](EN-Home)

## Natural terrain appearance

Open **Materials → Settings → Natural terrain appearance…**. One checkbox combines:

- fine detail suited to the materials in use;
- stronger rock fissures;
- terrain-aware tint variations;
- gradual whitening of high rocky summits, only in the **moderate** biome.

Whitening creates a snowy appearance without adding a layer of snow. Heights and mesh remain unchanged. The option does not round mountain silhouettes or remove terrain facets.

### Apply the effect

1. Paint the desired materials.
2. Enable natural appearance and click **Apply to project** in that window.
3. Wait for detail preparation. Only required resources are extracted from the game archives; a known game folder is reused.
4. Then click **Apply to project** in the Materials workspace to generate tintmaps.
5. Inspect the preview and export the compiled island for an in-game test.

To disable the effect, uncheck the same box and repeat the apply steps. After repainting, reapply the option so newly used materials are included.

## What changes the result?

| Element | Contribution |
| --- | --- |
| Material | Base appearance: rock, grass, sand, and so on. |
| Normalmap | Small apparent surface relief that reacts to light. |
| Tintmap | Colour and brightness variation across the island. |
| Mesh | Actual terrain shape and mountain silhouette. |

Material detail still uses repeating textures. Tintmaps add variations related to the island terrain. The current preview displays tintmaps, but **does not yet display the new private normalmaps** from this option. Judge their complete effect in the game.

## Material view buttons

| Button | Display |
| --- | --- |
| DirectX 3D view | Working 3D view for inspection or painting. |
| In-game preview | Opens a preview using game resources. |
| Technical 2D view | Flat view of material distribution. |
| Frame terrain | Repositions the camera around the terrain. |
| Technical colours | Returns to working colours, which are not the final game colours. |

**Use game textures in 3D view** and **Also apply island DDS tintmaps** control the material view display.

## GPU 3D game preview tab

**Enable game preview** displays surfaces using game resources. **Choose game folder** sets or corrects the installation location. **Refresh textures** reloads the display after preparation or changes.

**Economy / Balanced / Detailed** sets preview texture resolution. **Reduce graphics load** makes rendering lighter. Turning off **Animate water** reduces activity when the view is still.

**Show ocean**, **Show scenery**, **Show rivers**, and **Show technical guides** control visibility. Sun, ambient light, and shadow settings help inspect the surface under different lighting; they do not replace the game session’s lighting settings.

Compare tests at similar camera angles, distances, and lighting. A lighting change can hide or exaggerate detail.


## Updates

The ground seed produces reproducible variations with large, medium and small patches. Generation supports the different regional biomes, including snowy Arctic ground. Beaches, coasts and seabeds are protected. It changes materials and weights, not terrain height.

[Regions and navigation](EN-Regions) · [World Machine import](EN-WorldMachine)

## Ground detail in the preview

In the **Game preview** tab, **Ground detail and reflectance** uses the game materials’ normal and specular textures. Small surface details react to light, and reflections vary between ground layers. Uncheck the option to compare without rebuilding textures. Normals use the same masks and blending order as colours. Missing detail textures use neutral values.

The quality level selects a terrain image of 1024, 2048 or 4096 pixels, with source textures up to 256, 512 or 1024 pixels respectively. Higher quality uses more memory. Rendering still uses one assembled image for the whole island, so zoomed detail remains limited by its resolution. This is an approximation in the editor’s renderer, not execution of Anno 1800 shaders. The option changes neither heights, rivers or coastal areas, nor files exported for the game.
