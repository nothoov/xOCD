<h1><img src="assets/xocd.png" alt="" width="42" align="absmiddle"> xOCD</h1>

xOCD is a Windows app for monitoring and tuning NVIDIA GPUs. Find out why a game slows down, adjust clocks and cooling, and save a profile for each workload.

**[Download xOCD 2.1.4](https://github.com/nothoov/xOCD/releases/latest/download/xOCD.exe)** · [Latest release](https://github.com/nothoov/xOCD/releases/latest) · [User guide](docs/User-Guide.md) · [Report an issue](https://github.com/nothoov/xOCD/issues/new)

> [!WARNING]
> **2.1.5 was withdrawn after an antivirus alert.** If you downloaded that version, do not run it. Leave any quarantined copy in quarantine. The updater won’t roll back an installed copy. [Check your file version](docs/User-Guide.md#verify-your-copy) without opening the app.

**2.1.4** · Windows x64 · Standalone EXE · Administrator access required

[![Day Drifter dashboard with graphs and tuning controls grouped by GPU component](assets/tuning.png)](assets/tuning.png)

*Day Drifter is one of six built-in themes. Screenshots use simulated readings. Some previews show earlier versions. Your GPU, driver and firmware determine which controls and sensors appear.*

## Get started

1. Save **xOCD.exe** in a folder you plan to keep. Start the app and check that the GPU selector shows the right card.
2. Open **Telemetry → What’s limiting my GPU?** and capture a repeatable scene in your game. You can do this before changing any settings.
3. To tune, enable one control and edit its value. Press **Ctrl+K → Pending changes** to inspect the request. Select **Apply changes** when ready, then compare the same scene.

**Updating from before 2.1.4?** Open **More → Check for updates → Download and restart**. To update manually, exit xOCD from the tray before replacing the EXE. See [updating and verifying your copy](docs/User-Guide.md#updating-xocd) or [importing 1.4.25 profiles](docs/User-Guide.md#importing-1425-profiles).

> [!WARNING]
> GPU tuning can cause instability, lost work or hardware damage. Keep automatic startup profiles off while testing. **Reset all** immediately restores supported live controls and curves. For persistent Direct BIOS changes, follow the [XOC Limits recovery steps](docs/User-Guide.md#cancel-or-restore).

## What’s in 2.1.4

- **Choose controls** opens automatically for new users. Press **Ctrl+K → Choose visible controls** to change your selection later.
- **Individual controls** can be applied or reset from their right-click menu while unrelated edits stay pending.
- **Firmware clock history** shows up to a minute of samples on supported GPUs. Search for it in **Telemetry** and hover over the graph.
- **Profile backups** are under **Settings → Profiles → Recovery**. Restoring a backup leaves the current GPU tune in place.
- **Restore original limits** shows which groups will change. Review the list before you confirm.
- **Startup** respects disabled tasks and triggers. A one-session warning acknowledgement does not enable automatic tuning at sign-in.

[Full 2.1.4 release notes](https://github.com/nothoov/xOCD/releases/tag/2.1.4)

## Explore xOCD

| [Telemetry](docs/User-Guide.md#find-a-limit) | [Settings](docs/User-Guide.md#changing-themes) |
| --- | --- |
| [![Sensor search, clocks and temperatures](assets/telemetry.png)](assets/telemetry.png) | [![General settings and startup options](assets/settings.png)](assets/settings.png) |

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
