<h1><img src="assets/xocd.png" alt="" width="42" align="absmiddle"> xOCD</h1>

xOCD is a Windows app for monitoring and tuning NVIDIA GPUs. Find out what limits performance in a game, adjust clocks and cooling, and save a different profile for each workload.

## Download

**[Download xOCD.exe for Windows x64](https://github.com/nothoov/xOCD/releases/latest/download/xOCD.exe)** · [2.1.5 release notes](https://github.com/nothoov/xOCD/releases/tag/2.1.5) · [User guide](docs/User-Guide.md) · [Report an issue](https://github.com/nothoov/xOCD/issues/new)

**2.1.5** · Standalone EXE · No installer · Administrator access for tuning · [Verify the download](docs/User-Guide.md#verify-your-copy)

[![Day Drifter dashboard with live graphs and tuning controls grouped by GPU component](assets/tuning.png)](assets/tuning.png)

*Day Drifter is one of six built-in themes. Screenshots use simulated readings. Available controls depend on your GPU, firmware and driver.*

[Get started](#get-started) · [Features](#features) · [Profiles](#profiles-and-automation) · [Themes](#themes) · [Command line](#command-line) · [Support](#support)

## What’s new in 2.1.5

- **Settings and resizing** — Return to Settings faster, switch back to Tuning with fewer redraws and resize the window without rebuilding every control.
- **UI scale** — Choose 80% to 150% in **Settings → General → Theme**. Press **Ctrl+K** and search for **Interface size** to reach the same setting.
- **Review changes** — Turn on **Settings → General → Window & controls → Review changes before applying** to compare applied values, pending edits and the last GPU reading. xOCD remembers your choice after restart.
- **RTX 3070 curves** — Fixed an error that could block a valid V/F curve edit after applying a negative core clock offset.
- **Per-pin warnings** — Preview the 30-second countdown in your selected theme without arming shutdown.

| [Review changes](docs/User-Guide.md#review-changes-before-applying) | [Countdown preview](docs/User-Guide.md#per-pin-monitoring) |
| --- | --- |
| [![Review two pending edits in Day Drifter](assets/review-changes.png)](assets/review-changes.png) | [![Per-pin countdown preview with the time remaining and Cancel preview button](assets/countdown-preview.png)](assets/countdown-preview.png) |

## Get started

1. Save **xOCD.exe** in a folder you plan to keep. Open it, confirm the selected GPU and driver, then press **Ctrl+K → GPU compatibility** to see what your card supports.
2. Open **Telemetry → What’s limiting my GPU?** and capture a scene you can repeat. You can do this before changing a setting.
3. Enable one tuning control, enter a value and inspect **Ctrl+K → Pending changes**. Select **Apply changes** when ready, then repeat the same scene.

**Updating from 2.1.0 through 2.1.4?** Open **More → Check for updates → Download and restart**. For a manual update, exit xOCD from the Windows tray and replace the EXE in its original folder. See [update instructions](docs/User-Guide.md#updating-xocd) and [importing older profiles](docs/User-Guide.md#importing-1425-profiles).

> [!WARNING]
> GPU tuning can cause instability, lost work or hardware damage. Keep startup profiles off while testing. **Reset all** immediately restores supported live controls and curves. For persistent Direct BIOS changes, follow the [XOC Limits recovery steps](docs/User-Guide.md#cancel-or-restore).

## Features

### Telemetry and monitoring

**Why did the clock drop?** In **Telemetry**, select **What’s limiting my GPU?** and return to your game. After the capture, open **View GPU capture** and expand **Load timeline and time by limit**. Check whether the clock change coincides with a power limit, a temperature limit or a drop in GPU load. Repeat the same scene and select **Compare** to see what changed.

| [Telemetry](docs/User-Guide.md#find-a-limit) | [Settings](docs/User-Guide.md#changing-themes) |
| --- | --- |
| [![Sensor search, GPU readings and the workload capture button](assets/telemetry.png)](assets/telemetry.png) | [![General settings with UI scale and review options](assets/settings.png)](assets/settings.png) |

- **Sensor history** — Pin favorite readings, set alerts and log samples to CSV. On supported GPUs, **Firmware clock history** shows up to 60 seconds of programmed clocks at roughly 20 ms intervals.
- **[Overseer](docs/User-Guide.md#overseer)** — Sort processes by GPU use or memory, record an intermittent spike and replay it later.
- **[Per-pin monitoring](docs/User-Guide.md#per-pin-monitoring)** — Compare connector currents and set warnings when a compatible onboard sensor, external monitor or power supply provides readings.
- **[In-game display and Phone Control](docs/User-Guide.md#display-and-phone-controls)** — Choose which readings follow the focused game or pair a phone on your local network.

<details>
<summary><strong>See a per-pin warning</strong></summary>

[![Example alert identifying the connector, pin and detected current](assets/per-pin-warning.png)](assets/per-pin-warning.png)

</details>

### Tuning and curves

| [Voltage and frequency](docs/User-Guide.md#curves) | [Fan control](docs/User-Guide.md#fan-curves) |
| --- | --- |
| [![Core curve with one voltage point selected](assets/voltage-curve.png)](assets/voltage-curve.png) | [![Fan speed plotted against GPU temperature](assets/fan-curve.png)](assets/fan-curve.png) |

| Control | What you can do |
| --- | --- |
| [Clocks and voltage](docs/User-Guide.md#tuning-controls) | Adjust supported core, memory and secondary clocks. Check the NVVDD and MSVDD ranges available on your card. |
| [V/F Curve](docs/User-Guide.md#curves) | Set a frequency or an offset for selected points. Use **Warming preview** to compare **Match tail** and **Drop tail** before flattening the curve. |
| [Fan Curve](docs/User-Guide.md#fan-curves) | Set a shared curve or tune one fan at a time. Keep xOCD running for software control. Some GPUs also support a controller on the card. |
| [Power and current](docs/User-Guide.md#power) | Compare the requested power cap, the limit the driver enforces and the watts the GPU actually draws. |
| [XOC Limits](docs/User-Guide.md#xoc-limits) | Inspect supported Direct BIOS overrides for clock ranges, voltage rails, power, current and fans. Check **Status details** before saving. |

<details>
<summary><strong>See the warming preview</strong></summary>

[![Warming preview comparing Drop tail and Match tail for the same selected point](assets/warming-preview.png)](assets/warming-preview.png)

The preview simulates clock changes as the GPU warms up. It leaves your draft unchanged.

</details>

### Profiles and automation

1. After testing your changes, open **Settings → Profiles** and choose **Save current profile**. This saves the applied values. Select **Include V/F curves** if you want to store supported curves too.
2. Right-click one of the five dashboard slots and assign a profile. Choose **Preview changes** to inspect it or **Stage for review** to edit it before applying.
3. Assign a [shortcut](docs/User-Guide.md#shortcuts) or [switch profiles by app](docs/User-Guide.md#backups-and-automatic-switching). Choose what happens when the last assigned app closes.

[Profile guide](docs/User-Guide.md#profiles) · [Backups and imports](docs/User-Guide.md#backups-and-automatic-switching) · [Starting with Windows](docs/User-Guide.md#starting-with-windows)

<details>
<summary><strong>See the profile selector</strong></summary>

[![Example profiles for gaming, quiet operation and editing](assets/profiles.png)](assets/profiles.png)

</details>

## Themes

Open **Settings → General → Theme → Choose theme** to preview each layout. Select **Apply theme** to keep it. Change **UI scale** just below **Choose theme**. Select any screenshot to open it at full size.

| **Day Drifter** | **Command Center** |
| --- | --- |
| [![Day Drifter with grouped tuning controls and live graphs across the top](assets/tuning.png)](assets/tuning.png) | [![Command Center with large readings and recent history](assets/command-center.png)](assets/command-center.png) |

| **SynVolt** | **Lucifers Inferno** |
| --- | --- |
| [![SynVolt with gauges above a grid of controls](assets/synvolt.png)](assets/synvolt.png) | [![Lucifers Inferno with grouped sliders and a column of live readings](assets/lucifers-inferno.png)](assets/lucifers-inferno.png) |

| **Triptych** | **Tach-Suite** |
| --- | --- |
| [![Triptych dashboard and its tuning panels](assets/triptych.png)](assets/triptych.png) | [![Tach-Suite with dial gauges and a navigation sidebar](assets/dashboard.png)](assets/dashboard.png) |

## Compatibility and recovery

xOCD requires 64-bit Windows and an NVIDIA GPU with its driver installed. The GPU, VBIOS and driver determine which readings and controls appear. On laptops, the platform can enforce a lower power limit. If a control seems missing, check **Ctrl+K → GPU compatibility** and **Choose visible controls**.

| What changed | How to undo it |
| --- | --- |
| Pending dashboard edits | Choose **Discard** to return to the applied values. |
| Live tuning and curves | **Reset all** requests driver defaults immediately. Some themes call this **Reset**. |
| Direct BIOS limits | These overrides persist through app updates and restarts. The physical ROM stays intact. Use [Discard pending or Restore original limits](docs/User-Guide.md#cancel-or-restore) as appropriate, then verify the result after any requested restart. |

## Command line

Open PowerShell as administrator in the folder containing **xOCD.exe**. Confirm the GPU index in the first command before using it in the next two. These examples inspect controls and preview a change without applying it.

```powershell
.\xOCD.exe --list-gpus | Out-Host
.\xOCD.exe --gpu 0 --controls | Out-Host
.\xOCD.exe --gpu 0 --core 0 --dry-run | Out-Host
```

[Command-line guide](docs/User-Guide.md#command-line) · [Tuning options](docs/User-Guide.md#tuning-options) · [Regional V/F curves](docs/User-Guide.md#regional-vf-curves)

## Support

Start with [troubleshooting](docs/User-Guide.md#troubleshooting). If you [open an issue](https://github.com/nothoov/xOCD/issues/new), include your xOCD version, GPU model, driver version, desktop or laptop, and the steps that triggered the problem. [Review reports for personal details](docs/User-Guide.md#getting-support) before attaching them.
