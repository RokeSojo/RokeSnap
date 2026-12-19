# Using RokeSnap

[Get the Windows installer](https://github.com/RokeSojo/RokeSnap/releases/latest/download/RokeSnap-Setup-x64.exe) or [the portable ZIP](https://github.com/RokeSojo/RokeSnap/releases/latest/download/RokeSnap-Portable-x64.zip). Both use the same settings and the same screenshot folder. The pictures in this guide use fictional data.

## Install or update

Run **RokeSnap-Setup-x64.exe**. It installs to `%LOCALAPPDATA%\Programs\RokeSnap` for your account only and needs no administrator rights. Setup offers two options, both on by default:

* **Start RokeSnap when I sign in.** RokeSnap waits in the notification area.
* **Use RokeSnap for Print Screen and Win+Shift+S.** Snipping Tool stays installed and gets the keys back whenever RokeSnap is paused or closed.

Updating closes the running copy and starts the new one. Your settings and screenshots stay where they are.

For the portable ZIP, extract it anywhere and run **RokeSnap.exe**. Keep **RokeSnapUI.exe** in the same folder: it is the gallery, editor and settings window.

## Check your download

RokeSnap v1.0.0 has no digital signature. Windows may warn that the publisher is unknown. A matching SHA-256 checksum tells you the file is the one in this release. It cannot verify the publisher's identity.

Open PowerShell in the folder with your download and run the command for your file.

~~~powershell
Get-FileHash .\RokeSnap-Setup-x64.exe -Algorithm SHA256
~~~

~~~powershell
Get-FileHash .\RokeSnap-Portable-x64.zip -Algorithm SHA256
~~~

Compare the full hash with [SHA256SUMS.txt](https://github.com/RokeSojo/RokeSnap/releases/download/v1.0.0/SHA256SUMS.txt) for v1.0.0. If the values differ, don't run the file. [Contact RokeSojo](mailto:contact@rokesojo.com) instead. Leave Windows security protections on.

## Your first screenshot

1. Press **Print Screen** or **Win+Shift+S**. The screen freezes exactly as it was.
2. Drag a box. Use the **arrow keys** to nudge it, **Alt+arrows** to resize it, and hold **Space** while dragging to move it.
3. Let go. The picture is on your clipboard. Press **Ctrl+V** wherever you want it.

Instead of dragging, you can click a window to capture just that window, or press **Enter** to capture the whole display. **Esc** cancels and doesn't touch your clipboard.

To change what happens after you let go, open **Settings → Capture → After selecting an area**:

| Choice | What happens |
| --- | --- |
| Copy to the clipboard | The default. Nothing is saved. |
| Copy and save | Copied and saved in your screenshot folder. |
| Save only | Saved without changing your clipboard. |
| Open the editor first | Mark up or redact before you copy or save. |
| Pin to the screen | The area stays on top of your other windows. |

Saved screenshots go to `Pictures\RokeSnap`: `Screenshots`, `Applications\<app>`, `Games\<game>` and `Exports`. You can choose another folder in **Settings → Storage**. RokeSnap never overwrites a file. A second file with the same name gets a number.

## Screenshots in games

**F8** saves the full frame of the game in front. Nothing opens and the game keeps focus. **Shift+F8** freezes the frame and lets you select an area.

In **Settings → Games** you can add a game by its program name and choose what F8 does for it. You can also turn **Game keys** off for a game that uses F8 itself. **Also copy game screenshots** puts each shot on the clipboard too. **Play a shutter sound** confirms a silent capture.

Some games and anti-cheat systems block screen capture. RokeSnap does not work around them. If the capture fails or the game was minimized, nothing is saved and a message tells you why. If only a black frame comes through, RokeSnap saves it and tells you the game may block capture. It never saves your desktop in place of a game.

## SnapBack, pins, colors and text

**SnapBack (F10)** shows your most recent saved screenshots as a strip, including game shots and bursts. Pick one to copy, edit or pin it. Clipboard-only captures aren't kept.

**Pin (Ctrl+Shift+P)** keeps an area of the screen on top of other windows, which is handy for comparing or copying from it. Pins live in the tray menu under **Pins**. They're kept in memory only, unless you turn on **Restore pins after restarting**.

**Color picker (Ctrl+Shift+C).** Click to copy the color as HEX, **Shift+click** for RGB or **Ctrl+click** for HSL.

**Extract text (Ctrl+Shift+T)** is off until you turn it on in **Settings → Shortcuts**. Drag over text to copy it. Recognition runs on your PC with Windows' own text recognition. RokeSnap doesn't open links it finds. Add English, Danish or other languages in **Windows Settings → Time & language → Language & region**.

The tray menu also has a countdown capture, a burst of stills and a scrolling capture.

## Edit and redact

Open a screenshot from the gallery to edit it.

| Key | Tool |
| --- | --- |
| V | Select and move |
| C | Crop |
| R, O | Rectangle, ellipse |
| A, L | Arrow, line |
| P, H | Pen, highlighter |
| T | Text |
| N | Numbered step |
| B, X, D | Blur, pixelate, solid redaction |
| 1–8 | Color |

**Ctrl+Z** and **Ctrl+Y** undo and redo. **Ctrl+C** copies the result. **Ctrl+S** saves it as a new file named `<name> edited`.

With **Look for private details when editing** on, RokeSnap checks each picture on your PC for email addresses, IP addresses, usernames, long numbers, QR codes and faces. Choose **Cover** in the Privacy panel to hide them. Nothing is covered without your OK. After you save a redacted copy, RokeSnap offers to move the original to **Recently deleted**, so an unredacted version isn't left behind by accident.

## Check your shortcuts

Open **Settings → Shortcuts** and choose **Test shortcuts**. RokeSnap sends each enabled shortcut to itself and shows what it received.

| Status | Meaning |
| --- | --- |
| Active | The test reached RokeSnap. |
| Not tested yet | Nothing tested since the last change. Run the test. |
| Blocked | The test didn't reach RokeSnap, or Snipping Tool opened too. |
| Conflict | Two RokeSnap actions share the same keys. |
| Windows handles it | Print Screen and Win+Shift+S are left to Windows because the takeover is off. |
| Paused | Shortcuts are paused from the tray or Settings. |
| Off | You turned this shortcut off. |
| RokeSnap not running | Start RokeSnap, then test again. |
| Fix the shortcut | These keys can't be used, for example a plain letter or F12. |

RokeSnap only reports a shortcut as Active after it passes the test. Each shortcut can be changed, turned off or reset. Ctrl+Shift+P, C and H pass through to browsers, code editors and terminals, which use those keys themselves.

## Pause or quit

Right-click the tray icon. **Pause shortcuts** hands every key back to Windows and your apps until you resume. **Quit RokeSnap** closes it and releases the keys at once. Closing the gallery window leaves RokeSnap running in the tray.

## Uninstall

Open **Windows Settings → Apps → Installed apps**, find **RokeSnap** and choose **Uninstall**. RokeSnap is closed and its sign-in entry removed. Your screenshots in `Pictures\RokeSnap` are always kept. Uninstall then asks whether to also remove RokeSnap's settings, search index, tags, thumbnails and saved pins. The answer is No unless you choose Yes.

## Something isn't working

* **Print Screen opens Snipping Tool.** RokeSnap is paused, not running, or **Settings → General → Use RokeSnap for Print Screen and Win + Shift + S** is off.
* **A shortcut says Blocked.** Another app registered the same keys. Choose different keys in **Settings → Shortcuts**.
* **A game screenshot is black or wasn't saved.** The game or its anti-cheat blocks capture, or it was minimized. Try borderless windowed mode.
* **SmartScreen warns about the download.** The build is unsigned. [Check your download](#check-your-download) first.

Still stuck? [Open an issue](https://github.com/RokeSojo/RokeSnap/issues/new) without real screenshots, or email [contact@rokesojo.com](mailto:contact@rokesojo.com).
