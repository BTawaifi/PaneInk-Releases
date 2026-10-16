<p align="center">
  <img src="assets/PaneInk.png" alt="PaneInk icon" width="144">
</p>

<h1 align="center">PaneInk</h1>

<p align="center"><strong>Draw over anything on Windows, Linux, macOS, and Android.</strong></p>

<p align="center">
  <a href="../../releases/latest"><img alt="Download latest release" src="https://img.shields.io/badge/Download-Latest_release-22c55e?style=for-the-badge"></a>
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10_%7C_11-0078d4?style=for-the-badge&logo=windows11">
  <img alt="Linux" src="https://img.shields.io/badge/Linux-x64_%7C_ARM64-fcc624?style=for-the-badge&logo=linux&logoColor=000">
  <img alt="macOS" src="https://img.shields.io/badge/macOS-Intel_%7C_Apple_Silicon-000000?style=for-the-badge&logo=apple">
  <img alt="Android" src="https://img.shields.io/badge/Android-16%2B-3ddc84?style=for-the-badge&logo=android&logoColor=fff">
  <img alt="MIT License" src="https://img.shields.io/badge/License-MIT-64748b?style=for-the-badge">
</p>

PaneInk is a lightweight annotation overlay for quick explanations, presentations, lessons, reviews, demos, and visual thinking. Desktop builds let you toggle the overlay on, draw over other applications, then return control to the desktop without deleting your ink. Android provides the same core idea through a floating draw-over-other-apps overlay.

<p align="center">
  <a href="assets/PaneInk-demo.mp4"><img src="assets/PaneInk-demo.gif" alt="PaneInk demo: annotating a slide with pen, highlighter, arrow, text, badges and redaction" width="800"></a>
  <br><sub>Desktop walkthrough. Click for the full-quality video.</sub>
</p>

## Downloads

Download [Android v1.1.3](../../releases/tag/v1.1.3) or [desktop v1.1.2](../../releases/tag/v1.1.2). Version 1.1.3 is an Android-only update; the desktop packages remain at v1.1.2.

Current releases include:

| Platform | Architecture | Download | Runtime included |
| --- | --- | --- | --- |
| Windows | x64 | `PaneInk-<version>-win-x64-setup.exe` | Yes |
| Windows | x64 | `PaneInk-<version>-win-x64.zip` | Yes |
| Linux | x64 | `PaneInk-<version>-linux-x64.tar.gz` | Yes |
| Linux | ARM64 | `PaneInk-<version>-linux-arm64.tar.gz` | Yes |
| macOS | Apple Silicon | `PaneInk-<version>-osx-arm64.tar.gz` | Yes |
| macOS | Intel | `PaneInk-<version>-osx-x64.tar.gz` | Yes |
| Android | Android 16 / API 36+ | `PaneInk-<version>-android.apk` | N/A |

Every artifact also has a matching `.sha256` checksum file.

## Windows

### Installer

Run:

```text
PaneInk-<version>-win-x64-setup.exe
```

The installer:

- installs per-user without requiring administrator rights;
- installs into `%LOCALAPPDATA%\Programs\PaneInk`;
- creates a Start Menu entry;
- can start PaneInk automatically at sign-in;
- registers PaneInk in **Apps & features** for uninstalling.

### Portable

Extract:

```text
PaneInk-<version>-win-x64.zip
```

Then run `PaneInk.exe`.

No separate .NET runtime is required.

> Windows builds are currently unsigned. SmartScreen may ask you to confirm the first launch.

## Linux

Choose the archive matching your CPU:

```text
PaneInk-<version>-linux-x64.tar.gz
PaneInk-<version>-linux-arm64.tar.gz
```

Extract it, then run:

```bash
./PaneInk
```

The packaged application is self-contained; a system-wide .NET runtime is not required.

PaneInk currently targets Linux desktops using X11/XWayland for global-hotkey and overlay behavior.

For screenshots and clipboard integration, PaneInk can use common desktop helpers when available:

- `grim`
- `maim`
- ImageMagick `import`
- `wl-copy`
- `xclip`

The archive also includes `set-autostart.sh` for per-user autostart.

## macOS

Choose the build matching your Mac:

- **Apple Silicon (M1/M2/M3/M4 and newer ARM Macs):** `PaneInk-<version>-osx-arm64.tar.gz`
- **Intel Mac:** `PaneInk-<version>-osx-x64.tar.gz`

Extract the archive and launch `PaneInk.app`.

The package is self-contained and does not require a separate .NET installation.

macOS screen capture uses the system `screencapture` utility and may require **Screen Recording** permission.

The archive includes a `set-autostart.sh` helper that configures a per-user LaunchAgent.

> macOS builds are currently not code-signed or notarized, so Gatekeeper may require manual approval for downloaded builds.

## Android

Download:

```text
PaneInk-<version>-android.apk
```

Requirements:

