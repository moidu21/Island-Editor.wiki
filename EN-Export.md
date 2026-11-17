# Saving and exporting

Anno1800IslandTool **46.218**

**Save ZIP** retains an editable project. **Export for the game** builds a mod containing only game-required files: templates, GLBs and other working files are excluded. `IslandEditor` data is removed from exported `modinfo.json`, and `assets.xml` is written without an initial XML declaration.

## Destination

Choose **New mod**, **Add to a mod folder**, or **Add to a mod ZIP**. The selected mode is green. An existing mod is backed up before merging; its other files and information are preserved. New-region naming distinguishes islands and sessions, with an `Islands/Session` category in mod information.

The GUID must be positive, unused and within your reserved range. For example, `2122389000` has ten digits; `21223890000` has eleven and exceeds `2147483647`. Additional region identifiers must also be available. The editor cannot certify your community range reservation.

## Pools and large islands

Random pool registration uses the category matching island size. **Adapt game regions for 768 islands** acts only for a 768 island when the adaptation is not already present. Other sizes do not resize base-game regions. Without adaptation, a 768 island needs compatible slots to appear.

The 2D review option lets you inspect adapted variants, move or remove editable slots, and add mod islands at fixed positions. Protected map elements remain protected. Unspecified resources and fertilities remain random. See [Regions and navigation](EN-Regions).

## Progress

Non-blocking warnings do not prevent mode selection. The log shows export progress; resolve blocking errors before retrying. A waiting panel remains visible while the world map is prepared. After a successful new-mod export, the ZIP opens automatically. A new game is required to use new layouts and sessions.


## Distinguish map operations in the export log — 46.218

The log now distinguishes **“Creating the custom region map: [name]”** from **“Adapting a game map for 768-sized islands: [file]”**. For a custom region, it displays the region name instead of the game container filename used to build its independent map.

To add only a non-768 Large island to the game pools, select the game-region destination. This export does not trigger map adaptation. The adapted-map preview checkbox concerns 768 adaptation; for a custom region, use the 2D island view in its creation window.
