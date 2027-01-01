# Changelog

Plugin versions. Skill-level changes and their reasons are in each skill's own CHANGELOG.md.

## 1.0.21 · 2027-01-01

- madnesswright: troubleshooting says how to find the mod, or the two mods, that crash the game when no log line names one.

## 1.0.20 · 2026-12-22

- madnesswright and madnesswright-modtools: `--help` explains the commands of `mpn.py` and `decomp.py`. A test fails when a command has no such line. Reason: `--help` is what an agent reads first, and it printed bare names there, so what a command does had to be guessed or read from the source.

## 1.0.19 · 2026-12-21

- madnesswright: MadCard Maker is now hosted on the Modding Discord, no longer linked from the Master Doc; troubleshooting covers a subscribed Workshop item that never appears in the mod list.
- madnesswright-modtools: pin `Lib.Harmony` to the 2.4.2 the game ships (NuGet has moved to 2.4.3 and 3.0 release candidates); ILSpy 11.3's warning about decompiling untrusted DLLs on Windows.

## 1.0.18 · 2026-12-05

- The size budget counts only what an agent reads. The installed-folder KB row is now "readable markdown in skills/, KB" (.md and .txt under skills/, evals and fixtures excluded; green 350, yellow 575, 278 KB today). Raw installed size, tracked repository size and the largest file under skills/, and the largest script's tokens are info rows: printed, never yellow, red only past an accident ceiling (installed 5 MB, repository 20 MB, any file under skills/ 1 MB). No skill content changed.

## 1.0.17 · 2026-12-05

- Smaller always-loaded footprint: descriptions cut (madnesswright 1000 to 644 characters, madnesswright-scenes 986 to 738, madnesswright-modtools 963 to 723) with the same trigger phrases and boundaries.
- madnesswright: Step 6 (Workshop sharing) moved to references/workshop.md; SKILL.md keeps the change-notes rule and a pointer.
- madnesswright-scenes: the map-from-video recipe, generated-room overlap check and headless build moved to references/build-recipes.md; spawner and beta-object sections of scenetools-rules.md moved to references/spawners-and-beta.md.
- madnesswright-modtools: level, Playground-list and enemy-arrival recipes split from game-recipes.md into references/game-recipes-levels.md.
- Older skill CHANGELOG entries (scenes to 2026-11-14, modtools to 2026-10-23) moved to ai-docs/archive/.

## 1.0.16 · 2026-11-19

- madnesswright-modtools: `decomp.py text` finds string literals (a UI label, a log line) with their enclosing method, so a Harmony target can be found by what the player sees.
- madnesswright-scenes: the encounter plan names a timer, threat and treat per room, mixes in an easy fight, and the playtest step gives a lever order for too hard and too easy.

## 1.0.15 · 2026-11-17

- madnesswright-scenes: timed spikes driven through a custom togglable's `LinkedAnimator` are now verified in play (Nexus Prominence zzl: blades rise, hold, sink, and hurt as they rise).

## 1.0.14 · 2026-11-16

- `mpn.py scene-lint` S31 (warning): a togglable whose Up/Down list holds a stock spike strip or an object with an Animator never animates it (SetActive resets the Animator to its default pose); drive it through the custom togglable's `LinkedAnimator`. madnesswright-scenes' spike advice now builds timed spikes that way. From Nexus Prominence zzk, whose spikes hurt but never rose.

## 1.0.13 · 2026-11-16

