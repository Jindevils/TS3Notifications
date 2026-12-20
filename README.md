<h1 align="center">TS3Notifications</h1>

<p align="center">
  <b>A notification drawer for The Sims 3.</b><br>
  Every notification of your game in one scrollable list, so you never lose one again.
</p>

<p align="center">
  🇺🇸 <b>English</b> · 🇧🇷 <a href="README.pt-BR.md">Português</a>
</p>

> **Status:** in development. The mod files are not available yet; this page shows what it does.

<p align="center">
  <img src="docs/gaveta.png" width="420" alt="Notification drawer">
</p>

## What it does

It replaces the game's notification panel (the one in the top-right corner) with a drawer that keeps every notification in one list. It opens and closes with the game's own notification button, or with **Ctrl+Shift+M**.

- **Looks like the game:** the game's own balloons (yellow = good, red = bad, blue = neutral), the Sim's portrait and each notification's icon, inside the frame of your Sim's smartphone.
- **Grouped by day** (Today, Yesterday, older days folded), with "mark as read". New ones get a green plumbob until you see them.
- **Tabs:** All, Sims and Notices, each with a count.
- **Stacking:** repeated notifications pile up into one card with "×N".
- **Long text** is cut short, with "Read all".
- **Mod errors** show up as a red card that names the mod.
- **••• menu** on each card: remove, pin to the top, or mute notices from that mod or notices like that one.
- **Go to** only when it makes sense (the Sim or object the notice is about).
- **Trash** clears the open tab, with "Undo" for a few seconds.
- **Pop-up:** with the drawer closed, a new notification shows up on its own for a few seconds; one click opens the drawer.
- **History in your save:** notifications from the last 3 days (and pinned ones) are still there after saving and loading.
- An unread counter on the native button.
- Drag it by its frame, resize it from the edges. It hides in Buy, Build, CAS and loading screens and comes back as it was.

<p align="center">
  <img src="docs/aviso.png" width="420" alt="Pop-up notification">
</p>

**Options** (gear button): phone cover around the drawer (any of the game's covers, the same as your Sim's phone, or none), size from 90% to 130%, transparency when the mouse is away, and close by itself after 10 s, 30 s or 1 minute.

## Files

| File | Where | What it does |
|---|---|---|
| `TS3Notifications.package` | `Documents\Electronic Arts\The Sims 3\Mods\Packages\` | Script mod: collects the notifications and keeps the history in your save. It does not replace any EA script, tuning or UI file. |
| `TS3Notifications.asi` | `The Sims 3\Game\Bin\` | Draws the drawer in its own window over the game. Needs an ASI loader (see below). |

## Requirements

- The Sims 3, **Steam version 1.67** or **EA App version 1.69** (latest patch). The same two files work on both.
- Base game only; no expansion or stuff pack needed.
- A **32-bit** ASI loader (see below).

## Installing the ASI loader

`.asi` files are not read by the game itself: they need a small helper DLL in the game folder, the **ASI loader**. Use **Ultimate ASI Loader** by ThirteenAG.

1. Download it from the official page: https://github.com/ThirteenAG/Ultimate-ASI-Loader/releases. Take the **32-bit (Win32)** file, `Ultimate-ASI-Loader.zip`, **not** the one marked x64. The game is 32-bit, and a 64-bit loader is ignored without any warning.
2. Unzip it. Inside there is a `dinput8.dll`. Rename it to **`wininet.dll`** (this is the name tested with these mods, on Steam and on EA App).
3. Put `wininet.dll` and `TS3Notifications.asi` in the game's `Game\Bin` folder:
   - Steam: `...\steamapps\common\The Sims 3\Game\Bin`
   - EA App: `<your install folder>\The Sims 3\Game\Bin`
4. Start the game.

- **Already use other `.asi` mods** (Sims 3 Performance, ts3native, Apex Radiance, BadgeTracker...)? Then you already have a loader: just drop the `.asi` next to it. Use only **one** loader.
- To check a loader you already have: right-click the DLL → Properties → Details. The product name should say `Ultimate-ASI-Loader-Win32`.
- If `Game\Bin` already has a `d3d9.dll` from another program (for example NVIDIA RTX Remix), don't name the loader `d3d9.dll`; `wininet.dll` avoids that clash.

## Installing the mod

1. Close the game.
2. Make sure your Mods folder is set up for script mods (`Resource.cfg` in `Documents\Electronic Arts\The Sims 3\Mods`).
3. Put `TS3Notifications.package` in `Documents\Electronic Arts\The Sims 3\Mods\Packages` (any subfolder works). Keep only **one** copy.
4. Put `TS3Notifications.asi` in `Game\Bin`, next to the ASI loader.
5. **Always install the two files together.** On the EA App version, the `.package` without its `.asi` can close the game when a save loads.
6. To try it out: load a household, open the cheat console (Ctrl+Shift+C) and type `notificationstyle_demo`.

To uninstall: close the game and delete the `.package` and the `.asi`.

## Compatibility

- Tested alongside the NRaas suite (MasterController, StoryProgression, ErrorTrap, Overwatch...), Battery Utility, LazyDuchess ld_Common / MonoPatcher and Gamefreak130 Job Overhaul.
- Conflicts with other mods that change how the notification panel works, such as Notification History. Use only one of them.
- UI mods that replace the notification panel layout may look wrong with it.
- Works on its own; it does not need [Town Chronicles](https://github.com/Jindevils/TownChronicles), from the same author.

---

<sub>Screenshots use sample data from the drawer preview. Balloons, covers and icons are read from the game installed on your own computer; no EA art is included in the mod files. The Sims 3 is a trademark of Electronic Arts; this is an unofficial fan-made mod. Developed with the help of an AI coding assistant (Claude); the mod itself does not use or contact any AI service.</sub>
