# Changelog: madnesswright-modtools

Every change to [SKILL.md](SKILL.md) and its companions, newest first, each with the reason. Reasons cite findings in [RESEARCH.md](RESEARCH.md) (`R-`), lessons in [LEARNINGS.md](LEARNINGS.md) (`L-`), and test runs in [TESTS.md](TESTS.md) (`T-`). State in `evergreen.json`. Protocol: MAINTENANCE.md.

Entry shape: `### C-YYYYMMDD-n · date · one-line summary`, then `because:` (IDs or "user request"), `files:` (file and section), and a sentence on what changed. Cite section headings, not line numbers.

### C-20261221-1 · 2026-12-21 · pin Harmony 2.4.2; decompile strangers' DLLs with care
- because: R-20261221-1
- files: references/harmony.md (Project file, Tools), RESEARCH.md (Open questions, Search plan)
- NuGet's newest Harmony is past the copy the game ships, and ILSpy 11.3's notes warn about decompiling untrusted code on Windows. SKILL.md unchanged.

### C-20261205-1 · 2026-12-05 · shorter description; game-recipes split
- because: user request (token budget clean-up; scripts/budget.py rated these yellow)
- files: SKILL.md (description, Step 5 pointer); references/game-recipes.md; references/game-recipes-levels.md (new); references/harmony.md (link)
- Description 963 to 723 characters, triggers kept. Levels, Playground lists and enemy-arrival recipes moved verbatim to game-recipes-levels.md. Entries before C-20261111-1 moved to ai-docs/archive/modtools-changelog-to-2026-10-23.md.

### C-20261119-1 · 2026-11-19 · decomp.py text: find a patch target by its label
- because: user request (book learnings round 6: Cano, Game Hacking, ch. 5)
- files: scripts/decomp.py, SKILL.md (Step 5), references/game-recipes.md (Look things up); TESTS.md runs T-20261022-1 to -6 moved to ai-docs/archive to stay under the size budget.

### C-20261114-1 · 2026-11-14 · SpawnFromDoor vs door-squad timing
- because: user request (Nexus Prominence ten rounds, round 8 decompiled check)
- files: references/game-recipes.md (When a scene's enemies arrive)
A placed walker enters on room entry, and a squad waits for its requirement and then its timer. Recorded from the decompiled code.

### C-20261112-6 · 2026-11-12 · RunDynamicMethod float and vector arguments
- because: user request (technique harvest); ai-docs/notes/2026-11-12g-madness-technique-harvest.md item 82
- files: references/harmony.md ("Calling your code from a scene Event")
- Official sheet text, unverified in game; SKILL.md unchanged.

### C-20261112-5 · 2026-11-12 · BuffEvent, DoTEvent, RunDynamicMethod bridge
- because: user request (technique harvest); ai-docs/notes/2026-11-12f-madness-technique-harvest.md items 72-80
- files: references/animation-events.md (Animation Events table); references/harmony.md (new "Calling your code from a scene Event")
- Official sheet or developer commit text, unverified in game; SKILL.md unchanged.

### C-20261112-4 · 2026-11-12 · Attachments, reskin materials, Asset Viewer, NEM file loading, FMOD details
- because: user request (technique harvest); ai-docs/notes/2026-11-12d-madness-technique-harvest.md items 55, 56, 58-60
- files: references/madobjects.md (new "Attachments", "Material reskins", "Checking a bundle"); references/harmony.md (new "Loading extra files"); references/sounds-and-fonts.md (new "More FMOD details")
- Community and stale source code, unverified in game; SKILL.md unchanged. Also restores the entry-shape line that round c's entry was pasted into.

### C-20261112-3 · 2026-11-12 · Mod Configuration Module, NEM reference repo, Traverse and Prefix recipes
- because: user request (technique harvest); ai-docs/notes/2026-11-12c-madness-technique-harvest.md items 45, 47-49
- files: references/harmony.md ("Config files" replaced, new "Reference repo and Directory.Build.props", "Traverse"); references/game-recipes.md (new "Playground lists and difficulty")
- Item 45 replaces the item 44 guess. Source-code-confirmed, unverified in game; SKILL.md unchanged.


### C-20261112-2 · 2026-11-12 · Sounds, fonts and porting references from community guides
- because: user request (technique harvest); ai-docs/notes/2026-11-12b-madness-technique-harvest.md items 27-28, 31-40, 44 (Steam guides 2664043208, 3305980802; Workshop item 3698923195)
- files: references/sounds-and-fonts.md (new); references/porting.md (new); references/animation-events.md (Pipeline scale line, new "Exporting a clip from Blender"); references/harmony.md (new "Config files"); SKILL.md (Step 2, item 2)
- FMOD banks, music loops, fonts, effect map codes (magenta/pink conflict kept flagged), import scale, armor, AltParts, melee points, icons, AssetStudio and the ModConfigs convention; all unverified in game, single-source items labelled.

### C-20261112-1 · 2026-11-12 · Custom animation clips: pipeline and Animation Events
- because: user request (technique harvest); ai-docs/notes/2026-11-12-madness-technique-harvest.md items 20-22 (official Custom Animations doc, draft)
- files: references/animation-events.md (new); SKILL.md (Step 2, item 4)
- Events list, frame-fired effects and the Blender 2.79 to FBX pipeline, each marked with the doc's confidence; the 0.45 scale and every event are unverified in game.

### C-20261111-1 · 2026-11-11 · Worked-example links point at the Director repository
- because: user request (mods moved to their own repositories)
- files: SKILL.md (Step on Harmony mods, example link); references/harmony.md; references/game-recipes.md
- The Director example moved from examples/SwapUnaware to github.com/m4bwav/mpn-director; links now go there. No behaviour change.

Older entries (2026-10-17 to 2026-10-23): [ai-docs/archive/modtools-changelog-to-2026-10-23.md](../../ai-docs/archive/modtools-changelog-to-2026-10-23.md).
