# Yakuake — Wayland multi-monitor resizing fix

This repository contains a modified version of [Yakuake](https://apps.kde.org/yakuake), KDE's drop-down terminal emulator based on Konsole technology. It addresses a window-sizing issue when opening the terminal on different monitors in a KDE Plasma Wayland session.

This is a proposed follow-up for review, not a fully regression-tested or upstream-approved fix, and not an official KDE release. The issue is tracked in [KDE bug 485069](https://bugs.kde.org/show_bug.cgi?id=485069), with the author's reports in [comment 13](https://bugs.kde.org/show_bug.cgi?id=485069#c13) and [comment 14](https://bugs.kde.org/show_bug.cgi?id=485069#c14).

## The problem

When using two monitors with different display configurations, hiding Yakuake on one screen and opening it on the other can leave the terminal with incorrect dimensions. Instead of adapting to the target screen, the window can retain dimensions from the previous screen and appear clipped or incorrectly sized.

On Wayland, two timing issues can contribute to this behavior:

- Plasma's available screen geometry is requested asynchronously over D-Bus. Opening the window before that reply arrives can use outdated geometry.
- The initial Wayland configure event can restore the size from the previous time the window was shown, overriding geometry requested while it was hidden.

## What this fix changes

The changes are limited to `app/mainwindow.cpp` and `app/mainwindow.h`:

- **Wait for the target screen's available geometry before opening.** Yakuake requests the available screen rectangle from Plasma and opens only after the request completes.
- **Handle screen changes during the request.** If the selected output changes while the request is pending, Yakuake requests geometry for the newly selected output instead.
- **Allow cancellation of a pending opening.** A second toggle cancels an opening that is still waiting for Plasma.
- **Reapply geometry once the window is exposed.** This corrects geometry overridden by the initial Wayland configure event without repeatedly overriding subsequent user resizes.

The asynchronous geometry request, pending-toggle cancellation, and stale-response handling come from [MR !166](https://invent.kde.org/utilities/yakuake/-/merge_requests/166) by **Florian Savouré (posix)**. Waiting for the geometry reply alone was insufficient on the reported system. This repository adds the one-shot Expose handling on top of that work, developed with AI coding assistance and validated through local manual testing.

The additional handling installs a QWindow event filter before showing, arms a per-opening flag, and clears that flag before reapplying geometry on the first Expose for which the window is exposed and visible. The flag is also cleared before hiding. It introduces no fixed-delay timer, periodic polling, global KWin rule, or synchronous D-Bus call, and does not intentionally override later manual resizes.

These changes target the Wayland opening path; the existing X11 opening path is retained, but has not been regression-tested.

## Environment

The original report and test environment used the Yakuake 26.08 series:

- **Operating system:** CachyOS Linux, Wayland session.
- **Installed Yakuake:** 26.08.2.
- **Plasma and KWin:** 6.8.0.
- **Qt:** 6.12.0.

The same fix is also included in the newer Yakuake 27.03.70 x86_64 Arch Linux package linked below. The package version identifies the newer build; it does not change the version used for the original report. Test builds for the fix used upstream master at `0e5cad14994ef315b0c030fb88fc64583ae13074`, first with MR !166, then with the additional Expose handling.

| Output | Geometry (x, y, width, height) | Scale | Available area |
| --- | --- | --- | --- |
| Laptop `eDP-1` | `(0, 0, 1920, 1200)` | 1 | `1920 × 1200` |
| External `HDMI-A-1` | `(1920, 0, 2560, 1080)` | 1 | `2560 × 1032` (panel excluded) |

Yakuake used 100% window width and automatic output selection. No KWin rule forced its size. This reproducer uses different output dimensions, not mixed scaling.

## Verification

The instrumented follow-up build adapted successfully in both directions in the author's manual test. With window height set to 77%, window and content geometry on `eDP-1` were `1920 × 924`; window geometry on `HDMI-A-1` was `2560 × 794`. The visible result was confirmed.

The cleaned build, with diagnostic logging removed and the same fix retained, compiled successfully and was installed locally for subsequent use. At the time of the report, that cleaned executable had **not yet been runtime-tested**.

Pending regression checks include fullscreen, manual resizing, rapid F12 toggling, fixed-output selection, output hotplug, unavailable Plasma D-Bus service, and X11. Long-term compatibility across Qt/Plasma updates has not been established.

To check the affected behavior:

1. Start a KDE Plasma Wayland session with two monitors using different display configurations.
2. Configure Yakuake to open on the screen you want to test (for example, the screen containing the mouse pointer).
3. Open Yakuake on the first monitor, then hide it.
4. Switch to the other monitor and open Yakuake again.
5. Repeat in both directions. The terminal should adapt to the target screen according to its configured width, height, and position, rather than retaining the previous screen's dimensions.

Without the follow-up, the window moved to the correct output but retained the previous output's dimensions. Resizing with Alt+Shift+Up/Down immediately corrected them.

### Measurements and event sequence

When reopening on the laptop after the external output:

| Configured height | QWidget geometry | QWidget childrenRect | Expected geometry |
| --- | --- | --- | --- |
| 57% | `(0,0,2560,588)` | `(0,0,2560,684)` | `(0,0,1920,684)` |
| 77%, with MR !166 | `(0,0,2560,794)` | `(0,0,2560,924)` | `(0,0,1920,924)` |

Here, `794` is the truncated result of `1032 × 77 / 100`, using the previous output's available height.

Temporary logging with MR !166 captured:

```text
availableScreenRect reply: eDP-1 -> QRect(0,0 1920x1200)
setGeometry requested and applied: QRect(0,0 1920x924)
Resize, spontaneous=false: QRect(0,0 1920x924)
Show: QRect(0,0 1920x924)
Resize, spontaneous=true: QRect(0,0 2560x794)
```

The correct geometry was applied before Show, but a later spontaneous resize restored the previous dimensions. This is consistent with the initial Wayland configure overriding geometry requested while hidden; the trace alone does not establish whether Qt or KWin is ultimately responsible. With the follow-up, logs showed the stale resize followed by the first Expose and successful geometry reapplication.

The source changes in this repository contain no diagnostic logging. A more appropriate Qt/KWin-level fix may replace this approach if maintainers identify the underlying cause.

## Build

### Requirements

This source tree uses Qt 6 and KDE Frameworks 6. You need:

- A C++20 compiler and CMake 3.16 or newer.
- Qt 6.5 or newer and the required development modules, including Widgets, SVG, and Wayland Client.
- KDE Frameworks 6.3 or newer and Extra CMake Modules (ECM).
- Plasma Wayland Protocols and KWayland development packages.
- XCB development libraries for the default build with X11 integration enabled.
- The Konsole terminal component available at runtime.

Package names vary by distribution. See `CMakeLists.txt` for the full dependency list; CMake will report missing development packages.

### Compile

From the repository root:

```sh
cmake -S . -B build -DCMAKE_INSTALL_PREFIX=/usr/local
cmake --build build --parallel
```

To build without X11 integration, add `-DWITH_X11=OFF` to the configure command.

### Test without installing

Save any active terminal sessions and quit the currently running Yakuake instance: Yakuake is a single-instance application. Then run:

```sh
./build/bin/yakuake
```

Installing over the distribution package is not necessary for testing.

### Optional installation

Save terminal work and exit any running Yakuake instance before installing and launching this build.

```sh
sudo cmake --install build
/usr/local/bin/yakuake
```

The explicit executable path helps avoid accidentally launching the distribution-provided binary. If you choose a different installation prefix, adjust the path accordingly. Depending on your desktop's search paths, your launcher or autostart entry may still select the distribution version.

The default prefix above keeps the installation outside the distribution's usual `/usr` prefix, but it still installs desktop integration files. Review the installation before deploying it on your main system.

To uninstall, keep the build directory and run:

```sh
sudo cmake --build build --target uninstall
```

## Package

A prebuilt Arch Linux package for x86_64 is available at [`packages/yakuake-27.03.70-1.1-x86_64.pkg.tar.zst`](packages/yakuake-27.03.70-1.1-x86_64.pkg.tar.zst). It is based on Yakuake 27.03.70 and includes the Wayland multi-monitor geometry fix documented above. This is an unofficial local build, not an official KDE or distribution package. Review the package and its dependencies before installing it.

SHA-256: `96b359ef96f9d2d2e4650cb72bba29ffcfd7e33d498237a8940050f747223c46`

## Upstream and bug reporting

- [Yakuake website](https://apps.kde.org/yakuake)
- [Upstream source code](https://invent.kde.org/utilities/yakuake)
- [Related KDE bug: 485069](https://bugs.kde.org/show_bug.cgi?id=485069)
  - [Author's comment 13](https://bugs.kde.org/show_bug.cgi?id=485069#c13)
  - [Author's comment 14](https://bugs.kde.org/show_bug.cgi?id=485069#c14)
- [KDE bug tracker](https://bugs.kde.org/)

This repository documents a focused fix for the multi-monitor resizing problem. For general Yakuake development and releases, refer to the upstream project.

## Credits and license

Yakuake is a KDE application maintained by Eike Hein and the Yakuake contributors. See `AUTHORS` and the source files for attribution.

Yakuake is released under GPL v2, GPL v3, or any later version accepted by the membership of KDE e.V. See `LICENSES/` and the individual source-file notices for the applicable license terms.
