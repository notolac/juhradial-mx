<div align="center">

# juhradial-mx

**JuhRadial MX · unofficial fork for Omarchy 4 · Logitech MX Master control on Linux**

This repo **is** notolac's unofficial GPL-3.0 fork of JuhRadial MX, the project created by JuhLabs (Julian Hermstad and contributors), packaged for Omarchy 4 and kept for learning. It **is not** JuhLabs, not the official project, and not Logi Options+.

[![Rust](https://img.shields.io/badge/Rust-daemon-000000?logo=rust&logoColor=white)](daemon/Cargo.toml)
[![Python](https://img.shields.io/badge/Python-overlay_%26_settings-3776AB?logo=python&logoColor=white)](overlay/juhradial-overlay.py)
<br/>
[![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-CI_%C2%B7_CodeQL_%C2%B7_docs-2088FF?logo=githubactions&logoColor=white)](.github/workflows)
<br/>
[![Upstream: JuhLabs/juhradial-mx](https://img.shields.io/badge/upstream-JuhLabs%2Fjuhradial--mx-0A7-9.svg)](https://github.com/JuhLabs/juhradial-mx)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue.svg)](LICENSE)
[![Docs in this fork](https://img.shields.io/badge/docs-docs%2F%20in%20this%20fork-4FEFC9.svg)](docs/index.md)
[![Fork CI](https://github.com/notolac/juhradial-mx/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/notolac/juhradial-mx/actions/workflows/ci.yml)

</div>

---

## Table of contents

- [Overview](#overview)
- [Compatibility](#compatibility)
- [Architecture](#architecture)
- [External integrations](#external-integrations)
- [JuhFlow](#juhflow)
- [Build & local development](#build--local-development)
- [Testing](#testing)
- [Code quality](#code-quality)
- [CI/CD](#cicd)
- [Deployment & rollback](#deployment--rollback)
- [Uninstall](#uninstall)
- [Observability](#observability)
- [Configuration](#configuration)
- [Security & data handling](#security--data-handling)
- [Operations & runbooks](#operations--runbooks)
- [Repository layout](#repository-layout)
- [Contributing & conventions](#contributing--conventions)
- [Glossary](#glossary)
- [Ownership & support](#ownership--support)
- [Trademark notice](#trademark-notice)

---

## Overview

<div align="center">
  <img src="assets/juhradial-mx.svg" width="128" alt="JuhRadial MX logo">
</div>

> [!IMPORTANT]
> **Fork no oficial / unofficial fork.** Este repositorio es el fork personal de [notolac](https://github.com/notolac/juhradial-mx) para **Omarchy 4** y aprendizaje. **No es JuhLabs.** No es Logi Options+. Crédito total y permanente al proyecto original **JuhRadial MX** de [JuhLabs](https://github.com/JuhLabs/juhradial-mx) (Julian Hermstad y contribuidores), licencia [GPL-3.0](LICENSE). Atribución: [NOTICE](NOTICE).

<div align="center">
  <img src="assets/github/readme-header.png" width="100%" alt="JuhRadial MX (upstream artwork)">
</div>

<div align="center">
  <p><strong>Open-source Linux control for Logitech MX Master mice</strong> — código de <a href="https://github.com/JuhLabs/juhradial-mx">JuhLabs/juhradial-mx</a>, empaquetado aquí para Omarchy.</p>
  <p>Radial actions, button remapping, per-app profiles, MX Master 4 haptics, Easy-Switch, and cross-computer control on Wayland and X11.</p>
</div>

JuhRadial MX combines a Rust HID++ daemon, PyQt6 radial overlay, and GTK4/libadwaita settings app. MX Master 4 exposes the full feature set, including actuator haptics; MX Master 3S and 3 use their available HID++ controls, while most mice with extra buttons can use generic evdev remapping.

This fork adds Omarchy 4 / Hyprland 0.56 packaging and window-rule integration on top of the upstream code. It runs in the user's Linux desktop session.

| Module | Role | Runs in CI |
|---|---|---|
| [`daemon/`](daemon/) | Rust HID++, evdev, D-Bus, device-state, and cursor-detection service | Build, `cargo test`, CodeQL, `cargo audit` |
| [`overlay/`](overlay/) | PyQt6 radial menu, GTK4/libadwaita settings, and Linux JuhFlow engine | CodeQL (Python) and a file-exists check |
| [`gnome-extension/`](gnome-extension/) | GNOME Wayland cursor-position helper | No |
| [`juhflow/`](juhflow/README.md) | Swift and Python macOS companion | CodeQL (Python) only |
| [`packaging/`](packaging/) | Desktop integration, systemd, udev, Nix, and distro manifests | No |
| [`install.sh`](install.sh) | Local installer for distros and Omarchy | No |
| [`docs/`](docs/index.md) | MkDocs user and contributor docs | `mkdocs build` |

| | |
|---|---|
| **Language / build** | Rust 2021 with Cargo (`juhradiald` 0.4.4, [`daemon/Cargo.toml`](daemon/Cargo.toml)); Python with distro PyQt6, GTK4, libadwaita and PyGObject; [`Makefile`](Makefile) wraps the daemon build |
| **Storage** | JSON files under `~/.config/juhradial/` (`config.json`, `profiles.json`, `macros/`) |
| **Runtime** | Linux user session: systemd user unit `juhradialmx-daemon.service` plus the overlay launcher; Wayland or X11 |
| **Owner** | notolac (this fork) · original work by JuhLabs |

### Capabilities

| Capability | What it provides |
|---|---|
| **Radial menu** | Configurable eight-segment overlay with hold-and-drag or tap-to-open interaction, animations, and 3D themes. |
| **Button remapping and macros** | Map controls to shortcuts, delays, typed text, repeating loops, system actions, or evdev-backed Gaming Mode. |
| **MX Master 4 haptics** | Tune actuator feedback per event on MX Master 4 hardware: menu open, ring and submenu hover, selections, and application switches. |
| **Pointer and scroll control** | Adjust 400 to 8000 DPI presets, sensitivity, SmartShift, high-resolution scrolling, and scroll speed. |
| **Thumb wheel** | Bind the side wheel to volume, zoom, horizontal scrolling, or off, with direction and speed controls. |
| **Per-app profiles** | Switch pointer and wheel behavior by app, with native focus tracking on KDE, Hyprland, and X11 and XWayland tracking elsewhere. |
| **Easy-Switch and device state** | Switch among three paired hosts and monitor battery, charging, DPI, ratchet state, and active host across Bolt, Unifying, and Bluetooth. |
| **Settings dashboard** | Search and edit buttons, macros, haptics, pointer behavior, themes, profiles, Easy-Switch, and JuhFlow. |
| **Quick-access actions** | Open services, files, notes, desktop actions, custom commands, and any installed application (picked from a searchable list, with its real icon) from the wheel. |
| **Desktop integration** | Wayland-first support across major compositors plus X11, with XWayland used for overlay placement on Wayland. |

Guías de este fork: [docs/index.md](docs/index.md). Wiki oficial del upstream: [juhlabs.github.io/juhradial-mx](https://juhlabs.github.io/juhradial-mx/) (JuhLabs, no este repo).

### Real interface captures

<!-- DEMO GIF: record a short 3-5s clip of the radial menu (hold the gesture button,
     drag to a slice, release), save it as assets/github/demo.gif, and uncomment:
<div align="center">
  <img src="assets/github/demo.gif" width="80%" alt="JuhRadial MX radial menu in action">
  <br><em>Hold the gesture button, drag to a slice, release.</em>
</div>
-->

<div align="center">
  <img src="assets/github/shot-settings.png" width="760" alt="JuhRadial MX live settings dashboard">
  <br><sub>Live settings dashboard with device state, button assignments, and application profiles</sub>
</div>

<br>

<div align="center">
  <img src="assets/github/shot-pointer-scroll.png" width="760" alt="JuhRadial MX pointer and scroll controls">
  <br><sub>Pointer sensitivity, acceleration, SmartShift, and scroll controls</sub>
</div>

<br>

<div align="center">
  <table>
    <tr>
      <td align="center">
        <img src="assets/github/shot-wheel.png" width="240" alt="JuhRadial MX radial menu">
        <br><sub>Radial menu</sub>
      </td>
      <td align="center">
        <img src="assets/github/shot-golden-classic.png" width="240" alt="JuhRadial MX Golden Classic wheel theme">
        <br><sub>Golden Classic</sub>
      </td>
      <td align="center">
        <img src="assets/github/shot-neon-scifi.png" width="240" alt="JuhRadial MX Neon Sci-Fi wheel theme">
        <br><sub>Neon Sci-Fi</sub>
      </td>
    </tr>
  </table>
</div>

### What's new

> [!TIP]
> **New:** MX Master 4 haptics now reach beyond the wheel. The actuator gives one pulse whenever the focused application changes (Alt+Tab, the taskbar, or clicking into another app's window; never for windows of the same app), with its own toggle and pattern under **Settings → Haptics → App Switch** so it can be turned off independently of the menu. Hovering between items inside a submenu (Quick Links, AI assistant, app rows) now pulses like the main ring, too. Both built thanks to [@gcarmin](https://github.com/gcarmin) ([#119](https://github.com/JuhLabs/juhradial-mx/pull/119), [#120](https://github.com/JuhLabs/juhradial-mx/pull/120)).

> [!TIP]
> **New:** Radial slices can now launch any installed application. The slice editor's **Pick Application…** button lists your desktop apps the way your app menu would, fills in the launch command, and imports the app's real icon onto the wheel; submenu quick-link rows can point at apps too. Thanks to [@gcarmin](https://github.com/gcarmin), our new co-maintainer, for designing and building this one ([#117](https://github.com/JuhLabs/juhradial-mx/pull/117)).

> [!TIP]
> **New in [v0.4.4](CHANGELOG.md):** SmartShift and hi-res scroll controls now really program the mouse. The daemon spoke the legacy HID++ dialect to the SmartShift Enhanced feature the MX Master 3/3S/4 actually expose, so reads returned a constant and every mode or threshold change silently did nothing, while hi-res toggles were misrouted into the ratchet control ([#106](https://github.com/JuhLabs/juhradial-mx/issues/106), [#107](https://github.com/JuhLabs/juhradial-mx/issues/107)). With v0.4.4 all three wheel modes (SmartShift, permanent ratchet, free-spin) apply on the hardware and round-trip correctly, per-app profile wheel settings work, the Settings wheel and battery readouts populate on open and follow the device live, and the Devices page reports the real connection (Bolt, Unifying, or Bluetooth) instead of guessing ([#108](https://github.com/JuhLabs/juhradial-mx/issues/108)). Thanks to [@FoxQwartz](https://github.com/FoxQwartz) for the hardware-level reports. [Update now](#installation).

---

## Compatibility

### Desktop and compositor support

| Desktop environment | Cursor detection | Overlay support |
|:---|:---|:---:|
| **GNOME** (Ubuntu, Fedora, Pop!_OS) | Shell extension over D-Bus | **Fully supported** |
| **KDE Plasma 6** (Kubuntu, Fedora KDE) | KWin scripting and D-Bus | **Fully supported** |
| **Hyprland** | IPC socket | **Fully supported** |
| **COSMIC** (Fedora, Pop!_OS) | XWayland synchronization | **Fully supported** |
| **Sway / wlroots** | XWayland fallback | Supported |
| **niri** | XWayland through `xwayland-satellite` | Supported |
| **X11** (any desktop) | XQueryPointer with `xdotool` fallback | Supported |

Per-app focus tracking is native on KDE Plasma, Hyprland, and X11. GNOME, COSMIC, Sway, and niri can track XWayland clients, while native Wayland application identification remains compositor-dependent. See [compositor support](docs/compositor-support.md). On Omarchy 4 the overlay rules are Lua: [packaging/omarchy/juhradial-hyprland.lua](packaging/omarchy/juhradial-hyprland.lua).

### Device support

| Device | Support |
|---|---|
| **Logitech MX Master 4** | Primary target. HID++ controls, radial input, button remapping, Easy-Switch, live state, and actuator haptics. |
| **Logitech MX Master 3S** | HID++ controls, radial input, button remapping, Easy-Switch, and live state supported where exposed by the device. |
| **Logitech MX Master 3** | HID++ controls, radial input, button remapping, Easy-Switch, and live state supported where exposed by the device. |
| **Most non-Logitech mice** | Generic evdev mode for extra-button radial input and remapping. |

---

## Architecture

The running system is three user-session processes that share state only through the D-Bus session bus and the config files.

```mermaid
flowchart LR
    User(["User<br/>mouse in hand"])
    Unit{{"systemd user unit<br/>juhradialmx-daemon.service"}}
    Login{{"Autostart entry<br/>juhradial-mx.desktop"}}
    Mouse["Logitech MX Master<br/>Bolt · Unifying · Bluetooth"]
    Daemon["juhradiald<br/>Rust daemon"]
    Overlay["Overlay<br/>PyQt6 radial menu"]
    Settings["Settings app<br/>GTK4 / libadwaita"]
    Comp["Compositor<br/>Hyprland · KWin · GNOME · X11"]
    Uinput["Input injection<br/>/dev/uinput"]
    Peer["JuhFlow peer<br/>macOS or Linux"]
    Config[("~/.config/juhradial<br/>config.json · profiles.json")]

    User --> Mouse
    Unit --> Daemon
    Login --> Overlay
    Mouse -->|"HID++ over hidraw"| Daemon
    Daemon -->|"cursor and focus queries"| Comp
    Daemon -->|"D-Bus MenuRequested"| Overlay
    Daemon -->|"uinput"| Uinput
    Settings -->|"D-Bus ReloadConfig"| Daemon
    Settings -->|"writes"| Config
    Daemon -->|"reads on load and reload"| Config
    Overlay -->|"UDP · X25519 + AES-256-GCM"| Peer
```

The systemd user unit starts `juhradiald`, and the autostart entry starts the overlay at login. The mouse sends diverted button and wheel events to the daemon over hidraw. The daemon asks the compositor for the cursor position and the focused app, then emits `MenuRequested` on `org.kde.juhradialmx`. The overlay draws the wheel at the cursor, and the chosen action is injected through uinput. The Settings app writes `config.json` and calls `ReloadConfig`, so changes apply live. JuhFlow, off by default, talks to a peer over the local network.

See [docs/architecture.md](docs/architecture.md) for the component boundaries and data flow.

---

## External integrations

| Integration | Upstream | Direction | Purpose | Auth |
|---|---|---|---|---|
| `HID++ 2.0` | Logitech mouse via hidraw (Bolt, Unifying, USB, Bluetooth) | ← in · → out | Diverted buttons, haptics, DPI, SmartShift, battery, Easy-Switch | udev rule [`99-juhradialmx.rules`](packaging/udev/99-juhradialmx.rules) and the `input` group |
| `evdev` | Any mouse with extra buttons | ← in | Generic radial input and remapping | `input` group |
| `uinput` / `ydotool` | Kernel `/dev/uinput` | → out | Inject shortcuts, typed text and macros | [`60-ydotool-uinput.rules`](packaging/udev/60-ydotool-uinput.rules) |
| `Compositor` | Hyprland IPC socket, KWin scripting, GNOME extension `org.juhradial.CursorHelper`, X11 | ← in | Cursor position and focused app | User session |
| `D-Bus` | Session bus `org.kde.juhradialmx` | ← in · → out | IPC between daemon, overlay and Settings | User session |
| `JuhFlow` | macOS or Linux peer on the local network | ← in · → out | Cursor and clipboard across computers | X25519 key agreement, peer key files |

- **Optional:** JuhFlow, the GNOME extension and the KDE scripts stay in the repo; the Omarchy installer path does not configure them.
- **Device writes:** the daemon writes only volatile HID++ state, never onboard memory ([`docs/configuration.md`](docs/configuration.md)).

---

## JuhFlow

JuhFlow (upstream) moves the cursor and clipboard between Linux and macOS over the local network. **`juhflow/JuhFlow.dmg` is an upstream binary and is not part of this fork’s Omarchy goal.** Flow stays off by default; do not bind it on the LAN unless you mean to.

<div align="center">
  <a href="https://github.com/JuhLabs/juhradial-mx/raw/master/juhflow/JuhFlow.dmg">
    <img src="https://img.shields.io/badge/Download_JuhFlow-macOS_(.dmg)-000000?style=for-the-badge&logo=apple&logoColor=white" alt="Download JuhFlow for macOS">
  </a>
  <br><br>
  <sub>macOS companion disk image</sub>
</div>

| Area | Status |
|---|---|
| **Linux** | Built in; enable Flow in Settings. |
| **macOS** | Download `JuhFlow.dmg`, then follow the runtime setup in [juhflow/README.md](juhflow/README.md). |
| **Network and security** | Local UDP discovery with X25519 key agreement and AES-256-GCM encrypted control and clipboard payloads. |
| **Windows** | Companion support is planned. |

> [!WARNING]
> The checked-in macOS disk image is not a standalone installer. Its GUI launches `~/Downloads/juhflow/.venv/bin/python3` and `~/Downloads/juhflow/juhflow_app.py` at fixed paths. Place the engine and virtual environment there, or run the Python CLI directly. Runtime dependencies are described in [juhflow/README.md](juhflow/README.md), including `cryptography`, PyObjC, and `blueutil`. Easy-Switch automation also expects the Logi Options+ agent.

> [!IMPORTANT]
> If JuhRadial MX is closed while JuhFlow is connected, restart JuhFlow on macOS and reconnect.

---

## Build & local development

> [!NOTE]
> Requirements: Rust stable and Python 3.10+ ([`CONTRIBUTING.md`](CONTRIBUTING.md)). The installer needs cargo 1.78 or newer and installs rustup when the system cargo is older. Distro packages per family are listed in [`CONTRIBUTING.md`](CONTRIBUTING.md) and [`docs/installation.md`](docs/installation.md).

```bash
git clone https://github.com/notolac/juhradial-mx.git   # clone this fork
cd juhradial-mx/daemon && cargo build --release           # build the daemon only, no system install
```

> [!WARNING]
> `./install.sh` changes the system: it writes `/opt/juhradial-mx`, `/usr/local/bin`, `/usr/share` and udev rules in `/etc`, can add you to the `input` group, and enables a systemd user unit. Updating an existing git install resets `/opt/juhradial-mx` to `origin/master`.

### Installation

**No uses `curl | bash`.** En este fork el camino recomendado es clonar y ejecutar el script local, o los pasos manuales. El instalador pide confirmación por `/dev/tty` y `sudo` solo en los pasos de sistema.

**Omarchy 4 (este host)**

Aún no instales en el sistema hasta que lo pidas explícitamente. Cuando lo hagas:

```bash
git clone https://github.com/notolac/juhradial-mx.git
cd juhradial-mx

# Dependencias (preferido en Omarchy):
omarchy pkg add rust python-pyqt6 qt6-svg python-gobject gtk4 libadwaita \
  gtk4-layer-shell python-cryptography dbus systemd-libs libevdev hidapi \
  ydotool git make base-devel

# Instalador local (usuario normal, no root):
./install.sh
```

Después: pega el snippet Lua de [`packaging/omarchy/juhradial-hyprland.lua`](packaging/omarchy/juhradial-hyprland.lua) al final de `~/.config/hypr/hyprland.lua` (Hyprland 0.56 **no** usa `windowrulev2`). Si te añadieron al grupo `input`, **cierra sesión o reinicia**; `systemctl --user restart` no basta. Guía: [docs/installation.md](docs/installation.md).

### Other installation paths

| Path | Command or source |
|---|---|
| **Build from source (no system install)** | Clone **this fork**, `cd daemon && cargo build --release` |
| **Manual Arch / Omarchy** | [docs/installation.md](docs/installation.md) |
| **Upstream Nix / other distros** | Official project: [JuhLabs/juhradial-mx](https://github.com/JuhLabs/juhradial-mx) |
| **Experimental PKGBUILD** | [packaging/arch/PKGBUILD](packaging/arch/PKGBUILD) — fork metadata, **not** published to AUR |

Upstream also ships RPM and Flatpak starting points. This fork does not publish distro packages. The Nix path is upstream’s; it does not configure `ydotool`, `uinput`, or JuhFlow.

### Run locally

Run the daemon and the overlay from the source tree, without installing ([`CONTRIBUTING.md`](CONTRIBUTING.md)).

```bash
./daemon/target/release/juhradiald --verbose   # daemon in the foreground, verbose logs
python3 overlay/juhradial-overlay.py           # overlay, in another terminal
./scripts/juhradial-mx.sh                      # or: launcher that starts both
```

### Build logic

- **`make build`:** runs `cargo build --release` in `daemon/`; the binary is `daemon/target/release/juhradiald`.
- **Release profile:** `opt-level = 3`, `lto = true`, `codegen-units = 1`.
- **Installer:** builds with `CARGO_TARGET_DIR` set to `/opt/juhradial-mx/daemon/target`.

```bash
make build   # build the Rust daemon (default target)
make run     # build, then start daemon and overlay
make audit   # cargo-audit over daemon/Cargo.lock
make clean   # cargo clean
make help    # list targets
```

### Usage

| Mode | Interaction |
|---|---|
| **Hold** | Press and hold the configured radial-menu button, drag to a segment, then release to execute. On MX Master 4, the Actions Ring button is the default. |
| **Tap** | Tap the configured radial-menu button, leave the menu open, then click a segment. A second tap closes it. |

Actions and layout are fully configurable in Settings. See [docs/](docs/index.md) for profiles, themes, macros, and defaults.

---

## Testing

> [!IMPORTANT]
> CI runs only the Rust tests, and a failing `cargo test` does not fail the job (`continue-on-error: true` in [`ci.yml`](.github/workflows/ci.yml)).

```bash
cd daemon && cargo test                                                # Rust unit and integration tests
cd daemon && cargo bench                                               # latency benchmarks (criterion)
python -m pytest tests/test_measure_segments.py tests/test_placement.py  # Python tests named in docs/architecture.md
python3 -m unittest overlay/flow/test_marconi.py                       # JuhFlow protocol tests
bash tests/test_launcher.sh                                            # launcher regression test
tests/distro_build_test.sh                                             # distro build smoke test in podman (RUNTIME=docker to switch)
```

- **In CI:** `cargo build --release`, `cargo test` and a check that `daemon/src/main.rs`, `overlay/juhradial-overlay.py` and `overlay/settings_dashboard.py` exist.
- **Not in CI:** the Python tests in `tests/` and `overlay/flow/`, the shell tests and the distro smoke test.
- **No declared Python test dependencies:** there is no `pyproject.toml`; pytest and Pillow come from the system.

---

## Code quality

| Tool | Role |
|---|---|
| `cargo fmt` | Rust formatting, run by hand before committing |
| `cargo clippy` | Rust lints, run by hand |
| [CodeQL](.github/workflows/codeql.yml) | `security-and-quality` queries for Python and Rust |
| [`cargo audit`](.github/workflows/security.yml) | RustSec advisories for `daemon/Cargo.lock` |
| [Scorecard](.github/workflows/scorecard.yml) | OpenSSF supply-chain checks |
| [Dependabot](.github/dependabot.yml) | Weekly updates for Cargo and GitHub Actions |

There is no Python linter or formatter configured, no `rustfmt.toml` or `clippy.toml`, and no pre-commit hooks. CI does not run `cargo fmt` or `cargo clippy`.

---

## CI/CD

| Workflow | Trigger | Effect |
|---|---|---|
| [`ci.yml`](.github/workflows/ci.yml) | Push and PR to `main`/`master`, manual | Builds the daemon, runs `cargo test`, validates the structure |
| [`codeql.yml`](.github/workflows/codeql.yml) | Push and PR to `master`, Sundays 00:00 UTC | CodeQL for Python and Rust; SARIF to the Security tab |
| [`docs.yml`](.github/workflows/docs.yml) | Changes to `docs/`, `mkdocs.yml` or the workflow, manual | `mkdocs build` only, no deploy |
| [`scorecard.yml`](.github/workflows/scorecard.yml) | Push to `master`, branch protection changes, Saturdays 01:30 UTC | OpenSSF Scorecard; SARIF to code scanning |
| [`security.yml`](.github/workflows/security.yml) | Push and PR to `main`/`master`, Mondays 06:00 UTC, manual | `cargo audit` over the daemon |
| [`star-history.yml`](.github/workflows/star-history.yml) | Manual | Disabled (`if: false`); upstream marketing job |

> [!WARNING]
> `cargo test` in `ci.yml` and `cargo audit` in `security.yml` never fail their jobs (`continue-on-error`, `|| true`). Read the logs to see failures.

> [!NOTE]
> The docs workflow is build-only on purpose. Deploying GitHub Pages would publish the docs as if they were the official JuhLabs wiki.

---

## Deployment & rollback

There is no hosted service. The app is installed on a Linux desktop with [`install.sh`](install.sh) from a local clone. This fork does not publish distro packages, AUR packages or a docs site.

| Unit | URL / path | Workflow |
|---|---|---|
| Source tree | `/opt/juhradial-mx` | `install.sh` copies the local clone, or clones this fork |
| Daemon | `/usr/local/bin/juhradiald` | `install.sh` |
| Launchers | `/usr/local/bin/juhradial-mx`, `/usr/local/bin/juhradial-settings` | `install.sh` |
| Overlay and assets | `/usr/share/juhradial` | `install.sh`, [`scripts/sync-to-install.sh`](scripts/sync-to-install.sh) |
| Daemon service | `~/.config/systemd/user/juhradialmx-daemon.service` | `install.sh` |
| udev rules | `/etc/udev/rules.d/99-juhradialmx.rules`, `60-ydotool-uinput.rules` | `install.sh` |
| Hyprland rules | `~/.config/hypr/juhradial-hyprland.lua` | Manual, see [`packaging/omarchy/README.md`](packaging/omarchy/README.md) |

- **Dev build over an install:** `sudo bash scripts/sync-to-install.sh`; it does not install udev rules.
- **Persistent state:** `~/.config/juhradial/` survives reinstalls.
- **Rollback:** there is no versioned rollback; remove the install with the steps in [Uninstall](#uninstall).

> [!NOTE]
> Upstream ships RPM, Flatpak and Nix manifests under `packaging/` and `flake.nix`. This fork keeps them but does not build or publish them.

---

## Uninstall

Stop user services before deleting installed files. The daemon and overlay run as the current user, so the user-service, autostart, and configuration steps do not require root. Files under `/usr/local`, `/usr/share`, and `/etc` do.

> [!CAUTION]
> Removing `~/.config/juhradial` deletes themes, button maps, macros, profiles, and Flow pairing state.

```bash
# 1. Stop and disable the JuhRadial user service
systemctl --user disable --now juhradialmx-daemon.service
rm -f ~/.config/systemd/user/juhradialmx-daemon.service

# Only run these two lines if JuhRadial created this user unit
systemctl --user disable --now ydotoold.service
rm -f ~/.config/systemd/user/ydotoold.service

systemctl --user daemon-reload

# 2. Remove the autostart entry
rm -f ~/.config/autostart/juhradial-mx.desktop

# 3. Remove binaries, assets, desktop entries, and the icon
sudo rm -f  /usr/local/bin/juhradiald \
            /usr/local/bin/juhradial-mx \
            /usr/local/bin/juhradial-settings
sudo rm -rf /usr/share/juhradial /opt/juhradial-mx
sudo rm -f  /usr/share/applications/juhradial-mx.desktop \
            /usr/share/applications/org.kde.juhradialmx.settings.desktop \
            /usr/share/icons/hicolor/scalable/apps/juhradial-mx.svg

# 4. Remove udev rules and uinput module configuration, then reload
sudo rm -f  /etc/udev/rules.d/99-juhradialmx.rules \
            /etc/udev/rules.d/60-ydotool-uinput.rules \
            /etc/modules-load.d/juhradial-uinput.conf
sudo udevadm control --reload-rules && sudo udevadm trigger

# 5. Remove user configuration
rm -rf ~/.config/juhradial
```

GNOME users should also disable and remove the cursor helper:

```bash
gnome-extensions disable juhradial-cursor@dev.juhlabs.com
rm -rf ~/.local/share/gnome-shell/extensions/juhradial-cursor@dev.juhlabs.com
```

On Omarchy / Hyprland Lua, remove the `dofile` (or pasted `o.window` block) from `~/.config/hypr/hyprland.lua` and delete `~/.config/hypr/juhradial-hyprland.lua` if present. Do not look for `windowrulev2` in `hyprland.conf` — Omarchy 4 does not load that file.

---

## Observability

| Signal | Where |
|---|---|
| Daemon logs | `journalctl --user -u juhradialmx-daemon -f` |
| Service status | `systemctl --user status juhradialmx-daemon` |
| Verbose run | `juhradiald --verbose` in a terminal |
| D-Bus interface | `busctl --user introspect org.kde.juhradialmx /org/kde/juhradialmx/Daemon` |
| Device state | Settings app: battery, DPI, ratchet, active host and connection type |
| Code scanning | GitHub Security tab of this fork (CodeQL, Scorecard) |
| CI artifacts | CodeQL and Scorecard SARIF, kept 5 days |

The full diagnostics table is in [`docs/troubleshooting.md`](docs/troubleshooting.md).

---

## Configuration

Configuration is stored in:

```text
~/.config/juhradial/config.json
```

Use Settings to manage buttons, macros, themes, profiles, device behavior, and JuhFlow. The installer enables the background daemon; enable **Start at Login** in Settings for the overlay. See [docs/](docs/index.md) and [compositor support](docs/compositor-support.md). On Omarchy, paste the Lua snippet; do not add `windowrulev2` to a `.conf` file that the session never loads.

The full schema of `config.json`, `profiles.json` and `macros/` is in [`docs/configuration.md`](docs/configuration.md). The app reads these environment variables:

| Variable | Example / default | Notes |
|---|---|---|
| `XDG_CONFIG_HOME` | `~/.config` | Base of the `juhradial/` config directory |
| `XDG_CURRENT_DESKTOP` | `Hyprland`, `KDE`, `GNOME` | Picks the cursor and focus backend |
| `XDG_SESSION_TYPE` | `wayland` or `x11` | Wayland vs X11 paths |
| `HYPRLAND_INSTANCE_SIGNATURE` | Set by Hyprland | Locates the Hyprland IPC socket |
| `OMARCHY_PATH` | Set by Omarchy | Enables Omarchy defaults for radial slices |
| `REDUCE_MOTION` | `1` | Reduced motion; also `NO_ANIMATIONS` or `GTK_ENABLE_ANIMATIONS=0` |
| `JUH_SHOT` / `JUH_SHOT_PAGE` | `<path>.png` | Dev only: render the Settings window to a PNG and quit |
| `RUNTIME` / `DISTROS` | `podman` / `ubuntu fedora tumbleweed arch` | Only for `tests/distro_build_test.sh` |

There are no secrets or `.env` files. The workflows use no repository secrets.

---

## Security & data handling

> [!WARNING]
> Installing the udev rules, joining the `input` group and running `ydotool` lets this app read input devices and inject keystrokes through `/dev/uinput`. That is a real privilege. JuhFlow sends clipboard contents over the local network when enabled.

- **Privileges:** the daemon, overlay and Settings run as the current user; only the install steps use `sudo`.
- **IPC:** D-Bus session bus only; the GNOME extension exposes the cursor position as `org.juhradial.CursorHelper`.
- **Safe defaults:** JuhFlow is off by default; do not bind it on the LAN unless you mean to. HID++ writes are volatile only.
- **Flow crypto:** X25519 key agreement, AES-256-GCM payloads, peer key files at mode `0600`.
- **CI credentials:** actions pinned to full commit SHAs, `persist-credentials: false`, read-only default permissions.
- **Reporting a vulnerability:** follow [`.github/SECURITY.md`](.github/SECURITY.md). Use this fork's Security tab for fork issues; report upstream code issues to JuhLabs.
- **GitHub security:** [Controls, rationale, verification and rollback](docs/github-hardening.md).

---

## Operations & runbooks

| Doc | What it covers |
|---|---|
| [`docs/index.md`](docs/index.md) | Docs home for this fork |
| [`docs/installation.md`](docs/installation.md) | Prerequisites, local installer and manual steps |
| [`docs/features.md`](docs/features.md) | What each capability does |
| [`docs/configuration.md`](docs/configuration.md) | Config files, schema and themes |
| [`docs/compositor-support.md`](docs/compositor-support.md) | Per-compositor cursor and overlay behaviour |
| [`docs/troubleshooting.md`](docs/troubleshooting.md) | Diagnostics and fixes |
| [`docs/architecture.md`](docs/architecture.md) | Processes, D-Bus API and HID++ |
| [`docs/faq.md`](docs/faq.md) | Common questions |
| [`docs/github-hardening.md`](docs/github-hardening.md) | Repository automation |
| [`packaging/omarchy/README.md`](packaging/omarchy/README.md) | Hyprland Lua snippet for Omarchy 4 |
| [`juhflow/README.md`](juhflow/README.md) | macOS companion setup |
| [`CHANGELOG.md`](CHANGELOG.md) | Release history |

<details><summary><b>Sync with upstream</b></summary>

Merge or rebase consciously. Never `git reset --hard origin/master` over local fork commits, and never force-push without an explicit decision ([`AGENTS.md`](AGENTS.md)).

```bash
git fetch upstream   # upstream = https://github.com/JuhLabs/juhradial-mx.git
```

</details>

<details><summary><b>Troubleshooting</b></summary>

| Issue | Fix |
|---|---|
| Menu does not appear | Check the daemon with `pgrep juhradiald`, or restart it from the desktop launcher. |
| Menu opens at the top-left | Log out and back in to load the GNOME extension, or run `gnome-extensions enable juhradial-cursor@dev.juhlabs.com`. |
| Mouse is not detected | Check HID permissions and confirm that the user belongs to the `input` group. |
| Build fails | Install the required development packages, including `hidapi-devel` and `dbus-devel` on Fedora-family systems. |
| Menu is hidden on Hyprland | Add the Lua rules from [packaging/omarchy/juhradial-hyprland.lua](packaging/omarchy/juhradial-hyprland.lua) (Omarchy / Hyprland 0.56+). |

Run the daemon directly for verbose diagnostics:

```bash
./daemon/target/release/juhradiald --verbose
```

See [docs/troubleshooting.md](docs/troubleshooting.md) for service, permissions, compositor, and device-specific diagnostics.

</details>

---

## Repository layout

```text
juhradial-mx/
├── .cursor/          # Cursor agent rules
├── .github/          # Workflows, CODEOWNERS, Dependabot, issue and PR templates, SECURITY.md
├── assets/           # Logo, README art, screenshots, icons and wheel images
├── daemon/           # Rust daemon juhradiald (src/, tests/, benches/)
├── docs/             # MkDocs documentation
├── gnome-extension/  # GNOME Shell cursor helper
├── graphify-out/     # Graphify code graph and report
├── juhflow/          # macOS JuhFlow companion (Swift, Python, upstream .dmg)
├── overlay/          # PyQt6 overlay, GTK4 Settings, Flow engine, locales
├── packaging/        # systemd, udev, Omarchy, Arch, RPM, Flatpak manifests
├── scripts/          # Launchers, dev sync, translations, star-history renderer
├── tests/            # Python and shell tests, distro smoke test
├── .gitignore        # Ignored build, editor and scratch files
├── .graphifyignore   # Paths left out of the code graph
├── AGENTS.md         # Rules for coding agents
├── CHANGELOG.md      # Release history
├── CONTRIBUTING.md   # Development workflow and code style
├── flake.nix         # Upstream Nix flake
├── install.sh        # Local installer
├── LICENSE           # GPL-3.0
├── Makefile          # build, run, audit, clean, help
├── mkdocs.yml        # Docs site config
├── NOTICE            # Attribution to JuhLabs
└── README.md         # This file
```

`.gitignore` covers `daemon/target/`, Python caches, the MkDocs `site/` output, editor and AI tooling folders, scratch images, and every `graphify-out/` file except `graph.json`, `GRAPH_REPORT.md` and `graph.html`.

---

## Contributing & conventions

Contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the development workflow and submission guidelines. Rules for coding agents are in [`AGENTS.md`](AGENTS.md) and [`.cursor/rules/`](.cursor/rules/).

1. **Branch from `master`** and use [Conventional Commits](https://www.conventionalcommits.org/) (`feat`, `fix`, `docs`, `refactor`, `test`, `chore`).
2. **Run `cargo fmt` and `cargo clippy`** before committing Rust changes.
3. **Never recommend `curl | bash`.** Clone the repo and run `./install.sh`, or follow the manual steps.
4. **Hyprland on Omarchy 4 is Lua only.** Never write `windowrulev2`.
5. **Keep upstream names.** Do not rename the D-Bus name `org.kde.juhradialmx`, `juhradiald`, the systemd units, the udev files or the overlay title `JuhRadial MX`.

<details><summary><b>More rules</b></summary>

- New bash scripts use `set -euo pipefail`; never run the installer as root.
- New Python helpers or tests use uv, Python 3.14 and exact `==` pins with a committed `uv.lock`. The overlay and Settings stay on distro PyQt6, GTK and PyGObject.
- Do not publish this fork to AUR, and do not deploy GitHub Pages.
- `CODEOWNERS` assigns every path to `@notolac`.

</details>

---

## Glossary

| Term | Meaning |
|---|---|
| HID++ 2.0 | Logitech's feature-based control protocol inside vendor HID reports |
| Divert | Volatile HID++ setting that sends a button or wheel event to the daemon instead of the OS |
| CID | Control id of a physical mouse button |
| SmartShift | Wheel mode that switches from ratchet to free-spin on fast flicks |
| Easy-Switch | Switching the mouse between up to three paired hosts |
| Bolt / Unifying | Logitech USB wireless receivers |
| JuhFlow | Cursor and clipboard sharing between computers |
| Omarchy | Desktop setup on Hyprland; this fork targets Omarchy 4 with Hyprland 0.56 and Lua config |
| Upstream | The original project, [JuhLabs/juhradial-mx](https://github.com/JuhLabs/juhradial-mx) |

---

## Ownership & support

- **Original project:** JuhRadial MX by [JuhLabs](https://github.com/JuhLabs/juhradial-mx) (Julian Hermstad and contributors). Full credit goes to them.
- **This fork:** maintained by [notolac](https://github.com/notolac) for Omarchy 4 and learning; best-effort support.
- **Issues:** packaging and Omarchy issues go to [this fork](https://github.com/notolac/juhradial-mx/issues); bugs in the original product go to [upstream](https://github.com/JuhLabs/juhradial-mx/issues).
- **License:** GPL-3.0 ([`LICENSE`](LICENSE)), attribution in [`NOTICE`](NOTICE).

Original JuhRadial MX and this fork are licensed under the [GNU General Public License v3.0](LICENSE). See [NOTICE](NOTICE) for attribution.

Star-history charts and “ultimate Logitech experience” marketing belong to **upstream** JuhLabs, not this fork. If the original project is useful, star [JuhLabs/juhradial-mx](https://github.com/JuhLabs/juhradial-mx).

<p align="center">
  Unofficial fork by <a href="https://github.com/notolac">notolac</a>
  · original work by <a href="https://github.com/JuhLabs">JuhLabs</a>
  <br><br>
  <a href="https://github.com/notolac/juhradial-mx/issues">Issues (this fork)</a>
  &nbsp;&middot;&nbsp;
  <a href="https://github.com/JuhLabs/juhradial-mx">Upstream</a>
</p>

---

## Trademark notice

JuhRadial MX is not affiliated with, endorsed by, or associated with Logitech. Logitech, MX Master, Logi Options+, and related names are trademarks of Logitech International S.A. This fork is also **not** JuhLabs.
