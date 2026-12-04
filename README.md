# Wanted RAM Cleaner

**Free up memory in one click.**

Wanted RAM Cleaner is a free, lightweight Windows app that frees up RAM in one click, or automatically when memory usage gets too high.

![Wanted RAM Cleaner]
<img width="2334" height="1369" alt="image" src="https://github.com/user-attachments/assets/2f05301a-b8bf-47f8-82f5-16a303c5771b" />

## Features

- **Live performance**: RAM usage ring, used / free / total memory, and a graph of the last 60 seconds.
- **Clean now**: frees memory with one click.
- **Auto clean**: cleans automatically when RAM reaches the level you choose (50% to 95%). It waits 60 seconds after each clean, so it never cleans in a loop.
- **Cleaning history**: every clean, with the time, RAM before → after, and how much memory was freed.
- **Settings**: launch at Windows startup, and start minimized to the taskbar.
- **Update notice**: a green icon appears in the header when a new version is out. Nothing is downloaded automatically.


> **Windows protection notice:** the app is not code-signed yet, so Windows may warn you the first time you run it.
> - **"Windows protected your PC" (SmartScreen):** click **More info → Run anyway**.
> - **Smart App Control blocked the app:** Smart App Control only allows signed apps. You can turn it off in *Windows Security → App & browser control → Smart App Control settings*.


## How it works

Wanted RAM Cleaner uses the standard Windows memory functions:

- It trims the working set of every process it is allowed to touch (`EmptyWorkingSet`). Protected and system processes are skipped.
- With administrator rights, it also empties working sets system-wide and purges the standby list (`NtSetSystemInformation`).

It measures available memory before and after each clean and shows how much was freed. Programs keep working normally; Windows simply reloads memory they use again.

## Privacy

- No account, no ads, no telemetry.
- The only internet request the app makes on its own is the update check to the GitHub Releases API (10 seconds after launch, then every 6 hours).
- Settings and history are stored only on your PC, in `%LocalAppData%\WantedRamCleaner\`.

## Support

- Questions or bugs: [Discord](https://discord.gg/vEbAvNSuT) or [GitHub Issues](https://github.com/wantedtn/Wanted-Ram-Cleaner/issues)
- If the app helps you, you can send a tip from the app (the donation popup).


