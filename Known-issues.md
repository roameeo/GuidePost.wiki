# Known Issues

## Active

- **Dragon Isles coordinate placeholders** -- All v2.6.0 Dragon Isles entries
  use `{x=50.0, y=50.0}` and need a full in-game verification pass
- **Tour of Duty: The Azure Span** -- Achievement ID unconfirmed; entry not
  yet added
- **Shattrath City skyriding races [18679-18687]** -- mapIDs pending
  in-game confirmation
- **Dalaran (Northrend) Underbelly Rat** (Pest Control) -- mapID ~502 needs
  in-game verify
- **Coordinate accuracy** -- Some older zone entries may need a verification
  pass to confirm x/y coords are correct

## Recurring Bug Pattern to Watch For

- **`GameTooltip:SetText` boolean gotcha** -- WoW's C API requires numeric
  floats, not booleans, for the `wrapText` argument. Always pass `1` not
  `true`. Has bitten us multiple times across MainFrame.lua.

## Recently Fixed

- Deprecated `WORLD_MAP_UPDATE` event removed (was a no-op)
- `GameTooltip:SetText` fixed in 7+ tooltip call sites (v2.4.1, v2.4.3)
- Duplicate and wrong-ID achievement entries cleaned up (v2.4.1)
- Outland exploration achievement IDs corrected (v2.5.0)