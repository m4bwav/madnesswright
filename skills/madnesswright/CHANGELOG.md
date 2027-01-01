# Changelog: madnesswright

Every change to [SKILL.md](SKILL.md) and its companions, newest first, each with the reason. Reasons cite findings in [RESEARCH.md](RESEARCH.md) (`R-`), lessons in [LEARNINGS.md](LEARNINGS.md) (`L-`), and test runs in [TESTS.md](TESTS.md) (`T-`). State in `evergreen.json`. Protocol: MAINTENANCE.md.

Entry shape: `### C-YYYYMMDD-n · date · one-line summary`, then `because:` (IDs or "user request"), `files:` (file and section), and a sentence on what changed. Cite section headings, not line numbers.

### C-20270101-1 · 2027-01-01 · which of many mods crashes the game
- because: simulated on the mod lists of 25 public modpacks (modwright R-20270101-1): trying the halves alone names an innocent mod for 83 to 95% of the pairs that only crash together; half off and the rest on found a guilty one every time
- files: references/troubleshooting.md (item 10)
- The list had no step for a crash with many mods on. Not yet tried on a crash in this game.

### C-20261221-1 · 2026-12-21 · where MadCard Maker is hosted; missing subscribed items
- because: R-20261221-1
- files: SKILL.md (Step 3), references/sources.md (Community), references/troubleshooting.md (item 2), RESEARCH.md (Open questions, Search plan)
- The Master Doc no longer links the MCM download, so the skill points at the Discord channel. Troubleshooting gains a first check for a subscribed item that never shows up.

### C-20261205-1 · 2026-12-05 · shorter description; Step 6 to references/workshop.md
- because: user request (token budget clean-up; scripts/budget.py rated these yellow)
- files: SKILL.md (description, Step 6); references/workshop.md (new)
- Description 1000 to 644 characters with the same triggers and boundaries (tokenwright-catalog `tidy.py check`). Step 6 text moved verbatim; SKILL.md keeps the change-notes and credentials rules and a pointer.

### C-20261116-3 · 2026-11-16 · scene-lint S24 by world height
- because: user request (Nexus Prominence build zzj: S24 reported nothing on a map with three walkable decks, since local Y > 1 never holds for a deck under its room)
- files: scripts/staging.py (raised_floor_check), tests/test_mpn.py (RaisedFloorCheck)
- Heights are world origins against the room's lowest Floor; PathBlock only asked for at a 2-unit rise or more. SKILL.md unchanged.

