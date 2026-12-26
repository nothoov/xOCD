<h1><img src="assets/xocd.png" alt="" width="42" align="absmiddle"> xOCD</h1>

xOCD is a Windows app for monitoring and tuning NVIDIA GPUs. Find out why a game slows down, adjust clocks and cooling, and save a profile for each workload.

**[Download xOCD.exe](https://github.com/nothoov/xOCD/releases/latest/download/xOCD.exe)** · [Latest release](https://github.com/nothoov/xOCD/releases/latest) · [User guide](docs/User-Guide.md) · [Report an issue](https://github.com/nothoov/xOCD/issues/new)

**2.1.5** · Windows x64 · Standalone EXE · Administrator access required

[![Day Drifter dashboard with graphs and tuning controls grouped by GPU component](assets/tuning.png)](assets/tuning.png)

*Day Drifter is one of six built-in themes. Screenshots use simulated readings. Your GPU, driver and firmware determine which controls and sensors appear.*

## Get started

1. Save **xOCD.exe** in a folder you plan to keep. Start the app and check that the GPU selector shows the right card.
2. Open **Telemetry → What’s limiting my GPU?** and capture a repeatable scene in your game. You can do this before changing any settings.
3. To tune, enable one control and edit its value. Press **Ctrl+K → Pending changes** to inspect the request. Select **Apply changes** when ready, then compare the same scene.

**Already using xOCD?** Open **More → Check for updates → Download and restart**. To update manually, exit xOCD from the tray before replacing the EXE. See [updating and verifying your copy](docs/User-Guide.md#updating-xocd) or [importing 1.4.25 profiles](docs/User-Guide.md#importing-1425-profiles).

> [!WARNING]
> GPU tuning can cause instability, lost work or hardware damage. Keep automatic startup profiles off while testing. **Reset all** immediately restores supported live controls and curves. For persistent Direct BIOS changes, follow the [XOC Limits recovery steps](docs/User-Guide.md#cancel-or-restore).

## What’s new in 2.1.5

### Review changes in your theme

Compare applied values, pending edits and the last readings from the GPU. **Cancel** keeps your edits so you can adjust them.

[![Review changes in Day Drifter showing the core clock offset and power limit](assets/review-changes.png)](assets/review-changes.png)

The review is **off by default**. Set **Settings → General → Window & controls → Review changes before applying** or use the switch in **Ctrl+K**. xOCD remembers your choice. [How review works](docs/User-Guide.md#review-changes-before-applying)

### Fixes and compatibility

- **RTX 3070 curves.** A negative core offset could put untouched low-frequency points below the editor’s range. You can now flatten the upper curve without those points blocking a valid edit.
- **Power limits.** **XOC Limits → Status details** explains when a driver or platform limit is lower than the requested target.
- **Recovery.** xOCD rechecks current limits for each selected voltage rail before restoring settings after a driver interruption.
- **Startup.** Improved how xOCD handles older startup preferences during an update.

[Full 2.1.5 release notes](https://github.com/nothoov/xOCD/releases/tag/2.1.5)

## Explore xOCD

| [Telemetry](docs/User-Guide.md#find-a-limit) | [Settings](docs/User-Guide.md#changing-themes) |
| --- | --- |
| [![Sensor search, clocks and temperatures](assets/telemetry.png)](assets/telemetry.png) | [![General settings with the optional review switch](assets/settings.png)](assets/settings.png) |

| What you want to do | Where to start |
| --- | --- |
| See why the GPU is slowing down | [Capture a workload](docs/User-Guide.md#find-a-limit) and compare clock history, load, temperature and power. |
| Edit a voltage or fan curve | [Curves](docs/User-Guide.md#curves) covers editing a point, flattening a curve and choosing a fan policy. |
| Understand watt and current limits | [Power](docs/User-Guide.md#power) explains requested, enforced and measured watts. [Per-pin monitoring](docs/User-Guide.md#per-pin-monitoring) covers supported connectors. |
| Keep separate settings for different games | [Profiles](docs/User-Guide.md#profiles) covers saved settings, hotkeys, backups and automatic switching. |
| See readings while you play | Set up the [game overlay or Phone Control](docs/User-Guide.md#display-and-phone-controls), or use [Overseer](docs/User-Guide.md#overseer). |
| Change supported firmware limits | Read the [Direct BIOS guide](docs/User-Guide.md#xoc-limits) before saving. Treat maximum references as informational limits only. |
| Inspect controls from a terminal | Use the [command-line guide](docs/User-Guide.md#command-line) to list GPUs and preview changes. |

## Support

Start with [troubleshooting](docs/User-Guide.md#troubleshooting). If you [open an issue](https://github.com/nothoov/xOCD/issues/new), include your xOCD version, GPU model, driver version, desktop or laptop, and the steps that triggered the problem. [Check reports for personal details](docs/User-Guide.md#getting-support) before attaching them.
