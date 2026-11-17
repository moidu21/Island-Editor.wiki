# Regions and navigation

Anno1800IslandTool **46.221**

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


## Map controls and navigation — 46.212

The 3D world map uses the editor’s controls: **right drag to rotate**, **middle drag to pan**, and **mouse wheel to zoom**. Left click places or moves the trading post.

On the 2D map, use the wheel or **+ / −** to zoom up to 800%, middle drag to pan the enlarged view, and **Fit whole map** to return to the overview. Islands remain movable at every zoom level.

**Place ship starting point** activates manual placement: click in free sea. The blue marker indicates the map template point; **Escape** cancels placement. **Choose starting point automatically** clears the manual choice and finds a free position. These controls do not create ships or determine every arrival point for transfers between regions.

The **Destination** list and **Exit** selection control the exit edge toward a region. **Automatic exits** restores the suggested directions.

Expedition and unlock markers are no longer treated as physical trading posts. All detected regions must have a valid connection before export. If a placement is genuinely impossible, valid routes remain visible and the blocked destination is identified; no route crossing land or another trading post is exported to bypass the error.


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


## Move the arrival point at the destination region — 46.219

Select the route and enable route editing, then drag the green **Arrival** marker at the endpoint in the second region. It turns orange when selected. This moves the route endpoint without moving the trading post or changing that region’s other connections.

The new position is used as the outbound arrival and the return departure. It is saved in the project and used during export. **Ctrl+Z / Ctrl+Y** undo and redo the move. Restoring the automatic route also restores its original arrival point. The arrival can be moved but not deleted. Keep it at sea on the navigable side of the trading post: obstacle checks remain active, and an invalid position turns the route red and blocks its export.


## Move the departure without moving the trading post — 46.220

Select a route, enable route editing, then drag the green **Departure** marker on the created-region side. The marker turns orange when selected. Each route has its own departure point: moving it changes neither the trading post nor the endpoints of other routes.

This position is used for the outbound departure and the return arrival. It is saved in the project and used during export. **Ctrl+Z / Ctrl+Y** undo and redo the move; a complete drag counts as one action. Restoring the automatic route restores both original endpoints and the automatic points. Departure and Arrival can be moved but not deleted. Keep them at sea on the navigable side of the trading posts: obstacle checks remain active.
