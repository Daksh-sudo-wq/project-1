# Gamer Launcher

A launcher for Minecraft Java Edition on 64-bit Windows.

## Features

- Download Vanilla, Forge, Fabric, NeoForge and Quilt versions
- Separate profiles, each with its own worlds and mods
- Manage mods, resource packs and shader packs
- Search and install mods and resource packs from Modrinth
- Update Modrinth mods with one click
- Automatic world backups when you press Play (keeps the last 3)
- Crash popup showing the end of the game log
- Downloads the right Java version for you
- Settings save automatically

## Install

1. Run `GamerLauncherWebSetup.exe`.
2. If Windows warns you and you trust where you got it, click **More info → Run anyway**.
3. Finish the setup. It downloads the launcher for you.

You don't need Python. You need an internet connection.

## First launch

1. Pick a Minecraft version and mod loader on the Dashboard.
2. Click **Download & select**.
3. Click **Play Minecraft**.

The first download can take a while.

## Good to know

- You need your own copy of Minecraft Java Edition.
- The launcher uses offline usernames. There is no Microsoft sign-in, so online-mode servers won't let you join.
- Shader packs need Iris or OptiFine.
- **Update all** only checks enabled mods installed through Modrinth in this launcher.
- Closing the window keeps the launcher in the system tray. Right-click the tray icon to exit.

## Where your files are

| What | Folder |
|---|---|
| Worlds, mods, packs, backups | `%USERPROFILE%\.minecraft\gamer-instances\<profile>` |
| Settings | `%APPDATA%\GamerLauncher` |
| Java | `%LOCALAPPDATA%\GamerLauncher\runtimes` |

## Problems?

Send `launcher-game.log` from your profile folder, plus a screenshot of the error.

---

Not an official Minecraft product. Not approved by or associated with Mojang or Microsoft.
