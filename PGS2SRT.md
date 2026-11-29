# PGS2SRT

Applies to PGS2SRT 0.3.1. The version is in **PGS2SRT → About PGS2SRT**.

Blu-ray subtitles are pictures, not text. The file that holds those pictures is often a `.sup`. The picture format is called PGS. A player cannot search it, and a normal subtitle editor cannot open it, because there are no letters stored in the file. There is only a series of images and the times they should appear.

PGS2SRT reads those pictures on your Mac and writes an `.srt` text subtitle. The reading is done by Apple's Vision framework, the same family of text recognition as Live Text. You do not install Tesseract, Python, or a separate OCR program. The Mac does it.

It also accepts an `.mkv` that contains PGS tracks, and a folder full of either.

## Add the files

1. Open PGS2SRT.
2. Drop one or more `.sup` files, `.mkv` files, or a folder onto the window. A folder is searched all the way down. Every `.sup` and `.mkv` in it is queued.
3. Or click **Open…**, or choose **File → Open…**.

You can also drop files on the Dock icon, or right-click a `.sup` in Finder and choose **Open With → PGS2SRT**. If the app is missing from that menu, open it once from Applications, or move it there, and try again. Drops join the window that is already open. A second window is not created. An empty folder gets a note that no `.sup` or `.mkv` was found.

## Watch the row

Each file goes from Waiting, to Converting, to Done or Failed. During Converting the count looks like `120/777`. That is how many pictures have been read, not how many files are in the queue.

An `.mkv` may first sit on extracting, while the PGS track is pulled out. The app reads MKV files itself. If one file cannot be read that way and MKVToolNix is installed, that file alone is read with `mkvmerge` and `mkvextract` instead. The debug log says when that backup path was used. You do not have to install MKVToolNix for a `.sup`, or for an `.mkv` the app can already read.

When the row says Done, it also says how many cues were written. A cue is one subtitle card: the words and the times. If some pictures could not be read, the count of those is shown too. Those lines are kept in the `.srt` as `[OCR failed]` so the timing is not silently missing. You can search the subtitle file for `OCR failed` later and type those lines yourself.

**Reveal in Finder** selects the new `.srt`. If the file is not there, Reveal says so.

**Cancel** stops that file. **Cancel All** stops the queue. A cancelled file is not saved as a half-finished `.srt`.

If you are converting more than one file, the footer shows progress such as `Converting 2 of 5`, and a summary when it finishes, such as `3 done, 1 failed, 1 skipped in 2m 14s`. The Dock icon shows how many outputs are left.

The first batch may ask whether PGS2SRT can send notifications. Allow it if you want a notice when a batch finishes while you are in another app. Saying no does not affect the conversion. The summary line in the window still works. Settings can limit the notice to failures, or turn it off.

## Where the `.srt` goes

By default it is written next to the source, with the same name. `Movie.sup` becomes `Movie.srt`. `Movie.mkv` becomes `Movie.srt`.

**PGS2SRT → Settings…** has three panes: General, Recognition, and Notifications. The window reopens on the pane you used last. The choices stick on this Mac.

**Save .srt files** is either next to the source, or one folder you choose.

**If the .srt already exists:**

- **Overwrite** is the default. It asks before replacing a file. Replace really does erase that file. **Apply to all** uses your answer for the rest of the files you just dropped, so a folder does not ask once per file.
- **Add a number** writes `Movie 2.srt`, `Movie 3.srt`, and so on. It does not ask.
- **Skip** leaves the existing file alone. It does not ask.

Two files in one batch that would both be named `Movie.srt` get different names, so one does not erase the other.

## Getting a better read

On the Recognition pane:

- **Subtitle language** is the language Vision looks for. English is the default. Set it to the language that is actually on screen. A French disc read as English will guess wrong more often.
- **Pictures to read at once** is a number from 1 to 8. The default is 4. Files are still converted one at a time, so the progress count stays readable. This number is only how many pictures *inside* the current file are read together. Lower it if a big disc makes the fan loud. Raising it does not change the words, only the speed.
- **Flag lines below 60% confidence** is on by default. A line Vision is unsure about is marked for review, and the row counts them, for example `Done · 812 cues · 6 to check`. The `.srt` is the same whether you save right away or hold the file for review. Failures that say `[OCR failed]` are not counted a second time as low confidence.
- **Detect italics** is off, under Experimental. Leave it off. On a real Blu-ray it often marks ordinary upright dialogue as italic. Turn it on only if you are willing to check every italic line.

If you see a choice between saving right away and holding for review, use review when the row says there are lines to check. Both paths write the same kind of `.srt`. Review is there so you can look at the unsure lines before you trust the file.

## An MKV with more than one subtitle track

**Choose subtitle tracks for each MKV** is off by default. Off means: use the English PGS track, or the first PGS track if there is no English one, and save `Movie.srt`.

Turn it on when the file has several PGS tracks and you want a say. The row shows **Tracks: N of M**. Check the ones you want. One track still saves `Movie.srt`. Several tracks save names like `Movie.en.srt`, `Movie.en.forced.srt`, and `Movie.es.srt`. Click outside the list to close it. If no track is checked, that file is skipped.

An `.mkv` with no PGS track is skipped. Picture subtitles in some other format are not converted.

## What the `.srt` looks like

Cue numbers, times in the form `00:01:02,345`, and the words. Line endings are the Windows-style ones most players expect. A picture that could not be read stays in the file as `[OCR failed: …]` rather than disappearing, so the later cues do not shift in time.

Common recognition junk is cleaned up: a lone lowercase L that should be a capital I, a bar read as a letter, extra spaces, stray marks. A real space in something like `it 'cause` is kept. A broken contraction like `don ' t` is joined.

## What it will not do

- It will not read subtitles that are not PGS. MP4 text subtitles belong in [[MP4SubRip]].
- It will not translate. The language setting tells Vision what to expect. It does not turn Japanese into English.
- It is not a full subtitle editor. Review is for checking what the recognition just did.
- The downloaded app is not notarized. The first open is covered in [[First launch]].

See [[PGS2SRT troubleshooting]] when a row fails or the words are nonsense.