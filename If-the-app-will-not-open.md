# If the app will not open

macOS treats a downloaded app that is not notarized as untrusted. The wording changes a little by macOS version. The fixes are the same for all three apps. The examples use MKV Forge. Swap in the other app's name if that is the one you downloaded.

## "Apple could not verify" or "can't be opened"

1. Control-click (or right-click) the app.
2. Choose **Open**.
3. Click **Open** in the dialog.

If that dialog never appears because you already double-clicked:

1. Open **System Settings → Privacy & Security**.
2. Scroll to Security.
3. Click **Open Anyway**.
4. Open the app again and confirm **Open**.

You should only have to do this once for that copy of the app. A newly downloaded zip is a new copy, so the prompt comes back after an update.

## "Damaged and can't be opened" or "move it to the Trash"

The app is usually fine. macOS set a quarantine flag when the zip was downloaded, and the flag is confusing the check.

1. Move the app to **Applications** if it is not there already.
2. Open **Terminal**. It is in **Applications → Utilities**. You can also press Command-Space, type `Terminal`, and press Return.
3. Copy one of these lines and paste it into Terminal, then press Return. Nothing prints when it works.

MKV Forge:

```bash
xattr -dr com.apple.quarantine /Applications/MKVForge.app
```

MP4SubRip:

```bash
xattr -dr com.apple.quarantine /Applications/MP4SubRip.app
```

PGS2SRT:

```bash
xattr -dr com.apple.quarantine /Applications/PGS2SRT.app
```

4. Open the app again with Control-click → **Open**.

That command only removes the "this came from the internet" mark. It does not change the app. If the app does not live in Applications, change the path. A Desktop copy of MKV Forge would be:

```bash
xattr -dr com.apple.quarantine ~/Desktop/MKVForge.app
```

## It opens, then nothing useful happens

That is no longer an install problem. Use the troubleshooting page for the app:

- [[MKV Forge troubleshooting]]
- [[MP4SubRip troubleshooting]]
- [[PGS2SRT troubleshooting]]