# xOCD 2.1.3 user guide

[Home](../README.md) · [Download xOCD.exe](https://github.com/nothoov/xOCD/releases/latest/download/xOCD.exe) · [2.1.3 release notes](https://github.com/nothoov/xOCD/releases/tag/2.1.3)

xOCD lets you inspect GPU activity, tune the selected NVIDIA GPU and save profiles. You can use **Telemetry** and **Overseer** without changing any GPU settings.

[First launch](#first-launch) · [Find a limit](#find-a-limit) · [Tuning](#tuning) · [Power](#power) · [Curves](#curves) · [XOC Limits](#xoc-limits) · [Profiles](#profiles) · [Per-pin monitoring](#per-pin-monitoring) · [Overseer](#overseer) · [Display and phone controls](#display-and-phone-controls) · [Troubleshooting](#troubleshooting)

> [!WARNING]
> Incorrect settings can cause instability, lost work or hardware damage. Save your work and record your starting values. Keep automatic profile application off while testing.

## First launch

1. On 64-bit Windows, save **xOCD.exe** in a folder where you plan to keep it. If an older copy is running, right-click its notification area icon and choose **Exit**. Closing the window can leave xOCD running in the tray.
2. Open **xOCD.exe**. Windows asks for administrator permission. Confirm the GPU name and driver in the header and wait for live readings. On a multi-GPU system, use the GPU selector before loading a profile or editing controls.
3. Press **Ctrl+K** to open **Find and review**. Choose **GPU compatibility** for the selected GPU’s available and unavailable controls. Search for an individual control to see its current state or the reason it is unavailable.
4. For an extra review before applying dashboard changes, switch the mode to **Guided**. This lasts for the current session.

### Updating xOCD

From **2.1.0 through 2.1.2**, open **More → Check for updates** and choose **Download and restart**. Finish your edits first. xOCD replaces the executable in its current folder and opens the updated app. Only the app restarts.

**Upgrading from 1.4.25?** Its updater still checks the retired synVolt address. Follow the manual steps below, then [import your profiles](#importing-1425-profiles). Keep your existing profile files until you have reviewed the imported settings.

If you downloaded 2.1.3 before these fixes, the version check will say you’re up to date. The public version stayed at 2.1.3. Replace the file once using the steps below. Use these steps for any older version that cannot find an update or closes before replacing the file.

1. Right-click the tray icon and choose **Exit**. Make sure you know which copy your shortcut opens.
2. Download [xOCD.exe from Releases](https://github.com/nothoov/xOCD/releases/latest/download/xOCD.exe). For a manual check, run `Get-FileHash -Algorithm SHA256 .\xOCD.exe` in PowerShell from its folder. Compare the result with the GitHub asset digest. Stop if the values differ. The EXE is unsigned.
3. Replace the old **xOCD.exe** in the same folder. Keep any existing `portable.txt` and `Data` folder. Open the replacement and check that **More** shows **xOCD 2.1.3**.

### Changing themes

The location of controls varies by theme. **Ctrl+K** works across layouts. To change the layout, open **Settings → General → Choose theme**, select a preview and choose **Apply theme**. **Cancel** leaves the current theme in place.

<details>
<summary>See the theme picker and Day Drifter dashboard</summary>

![xOCD theme picker with a Day Drifter preview](../assets/theme-picker.png)

This preview uses simulated sensor values. A live card may offer different controls.

</details>

## Find a limit

Start with a repeatable scene in a game or benchmark. Keep resolution, graphics settings, frame limits and the test scene the same for each run.

1. Open **Telemetry** and select **What’s limiting my GPU?** while the workload is running. Return to the workload during the countdown. The capture samples existing readings for 10–30 seconds, depending on your polling rate.
2. Select **View GPU capture**. Check load first. A run spent mostly in a menu or on the desktop tells you little about performance during gameplay.
3. Expand **Load timeline and time by limit** when available. Look for repeated limits during the busy parts of the run. Check clocks, board power and temperatures alongside the reported reason. A single flag does not identify a faulty component.
4. Use **Copy report** and paste the result into your notes. Choose **Capture again** for a second run, then open the finished capture and choose **Compare**. **Older** and **Newer** move between retained captures.

**Reading individual sensors.** Search in **Telemetry**, then right-click a reading for **Pin to top** or **Sensor alert...**. **Favorites** filters the list to pinned readings. **Refresh** rescans while retaining statistics. **Reset stats** starts the statistics and elapsed timer over. A dash means a current reading is unavailable, even when historical values remain visible.

On GPUs with voltage readings for individual graphics processing clusters (GPCs), search for **voltage delta**. The small bar beside each GPC shows its corrected voltage minus the requested NVVDD voltage. Left is below the request and right is above it. Each half spans 50 mV. Use the number for the exact delta, especially when the bar reaches an edge. This scale describes the display and sets no warning threshold.

## Tuning

Open **Tuning** or **Dashboard**, depending on your theme. Enable one control, enter a value, then check **Ctrl+K → Pending changes**. Select **Apply changes** when you are ready to send the request. Read the status and compare the result with the same workload before changing anything else.

| Control | What to check |
| --- | --- |
| **Core clock offset** | Changes the core frequency request. Check the clock actually reached under load and the performance of the same scene. |
| **Memory clock offset** | Changes the memory clock request. Compare performance and check for visual errors or driver resets. An accepted value alone cannot establish stability. |
| **XBAR**, **SYS**, **Video** and **Host clock offset** | Separate clock domains, shown when supported. For these controls, the lowest negative setting stops 1 MHz above the driver’s lower bound. |
| **NVVDD voltage range** and **MSVDD voltage range** | Request a voltage window for the selected rail. A displayed **Driver floor** means the effective minimum remains higher than the requested minimum. |
| **Voltage boost** | Check the pending-changes review for a conflict with an existing voltage ceiling before applying. |

Right-click a changed control and choose **Undo pending change** to revert that edit. **Discard** drops pending edits. **Undo** can reverse a previous verified operation when the same GPU state is still available. **Reset** or **Reset all** requests driver defaults for live controls and curves. Firmware overrides have a separate restore action.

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

## Curves

**Voltage curve** appears as **V/F Curve** in some themes. Select the rail and clock domain first. Each graph keeps its own draft. Use the mouse wheel to zoom, right-drag to pan and **F** to fit the graph. With a point selected, **Set point** stages a frequency and **Set offset** stages an offset for the selection.

The editor’s **Apply** submits the selected curve. Pressing **Enter** in a point-frequency or offset field can also apply it. **Discard** leaves the applied curve in place. **Reset V/F curve** immediately removes the selected curve’s per-point offsets. **Lock voltage point** and **Limit max clock** also act immediately. Check those controls separately from your curve edits.

**Fan curve** offers an **xOCD** software controller and, on supported GPUs, a **GPU** controller. For software control, start with **All fans**. Use **Custom curve** to separate an individual fan. If both GPU temperature and hotspot curves are enabled, the higher fan request wins. **Hysteresis** delays reductions as the GPU cools. Select **Apply** and check the measured RPM.

The shading follows the curve you are editing. When a running software curve has a single measured fan duty, the **Live** marker shows the current percentage. With different fan speeds, look for separate markers.

Keep xOCD running for a software curve. To hand the fans back to automatic control, turn off **Enabled** and choose **Apply**. In GPU mode, **Restore original** loads the saved points for review before you apply them.

## XOC Limits

**XOC Limits** is the advanced firmware override window. Direct BIOS stores an override for the NVIDIA driver to load at initialization. This workflow leaves the physical ROM on the card intact. Closing xOCD or deleting its EXE leaves the stored override in place. Available rows depend on the selected GPU, its firmware and the driver. A **Max reference** is a reference value, never a recommendation or a stability guarantee.

1. Choose **Refresh limits**. Check the GPU name, active value and proposed change. Hover over a row to read its purpose and availability.
2. **Save XOC Limits** stores the override. Save any open work before using **Restart GPU** or restarting Windows. The display can briefly go blank.
3. After reconnecting, choose **Refresh limits** again and verify the active value. Open **Status details** if the result differs or a restart is still pending.

### Cancel or restore

- **Before saving**, use **Reset** in XOC Limits to drop edits.
- **Saved, waiting for restart**. Choose **Discard pending** if available. xOCD must be able to verify the saved history and confirm that the previous limits are still active. If the state changed, refresh and read **Status details** before doing anything else.
- **Already active**. Use **Restore original limits** and complete the restart and verification. A dashboard reset only covers live tuning.

The original limits are the recorded baseline. If **Use current BIOS** is available for an existing Direct BIOS override, it records that active configuration as your starting point. A baseline adopted this way may already include changes. Read **Status details** before deciding whether to keep it.

### Host clock in XOC Limits

Look under **Clock offsets** for **Host**. On eligible Ampere and Ada GPUs, xOCD checks the selected card’s Direct BIOS clock table and compares both bounds with two driver readings. A maximum of **0 MHz** means the positive offset is locked. If the row is missing, xOCD could not verify support. RTX 50 cards do not use this older Host table.

1. Note the original minimum and maximum. To enable the offset slider, set a positive **Max**. The reference describes the field’s numeric capacity. It is not a recommended clock.
2. Choose **Save XOC Limits**. Save your work, restart the GPU or Windows and select **Refresh limits**.
3. Look for **Host clock offset** in Tuning. It appears only if the running driver exposes a positive writable range. Changing a bound alone does not overclock the GPU.
4. To undo the change, set any live Host offset back to zero and apply it. Restore the original Host bounds, save and restart again. **Restore original limits** rolls back the entire managed override.

### What changes with each firmware control?

- **TGP floor**, **TGP boot default** and **TGP ceiling** define the minimum, startup target and maximum board power target. On supported laptops, **Notebook base TGP** is a separate firmware value.
- **NVVDD power threshold** applies to the core rail. For a verified paired policy, a request above its stored maximum also raises that ceiling after confirmation. This can damage the voltage regulator even below the board power limit. Leave it at stock unless you understand the hardware risk. The **Row 16** label identifies a specific supported board layout. **PCIe slot power** applies to the slot’s 12 V input. Each control has its own limit.
- **NVVDD PWM offset** and **MSVDD PWM offset**, where available, are experimental voltage calibration controls. They appear only on supported RTX 50 firmware with a recognized regulator and a verified original calibration. xOCD updates a matching companion entry together with its primary. The displayed range follows the regulator grid and can include values that permanently damage the GPU. They affect the selected rail across power states, including idle. A positive offset can raise delivered voltage. A negative offset can cause instability even at idle. The commanded voltage can look unchanged even when the delivered voltage changes. Check the rail’s ADC readings in **Telemetry** after restart. **0 mV** restores the stock calibration for that rail only. Leave these settings at stock if you are learning to tune. If the required rail readings are missing, leave the calibration unchanged.

## Profiles

Save a profile after verifying the applied settings. Profiles belong to the current GPU and VBIOS library. **Load for editing** stages a profile for review. **Preview changes** shows differences. **Apply profile** requests the saved settings. Right-click a numbered slot to assign a profile.

- Under **Settings → Profiles**, use **Export profiles…** for a backup. **Import profiles…** lets you review the destination library before importing.
- For automatic switching, choose **Add app**, select the application and assign a profile. Set **After assigned apps close** as well. The first matching assignment wins. Keep xOCD running or in the tray.
- Under **Settings → General → Startup**, choose a **Startup profile** only after testing it manually. Hold **Shift** while launching xOCD to bypass the startup profile with the default shortcut. Check **Settings → Shortcuts** if you changed it.

### Importing 1.4.25 profiles

1. Select the destination GPU and wait for its name and VBIOS to appear. Open **Settings → Profiles → Import profiles…**.
2. Enter `%LOCALAPPDATA%\synVolt\Profiles` in the file picker’s address bar. Choose the original profile JSON files, such as `Gaming.json`. The `.hardware-scoped-v1` file in the newer xOCD folder is a migration marker. It contains no profile values.
3. Select the names to import and confirm the destination GPU and VBIOS. Review any overwrite prompt. Importing leaves the original files in place and does not apply settings.
4. Use **Load for editing** and **Preview changes**. Older standalone profiles can restore offsets and fixed fan settings. The 1.4.25 format did not record the GPU identity or individual V/F points. Recreate missing points manually and review any high-risk controls before applying.

### Older core curves

If a profile repeats the negative core offset across all points, some idle frequencies may fall below zero. For the recognized 127-point legacy layout, xOCD keeps those idle points at their live values and rechecks them after applying the core offset. A saved high-frequency plateau is retained. If the old file lacks the plateau, recreate it in **V/F Curve**, verify under load, and save a new copy before enabling it at sign-in.

### Starting with Windows

Keep **xOCD.exe** in a permanent folder and open it there. In **Settings → General → Startup**, enable **Start with Windows** and check **Startup delay (seconds)**. At the next sign-in, wait for that delay, then check the tray if **Start minimized to tray** is on. **Apply startup profile, then exit** closes the app after a successful apply.

If it still fails, open xOCD manually and check the startup status. Current builds use a scheduled task for elevated startup. An old entry in Task Manager alone cannot confirm that the scheduled task is working. If you moved the EXE, launch it from the new location so xOCD can check the saved registration.

### Shortcuts

Open **Settings → Shortcuts** to assign **Toggle Boost lock**. It starts unassigned. Use a modifier with the key and check for conflicts with profiles, games and other apps. The shortcut acts on the selected GPU. Check the Boost state before starting a test and release the lock when you finish. A locked clock can affect idle power.

## Per-pin monitoring

The per-pin display requires a compatible source of current readings. The GPU model alone cannot establish support.

| Detected source | How xOCD reads it |
| --- | --- |
| Onboard IT8915FN | Reads pin current on the GPU. Uses GPU Input 0 voltage when available, otherwise the onboard pin voltage. |
| WireView Pro II | Uses the external monitor’s readings over USB or via HWiNFO shared memory when available. |
| MSI MPG Ai1300TS or Ai1600TS | Reads current at the PSU. You can associate a physical cable with a supported GPU voltage reading. |

For a supported MSI PSU, open **Settings → General → Pin monitoring**. Check which PSU connector actually feeds the selected GPU. Choose **C1 voltage source** or **C2 voltage source** for that cable, then select the corresponding GPU input. Leave **PSU voltage** selected if the cable mapping is uncertain.

On matching RTX 5090 and Ai1600TS systems, **Monitor 218 (GPU)** may appear for **C2**. The displayed watts are an estimate using channel 2 voltage and the PSU’s C2 pin current. The physical location of that voltage sensor is unverified. If the assigned reading disappears, dependent watts can be unavailable until it returns or you select **PSU voltage** again.

**Per-pin current warning** lets you enable a warning threshold in amps, an on-screen warning and a sound. Collapsing the per-pin display leaves monitoring and warnings active.

## Overseer

Open **Overseer** to see which processes are using GPU memory or GPU time. Choose a GPU, then try **Sort: VRAM** or **Sort: GPU**. Select a process to inspect its readings or double-click for the full inspector. Use **Explain** for attribution details. **Unattributed** means the monitor could not assign that portion of device usage to a process.

For an intermittent issue, choose **More → Start recording**, reproduce it, then choose **More → Stop recording**. Use **Open recorded replay…** to review the run and **Return to live monitoring** afterward. To compare two moments, export two JSON snapshots and choose **Compare saved snapshots…**. Check process details for personal information before sharing a recording.

## Display and phone controls

- **On-screen display.** Under **Settings → General**, turn on **Enable OSD** and open **OSD Editor** to choose readings and position them. Choose **Save changes**. The overlay follows the focused game. The default shortcuts are **Ctrl+Shift+F10** for the OSD and **Ctrl+Shift+F9** for the in-game dashboard.
- **Phone Control.** Connect your phone and PC to the same trusted local network. Open **Settings → General → Phone Control**, choose **Enable phone control**, scan the QR code and enter the pairing code. Approve the request on the PC. Keep xOCD running. For a lost or replaced phone, right-click it under **Paired phones** and choose **Forget this phone**.
- **Preferences.** General settings save automatically. Check the save status. Use **When closing xOCD** to choose tray or exit behavior. The **Show What’s New after updates** switch is under **Startup**.

## Troubleshooting

Before removing the app, disable any startup profile, return software-controlled fans to automatic control and verify any Direct BIOS restoration you intend to keep. Exit any active workload first. Use **Uninstall xOCD** in Settings to review the cleanup options.


| Symptom | First check |
| --- | --- |
| A control is missing | Check **Ctrl+K → GPU compatibility** and the dashboard’s **Hidden controls**. For firmware rows, use **XOC Limits → Status details**. |
| Readings show dashes | Check **Pause live telemetry**, **Pause in background**, the search field, **Favorites** and **Hidden**. Resume polling and wait for a fresh sample. |
| The GPU goes offline | Wait for reconnection. Press **F5** to refresh controls. Verify the selected GPU and review retained edits before applying anything. |
| The driver resets or the screen goes black after a change | Stop the test. After recovery, bypass any startup profile and inspect the active settings. If xOCD says restoration could not be verified, follow its restart prompt before further tuning. |
| Overseer stops updating | Check for **PAUSED** or **REPLAY** first. For a monitoring error, try **More → Restart monitoring engine**. |

To stop automatic error files, open **Settings → General → Diagnostics** and turn off **Automatic error reports**. This keeps errors visible and leaves existing reports, recovery records and manual reports available. The **Change folder** button controls the destination. Choosing a folder checks that Windows can write to it.

For a short support message, open **Ctrl+K → Support summary → Copy summary**. For detailed diagnostics, choose **Settings → General → Diagnostics → Debug Report** while the affected GPU is selected. Include the action that triggered the issue and the displayed message. Review the report for identifiers and local paths before sharing it.
