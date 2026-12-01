# Regions and navigation

Anno1800IslandTool **46.273**

[Français](FR-Regions) · [English](EN-Regions) · [Deutsch](DE-Regions)

During export, choose **Create / choose a region**. The region is independent of base sessions and does not inherit their quests. Choose a name, available GUIDs, a seed and a square map with sides of 2048, 2304, 2560, 2816 or 3072.

## 3D world map

The editor provides the rendering. Click to place the trading post, move it again if needed, and adjust its rotation. Pan, zoom and recenter controls help inspect the position. Wait for loading to finish before placing the region.

Mod sessions are scanned during each preparation in supported locations: the game's `mods` folder, the Anno 1800 folder in Documents, and public `mod.io/4169/mods` downloads. The session count is not limited to four. Conditional, incomplete or unsupported definitions may produce warnings: review the detected destinations.

## 2D map

Open the 2D view to inspect and edit island positions. Small, medium and large categories use their own dimensions; a large island is not treated as a 768 island. A layout supports at most one 768 slot.

Move islands, remove slots and add compatible mod islands at fixed positions. Positions are fixed, but unspecified resources and fertilities remain random. The merchant selector lists names: select one, click **Add**, and repeat for multiple merchants. Then move their islands on the map. Pirate islands can also be added. Some characters require DLC; checks report duplicates and invalid placements.

Ship spawn and exit points are proposed automatically and can be edited. Native exits correspond to directions: several destinations may share one exit. The view does not guarantee a separate native exit for every region.

## Sea routes

The editor searches for short sea routes without forcing vanilla paths. Continents and other trading posts are obstacles; only the departure and arrival posts act as access points. Routes reach the seaward side, with slightly separated outbound and return lanes. Durations use distances and vanilla references; actual travel also depends on the game and ship. Move a position for which no valid route exists.

Save the project before export. New regions and layouts require a new game.

## Map controls and navigation
The 3D world map uses the editor’s controls: **right drag to rotate**, **middle drag to pan**, and **mouse wheel to zoom**. Left click places or moves the trading post.

On the 2D map, use the wheel or **+ / −** to zoom up to 800%, middle drag to pan the enlarged view, and **Fit whole map** to return to the overview. Islands remain movable at every zoom level.

**Place ship starting point** activates manual placement: click in free sea. The blue marker indicates the map template point; **Escape** cancels placement. **Choose starting point automatically** clears the manual choice and finds a free position. These controls do not create ships or determine every arrival point for transfers between regions.

The **Destination** list and **Exit** selection control the exit edge toward a region. **Automatic exits** restores the suggested directions.

Expedition and unlock markers are not treated as physical trading posts. All detected regions must have a valid connection before export. If a placement is genuinely impossible, valid routes remain visible and the blocked destination is identified; no route crossing land or another trading post is exported to bypass the error.

## Editing routes and their points

Both valid routes and routes with errors are editable. An invalid route appears as a **dashed red line**: a preview to correct, not a navigable path. Other routes remain visible.

1. Click a route or choose its destination, then enable **Edit selected route**. Clicks now edit route points without moving the trading post.
2. Automatic and manual points are numbered. Click a point to select it in **orange**, then drag it to move it.
3. Click a segment to insert a point between its neighbours. Click away from the path to append a point.
4. Use **Delete selected waypoint** or **Delete** while the map has focus to remove that specific point. **Remove last point** removes the final waypoint.
5. Drag the green **Departure** and **Arrival** markers to move this connection’s endpoints independently of trading posts and other routes. Endpoints cannot be deleted. Each position also serves as the corresponding endpoint of the return route. Keep them at sea on the navigable side of the trading post.
6. **Restore automatic route** restores both endpoints and recalculates automatic points. Press **Escape** or the edit button to leave edit mode.

Paths, outward/return lanes and durations are recalculated after changes. Points and endpoints are saved in the project and used for export. Land and other trading posts remain obstacles: all connections must be valid before export.

## Undo and redo

In edit mode, **Ctrl+Z** undoes and **Ctrl+Y** redoes additions, insertions, moves, deletions and automatic-route resets. A complete drag counts as one action; selecting a point creates none. History follows edits across routes and returns to the relevant destination. A new edit after undo clears redo actions. Up to 100 actions remain in memory; they are not saved in the project and are cleared when choosing another saved region. In text fields, these shortcuts act on text.

For a custom region, automatic ship placement looks for open water near an edge, favouring the seaward side of the trading post. If a manual position is rejected, move it away from islands while keeping it near the edge, or restore automatic placement.

[Island pools and The Passage](EN-Export)
