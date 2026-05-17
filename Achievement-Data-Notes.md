# Achievement Data Notes

## Ground Rules

- Horde-specific achievements are a work in progress as of v2.4.0; faction
  filtering is automatic — use the `faction` field to tag entries
- Unobtainable Feats of Strength are skipped; dungeon and raid achievements
  are kept
- Always check Achievements.lua before building new entries -- zones may
  already be populated
- criteriaIndex values must be verified in-game with `/gp criteria <id>`
  before being set; leave as nil until confirmed

## Structure

- Entries live in `GP.Data.Achievements` (`GP` is the addon namespace,
  populated via `select(2, ...)` in `data/Achievements.lua`)
- Top-level fields: `id`, `name`, `category`, `zone`, `mapID`, `faction`
  (optional — `"Alliance"` or `"Horde"`; omit for neutral/cross-faction)
- Each step uses: `index`, `desc`, `npc`, `coords` (`{x, y}`), `mapID`,
  `criteriaIndex`
- MapIDs are sourced from in-game via `/gp mapid`
- World Events achievements use `zone = "World Events"` to group together
  in the list
- Horrific Vision achievements are filed under Dornogal (The War Within
  entry point)

## Scanning Workflow

1. Use `/gp scan <zone>` to find achievement IDs for a zone
2. Open the in-game Achievements panel, filter/search as needed, then run
   `/gp dump` (current zone) or `/gp dump <zone>` to generate Lua stubs
   directly into `GuidePostDB.exportBuffer` in the SavedVariables file
3. Use `/gp criteria <id>` to dump criteria and index numbers for each achievement found
  in stubs
4. Use `/gp mapid` while standing in the zone to confirm the correct mapID
5. Share screenshots with the team to build Lua entries in bulk

## Known Data Pitfalls

- Wrong achievement IDs are a recurring issue -- always verify IDs in-game
  before committing entries
- MapID mismatches have caused waypoint errors in the past; double-check
  with `/gp mapid` on location
- In-game statistics are also counted as achievements, so when fetching achievement data it is important to ensure these are filtered out by checking the `isStatistic` value returned for each achievement (see [GetAchievementInfo docs](https://warcraft.wiki.gg/wiki/API_GetAchievementInfo))