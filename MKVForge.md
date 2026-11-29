# MKV Forge

Applies to MKV Forge 1.2.0. The version is in **MKV Forge → About MKVForge**.

MKV Forge works on Matroska video files (`.mkv`) with the free tool MKVToolNix. It has two jobs:

- **Split** copies the sound, subtitles, and chapter marks out of an `.mkv` into a smaller file ending in `.mka`. The picture stays in the original file. The original is not changed.
- **Remux** builds a new `.mkv` from a video file plus a matching `.mka`. "Remux" means putting tracks into a new container without re-encoding them. The picture is not compressed again, so this step is much faster than HandBrake, and the quality of the picture does not change.

A typical reason to do both is in [[MKV Forge recipes]]: keep a full-quality copy of the audio and subtitles, shrink the picture in another program, then join them back up.

You need MKVToolNix installed first. See [[MKVToolNix and ffmpeg]].

## The window

There is no drag-and-drop and no **Open…** menu. Folders are chosen with **Choose…**.

At the top, **Split** and **Remux** are a switch. Command-1 and Command-2 change it. Each mode remembers its own folders and its own list. You cannot flip the switch while a batch is running.

The list is a queue. Each row has a checkbox, the file name, a status, and a reason when there is something you should know.

| Status | Meaning |
|---|---|
| Ready | This file will be included when you run. |
| Issue | Something is wrong. This file will not be processed. Read the Reason column. |
| Waiting | In the queue, not started yet. |
| Splitting or Remuxing | The current file. The app does one file at a time. |
| Done | Finished. The new file is in the Output folder. |
| Done · warning | Finished, and mkvmerge printed a warning. The first warning line is the reason. The file is still there. |
| Failed | Did not finish. No finished file was left behind for that row. |

**Show Ready**, in the bottom bar, hides Issue rows so the list is shorter. It does not fix them, and it is off again the next time you open the app. The summary still counts the hidden rows.

## Split

1. Switch to **Split**.
2. **Source** is the folder of `.mkv` files. The app looks at the files sitting in that folder, not inside folders within it, unless you turn on **Scan child folders** in Settings.
3. **Output** is where the `.mka` files should go. Use a different folder from Source so the results are easy to find.
4. Click **Scan** (Command-R). A count such as `Scanning… N of M` shows while it reads each file. Escape stops the scan and keeps the list you already had.
5. Read the Reason column. Uncheck any Ready row you want to skip. Space toggles the selected checkbox.
6. Click **Split** (Command-Return).

A source named `Movie.mkv` becomes `Movie.mka` in Output. That `.mka` contains every audio track, plus subtitle tracks and chapters when the source had them.

The source file needs at least one audio track. If it has no subtitles, the row stays Ready and the reason says `No subtitle tracks found`. If it has no chapters, the reason says `No chapters found`. Those are warnings, not stops. If it has no audio track, the row is an Issue and nothing is written.

Split does not delete the source `.mkv`.

## Remux

1. Switch to **Remux**.
2. **Video** is the folder of `.mkv` files that supply the picture.
3. **Audio** is the folder of `.mka` files from Split (sound, subtitles, chapters).
4. **Output** is a third folder. It cannot be the same folder as Video. Existing files there are never replaced.
5. Click **Scan**.
6. Check the pairs. Click **Remux**.

The new file is named from the pair, with an `.mkv` ending, and it contains the video track plus the audio, subtitles, and chapters from the `.mka`.

A video file that also has its own audio or subtitles is still allowed. The reason looks like `Uses video only, ignores …`. Only the picture from that file is used. The sound and subtitles come from the `.mka`.

### How a video finds its audio file

**Match on MKA Name** in Settings is on by default.

The video's name has to *begin with* the `.mka` name. Capital letters do not matter.

| Audio file | Video file | Result |
|---|---|---|
| `Show S01E01.mka` | `Show S01E01.mkv` | Matches |
| `Show S01E01.mka` | `Show S01E01 1080p.mkv` | Matches |
| `Show S01E01.mka` | `S01E01.mkv` | Does not match. The video name does not start with `Show S01E01`. |

If two `.mka` files could fit one video, the reason says **Ambiguous match**. Use **Choose Match** on that row to pick the right audio file. Those picks are forgotten if you scan again, change a folder, or change the setting.

Turn **Match on MKA Name** off only when you want a stricter rule: the names match exactly, `Movie.mkv` with `Movie.mka`.

## While it is running

The bar under the list shows progress. After the app has a feel for the speed, the caption reads like **About 2 minutes left**. That estimate stays up while the current file is being written. It is a guess, not a promise.

**Cancel** (Command-period or Escape) finishes the file it is on, then stops. Files that had not started go back to Ready. Files already Done stay Done and stay unchecked, so a second run does not redo them.

If you would rather stop the current file immediately, turn on **Cancel stops the current file immediately** in Settings. That switch is off by default. With it on, Cancel stops mkvmerge, deletes the half-written file, and puts that row back to Ready. Finished files are kept. There is no extra "are you sure?" for that click.

Hold the Option key while a batch is running and the button changes to the *other* behavior: **Force Cancel** when the setting is off, **Finish Current** when the setting is on. Option-Command-period and Option-Escape do the same thing. The bottom bar says **Stopping …** during an immediate stop.

Quitting, or closing the window, during a batch asks you to **Finish Current File**, **Quit**, or **Cancel**. Closing the window quits MKV Forge.

**Show in Finder** opens the Output folder. One finished file is selected. Several finished files open the folder with nothing selected. If the file is missing, you get an alert instead of Finder.

## What the new file does not keep

The picture, the sound, the subtitles, and the chapter marks are copied. Titles, track names, language labels, and the flags that mark a track as default or forced are not. A player or Plex may show the language as unknown afterward. That is what this version does, not a sign that the remux failed.

## Settings worth knowing

- **mkvmerge.** Automatic, or a specific file. The page lists the real search order. A chosen file that will not run does not fall back to automatic.
- **Scan child folders.** Off by default. On, Split and Remux also look through folders inside Source, Video, and Audio. Hidden folders and app bundles are skipped. Finished files still all land in the one Output folder, not in matching subfolders. Two files with the same name become one Issue: `Duplicate name in … folder`. Changing this switch clears both lists. It stays locked during a scan or a batch.
- **Match on MKA Name.** On by default. Described above.
- **Cancel stops the current file immediately.** Off by default.
- **When a batch finishes.** A notification and a Dock bounce, both on by default. They only fire when MKV Forge is not the app you are looking at, and only when the batch finishes normally.

## What it will not do

- It will not overwrite a finished file that is already in Output. Move or rename the old one, then scan again.
- It will not re-encode video or audio. Quality and file size of the picture stay whatever the video file already was.
- It will not write a separate `.srt`, `.aac`, or chapter file. Those tracks live together inside the `.mka`.
- It will not process an Issue row. Fix the reason or uncheck it. Unchecking is optional. Issue rows are already excluded.

When a row will not go Ready, see [[MKV Forge troubleshooting]].