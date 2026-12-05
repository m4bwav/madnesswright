# Build recipes: maps from video, generated rooms, headless builds

Read when recreating a map from a video, generating rooms by script, or building without opening the Unity editor. Linked from [SKILL.md](../SKILL.md) Steps 3 and 5.

## Recreating a map from a video

Recreating a map from a video: build the room table from frames, not from a written summary (a pasted summary of NEXUS: HANK RAID was mostly invented). Pull the video at 480 to 720p (`uvx yt-dlp -S res:720`), make contact sheets (`ffmpeg -vf fps=1/4,tile=4x6`) and keep full-size frames per room to check renders against (L-20261111-10 `rooms-from-frames`).

## Generated rooms: check overlaps before building

Before building a generated room, check overlaps: wall filler must not cross a door, window or sign, and no prop may stand in a door opening. Dump each room's renderer bounds to JSON and run polywright's `pw.py overlaps <room>.json` (L-20261111-7 `wall-filler-crosses-doors`). For the look, render the rooms and have artwright-judge score them against the reference frames.

## Headless build

Headless build (verified 2026-11-10 in Unity 2019.2.6f1, used for every Nexus Prominence build since): an editor script's public static method opens the scene, runs SYNCH VISUALS by invoking the room inspector's private `ActivateRoomVisuals` through reflection, saves, then invokes `AssetBundle_Builder_Editor.Build_Compressed` (private static) the same way; run `Unity.exe -batchmode -projectPath <SceneTools> -executeMethod <Class>.<Method> -quit -logFile <file>` and read the log for errors (example: examples/NexusProminence/Editor/NexusBatch.cs).
