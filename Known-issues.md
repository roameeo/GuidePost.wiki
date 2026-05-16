# Known Issues

## Currently in the works
- **Rest In Pistons** - showing under Pet Battles instead of Battle for Azeroth exploration achievement
- **Tracked achievement visibility** - tracked achievements not showing in All Objectives panel
- **Zone dropdown** - dropdown should list all zones. Currently only show Current Zone and All.


## Data Verification Needed

- **Shattrath City skyriding races [18679-18687]** — mapIDs are pending
  in-game confirmation
- **Dalaran (Northrend) Underbelly Rat** (Pest Control) — mapID ~502 needs
  in-game verify
- **Coordinate accuracy** — some zone entries may need a verification pass
  to confirm x/y coords are correct



## Recurring Bug Pattern to Watch For

- **`GameTooltip:SetText` boolean gotcha** — WoW's C API requires numeric
  floats, not booleans, for the `wrapText` argument. Always pass `1` not
  `true`. Has bitten us multiple times across MainFrame.lua.

## Recently Fixed

- Deprecated `WORLD_MAP_UPDATE` event removed (was a no-op)
- `GameTooltip:SetText` fixed in 7+ tooltip call sites (v2.4.1, v2.4.3)
- Duplicate and wrong-ID achievement entries cleaned up (v2.4.1)