# First launch

These steps are the same for MKV Forge, MP4SubRip, and PGS2SRT. Do them once per app.

The apps are not signed with an Apple Developer account, and they are not notarized. macOS will stop the first open until you allow it. That message does not mean the download is corrupt.

## Get the app

1. Open the project's [Releases](https://github.com/Arezhik/media-forge/releases) page.
2. Download the zip for the app you want. The name looks like `MKVForge-1.2.0-universal.zip`, `MP4SubRip-1.1.0-universal.zip`, or `PGS2SRT-0.3.1-universal.zip`.
3. Double-click the zip. macOS makes a folder with an app inside: `MKVForge.app`, `MP4SubRip.app`, or `PGS2SRT.app`.
4. Drag that app into your **Applications** folder. You can leave it on the Desktop, but Applications is easier to find later, and Finder's **Open With** menu behaves better after the app has been opened from there once.

"Universal" means the same app runs on both Apple silicon and Intel Macs.

## Open it the first time

1. Do not double-click yet. Hold the Control key and click the app (or right-click it).
2. Choose **Open**.
3. In the dialog, click **Open**.

If you already double-clicked and macOS only offered **Done**:

1. Open **System Settings**.
2. Go to **Privacy & Security**.
3. Scroll to the Security section.
4. Click **Open Anyway** next to the app name.
5. Try **Open** again.

If the message says the app is damaged and can't be opened, use [[If the app will not open]]. That is a quarantine flag, not a broken download.

## After it is open

- One window is the whole app. Closing that window quits MKV Forge. The other two apps follow normal Mac window behavior: closing the window leaves the app running until you quit it.
- **Settings** is under the app name in the menu bar, or press Command-comma.
- **Help → Export Debug Log…** writes a text file on the Desktop. You only need it when something fails and you want a second person to see what the app tried. See [[Reporting a problem]].

## What the apps will not do

They do not copy themselves into a protected system folder, and they do not need an Apple ID. They are not sandboxed, which is why they can write a new file next to the video you gave them. They do not upload your videos anywhere.