# MKVToolNix and ffmpeg

Two free programs do the heavy work. The apps look for them on your Mac. You do not install both unless you use more than one app.

| App | What it needs |
|---|---|
| MKV Forge | MKVToolNix, every time. The program it runs is `mkvmerge`. |
| MP4SubRip | ffmpeg, only for one kind of closed caption. Ordinary text subtitles in an MP4 do not need it. |
| PGS2SRT | Nothing, for a normal `.sup` or `.mkv`. MKVToolNix is a backup only when PGS2SRT cannot read a particular `.mkv` itself. |

## MKVToolNix

MKVToolNix is the usual Mac tool for taking Matroska files apart and putting them back together. MKV Forge does not include it.

Pick one install. You do not need both.

**If you do not use Homebrew,** download MKVToolNix from [mkvtoolnix.download](https://mkvtoolnix.download/) and drag the app into **Applications**. Leave it there. MKV Forge looks inside `MKVToolNix.app` in Applications.

**If you already use Homebrew,** this is enough:

```bash
brew install mkvtoolnix
```

Homebrew is a command-line installer. If you have never opened Terminal for that, use the download above instead. There is no benefit to learning Homebrew just for this.

MKV Forge looks in this order:

1. `/opt/homebrew/bin` (Homebrew on Apple silicon)
2. `/usr/local/bin` (Homebrew on Intel, and a lot of other installs)
3. An MKVToolNix app in **Applications**
4. Anywhere else your `PATH` already lists

Open MKV Forge. If the tool was found, you will not see an orange banner. If you see **MKVToolNix wasn't found**, either install it or, in **Settings**, choose the `mkvmerge` file yourself.

If you point Settings at a copy and that copy is missing or will not run, the window says **Can't run this mkvmerge**. The app will not quietly switch back to another copy. Choose **automatic** again, or pick a copy that runs.

## ffmpeg

ffmpeg is a command-line program that can read and write almost every media format. MP4SubRip uses it for a narrow job: discrete EIA-608 closed captions, which are an older caption track stored beside the video. Text subtitles that were already stored in the MP4 (often called `tx3g`, or `mov_text` in ffmpeg) are read by the app itself.

**If you already use Homebrew:**

```bash
brew install ffmpeg
```

**If you do not,** install a normal Mac build of ffmpeg and leave the `ffmpeg` program somewhere on your `PATH`, or choose that file in MP4SubRip's **Settings**. A widely used Mac build is listed from [ffmpeg.org/download.html](https://ffmpeg.org/download.html).

In Settings, **Automatic** means "use the one you found." A path you choose is used alone. If that file is missing, a closed-caption track is skipped and the app does not hunt for a different ffmpeg.

## How to tell which one the app is using

**Help → Export Debug Log…** writes a file on the Desktop. Near the top it records the tool's path and version, and whether it was found automatically or chosen in Settings. You do not have to read the rest of the log.