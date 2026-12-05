# Spawns, Squad_Spawner and beta SceneTools objects

Split out of [scenetools-rules.md](scenetools-rules.md) to keep it small. Read when placing spawners, doors that open or move, Squad_Spawner waves, or any beta-only SceneTools object (water, fog, vessels, seats, movie player).

## Spawns, doors and moving parts (official docs, harvested 2026-11-11)

- Weapon stockpiles deal from the end of the list: the last units spawned are armed first, each taking its preferred weapon type; leftovers spawn unarmed. Steer it with list order, RandomSeed and empty Unarmed loadouts, and check in game.
- Doors have four states (Open, Closed, Opening, Closing); nobody spawns through an open or moving door, so spawn doors stay Closed or set NoClosingOrOpening. Custom animated doors run on the ToggleMe bool (template Door_Standard).
- Leave Leeway Mouse at its default in most rooms: mouse-driven pan makes aiming harder.
- A moving CO_ Togglable that characters stand on needs the Platform Addon, or they are flung off or fall through.
- Cutscenes set every ViewCam animator Off at start and fire ToggleMe once per Step: custom camera animators need an Off state.
- Room_Layout keeps rotation 0,0,0 and scale 1,1,1; position is free. A scaled room or a mesh imported at the wrong scale breaks most effects: fix the size with the FBX's Model > Scale Factor, never the Transform.
- Duplicating a room leaves two lights on: press SYNCH VISUALS on one Room_Layout to reset it.
- LinkedDoor is one-way (A to B does not give B to A), so set it on both doors. Story rules disable a room once you leave it; turn on the room's lockout-disable values (`DisableLockout...` on leaving, or on the next room for the previous one) when the player must walk back.
- Every now and then select everything except the Room_Layouts: anything floating outside a room was parented to the wrong room.
- Materials may use custom CG shaders (they are not compiled); C# scripts added in SceneTools never run in the game.
- Mods need the load screen: it converts markers and proxies, so scenes cannot be joined without one.
- Source and unread leads: [../../../ai-docs/notes/2026-11-11-level-technique-harvest.md](../../../ai-docs/notes/2026-11-11-level-technique-harvest.md).

## Squad_Spawner fields (community video _xbtGGh6Rso, harvested 2026-11-12)

- Wave Spawn Type "Mission Waves" takes a Start text, a subtext and an End text shown on screen (e.g. "You won"). Observed in the video.
- Typing "Manual character" in a Units entry fills in a manual character; a Boss entry takes a typed weapon name. Observed.
- Spawn doors are assigned by dragging each door into the spawner's door list. Observed.
- A named Weapon Stockpile preset (e.g. Melee Tier 2, said to hold 17 weapons) caps its entry at that weapon count; to arm more units, add another entry. The author's "from what I understand": unverified in game.

## How a Squad_Spawner fires (decompiled game, build 25615196, read 2026-11-14)

From the game's own code (madnesswright-modtools `decomp.py`; the decompile stays outside every repository). Not yet confirmed in play beyond one sighting of a rappel team landing.

