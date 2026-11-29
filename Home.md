# Home

These pages explain how to use the three Mac apps in the media-forge project. They are written for someone who is comfortable on a Mac and has worked with video files before, and who does not need a tour of the code.

You do not need Xcode, Terminal, or a programming background for the everyday steps. Terminal shows up once, only if macOS claims a downloaded app is damaged.

## Which app do you want?

| You have… | Use | What you get |
|---|---|---|
| A large `.mkv` and you want its sound, subtitles, and chapters pulled off so you can shrink the picture, then put them back | [[MKV Forge]] | A small `.mka` file, then a finished `.mkv` |
| An `.mp4` that already has text subtitles or old closed captions inside it | [[MP4SubRip]] | One or more `.srt` files |
| A Blu-ray subtitle file (`.sup`), or an `.mkv` whose subtitles are pictures rather than text | [[PGS2SRT]] | An `.srt` file read from those pictures |

An `.mkv` and an `.mp4` are both video files. The ending tells you which container the file uses. An `.srt` is a text subtitle file: the words, plus the times they should appear. An `.mka` is a Matroska file that holds sound, subtitles, and chapters, and no picture.

## Before any of the apps

1. [[First launch]] — where to get the app, where to put it, and the one-time "macOS can't verify this" step.
2. [[MKVToolNix and ffmpeg]] — two free tools the apps can call. You do not install both for every app.
3. [[If the app will not open]] — the damaged-app message and the Privacy & Security click.

## Versions these pages match

Check the version in the app's **About** window if a button is not where a page says it is.

- MKV Forge 1.2.0
- MP4SubRip 1.1.0
- PGS2SRT 0.3.1

All three need macOS 15 or later, on Apple silicon or Intel.

## What these pages are not

The README files in the project are for building and changing the apps. Build steps, test commands, and version-bump rules stay there on purpose.