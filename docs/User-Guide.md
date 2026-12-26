# xOCD 2.1.5 user guide

[Home](../README.md) · [Download xOCD 2.1.5](https://github.com/nothoov/xOCD/releases/download/2.1.5/xOCD.exe) · [2.1.5 release notes](https://github.com/nothoov/xOCD/releases/tag/2.1.5)

xOCD lets you inspect GPU activity, tune the selected NVIDIA GPU and save profiles. You can use **Telemetry** and **Overseer** without changing any GPU settings.

[First launch](#first-launch) · [Updating](#updating-xocd) · [Find a limit](#find-a-limit) · [Tuning](#tuning) · [Power](#power) · [Shunt multiplier](#shunt-multiplier) · [Curves](#curves) · [XOC Limits](#xoc-limits) · [Profiles](#profiles) · [Command line](#command-line) · [Per-pin monitoring](#per-pin-monitoring) · [Overseer](#overseer) · [Display and phone controls](#display-and-phone-controls) · [Troubleshooting](#troubleshooting) · [Getting support](#getting-support)

> [!WARNING]
> Incorrect settings can cause instability, lost work or hardware damage. Save your work and record your starting values. Keep automatic profile application off while testing.

*Screenshots use simulated GPU readings. Live values and available controls vary by system.*

## First launch

1. On 64-bit Windows, save **xOCD.exe** in a folder where you plan to keep it. If an older copy is running, right-click its notification area icon and choose **Exit**. Closing the window can leave xOCD running in the tray.
2. Open **xOCD.exe**. Tuning requires administrator access. If xOCD opens in read-only mode, you can still inspect readings. Review the tuning warning, confirm the GPU name and driver in the header, and wait for live readings. On a multi-GPU system, select the right GPU before loading a profile.
3. If **Choose controls** appears, pick the controls you want to see. You can change the selection later with **Ctrl+K → Choose visible controls**. This changes which rows appear on the dashboard and leaves the GPU settings alone.
4. Press **Ctrl+K** to open **Find and review**. Choose **GPU compatibility** for a list of available and unavailable controls. Search for an individual control to see its current state or the reason it is unavailable.
5. Before applying a change, check the values in **Ctrl+K → Pending changes**.

### Updating xOCD

If you’re running **2.1.0 through 2.1.4**, finish your edits and open **More → Check for updates**. When xOCD offers the new version, choose **Download and restart**. The updater replaces the executable in its current folder and restarts xOCD. In a read-only session, you can check for updates. Reopen xOCD normally to install one.

For **1.4.25**, use the manual steps below, then [import your profiles](#importing-1425-profiles). Keep your original files until you’ve reviewed the imported settings.

#### Manual update

Use these steps if the updater cannot find the release or closes before replacing the file.

1. Right-click the tray icon and choose **Exit**. Make sure you know which copy your shortcut opens.
2. Download [xOCD.exe from Releases](https://github.com/nothoov/xOCD/releases/download/2.1.5/xOCD.exe) into a separate folder. The EXE is unsigned. [Check the download](#verify-your-copy) before replacing your copy.
3. Replace the old **xOCD.exe** in its original folder. Keep any existing `portable.txt` and `Data` folder. Open xOCD and check the version under **More**.

#### Verify your copy

To check the file itself, open PowerShell in the folder containing the download or installed copy and run the following command.

```powershell
(Get-FileHash -Algorithm SHA256 .\xOCD.exe).Hash
```

For **xOCD 2.1.5**, the Windows x64 EXE is **32,713,216 bytes**. Its SHA-256 is

```text
f918e67c5139cd0f84df3ee145149e47e3ee6dd7a8dd6aee2b649deda77f8be0
```

Compare all 64 characters. Uppercase and lowercase letters are equivalent. If the value differs, keep that copy closed and download [xOCD.exe from the official 2.1.5 release](https://github.com/nothoov/xOCD/releases/tag/2.1.5). For any other version, use the hash on its own release page.

### Changing themes

Open **Settings → General → Theme**. Select **Choose theme** to preview one of the [six dashboards](../README.md#themes). Choose **Apply theme** to save it or **Cancel** to keep the current look.

Use **UI scale** below the theme button to choose **80%, 85%, 90%, 100%, 110%, 125% or 150%**. The default is **100%**. xOCD saves the selection automatically. Small windows can limit the applied size so controls still fit. You can also press **Ctrl+K** and search for **Interface size**.

![Day Drifter Settings with UI scale below Choose theme and the review switch under Window & controls](../assets/settings.png)

xOCD remembers window size, position and maximized state, adjusting to the available monitor area when you reopen it.

<details>
<summary>See the theme picker and Command Center dashboard</summary>

![xOCD theme picker with a Command Center preview](../assets/theme-picker.png)

This preview uses simulated sensor values. A live card may offer different controls.

</details>

## Find a limit

![Telemetry with the What’s limiting my GPU button beside the sensor search field](../assets/telemetry.png)

Start with a repeatable scene in a game or benchmark. Keep resolution, graphics settings, frame limits and the test scene the same for each run.

1. Open **Telemetry** and select **What’s limiting my GPU?** while the workload is running. Return to the workload during the countdown. The capture samples existing readings for 10–30 seconds, depending on your polling rate.
2. Select **View GPU capture**. Check load first. A run spent mostly in a menu or on the desktop tells you little about performance during gameplay.
3. Expand **Load timeline and time by limit** when available. Look for repeated limits during the busy parts of the run. Check clocks, board power and temperatures alongside the reported reason. A single flag does not identify a faulty component.
4. Use **Copy report** and paste the result into your notes. Choose **Capture again** for a second run, then open the finished capture and choose **Compare**. **Older** and **Newer** move between retained captures.

Search in **Telemetry**, then right-click a reading for **Pin to top** or **Sensor alert...**. **Favorites** filters the list to pinned readings. **Refresh** rescans while retaining statistics. **Reset stats** starts the statistics and elapsed timer over. A dash means a current reading is unavailable, even when historical values remain visible.

Under **Settings → General → Telemetry**, use **Polling rate (ms)** to set the interval between readings. Turn on **Log readings to CSV** to record samples, then turn it off when finished. Leave **Pause live telemetry** and **Pause in background** off to keep collecting readings while another app has focus.

On supported GPUs, search for **Firmware clock history** and hover over a trace to inspect up to 60 seconds of programmed clocks. Samples are about 20 ms apart. Gaps indicate missing readings.

On GPUs with voltage readings for individual graphics processing clusters (GPCs), search for **voltage delta**. The small bar beside each GPC shows its corrected voltage minus the requested NVVDD voltage. Left is below the request and right is above it. Each half spans 50 mV. Use the number for the exact delta, especially when the bar reaches an edge. This scale describes the display and sets no warning threshold.

## Tuning

<details>
<summary>See the tuning controls in Day Drifter</summary>

![Day Drifter tuning page with Core, Fabric, MSVDD, Memory and Power controls](../assets/tuning.png)

The switches and input fields show the controls exposed for this preview. Press **Ctrl+K** to check availability on your own GPU.

</details>

Open **Tuning** or **Dashboard**, depending on your theme. Enable one control, enter a value, then check **Ctrl+K → Pending changes**. Select **Apply changes** when you’re ready to submit your edits. Read the status and compare the result with the same workload before changing anything else.

### Review changes before applying

Turn on **Settings → General → Window & controls → Review changes before applying** to see a summary before applying dashboard edits. It starts off and remembers your choice. You can also press **Ctrl+K** and search for **Review changes before applying**.

![Review changes showing core clock offset and power limit in Day Drifter](../assets/review-changes.png)

Read across each row. **Applied** is the last setting xOCD applied, **Pending** is your edit and **Last readback** is the last value reported by the GPU. Select **Cancel** to keep editing or **Apply changes** to proceed.

You can inspect **Ctrl+K → Pending changes** at any time. To change just one control, right-click its row and choose **Apply this control** or **Reset this control to default**. Unrelated edits stay pending. Turning off the optional review leaves required warnings in place.

**Reset all takes effect immediately.** Some themes label it **Reset**. It requests driver defaults for live controls and supported curves on the selected GPU. It leaves BIOS overrides in place. To reverse a firmware change, use [XOC Limits](#cancel-or-restore).

### Tuning controls

| Control | What to check |
| --- | --- |
| **Core clock offset** | Changes the core frequency request. Check the clock actually reached under load and the performance of the same scene. |
| **Memory clock offset** | Changes the memory clock request. Compare performance and check for visual errors or driver resets. An accepted value alone cannot establish stability. |
| **XBAR**, **SYS**, **Video** and **Host clock offset** | Each clock domain has its own offset where supported. The lowest negative setting stops 1 MHz above the driver’s lower bound. [Host](#host-clock-in-xoc-limits) needs a writable positive range. |
| **GPU clock range** | Sets a minimum and maximum clock request in MHz. Review any existing curve or point lock first. |
| **MSVDD clock ratio** | Check the range reported for the selected GPU before changing the memory rail’s clock ratio. |
| **NVVDD voltage range** and **MSVDD voltage range** | Request a voltage window for the selected rail. A displayed **Driver floor** means the effective minimum remains higher than the requested minimum. |
| **Voltage boost** | Check the pending-changes review for a conflict with an existing voltage ceiling before applying. |
| **NVVDD current limit** and **MSVDD current limit** | These overcurrent protection (OCP) settings apply to the core and memory rails respectively. Check the units in amps and the original limits. |
| **Thermal inputs** | A fixed input replaces a sensor reading used by the driver and can affect cooling. Leave it at the default for normal use. A temperature target is a separate control. |

Under **Settings → General → Advanced tuning**, **XOC range** controls access to extended voltage ranges. **XOC range (automatic)** means the detected stock voltage range already requires the wider scale. **OCP unlock** allows current limits above the firmware defaults on supported rails. Turning it on leaves the applied current limit unchanged. If a switch reverts, read the save message before trying again.

Right-click a supported voltage rail and choose **Edit rail range and offsets…** to inspect the available fields. Use **Pin control** to keep a row near the top. **Ctrl+K → Applied settings overview** includes switched-off controls and can stay open while you edit.

To revert one draft, right-click the changed row and choose **Undo pending change**. Linked NVVDD and voltage boost edits revert together. **Discard** drops pending edits. **Undo** can reverse a previous verified operation when the same GPU state is still available.

### Compare two runs

Record frame rate, clocks, board power and peak temperature under the original settings. Change one control and repeat the same scene. A higher clock with worse frame times, artifacts or resets is a reason to go back. Try the result in your everyday games and check transitions back to idle before saving a startup profile. If you are only investigating a slowdown, leave the controls alone and use a capture.

## Power

Several values describe different stages of power control. Read the label and units before comparing them.

| Reading or control | Meaning |
| --- | --- |
| **Power limit** | A percentage of the driver’s reference power. Some laptops do not expose this control. |
| **Power target (watts)** | The live board-power target where the driver provides one. |
| **GPU power cap (watts)** | A watt budget. On eligible single-board laptops, xOCD can set this cap independently even when no board-current sensor is available. |
| **Enforced … W** | A fresh driver reading below the applied cap. It appears separately so the requested value stays visible. |
| **TGP ceiling** | The firmware upper bound on the power target, shown in **XOC Limits**. TGP means total graphics power. |
| **Board power** | The measured power draw at that moment. It varies with the workload. |

For example, a laptop could show a **145 W** TGP ceiling, a **130 W** applied cap, **Enforced 115 W** and **90 W** board power. The first two describe limits you can request. The driver currently enforces 115 W, and the workload is drawing 90 W. These example numbers are for interpretation only.

When matching readings are available, the command-line reports from `--status` and `--native-tuning-read-only` include `NativeWattCapComparison`. It shows the requested and enforced limits in watts and whether the driver enforces a lower value.

Raising an independent cap leaves the ordinary target unchanged. Laptop power policy can keep the effective ceiling lower. A missing **Enforced** label alone cannot confirm that the GPU can reach the requested wattage. Use a capture under load to check.

If the percentage slider shows **Budget active**, use **Use power limit** when available to release the watt budget. Wait for confirmation, then adjust the percentage and select **Apply changes**. If the driver provides neither control, use **GPU compatibility** to check why.

### Shunt multiplier

Leave **1.00** on an unmodified GPU. If a hardware shunt modification makes the board report less power than it draws, you can correct the displayed readings for that GPU.

1. Select the GPU. Open **Settings → General → Advanced tuning** and turn on **Shunt multiplier**.
2. Enter the known correction factor from **1.00** to **10.00** with up to two decimal places and press **Enter**. Turning the switch off restores the original readings and keeps your factor for later.
3. Check the multiplier in the window title. For example, a factor of **2.00** displays a supported 90 W reading as 180 W. You can also open **Ctrl+K → Shunt multiplier** to enter a factor directly.

See [General settings](#changing-themes) for the location of **Advanced tuning**.

The correction scales supported board power, input current, displayed power limits and session energy. Hardware limits, tuning requests, saved profiles, diagnostic reports, command-line output and the in-game OSD keep their original values.

## Curves

**Voltage curve** appears as **V/F Curve** in some themes. Select the rail and clock domain first. Each graph keeps its own draft. Use the mouse wheel to zoom, right-drag to pan and **F** to fit the graph. With a point selected, **Set point** stages a frequency and **Set offset** stages an offset for the selection.

![Voltage and frequency curve with a selected point and point editing controls](../assets/voltage-curve.png)

To compare ways to flatten a curve, select an editable point before the last one and open **Warming preview**. **Match tail** brings later points to the selected frequency. **Drop tail** applies a common downward offset within the supported bounds. The preview simulates warming and leaves your draft unchanged.

![Warming preview comparing Drop tail and Match tail](../assets/warming-preview.png)

The editor’s **Apply** submits the selected curve. Pressing **Enter** in a point-frequency or offset field can also apply it. **Discard** leaves the applied curve in place. **Reset V/F curve** immediately removes the selected curve’s per-point offsets.

**Lock voltage point** and **Maximum clock** act immediately. A cap limits the upper frequency and still allows boost below that limit. The suggested cap uses an available curve point at or below the verified base clock. If the base clock is unavailable, check whether xOCD labels the suggestion as an estimate.

### Fan curves

![Fan curve preview with temperature and fan speed points](../assets/fan-curve.png)

The preview illustrates how the editor works. Choose a policy suitable for your card and cooling setup.

**Fan curve** offers an **xOCD** software controller and, on supported GPUs, a **GPU** controller. For software control, start with **All fans**. Use **Custom curve** to separate an individual fan. If both GPU temperature and hotspot curves are enabled, the higher fan request wins. **Hysteresis** delays reductions as the GPU cools. Select **Apply** and check the measured RPM.

The shading follows the curve you are editing. When a running software curve has a single measured fan duty, the **Live** marker shows the current percentage. With different fan speeds, look for separate markers.

Keep xOCD running for a software curve. To hand the fans back to automatic control, turn off **Enabled** and choose **Apply**. In GPU mode, **Restore original** loads the saved points for review before you apply them.

## XOC Limits

**XOC Limits** is the advanced firmware override window. Direct BIOS stores an override for the NVIDIA driver to load at initialization. The physical ROM on the card stays intact. Closing xOCD, replacing the EXE or deleting it leaves the stored override in place.

Inspect the rows before editing. Some cards offer only power controls. When xOCD cannot verify a firmware entry against the selected GPU and driver, the edit stays unavailable. A **Max reference** describes a field limit. It gives no indication of a safe operating value.

1. Choose **Refresh limits**. Check the GPU name, active value and proposed change. Hover over a row to read its purpose and availability.
2. **Save XOC Limits** stores the override. Save any open work before using **Restart GPU** or restarting Windows. The display can briefly go blank.
3. After reconnecting, choose **Refresh limits** again and verify the active value. Open **Status details** if the result differs or a restart is still pending.

### Cancel or restore

- **Before saving**, use **Reset** in XOC Limits to drop edits.
- **After saving but before restarting**, choose **Discard pending** if available. xOCD must be able to verify the saved history and confirm that the previous limits are still active. If the state changed, refresh and read **Status details** before doing anything else.
- **Once the limits are active**, choose **Restore original limits**. Review every group listed before confirming. If the list changes, review the new list before trying again. Complete the requested restart and use **Refresh limits** to verify the restored values.

The original limits are the recorded baseline. If **Use current BIOS** is available for an existing Direct BIOS override, it records that active configuration as your starting point. A baseline adopted this way may already include changes. Read **Status details** before deciding whether to keep it.

### Host clock in XOC Limits

Look under **Clock offsets** for **Host**. On eligible Ampere and Ada GPUs the firmware row can appear even while the live slider is locked. A maximum of **0 MHz** means the positive offset is locked. This Direct BIOS control uses an older clock table and cannot unlock Host on an RTX 5080.

1. Note the original minimum and maximum. To enable the offset slider, set a positive **Max**. The reference describes the field’s numeric capacity. It is not a recommended clock.
2. Choose **Save XOC Limits**. Save your work, restart the GPU or Windows and select **Refresh limits**.
3. Look for **Host clock offset** in Tuning. It appears only if the running driver exposes a positive writable range. Changing a bound alone does not overclock the GPU.
4. To undo the change, set any live Host offset back to zero and apply it. Restore the original Host bounds, save and restart again. **Restore original limits** rolls back the entire managed override.

### What changes with each firmware control?

- **VMIN** is the minimum for one voltage rail. When Direct BIOS identifies a supported fixed value, enter the new target in mV. When the BIOS calculates VMIN, the row shows the evaluated limit as **Read only**. NVVDD and MSVDD can differ on the same card. Live offsets in Tuning can change the effective minimum without changing the BIOS value.
- **REL and ALT/OP** move together on linked rails. Editing either target preserves the gap defined by the BIOS. Check both targets before saving. An arrow beside MSVDD REL previews the adjusted value with the black-screen fix.
- **Save XOC Limits** applies the edited settings and their required linked values. After the requested restart, select **Refresh limits** to check the active values.
- **TGP floor**, **TGP boot default** and **TGP ceiling** define the minimum, startup target and maximum board power target. On supported laptops, **Notebook base TGP** is a separate firmware value.
- **NVVDD power threshold** applies to the core rail. xOCD reads the default and ceiling from the active firmware profile. Each missing value comes from the base policy. This firmware profile is separate from your saved xOCD tuning profiles. **Row 16** identifies a specific supported board layout.
- For a verified paired power policy, a request above its stored maximum also raises that ceiling after confirmation. Raising the threshold can damage the regulator even below the board power limit. Leave it at stock unless you understand the hardware risk.
- **Board input current** controls the current ceiling in amps. When paired entries have different defaults, changing the shared ceiling preserves each default. **PCIe slot power** separately limits the slot’s 12 V input in watts.

### PWM offsets

**NVVDD PWM offset** and **MSVDD PWM offset** are experimental Direct BIOS calibration controls for supported RTX 50 layouts. Each rail needs a recognized regulator and a verified original calibration. The editor offers whole millivolt values aligned to that regulator’s step. xOCD updates a matching companion entry along with its primary when present.

> [!WARNING]
> Calibration affects idle and load states. A higher offset can damage the GPU and a lower offset can cause instability even at idle. The requested voltage can stay the same while the delivered voltage changes. Leave calibration at stock if you cannot verify the rail’s measured voltage.

After saving and restarting the GPU or Windows, check the active offset in **XOC Limits** and the rail’s ADC voltage reading in **Telemetry**. To restore one rail’s original calibration, set that rail to **0 mV**, save, restart and verify again. Live voltage offsets and command-line tuning do not change PWM calibration.

## Profiles

Profiles belong to the selected GPU and VBIOS. After verifying the applied settings, open **Settings → Profiles**, enter a name and choose **Save current profile**. Saving records applied values and leaves pending edits separate. Check **Include V/F curves** if available and you want to save the curve points.

![The profile selector with sample profiles for different workloads](../assets/profiles.png)

To rename a profile, select it under **Saved profile**, fill in **New name for selected profile** and choose **Rename**.

### Dashboard slots and tray profiles

Right-click a numbered dashboard slot and choose a saved name to assign it. There are five slots per GPU and VBIOS. **Clear slot assignment** frees the slot and keeps the saved profile.

| What you want to do | Action |
| --- | --- |
| Inspect differences | Right-click the slot and choose **Preview changes…**. The preview is a snapshot. Reopen it if settings change. |
| Review or edit before applying | Click the assigned slot, choose **Stage for review** from its menu or use **Load for editing** in profile details. Check **Ctrl+K → Pending changes** before selecting **Apply changes**. |
| Apply the saved settings immediately | Choose **Apply saved profile now** from the slot menu, **Apply profile** in profile details or a name under **Profiles** on the tray icon’s menu. |

The tray checkmark shows which profile you successfully applied in this session. Previewing or staging a profile leaves it unapplied. If the selected GPU, saved file or applied state changes, the checkmark can disappear.

### Backups and automatic switching

- Under **Settings → Profiles**, use **Export profiles…** for a separate copy. **Import profiles…** lets you review the destination library before importing.
- Under **Recovery**, **Back up now** saves this GPU’s profile library and app preferences. Later library edits can replace this backup. **Restore backup** replaces the saved profiles and restores profile choices and shared preferences. It leaves **Start with Windows** unchanged. Check startup and app assignments before the next sign-in.
- **Reset app preferences** clears this GPU’s profile selections and slots, disables Windows startup and resets shared preferences. Saved profiles and applied GPU settings stay intact.
- For automatic switching, choose **Add app**, select the application and assign a profile. A full path matches that exact executable. A filename matches that name in any folder. Set **After assigned apps close** as well. The first matching assignment wins. Keep xOCD running or in the tray.
- Under **Settings → General → Startup**, choose a **Startup profile** only after testing it manually. Hold **Shift** while launching xOCD to bypass the startup profile with the default shortcut. Check **Settings → Shortcuts** if you changed it.

### Importing 1.4.25 profiles

1. Select the destination GPU and wait for its name and VBIOS to appear. Open **Settings → Profiles → Import profiles…**.
2. Enter `%LOCALAPPDATA%` in the file picker’s address bar and open the **Profiles** folder inside your earlier installation’s data folder. Choose the original JSON files, such as `Gaming.json`. The `.hardware-scoped-v1` file in the newer xOCD folder is a migration marker. It contains no profile values.
3. Select the names to import and confirm the destination GPU and VBIOS. Review any overwrite prompt. Importing leaves the original files in place and does not apply settings.
4. Use **Load for editing** and **Preview changes**. Older standalone profiles can restore offsets and fixed fan settings. The 1.4.25 format did not record the GPU identity or individual V/F points. Recreate missing points manually and review any high-risk controls before applying.

### Older core curves

If a profile repeats the negative core offset across all points, some idle frequencies may fall below zero. For the recognized 127-point legacy layout, xOCD keeps those idle points at their live values and rechecks them after applying the core offset. A saved high-frequency plateau is retained. If the old file lacks the plateau, recreate it in **V/F Curve**, verify under load, and save a new copy before enabling it at sign-in.

### Starting with Windows

Keep **xOCD.exe** in a permanent folder and open it there. In **Settings → General → Startup**, enable **Start with Windows** and set **Startup delay (seconds)** from 5 to 300. The delay applies only at sign-in. Leave **(No profile)** selected to start the app without applying a profile.

Automatic profile tuning at sign-in requires a saved acknowledgement of the tuning warning. Read it carefully. Accepting for the current session leaves automatic tuning off. **Apply startup profile, then exit** closes xOCD after a successful apply unless a feature such as Phone Control or a software fan curve needs it running.

At the next sign-in, wait for the delay, then check the tray if **Start minimized to tray** is on. If xOCD doesn’t start, open it manually and check **Startup details…** when available. xOCD uses Windows Task Scheduler and respects disabled tasks and triggers. To register a moved copy or replace a missing or disabled task, open the copy you want to use and turn **Start with Windows** off and back on.

### Shortcuts

Open **Settings → Shortcuts** and search for **Toggle Boost lock**. It starts unassigned. Select the field and press a key combination with a modifier. **Esc** cancels. The shortcut acts on the selected GPU. Check the Boost state before starting a test and release the lock when you finish. A locked clock can affect idle power.

For quick profile changes, use **Settings → Profiles → Profile shortcuts** to pair up to four profiles with key combinations. Check for conflicts with other shortcuts, games and background apps.

## Command line

Open PowerShell as administrator in the folder containing **xOCD.exe**. The following examples only read information or preview a change.

```powershell
.\xOCD.exe --help | Out-Host
.\xOCD.exe --version | Out-Host
.\xOCD.exe --list-gpus | Out-Host
.\xOCD.exe --gpu 0 --controls | Out-Host
.\xOCD.exe --gpu 0 --core 0 --dry-run | Out-Host
```

Use **`--list-gpus`** to confirm the name, index, driver and VBIOS. The default index is **0**. For a script, pass the exact `adapter_id` from the list with `--gpu-id`. The ID takes precedence over `--gpu` if both are present.

**`--controls`** returns JSON with the selected GPU’s supported flags, values, field units and ranges. Look for available thermal inputs, curves and rail offsets there. Use `--status` by itself for the separate diagnostic report. The shunt multiplier leaves these values unchanged.

> [!WARNING]
> **A tuning request writes immediately unless you include `--dry-run`.** A preview checks the request against current capabilities. Only an actual apply can confirm driver acceptance, and acceptance cannot establish stability. Direct BIOS edits are available only in **XOC Limits**.

Before scripting changes, open the desktop app and review the startup warning. Scripted writes require the saved **I understand, don’t show again** choice. Exit xOCD from the tray before writing. Check the result after each command. If a command fails, read the error and verify the GPU state before retrying.

### Tuning options

You can combine ordinary settings in one command. Run saved profiles, regional curves, live rail offsets and Boost lock as separate commands. Quote comma-separated values in PowerShell. Use a decimal point and omit unit suffixes.

| Setting | Flags and input units |
| --- | --- |
| Clock offsets | `--core`, `--mem`, `--xbar-offset`, `--sys-offset`, `--video-offset`, `--host-offset` in MHz |
| GPU clock range | `--clock-range "MIN,MAX"` in MHz or `--clock-range default` |
| Voltage demand | `--core-vdemand`, `--xbar-vdemand`, `--sys-vdemand`, `--video-vdemand` in mV |
| Voltage windows | `--nvvdd "MIN,MAX"` or `--msvdd "MIN,MAX"` in mV. Use `--xoc` for supported extended rail requests. |
| Power mode | Choose one of `--power` in percent, `--power-cap-watts` in watts with up to three decimal places or `--return-to-percentage` with no value. |
| Voltage boost and clock ratio | `--boost` in percent and `--msvdd-clock-ratio` with up to four decimal places |
| Current limits | `--nvvdd-ocp` (alias `--core-ocp`) and `--msvdd-ocp` (alias `--mem-ocp`) in amps |
| Thermal inputs | `--thermal-input-0` through `--thermal-input-5` in °C or `default`. A fixed value replaces a sensor input and can affect cooling. |
| Boost lock | `--boost-lock on` or `--boost-lock off` |
| Live rail offsets | `--nvvdd-offsets` and `--msvdd-offsets` accept `"VMIN,REL,ALT"` or `"VMIN,REL,ALT,OV"` in signed mV on verified rails. PWM calibration stays separate. |
| Saved profile | `--profile "Name"` matches one saved name for this GPU and VBIOS. Use the desktop for software fan curves, memory V/F graphs or overlapping clock locks and core curves. |

The JSON fields can use different units from command inputs. For example, a power cap can be reported in milliwatts while `--power-cap-watts` takes watts. Read the field unit before using a reported number.

### Regional V/F curves

1. Read an available curve with `--vf-curve xbar`, `--vf-curve sys` or `--vf-curve video`. Copy the desired `key` values from the result. Keys use the format `program:voltage_uv`.
2. Add either `--vf-offset` with an offset in MHz or `--vf-reset` to clear offsets. To limit the edit, pass a quoted, comma-separated list of keys with `--vf-points`. **Omitting the keys targets the entire selected domain.**
3. Include `--dry-run` and inspect the resulting points first. Curve results report frequencies in kHz. Read the curve again if a key is unknown or the GPU changes.

## Per-pin monitoring

The per-pin display requires a compatible source of current readings. The GPU model alone cannot establish support.

| Detected source | How xOCD reads it |
| --- | --- |
| Onboard IT8915FN | Reads pin current on the GPU. Uses GPU Input 0 voltage when available, otherwise the onboard pin voltage. |
| WireView Pro II | Uses the external monitor’s readings over USB or through shared memory when available. |
| MSI MPG Ai1300TS or Ai1600TS | Reads current at the PSU. You can associate a physical cable with a supported GPU voltage reading. |

For a supported MSI PSU, open **Settings → General → Pin monitoring**. Check which PSU connector actually feeds the selected GPU. Choose **C1 voltage source** or **C2 voltage source** for that cable, then select the corresponding GPU input. Leave **PSU voltage** selected if the cable mapping is uncertain.

On matching RTX 5090 and Ai1600TS systems, **Monitor 218 (GPU)** may appear for **C2**. The displayed watts are an estimate using channel 2 voltage and the PSU’s C2 pin current. The physical location of that voltage sensor is unverified. If the assigned reading disappears, dependent watts can be unavailable until it returns or you select **PSU voltage** again.

In **Settings → General → Per-pin current warning**, turn on **Enable per-pin warning** and set **Warning threshold (A)**. You can enable an on-screen warning and sound. **Current spread (A)** and **Voltage spread (mV)**, where available, compare the highest and lowest readings on one connector. Set a spread to zero to disable that check. Collapsing the per-pin display leaves monitoring and warnings active.

![Per-pin warning for a simulated connector](../assets/per-pin-warning.png)

To check the warning window, choose **Test countdown** under **Settings → General → Per-pin current warning** when available. The preview runs for 30 seconds in the current theme. Select **Cancel preview**, press **Enter** or **Esc**, or let it finish. The preview cannot request a shutdown.

![Per-pin shutdown preview with 30 seconds remaining](../assets/countdown-preview.png)

**Arm shutdown…** is a separate, session-only action. It requires warnings to be enabled, six fresh current readings per monitored connector and a polling interval of 3,000 ms or less. Once armed, a sustained high pin current can trigger a Windows shutdown. Choose **Disarm shutdown** to turn it off.

## Overseer

Open **Overseer** to see which processes are using GPU memory or GPU time. Choose a GPU, then try **Sort: VRAM** or **Sort: GPU**. Select a process to inspect its readings or double-click for the full inspector. Use **Explain** for attribution details. **Unattributed** means the monitor could not assign that portion of device usage to a process.

For an intermittent issue, choose **More → Start recording**, reproduce it, then choose **More → Stop recording**. Use **Open recorded replay…** to review the run and **Return to live monitoring** afterward. To compare two moments, export two JSON snapshots and choose **Compare saved snapshots…**. Check process details for personal information before sharing a recording.

## Display and phone controls

- **On-screen display.** Under **Settings → General**, turn on **Enable OSD** and open **OSD Editor** to choose readings and position them. Choose **Save changes**. The overlay follows the focused game. The default shortcuts are **Ctrl+Shift+F10** for the OSD and **Ctrl+Shift+F9** for the in-game dashboard.
- **Phone Control.** Connect your phone and PC to the same trusted local network. Open **Settings → General → Window & controls → Phone Control**. Review the network and port, choose **Enable phone control**, scan the QR code and enter the pairing code. Approve the request on the PC. Keep xOCD running. Windows startup is a separate setting. For a lost or replaced phone, right-click it under **Paired phones** and choose **Forget this phone**.
- **Preferences.** General settings save automatically. Check the save status. Under **Window & controls**, use **When closing xOCD** to choose tray or exit behavior and **Profile details view** to choose **Details** or **Profile Manager**. **Startup** contains **Disable check for updates at startup** and **Show What’s New after updates**. Leave **Show What’s New after updates** enabled to see the notes once per build. If xOCD starts in the tray, open the main window to see them.

## Troubleshooting

Before removing the app, disable any startup profile, return software-controlled fans to automatic control and verify any Direct BIOS restoration you intend to keep. Exit any active workload first. Use **Uninstall xOCD** in Settings to review the cleanup options.

| Symptom | First check |
| --- | --- |
| A control is missing | Check **Ctrl+K → GPU compatibility** and the dashboard’s **Hidden controls**. For firmware rows, use **XOC Limits → Status details**. |
| Host appears in XOC Limits but has no slider | Confirm the active maximum after restart. Tuning needs a writable positive range from the running driver. |
| A saved firmware change seems to have no effect | Check **Refresh limits** and **Status details** for a pending restart. Follow [Cancel or restore](#cancel-or-restore) if you want to roll it back. |
| Board power differs from the OSD or a report | Check the selected GPU’s [shunt multiplier](#shunt-multiplier). Set it to **1.00** to compare unscaled readings. |
| A profile is missing or a slot looks empty | Check the selected GPU and VBIOS, then the saved names under **Settings → Profiles**. An assigned slot stages changes when clicked. |
| A command reports an unavailable control | Run `--list-gpus`, then `--controls` for that adapter. Check field units and use `--dry-run` before retrying. |
| The update didn’t appear after restarting | Check the file location in your shortcut and the version under **More**. See [manual update](#manual-update) if the updater could not replace the file. |
| Readings show dashes | Check **Pause live telemetry**, **Pause in background**, the search field, **Favorites** and **Hidden**. Resume polling and wait for a fresh sample. |
| The GPU goes offline | Wait for reconnection. Press **F5** to refresh controls. Verify the selected GPU and review retained edits before applying anything. |
| The driver resets or the screen goes black after a change | Stop the test. After recovery, bypass any startup profile and inspect the active settings. If xOCD says restoration could not be verified, follow its restart prompt before further tuning. |
| Overseer stops updating | Check for **PAUSED** or **REPLAY** first. For a monitoring error, try **More → Restart monitoring engine**. |

### Getting support

To stop automatic error files, open **Settings → General → Diagnostics** and turn off **Automatic error reports**. This keeps errors visible and leaves existing reports, recovery records and manual reports available. The **Change folder** button controls the destination. Choosing a folder checks that Windows can write to it.

For a short support message, open **Ctrl+K → Support summary → Copy summary**. For detailed diagnostics, choose **Settings → General → Diagnostics → Debug Report** while the affected GPU is selected. Review the report for identifiers and local paths before sharing it.

When you [report an issue](https://github.com/nothoov/xOCD/issues/new), include your xOCD version, GPU, driver, the action that triggered the issue and the exact message. If the issue involves Direct BIOS, include the active value and whether a restart was pending.
