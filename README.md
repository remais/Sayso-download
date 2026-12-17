# Sayso download

Local speech-to-text dictation for Windows. Press a hotkey, talk, and the text is typed
where your cursor is. Everything runs on your own PC: no account, no cloud.

## Install

1. Go to **Releases** (right side) → latest → download `Sayso-Installer.zip`.
2. Right-click the ZIP → **Extract All** → Extract.
3. Open the extracted folder and double-click `INSTALL.cmd`.
   - "Windows protected your PC"? Click **More info** → **Run anyway**
     (the app is not code-signed).
4. Sayso starts. Pick a speech model on first start; it downloads once.
   For Dutch, **Whisper Large v3** works best.

No admin rights needed. Default hotkey: `Ctrl+Space`.

**Update:** run `INSTALL.cmd` from a newer ZIP. Settings and models are kept.
**Uninstall:** Settings → Apps → Installed apps → Sayso → Uninstall.

## Requirements

Windows 10 or 11 (64-bit), a microphone, and Microsoft Edge WebView2 Runtime
(built into Windows 11; the installer opens the download page if it is missing).

## Credits

Based on [Handy](https://github.com/cjpais/handy) by CJ Pais, MIT license (see `LICENSE`).
Not affiliated with the Handy project or with other apps named Sayso.
