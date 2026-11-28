# Wizuals

A lightweight, rock-solid Windows 11 engine for live desktop wallpapers, **Wizuals Studio** (2.5D depth parallax, animated light & weather effects), safe taskbar and shell styling, a shared hardware Sensor Hub, and optional 3.5" USB mini-display support.

---

## Features

- **Live Desktop Wallpapers**: Web/HTML/WebGL, video, and image wallpapers hosted cleanly behind Windows 11 desktop icons (`WorkerW`), including multi-monitor support, automatic pause in fullscreen/games, and a built-in wallpaper carousel.
- **Wizuals Studio**: Turn any static image into an interactive live wallpaper with mask-painted WebGL2 shaders (water, fire, wind, pulse), 2.5D depth parallax, particle emitters, and audio-reactive lighting.
- **Bundled *Wizuals Pulse 4K***: Crisp 4K live showcase wallpaper with Windows SMTC *Now Playing* integration and dual-mode WASAPI audio equalizer.
- **Taskbar & Windows 11 Shell Styling (0 API Hooks)**: Customize the taskbar, Start menu, notification center, flyouts, and DWM window borders/titlebars cleanly with full restore on exit.
- **Shared Hardware Sensor Hub & 3.5" USB Mini-Display**: Low-overhead CPU, GPU, RAM, NVMe, network, and FPS telemetry plus an optional native C# driver for Turzx / Turing 3.5" USB displays.
- **On-Demand Control Center (EN / NL)**: Lightweight Cyber Glass UI that frees UI memory when closed, runs silently in the System Tray, and boots fast via Windows Task Scheduler.

---

## Download

Go to the [**Latest Release**](https://github.com/Zilte1983/Wizuals-Releases/releases/latest) and choose:

- **`Wizuals-Setup-vX.Y.Z.exe`** *(Recommended)* — Self-contained Windows installer (no separate .NET runtime required). Installs to `C:\Program Files\Wizuals`, preserves your settings and Studio projects in `%AppData%\Wizuals`, and supports verified in-app updates.
- **`Wizuals-Portable-vX.Y.Z-win-x64.zip`** — Standalone portable build with no installation required.
- **`SHA256SUMS.txt`** — SHA-256 checksums for verifying download integrity.

## System Requirements

- **Windows 11** (64-bit / x64)
- **Microsoft Edge WebView2 Runtime** (pre-installed on Windows 11)

## Automatic Updates

Open **Control Center -> Settings -> Updates** to check for new releases manually or automatically on startup (at most once every 24 hours). Downloads are verified against `SHA256SUMS.txt` before launching the installer.
