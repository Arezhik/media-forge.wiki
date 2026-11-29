# MP4SubRip

Applies to MP4SubRip 1.1.0. The version is in **MP4SubRip → About MP4SubRip**.

MP4SubRip reads an `.mp4` and writes the text subtitles stored inside it as `.srt` files. An `.srt` is a plain-text subtitle: a number, a start time, an end time, and the words.

Nothing starts when you drop a file. The file is only added to the list. You click **Extract Subtitles** when the list looks right.

## What it can read

Two kinds of subtitle track:

- **Text subtitles stored in the MP4.** These are often called `tx3g`. They are what you get when someone has already muxed an SRT into an MP4. The app reads these itself. ffmpeg is not required.
- **EIA-608 closed captions** stored as their own track (`c608`). These need ffmpeg. See [[MKVToolNix and ffmpeg]].

As soon as a file is added, the app looks inside it and shows the languages it found, plus whether it saw closed captions or picture subtitles. A file with nothing it can extract is marked then and is not started.

## What it skips

These are reported on the row and left alone. The app does not crash on them, and it does not pretend it wrote a subtitle.

- CEA-708 captions (the newer caption format)
- Captions that exist only inside the video picture
- Picture subtitles, such as PGS or VobSub. Those need [[PGS2SRT]], and only PGS is supported there.
- WebVTT stored inside an MP4
- Copy-protected files

If ffmpeg is missing, a text track is still extracted. A closed-caption track is skipped.

## Add the files

Any of these put files on the list:

- Drop files, or a folder, on the window.
- Click **Add Files** (Command-O).
- Drop files on the Dock icon.
- In Finder, right-click a file and choose **Open With → MP4SubRip**. If the app is not listed, open it once from the Applications folder and try again.

A second drop joins the window that is already open. Adding a file that is already listed highlights that row instead of adding it twice.

## Extract

1. Look at the list. Confirm the language chips match the tracks you expected.
2. Choose where the `.srt` files go. **Save to**, under the list, writes every new subtitle into one folder you pick. Leave it alone to write each `.srt` next to its video. The last few folders are remembered. **Save to** cannot be changed while a run is going.
3. Click **Extract Subtitles** (Command-Return).

Each row moves from Pending to Extracting to Done. The bar shows how many files are finished and how many are in flight, and a time-left guess once the speed settles. The Dock icon shows how many files are left, and clears when the run is idle.

When the run finishes, the window says how many `.srt` files were saved. Files that already existed and were skipped are mentioned and are not counted as new. **Show in Finder** reveals a single subtitle, or opens the output folders when there are several.

## Names

| What was in the MP4 | File you get |
|---|---|
| One text track | `Movie.srt` |
| English and Spanish | `Movie.eng.srt` and `Movie.spa.srt` |
| An English track marked forced | `Movie.eng.forced.srt` |

The three-letter codes (`eng`, `spa`) are the language codes stored in the file.

**Always include language code** in Settings is off by default. Turn it on when you want even a single track to be named `Movie.eng.srt` instead of `Movie.srt`. The choice is remembered and used on the next run.

## If an `.srt` with that name is already there

Settings offers three choices:

- **Skip** leaves the existing file alone. The row ends as **Done · skipped (exists)**.
- **Overwrite** replaces it. There is no question in the middle of a batch.
- **Add a number** writes `Movie 2.srt`, then `Movie 3.srt`, and so on.

Skip and Add a number treat a name another row is already about to use as taken, so two jobs do not write the same file. Overwrite waits its turn for that name.

## One file at a time, or several

Settings has a mode, remembered between opens:

- **One at a Time** is the default. It is the easier mode to watch.
- **Parallel** extracts several files at once. A stepper sets how many, from 2 to 8.

You cannot change this while a run is going. Files you add during a run join that run.

## Stop, clear, try again

- **Stop** (Command-period) cancels the files that are in flight, deletes a half-written `.srt`, and leaves those rows Pending. Click **Extract Subtitles** again to finish them.
- **Clear** removes finished rows from the list. It does not delete anything on disk. Failed rows stay. Hold Option, or use **Clear All Finished**, when you also want the failures gone.
- A failed row can be run again from that row. The reason is on the row. A longer message is in the tooltip, and **Show Error…** shows the whole thing.
- The small control on a finished row removes that row from the list only.

## Settings

- Where ffmpeg is. Automatic uses the Homebrew copy when one is installed, or you choose a file. A chosen file that is missing is not replaced by another ffmpeg. Closed captions are skipped in that case. Text tracks still work.
- **Always include language code.**
- One at a time, or parallel, and how many files parallel may run.

The debug log's first lines repeat the ffmpeg path, its version, whether it was automatic, the language-code switch, and the concurrency number. **Help → Export Debug Log…** saves that log on the Desktop.

## What it will not do

- It will not create subtitles from speech. If the MP4 has no subtitle track, there is nothing to extract.
- It will not turn picture subtitles into text. Use PGS2SRT for Blu-ray PGS.
- It will not burn subtitles into the picture or change the video.

See [[MP4SubRip troubleshooting]] when a row will not become Done.