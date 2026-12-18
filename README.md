# xOCD

**[Download xOCD.exe](https://github.com/nothoov/xOCD/releases/latest/download/xOCD.exe)** · [Latest release](https://github.com/nothoov/xOCD/releases/latest) · [User guide](docs/User-Guide.md) · [Report an issue](https://github.com/nothoov/xOCD/issues/new)

xOCD is a Windows x64 app for monitoring and tuning NVIDIA GPUs. Capture what limits your GPU in a game, compare settings, edit clock and fan curves, and save a profile for each workload.

> [!IMPORTANT]
> Get the executable from **Releases**. The copy in the repository file list is older. This guide covers **xOCD 2.1.3**.

**Platform support**  
xOCD currently runs on 64-bit Windows. There is no native Linux release.

## First run

1. Run **xOCD.exe** from the latest release. Windows asks for administrator permission. On **2.1.0–2.1.2**, use **More → Check for updates → Download and restart**. On **1.4.25** or an earlier **2.1.3** build, [replace the EXE manually](docs/User-Guide.md#updating-xocd).
2. Check the selected GPU and wait for **Live**. Press **Ctrl+K** and open **GPU compatibility** to see what your card and driver expose.
3. For a first measurement, open **Telemetry → What’s limiting my GPU?** and return to your game. Open **View GPU capture** afterward to see which limits were active during the run.

## What changed in 2.1.3

- **Profiles and startup.** [Import 1.4.25 profiles](docs/User-Guide.md#importing-1425-profiles), check Windows startup settings, and load older RTX 3070 curves that repeated a negative core offset at idle.
- **Diagnostics.** Switch off **Automatic error reports** in **Settings → General → Diagnostics** to stop automatic report files. Manual Debug Reports remain available.

- **Laptop power.** Some laptops can now use **GPU power cap (watts)** without a board-current sensor. A lower **Enforced** value explains why an applied cap can differ from the driver’s effective limit.
- **Clocks and curves.** The Core V/F editor recognizes more curve layouts. On supported RTX 30 and 40 cards, **XOC Limits → Host** sets the offset range. After restart, **Host clock offset** appears when the driver confirms a positive, writable maximum. Secondary clocks stay clear of the exact negative limit.
- **XOC Limits.** Eligible RTX 50 boards gain experimental NVVDD and MSVDD PWM offsets. **Discard pending** can cancel a verified Direct BIOS change before activation.
- **Telemetry and shortcuts.** GPC voltage bars show how each cluster compares with the requested core voltage. **Toggle Boost lock** is available as an optional shortcut.

## User guide

| I want to… | Where to start |
| --- | --- |
| Understand a performance drop | [Capture a limit](docs/User-Guide.md#find-a-limit) · [Inspect processes in Overseer](docs/User-Guide.md#overseer) |
| Tune clocks or fan noise | [Tuning controls](docs/User-Guide.md#tuning) · [V/F and fan curves](docs/User-Guide.md#curves) |
| Understand a laptop’s wattage | [Targets, caps and measured power](docs/User-Guide.md#power) |
| Check connector readings | [Per-pin monitoring](docs/User-Guide.md#per-pin-monitoring) |
| Save settings for a game | [Profiles and shortcuts](docs/User-Guide.md#profiles) |
| Use an overlay or a phone | [Display and phone controls](docs/User-Guide.md#display-and-phone-controls) |
| Review or undo a BIOS override | [XOC Limits and recovery](docs/User-Guide.md#xoc-limits) |
| Find a missing control or report a bug | [Troubleshooting](docs/User-Guide.md#troubleshooting) |

## Compatibility and safety

Windows x64 and an NVIDIA display driver are required. Controls depend on the selected GPU, board firmware, driver and, on laptops, the platform power policy. Per-pin monitoring needs a compatible sensor. The six built-in themes arrange the same controls differently.

> [!WARNING]
> Tuning can cause crashes, data loss or hardware damage. **Max reference** is a display reference, never a recommended setting. Keep startup profiles off while testing. Direct BIOS overrides can persist after xOCD exits. Read the [recovery steps](docs/User-Guide.md#xoc-limits) before saving one.

When [opening an issue](https://github.com/nothoov/xOCD/issues/new), include the xOCD version, exact GPU model, desktop or laptop, driver, what you did and what happened. Review any report for personal information before posting.
