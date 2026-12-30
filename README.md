<p align="center">
  <img src="docs/logo.png" alt="Pin4 Logo" width="104" height="104" />
</p>

<h1 align="center">Pin4</h1>

<p align="center">
  <strong>All-in-one PC Hardware Monitor, Per-Fan &amp; AIO Pump Controller, Anti-Cheat-Safe ETW FPS HUD, GPU Tuner &amp; Windows Optimizer</strong>
</p>

<p align="center">
  <strong><a href="https://github.com/voronik14s-cmyk/Pin4/releases/latest/download/Pin4.exe">⬇ Download Pin4.exe (v1.6.2)</a></strong>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <strong><a href="https://voronik14s-cmyk.github.io/Pin4/">Website</a></strong>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <strong><a href="https://t.me/Pin4App">Telegram</a></strong>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <strong><a href="https://www.virustotal.com/gui/file/28266155023168e53cd60c13c603e36f617d47e46ec566dfc4046f33229535e1">🛡 VirusTotal: 0 / 67</a></strong>
  &nbsp;&nbsp;·&nbsp;&nbsp;
  <strong><a href="https://github.com/voronik14s-cmyk/Pin4/releases">Releases</a></strong>
</p>

<p align="center">
  <code>Windows 10 / 11 (x64)</code> &nbsp;·&nbsp;
  <code>Single Portable EXE (No .NET)</code> &nbsp;·&nbsp;
  <code>EN · RU · DE · ES · FR · ZH</code> &nbsp;·&nbsp;
  <code>Modern &amp; Retro UI</code> &nbsp;·&nbsp;
  <code>Freeware</code>
</p>

<p align="center">
  <img src="docs/preview.png" alt="Pin4 Modern UI" width="900" />
</p>

### Interface Screenshots

| CPU / GPU / RAM (SPD) Passport & SSD Health | Per-Channel PC Fan & AIO Pump Control |
| :---: | :---: |
| <img src="docs/preview_specs.png" alt="Pin4 Hardware Passport" width="440" /> | <img src="docs/preview_fans.png" alt="Pin4 Fan & AIO Pump Control" width="440" /> |
| **Anti-Cheat-Safe ETW FPS & HUD Builder** | **OpenRGB Lighting & Temperature Sync** |
| <img src="docs/preview_fps.png" alt="Pin4 ETW FPS & HUD Builder" width="440" /> | <img src="docs/preview_rgb.png" alt="Pin4 OpenRGB Lighting" width="440" /> |
| **Categorized Hardware Drivers & Backup** | **Windows 10/11 Optimizer (14 Tweaks + Cleanup)** |
| <img src="docs/preview_drivers.png" alt="Pin4 Hardware Drivers" width="440" /> | <img src="docs/preview_optimizer.png" alt="Pin4 Windows Optimizer" width="440" /> |

<p align="center">
  <strong>Modern &amp; Retro UI · 6 Live Languages · 7 Color Themes</strong><br/><br/>
  <img src="docs/preview_themes.png" alt="Pin4 Interface Styles & Themes" width="900" />
</p>

---

## Quick Start (No Installation Required)

