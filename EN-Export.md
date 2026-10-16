# Saving and exporting

[Français](FR-Export) · [English](EN-Export) · [Deutsch](DE-Export)

[← Contents](EN-Home)

## Which export should I use?

| Export | Purpose |
| --- | --- |
| **Export ZIP** | Keep a working version that the editor can reopen. |
| **Export compiled island** | Create an archive containing files in the game format. |

A working ZIP and a compiled ZIP are not interchangeable for installing a mod. ZIP describes the container, not its purpose.

## Before exporting

1. Validate terrain edits and placements in GPU 3D.
2. Apply painting in the Materials window.
3. If using natural appearance, apply its setting and then the Materials window.
4. Check registered coasts and island resources.
5. Use a new filename to keep a fallback version.

If no coast is registered, the editor asks whether to continue. Choose **No** to add a coast, or **Yes** if its absence is intentional. Registered coasts do not guarantee that every spot can support a trading post.

## Compiled export

Click **Export compiled island**, then start the export in the window that opens. Choose a destination ZIP. The program prepares the data, writes the required resources, then converts them to the game format.

Follow the log for progress. Large islands can take considerable time and memory, including preparation before final conversion. Wait for the completion message. **Cancel** requests that the running operation stop.

## Use the archive in a mod

Extract the compiled archive. Preserve the folder paths expected by your mod. If the island includes a **data** folder, copy its contents into the mod’s **data** folder too, preserving the full structure.

With natural appearance, this folder includes custom material resources. Copying only island files can produce an incorrect result. Keep files from the same export together.

Export prepares the island; integration into a map or session depends on your mod. Simply placing a ZIP in the game does not automatically install a new island.

## Verify the result

Reopen the working ZIP to check your saved project. Then test the compiled version in the game: close and distant terrain, painting, buildable coasts, resources, rivers, and surface detail.

For differences, see [troubleshooting](EN-Help). Keep a previous working export for comparison.