- Android 16 or newer
- API level 36+

Install the APK by sideloading it, then:

1. Open PaneInk.
2. Tap **Grant overlay access**.
3. Enable **Draw over other apps** for PaneInk.
4. Return to PaneInk.
5. Tap **Start PaneInk**.

The floating PaneInk button and persistent notification control the overlay. Tapping the floating button arms or disarms drawing without requiring you to leave the app underneath.

For optional two-finger scrolling, tap **Enable two-finger scrolling** in PaneInk, then enable **PaneInk two-finger scrolling** under Android Accessibility settings (under **Installed apps** on Samsung). Swipe vertically with two fingers, then lift both to replay the scroll in the app underneath. Scrolling starts after release. The service can perform gestures but does not read screen content. Disable it in Accessibility settings to remove the capability.

During replay, the toolbar or floating button stays visible but briefly becomes translucent and non-touchable, then returns to its original state. Existing ink stays at its screen position. Some apps reject touches through overlays; disarm PaneInk to interact with those apps normally. An earlier tap-after-interruption test intermittently failed, although later device runs passed; interruption recovery is not guaranteed across devices and apps.

Version 1.1.3 also adds clearer enabled-state feedback and spacing for the scrolling setup button, and thinner outlines across the setup, toolbar and floating-button icons.

The Android package is development-signed for sideloading and is **not** a Google Play release. An APK signed with a different key cannot update an existing installation in place.

## Features

### Desktop

- Pressure-sensitive vector ink with configurable smoothing and width.
- Pen, highlighter, eraser, line, arrow, rectangle, circle, text, numbered badges, and opaque redaction.
- Undo, redo, clear-all, and draggable floating toolbar controls.
- Toggle the overlay off without deleting annotations.
- Monitor-aware and region screenshots.
- Multi-monitor coordinate handling and display-topology awareness.
- One always-on global shortcut instead of reserving a large system-wide hotkey set.
- Per-user autostart support.
- Self-contained release packages.

Windows additionally provides native arbitrary color selection and bitmap drawing mode. Linux and macOS currently use vector drawing with toolbar color swatches.

### Android

Android uses a dedicated native overlay implementation rather than the desktop UI. It provides a floating control surface designed around drawing over other Android applications while respecting modern Android overlay restrictions.

## Desktop controls

Windows and Linux use `Ctrl+Alt+1`. macOS uses `Control+Option+1`.

| Shortcut | Action |
| --- | --- |
| `Ctrl+Alt+1` / `Control+Option+1` | Toggle the overlay |
| `P` | Pen |
| `H` | Highlighter |
| `E` | Eraser |
| `L` | Line |
| `A` | Arrow |
| `R` | Rectangle |
| `C` | Circle |
| `T` | Text |
| `N` | Numbered badge |
| `K` | Opaque redaction |
| `Ctrl+Z` / `Ctrl+Y` | Undo / redo |
| `Ctrl+S` | Capture displays containing ink |
| `Ctrl+Shift+S` | Capture a selected region |
| `Ctrl+Del` (Windows/Linux), `⌘⌫` (macOS) | Clear all ink |
| `Esc` | Cancel the current action or disarm the overlay |

Tool shortcuts are active only while the overlay has focus. PaneInk keeps only its single overlay-toggle shortcut registered globally.

## Screenshots

Desktop screenshots are saved as timestamped PNG files under the user's `Pictures/PaneInk` folder.

- Windows uses native capture APIs.
- Linux uses `grim`, `maim`, or ImageMagick `import`, depending on what is available.
- macOS uses the built-in `screencapture` utility.

Clipboard image copy is native on Windows and best-effort through platform helpers on Linux/macOS.

## Start automatically

### Windows portable build

From the extracted folder:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\set-autostart.ps1 -Add
```

Remove it with:

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\set-autostart.ps1 -Remove
```

### Linux

```bash
./set-autostart.sh --add
./set-autostart.sh --remove
```

### macOS

```bash
./set-autostart.sh --add
./set-autostart.sh --remove
```

## Verify your download

Every published artifact has a matching `.sha256` file.

### Windows PowerShell

```powershell
Get-FileHash .\PaneInk-* -Algorithm SHA256
```

### Linux

```bash
sha256sum PaneInk-*
```

### macOS

```bash
shasum -a 256 PaneInk-*
```

Compare the calculated value with the corresponding downloaded `.sha256` file.

## Requirements

| Platform | Minimum / target |
| --- | --- |
| Windows | Windows 10 or Windows 11, x64 |
| Linux | x64 or ARM64 Linux desktop using X11/XWayland |
| macOS | macOS 12+, Intel or Apple Silicon |
| Android | Android 16 / API 36+ |

Released desktop packages are self-contained; users do not need to install .NET separately.

## License

PaneInk is licensed under the MIT License. The license is included in the release packages. Application source is maintained separately.
