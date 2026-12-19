# RokeSnap privacy

RokeSnap v1.0.0 is a Windows screenshot app by RokeSojo. It works entirely on your PC. It has no account, ads, analytics or uploads, and contains no network client. RokeSojo never receives your screenshots, settings or anything you type.

## What RokeSnap reads

* **The screen, only when you ask.** A capture starts only from a shortcut, the tray menu or the app. RokeSnap never records video or sound and never watches the screen in the background. Burst and countdown captures take a fixed number of stills that you start. SnapBack shows screenshots you already saved.
* **The keys you set as shortcuts.** A keyboard hook compares each key with your shortcuts and passes everything else on at once. RokeSnap never records, stores or sends what you type. The hook ends when RokeSnap is paused or closed.
* **The app in front** (its program name and window title) to name files by app or game, to apply per-game settings and to recognize full-screen games.
* **Your clipboard, never.** RokeSnap writes captures to the clipboard. It doesn't read or watch it.

## What stays on your PC

* **Screenshots** go to `Pictures\RokeSnap` or the folder you choose. With **Clipboard-only mode**, nothing is saved: no file, history entry, thumbnail, text index or temporary export.
* **Settings**, recent captures for SnapBack and the last shortcut test are in `%APPDATA%\RokeSnap`, with a diagnostics log of methods, sizes and timings. The log never contains pictures, text or keystrokes.
* **The gallery index and thumbnails** are in `%LOCALAPPDATA%\RokeSnap`. Recognized text is stored there only while **Search text inside screenshots** is on. Turning it off deletes it.
* **Pins** stay in memory unless you turn on **Restore pins after restarting**. Turning that off deletes the saved pins.
* **Keep captures out of clipboard history** stops Windows clipboard history and cloud clipboard from keeping RokeSnap captures.

Text recognition and private-detail detection use Windows' built-in features on your PC. Nothing is sent anywhere. Deleted screenshots wait in a hidden **Recently deleted** folder until you empty it or they expire after the number of days set in **Settings → Storage**.

Uninstalling keeps your screenshots. It asks before removing settings, the index, thumbnails and pins.

## Contact

Email [contact@rokesojo.com](mailto:contact@rokesojo.com) with questions. We receive only what you choose to send and use it to reply. Keep real screenshots and personal paths out of public GitHub issues. GitHub and your email provider handle data under their own privacy policies.
