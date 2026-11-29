# MKV Forge recipes

Applies to MKV Forge 1.2.0. Read [[MKV Forge]] once so the buttons mean something. These are the longer jobs.

Use three folders, not one. A source folder, a work folder, and a finished folder keep Scan from mixing originals with results.

```text
TV/
  original/     the big .mkv files you start with
  encoded/      the smaller picture-only (or picture-plus-ignored-audio) .mkv files
  sidecars/     the .mka files Split writes
  finished/     the .mkv files Remux writes
```

The names of the folders do not matter. The names of the *files* do.

## Shrink the picture, keep the original sound and subtitles

This is the main reason the app has both modes.

1. Install MKVToolNix and open MKV Forge. See [[MKVToolNix and ffmpeg]].
2. Switch to **Split**. Set **Source** to `original` and **Output** to `sidecars`.
3. Click **Scan**. A season folder should show one Ready row per episode. Warnings about missing subtitles or missing chapters are fine when the disc really did not have them. An Issue that says there is no audio track is not fine. That file has nothing for Split to save.
4. Click **Split** and wait. One episode at a time is normal. A long episode can sit on Splitting for a while because the audio is being copied, not because the app is stuck. The time-left caption is only a guess.
5. Leave MKV Forge. In HandBrake (or whatever you use to shrink video), encode each original to a smaller `.mkv` in `encoded`.
6. Name the encoded file so it *starts with* the sidecar's name.
   - Sidecar: `Show S01E01.mka`
   - Good encoded name: `Show S01E01.mkv`
   - Also good, because **Match on MKA Name** is on: `Show S01E01 1080p.mkv`
   - Not good: `S01E01.mkv` or `1080p Show S01E01.mkv`
7. Switch MKV Forge to **Remux**. Set **Video** to `encoded`, **Audio** to `sidecars`, and **Output** to `finished`.
8. Click **Scan**.
9. Every row you care about should be Ready. If a row says **Ambiguous match**, two sidecars could fit that video. Open **Choose Match** and pick the episode you meant. This happens when one short name is the start of a longer name, for example `Show.mka` and `Show Extra.mka` both fitting `Show Extra 1080p.mkv`.
10. Click **Remux**.
11. Click **Show in Finder**. Play one finished file and confirm the sound, a subtitle, and a chapter stop all land in the right places.

You can scan Remux as soon as Split finishes. A sidecar this session just wrote is not treated as "still changing." A file you copied in by hand is. If you copied files in the last minute, wait a minute and scan again.

## One movie, not a season

Same steps, one file. Source `Movie.mkv` produces `Movie.mka`. Encode the picture as `Movie.mkv` or `Movie 1080p.mkv`. Remux into an Output folder that does not already contain `Movie.mkv`.

If Output already has a finished `Movie.mkv` from a previous try, that row is an Issue. The app will not replace it. Move the old file out, then scan again.

## A video file that still has its own audio

HandBrake sometimes writes a stereo mix into the encoded `.mkv` along with the picture. You do not have to strip that first. Remux marks the row Ready and says `Uses video only, ignores …`. The stereo mix is left behind. The tracks inside the `.mka` are the ones that go into the finished file.

## Several discs, same episode name

**Scan child folders** can see files in subfolders, but every finished file still goes into the one Output folder. Two files both named `title_t00.mkv` become an Issue (`Duplicate name`). Rename them before the run, or scan one disc folder at a time with the setting off. Off is the default, and it is the safer one.

## Run only some of the rows

Uncheck the rows you do not want. **Show Ready** can hide Issues while you do that. Click Split or Remux. Checked Ready rows run. Unchecked rows stay put.

If you cancel and start again, Done rows stay unchecked. You do not have to remember which episodes already finished.

## After it looks done

Open the finished `.mkv` in a player, not only in Finder. Check:

- The picture is the small encode, not the original.
- The audio language you expected is actually there. Track *names* and language labels are dropped on purpose, so the player may say the language is unknown even when the right audio is playing.
- Subtitles turn on.
- Chapters skip to the right places.

The original folder is still the untouched disc rip. The app does not delete it.