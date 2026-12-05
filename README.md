<div align="center">
<h1>Exile Atlas Progress Ledger</h1>
<p><strong>Offline toolkit - path of exile atlas tracker</strong></p>
<p>Atlas completion, watchstone goals, farm yield and XP pace in a readable report.</p>

<a href="https://watttechnomancertend.github.io/exile-atlas-progress-ledger/#download"><img src="https://img.shields.io/badge/get-the%20build-b4552d?style=flat-square" alt="Get the build"></a>
<a href="https://watttechnomancertend.github.io/exile-atlas-progress-ledger/"><img src="https://img.shields.io/badge/landing-page-b4552d?style=flat-square" alt="Landing page"></a>
<img src="https://img.shields.io/badge/version-1.0.0-b4552d?style=flat-square" alt="Version 1.0.0">
<img src="https://img.shields.io/badge/license-MIT-b4552d?style=flat-square" alt="MIT license">
</div>

<div align="center">
<a href="https://watttechnomancertend.github.io/exile-atlas-progress-ledger/"><img src="assets/screenshots/panel-main.png" alt="Exile Atlas Progress Ledger — concept of the main panel window" width="920"></a>
<br>
<a href="https://watttechnomancertend.github.io/exile-atlas-progress-ledger/"><img src="assets/screenshots/panel-export.png" alt="Exile Atlas Progress Ledger — concept of the export and history window" width="920"></a>
<p><em>Concept interface renders, drawn for this page — not live screenshots of the app.</em></p>
</div>

## In one screen

Exile Atlas Progress Ledger handles **path of exile atlas tracker** without touching anything online. It ships as one build, runs as a regular desktop app, and keeps its state in a folder you can inspect or delete at any time.

## Release channel

The release lives at [https://watttechnomancertend.github.io/exile-atlas-progress-ledger/](https://watttechnomancertend.github.io/exile-atlas-progress-ledger/). Download, unzip, run. The same page is refreshed when 1.0.0 moves on.

Give it admin rights the first time if the chosen folder is protected, then run it normally.

## What you get

| Feature | What it does |
|---|---|
| **Atlas map completion** | Mark each map on the Atlas as cleared, partially run or untouched, and filter by tier so gaps in your completion bonus stay visible. |
| **Watchstone planning** | List the watchstones you still need, assign each to a region goal and mark socket progress so the next Atlas objective is decided before you open a map. |
| **Farm yield log** | Record currency, divination cards and drops after each mapping session, then compare yield across map tiers to see which farming routes return the most value. |
| **XP pace** | Log character level and session start time to see experience gained per hour, then compare pace between map tiers before committing to a longer grind. |
| **Clear-time notes** | Time individual map runs and attach short notes about layout, boss encounters or mods that slowed the clear, building a reference for repeatable routes. |
| **Progress report** | Generate a report covering completion percentage, watchstone progress, yield totals and XP pace for the week, ready to review before the next session. |

## Scope decisions

Utilities around games tend to grow services, launchers and login walls. This one keeps a single executable panel and documents exactly what it touches.

- **Focused scope.** Six features, one purpose, no filler tabs.
- **Local data.** Entries never leave the machine.
- **Local profiles.** Nothing to register, verify or pay for.

## How it works

1. **Set up your Atlas.** Add the maps you have already run and the watchstones currently socketed, then set the completion targets you are working toward this league.
2. **Log each session.** After a mapping session, enter maps cleared, watchstone changes, drops and XP gained; clear-time notes take a few seconds per run.
3. **Read the report.** Open the progress report to see remaining completion gaps, watchstone goals and yield per hour, then pick the next map tier to run.

That is the full loop. Preferences persist between sessions and nothing has to stay open while you play.

## Ground rules

- Progress is entered by hand from your own play sessions; nothing is read from the game client.
- Use the tracker for personal planning, and keep shared reports free of other players' account details.
- Farm yield figures are your own notes rather than market prices, so treat them as estimates when planning trades.
- Check Path of Exile's current third-party tool policy before running any external helper alongside the game.
- Atlas and watchstone details change between patches; verify goals against the live Atlas before committing to a route.

Use it in offline and single-player modes only. The tool has no path to other players, no server access and no way to skip ownership checks.

## Machine requirements

| Item | Detail |
|---|---|
| System | Windows 10 / 11 desktop, x64 |
| Storage | A small local folder for the app and its settings |
| Dependencies | Self-contained build, nothing else to install |

## Answers

<details>
<summary>Which Exile Atlas Progress version does this work with?</summary>

The panel is not wired into the Exile Atlas Progress binaries, so it keeps working across patches. If an update renames quests, items or menus, your old rows stay readable and you simply retype the labels that changed — nothing breaks on its own.
</details>
<details>
<summary>Will Exile Atlas Progress online protection notice Exile Atlas Progress Ledger?</summary>

Only offline play is the idea here. The tool never reads game memory, injects into the process or edits Exile Atlas Progress files; it writes plain data inside its own folder. Systems like BattlEye, EasyAntiCheat or Vanguard see nothing unusual, and on a single-player machine none of them even runs against it.
</details>
<details>
<summary>Where are my entries and backups stored?</summary>

Everything lives in a data folder next to Exile Atlas Progress Ledger itself, written the moment you type a value. Copy that folder before moving PCs, and after a game update the same files reopen exactly where you left them, with the older entries kept for comparison.
</details>
<details>
<summary>Can I export the lists or move them to another PC?</summary>

Yes. The saved rows are plain files in the app folder, and the export view writes them out as a readable text list. Move the folder or the export to the new machine, start the panel there, and it picks the data up from the first launch.
</details>

## Not affiliated

Exile Atlas Progress Ledger is an independent project. It is not affiliated with, endorsed by, or sponsored by any game publisher. Game names and trademarks belong to their respective owners. Use the utility in the modes the game allows and keep a backup of your configuration before changing anything.

<sub>Build 1.0.0, 2026, released under MIT</sub>
