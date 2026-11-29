# MKV Forge troubleshooting

Applies to MKV Forge 1.2.0. The Reason column is the app telling you why a row will not run. Start there. The messages below are the ones you are most likely to see.

## MKVToolNix wasn't found

MKV Forge cannot do either job without `mkvmerge`. Install MKVToolNix, or choose the file in Settings. Steps are in [[MKVToolNix and ffmpeg]].

## Can't run this mkvmerge

Settings is pointed at a file that is missing or that will not start. The app will not pick a different one for you. Switch the setting back to automatic, or choose the `mkvmerge` inside a working MKVToolNix install.

On an Intel Mac, a very new MKVToolNix has occasionally failed while the previous release worked. The debug log records the version. **Help → Export Debug Log…** saves it to the Desktop.

## The row is an Issue

| Reason | What it means | What to do |
|---|---|---|
| No audio track | Split has nothing to put in the `.mka`. | This file cannot be split. Remux needs that audio from somewhere else. |
| No video track | The file in the Video folder has no picture. | Point Video at the encoded `.mkv`, not at a sidecar. |
| No audio and no subtitle tracks | The `.mka` is empty of both. | Split the original again. Do not point Audio at a video file. |
| Duplicate name | Two files in the scan would produce the same output name. Common with **Scan child folders** and disc names like `title_t00`. | Rename one, or scan one folder at a time. |
| Ambiguous match | More than one `.mka` could belong to that video. | Use **Choose Match** on the row. |
| Output already exists | A finished file with that name is already in Output. The app will not overwrite it. | Move the old file, then scan again. |
| Output folder is the same as the video folder | Remux refuses to write into the folder it is reading pictures from. | Choose a separate Output folder. |
| Still changing | The file was modified in the last minute, usually because it was just copied. | Wait a minute and scan again. Sidecars Split just wrote in this session are not held to that rule. |
| Not a Matroska file, or unreadable | The ending says `.mkv` or `.mka`, but the contents are not. | Try the file in MKVToolNix's own info tool. If that cannot read it, MKV Forge cannot either. |

`No subtitle tracks found` and `No chapters found` are warnings. The row can stay Ready. Split will still write the audio.

## Done · warning

mkvmerge finished with a warning (its exit code 1). The file was still written. Open it. If the picture, sound, and subtitles are right, the warning was informational. The Reason column has the first line mkvmerge printed. The debug log has the rest.

## Failed

The finished file for that row was not kept. A half-written temp file is deleted. The other rows in the batch still run.

Fix the reason if there is one, then run again. Already Done rows stay unchecked, so they are not repeated.

## Cancel feels like it ignored me

By default Cancel lets the current file finish, then stops. That can take as long as the rest of that episode. The files that have not started go back to Ready.

To stop the current file now, either:

- turn on **Cancel stops the current file immediately** in Settings before you click Cancel, or
- hold Option so the button says **Force Cancel**, then click it.

Immediate cancel deletes the partial result for the file it stopped. Finished files stay.

## Show in Finder does nothing useful

If the output file was moved or never written, you get an alert and Finder stays closed. Scan and run that row again. Show in Finder selects a single file. With several files it opens the Output folder and leaves the selection alone, so the window is not stretched across the screen.

## The language is missing in Plex or the player

The remux copies the tracks and drops titles, track names, language labels, and default or forced flags. The audio is still the audio you put in the `.mka`. You can set the language later in MKVToolNix Header Editor or in Plex. MKV Forge does not have a field for that.

## Nothing is drag-and-drop

That is how this app works. Use **Choose…**. Dropping a file on the window will not add it.

## Still stuck

Use [[Reporting a problem]]. Include the Reason text and the debug log.