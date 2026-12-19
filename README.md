# xOCD

**[Download xOCD.exe for Windows x64](https://github.com/nothoov/xOCD/releases/latest/download/xOCD.exe)** · [Release notes](https://github.com/nothoov/xOCD/releases/tag/2.1.3.1) · [User guide](docs/User-Guide.md) · [Report an issue](https://github.com/nothoov/xOCD/issues/new)

xOCD helps you see what limits your NVIDIA GPU in a game, tune clocks and cooling, and save profiles for different workloads. You can capture performance data before changing a single setting.

> [!IMPORTANT]
> **Already running 2.1.3?** Open **More → Check for updates → Download and restart**. The app still shows **2.1.3**. The updated Windows file version is **2.1.3.1**. [Check your build](docs/User-Guide.md#updating-xocd).

![xOCD in Day Drifter with clock and power graphs above the tuning controls](assets/tuning.png)

*Day Drifter is one of six built-in themes. Screenshots use simulated readings. Your GPU, firmware and driver determine which controls are available.*

## Install or update

| Starting point | What to do |
| --- | --- |
| First install | Save **xOCD.exe** from [Releases](https://github.com/nothoov/xOCD/releases/latest) in a permanent folder. The file listed in the repository root is older. Open it on 64-bit Windows with an NVIDIA driver installed. |
| 2.1.0 through 2.1.2 | Open **More → Check for updates → Download and restart**. If the app closes without updating, [replace the EXE manually](docs/User-Guide.md#updating-xocd). |
| 1.4.25 | Install the latest EXE and [import your existing profiles](docs/User-Guide.md#importing-1425-profiles). |
| Earlier copy of 2.1.3 | Use **Check for updates**. If both versions look the same, choose **Download and restart**. [Verify the file](docs/User-Guide.md#updating-xocd). |

## Start with a measurement

1. Select the GPU you want to monitor and wait for **Live**. Press **Ctrl+K** and open **GPU compatibility** to check which features it supports.
2. Start a repeatable scene in your game. Open **Telemetry → What’s limiting my GPU?** and switch back during the countdown.
3. Open **View GPU capture**. Check GPU load and compare the time spent at each limit with clock speed, temperature and board power. [Learn how to read the results](docs/User-Guide.md#find-a-limit).

## What changed in 2.1.3

- **XOC Limits.** Linked REL and ALT/OP values move together. The voltage rows distinguish editable limits from calculated readings. [See how VMIN works](docs/User-Guide.md#what-changes-with-each-firmware-control).
- **What’s New.** Release notes appear once for each updated build when enabled, including revisions that keep the same version label.
- **Profiles and startup.** Right-click a dashboard slot to preview a profile, stage it for review or apply it immediately. xOCD remembers the main window’s size and position. Startup registration and update relaunch have been fixed.
- **Telemetry.** [Shunt multiplier](docs/User-Guide.md#shunt-multiplier) corrects displayed readings per GPU. Leave it at **1.00** on an unmodified board. Supported GPUs also show voltage differences across graphics clusters.
- **Power and clocks.** Eligible laptops can use a watt cap without a board-current sensor. Check **Enforced** for a lower platform limit. The V/F editor supports more curve layouts.
- **Direct BIOS.** [XOC Limits](docs/User-Guide.md#xoc-limits) recognizes additional Host clock ranges, active core power profiles and paired board-current limits. Supported RTX 50 rails use their original PWM calibration and regulator step size.
- **Command line.** [List GPUs, inspect controls and preview a change](docs/User-Guide.md#command-line) before applying a request.

## Explore xOCD

| [Telemetry and GPU captures](docs/User-Guide.md#find-a-limit) | [Settings and themes](docs/User-Guide.md#changing-themes) |
| --- | --- |
| [![Sensor groups and GPU capture in Telemetry](assets/telemetry.png)](assets/telemetry.png) | [![General settings with telemetry, startup and diagnostics](assets/settings.png)](assets/settings.png) |

[Tuning](docs/User-Guide.md#tuning) · [Power limits](docs/User-Guide.md#power) · [V/F and fan curves](docs/User-Guide.md#curves) · [Profiles](docs/User-Guide.md#profiles) · [Per-pin readings](docs/User-Guide.md#per-pin-monitoring) · [Overseer](docs/User-Guide.md#overseer) · [Game overlay and phone control](docs/User-Guide.md#display-and-phone-controls)

> [!WARNING]
> Tuning can cause crashes, lost work or permanent hardware damage. **Max reference** is a display value, never a recommended setting. Keep startup profiles off while testing. Direct BIOS changes can persist after closing xOCD. Read [how to cancel or restore changes](docs/User-Guide.md#cancel-or-restore) before saving.

For missing controls, update failures or unexpected readings, start with [troubleshooting](docs/User-Guide.md#troubleshooting). If you [open an issue](https://github.com/nothoov/xOCD/issues/new), include your GPU model, desktop or laptop, driver version, steps and result. [Review diagnostic files](docs/User-Guide.md#getting-support) for personal information before sharing.
