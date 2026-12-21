# Research: madnesswright-modtools

Findings that back [SKILL.md](SKILL.md). Changes they caused are logged in [CHANGELOG.md](CHANGELOG.md); procedural lessons live in [LEARNINGS.md](LEARNINGS.md); test runs and their evidence in [TESTS.md](TESTS.md); schedule and state in `evergreen.json`. Protocol: MAINTENANCE.md.

Topic: MADNESS: Project Nexus ModTools MadObjects (.mobj) and Harmony 2.4.2 assemblies loaded from info.txt. Tier `moderate`. Last refresh 2026-12-21; next due date in `evergreen.json`.

## Current understanding

- Settled: new art goes through the developer's ModTools project (Unity 2019.2.6f1) as MadObjects in `.mobj` bundles, referenced by MadCards through ObjRef (prefab name, not bundle name); output folder `LocalLow/Gibbing Tree/Madness Project Nexus ModTools/MadObjs/` (R-20261017-1).
- Settled: since beta v2.19.a (2026-04-15) mods can ship Harmony 2.4.2 assemblies through info.txt (AssemblyPath, HarmonyID, EntryType implementing IModEntrypoint, PatchOrder, ManualPatch); BepInEx is no longer needed (R-20261017-2).
- Settled practice: decompile before patching; pick the framework from the Managed folder (BepInEx's rule); re-check targets after updates (R-20261017-3).
- Settled for build 25615280: `IModEntrypoint` is in the global namespace; `Managed/0Harmony.dll` is Harmony 2.4.2.0; no `netstandard.dll`, and the shipped Harmony targets net48, so mods target net48 (net472 fails to build, T-20261017-3); Mono (MonoBleedingEdge, managed DLLs on disk) (R-20261017-6).

## Open questions

- Resolved 2026-10-17 (R-20261017-6): global namespace; 0Harmony.dll 2.4.2 ships.
- Are Automatons moddable yet?
- Will the game move to Harmony 3 once it is stable? (rc.11 on 2026-12-12)
- Resolved 2026-10-17 (R-20261017-6): both. `Mods/mods.log` gets `! ERROR: Harmony Patch <id> Failed!` and Player.log the exception.

## Search plan

Four tracks; every refresh runs at least one query on each, scoped to the time since the last refresh (add the year). Protocol §4 explains the tracks.

Subject:

- Steam News API, the real changelog (the store's news page renders empty to fetchers): `https://api.steampowered.com/ISteamNews/GetNewsForApp/v2/?appid=488860&count=25&maxlength=0&feeds=steam_community_announcements`; page back with `enddate=<unix>`. Look for "beta", "modding", "SceneTools", "ModTools", "Workshop", version numbers.
- The official Google Docs as text: `https://docs.google.com/document/d/<id>/export?format=txt` (follow the 307 redirect) for the Modding Overview `1f_RbQGE45CY8no6mFuVGTaOTF7XnaK7yq5tJXty_JSA`, SceneTools Overview `1-fchWz0-kYVMUwZcM1RIST8VmWlQ-SmjcuSe2qz9EJI`, Event System `1aLz0hngXuPbw2UbXwU6yontyCwL7mzKk789GHfMTzJM`, Master Doc `1fgcDNarKoSe3I8CwaciqVxovZZJQlNQwTRUWRmvslN4`; diff against the last copy.
- GitHub API: `https://api.github.com/repos/MPN-Modders/MPN_SceneTools/commits` and `.../MPN_ModTools/commits` since the last check; `https://api.github.com/orgs/MPN-Modders/repos` for new repos.
- `"Madness Project Nexus" modding OR mod OR SceneTools <month> <year>`
- Official forums: Steam discussions `https://steamcommunity.com/app/488860/discussions/0/` and Workshop discussions `https://steamcommunity.com/workshop/discussions/?appid=488860`; announcements `https://steamcommunity.com/app/488860/eventcomments/`. The Discord (`discord.com/invite/projectnexus`) is not readable by fetchers; ask the user for pinned modding posts when a claim depends on it. Steam returns 429 to fast fetches: space them out or use fetchwright.

Tooling:

- `"Madness Project Nexus" mod OR modding OR tool site:github.com <year>`; `path:SKILL.md "Project Nexus"` and `path:SKILL.md "MadCard"` on GitHub code search
- `https://registry.modelcontextprotocol.io/v0/servers?search=unity` and `?search=ilspy` (decompile and runtime-inspection servers)
- `"BepInEx" OR "Harmony" skill OR plugin OR "mcp server" <year> site:github.com`; check rehan-remade/universal-modder for an MPN field note
- Upstream releases: `gh release list -R pardeike/Harmony` and `-R icsharpcode/ILSpy`, against the 2.4.2.0 the game ships
- Supersession sweep: archive flags on MPN-Workshop-Uploader, mcilspy, universal-modder

Practice:

- `"Project Nexus" mod "Claude" OR "ChatGPT" OR "AI" <year>`; `"Madness Project Nexus" modding tutorial <year>` (YouTube titles count as leads)
- `site:steamcommunity.com "488860" "mods.txt" OR "not loading" OR "releasebeta"`
- `"Harmony" "Could not find method" game update <year>` for general Unity-mod agent failure reports

Testing:

- `"Madness Project Nexus" mods.txt OR "Player.log" error <year>`
- `unity mod smoke test BepInEx OR Harmony CI <year>`; `"LogOutput.log" "Chainloader" test`
- Level design playtesting: `book.leveldesignbook.com` changes; `"level playtest checklist" side-scroller <year>`

Best sources (primary first): Steam News API; the official Google Docs; github.com/MPN-Modders; Steam Workshop and discussions; the Modding Discord through the user. Noisy: generic "Nexus" searches (Nexus Mods app news), SteamDB (403), nexusmods.com (403 to fetchers), Newgrounds (403), SEO guide farms.

## Findings log

Newest first. One entry per material finding; a quiet refresh gets one entry saying so. `Track` is subject, tooling, practice, or testing.

### R-20261221-1 · 2026-12-21 · Harmony 3 release candidates and an ILSpy security release
- Summary: No ModTools commits since 2026-04-07 and no new game build (madnesswright R-20261221-1); the Modding Overview still names Harmony 2.4.2. Upstream moved: Harmony 2.4.3 (2026-10-11) is NuGet's newest stable and 3.0.0 reached rc.11 (2026-12-12), so an unpinned `Lib.Harmony` reference no longer matches the game's 2.4.2.0. ILSpy and ilspycmd 11.3 (2026-12-12) fix security issues; the notes warn against whole-project decompilation of untrusted code on Windows and say the project does not own ilspy[.]dev. Tooling: mcilspy still 2026.10.12; the MCP registry returns nothing for "ilspy"; universal-modder is active and still has no notes for this game. Practice and testing: nothing new.
- Track: tooling
- Sources: https://github.com/pardeike/Harmony/releases, https://www.nuget.org/packages/Lib.Harmony, https://github.com/icsharpcode/ILSpy/releases/tag/v11.3, https://pypi.org/project/mcilspy/, https://github.com/MPN-Modders/MPN_ModTools/commits
- Magnitude: minor (0.25). The mismatch with a 2.4.3 or 3.0 reference is inferred from the shipped version, not tested in game.
- Applied: C-20261221-1

### R-20261120-1 · 2026-11-20 · Quiet refresh
Quiet refresh: no MPN news or ModTools commits since 2026-10-17; unity-scope and UnityDevtools.Mcp noted (BepInEx/soft-debugger, untested). Sources: Steam News API 488860, GitHub commits API. m 0.15, applied: none.

### R-20261018-1 · 2026-10-18 · Beta 2.20.a and a live Harmony mod
- Summary: Beta build 25615196 (`GAME INITIALIZED: Beta v2.20.a`), still Unity 2019.2.6f1 with `0Harmony.dll` and no `netstandard.dll`: net48 built clean first try. `IModEntrypoint` unchanged (global namespace). A mod with one Prefix and a MonoBehaviour host loaded (`APPLIED HARMONY PATCH: <id>` in mods.log). Mod DLLs load from bytes (`Fallback handler could not load library ... data-<hex>.dll` in Player.log) and are not locked. `Combatant_Base.KillMe` and `Squad_Main.RemoveMember` call `Controller_Player.SwapControllersWithSquadmate(true)`, which dereferences `myData.mySquad`; Playground spawns can have none. `Combat_Manager.ReturnClosestTarget` rejects targets in another room. `CanBePlayerControlled` holds the core-roster gate; the `(Combatant_Base)` overload of the swap does not check it. F5 to F8 are read nowhere in the game code.
- Track: subject
- Sources: the user's own install (Steam build 25615196, releasebeta), read 2026-10-18: Player.log, Mods/mods.log, and a decompile of Assembly-CSharp.dll with ilspycmd (Controller_Player, Combatant_Base, Combat_Manager, Squad_Main, Controller_Base, AI_Wakeup, Cam_Main; output kept out of the repository)
- Magnitude: moderate
- Applied: C-20261018-1


### R-20261017-6 · 2026-10-17 · The game's Harmony loader, read from its code
- Summary: `IModEntrypoint` (global namespace: `Initialize()`, `Unload()`); mods patched in ascending PatchOrder; the DLL is loaded from bytes at `<mod>/<AssemblyPath>`; `PatchAll` unless ManualPatch; EntryType resolved with `Assembly.GetType` and created with a parameterless constructor; an Initialize exception unloads and unpatches; HarmonyID blank becomes `workshop.<id>` or `local.<guid>` (new every launch), spaces become `_`; extra DLLs resolved from the AssemblyPath folder. Log strings: `APPLIED HARMONY PATCH:`, `! ERROR: Harmony Patch <id> Failed!`, `HARMONY FAIL: Path <p> not found.`, `FAIL: Entrypoint "<t>" Not Found`, `does not implement IModEntrypoint`. `Managed/` holds `0Harmony.dll` 2.4.2.0 and `mscorlib.dll`, no `netstandard.dll`; Unity 2019.2.6f1 per Player.log.
- Track: subject
- Sources: the user's own install (Steam build 25615280, release v1.11.a, Unity 2019.2.6f1), read 2026-10-17: `mpn.py where`, Player.log, a listing of `Madness Project Nexus_Data/Managed/`, and a decompile of `Assembly-CSharp.dll` with ilspycmd 11.1 (classes Mod_Manager, ModItem, WorkshopItem, Steam_WorkshopIntegration, Converter_JSON, AssetBundle_Handler, Game_Manager, Saves_Manager; output kept out of the repository); the official Modding Overview as text, https://docs.google.com/document/d/1f_RbQGE45CY8no6mFuVGTaOTF7XnaK7yq5tJXty_JSA/export?format=txt
- Magnitude: moderate
- Applied: C-20261017-3

### R-20261017-5 · 2026-10-17 · Load evidence
- Summary: Evidence that a mod loaded is a log line naming it (Debug.Log from Initialize with the HarmonyID) plus mods.txt; Surity (a BepInEx test runner) does not apply to the built-in loader.
- Track: testing
- Sources: https://docs.unity3d.com/Manual/log-files.html, https://packages.nuget.org/packages/Surity.CLI/1.0.4
- Magnitude: minor
- Applied: C-20261017-1 (Step 5.5)

### R-20261017-4 · 2026-10-17 · Decompile tooling
- Summary: mcilspy (PyPI, MIT, 2026.10.12) is an ILSpy MCP server (decompile_method, search_methods, ...); ilspycmd is the default route. UnityInfoMCP (runtime bridge via BepInEx or MelonLoader) is rated stale and unverified: not recommended. universal-modder gives the general workflow.
- Track: tooling
- Sources: https://pypi.org/project/mcilspy/, https://glama.ai/mcp/servers/snowyegret23/UnityInfoMCP
- Magnitude: minor
- Applied: C-20261017-1 (references/harmony.md Tools)

### R-20261017-3 · 2026-10-17 · Decompile first, framework from Managed
- Summary: Harmony failures ('Could not find method', 'No target method specified', breakage after hotfixes) are fixed by decompiling the current Assembly-CSharp and checking signatures; BepInEx's target framework rule (netstandard.dll present: netstandard2.0; else net46 by mscorlib). No dated report of an AI agent inventing MPN APIs; the guard is inferred from general reports.
- Track: practice
- Sources: https://docs.bepinex.dev/articles/dev_guide/plugin_tutorial/2_plugin_start.html, https://ostranauts.wiki.gg/wiki/Modding/BepInEx_Modding
- Magnitude: major (initial)
- Applied: C-20261017-1 (Step 5 guards)

### R-20261017-2 · 2026-10-17 · Built-in Harmony
- Summary: Modding Overview Part 8: Harmony 2.4.2 support, info.txt keys and the IModEntrypoint entry class. Steam news 2026-04-15: 'Assemblies can now be run directly from your workshop item'.
- Track: subject
- Sources: Modding Overview Part 8; Steam News API 2026-04-15
- Magnitude: major (initial)
- Applied: C-20261017-1 (Step 5, references/harmony.md)

### R-20261017-1 · 2026-10-17 · Creation pass: ModTools project
- Summary: Shared creation pass (cost line in madnesswright R-20261017-1). github.com/MPN-Modders/MPN_ModTools (15 commits, newest 2026-04-07: Character_Ref). Modding Overview Parts 2, 5, 7: MadObject types, axis rules, Create Points, prefab name as ObjRef, AssetBundle names, Build menu, Weapon Animator states, parameters and events, Character_Ref layers, tags, BodyParts and SubParts, root at 0,0,0.
- Track: subject
- Sources: https://github.com/MPN-Modders/MPN_ModTools, https://docs.google.com/document/d/1f_RbQGE45CY8no6mFuVGTaOTF7XnaK7yq5tJXty_JSA
- Magnitude: n/a (initial)
- Applied: C-20261017-1