### C-20261116-2 · 2026-11-16 · scene-lint S26 coplanar faces, S27 narrow gaps
- because: user request (the requester's seven glitch shots of Nexus Prominence build zzg: flickering stripes, papers and skyline, and two blocks with no way between them; "one of the plugins needs an intersection check")
- files: scripts/geometry.py (new: coplanar_check, narrow_gap_check, world poses from the scene file), scripts/mpn.py (scene-lint, --coplanar-eps, --player-width), tests/test_mpn.py (CoplanarCheck, NarrowGapCheck)
- New warnings and info; SKILL.md unchanged. Kept in its own module for the script budget.

### C-20261116-1 · 2026-11-16 · scene-lint S25 solid slopes
- because: user request (a player's report on Nexus Prominence build zza: "I couldn't get up the little ramp")
- files: scripts/staging.py (solid_slope_check), scripts/mpn.py (scene-lint), tests/test_mpn.py (SolidSlopeCheck)
- New info list and warning; SKILL.md unchanged.

### C-20261112-6 · 2026-11-12 · AddonGroup TetherTo, official transcripts and Event sheet links
- because: user request (technique harvest); ai-docs/notes/2026-11-12f-madness-technique-harvest.md items 72-80
- files: references/madcards.md (new "AddonGroup TetherTo"); references/sources.md (Community)
- Official sheet or developer commit text, unverified in game; SKILL.md unchanged.

### C-20261112-5 · 2026-11-12 · Beta character traits
- because: user request (technique harvest); ai-docs/notes/2026-11-12e-madness-technique-harvest.md item 66
- files: references/madcards.md (new "Character traits from the beta tools")
- Beta-only commit messages, names unconfirmed, unverified in game; SKILL.md unchanged.

### C-20261112-4 · 2026-11-12 · MCM reskins, bundle logs, load-order colours, Asset Viewer link
- because: user request (technique harvest); ai-docs/notes/2026-11-12d-madness-technique-harvest.md items 56, 57, 59
- files: references/madcards.md (new "Reskins and asset logs in MCM"); references/troubleshooting.md (new "MCM load-order colours"); references/sources.md (SAV)
- Single sources, unverified in game; SKILL.md unchanged. Also restores the entry-shape line.

### C-20261112-3 · 2026-11-12 · Load order, DLL-swap mods, broken careers, debug mode, uploader icon, Master Document
- because: user request (technique harvest); ai-docs/notes/2026-11-12c-madness-technique-harvest.md items 46, 50-54
- files: references/troubleshooting.md (four new sections); references/sources.md (uploader icon rules, NotEnoughMadness org, Master Document)
- Community sources, unverified in game; SKILL.md unchanged.


### C-20261112-2 · 2026-11-12 · Text tags, origin descriptions, MCM card types, subscribed mod folder
- because: user request (technique harvest); ai-docs/notes/2026-11-12b-madness-technique-harvest.md items 29-30, 41-43
- files: references/madcards.md (new "Text, origins and card types"); references/troubleshooting.md (new "Editing a subscribed mod"); references/sources.md (MPN-Modders line)
- Community guide content, unverified in game; SKILL.md unchanged.

### C-20261112-1 · 2026-11-12 · Pointer to custom animation clips
- because: user request (technique harvest, items 20-21)
- files: SKILL.md (routing list, new art)
- The new-art route names madnesswright-modtools' references/animation-events.md for attack clips and frame-fired effects.

### C-20261111-1 · 2026-11-11 · Workshop updates replace the gallery
- because: user request (owner, 2026-11-11: the item still showed the old levels)
- files: SKILL.md (Workshop section)
- Steam add-preview only adds; remove old previews (RemoveItemPreview, highest index first), re-add the video, check the live page.

### C-20261025-1 · 2026-10-25 · Workshop updates get real change notes
- because: user request (three Director updates showed only "Update" on the Change Notes tab)
- files: SKILL.md (Step 6: share it), examples/WorkshopUpload (change-notes file, refuses an update without one)
- Step 6 says every update carries the version and what changed for the player, and where to write it with or without the bundled uploader.

### C-20261018-2 · 2026-10-18 · Workshop uploader's new home and its quirks
- because: R-20261018-2
- files: SKILL.md (Workshop), references/sources.md
- Points at examples/WorkshopUpload, a no-prompt uploader. The uploader repo moved; the skill names the dotted content-folder quirk and that uploads go through the logged-in Steam client.

### C-20261018-1 · 2026-10-18 · Gear-icon check, redeploy while running, log stacks and card lines
- because: R-20261018-1 (first beta launch), T-20261018-1 in madnesswright-modtools (a crash whose cause was in the stack frames `log` did not show)
- files: SKILL.md (Step 5, enabling), scripts/mpn.py (log: `stack` on exception lines, `mods_log.cards` from OVERRIDE/FAILED lines, the from-bytes assembly line is noise), tests/test_mpn.py (real beta 2.20.a log shapes)
- The owner looked for the gear icon on the release build, which deletes it; the skill now says so. `log` shows the frames that name the method that threw and which cards the game applied.


### C-20261017-5 · 2026-10-17 · Doc corrections found by the wiki run
- because: the wiki verification run of 2026-10-17 (ai-docs/notes/2026-10-17-github-wiki.md, inaccuracies 1, 3, 4)
- files: scripts/mpn.py (docstring), references/troubleshooting.md (item 2), references/madcards.md (What a card is)
- `--strict` goes before the command name; check-mod does not detect a nested folder; the loader also accepts Stage_CAMPAIGN and an Item list.

### C-20261017-4 · 2026-10-17 · Route level and map requests to madnesswright-scenes
- because: T-20261017-4 (madnesswright-scenes 0/6 on its trigger runs; the hub and modtools took them)
- files: SKILL.md (description)
- The routing sentence now sends any level, map, Playground scene, .sobj, stage, arena or campaign request to madnesswright-scenes; `.json` cards are described as the container format and the log as Mods/mods.log.

### C-20261017-3 · 2026-10-17 · Loader facts from the real game: mods.log, enabled.txt, info.json, card formats
- because: R-20261017-9
- files: SKILL.md (description, Step 2, Step 3, Step 5, Step 6), references/troubleshooting.md (rewritten), references/madcards.md (What a card is, Two file formats, info.txt), scripts/mpn.py (where, check-mod, log), tests/test_mpn.py
- The mod log is `Mods/mods.log`; `where` and `log` report it, `enabled.txt` and the build from Player.log; `log` parses the enabled-mod and Harmony lines and drops clean-launch noise. `check-mod` accepts info.json, requires Description, errors on bare cards in `.json` and unknown `.txt` Types, warns on unknown `.json` lists and near-miss Roots, and only warns on curly double quotes in `.txt` cards. Colour syntax confirmed.

### C-20261017-2 · 2026-10-17 · where reports an unfinished download; shorter description
- because: T-20261017-2 (a tester found a Steam manifest with 0 bytes downloaded that `where` reported as a normal install), budget.py yellow on description length
- files: scripts/mpn.py (find_install, cmd_where), SKILL.md (description)
- `where` now returns `fully_installed` and `download` from StateFlags and the byte counts, and says to finish the install first; the description dropped the studio and app id to get under 950 characters.

### C-20261017-1 · 2026-10-17 · Created as an evergreen unit
- because: user request
- files: SKILL.md, RESEARCH.md, LEARNINGS.md, evergreen.json (skills: also TESTS.md and evals/evals.json)
- Initial version. Tier `moderate`, interval 30d. See R-20261017-1 for the research basis; the first test run, for a skill, is logged in TESTS.md.
