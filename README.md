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
<a href="https://watttechnomancertend.github.io/exile-atlas-progress-ledger/"><img src="assets/hero.svg" alt="Exile Atlas Progress Ledger panel preview" width="920"></a>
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
<summary>What does the tracker record for Atlas map completion?</summary>

Each map entry stores its tier, completion state and any notes you add. The Atlas view groups entries by region so unfinished maps and missing completion bonus stand out immediately.
</details>
<details>
<summary>How does watchstone planning work?</summary>

You list the watchstones you still need, assign them to region goals and mark socket progress. The planner then shows which regions are short and what the next objective is.
</details>
<details>
<summary>Can I compare farm yield between map tiers?</summary>

Yes. Yield entries hold the currency and drops you log per session, and the comparison view sorts them by map tier so you can see which routes returned the most value over a week.
</details>
<details>
<summary>Does it measure XP per hour?</summary>

It calculates XP pace from the character level and session times you enter, showing experience gained per hour and how that pace shifts between map tiers or after a gear change.
</details>
<details>
<summary>What are clear-time notes for?</summary>

Each timed run can carry a short note about layout, boss fights or map mods that slowed you down, giving a reference when you decide whether to repeat a route.
</details>
<details>
<summary>Is this an official Path of Exile tool?</summary>

No. It is an independent Windows companion built by players, not affiliated with Grinding Gear Games, and it works only from the progress you type in yourself. The panel keeps its own notes beside the app, so the original game files stay unchanged. The answer stays on the same screen.
</details>

## Not affiliated

Exile Atlas Progress Ledger is an independent project. It is not affiliated with, endorsed by, or sponsored by any game publisher. Game names and trademarks belong to their respective owners. Use the utility in the modes the game allows and keep a backup of your configuration before changing anything.

<sub>Build 1.0.0, 2026, released under MIT</sub>
