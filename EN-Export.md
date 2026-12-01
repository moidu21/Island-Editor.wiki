# Saving and exporting

Anno1800IslandTool **46.273**

[Français](FR-Export) · [English](EN-Export) · [Deutsch](DE-Export)

**Save ZIP** retains an editable project. **Export for the game** builds a mod containing only game-required files: templates, GLBs and other working files are excluded. `IslandEditor` data is removed from exported `modinfo.json`, and `assets.xml` is written without an initial XML declaration.

## Destination

Choose **New mod**, **Add to a mod folder**, or **Add to a mod ZIP**. The selected mode is green. An existing mod is backed up before merging; its other files and information are preserved. New-region naming distinguishes islands and sessions, with an `Islands/Session` category in mod information.

The GUID must be positive, unused and within your reserved range. For example, `2122389000` has ten digits; `21223890000` has eleven and exceeds `2147483647`. Additional region identifiers must also be available. The editor cannot certify your community range reservation.

## Pools and large islands

To make an island eligible for random selection, register it in the pool for its size and biome. **Small**, **Medium** and **Large** islands can be drawn for matching slots. Eligibility does not guarantee that a particular island will appear.

A **768-tile** island uses the shared pool for that size and biome. In a custom region, provide a 768 slot for a draw across compatible mods, or choose a fixed island to guarantee your own creation. Exporting a 768 island preserves the base game’s regional layouts.

For a **Large Arctic** island, the export prepares square layouts for **The Passage** with a Large slot. The selection can vary between new games. The mainland occupies the upper-left corner as on the original map. The Inuit, Nate and all four gas plateaus are present, with positions determined by the layout.

## Progress

Non-blocking warnings do not prevent mode selection. The log shows export progress; resolve blocking errors before retrying. A waiting panel remains visible while the world map is prepared. After a successful new-mod export, the ZIP opens automatically. A new game is required to use new layouts and sessions.