1. Download the standalone portable executable: **[Pin4.exe (v1.6.2)](https://github.com/voronik14s-cmyk/Pin4/releases/latest/download/Pin4.exe)** — single self-contained file, no `.NET` install required.
2. Run `Pin4.exe` on any **Windows 10 / 11 (x64)** desktop PC or laptop.
3. For full access to motherboard fan headers, AIO pumps, RAM SPD EEPROM chips, and kernel-level ETW FPS tracking, click **`[ RUN AS ADMIN ]`** in the top banner.

> **Security & Integrity (VirusTotal — `0 / 67` Clean):**  
> Zero detections across 67 security vendors — **[View Official VirusTotal Report](https://www.virustotal.com/gui/file/28266155023168e53cd60c13c603e36f617d47e46ec566dfc4046f33229535e1)**.  
> Because Pin4 is an independent freeware app without a commercial EV code-signing certificate yet, Windows SmartScreen may show an unknown publisher prompt on first launch — click **More info → Run anyway**.
> ```text
> SHA-256 (v1.6.2): 7d5400839535af92eb24cc520a1472b00e8ba6251fd5681073a6b53b931b48bc
> ```
>
> <details>
> <summary>Show VirusTotal Scan Screenshot (0 / 67 Clean)</summary>
> <br/>
> <img src="docs/virustotal.png" alt="CorePulse VirusTotal 0/67 Clean" width="840" />
> </details>

---

## Replaces 5 Heavy Apps With One Clean Portable Tool

### 1. Real-Time Hardware Telemetry, Adaptive 3D Rig & Hardware Passport
- Live monitoring for **AMD / Intel / NVIDIA**, motherboards, fans, estimated acoustic noise (`~dBA`), and Windows power profiles.
- **CPU-Z / GPU-Z / RAM-Z Grade Inspector:** CPU architecture, process node, L1/L2/L3 caches (`3D V-Cache`), live CPUID instruction sets (`AVX-512`, `AVX2`, `FMA3`, `AES-NI`), GPU board partner (`ASUS`, `MSI`, `Gigabyte`, `Sapphire`, etc.), CUDA cores, VBIOS, real PCIe link state, per-slot RAM specs + **direct DRAM IC/Die chip detection (SK Hynix / Samsung / Micron) from SPD EEPROM** via WHQL-signed `PawnIO`.
- **SSD S.M.A.R.T. Health & Thermal Protection:** remaining drive life (`%`), temperature, total bytes written (`TBW`), power-on hours + configurable CPU/GPU overheat alerts.
- **1-Click PC Build Card (Camera Button 📷):** generates and copies to clipboard (or saves as `1600×900` PNG) a clean, privacy-safe hardware summary card with zero serial numbers.
- **Live Interactive CAD / Blueprint PC & Laptop Schematic** tinted to your active theme with live CPU/GPU temps, real RAM sticks, animated AIO coolant circulation driven by pump RPM, and RPM-driven spinning fans + custom photo upload + **340px Compact Mode** side rail.

### 2. Per-Channel PC Fan & AIO Pump Speed Control
- Controls motherboard PWM headers (**Nuvoton / ITE / Fintek / ASUS EC / Gigabyte EC** via `PawnIO`), USB AIO liquid coolers & hubs (**Corsair / NZXT Kraken / Aquacomputer / Razer**), and individual GPU fans.
- **3 Control Modes per Channel:** `BIOS / Auto`, `Manual %`, and `Curve °C` bound to **CPU**, **GPU**, or **MAX (CPU/GPU)** temperature.
- **AIO Pump Safety Floor (35% minimum)** prevents accidental pump shutoff, **`Test 3s`** spins up a single header to 95% for instant identification, custom channel naming, global presets (*Quiet / Balanced / Max / Reset All to BIOS*), and automatic BIOS handoff on exit.

### 3. Anti-Cheat-Safe ETW FPS Monitor & Customizable HUD (`Ctrl+Shift+O`)
- Captures real frames directly from the Windows kernel (**ETW: DXGI / D3D9 / DxgKrnl**) with **zero DLL injection** — safe for competitive anti-cheats.
- Tracks live **FPS, AVG, 1% Low, 0.1% Low, Frametime (ms)**, and real-time frametime graph.
- Full HUD Builder: vertical or horizontal bar, 65%–180% scale, 0%–100% background opacity, 6 screen anchors, and per-metric toggles.

### 4. Safe GPU Overclocking & 5-Point Custom Fan Curve
- Reads hardware limits directly from the driver (including modern NVML for **RTX 40 / RTX 50** series): **Power Limit (W)**, **Core / Memory Clock Offsets**, saved profiles, 1-click stock reset, and an interactive 5-point GPU **Fan Curve**.

### 5. Component RGB Control (OpenRGB SDK)
- Built-in **OpenRGB SDK** client controlling motherboards, RAM, GPUs, and ARGB strips, including smooth **CPU/GPU temperature-synced RGB lighting**.

### 6. Windows 10/11 Optimizer, Startup Manager, RAM Trim & Drivers
- **14 safe, 100% reversible tweaks** (Gaming & FPS, System Latency, Privacy, Network), 1-click Gaming Preset, and full Reset to Windows Defaults.
- Task-Manager-synced **Startup Manager**, **RAM Trim**, Temp file cleaner, DNS flush, and categorized hardware **Driver Manager** with WHQL Windows Update checks and `pnputil` backup.

### 7. Live Modern & Retro UI, 6 Languages & 1-Click Auto-Updater
- Switch instantly between **Modern (Crimson Pro)** and **Retro CRT** + 7 color palettes.
- **6 Live Languages:** English, Русский, Deutsch, Español, Français, 简体中文.
- **System Tray** with live temperature hover tooltips, Windows auto-start, and **1-click Auto-Updater** straight from GitHub Releases.

---

## Community, Support & Feature Requests

- **Official Telegram Channel (updates, polls & news):** **[@Pin4App](https://t.me/Pin4App)**
- **Bug Reports & Feature Requests:** Open a ticket in **[GitHub Issues](https://github.com/voronik14s-cmyk/Pin4/issues)** with your CPU, GPU, motherboard model, and a screenshot.

---

## License

Pin4 is distributed as free binary software (**Freeware**, see [LICENSE](LICENSE)). Source code is proprietary; this public repository hosts official releases, documentation, and community issue tracking.
