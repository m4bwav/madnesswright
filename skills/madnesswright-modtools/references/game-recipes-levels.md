# Game recipes: levels, Playground lists and enemy arrival

Split out of [game-recipes.md](game-recipes.md). Read for patches that touch levels, rooms, the career save, Playground lists, difficulty, or when a scene's enemies arrive.

## Levels, rooms and the career save

- Which level: `Game_Manager.currentGameMode`, `Stage_Manager.currentStage` (a card; null in some hubs; `FullName` to show) and `Game_Manager.GameTransitions.NameOrPathOfCurrentScene()` (path for .sobj scenes). There is no level index.
- Rooms have no id: match `name` plus `SerialNumber`, then nearest position, over `Room_Main.allRooms`. Save each character's `myRoom`; no lookup from a position exists.
- Story, arena and custom stages lock a room you leave (`amLockedOut`, GameObject off, temporary squads cleared). A room's own characters spawn when the player first enters it (`RoomBecomesFocus`). `TeleportTo(pos, forward, room)` on the player's body enters the room the same way.
- Never call `InteractiveMode.ClearAll_DoIt()` outside the Playground: it removes squadmates, bosses and scripted characters in the room.
- `RemoveFromGame()` fires every death callback: kill counters, `CharacterDies` events, wave kills, and `FactionDead` when the last of a faction goes (it latches). Spawn replacements before removing.
- Scripts find characters by serial number; a spawned character has none until `SetSerialNumber`. Leave characters with a serial, `amEssential`, the player squad (`Squad_Main.AmPlayerSquad`), bosses (`AmType_Boss()`) and cutscene actors (`myCutscene`) alone.
- Arena waves count squad rosters; a spawned unit joins the running wave with `WaveContainer.AddUnit(c)`. Pause is blocked between waves.
- `Game_Manager.SaveCareer()` runs on every stage start (`Stage_Manager.StageSelectedFromMenu`) and wave start and end, not on death or restart. Starting a story stage by code writes the career; switching Playground stages with `GameTransitions.LoadScene` does not. Keep spawned characters out of the player's squad outside the Playground (their ids would go into `IDs_Squad`).
- Every scene load clears all pause sources (`ClearPauseGame`) and every spawned character.

## Playground lists and difficulty (2026-11-12c harvest, items 47-48; source code)

- Show every character and weapon in Playground (NEMUnrestrictedPlayground, https://github.com/NotEnoughMadness/NEMUnrestrictedPlayground): Postfix on `InteractiveMode.Start`; build `StatCard_Base.ReturnAllCardsByType<StatCard_Character>().ToList()` (and `StatCard_Weapon`), sort with `.SortCards<T>()` as vanilla does, and write them into the private fields `allDudes_Spawn`, `allDudes_Morph` and `allWeapons` with `Traverse.Create(__instance).Field(name).SetValue(list)`. Game version not stated (repo pushed 2026-04-10); check the names with decomp.py first.
- Force a bool method with a skipping Prefix (MadnessModeUnlocked, https://github.com/NotEnoughMadness/MadnessModeUnlocked, Workshop 3698921952): unlocks Madness difficulty without a Tough clear.

```csharp
[HarmonyPatch(typeof(UI_StageMenu), "CanPlayHighestDifficulty")]
static class UnlockMadness { static bool Prefix(ref bool __result) { __result = true; return false; } }
```

Both source-code-confirmed, unverified in game.

## When a scene's enemies arrive: placed walker vs door squad

Read in Nexus Prominence round 8 (decompiled build, 2026-11-14). `Converter_Marker` copies a placed `Marker_Character.SpawnFromDoor` into `Char_DataAssigner.SpawnToEntranceOrVehicle`. The character spawns as soon as its room becomes current (`CanSpawnOnSceneStart`, then `Update` while `SpawnEnabled` and nothing is created yet) and is handed straight to that door (`Person_Repository.GiveCharacterToMe`). It walks in on room entry: no delay, no alarm condition. For a walk-in in the middle of a fight, use a `Marker_Squad` with `SpawnFromDoors`. `Squad_DataAssigner.Update` resets its clock on every pulse tick while `SpawnRequirement` is false (`MyFactionAlerted` = the room's highest alert for the faction is not Unaware), then spawns `SecondsInRoomTilSpawn` after the requirement first holds. Neither runs while the focal character stands in an entrance. Source-code-confirmed, unverified in game.
