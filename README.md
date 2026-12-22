# 💾 Wanted RAM Cleaner
<img width="1600" height="1540" alt="features" src="https://github.com/user-attachments/assets/0ba53fc6-f661-4e40-8b99-db9c7fd2ec83" />


### Free Up Memory. Improve Memory Management. Stay in Control.

**Wanted RAM Cleaner** is a free, lightweight Windows application designed to free up memory with one click or automatically when RAM usage reaches a level you choose.

Monitor memory usage in real time, review cleaning history, manage startup applications, identify memory-heavy apps and control automatic cleaning from a modern, simple interface.

**Part of the Wanted software family**, alongside Wanted Optimizer Pro, Wanted Uninstaller Pro, Wanted Download Manager and Wanted Footstep Enhancer.

## 🚀 Explore the Wanted Family

<p align="center">
  <a href="https://github.com/wantedtn/Wanted-Optimizer-Pro"><img src="https://img.shields.io/badge/⚡_CHECK_OUT-Wanted_Optimizer_Pro-1677FF?style=for-the-badge" alt="Wanted Optimizer Pro"></a>
  <a href="https://github.com/wantedtn/Wanted-Uninstaller-Pro"><img src="https://img.shields.io/badge/🗑️_CHECK_OUT-Wanted_Uninstaller_Pro-FF334F?style=for-the-badge" alt="Wanted Uninstaller Pro"></a>
  <a href="https://github.com/wantedtn/Wanted-Download-Manager"><img src="https://img.shields.io/badge/📥_CHECK_OUT-Wanted_Download_Manager-D6A000?style=for-the-badge" alt="Wanted Download Manager"></a>
  <a href="https://github.com/wantedtn/Wanted-Footstep-Enhancer"><img src="https://img.shields.io/badge/🎧_CHECK_OUT-Wanted_Footstep_Enhancer-8B5CF6?style=for-the-badge" alt="Wanted Footstep Enhancer"></a>
</p>

<p align="center">
  <img src="docs/screenshot.png" width="960" alt="Wanted RAM Cleaner">
</p>

---

## ✨ Features

### 🧹 One-Click RAM Cleaning

- Free up memory with a single click.
- See exactly how much memory was recovered.
- View results such as **Freed 4.2 GB**.
- Check memory usage before and after cleaning.

### ⚡ Automatic Memory Cleaning

- Automatically clean memory when RAM usage reaches your chosen threshold.
- Configure the trigger from **50% to 95%**.
- Includes a 60-second cooldown after each cleaning operation.
- Prevents repeated cleaning loops.

### 📊 Live Performance Monitoring

- Monitor RAM usage in real time.
- View used, free and total memory.
- Follow memory usage through a live 60-second graph.
- Keep track of your system's available memory.

### 📜 Cleaning History

- Review every cleaning operation.
- See the time of each clean.
- Compare memory usage before and after.
- See exactly how much memory was freed.

### 🚀 Startup Apps Manager

- View applications configured to launch with Windows.
- Enable or disable startup applications.
- Manage which applications launch automatically.
- Control startup behavior from one place.

### 🔍 Heavy Apps

- Identify the **10 applications using the most RAM**.
- See how much memory each application consumes.
- Quickly identify memory-heavy applications.
- Close selected applications directly.

### 🖥️ System Tray Integration

- Hover over the tray icon to see RAM usage.
- Click to open the application.
- Right-click for quick access to:
  - Clean now
  - Auto clean
  - Exit

### 🎨 Modern Interface

- Clean, modern Windows interface.
- Light and dark modes.
- Match Windows theme automatically.
- Separate Settings window and convenient controls.

### 🔄 Built-in Update Center

- Automatically check for new releases.
- Check for updates manually.
- Download and install updates from the application.
- Verify installer downloads using SHA-256.
- Keep settings and cleaning history after updates.

### ⚙️ Startup Options

- Launch automatically with Windows.
- Start minimized to the system tray.
- Manage startup behavior from Settings.

### 🔒 Free & Private

- No account required.
- No advertisements.
- No telemetry.
- Settings and history remain on your PC.

---

## 📥 Download & Install

<a href="https://github.com/wantedtn/Wanted-Ram-Cleaner/releases/latest">
  <img src="https://img.shields.io/badge/DOWNLOAD-LATEST_RELEASE-1677FF?style=for-the-badge&logo=github&logoColor=white" alt="Download Latest Release">
</a>

1. Open the [latest GitHub Release](https://github.com/wantedtn/Wanted-Ram-Cleaner/releases/latest).
2. Download `WantedRamCleaner-Setup-X.Y.Z.exe`.
3. Run the installer and follow the instructions.
4. Start Wanted RAM Cleaner and click **Yes** when Windows requests administrator permissions for the full cleaning functionality.

The application installs for your Windows account only, under:

`%LocalAppData%\Programs\Wanted RAM Cleaner`

No separate .NET download is required.

**To uninstall:** Settings → Apps → Installed apps → Wanted RAM Cleaner → Uninstall.

### ⚠️ Windows Protection Notice

The application is not code-signed yet, so Windows may display a warning when you first run it.

- **Windows SmartScreen:** If you see "Windows protected your PC", click **More info → Run anyway** after verifying that you downloaded the installer from the official release page.
- **Smart App Control:** This Windows security feature may block unsigned applications.

---

## 🔄 Updates

Wanted RAM Cleaner checks GitHub for new releases approximately 10 seconds after startup, then every 6 hours while running.

- The update icon indicates the current update status.
- Open **Updates** to check for a new release.
- Select **Download** to download the installer.
- Select **Restart & install** to install the update.

Every downloaded installer is checked against the SHA-256 value published with the release. A file that does not match is deleted and never executed.

Your settings, cleaning history and startup preferences are preserved.

Nothing is downloaded or installed until you choose to proceed.

---

## ⚙️ How It Works

Wanted RAM Cleaner uses standard Windows memory-management functions:

- Uses `EmptyWorkingSet` to trim the working set of processes it is allowed to access.
- Protected and system processes are skipped.
- With administrator permissions, it also performs system-wide working-set cleanup and purges the standby list using `NtSetSystemInformation`.

The application measures available memory before and after cleaning and displays the amount recovered.

Programs continue working normally. Windows can reload memory when applications need it again.

---

## 💻 System Requirements

- Windows 10 version 1809 or later.
- Windows 11.
- 64-bit Windows.
- Microsoft Edge WebView2 Runtime.

WebView2 is included in Windows 11 and in up-to-date Windows 10 installations.

---

## 🔒 Privacy

- No account, advertisements or telemetry.
- The automatic internet request is the GitHub Releases update check.
- Installers are downloaded only when you choose to update.
- Settings and history are stored locally at:

`%LocalAppData%\WantedRamCleaner\`

---

## 🐛 Help & Feedback

Your feedback helps improve Wanted RAM Cleaner.

- [Report a Bug](https://github.com/wantedtn/Wanted-Ram-Cleaner/issues)
- [Join our Discord](https://discord.gg/vMVzVm5b56)

If the application helps you, you can also support development through the **Support** button inside the app.

---

<p align="center">
  <strong>WANTED SOFTWARE</strong><br>
  One Family. More Control. Better Windows Experience.
</p>
