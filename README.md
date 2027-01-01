# madnesswright

![A faceless grey stick-figure grunt in a black suit and tie ragdolls mid-fall against a cartoon spray of red in a bare grey concrete room under one hanging lamp, while a workbench in the foreground holds a laptop showing lines of code and a monitor with a grey-box level blockout](https://raw.githubusercontent.com/m4bwav/madnesswright/main/.github/images/banner.jpg)

Three self-maintaining ("evergreen") skills that let an AI coding agent (Claude Code, Codex, Cursor, Copilot) mod **MADNESS: Project Nexus** and build levels for it, the way the developer intends. They also check the work before it reaches the game. Written 2026-10-17 from a research pass over the game's Steam announcements, the developer's modding docs and tool projects, and the community's tools, then checked against an installed copy of the game and its own mod loader. Every claim is dated and sourced in each skill's `RESEARCH.md`, and each skill re-checks itself on a schedule.

Full documentation, with every helper command's real output: the [wiki](https://github.com/m4bwav/madnesswright/wiki).

## What the game offers (October 2026)

Project Nexus (GIBBING TREE, LLC, Steam app 488860) has real mod support. There is no level editor inside the game. Instead:

- **Mods** are folders under `%USERPROFILE%\AppData\LocalLow\Gibbing Tree\Madness Project Nexus\Mods\`. Each holds an `info.txt`, **MadCards** (JSON data for characters, weapons, waves, stages and more), and asset bundles. You turn them on from the gear icon on the main menu. The game logs mod problems to `Mods\mods.log` (the official doc calls it `mods.txt`).
- **Levels** are Unity scenes made in the developer's **SceneTools** project, on Unity 2019.2.6f1, and exported as `.sobj`. They can be Playground rooms, multi-stage campaigns with cutscenes, or Arena Siege and Infiltration maps.
- **New art** (weapons, armor, characters with custom rigs) goes through the **ModTools** project and is exported as `.mobj`.
- **Code**: since beta v2.19.a (April 2026) the game loads Harmony 2.4.2 assemblies named in `info.txt`. No BepInEx is needed.
- Official modding only works on the **`releasebeta`** Steam branch. The developer says to back up your saves before switching.

## The skills

| Skill | Job |
|---|---|
| [`madnesswright`](skills/madnesswright/SKILL.md) | Start here. Checks the branch and backs up saves. Writes `info.txt` and MadCards in either format. Lints, deploys and enables the mod, reads the game's mod log, and shares it on the Workshop. Also tells this game apart from the Flash classic and warns off the legacy DLL-swap routes. |
| [`madnesswright-scenes`](skills/madnesswright-scenes/SKILL.md) | Levels. Covers SceneTools setup and the room, waypoint, door, spawner, zone and blocker rules. Handles the Event System, stages, campaigns and arena maps. Plans encounters from level design practice, lints the scene, then runs the build, deploy and playtest loop. |
| [`madnesswright-modtools`](skills/madnesswright-modtools/SKILL.md) | MadObjects in ModTools: axes, grip points, Weapon Animator, Character_Ref. Also Harmony assemblies, which are written only after decompiling the game's own `Assembly-CSharp.dll`, with the target framework read from its `Managed` folder. |

## Example mod

[Director](https://github.com/m4bwav/mpn-director) (its own repository since 2026-11-11) (Director, for every game mode) is a complete Harmony mod built with `madnesswright-modtools`: take control of any character (F5 to F8), and since 0.4.0 clear the room (F1), freeze everyone (F2), patrol paths (F3), idle animations (F4), guards (F9), an alert cycle (F10), saved scenes in every mode (F11) and, since 0.6.0, a menu (INSERT) with clear corpses. It shows the net48 project against the player's own game files, an `IModEntrypoint`, one component per feature, two Harmony prefixes, IMGUI windows, a pack script that makes an install zip, and a table of the bugs each playtest found and their causes in the game's code. Needs the `releasebeta` branch.

## Mods made with it

| Mod | Repository | Steam Workshop |
|---|---|---|
| Director (Harmony mod, every game mode) | https://github.com/m4bwav/mpn-director | https://steamcommunity.com/sharedfiles/filedetails/?id=3822329165 |
| Nexus Prominence (ten-room Playground map, SceneTools) | https://github.com/m4bwav/nexus-prominence | https://steamcommunity.com/sharedfiles/filedetails/?id=3837705778 |

## The helper

`skills/madnesswright/scripts/mpn.py` uses only the Python standard library (3.9+). It runs on Windows, macOS and Linux; the game itself runs on Windows, or on Linux and Steam Deck through Proton. Each command prints one JSON object and exits 0; put `--strict` before the command name (`mpn.py --strict check-mod <dir>`) to exit 1 when the result has errors. `--data-dir` and `--steam` also go before the command.

| Command | Does |
|---|---|
| `where` | Finds the Steam install, build, branch, download state, data and Mods folders, `mods.log`, the enabled list, `Player.log` and the build it ran, and the newest SceneTools and ModTools builds |
| `backup [--out DIR]` | Zips the game's data folder (careers, Mods, settings) |
| `check-mod <dir>` | Lints a mod folder: `info.txt`, curly quotes, strict `.json` against `.txt` shorthand, Filename and Type on every card, the assembly path, Workshop-id dependencies |
| `deploy <dir> [--force]` | Checks the mod, then copies it into the game's Mods folder |
| `log` | Reports the build, the enabled list, loaded mods and applied Harmony patches, and the problem lines and tail of `mods.log` and `Player.log` |
| `scene-lint <Scene.unity>` | Checks a SceneTools scene against the official docs' rules (S01-S13) and the toolkit's own (S14-S31: unused spawn doors, rooms lit alike, every enemy standing the same way, squads a player outruns, flat maps, raised floors and slopes without a ramp, flickering faces, gaps nobody fits through, spikes that never hurt); `info` counts solid pieces and enemies per room |

`skills/madnesswright-modtools/scripts/decomp.py` searches a decompiled copy of the game's code: `keys`, `find`, `callers`, and `text`, which finds a patch target by a label or log line the player sees.

When many mods are on and the game crashes, the [troubleshooting page](https://github.com/m4bwav/madnesswright/wiki/Troubleshooting) says how to find the one, or the two, that do it.

## Install

New to this? Start with [Getting started](https://github.com/m4bwav/madnesswright/wiki/Getting-Started).

Claude Code:

```
/plugin marketplace add m4bwav/madnesswright
/plugin install madnesswright@madnesswright
```

Google Antigravity: `agy plugin install https://github.com/m4bwav/madnesswright`.

Other agents: copy the folders under `skills/` into the agent's skills folder (`.agents/skills/` or `.claude/skills/`).

You install [Python 3.9 or later](https://github.com/m4bwav/madnesswright/wiki/Install-Python), [Unity 2019.2.6f1](https://github.com/m4bwav/madnesswright/wiki/Install-Unity), the SceneTools and ModTools projects (from https://github.com/MPN-Modders), [a decompiler and the .NET SDK](https://github.com/m4bwav/madnesswright/wiki/Install-DotNet), and any Workshop uploader yourself. The skills never install software, and they never handle Steam credentials.

## What 1.0 means

1.0.0 (2026-11-14) marks the toolkit as complete for its three jobs: mod folders and MadCards, SceneTools levels, and Harmony code. Proven in game: deploying and enabling mods, the mod log, Harmony loading (Director), and a SceneTools map built, uploaded and played (Nexus Prominence build zj). **Unverified in game** (proven only by the linters, editor renders and the decompiled game): scene-lint S17-S27 and what they claim the player sees; code-built OBJ props and hidden sample walls drawing in the game's asset bundle; door-squad and SpawnFromDoor arrival timing from game-recipes; the ambient colour grades as the game renders them. Each stays marked unverified in its skill until a playtest confirms it.

## Limits

- The agent cannot see the game. Evidence comes from the linters, the game's own log, and what you report after a playtest.
- MadCard field names come from the MadCard Maker glossary. The skills mark any name the official docs don't show as "confirm in MCM".
- The SceneTools and ModTools projects have no license file, so nothing from them is copied here. The test fixtures are synthetic.
- Not affiliated with Gibbing Tree or Krinkels. MADNESS: Project Nexus is their game.

## Works with

- **[polywright](https://github.com/m4bwav/polywright)**: a weapon, armor piece or character that does not exist yet comes from polywright as FBX or OBJ, and `pw.py overlaps` checks a generated room's boxes for struts across doors and props in doorways.
- **[artwright](https://github.com/m4bwav/artwright)**: artwright-judge scores room renders against the reference frames, so a map's look improves on evidence, not taste.
- **[musicwright](https://github.com/m4bwav/musicwright)**: musicwright-game builds its cue list from the music row of a madnesswright campaign beat chart.
- **[fetchwright](https://github.com/m4bwav/fetchwright)**: Steam returns 429 to fast fetches, so madnesswright reads Steam pages through fetchwright.
- **[ludowright](https://github.com/m4bwav/ludowright)**: ludowright reviews the design; madnesswright makes the change in the game and holds the playtest templates.

The wiki's [Works with](https://github.com/m4bwav/madnesswright/wiki/Works-with) page describes each pairing in more detail.

## Privacy

The skills and the helper send nothing anywhere. `mpn.py` reads Steam's manifests and the game's data folder. It writes only a backup zip and, on `deploy`, the game's Mods folder. Research refreshes fetch public pages (Steam, Google Docs, GitHub).

## Development

Run `python tests/check_skills.py`, `python tests/test_mpn.py`, `python tests/test_decomp.py` and `python scripts/budget.py`. Rules for agents are in [AGENTS.md](AGENTS.md). Session notes are in [ai-docs/](ai-docs/HANDOFF.md).

License: MIT.
