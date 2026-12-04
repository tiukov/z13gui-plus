<div align="center">

<img src="assets/logo.svg" width="440" alt="Z13GUI+">

</div>

# Z13GUI+ — ROG Flow Z13 control panel for Linux

<div align="center">

[![Release](https://img.shields.io/github/v/release/aic0d3r/z13gui-plus)](https://github.com/aic0d3r/z13gui-plus/releases)
[![AUR](https://img.shields.io/aur/version/z13gui-plus-bin)](https://aur.archlinux.org/packages/z13gui-plus-bin)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](LICENSE)

[Install](#install) •
[Quick Start](#quick-start) •
[Darker screen](#darker-screen) •
[Compatibility](#compatibility) •
[Docs](#documentation)

</div>

An Armoury Crate-style control drawer for the **2025 ASUS ROG Flow Z13** (Strix Halo) on Linux. Open it with the Armoury Crate button (or `Meta+Z` on KDE) over KDE Plasma, other layer-shell Wayland desktops, or Steam Gaming Mode, and navigate with touch, keyboard, or gamepad.

Tune TDP, fan curves, CPU undervolt, and AC/battery presets from one overlay. You can also control keyboard and lightbar RGB, switch between 60 Hz and 180 Hz, cap battery charge, and watch live CPU/GPU/NPU/fan telemetry. Because cards adapt to the hardware `z13ctl-plus` detects, other AMD Strix Halo machines have experimental support and GNOME runs an untested beta overlay (see [Compatibility](#compatibility)).

<p align="center">
  <img src="assets/z13gui-plus.avif" width="380" alt="Z13GUI+ control drawer for the ASUS ROG Flow Z13 on Linux">
</p>

> [!TIP]
> **Running Z13GUI+ on your Z13?** Give this repo a ⭐ [star on GitHub](https://github.com/aic0d3r/z13gui-plus) so other Z13 and Strix Halo Linux users can find it.

## Install

Z13GUI+ requires the [`z13ctl-plus`](https://github.com/aic0d3r/z13ctl-plus) daemon, which the distro packages pull in as a dependency.

```sh
# Arch Linux (AUR)
yay -S z13gui-plus-bin

# Debian / Ubuntu
sudo apt install ./z13gui-plus_*.deb

# Fedora / RHEL
sudo dnf install ./z13gui-plus_*.rpm

# Manual (release tarball)
wget https://github.com/aic0d3r/z13gui-plus/releases/download/v2.9.0/z13gui-plus_2.9.0_linux_amd64.tar.gz
tar xzf z13gui-plus_2.9.0_linux_amd64.tar.gz
sudo install -Dm755 z13gui-plus /usr/local/bin/z13gui-plus
```

Grab `.deb`, `.rpm`, and tarball archives from [Releases](https://github.com/aic0d3r/z13gui-plus/releases). Packages leave the user service disabled; check the [Installation guide](https://aic0d3r.github.io/z13gui-plus/installation/) for runtime dependencies, source builds, and Steam Gaming Mode gamepad blocking.

## Quick Start

Enable the daemon and drawer services for your user session:

```sh
systemctl --user enable --now z13ctl-plus.socket z13ctl-plus.service z13gui-plus.service
```

Press the **Armoury Crate button** (or **Meta+Z** on KDE) to open the drawer. Press it again, hit `Esc`, or click outside to close.

## Darker screen

The Z13 panel stays bright even at 0% backlight. Install [z13-backlight-quirk](https://github.com/aic0d3r/z13-backlight-quirk) (a DKMS kernel quirk that lowers the hardware minimum) and reboot:

```sh
yay -S z13-backlight-quirk-dkms
```

Without that quirk, **Settings > Display > Dim** darkens the screen in software on KDE.

## Compatibility

Z13GUI+ is part of a three-repo Z13 stack:

| Repo | Role | Status |
|---|---|---|
| [`z13ctl-plus`](https://github.com/aic0d3r/z13ctl-plus) | Hardware daemon and CLI | `Required` |
| **Z13GUI+** | Touch and gamepad overlay drawer | `This repo` |
| [`z13-tablet-kit`](https://github.com/aic0d3r/z13-tablet-kit) | Posture detection and touch gestures | `Optional` |

Supported hardware and desktops:

| Target | Status | Notes |
|---|---|---|
| 2025 ASUS ROG Flow Z13 (`GZ302`) | `Supported` | All controls |
| Other AMD Strix Halo machines | `Experimental` | Missing hardware cards auto-hide |
| KDE Plasma / layer-shell Wayland | `Supported` | Edge-anchored slide drawer |
| Steam Gaming Mode (gamescope) | `Supported` | X11 overlay with gamepad focus |
| GNOME (Mutter) | `Beta` | Untested overlay window |

Z13GUI+ forks [`dahui/z13gui`](https://github.com/dahui/z13gui) under its own `z13gui-plus` namespace, so you can keep both installed side by side without conflicts. Because Mutter lacks `zwlr_layer_shell_v1`, GNOME falls back to an untested beta window overlay (no click-outside backdrop or above-fullscreen layering). Report GNOME results in an [issue](https://github.com/aic0d3r/z13gui-plus/issues) or read [Overview & compatibility](https://aic0d3r.github.io/z13gui-plus/overview/) for details.

## Documentation

Read the full guides at **[aic0d3r.github.io/z13gui-plus](https://aic0d3r.github.io/z13gui-plus)**:
[Overview & compatibility](https://aic0d3r.github.io/z13gui-plus/overview/) ·
[Installation](https://aic0d3r.github.io/z13gui-plus/installation/) ·
[Quick Start](https://aic0d3r.github.io/z13gui-plus/getting-started/) ·
[Configuration](https://aic0d3r.github.io/z13gui-plus/configuration/) ·
[Theming](https://aic0d3r.github.io/z13gui-plus/theming/) ·
[Changelog](https://aic0d3r.github.io/z13gui-plus/changelog/)

## License

[Apache 2.0](LICENSE) · If Z13GUI+ helps on your Z13, [star the repo](https://github.com/aic0d3r/z13gui-plus) or [sponsor on GitHub](https://github.com/sponsors/aic0d3r).
