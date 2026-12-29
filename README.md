# DungeonSpeak desktop client

A small desktop app (Electron) that opens your DungeonSpeak server in its own window: its own icon and taskbar entry,
always opens www.dungeon-speak.com (nothing to type in), microphone allowed for voice rooms and calls. Nothing else is stored apart from the
normal web-app login session.

## Install (users)
Run the installer for your system from `dist/` (see "Build" below):
- Windows: `DungeonSpeak Setup 1.0.1.exe` (installs for you, no admin needed) or `DungeonSpeak 1.0.1.exe` (portable, no install)
- Linux (Fedora, RHEL, openSUSE): the `.rpm`: `sudo dnf install ./dungeonspeak-desktop-1.0.7.x86_64.rpm` (it adds DungeonSpeak to the applications menu)
- macOS: `DungeonSpeak-1.0.1.dmg` (build on a Mac)

The server is built in: the app always opens https://www.dungeon-speak.com, with no address to enter and no "Change server" item. If it can't connect it shows a "Can't reach DungeonSpeak" page with a Try again button. (To try a server of your own, start the app with the environment variable `DUNGEONSPEAK_SERVER=https://your.address`.)

## Build (once, on a computer with Node.js 18+)
Easiest: double-click `build-windows.bat` on Windows, or run `./build-linux-mac.sh` on Linux/macOS. A Windows installer must be built on Windows (or Linux with Wine), a macOS one on a Mac.
By hand:
```
cd installers/client
npm install

npm run dist:linux    # on Linux
npm run dist:mac      # on a Mac
```
Installers appear in `dist/`. They are unsigned: Windows SmartScreen and macOS Gatekeeper will warn until you sign them
(see electron-builder's code signing docs). Try it without building: `npm start`.

## Update check (Windows)

The Windows app asks GitHub about https://github.com/dplokgaming/DungeonSpeak_Windows/releases/tag/Windows_Installer (through the GitHub API, nothing is sent except the request) about 8 seconds after it starts, and again when you choose **DungeonSpeak > Check for updates...**. The release is found by its tag, `Windows_Installer`, and the newest version number is read from the names of its `.exe` files (for example `DungeonSpeak Setup 1.0.7.exe`; the release title and tag are used only when no `.exe` has a number). So keep the version number in the file names, which electron-builder does by default, and replace the old files in that same release when you publish a new setup. The release repository must be public.

When the number is higher than the installed version, a window offers Download (opens the release page in your browser; you run the new setup yourself, nothing is downloaded or installed silently), Later (asks again at the next start) or Skip this version (stays quiet until a still newer one appears). The startup check is silent when you are up to date or offline; the menu item always tells you the result. Linux and macOS builds do not check. For testing, `DUNGEONSPEAK_UPDATE_API=<url>` points the check at another address (and turns it on in any system).

## Security
Context isolation and the sandbox are on, Node.js is off in the page, other sites open in your normal browser, only your
server may use the microphone, and a second window can't be opened inside the app. Use an https:// server over the internet:
http:// is only for your own network.


## Sharing your screen

Press Share in a voice room or call and a DungeonSpeak window lists your screens and windows with live thumbnails (tabs: Screens, Windows). Only the server you connected to can ask, and you choose every time. The window is created once, shortly after the app loads, and only hidden between uses, so it opens instantly; screens appear first and windows a moment later (small JPEG thumbnails keep it quick). It is `src/picker.html` with its own locked-down preload (`src/picker-preload.js`).
