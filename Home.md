# GuidePost Wiki

A World of Warcraft addon that tracks achievement progress and guides players through completions zone by zone, with TomTom waypoints.

**Current version:** v2.6.0  
**Repository:** [GuidePost on GitHub](https://github.com/roameeo/GuidePost)

---

## Who's Working on What

| Person | Focus |
|---|---|
| Stormy | Achievement database, core logic, data integrity |
| Pranavius | UI, core logic, data integrity |

---

## Pages

- [[Known Issues]]
- [[Features In Progress]]
- [[Achievement Data Notes]]
- [[UI Notes]]

---

## Quick Notes

- Horde-specific achievements are a work in progress as of v2.4.0; faction filtering is automatic
- Unobtainable Feats of Strength are skipped; dungeon/raid achievements are kept
- Namespace: `GuidePost`
    - As of `2.6.0`: Updated from global namespace `GuidePostNS` to using the provided addon namespace. Modern standard practice is to utilize this pre-generated table rather than declaring a global variable to avoid polluting the global namespace.
    - Documentation: [Using the AddOn namespace](https://warcraft.wiki.gg/wiki/Using_the_AddOn_namespace)
- Required dependency: TomTom