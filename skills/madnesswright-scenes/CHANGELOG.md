# Changelog: madnesswright-scenes

Every change to [SKILL.md](SKILL.md) and its companions, newest first, each with the reason. Reasons cite findings in [RESEARCH.md](RESEARCH.md) (`R-`), lessons in [LEARNINGS.md](LEARNINGS.md) (`L-`), and test runs in [TESTS.md](TESTS.md) (`T-`). State in `evergreen.json`. Protocol: MAINTENANCE.md.

### C-20261205-1 · 2026-12-05 · shorter description; build recipes and spawner sections split out
- because: user request (token budget clean-up; scripts/budget.py rated these yellow)
- files: SKILL.md (description, Step 3, Step 5); references/build-recipes.md (new); references/spawners-and-beta.md (new); references/scenetools-rules.md (spawner and beta sections moved)
- Description 986 to 738 characters, triggers kept. Map-from-video, overlap check and headless build moved verbatim to build-recipes.md; "Spawns, doors and moving parts", "Squad_Spawner fields", "How a Squad_Spawner fires" and "Beta SceneTools additions" moved verbatim to spawners-and-beta.md, with pointers left behind. Entries before C-20261114-r6 moved to ai-docs/archive/scenes-changelog-2026-11-11-to-16.md.

### C-20261119-a · 2026-11-19 · encounter plan: timer, threat, treat; difficulty lever order
- because: user request (book learnings round 6: ICRPG Core p. 85-87, Kobold Guide to Gamemastering p. 135-136)
- files: references/encounter-design.md (Plan per room, Playtest checklist)

### C-20261117-a · 2026-11-17 · timed spikes verified in play
- because: user request (played in Nexus Prominence zzl)
- files: references/scenetools-rules.md

### C-20261116-c · 2026-11-16 · raised floors: any-direction ramp, waypoint lift, fake null
- because: user request (Nexus Prominence build zzj, the requester's "no ramp up to the pylons, no steps next to a door")
- files: references/raised-floors.md (Built so far)
- Editor-side; the two new walkable pieces are unplayed.

### C-20261116-b · 2026-11-16 · scene-lint S26 coplanar faces, S27 narrow gaps
- because: user request (the requester's glitch shots of Nexus Prominence build zzg)
- files: references/scenetools-rules.md (S26, S27); scripts/geometry.py (madnesswright skill)
- Editor-side checks; the fixes they led to in zzh are unplayed.

### C-20261116-a · 2026-11-16 · learning: film structures clear side doors
- because: L-20261116-1 `film-structures-clear-side-doors` (Nexus Prominence builds zze and zzf failed the door gate on first pass with corner pieces)
- files: LEARNINGS.md

### C-20261115-a · 2026-11-15 · scene-lint S22 outrun squads; cap claim corrected
- because: a player's report on Nexus Prominence build zu (backup met only on walking back); decompiled Squad_DataAssigner.Update, Wave_Manager.CheckReadyToSpawn, Wave_Tandem.CanSpawnWithoutBreachingMax
- files: references/scenetools-rules.md (S22, the cap, the timer); scripts/staging.py and mpn.py (madnesswright skill); tests/test_mpn.py
- Corrects the 2026-11-14 claim that placed enemies hold back a first squad. Editor-side; the fix is unverified in game.

### C-20261114-r9 · 2026-11-14 · scene-lint S21 sample wall mesh still drawn
- because: Nexus Prominence ten rounds, round 9 (the Playground room, second pass); decompiled Room_Main.MakeChildrenVisible (lights, terrain, backgrounds only)
- files: references/scenetools-rules.md (S21); scripts/staging.py (madnesswright skill)
- Editor-side; a hidden room renderer in play is backed by the 4th wall, hidden the same way in played builds.

### C-20261114-r6 · 2026-11-14 · scene-lint S19 enemy staging, S20 FixedInPlace freeze
- because: Nexus Prominence ten rounds, round 6 (every room the same fight); decompiled Converter_Marker, Char_DataAssigner, AI_Modules.M_SniperCamp, Controller_NPC behaviour-to-module map
- files: references/scenetools-rules.md (S19, S20); scripts/staging.py (madnesswright skill)
- Editor-side; whether the behaviours read in play is unverified.

Entry shape: `### C-20261114-r5 · 2026-11-14 · scene-lint S18 box share
- because: Nexus Prominence ten rounds, round 5 (care and appeal); build zo log measured six code-made OBJ props imported 1:1
- files: references/scenetools-rules.md (S18); scripts/mpn.py box_share_check (madnesswright skill)
- Editor-side measure; how players read it is unverified.

### C-YYYYMMDD-n · date · one-line summary`, then `because:` (IDs or "user request"), `files:` (file and section), and a sentence on what changed. Cite section headings, not line numbers.

Older entries (2026-11-11 to 2026-11-16, kept out of the installed folder): [ai-docs/archive/scenes-changelog-2026-11-11-to-16.md](../../ai-docs/archive/scenes-changelog-2026-11-11-to-16.md); earlier ones: [scenes-changelog-to-2026-11-11.md](../../ai-docs/archive/scenes-changelog-to-2026-11-11.md).
