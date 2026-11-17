# Natural appearance and preview

Anno1800IslandTool **46.228**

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

## Detailed preview rendering

**Detailed GPU rendering** blends terrain layers during display. Each material retains tiled textures, so zoomed detail is no longer limited to one image of the whole island. The shader combines weights, masks, normals, reflectance and tintmaps. Quality selects material textures up to 256, 512 or 1024 pixels; the highest level requires more graphics memory.

**Ground detail and reflectance** compares the ground with and without normals and reflections. Custom normals saved in the project by **Natural terrain appearance** are used when they match the material. After changing materials or their detail, apply them to the project and refresh preview textures. Displaying the preview does not regenerate project resources.

Detailed mode adds ground-modulated ambient lighting and contact shadows when **Reduce graphics load** is unchecked. Sun and ambient lighting remain adjustable. Water colour and transparency vary with estimated terrain depth, with a coastal transition, two wave motions and view-dependent sky reflections. Sky reflections are approximated; there is no complete reflection of scene objects. **Animate water** can freeze wave motion.

Scenery uses available full-resolution models, more detailed textures, and normal and specular maps when present. Foliage edges use a narrow transparency transition. Missing models retain the usual fallback and reporting behaviour.

Uncheck **Detailed GPU rendering** to return to lightweight mode: an assembled terrain image, lower-detail scenery models and simpler water. **Reduce graphics load** also reduces shadow resolution and animation frequency without requiring you to leave detailed mode.

The preview uses editor shaders and game resources; it does not reproduce the Anno 1800 engine exactly. These settings change neither heights, rivers or coastal areas, nor exported files. Check the final result in the game.

## Cliffs, vegetation and water

GPU rendering uses side projections on steep slopes to reduce stretched cliff textures. Layers, weights and painted areas remain those of the project. Anisotropic filtering improves textures viewed at an angle; padded terrain textures reduce seams between materials.

Foliage keeps its texture transparency. Lighting accounts for both sides and a small amount of transmitted light, while leaf tint multiplies the texture. Filtered shadows and ambient lighting reduce excessively dark surfaces.

Uncheck **Reduce graphics load** for stronger antialiasing, terrain reflections in water and distance-dependent geometry detail. During navigation, close views use the finest native mesh available within the display budget; distant views use a lighter level when available. LOD 2 is the first usable geometry level: LOD 0 and 1 contain metadata. The preview does not invent new ridges. Editing tools retain their working LOD and undo history. The camera is not recentered.

Ocean depth is estimated from terrain triangles, with transparency transitions and foam near shore. River waves follow their path coordinates and fade at the edges. River ribbons retain a minimum visual depth when flush with the native terrain. Reflections use a simplified terrain height and color representation, excluding trees and buildings. Economy mode keeps sky reflections.

These effects only affect display. They do not change heights, saved materials, rivers, coastal areas or exported files. Compare with the game using a similar viewing angle and lighting.

## Terrain materials and lighting

Detailed rendering adapts calculations from the game shaders to the editor renderer. Transitions between terrain projections use texture alpha masks as well as slope. Detail normals follow these projections.

The gloss texture determines ground roughness for GGX lighting; terrain remains non-metallic. The Arctic material set interprets the ice and snow channels separately. Terrain and foliage colours are lit in linear space before conversion for display.

Foliage retains its transparent cutouts, two-sided lighting and light transmission. Screen-space ambient occlusion is excluded from foliage to avoid exposing individual leaf triangles. Sun shadows remain active.

These adaptations work in the detailed preview without loading Anno’s complete native shaders. Enbesa-specific vegetation effects, light beneath ice and the game’s full indirect lighting are not reproduced. Lightweight mode retains its simplified rendering. Island data and exports remain unchanged.
