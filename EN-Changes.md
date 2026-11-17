# What is new in 46.221

Anno1800IslandTool **46.221**

[Français](FR-Changes) · [English](EN-Changes) · [Deutsch](DE-Changes)

[← Home](EN-Home)

## Current version: 46.221

The latest build remains numbered **46.221**, including the latest fixes. It includes the new World Machine template, French/English/German translations and the region-name export fix: `texts_*.xml` files are now generated and merged with those of an existing mod. `assets.xml` still has no initial XML declaration.

The numbers below refer to historical releases, not the current version.

## Versions 46.189 to 46.191

- **46.189**: sidebar button to open the World Machine template included beside the program.
- **46.190**: GLB import button below the template button; included blank base, filename-derived island name, PNG size and biome metadata, consistency checks and complete import.
- **46.191**: no longer creates a JSON beside the GLB. Metadata is still read and applied automatically.

See [Create an island from World Machine](EN-WorldMachine) for the current workflow.

## Improvements retained from 46.187



This release brings the recent editor improvements together without a testing suffix.

- Unified workshop: side navigation and integrated workspaces, tool icons and settings adapted to the active tool.
- Navigation: pointer-centred zoom in terrain, material and 2D views; click an active tool again to deactivate it; category changes return to navigation.
- Materials: revised manual painting in 3D and 2D, terrain-based brush targeting, readable technical colours and distinct submerged surfaces.
- 2D map: spawn-area selection and display, two-click rectangular creation, shared movement, object names and removal of the slot table.
- Resources: mines, clay and oil applied to the project immediately on placement. New mine shortcuts for zoom, rotation and spacing.
- Scenery: aquatic section, waterfalls with static preview, ice and Arctic assets, adjustable height offset.
- Responsiveness: data reuse between workspaces, redraw requests after modifications and processing indicators.
- World Machine: raw-package preparation, consistent full import, biome and internal-name selection, island-specific material filenames; terrain and tint corrections across viewing distances.
- Reliability: crash reports in the program folder and project recovery when available.
- Languages: expanded French, English and German texts.

Save the ZIP after editing. Waterfall placement uses an indicative editor representation; check the final effect in the game.


## Updates

This update completes French, English and German translations, replaces the World Machine template, and documents 16-bit relief, sea level, new regions, 2D maps and sea routes.

[Regions and navigation](EN-Regions) · [World Machine import](EN-WorldMachine)


## Map controls and navigation — 46.212

The 3D world map uses the editor’s controls: **right drag to rotate**, **middle drag to pan**, and **mouse wheel to zoom**. Left click places or moves the trading post.

On the 2D map, use the wheel or **+ / −** to zoom up to 800%, middle drag to pan the enlarged view, and **Fit whole map** to return to the overview. Islands remain movable at every zoom level.

**Place ship starting point** activates manual placement: click in free sea. The blue marker indicates the map template point; **Escape** cancels placement. **Choose starting point automatically** clears the manual choice and finds a free position. These controls do not create ships or determine every arrival point for transfers between regions.

The **Destination** list and **Exit** selection control the exit edge toward a region. **Automatic exits** restores the suggested directions.

Expedition and unlock markers are no longer treated as physical trading posts. All detected regions must have a valid connection before export. If a placement is genuinely impossible, valid routes remain visible and the blocked destination is identified; no route crossing land or another trading post is exported to bypass the error.


## Camera while editing — 46.213

The initial load frames the island. Afterwards, applying a coastal area, editing relief, placing resources, trees or scenery, and rebuilding geometry preserve the viewpoint: position, orientation and zoom. Use **Frame**, **Isometric** or **Top** when you want to change the framing.

## Editing a sea route — 46.213

A failed route appears as a **red dashed line**. This line indicates the route to correct, not a navigable route: it may cross an obstacle while the error remains. Other routes stay visible.

1. Click the red line or select its destination in the list.
2. Click **Edit selected route**. Clicks no longer move the trading post in this mode.
3. Click at sea to add waypoints in departure-to-arrival order. Drag a numbered waypoint to move it.
4. **Remove last waypoint** undoes the latest addition. **Restore automatic route** clears the waypoints for this destination.
5. Press **Escape** or click the edit button again to leave this mode.

The program recalculates passages between waypoints, outbound/return lanes and travel time. Waypoints are retained in the project and used during export. All routes must be valid before export; land and other trading posts remain obstacles. If access to the trading post itself is blocked, move or rotate the trading post.


## Selecting and deleting a specific waypoint — 46.214

