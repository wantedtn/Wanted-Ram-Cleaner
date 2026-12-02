# Wanted RAM Cleaner

**Free up memory in one click.**

Wanted RAM Cleaner is a free, lightweight Windows app that frees up RAM in one click, or automatically when memory usage gets too high.

![Wanted RAM Cleaner](<img width="1080" height="514" alt="Screenshot 2026-12-02 140244" src="https://github.com/user-attachments/assets/0a66efc5-5a73-4488-a60c-46253fa4ea58" /><img width="1080" height="514" alt="Screenshot 2026-12-02 140326" src="https://github.com/user-attachments/assets/b7a7def4-bf77-4a27-9895-a540c656e418" />
<img width="1080" height="514" alt="Screenshot 2026-12-02 140301" src="https://github.com/user-attachments/assets/4b60b962-15fb-4494-a7b6-9d98764bb001" />
)

## Features

- **Live performance**: RAM usage ring, used / free / total memory, and a graph of the last 60 seconds.
- **Clean now**: frees memory with one click.
- **Auto clean**: cleans automatically when RAM reaches the level you choose (50% to 95%). It waits 60 seconds after each clean, so it never cleans in a loop.
- **Cleaning history**: every clean, with the time, RAM before → after, and how much memory was freed.
- **Settings**: launch at Windows startup, and start minimized to the taskbar.
- **Update notice**: a green icon appears in the header when a new version is out. Nothing is downloaded automatically.

## Download

1. Go to [**Releases**](https://github.com/wantedtn/Wanted-Ram-Cleaner/releases/latest) and download `WantedRamCleaner-1.0.0-win-x64.zip`.
2. Unzip it into a folder of your choice, for example `C:\Programs\Wanted RAM Cleaner`.
3. Run **`WantedRamCleaner.exe`** and click **Yes** when Windows asks for administrator rights. They are needed for the full clean.

No installation and no .NET download needed.

> **Windows protection notice:** the app is not code-signed yet, so Windows may warn you the first time you run it.
> - **"Windows protected your PC" (SmartScreen):** click **More info → Run anyway**.
> - **Smart App Control blocked the app:** Smart App Control only allows signed apps. You can turn it off in *Windows Security → App & browser control → Smart App Control settings*.

## Requirements

- Windows 10 (version 1809 or later) or Windows 11, 64-bit
- Microsoft Edge WebView2 Runtime. It is already included in Windows 11 and in up-to-date Windows 10.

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

## Build from source

You need Windows, [Node.js](https://nodejs.org) 20.19 or later and the [.NET 10 SDK](https://dotnet.microsoft.com/download).

- **`build.bat`** builds the UI and the app (Debug) and starts it.
- **`publish.bat`** builds the release package: `release\WantedRamCleaner-<version>-win-x64.zip` (self-contained).

Or by hand:

```
cd ui
npm install
npm run build
cd ..
dotnet build
```

Project layout:

- `ui/`: the interface (React, TypeScript, Vite, Tailwind)
- `app/`: the Windows app (.NET 10, WPF, WebView2): memory reading and cleaning, auto clean, history, settings, startup task, update check
