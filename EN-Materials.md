# Painting materials

[Français](FR-Materials) · [English](EN-Materials) · [Deutsch](DE-Materials)

[← Contents](EN-Home)

The material editor chooses what covers the terrain: grass, soil, rock, sand, snow, and more. It does not sculpt the terrain. Tools are grouped under **Paint**, **Topology**, and **Settings**.

## Choose the biome

Use the material set for the desired biome. **Load materialset…** opens a set from a file; **Use** selects the offered set. The option to write the reference into the export keeps that set assigned to the island. This choice is shared with the GPU 3D view.

## Manual painting

| Control | Purpose |
| --- | --- |
| Painting enabled | Allows painting in the editable view. |
| Simple material | Paints the selected material. |
| Custom terrain cell | Paints a mixture prepared in settings. |
| Radius | Changes brush size. |
| Strength | Controls the brush effect. |
| Soft falloff | Makes the edge transition gentler. |
| Pickup | Samples an existing cell to reuse its mixture. |
| Paint with pickup cell | Reuses the sampled mixture instead of a single material. |
| Clear pickup | Clears the current sample. |
| Protect created beach zones | Prevents repainting protected beach zones. Sand elsewhere can remain editable. |
| Undo / Redo | Undoes painting or restores an operation available in history. |
| Apply to project | Commits painting and prepares project tintmaps. |

Right-click samples a cell in 2D. In the material 3D view, use **Ctrl+right-click**. Left-click paints when painting is enabled. **Ctrl+wheel** changes the 2D map zoom.

## Automatic topology painting

Topology examines slopes and terrain shapes to decide where each material belongs.

| Choice | Area |
| --- | --- |
| Flat surface | Plains and nearly level ground. |
| Gentle slope | Moderately inclined ground. |
| Steep slope | Steep mountainsides. |
| Ridge | Locally raised or protruding areas. |
| Hollow | Depressions and locally recessed areas. |

**Recommended biome settings** restores a starting point for the biome. Use it before making personal adjustments.

- **Flat up to**: raising this threshold treats more slopes as flat.
- **Steep slope from**: lowering it makes steep-slope materials appear sooner.
- **Ridge/hollow threshold**: lowering it makes detection more sensitive.
- **Radius (tiles)**: small values examine local shapes; larger values consider a wider neighbourhood.
- **Biome multilayer cells**: uses mixtures inspired by original islands instead of simple solid materials.
- **Limit to emerged land**: avoids repainting the seabed.
- **Exclude water/beach-only cells**: preserves those cells; mixed cells also containing land may still change.

**Show topology view** is for inspection. **Update image from topology** applies the distribution to the working painting copy. Then click **Apply to project**. Displaying the view alone is not enough.

## Cells and thresholds

In **Settings → Create/shape a terrain cell**, the *slots* are components of a material mixture, not building locations.

**Set ID** puts the selected material into a component. Adjust its weights and choose **Use this cell**. **Clear** empties the mixture. **Assign to threshold** reuses the cell for deep water, shallow water, beach, low land, or slope rock. **Clear thresholds** removes these assignments.

Threshold tools distribute surfaces by height. **Show threshold view** previews the distribution; **Update painting image from thresholds** applies it to the working copy. Blending keeps a transition with existing materials.

**Reset copy** discards unapplied painting. **Refresh view** updates the display. Apply or close painting windows before making another substantial change to the same project.