- `mpn.py scene-lint` S30: a `Hazard_Core` with HitAvoid not -1 and damageEffect not IgnoreThreshold warns (an alert character's tac bar dodges every hit, no damage); one without a trigger collider, or a Rigidbody on it or a parent, is an error. madnesswright-scenes' spike advice now names HitAvoid -1, IgnoreThreshold and layer 12, as the game's CO_Vessel sample. From Nexus Prominence zzi, whose spikes still never hurt.

## 1.0.12 · 2026-11-16

- `mpn.py scene-lint` S24 finds raised floors by world height per room (it read local Y > 1 and missed every deck built as a room child) and lists them in `info.raised_floors.floors`; it asks for PathBlock only when a top rises 2 units or more. madnesswright-scenes' raised-floors reference adds a ramp in any direction, lifting waypoints out of a new floor's footprint, and the fake-null trap with `??` on a Unity component. From Nexus Prominence build zzj (room 6 pylon deck, room 8 steps).

## 1.0.11 · 2026-11-16

- `mpn.py scene-lint` S28 (error): stock spikes shown and hidden by a custom togglable with no Hazard_Core never hurt; S29 (error, `--expect-spawn TYPE`): a spawner door type the map must have is missing or unused. New module `scripts/hazards.py`. S27 now skips trigger colliders. madnesswright-scenes corrects its spike timing advice. Older modtools test runs moved to ai-docs/archive to keep the installed folder in budget. From Nexus Prominence: the requester's "the spikes never worked" and the rappel team missing since build zq.

## 1.0.10 · 2026-11-16

- `mpn.py scene-lint` S26: same-facing coplanar faces that overlap (z-fighting), with flat decals on each other counted apart, and S27: two solids leaving a gap narrower than a character. New module `scripts/geometry.py` reads world poses of built-in cubes, quads and box colliders from the scene file. From the requester's glitch shots of Nexus Prominence build zzg (a stripe flickering on a band, papers flickering over each other, a skyline flush with the wall band).

## 1.0.9 · 2026-11-16

- madnesswright-scenes learning L-20261116-1 `film-structures-clear-side-doors`: corner pieces of a film room start 3.6 units in from the side walls, since side-wall doors sit 3 to 4 units out from the back wall. From Nexus Prominence builds zze and zzf, whose corner counter, kerb and wall blocks failed the door gate on first pass.

## 1.0.8 · 2026-11-16

- `mpn.py scene-lint` S25: `info.solid_slopes` lists pieces named like a slope, ramp, stair or step that are solid BoxColliders under one character high; a warning when the scene has no Interactive-layer ramp at all. From Nexus Prominence build zza, where a player could not get up a drawn slope whose collider was its base box. madnesswright-scenes `references/raised-floors.md` notes S25 and that a low deck needs no PathBlock.

## 1.0.7 · 2026-11-16

- `mpn.py scene-lint` S23: `by_room` now names a room that is a prefab instance (its Transform is stripped; the name comes from the instance's m_Name modification) instead of filing its pieces under "?". From Nexus Prominence build zzb, where room 1 (the sample scene's room kept as a prefab instance) showed as "?".

## 1.0.6 · 2026-11-16

- madnesswright-scenes: new reference `references/raised-floors.md`, how the game treats a walkable second height (balcony, platform): 45 degree slope limit, no step-up so stairs need an invisible Interactive ramp, AI drop links off unfenced edges, waypoint snap. Read from the decompiled game, unverified in play. `mpn.py scene-lint` S24 (info): `info.raised_floors` notes a raised Floor with no Interactive ramp or no PathBlock in the scene.

## 1.0.5 · 2026-11-16

- `mpn.py scene-lint` S23: `info.solid_structures.by_room` gives each room (the root GameObject a solid piece sits under) its own count, tallest piece and pieces taller than a character, so a round that builds one room's structures shows in that room's line and a room still flat stands out. From Nexus Prominence build zx (room 5, the film's balcony room).

## 1.0.4 · 2026-11-15

- `mpn.py scene-lint` S23: `info.solid_structures` (solid pieces on the Obstacle layer, the tallest, how many stand taller than a character) and a warning when every solid piece is under one character, so a flat map shows. From Nexus Prominence build zw, whose earlier pylons turned out to have no collider.

## 1.0.3 · 2026-11-15

- `mpn.py scene-lint` S22: a Squad_Spawner the player can outrun (no SpawnRequirement and a delay over 6 s is an error; a long alarm delay or a cap that holds later squads is a warning), with `info.squad_timing`. madnesswright-scenes: the cap does not hold back a spawner's first squad, and the squad timer only runs in its room and never resets (decompiled game).

## 1.0.2 · 2026-11-14

- examples/WorkshopUpload: `wsup.exe description <item> <description.txt> <notes.txt>` replaces only an item's description (links, wording) without re-sending its content, preview or gallery. Used to point the Director page at m4bwav/mpn-director.

## 1.0.1 · 2026-11-14

- madnesswright-scenes learnings from playing Nexus Prominence after the ten rounds: Player_Start must stand on a Floor of room 1 (removing the Playground booth left it in the air and the player fell through on load; a room whose doors all have DisableSpawn makes the safe-fall rescue throw), and door header boxes belong on back-wall doors only. Lessons only; a scene-lint check for the first one needs world positions and is not built yet.

## 1.0.0 · 2026-11-14

- First stable release. No behaviour change from 0.1.39; the version marks the three skills and `mpn.py` as complete for mods, SceneTools levels and Harmony code. README gains "What 1.0 means", which lists what is proven in game and what is still **unverified in game** (scene-lint S17-S21, code-built props and hidden sample walls in the asset bundle, door-squad timing, ambient grades). The root `plugin.json` version (left at 0.1.5) now matches. Closes Nexus Prominence's ten improvement rounds (round 10).

## 0.1.39 · 2026-11-14

- scene-lint S21: warns when the SceneTools sample room's wall mesh is still drawn (players read it as the Playground) and lists drawn and hidden sample meshes in `info.sample_shell`. Found in Nexus Prominence's ten improvement rounds, round 9, which replaced the sample walls with the map's own panels and kept the collider. Works with polywright (code-built panels, pw.py overlaps) and artwright-judge (blind before/after).

## 0.1.38 · 2026-11-14

- madnesswright-modtools game-recipes: when a placed `SpawnFromDoor` character arrives (on room entry, no delay) and when a door squad arrives (after `SpawnRequirement`, then `SecondsInRoomTilSpawn`), from the decompiled game. Found in Nexus Prominence's ten improvement rounds, round 8 (whole-map coherence): round 6's hall walker would have entered on room entry, not mid-fight as in the film. Works with ludowright (encounter pacing) and cinewright (film timing).

## 0.1.37 · 2026-11-14

- `mpn.py scene-lint` `info.enemy_staging` now adds `squad_units`, `squads` (units per Squad_Spawner name, from `Wave.WaveUnits[].Total`) and `total_with_backup`, so a count table (a film's, a difficulty budget's) is checked against placed enemies plus every wave, not placed alone. One new test. Found in Nexus Prominence's round 7 (build zq): rooms with few placed enemies carried 11 to 17 with their waves, far above the film; the total there fell from 66 to 40.
- From Nexus Prominence's ten improvement rounds, round 7 (details and film counts). Works with cinewright (cinewright-analyze for reading counts off film frames) and polywright (code-route props).

## 0.1.36 · 2026-11-14

- `mpn.py scene-lint` S19 (warning): six or more placed enemies that all face one way, share one alertness and have no added behaviour or door entry play as the same fight in every room. S20 (warning): `FixedInPlace` freezes a character (the game calls SetFrozen), so a "sniper" set that way never shoots; use AddBehaviors Camper with Sniper waypoints. `info.enemy_staging` counts alertness, facings, behaviours and door entries. The checks live in the new `scripts/staging.py` so mpn.py stays inside the script budget. Three new tests. scenetools-rules lists both and the staging fields the game reads (from the decompiled Converter_Marker and Char_DataAssigner).
- From Nexus Prominence's ten improvement rounds, round 6 (build zp, distinct fights per room). Works with ludowright (levels-and-space rules 8, 14, 15 on cover, enemy mixes and fair spawns).

## 0.1.35 · 2026-11-14

- `mpn.py scene-lint` S18 (warning): 90% or more of 50+ meshes are the built-in cube, so the set reads as placeholder boxes; `info.box_share` and `info.mesh_counts` report the share. Two new tests. scenetools-rules lists S18 with the measured 1:1 OBJ import path.
- From Nexus Prominence's ten improvement rounds, round 5 (build zo, care and appeal). Works with polywright (code-route props) and artwright (artwright-judge, blind zn vs zo).

## 0.1.34 · 2026-11-14

- `mpn.py scene-lint` S17 (warning): all rooms share one AmbientColor; `info.room_ambient_luma` lists each room's ambient brightness so a route's light arc can be read. Two new tests. scenetools-rules lists S17.
- From Nexus Prominence's ten improvement rounds, round 4 (build zn, room identity). Works with ludowright (levels-and-space rules on landmarks and pacing) and artwright (artwright-judge, blind zm vs zn).

## 0.1.33 · 2026-11-14

- madnesswright-scenes: new references/textures-and-props.md. Tiling textures on the `Madness/Terrain - General` shader (Repeat wrap, UVs in metres per mesh, tint to the map's colours), making the tile with comfyui-gen and cropping whole cells because polywright `pw.py texture --seamless` ghosts grid patterns, the measured OBJ import scale in SceneTools (1:1 in metres, a 1.0 x 1.2 x 1.0 m crate came in at exactly that), and per-room film-frame cameras with a 50% overlay. Editor-side; unverified in game.
- From Nexus Prominence's ten improvement rounds, round 3 (build zm). Works with comfyui-gen (Z-Image texture renders), polywright (code-route prop, `pw.py inspect`, `texture`) and artwright (artwright-judge compared the renders).

## 0.1.32 · 2026-11-14

- `mpn.py scene-lint` S16 (warning): a `PX_Playground` proxy becomes the Playground control room in game (a booth about 4 x 9 x 15 m behind the wall, its window masked through it); says the map loads without it. One new test.
- madnesswright-scenes: references/scenetools-rules.md corrects the PX_Playground row (the whole booth with the spawn, stage and difficulty terminals, optional) and adds S16 with the decompiled evidence. Unverified in play.
- From Nexus Prominence's ten improvement rounds, round 2 (build zl), which removed the booth from the street checkpoint. Works with polywright (`pw.py inspect` measured the SceneTools ghost mesh) and artwright (artwright-judge compared the renders).

## 0.1.31 · 2026-11-14

- `mpn.py scene-lint` S15 (warning): a door that can spawn enemies (not linked, DisableSpawn off) that no Squad_Spawner sends a wave through; works on cloned rooms (plain doors and squads found by script guid) as well as prefab instances, and reports door counts in `info.doors`. Three new tests.
- madnesswright-scenes: references/scenetools-rules.md gains "How a Squad_Spawner fires", read from the decompiled game: the timer, MyFactionAlerted, the empty door list, and the cap rule that counts placed enemies (a cap of 3 with squads of 3 waits for an empty room). Unverified in play.
- From Nexus Prominence's ten improvement rounds, round 1 (build zk). Works with ludowright (difficulty curve and wave plans, kb levels-and-space) for sizing the waves.

## 0.1.30 · 2026-11-12

- madnesswright-scenes: new references/scenetools-fields.md, SceneTools component fields from the test repo tooltips (Destructibles, room leave-lock rules, blockers, water, camera and event zones, vessels, seats, SceneRules arena and siege fields, staging grounds, squad waves, character, boss and dummy markers, Removers, randomizers, hazards, effects, lockers, vendors); Event action sub-fields re-checked against the sheet; RunDynamicMethod float and vector syntax. madnesswright-modtools: the same syntax note. Unverified in game.

## 0.1.29 · 2026-11-12

- madnesswright-scenes: new references/event-actions.md, every Event Condition and Action with its fields from the official sheet (wave actions, GoToScene, RunDynamicMethod, SUBZERO=ALL, NO-RECHECK); `SetBoolean` corrected to `BooleanSet`; early SceneTools objects; briefing style sources. madnesswright: AddonGroup TetherTo, dialogue transcript links. madnesswright-modtools: BuffEvent and DoTEvent, calling mod code from Events. Unverified in game.

## 0.1.28 · 2026-11-12

- madnesswright-scenes: beta SceneTools additions from the SceneTools_Testing commit log (water zones and room fog, Lockers on Destructibles, Vessel and seat tuning, Uniforms on character markers, ExplosionGenerator, door StartPoints rename and lockdown, Camera Zones, unfinished Arena setup, progress blockers, movie player). madnesswright: four beta character traits. Beta-only, field names unconfirmed, unverified in game.

## 0.1.27 · 2026-11-12

- madnesswright-modtools: firearm attachments (MadObj_Addon), reskin materials, Slash's Asset Viewer, NEMLegacy's hooks for loading extra files (stale, re-check in a decompile), more FMOD details. madnesswright: MCM reskins, bundle logs and load-order colours. Unverified in game.

## 0.1.26 · 2026-11-12

- madnesswright-modtools: the Mod Configuration Module (ConfigFile/Bind, ModConfigs/<ModName>.cfg) replaces the round b ModConfigs guess; NEMCameraToggle as a reference repo, Directory.Build.props, Traverse on private fields, a skipping Prefix that forces a bool. Source-code-confirmed, unverified in game.
- madnesswright: load order between Workshop mods, DLL-swap mods, careers broken by a removed mod, the game's debug mode, uploader icon rules, the community Master Document. madnesswright-scenes: debug mode for playtests. Unverified in game.

## 0.1.25 · 2026-11-12

- madnesswright-modtools: new references/sounds-and-fonts.md (FMOD banks, music, fonts) and references/porting.md (effect map codes, FBX import scale, armor, AltParts, melee points, origin icons, AssetStudio); Blender clip export settings; ModConfigs convention. Community guides, unverified in game.
- madnesswright: rich text and name tokens, hand-written origin descriptions, MadCard Maker priority and card types, the subscribed mod folder. madnesswright-scenes: stage music pointer.

## 0.1.24 · 2026-11-12

- madnesswright-modtools: new references/animation-events.md (Animation Events list, effects fired from animation frames, Blender 2.79 to FBX pipeline); draft doc, unverified in game.
- madnesswright-scenes: PX_Door inside its Room_Layout (new `scene-lint` warning S14), the floor stops at the back wall, the bib and renderer-less fourth wall, Squad_Spawner fields and the stockpile preset cap.

## 0.1.23 · 2026-11-11

- The two example mods moved to their own repositories with their history: Director ([m4bwav/mpn-director](https://github.com/m4bwav/mpn-director), with its regression checks) and Nexus Prominence ([m4bwav/nexus-prominence](https://github.com/m4bwav/nexus-prominence)). Pointer READMEs stay at examples/SwapUnaware and examples/NexusProminence; skill links point at the new repositories.

## 0.1.22 · 2026-11-11

- madnesswright-scenes: rules from the official stages and cutscenes video (door links, room transforms, hubs, stage markers, cutscene fields).

## 0.1.21 · 2026-11-11

- madnesswright-scenes: headless SceneTools build marked verified with its reflection calls; rooms from video frames, weapon card names via UnityPy, decals on a clear wall, one size/camera change per play (L-20261111-9 to -11).
- madnesswright-scenes: harvested SceneTools rules (stockpile order, door states, Platform Addon, cutscene camera Off state).
- madnesswright: Workshop updates replace the gallery (old previews removed, video re-added).

## 0.1.20 · 2026-11-11

- madnesswright-scenes: spawn landings kept clear of cover (L-20261111-8).
- examples/NexusProminence: rappel lines no longer drop agents into a crate (room 4 pallet, room 10 desk moved aside).
- examples/WorkshopUpload: `previews --clear N` removes an item's old extra previews before adding new ones.

## 0.1.19 · 2026-11-11

- madnesswright-scenes: overlap pass for generated rooms, checked with polywright `pw.py overlaps`; artwright-judge for the look (L-20261111-7).
- examples/NexusProminence: wall filler no longer crosses doors, windows or posters (62 pieces cleared); no crates in door openings; room 3's painted door and room 7's hidden banner removed; per-room box dumps for pw.py.
- README: works with polywright (overlap check) and artwright (look review).

## 0.1.18 · 2026-11-11

- madnesswright-scenes: generated geometry uses the game's Madness terrain shader and solid props collide (L-20261111-6).
- examples/NexusProminence: Workshop feedback pass (outlined shader, solid props, cover out of doorways, no fake doors, lit lamps, camera-side wall as one slab, description lists only confirmed features).

## 0.1.17 · 2026-11-11

- madnesswright-scenes: a toggle automator only runs on a CO_ Togglable; time stock spikes through an invisible driver (L-20261111-4).

## 0.1.16 · 2026-11-11

- madnesswright-scenes: recipe for cosmetic shootable props (a Destructible with bullets passing through, no bar, no explosion), confirmed in a play of the Nexus Prominence breakables (L-20261111-3).

## 0.1.15 · 2026-11-11

- Plugin icon shrunk from 512 px RGB (283 KB) to a 256 px palette PNG (18 KB) to bring the tracked repository back under the size budget (1,575 KB was over the 1,536 KB limit).

## 0.1.14 · 2026-11-02

- `examples/SwapUnaware` 0.17.1 (bug a player found): the INSERT menu opened empty (header and Close only). The action list is static and the old `DirectorMenu.OnDestroy` cleared it after a mod unload and reload had re-registered the features; now only the live menu (`current`) clears it, `Add` replaces an entry with the same label, and an empty list shows a line telling the player to toggle the mod or restart. Built, harness passed, deployed; not played.

## 0.1.13 · 2026-11-02

- `examples/SwapUnaware` 0.17.0 (the requester's asks): scene saves keep an F4 animation that plays once (only looping ones were kept, since the animator no longer names a finished clip; `SceneMemory` remembers the pick while the pose holds), and a character a zed turned comes back as that zed in the clothes it wore: a Harmony prefix on `Combatant_Base.AttemptConvertToStoredCharacter` notes the card and armor before the game swaps in the zed's card, scene files version 8 save them, and a load spawns the old card in that armor and morphs it with the game's own `MorphCombatant` (scale, armor and name kept). The harness checks the memory. Built and deployed, not yet played.
- `examples/SwapUnaware` 0.16.0 (the requester's ask): the game's 28 held props (clipboard, crate, tech crate, laptop, umbrella, rock...) are weapon cards under `Stats/Weapon/None/` that the game never registers; the Director loads that folder itself into a Props category in Spawn a weapon, the wave builder and the weapon search, and finds them by name for wave and scene files. Not added to the game's register (random loot, market, arena drops). Built and deployed, not yet played.

## 0.1.12 · 2026-10-30

- `examples/SwapUnaware` 0.15.0 (the requester's asks): a shared filter box (`ListFilter`, `FilterBox`) tops every list longer than 20 items (a category's weapons, throwables, saved scenes, the Director menu; the enemy and idle-animation lists keep their filter at any length), caseless, contains by default, `*` and `?` as wildcards; saved waves get one past eight files, since their row shows eight. One `WeaponSearch` window opens from every weapon picker with the box focused, kind, category and the card's damage and ammo, ENTER for the top match, ESC back, and a Recent row of the last five picks. Keys that type are not Director keys while a Director text box has the keyboard (CAPS LOCK no longer opens the scene window mid-word). The harness checks the matcher, the over-20 rule and the Recent row. Built and deployed, not yet played.

## 0.1.11 · 2026-10-30

- `examples/SwapUnaware` 0.14.0 (the requester's asks): Build a wave gains **Max enemies alive at once** per wave (default no limit): when one of the wave's enemies dies the next queued one spawns, until the list is used up, as the game's own waves cap units alive (`WaveContainer.UnitCount_Max`); the window also shows the wave's total. Each enemy row gains **Dual wielding: off/on**; only when it is on does the off-hand weapon picker show and the weapon get given, and the row says when the game refuses the pair for that character (carried as a backup). Wave files version 3: the limit is a comment line, so older Directors still read the enemies; v2 files load with no limit, and a v2 enemy with a 2nd weapon reads as dual wielding on. The harness checks the queue (never more than the limit alive, next after a kill, order, failed spawns) and the toggle and files. Built and deployed.
- `examples/SwapUnaware` 0.13.0 (the requester's asks): each wave enemy gets a 2nd weapon (dual wielded when the game's `Char_Data.ReturnCanDual` allows the pair, else carried stowed as a backup) and a grenade-slot Throwable the game's AI throws by itself. Wave files version 2.

## 0.1.10 · 2026-10-29

- `examples/SwapUnaware` 0.12.0 (the requester's asks): ] puts the game's own boss health bar (`UI_Game.AddBoss`) on the character under the mouse, and ] again removes it; a player's or squadmate's HUD bar is held aside and put back, since linking a boss bar ends it. A Build a wave window in the INSERT menu lists enemies with a set weapon each (any weapon from the Spawn a weapon list, or their own), infinite or normal ammo and a boss bar, copies and removes rows, saves waves by name and spawns them the way the Playground's Spawn Units does. [ turns the character under the mouse from enemy to ally or back through the game's `Squad_Main.AddMember`. The Workshop item's title is now plain "Director". The C# harness checks the boss bar (HUD kept, death, clear), the wave list and its files, and the team change. Built and deployed, not yet played.

## 0.1.9 · 2026-10-28

- CI: the structure matrix runs on ubuntu-24.04 (ubuntu-latest became 26.04, which has no Python 3.9).
- `examples/SwapUnaware` 0.11.0: infinite ammo on a picked character and a Spawn a weapon list (the requester's ask). \ on the character under the mouse turns on the game's own InfiniteAmmo trait for it (reloads still play; spare magazines and grenades never run out; melee still wears out); \ again or death ends it, and scenes (version 7) remember it. The INSERT menu's new Spawn a weapon entry lists every weapon card the game and enabled mods hold by the game's categories, with Other last, marks the ones the Playground's own list leaves out, leaves out cards that cannot spawn, and puts the pick in your hands or on the floor. The C# harness checks the infinite ammo bookkeeping (on, off, death, F5) and the list's grouping. Research: `ai-docs/notes/2026-10-28-ammo-and-weapons-research.md`. Built and deployed, not yet played.
- `examples/SwapUnaware` 0.10.2: a body a player controls is never frozen. 0.10.1 kept a frozen body frozen after F5 took it over, so the requester got stuck (F5 onto a frozen character, or F5, F2, then F8 home into the body F2 had frozen). Taking over a frozen body now frees it while you drive it, and it freezes again when you leave. F2 never freezes a player's body, and F2's release also clears Director's lock on every player controller. Locks stay balanced when the game swaps two frozen bodies' controllers itself. The harness's stubs now match the decompiled lock rules and it runs the requester's key order and chained takeovers on both swap paths. Checked against the game's code, not played.
- `examples/SwapUnaware` 0.10.1: F10 now cycles a frozen character's alert state without releasing its freeze. F5 takeover and switching away keep the freeze on that body instead of moving its controller lock or unfreezing it. Regression checks run against the mod's C# source in CI. Published to the Workshop on 2026-10-27; game playtest pending.
- `examples/WorkshopUpload`: an update takes a change-notes file as its seventh argument and writes its text to the item's Change Notes tab (it used to write "Update"); an update without one is refused before Steam is touched. madnesswright Step 6 and AGENTS.md: every Workshop update gets real change notes.
- `examples/SwapUnaware` 0.7.5: after a scene load teammates no longer fight each other (a respawned character now joins its saved squadmates' live squad; a None-faction squad of its own made them foes), and characters playing a looping animation (F4's or the level's) start it again. Load lines name each character's squad and faction; 2 s later Player.log names any saved squadmates now hostile. Scene files version 5. Played and passed on 2026-10-24.
- `examples/SwapUnaware` 0.7.6: the checks a moment after a scene load are skipped, with one log line, when the stage changed first (leaving the level within 2 s used to report every character off its spot or gone). Built and deployed, not yet played.
- `examples/SwapUnaware` 0.8.0: two players (the game's local co-op on a pad). No feature freezes, guards, clears or blocks the attacks of another player's character; scenes (version 6) save the other players' characters and a load puts them back with their weapons without respawning or removing them; the Playground load no longer uses the game's Clear All, which removed player two. Player.log names each join, leave and change of character. Played and passed on 2026-10-24.
- `examples/SwapUnaware` 0.9.0: arena co-op. A second player who presses Start on a pad in an arena with no free squadmate gets a panel that pad drives (D-pad browse, A pick, B cancel) listing the origins the career has unlocked, and plays a guest built from the chosen origin at player one's level, beside player one, with the origin's starter weapon. The guest is not saved in the career (cash, XP and checkpoints stay player one's); its death never ends the wave and it is back once the wave is over; it leaves with its player and with the scene. Each pad's last pick is remembered. Built and deployed, not yet played.
- `examples/SwapUnaware` 0.10.0: a Keep my character and weapons box on the saved-scenes list (the requester's ask). Ticked, a scene load leaves the body each player plays and its weapons and ammo alone, and after loading another Playground map puts you back in your character with your weapons. Remembered between games; off by default. A load no longer doubles a saved character you have taken over since the save. Played once on 2026-10-25 (box works; F5-then-load fault owed) and published to the Workshop with 0.9.0 that day.
- madnesswright-scenes: `references/encounter-design.md` gains enemy roles (decided per card by watching it alone), an orchestration order, wave and squad pacing (one or two attacking at once, safe spawns, nothing new in the last wave, a release after it), finale and fairness rules and two playtest items; new `references/level-plan-template.md` (rooms, roles per card, waves, results, a campaign beat chart), after Rogers, *Level Up!*.
- madnesswright-modtools: `references/madobjects.md` "Before a new weapon": an attack matrix with a niche column and a hit-feedback check.
- Plugin icon resized from 1024 to 512 px (745 KB to 283 KB) to bring the tracked repository back from its size line.
- madnesswright-modtools: `references/madobjects.md` "From Blender": FBX settings for weapons and Character_Ref rigs (scale, leaf bones, one take per action, an axis test, why a Rigify rig needs a deform-only skeleton), checked in Blender 5.2.1.

## 0.1.8 · 2026-10-22

- `examples/SwapUnaware` 0.7.4: loading a scene in a story level or arena clears the blood, bullet holes, casings and debris made since the save (all of them after a restart of the stage or game); the Playground load already cleared them. Played in The Industrial Sector and published to the Workshop.
- `examples/SwapUnaware` 0.7.3: loading a scene in a story level or arena clears the bodies of everyone who died after the save (0.7.2 respawned them and left their old bodies too); squad, scripted, boss and essential bodies stay. The laborers' crate and other level props come back in their hands (their cards were not found by name), and enemies no longer walk off their spot on an order given after the save. Each load logs one line per character and, 2 s later, who has moved off their saved spot. Scene files version 4; older ones clear only the old bodies of the respawned.
- madnesswright-modtools: game-recipes lines on unregistered item cards and move orders.
- `examples/SwapUnaware` 0.7.2: a weapon you threw or dropped after saving comes back to your hand on load in story levels and arenas (0.7.1 cleared it with the floor weapons, so a thrown shotgun vanished). The same weapon is picked up from wherever it lies, or a fresh one is given if it is gone; this runs before the floor is cleared.
- `examples/SwapUnaware` 0.7.1: loading a scene in a story level or arena resets the ammo in your own weapons and in squadmates' career weapons (0.7.0 skipped both, so a fired shotgun stayed empty). The weapons themselves are not swapped, so the career's weapons stay its own. A reload in progress is cancelled so it cannot load over the saved count. Scenes saved in story mode with 0.7.0 hold no player weapons: save them again.
- `examples/SwapUnaware` 0.7.0: loading a scene resets weapons and items too, not only the characters. Scene files version 3 keep each character's hands, holsters and grenade with their ammo, every weapon lying loose in a room (put back where it lay; weapons dropped since the save are cleared), and in the Playground your own weapons. Career weapons and quest items are left alone. Older scene files load as before and say to save again. Loads cleanly in the game; playtest pending.
- madnesswright-modtools: a game-recipes line on loose weapons, loadouts and ammo.
- `examples/SwapUnaware` 0.6.1: renamed Director (was Playground Director), with text saying it works in every game mode; Workshop tag Playground dropped. No code change beyond the name.

## 0.1.7 · 2026-10-22

- `examples/SwapUnaware` 0.6.0: the Director menu (INSERT) lists every action with its key; features register their own lines, so new ones need no new button code. New keyless actions: clear corpses (keeps squad, scripted, boss and essential bodies) and clear blood, bullet holes, casings and debris. Loads cleanly in the game; playtest pending.
- madnesswright-modtools: a game-recipes line on clearing corpses.

## 0.1.6 · 2026-10-22

- `examples/SwapUnaware` 0.5.1: scene files keep their rooms and characters (`JsonUtility` had dropped the mod's own nested classes, so 0.4.0 and 0.5.0 saved empty scenes); `Game.Alive` no longer throws on a combatant the game has not set up. Playtested in a story level (The Industrial Sector): saves of 12 and 14 characters loaded back, with the dead respawned. madnesswright-modtools L-005 and a corrected game-recipes note.

- `examples/SwapUnaware` 0.5.0: F11 scenes in story levels, arenas, custom stages and hubs, not only the Playground. Loading matches the characters already in the level to the saved ones and puts them back, respawns the missing (serial numbers re-registered, wave units back in the wave), removes only unscripted extras, and moves you back to your saved room. Playground scenes from another Playground stage load that stage first. Scene files version 2; 0.4.0 files still load. Deployed, playtest pending.
- madnesswright-modtools: `references/game-recipes.md` gains "Levels, rooms and the career save".

## 0.1.5 · 2026-10-21

- madnesswright-modtools: new `scripts/decomp.py` (decompile, `keys` for which keys the game reads in play, `find` and `callers` for one-line member lookups) with `tests/test_decomp.py` in CI; new `references/game-recipes.md` (freeze, remove, playable roster, teams, AI states, idle poses, walking to a point, blocking the attack click, IMGUI windows, saving a scene); lessons L-003 (a key is a clash only if read in play) and L-004 (mod data outside `Mods/`).
- `examples/SwapUnaware` 0.4.0, now Playground Director: F1 clear, F2 freeze, F3 patrols, F4 idle animations, F9 guard, F10 alert cycle, F11 saved scenes, one component per feature. Playtested on the owner's PC (F9 and F11 not yet exercised) and published as an update of Workshop item 3822329165, which stayed public; `examples/WorkshopUpload`'s update path now proven.

## 0.1.4 · 2026-10-18

- madnesswright: the Workshop uploader moved to placenamehereig/MPN-Workshop-Uploader; content folder needs a dot in its name; the example mod is on the Workshop (item 3822329165); `examples/WorkshopUpload` publishes or updates an item from arguments, with no prompts.
- SwapUnaware 0.3.0 playtested on two PCs (modtools T-20261018-2).

- New `examples/SwapUnaware`: a complete Harmony mod (take control of any character, everyone else unaware) with its build and pack scripts and the bugs its playtests found; linked from the README and madnesswright-modtools.
- madnesswright-modtools: release an AI's target claims through `AI_TargetClaimer.UnclaimMyTarget` before moving a controller; never null `myKillTarget` by hand (L-002).

## 0.1.3 · 2026-10-18

- First beta launch (v2.20.a, build 25615196) and the first live Harmony mod built with madnesswright-modtools.
- madnesswright: no gear icon means not on the beta (the release build deletes the button); `MPN deploy --force` works while the game runs.
- `mpn.py log`: exception lines carry their `stack` frames, `mods_log.cards` lists OVERRIDE and FAILED card lines, and the from-bytes assembly line is no longer flagged.
- madnesswright-modtools: patch-free mods (a MonoBehaviour host), grep the callers of every game method a mod leans on and guard states the game never reaches, room-scoped game queries; first LEARNINGS entry.

## 0.1.2 · 2026-10-17

- Root `plugin.json` (Agent Plugins 1.0 shape) for Copilot CLI installs; kept equal to `.claude-plugin/plugin.json`.
- madnesswright-modtools Step 5.1 names the `Madness Project Nexus 2` install folder (testers guessed wrong twice).
- Doc corrections from the wiki run: `--strict`, `--data-dir` and `--steam` go before the command; mpn.py runs on Windows, macOS and Linux; modtools RESEARCH says net48; troubleshooting no longer claims check-mod detects nested folders.

## 0.1.1 · 2026-10-17

- Checked against the real game (release v1.11.a, build 25615280) and its decompiled mod loader: the mod log is `Mods/mods.log` (the official doc says `mods.txt`), the enabled list is `Mods/enabled.txt`, info can be `info.txt` or `info.json` with Name and Description required, `.json` cards only as a container, `.txt` Types case-sensitive, `IModEntrypoint` in the global namespace, Harmony 2.4.2 shipped, mods target net48.
- `mpn.py`: `where` and `log` report the build from Player.log, the enabled list, loaded mods and applied Harmony patches; `check-mod` follows the loader's rules and flags near-miss Roots.
- Harder eval fixtures, trigger routing between the three skills, release workflow, Dependabot for actions, README banner.

## 0.1.0 · 2026-10-17

- First version: `madnesswright` (mods, MadCards, branch, deploy, log, Workshop), `madnesswright-scenes` (SceneTools levels, stages, campaigns, arena, encounter design, playtest), `madnesswright-modtools` (ModTools MadObjects, Harmony assemblies).
- `mpn.py`: where, backup, check-mod, deploy, log, scene-lint (13 rules from the official SceneTools Overview).
- Creation pass research, eval suites, structure checks, size budget and CI.