Editing is available for **valid and failed routes**. Select a route by clicking its line or choosing its destination, then activate **Edit selected route**.

Click a numbered waypoint: it turns **orange** and its number appears in the panel. Clicking selects it without changing its position. You can then drag it or click **Delete selected waypoint**. Pressing **Delete** while the map has focus in edit mode does the same. Only that waypoint is deleted; earlier and later waypoints stay in place and the route is recalculated.

**Remove last waypoint** remains available to undo an addition quickly. **Restore automatic route** removes all custom waypoints for the selected destination. The two endpoint trading posts are not deletable waypoints. Modified routes still undergo the same navigation checks.


## Edit automatically generated route points — 46.215

Select a route and enable **Edit selected route**: its automatically generated path points become numbered, editable points. Click a point to select it, drag it to move it, or use the selected-point delete button (**Delete** also works while the map has focus). This also works on an already valid route. Departure and arrival trading posts remain fixed.

Restoring the automatic route recalculates the original path; its points remain editable while edit mode is active. After deleting or moving a point, the program recalculates the path between the remaining points. A detour may still be necessary to avoid land or another trading post.


## Insert a point between existing points — 46.216

Select a route and enable **Edit selected route**, then click a path segment between two numbered points. The new point is inserted between its neighbours, immediately selected and ready to drag. Following points are renumbered without changing their order.

This works with automatically generated and manually added points, as well as the red path of an invalid route. Calculated detours between points are taken into account. Clicking an existing point selects it; clicking away from the path still appends a point at the end. Routes are recalculated after insertion, with obstacle checks retained.


## Undo and redo route edits — 46.217

In **Edit selected route** mode, use **Ctrl+Z** to undo and **Ctrl+Y** to redo an edit. This covers appending points, inserting points on segments, moving and deleting points, including removing the last point and restoring the automatic route. A complete drag counts as one action. Simply selecting a point does not create a history entry.

History follows edits across routes in the window and returns to the affected destination. A new edit after undo clears the redo history. Up to 100 actions are kept in memory; history is not saved in the project and is reset when choosing another saved region. Routes are recalculated after undo or redo. In text fields, Ctrl+Z and Ctrl+Y retain their text-editing behaviour.


## Distinguish map operations in the export log — 46.218

The log now distinguishes **“Creating the custom region map: [name]”** from **“Adapting a game map for 768-sized islands: [file]”**. For a custom region, it displays the region name instead of the game container filename used to build its independent map.

To add only a non-768 Large island to the game pools, select the game-region destination. This export does not trigger map adaptation. The adapted-map preview checkbox concerns 768 adaptation; for a custom region, use the 2D island view in its creation window.


## Move the arrival point at the destination region — 46.219

Select the route and enable route editing, then drag the green **Arrival** marker at the endpoint in the second region. It turns orange when selected. This moves the route endpoint without moving the trading post or changing that region’s other connections.

The new position is used as the outbound arrival and the return departure. It is saved in the project and used during export. **Ctrl+Z / Ctrl+Y** undo and redo the move. Restoring the automatic route also restores its original arrival point. The arrival can be moved but not deleted. Keep it at sea on the navigable side of the trading post: obstacle checks remain active, and an invalid position turns the route red and blocks its export.


## Move the departure without moving the trading post — 46.220

Select a route, enable route editing, then drag the green **Departure** marker on the created-region side. The marker turns orange when selected. Each route has its own departure point: moving it changes neither the trading post nor the endpoints of other routes.

This position is used for the outbound departure and the return arrival. It is saved in the project and used during export. **Ctrl+Z / Ctrl+Y** undo and redo the move; a complete drag counts as one action. Restoring the automatic route restores both original endpoints and the automatic points. Departure and Arrival can be moved but not deleted. Keep them at sea on the navigable side of the trading posts: obstacle checks remain active.


## World Machine template and relief — 46.221

The bundled template is updated with secondary ridges, wider ravines and relief on rounded summits. Import the **raw GLB** alongside `<name>_weights.png` and `<name>_relief.png` from the **same export**, in the same folder. Relief uses linear 16-bit grayscale. Import rereads the files and rebuilds the prepared package; opening an older project intentionally preserves its saved sources and edits.

Heights are absolute: `q × 460.8 / 65535 − seaLevel`, with no normalization or vertical scaling. Distant meshes and height pages are filtered according to their resolution, so fine details can be attenuated at a distance. Filtering remains unchanged in this version. Regeneration preserves mesh edits relative to the reference relief rather than reimporting the raw relief on export. Reimporting an island starts a new import and should not be used to update an already edited project.
