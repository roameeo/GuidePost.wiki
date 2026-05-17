# UI Notes

## Architecture

The UI was fully reworked from monolithic Lua files to a FrameXML approach in version `2.6.0` — each
panel is an XML template paired with a Lua Mixin file. Reusable scroll frame and
list item templates live under `ui/Templates/`.

Cross-panel communication uses `EventRegistry` callbacks:

| Event | Trigger |
|---|---|
| `GuidePost.AchievementSelected` | User clicks an achievement in the list |
| `GuidePost.ToggleTracking` | Achievement tracked or untracked |
| `GuidePost.UpdateScope` | Scope setting changed in Settings panel |
| `GuidePost.RefreshZoneSuggestions` | Player enters a new zone |

## Current UI State

### Notes
- Draggable divider between list and details panels was removed in `2.6.0` (due to improved
  UI responsiveness, it felt as though the divider was no longer necessary; Potential
  candidate to add back in a future update.)
- Achievement list groups by zone with collapsible headers; collapsed
  state persists between sessions
  - Progress bar shows "Completed!" at 100%
- Settings panel accessible via gear icon in the title bar or `/gp settings`
- Achievement Scope selector: Account/Warband, Character, Guild (Guild
  reserved for future use)
- Auto-scan capability on zone change using a settings toggle
- Settings save to `GuidePostDB.settings`


### Main Window
- Draggable; snaps to screen bounds on drag stop so it can't be lost off-screen
- Window size and position persist to `GuidePostDB` (windowX, windowY, windowW, windowH)
- Close button saves x, y, w only — intentionally skips h to avoid height issues when
  maximizing after a minimized session
- Zone suggestion count shown in the title bar summary when minimized, updated via `GuidePost.RefreshZoneSuggestions`
- Minimize button uses `128-RedButton-Plus/Minus` atlas textures; resize grip
  auto-maximizes before resizing if the window is minimized
- Closes with ESC (registered in `UISpecialFrames`)

### Achievement List Panel
- Search box filters by name, category, or zone in real-time; placeholder: "Search by name"
- Filters use `UIDropDownMenu` dropdowns: Category, Status (`All` / `In Progress` /
  `Not Started` / `Completed`), Zone (`All` / `Current Zone`)
- Low-Hanging Fruit checkbox sorts by completion percentage descending
- All filter state persists in `GuidePostDB.filters`
- Three sections, each de-duped (an achievement only appears in the highest-priority section):
  - **Tracked** (green header) — per-character, stored in `GuidePostCharDB.tracked`
  - **In This Zone** (blue header) — current zone suggestions, excludes already-tracked
  - **All** (gold zone headers) — remaining, grouped by zone, collapsible; collapsed state
    persists in `GuidePostDB.collapsedZones`
- Auto-discovered achievements (from `/gp scan`) display a yellow `[?]` suffix
- Progress shown as `done/total` criteria or a checkmark atlas when complete
- Completed achievements display in grey with a checkmark

### Detail Panel
- Achievement selection is event-driven via `GuidePost.AchievementSelected`
- Track button label: **Track + Waypoint** (untracked) / **Untrack** (tracked);
  hidden when achievement is completed
- Progress bar shows completion percentage or "Completed!" at 100%
- Steps use `GuidePostDetailsStepTemplate`:
  - Completed steps show a green background tint and checkmark atlas in the index position
  - Waypoint button hidden for completed steps
  - NPC label shown when `step.npc` is set

### Settings Panel
- Accessible via gear icon in the main frame title bar or `/gp settings`
- Title: "GuidePost • Settings"; closes with ESC (registered in `UISpecialFrames`)
- Achievement Scope radio buttons: Account/Warband, Character, Guild (Guild disabled
  until guild achievements are added to the database)
- Auto-scan on zone change toggle — saves to `GuidePostDB.settings.autoScan`
- All settings save to `GuidePostDB.settings`

## Minimap Button

- Custom icon; orbits the minimap edge on drag; angle saves to `GuidePostDB.minimapAngle`
- Radius calculated dynamically from `Minimap:GetWidth()`
- Repositions automatically when minimap is resized in Edit Mode
- Tooltip shows "Click to open/close" and "Drag to reposition" hints, plus tracked
  achievement count if any are being tracked

## Key Files

| File | Responsibility |
|---|---|
| `ui/Frames/GuidePostFrameMixin.lua` | Main window — drag, snap, minimize, close |
| `ui/Frames/GuidePostListPanelMixin.lua` | Achievement list, filters, search, sections |
| `ui/Frames/GuidePostDetailPanelMixin.lua` | Step detail view, track button, progress bar |
| `ui/Frames/GuidePostMinimapButtonMixin.lua` | Minimap button behavior and positioning |
| `ui/Frames/GuidePostSettingsPanelMixin.lua` | Settings panel, scope selector, auto-scan |
| `ui/Templates/` | Reusable scroll frame and list item templates |

Each `.lua` file has a paired `.xml` that defines the frame hierarchy and template
inheritance.

## Patterns & Gotchas

- `GP.EnsureDatabase(dbName, defaults)` forward-fills any missing keys into an existing
  SavedVariables table (one level deep); call it before accessing `GuidePostDB` or
  `GuidePostCharDB` to guarantee defaults are present
- Close button deliberately omits saving `windowH` — saving height on close causes
  display issues when maximizing from a minimized state