- Load order: proxies are converted before markers (`CustomStageLoader`: `Converter_Proxy.RunConversion` then `Converter_Marker.RunConversion`), so `SpawnFromDoors` resolves to the created entrances.
- The timer `SecondsInRoomTilSpawn` starts the first frame the spawner's room is the camera's current room and the player is not inside a door. With `SpawnRequirement` `MyFactionAlerted` the timer keeps restarting until that faction in the room is alerted, so the delay counts from the alarm.
- An empty door list means every entrance of the room that is not `disableSpawn`.
- **The cap:** a squad comes in only while max(living members of that faction in the room, wave units still alive) + the next squad's size <= `MaxUnitCount` (`Wave_Tandem.CanSpawnWithoutBreachingMax`), unless `IgnoreFactionAllyCount` is set, **but only once units of that wave are alive**: `Wave_Manager.CheckReadyToSpawn` skips the cap while the wave has none alive (and `Arena_Manager.minimumWaveSquads` is 0 outside arenas), so a spawner's first squad always enters when its timer ends. Corrected 2026-11-15; the 2026-11-14 reading said placed enemies hold the first squad back, which the code does not do. The cap holds back the later squads of a longer wave: for those, set the cap to placed enemies + squad size.
- Waves pause while the player is in another room. A door is picked at random among the listed ones that accept the unit (`EntranceCanReceiveCharacter`: active, vocation rules); if none does, any entrance of the room is used.
- **The timer can be outrun** (read 2026-11-15, `Squad_DataAssigner.Update`): it is stamped the first frame its room is current, is only checked while the room is current, and is never reset when the player leaves. Nothing keeps the player in the room (outside Story-mode mission waves, no lockdown) and nothing marks a room cleared. So a squad timed from entry that the player beats by clearing the room fires the moment the room is entered again. `MyFactionAlerted` reads the room's living members of the faction (Unaware when none are left), so a squad on the alarm with a short delay comes during the fight and never into an emptied room (S22).
- Worked example: Nexus Prominence build zk (round 1 of its ten rounds) raised its caps and fed every spare door this way.

## Beta SceneTools additions (2026-11-12e harvest, items 61-62, 64-65, 67-68, 70-71; beta-only, unverified in game)

From MPN_SceneTools_Testing commit messages only (testing repo, beta branch). Field and prefab names need confirming in the prefabs and tooltips before use.

- Water and fog (2025-12-04): `Hazard_WaterZone` adds water; `GlobalFog` on a room's `Camera_Point` sets that room's fog, and [Sync Visuals] copies it to the Dev_Cam on room sync.
- Lockers on Destructibles: a Locker addon on a Destructible drops its items when destroyed.
- Vessels (2026-01): `CollisionDamageMult`, `ImpactThreshold`, ignore collision with the linked seat user; a DriverAction's `AdditiveForce` adds to velocity instead of setting it, so several can drive one Rigidbody. VesselAnimationEvents exist.
- Seats: samples `Proxy_Seat` and `CO_Seat`; reticle can stay on while seated (turrets); `FaceTowards` takes a limit.
- `Marker_Character` can carry Uniforms (outfit per placed character; fields unknown, 2026-09-02).
- `Effect_ExplosionGenerator`: scripted explosions without a weapon.
- Doors: custom-door `SpawnPoints` was renamed `StartPoints` (old guides use the old name); addon effects, access lights, and a 2026-07-06 lockdown update (details unknown). Stage Start Markers since 2025-06-06.
- Camera Zones have tooltips. The 2026-07-11 "ARENA TEST SETUP" is marked unfinished by its author: custom Arena work on beta may change.

Earlier objects (2026-11-12f harvest, item 78; 2025 commits, unverified in game): `Hazard_Splosive`, `Marker_Boss`, AutoShooter, Hazards, GetOut-Zones, Debris Generators, `AnimEvents_Sound`, `CustomObj_Destructible`, `Obj_Debris`, `Obj_Disposable`, `Obj_Toy`, `Effect_MaterialScroller`, `Effect_RendererVanisher`, `Marker_Dummy` (your own Mecanim controller), Glow Effect, scene Sounds (only loops play on the first frame), Platforms and Automators for Custom Togglables, PatrolParameters and Paths on spawners, Locker and Vendor addons (take a SerialNumber), Removers (untested), Cover Points, `AnimEvent_Interact`, Tasks on Lockers, an empty Door type. Events drive many by SerialNumber: [event-actions.md](event-actions.md).

Per-component field names (Destructibles, rooms, blockers, zones, vessels, seats, staging grounds, squads, character and boss markers, Removers, hazards, effects, lockers, vendors) from the test repo tooltips: [scenetools-fields.md](scenetools-fields.md) (round g, unverified in game).
