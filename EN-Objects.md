# Coasts, rivers and objects

[Français](FR-Objects) · [English](EN-Objects) · [Deutsch](DE-Objects)

[← Contents](EN-Home)

These tools are in the GPU 3D view, with settings in the **Objects** tab.

## Painted sand is not a buildable coast

Sand creates a beach appearance. A **registered coastal zone** tells the game where coastal buildings can use the shore. Suitable terrain is still required: adding a line does not make a cliff buildable.

### Add a coast

1. Apply the footprint and validate terrain edits.
2. Select **Define a buildable coast**.
3. Click near the existing shore.
4. Adjust **Coast length (tiles)**, drag the square handles, or move the cyan diamond.
5. Click **Add buildable coast**.

Orange marks the current selection. **Reset** clears this selection, not coasts already added. Adding a coast commits building data without changing terrain or materials.

### Check coasts

The indicator at the top of the GPU 3D panel counts registered zones. **Show registered coastal zones** displays their lines in cyan, including coasts imported from the game. The count describes coast lines, not the number of possible buildings.

With no registered coast, a warning appears before ZIP or compiled export. **No** returns to editing; **Yes** continues. A visible shoreline alone therefore does not remove the warning.

## Trees

Select **Plant trees**, then click or paint on land. Brush radius, pattern, and density determine the forest. Tree choices follow the active biome.

- **Apply trees** commits pending trees.
- **Clear preview** removes pending trees, not all project vegetation.

## Rivers

Select **Create a river** and click points from the source towards the mouth. Set the width and riverbed depth. Creating a river can modify terrain to carve its bed.

**Place connection points manually** lets you choose locations for river buildings. Click beside the route on the desired bank. **Remove last connection point** and **Clear connection points** correct these locations. **Create river** applies the result; **Clear route** discards the pending route. Irrigation range is particularly relevant to Enbesa.

## Mines, deposits and scenery

| Tool | Use |
| --- | --- |
| Add a mine | Choose a resource, rotate with the wheel, and click to place. Work-area distance adjusts its offset. |
| Remove last placement | Remove the last pending mine. |
| Clay / oil deposit | Click to place; repeat for more deposits. **Remove last deposit** removes the latest pending addition. |
| Place scenery | Choose a category and model, then click. Wheel: rotation; Ctrl+wheel: size. |
| Refresh scenery list | Reload the available models. |
| Destructible scenery in game | Choose whether placed scenery can be destroyed in the game. |

Validate terrain to keep pending mines, deposits, and scenery. Yellow resource markers indicate pending additions; grey markers indicate registered locations. Actual resource availability depends on the session and the relevant DLC.
