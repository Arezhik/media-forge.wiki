# Glossary

Short meanings for the words these guides use. You do not need to memorize them.

**MKV.** A Matroska video file, ending in `.mkv`. It can hold a picture, several audio tracks, several subtitle tracks, and chapter marks in one file.

**MKA.** A Matroska file with no picture, ending in `.mka`. MKV Forge uses it as the sidecar that carries sound, subtitles, and chapters.

**MP4.** A different container, ending in `.mp4`. Common from phones, downloads, and some encoders. MP4SubRip is the app for subtitles stored in this kind of file.

**SRT.** A text subtitle file, ending in `.srt`. Each entry has a number, a start time, an end time, and the words. Most players and Plex can use it.

**SUP.** A file of Blu-ray subtitle pictures, ending in `.sup`. There is no text in it until a program such as PGS2SRT recognizes the letters.

**PGS.** Presentation Graphic Stream. The Blu-ray subtitle picture format. PGS2SRT reads this and does not read DVD-style VobSub pictures.

**Track.** One stream inside a container: the picture, or one language of audio, or one language of subtitles. A file can have many tracks.

**Forced track.** A subtitle track meant to appear even when the viewer has subtitles turned off, usually for a short stretch of foreign dialogue. The apps keep that fact in the file name (`.forced.`) when they can.

**Remux.** Putting existing tracks into a new file without re-encoding them. The picture is copied, not compressed again, so the step is fast and does not change picture quality.

**Encode.** Actually compressing the picture or the sound, which is what HandBrake does. MKV Forge does not encode. PGS2SRT's "recognition" is also not an encode. It is reading letters off pictures.

**Mux.** The general word for packing tracks into a container. Remux is the case where you are packing them again.

**tx3g.** Text subtitles stored inside an MP4. ffmpeg often calls the same thing `mov_text`. MP4SubRip reads these without ffmpeg.

**EIA-608.** An older closed-caption format (`c608`). MP4SubRip can extract it when ffmpeg is installed.

**CEA-708.** A newer closed-caption format. MP4SubRip reports it and skips it.

**OCR.** Optical character recognition. Turning a picture of letters into text. PGS2SRT does this on the Mac with Apple Vision. A line it cannot read is left as `[OCR failed]` so you can see the gap.

**mkvmerge.** The command-line program inside MKVToolNix that MKV Forge runs. You do not have to type it.

**ffmpeg.** A command-line media tool. MP4SubRip uses it only for EIA-608 captions.

**Quarantine.** A mark macOS puts on downloaded files. It is why a new app can be described as damaged. Removing the mark is covered in [[If the app will not open]].

**Notarized.** Apple has checked a signed app and issued it a ticket. These three apps are not notarized, so the first open needs the **Open** / **Open Anyway** steps.