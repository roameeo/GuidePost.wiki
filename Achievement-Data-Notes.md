# Achievement Data Notes

## Ground Rules

- Horde-only achievements are skipped for now
- Unobtainable Feats of Strength are skipped; dungeon and raid achievements
  are kept
- Always check Achievements.lua before building new entries -- zones may
  already be populated
- criteriaIndex values must be verified in-game with `/gp criteria <id>`
  before being set; leave as nil until confirmed

## Structure

- Entries live in `AchievementGuideNS.Achievements`
- Each step uses `criteriaIndex`, x/y coordinates, `npcName`, and category tags
- MapIDs are sourced from in-game via `/gp mapid`
- World Events achievements use `zone = "World Events"` to group together
  in the list
- Horrific Vision achievements are filed under Dornogal (The War Within
  entry point)

## Scanning Workflow

1. Use `/gp scan <zone>` to find achievement IDs for a zone
2. Use `/gp criteria <id>` to dump criteria and index numbers
3. Share screenshots with the team to build Lua entries in bulk

## Known Data Pitfalls

- Wrong achievement IDs are a recurring issue -- always verify IDs in-game
  before committing entries
- MapID mismatches have caused waypoint errors in the past; double-check
  with `/gp mapid` on location