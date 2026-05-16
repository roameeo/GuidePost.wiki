# UI Notes

## Current UI State

- Main window has a draggable divider between the achievement list and
  detail panels; width saves to `GuidePostDB.listWidth`
- Achievement list groups by zone with collapsible headers; collapsed
  state persists between sessions
- Completed achievements display in grey with a checkmark
- Row height is dynamic based on content length
- Progress bar shows "Completed!" at 100%
- Settings panel accessible via gear icon in the title bar or `/gp settings`
  - Achievement Scope selector: Account/Warband, Character, Guild (Guild
    reserved for future use)
  - Auto-scan on zone change toggle
  - Settings save to `GuidePostDB.settings`

## Minimap Button

- Custom icon at `GuidePost/Media/icon.png` using `SetAllPoints()`;
  background circle removed
- Button orbits the minimap edge on drag; angle saves to `GuidePostDB`
- Radius calculated dynamically from `Minimap:GetWidth()`
- Repositions automatically when minimap is resized in Edit Mode

## Key Files

- `MainFrame.lua` -- main window, list, detail panel, divider, tooltips
- `MinimapButton.lua` -- minimap button behavior and positioning

## Patterns & Gotchas

- `PopulateList` requires a forward declaration in `MainFrame.lua` before
  `CreateMainFrame()`
- Tooltip calls use `GameTooltip:SetText` -- always pass `1` not `true`
  for the `wrapText` argument