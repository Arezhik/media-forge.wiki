# PGS2SRT troubleshooting

Applies to PGS2SRT 0.3.1.

## The words are nonsense, but the row says Done

Recognition finished. It just guessed badly. Check these in **Settings → Recognition** before you run the file again:

- **Subtitle language** matches the words on screen. English is the default, and it is the wrong choice for a disc in another language.
- **Detect italics** is off, unless you meant to proof every italic line.
- The file really is PGS. A text subtitle that was already an `.srt` inside the MKV does not need this app, and a VobSub (DVD-style) picture track is not PGS. Those rows should be skipped, not converted. If a non-PGS track was selected by hand, uncheck it.

Then look at the `.srt`. Search for `OCR failed`. Those are pictures with no usable guess. Lines flagged as under 60% confidence are the ones to proof first. The row's "N to check" count is that list.

Saving a second time next to the original will ask before it overwrites, unless you set **Add a number** or **Skip**.

## A lot of lines say `[OCR failed]`

The pictures may be very small, very stylized, or a language Vision does not read well. The cue is still in the file, with the right time, so you can type the line without retiming it. Lower **Pictures to read at once** only if you are trying to take load off the Mac. It will not make the guesses better.

## The MKV failed and a `.sup` of the same disc worked

The app reads the MKV itself. When that read fails and MKVToolNix is installed, it tries `mkvmerge` and `mkvextract` for that file only. The debug log says which path it used.

If the native read fails and MKVToolNix is not installed, the row shows the native error. Installing MKVToolNix gives it the backup path. See [[MKVToolNix and ffmpeg]]. You still do not need it for `.sup` files.

## The MKV was skipped

It has no PGS track, or **Choose subtitle tracks for each MKV** is on and no track was checked. Turn the setting off to take the English PGS track, or the first PGS track, automatically. Or turn it on and check the tracks you want.

## Reveal in Finder says the subtitle is missing

The source may have been moved after the run, or the row was cancelled before a file was written. Cancel does not leave a partial `.srt`. Convert the source again if it is still in place.

## It asked about notifications, and I do not want them

**Settings → Notifications** can send a notice whenever a batch finishes, only when something fails, or never. A notice is sent only when PGS2SRT is not the active app. The line at the bottom of the window is the same information, either way.

## Two episodes wrote one subtitle, or one replaced the other

Two sources with the same name, in different folders, both want `Movie.srt` if you save everything into one folder. The app gives them separate names when they are in the same batch. If they were separate runs, **Overwrite** will ask before it replaces a file. **Apply to all** repeats that answer for the rest of the drop. Use **Add a number** or **Skip** if you do not want to be asked, and do not want replacements.

## The fan got loud

Each file is read one at a time, but several pictures inside it are recognized at once. The default is 4. Set **Pictures to read at once** to 1 or 2. The result is the same. It just takes longer.

## The app will not open

See [[If the app will not open]].

## Still stuck

Use [[Reporting a problem]]. The useful extras for this app are the language you selected, whether the source was a `.sup` or an `.mkv`, and a short quote of the row's error. You do not need to send the whole video.