# MP4SubRip troubleshooting

Applies to MP4SubRip 1.1.0.

## The row never starts

The app looked in the file when you added it and found no track it can extract. Picture subtitles, CEA-708, captions burned into the picture, WebVTT inside the MP4, and copy-protected files are all reported and skipped.

If the subtitles are Blu-ray pictures (PGS, usually a `.sup` or a picture track inside an `.mkv`), this is the wrong app. Use [[PGS2SRT]].

## Text subtitles worked, closed captions did not

EIA-608 captions need ffmpeg. Text tracks do not.

1. Install ffmpeg, or choose it in Settings. See [[MKVToolNix and ffmpeg]].
2. If you chose a file and it has since moved, the app will not search for a replacement. Point Settings back at automatic, or choose the new location.
3. Run the file again.

The debug log says which ffmpeg was used, or that the chosen one was missing.

## The `.srt` is not next to the video

**Save to** was set to a folder. New subtitles went there. The control is under the list and is disabled during a run. Set it back if you want files written beside each video again.

## Done · skipped (exists)

An `.srt` with that name was already in the output folder, and the existing-file setting is **Skip**. Open the existing subtitle. If it is from an older extract you no longer want, change the setting to **Overwrite** or **Add a number** and run the file again.

## The name is `Movie.srt` and you wanted `Movie.eng.srt`

Turn on **Always include language code** in Settings, then extract again. With the switch off, a single track keeps the short name. Two or more languages always get the code, either way.

## The words are there but the line breaks look wrong

Closed captions are stored as a stream of text, not as neat subtitle cards. The app splits packed captions onto their own lines, puts captions that were on screen together onto one shared time, and keeps a last caption that was shorter than a second from flashing off. A cue that is only spaces is not allowed to split one subtitle into two. If a particular file still reads badly, export the debug log and keep that `.srt`. The caption data in the MP4 may be the odd part.

## Stop left a row Pending

That is what Stop is supposed to do. The half-written subtitle is deleted. Click **Extract Subtitles** to continue. Files that had already finished stay finished.

## I cleared the list and the subtitles disappeared

Clearing the list does not delete files. **Show in Finder** on a row before you clear it, or look in the **Save to** folder. If Finder says the file is gone, it was never written or it was deleted some other way. A missing file after **Show in Finder** produces an alert rather than opening a folder.

## The app will not open

That is the unsigned-download check, not this tool. See [[If the app will not open]].

## Still stuck

Use [[Reporting a problem]]. Say whether the track was text or closed captions, and attach the debug log.