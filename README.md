<p align="center">
  <img src="images/mark.png" width="56" alt="">
</p>
<h1 align="center">RokeSnap</h1>
<p align="center">Press Print Screen, drag a box, paste it anywhere.</p>
<p align="center">
  <a href="https://github.com/RokeSojo/RokeSnap/releases/latest/download/RokeSnap-Setup-x64.exe"><img src="images/download.svg" width="270" alt="Download RokeSnap for Windows x64"></a>
</p>
<p align="center">
  Windows 10 (1809 or later) and 11, x64 &nbsp; · &nbsp;
  <a href="https://github.com/RokeSojo/RokeSnap/releases/latest/download/RokeSnap-Portable-x64.zip">Run without installing</a> &nbsp; · &nbsp;
  <a href="https://github.com/RokeSojo/RokeSnap/releases/latest">Release notes</a>
</p>

Run the [installer](https://github.com/RokeSojo/RokeSnap/releases/latest/download/RokeSnap-Setup-x64.exe). It installs for your account only and needs no administrator rights. RokeSnap then waits in the system tray and starts with Windows. You can turn both off during setup.

The GitHub downloads are unsigned. Windows may show **Unknown publisher** or a SmartScreen warning. [Check your download](GUIDE.md#check-your-download).

![The RokeSnap gallery with fictional screenshots in the dark theme](images/overview.png)

## The screen you saw, not the one after

Press **Print Screen** or **Win+Shift+S**. RokeSnap freezes the screen at that moment, before anything moves, and lets you drag a box over the frozen image. Let go and the picture is on your clipboard. Press **Ctrl+V** in Discord, Claude, an email or a document.

**Esc** cancels and leaves your clipboard as it was. Snipping Tool stays installed and in Start. Pause RokeSnap or quit it from the tray, and Print Screen goes straight back to Windows.

## Screenshots in games

Press **F8** in a game to save the whole frame without leaving it. Nothing pops up and the game keeps focus. **Shift+F8** freezes the frame first so you can pick an area. Game shots are filed by name in `Pictures\RokeSnap\Games`.

RokeSnap reads the screen through Windows capture APIs only. It never injects into a game or touches its process. If a game or its anti-cheat blocks capture, RokeSnap tells you. It never saves your desktop in place of the game.

![Settings showing every shortcut as active after a self-test](images/shortcuts.png)

| Shortcut | What it does |
| --- | --- |
| Print Screen or Win+Shift+S | Freeze the screen and select an area |
| Ctrl+Print Screen | Capture the display you're on |
| Alt+Print Screen | Capture the window in front |
| F8 | Save a game frame silently |
| Shift+F8 | Freeze a game frame, then select |
| F10 | SnapBack: your recent captures as a strip |
| Ctrl+Shift+P | Pin an area on top of other windows |
| Ctrl+Shift+C | Pick a color from the screen |
| Ctrl+Shift+H | Open your screenshots |
| Ctrl+Shift+T | Copy text from an area (off until you turn it on) |

Every shortcut can be changed, turned off or set per game. F12 stays free for Steam. **Settings → Shortcuts → Test shortcuts** shows which ones RokeSnap actually received. A shortcut is never shown as working until that test passes.

## Hide what shouldn't be shared

Open a screenshot to edit it. RokeSnap can point out email addresses, IP addresses, usernames, long numbers such as card numbers, QR codes and faces, so you can cover them in one step. Nothing is covered without your OK. Arrows, text, numbered steps, highlights, blur and solid redaction are all there. Saving creates a new file next to the original. Nothing is overwritten.

![The editor offering to cover an email address, an IP address and a card number on a fictional ticket](images/editor.png)

## Find it later

| Feature | What it does |
| --- | --- |
| [Gallery](images/overview.png) | Every capture by date, app and game, with favorites, tags and collections. |
| [SnapBack](images/snapback.png) | F10 shows your recent captures as a strip. Pick one to copy, edit or pin. |
| Search | Find by file name, game, app or tag. Turn on text search to find words inside screenshots. |
| Duplicates | Finds copies of the same picture and can keep just the newest. A redacted copy is never treated as a copy of its original. |
| Recently deleted | Deleted screenshots wait here before they're removed for good. |
| [Light and dark](images/light.png) | Follows Windows or stays the way you choose, with a high-contrast option. |

RokeSnap only takes the screenshots you ask for. It never records video or sound and never watches the screen in the background. Screenshots and settings stay on your PC. All screenshots on this page use fictional data.

[User guide](GUIDE.md) · [Privacy](PRIVACY.md) · [Report a problem](https://github.com/RokeSojo/RokeSnap/issues/new)

Made by [RokeSojo](https://rokesojo.com) · [contact@rokesojo.com](mailto:contact@rokesojo.com) · [Third-party notices](THIRD-PARTY-NOTICES.txt)
