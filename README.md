<div align="center">

<img src="assets/logo.png" alt="BakerPi-Installer logo" width="200" />

# BakerPi-Installer

**Cross-platform tool installer for Pi Zero 1.3 — browser/native UI over USB OTG or SSH.**

Works on its own; fleet integration (droidcommand-AI) is optional

<p>
  <a href="https://github.com/Victorious93/BakerPi-Installer/actions/workflows/build-installers.yml"><img src="https://img.shields.io/github/actions/workflow/status/Victorious93/BakerPi-Installer/build-installers.yml?style=flat-square&label=CI&labelColor=0B0F1A&color=00E5FF" alt="CI" /></a>
  <a href="https://github.com/Victorious93/BakerPi-Installer/releases"><img src="https://img.shields.io/badge/Release-none_yet-FF2BD6?style=flat-square&labelColor=0B0F1A" alt="No release yet" /></a>
  <a href="https://victorious-framework.pages.dev"><img src="https://img.shields.io/badge/Fleet-Victorious_Framework-FF2BD6?style=flat-square&labelColor=0B0F1A" alt="Victorious Framework fleet" /></a>
</p>

</div>

BakerPi-Installer is a host-side installer UI for **BakerPi**, the [P4wnP1 A.L.O.A.](https://github.com/Victorious93/P4wnP1_aloa) fork adapted for the **Raspberry Pi Zero 1.3** (no built-in Wi-Fi/Bluetooth; USB OTG only). A single FastAPI backend (`server.py`) serves a responsive web UI that runs in a native window (`launcher.py`, via pywebview), in a browser over SSH, or on the Pi itself, and installs, updates and removes catalog tools on the Pi over SSH (or locally in on-device mode).

📖 **New here? Read the full how-to manual: [docs/MANUAL.md](docs/MANUAL.md)** (also in the app via the **❓ Help** button).

## Features

- **13 categories, 81 tools** (`tools/catalog.json` v1.0): HID/USB, network, security research, Wi-Fi/wireless, GPIO/sensors, IoT, media, dev tools, monitoring, SDR, home automation, infrastructure, OS environments
- **Kali Linux and Parrot OS overlays**: headless, or XFCE/MATE desktop via VNC
- **Live install output**: SSE-streamed job logs (`/api/jobs/{id}/stream`)
- **Batch install / update / uninstall** with multi-select
- **System info bar**: hostname, CPU temperature, RAM, disk (`/api/system`)
- **Responsive, installable PWA**: phone portrait through desktop
- **Two modes, one codebase**: SSH from a PC, or run directly on the Pi
- **VNC control**: start/stop Kali/Parrot desktop sessions from the UI
- **Device inventory & targeting** *(new, untested on real hardware — see [Multiple devices](#multiple-devices-device-inventory--targeting))*: keep a list of Pi targets, pick the active one, or run installs on several in parallel
- **Fleet install profiles** *(new, untested on real hardware — see [Fleet install profiles](#fleet-install-profiles))*: save a named set of tools once and apply it to one or many devices in a single action
- **Optional Android screen viewing (scrcpy + adb)**: off by default; detects scrcpy/adb, installs them only when you press Install (apt / winget / Homebrew, or manual instructions), lists `adb devices`, and opens a scrcpy window for a chosen phone. *Untested on hardware.* See [docs/MANUAL.md §3.21](docs/MANUAL.md)

> **Security note:** Tools such as nmap, aircrack-ng and Metasploit are for authorized pentesting, red-team work and research only. DoS flood tools and medical/critical-infrastructure attack tools are excluded from the catalog.
- **ESP32 tools** *(untested on hardware)*: flashing, detection, dev toolchain install, VictorModem / Pyra Claw firmware profiles and USB serial provisioning (see [ESP32](#esp32-untested-on-hardware) below)

## Screenshots

No screenshots yet. Real captures of the running app will be added here; none are mocked up.

## Install / download

**No GitHub Release has been published yet** (`gh release list` is empty), so there is nothing to download from Releases. The release workflow (`.github/workflows/release.yml`) will publish these assets once a `v*` tag exists:

| Platform | Asset |
|---|---|
| Linux x86-64 | `BakerPi_Installer-<tag>-x86_64.AppImage` |
| Windows | `BakerPi_Installer-<tag>-windows.exe` (standalone) |
| Windows | `BakerPi_Installer_Setup-<tag>.exe` (installer) |

Until then, either:

- download an unsigned, untested build from the artifacts of a green [build-installers workflow run](https://github.com/Victorious93/BakerPi-Installer/actions/workflows/build-installers.yml) (GitHub sign-in required; artifacts expire), or
- use [Build from source](#build-from-source) below.

**Requirements**

- Python 3 and the packages in `requirements.txt` (FastAPI, uvicorn, paramiko, aiofiles, python-multipart, pywebview, pyserial)
- Linux native window: `libwebkit2gtk-4.0-dev` and `libgtk-3-dev` (or distro equivalents)

**Target hardware**

- Raspberry Pi Zero 1.3 (ARM1176, USB OTG data port) with a USB OTG cable; Pi reachable at `172.16.0.1` over USB RNDIS/CDC-ECM
- Raspberry Pi OS Lite (Bookworm recommended)
- MicroSD >= 8 GB (>= 32 GB recommended for OS environment installs)
- Optional USB Wi-Fi adapter for wireless work (e.g. Alfa AWUS036NHA / AR9271 for monitor/injection/AP)

### Usage

#### Native desktop app (recommended on PC)

```bash
./run_app.sh --mode ssh          # Linux / macOS: SSH to the Pi (172.16.0.1)
run_app.bat --mode ssh           # Windows

# or directly
python3 launcher.py --mode ssh --host 172.16.0.1 --user root   # SSH to Pi over USB
sudo python3 launcher.py --mode local                          # on the Pi
```

> **Note:** `launcher.py` (and therefore `run_app.*`) defaults to `--mode local`, which runs install commands on the machine it is started on. The comments inside `run_app.sh` / `run_app.bat` say the default is SSH, but the code does not; pass `--mode ssh` explicitly when driving a Pi from a PC. `run_pc.*` always uses SSH mode.

#### Web server mode (headless / SSH)

```bash
./run_pc.sh           # PC: SSH to Pi over USB RNDIS (browser at http://localhost:8080)
run_pc.bat            # Windows

sudo ./run_ondevice.sh   # on the Pi Zero; browse from a phone at http://172.16.0.1:8080
```

Or run the server directly:

```bash
python3 server.py --mode ssh --host 172.16.0.1 --user root     # PC, opens browser
sudo python3 server.py --mode local --no-browser               # on-device
```

Use `--server-port` to change the web UI port (default `8080`).

#### Multiple devices (device inventory & targeting)

> **Status: UNTESTED on real hardware.** This feature was developed and checked with unit/API tests (fake command execution) and a UI walkthrough against a fake backend only. It has **not** been run against a real Raspberry Pi Zero (or any real SSH target). Expect rough edges and please report them.

The app still starts with a single target taken from the command line, exactly as before. On top of that you can keep an inventory of Pi targets and choose where actions run.

**Concepts**

| Term | Meaning |
|---|---|
| **Default device** | Built-in entry (`id: default`) built from `--mode/--host/--user/--port/--key-file`. Always present, never saved to disk, cannot be edited or removed. With no config, this is the only device, so existing usage is unchanged. |
| **Registry** | Extra devices you add: `id`, `label`, connection `type` (`ssh`, `usb-rndis`, `local`), `host`, `user`, SSH `port` (plus an optional key-file *path*). `usb-rndis` is SSH over the USB gadget link and defaults the host to `172.16.0.1`. |
| **Target** | Devices that Install / Update / Remove / Update All run on. Several targets run **in parallel**, one job task per device. |
| **Viewing** | The first selected device. The tool grid's installed-status, the system-info bar and VNC status follow it. |

**In the UI:** click the device chip in the top bar to open the **Devices** panel. Add / edit / remove devices, tick **T** (target) for one or more devices, and pick **V** (viewing) with the radio. Each row has a **Connect** button for SSH devices (optional password, kept in memory only; key/agent auth also works). Multi-device jobs show one log tab per device with a status dot, and the system-info bar and job title name the device they belong to.

**Where it is stored:** `devices.json` in a per-user config directory (never in the repo):

| OS | Path |
|---|---|
| Linux | `$XDG_CONFIG_HOME/BakerPi-Installer/devices.json` (default `~/.config/...`) |
| macOS | `~/Library/Application Support/BakerPi-Installer/devices.json` |
| Windows | `%APPDATA%\BakerPi-Installer\devices.json` |

Override with `--devices-file PATH` (`server.py` and `launcher.py`) or `BAKERPI_DEVICES_FILE`. The file is written with mode `0600`, holds no passwords, and `devices.json` is in `.gitignore`. An unreadable file is moved to `devices.json.bad` and ignored.

**API** (all optional-target parameters fall back to the current selection, which falls back to the default device):

| Endpoint | Notes |
|---|---|
| `GET/POST /api/devices` | list / add |
| `GET/PUT/DELETE /api/devices/{id}` | read / partial update / remove (`default` is read-only) |
| `GET/PUT /api/devices/selected` | read / set `{"device_ids": [...]}` (first = viewing) |
| `POST /api/devices/{id}/connect` | open SSH for a device; body `{"password"?, "key_file"?}` |
| `POST /api/install`, `/api/update`, `/api/uninstall` | body accepts `device_id` or `device_ids` |
| `POST /api/update-all` | optional body `{device_ids}`; per-device installed list, devices with nothing installed are reported as `skipped_devices` |
| `GET /api/tools`, `/api/tools/{id}/status`, `/api/system`, `/api/services/vnc/*` | optional `?device_id=` (VNC start: `device_id` in body) |
| `GET /api/jobs/{id}`, `/api/jobs/{id}/stream` | per-device `devices[]` status/logs; SSE events carry `device`, `line`, `device_status`, and a final `done` with a per-device summary |

The legacy `POST /api/ssh/connect` (the **⚙ SSH** panel) still works and re-points the default device.

**Known limits / TODO**

- Status views (tool installed-state, system info, VNC) are single-device (the *viewing* device); there is no side-by-side fleet status table yet.
- No per-device concurrency limit, retry, or cancel for running jobs; a failed device does not stop the others.
- No saved passwords, SSH host-key pinning (host keys are auto-accepted, as before), device discovery, or groups/tags yet.
- Jobs and logs are in memory only (lost on restart).
- Tests (`tests/`) cover the registry logic and API targeting with faked commands only — no real SSH or hardware.

#### Fleet install profiles

> **Status: UNTESTED on real hardware.** Like the device targeting it builds on, this was developed and checked with unit/API tests (fake command execution) and a UI walkthrough against a fake backend only. It has **not** been run against a real Raspberry Pi Zero (or any real SSH target).

A **profile** is a named, reusable, ordered set of tools (a selection from `tools/catalog.json`) that you can apply to one or many devices in one action, for example a "recon kit" or a "wifi kit".

| Field | Notes |
|---|---|
| `id` | Generated 8-character id |
| `name` | Required, up to 64 characters, unique (case-insensitive) |
| `description` | Optional, up to 500 characters |
| `tool_ids` | Ordered, de-duplicated, at least one. Each id must exist in the catalog; unknown ids are rejected |

**In the UI:** click **📦 Profiles** in the top bar. **+ New profile** opens a form with a filterable, category-grouped tool picker (or **Use grid selection** to start from the tools currently ticked in the grid). Each saved profile has **⬇ Apply to selected device(s)**, **Edit** and **✕**. Apply asks for confirmation, then installs the profile's tools in order on the current *target* devices from the [Devices panel](#multiple-devices-device-inventory--targeting), in parallel with one log tab per device. With nothing explicitly selected it falls back to the default device, exactly like Install.

**How apply works:** it is an ordinary *install* job (the same code path as `POST /api/install`) for each tool in the profile on each selected device. A failed tool is logged and the remaining tools still run; a failed or unreachable device is marked failed without stopping the others. Apply itself never uninstalls or updates anything. Tools that are already installed are simply run through their install step again, as with Install today.

**Where it is stored:** `profiles.json` next to `devices.json` in the per-user config directory (never in the repo):

| OS | Path |
|---|---|
| Linux | `$XDG_CONFIG_HOME/BakerPi-Installer/profiles.json` (default `~/.config/...`) |
| macOS | `~/Library/Application Support/BakerPi-Installer/profiles.json` |
| Windows | `%APPDATA%\BakerPi-Installer\profiles.json` |

Override with `--profiles-file PATH` (`server.py` and `launcher.py`) or `BAKERPI_PROFILES_FILE`. The file is written with mode `0600`, contains only profile names, descriptions and tool ids (no hosts, passwords or keys), and `profiles.json` is in `.gitignore`. An unreadable file is moved to `profiles.json.bad` and ignored. Tool ids are checked against the catalog when a profile is saved; if a later catalog no longer has one of them, the profile is still listed but cannot be applied until you edit it.

**API** (target parameters behave as for the install endpoints: `device_ids` > `device_id` > current selection > default device):

| Endpoint | Notes |
|---|---|
| `GET/POST /api/profiles` | list / create `{"name", "description"?, "tool_ids"}` |
| `GET/PUT/DELETE /api/profiles/{id}` | read / partial update / delete |
| `POST /api/profiles/{id}/apply` | optional body `{device_id}` or `{device_ids}`; returns `job_id`, `devices`, `profile`, `tool_ids`; follow it with the existing `/api/jobs/{id}` and `/api/jobs/{id}/stream` |

**Known limits / TODO**

- Profiles only *install*; there is no drift detection, re-sync, or "apply as update".
- Profiles are not tied to individual devices, and cannot be exported, imported or shared yet.
- Everything noted under [Multiple devices](#multiple-devices-device-inventory--targeting) (no retry/cancel, in-memory job logs, auto-accepted SSH host keys) applies here too.
- Tests (`tests/`) cover profile storage, catalog validation and apply-to-devices targeting with faked commands only — no real SSH or hardware.

#### Android (PWA)

1. With the Pi running `run_ondevice.sh`, open Chrome at `http://172.16.0.1:8080`.
2. Menu -> **Add to Home Screen** (manifest: `static/manifest.json`).

### ESP32 (untested on hardware)

#### ESP32 flashing

The **⚡ ESP32 Flashing** sidebar entry flashes a `.bin` to an ESP32 plugged into the computer running the app, using `esptool` (`pip install esptool`). Pick port, chip, baud and flash address, then watch esptool's output live. Not yet verified on a real ESP32. The **Detect / Device Info** area lists connected serial devices (USB VID:PID, manufacturer) and reads chip type, MAC and flash size via `esptool flash_id`/`read_mac`/`chip_id` (`GET /api/esp32/devices`, `POST /api/esp32/chip-info`), also untested on hardware. See [docs/MANUAL.md §3.16–3.17](docs/MANUAL.md).

#### ESP32 dev toolchain (untested on hardware)

The **Dev Toolchain** area of the ESP32 panel installs **ESP-IDF** (git clone + `install.sh`) and **Arduino-CLI** (optionally with the `esp32:esp32` core) onto the computer running the app, on Linux or macOS, with live output and installed/not-installed status. ESP-IDF is 1–2 GB and very slow on a Pi Zero. Not yet verified on real hardware. See [docs/MANUAL.md §3.18](docs/MANUAL.md).

#### ESP32 fleet firmware profiles (untested on hardware)

The **Fleet Firmware** area of the ESP32 panel has built-in profiles for **VictorModem** (`esp32s3_bridge5g`, `esp32s3_direct4g`, `tsim7600_4g`) and **Pyra Claw** (`esp32dev`). It flashes bootloader, partitions, boot_app0 and firmware at the profile offsets in one esptool call, from a local PlatformIO `.pio/build/<env>/` dir or uploaded `.bin` files (`GET /api/esp32/fleet/profiles`, `POST /api/esp32/fleet/flash`). Neither project publishes binaries, and the offsets haven't been verified on hardware. See [docs/MANUAL.md §3.19](docs/MANUAL.md).

#### ESP32 USB serial provisioning (untested on hardware)

The **USB Provisioning** area of the ESP32 panel configures VictorModem and Pyra Claw boards over USB serial (fleet provisioning contract v1, JSON lines at 115200). It can detect the board (`hello`), build a form from the project/env schema, read the config with secrets redacted, apply it, reboot, and factory reset (with confirmation). The board must run firmware with this feature: Pyra Claw's side is merged (pyra-claw PR #4), while VictorModem's is still in open PR #3. Tested with a mocked serial port only. See [docs/MANUAL.md §3.20](docs/MANUAL.md).

### Tool categories

| Category | Example tools |
|---|---|
| HID & USB | BakerPi core, DuckyScript samples, USB image tools |
| Network | dnsmasq, wireguard, openvpn, responder, nginx, tcpdump |
| Security research | nmap, masscan, nikto, sqlmap, hydra, hashcat, metasploit, impacket |
| Wi-Fi & wireless | aircrack-ng, bettercap, kismet, hcxdumptool |
| GPIO & sensors | RPi.GPIO, pigpio, i2c-tools, CircuitPython |
| IoT protocols | mosquitto, node-red, zigbee2mqtt, pymodbus |
| Media | mpd, ffmpeg, icecast2, jellyfin |
| Development | python3, nodejs, git, docker, golang, gitea, code-server |
| Monitoring | prometheus, grafana, influxdb, netdata |
| SDR & radio | rtl-sdr, dump1090, gqrx, gnuradio |
| Home automation | Home Assistant, openHAB |
| Infrastructure | k3s, tailscale, avahi, openssh |
| OS environments | Kali (headless/XFCE), Parrot (headless/MATE) |

Exact package lists and install scripts live in `tools/catalog.json` and `install_scripts/`.

#### OS environments (Kali + Parrot)

These overlay the Kali or Parrot repositories on Raspberry Pi OS; Pi OS packages keep higher priority.

| Option | Approx. disk | Notes |
|---|---|---|
| Kali Linux Core (headless) | ~2 GB | CLI security tools |
| Kali Linux + XFCE | ~3.5 GB | GUI via VNC (port 5901) |
| Parrot OS Core (headless) | ~1.8 GB | Pentest + privacy CLI |
| Parrot OS + MATE | ~3 GB | GUI via VNC (port 5901) |

The install script sets a default VNC password of `bakerpi`. Change it with `vncpasswd` after install.

## Build from source

```bash
git clone https://github.com/Victorious93/BakerPi-Installer
cd BakerPi-Installer
pip3 install -r requirements.txt
```

Builds a standalone executable with PyInstaller (`bakerpi_installer.spec`):

```bash
./build_app.sh        # Linux / macOS -> dist/BakerPi_Installer
build_app.bat         # Windows
```

`build_app.sh` installs `requirements.txt` and `pyinstaller`, and builds an AppImage if `appimagetool` is available. On Linux, install the WebKit/GTK dev headers first:

```bash
sudo apt-get install libwebkit2gtk-4.0-dev libgtk-3-dev libglib2.0-dev
```

Windows installers use Inno Setup (`installer.iss`). CI builds are defined in `.github/workflows/build-installers.yml` and `release.yml`.

### Tests

```bash
pip3 install -r requirements-dev.txt
python3 -m pytest
```

Tests need no Pi, SSH server or network. CI (`build-installers.yml`) runs them in a `pytest` job in addition to the installer builds.

### Project structure

```text
server.py              FastAPI app (catalog, install jobs, SSH, VNC, system info, device + profile API)
device_registry.py     Device inventory: persisted Pi targets + selection (stdlib only)
esp32_flasher.py       ESP32 flashing helpers: esptool wrapper, input validation, port listing, USB device detection, chip-info parsing (untested on hardware)
esp32_toolchain.py     ESP32 dev toolchain installer: ESP-IDF / Arduino-CLI (untested on hardware)
esp32_fleet_profiles.py  ESP32 fleet firmware profiles (VictorModem, Pyra Claw) + multi-image flash (untested on hardware)
esp32_provision.py     ESP32 USB serial provisioning, contract v1 host side (pyserial; untested on hardware)
profile_registry.py    Fleet install profiles: persisted named toolsets (stdlib only)
tests/                 pytest suite (no hardware needed)
docs/MANUAL.md         Full user manual (also shown in-app via ❓ Help, GET /api/manual)
launcher.py            pywebview native shell around the same UI
scrcpy_support.py      Optional scrcpy + adb detect / install / view (untested on hardware)
static/                Web UI (index.html), PWA manifest, logo, favicon
tools/catalog.json     Tool definitions (81 tools, 13 categories)
install_scripts/       Shell helpers per category (HID, network, security, ...)
run_*.sh|.bat          Launch helpers (app / PC / on-device)
build_app.*            PyInstaller packaging
bakerpi-installer.desktop
```

## Manual

How-to for every feature: [docs/MANUAL.md](docs/MANUAL.md) (rendered in the app's **❓ Help** view, `GET /api/manual`). See also [ROADMAP.md](ROADMAP.md).

### Place in the Victorious fleet

BakerPi Installer is a **host-side desktop/CLI tool** in the Victorious fleet. It is not a service running inside a Pi payload and not a mobile app. The same codebase has three entry points:

- `server.py` / `run_pc.*` / `run_ondevice.sh`: a FastAPI server exposing an HTTP web UI and JSON API (default port `8080`, change with `--server-port`).
- `launcher.py` / `run_app.*`: the same server run in-process and shown in a native pywebview window. It binds `127.0.0.1` only and picks a free port starting at `8080` unless `--server-port` is given.
- Outbound to the Pi: Paramiko SSH to the Pi (default `root@172.16.0.1`, reached over USB RNDIS/OTG), or direct local command execution with `--mode local` when running on the Pi.

| | |
|---|---|
| **Connection class** | **`HOST_PROCESS_TOOL`** (localhost HTTP + CLI). Confirmed against `server.py`, `launcher.py` and the `run_*` scripts: a host process serving HTTP plus command-line entry points, with SSH/USB RNDIS as its outbound link to the device. |
| **Ships today** | Desktop binaries only: Linux AppImage and Windows EXE/installer (built by CI; no release published yet, see [Install](#install--download)). |
| **Android** | **No APK ships today.** The only Android option is the PWA in [Android (PWA)](#android-pwa). A native Android app is a roadmap item and is **not implemented** (see [ROADMAP.md](ROADMAP.md)). |

Network exposure to be aware of: `server.py` currently listens on `0.0.0.0` (all interfaces), not just localhost, and the API has no authentication. This is deliberate for on-device mode (phone/PC reach the Pi at `http://172.16.0.1:8080`), but in PC mode it means other hosts on your network can reach the UI. Only `launcher.py` is localhost-only. Run on trusted networks only.

#### Signing (planned / future note)

Because no APK ships today, **there is no Android app-signing key in this repository** (no keystore or key files are tracked), and none of the current CI workflows perform code signing on the Linux or Windows binaries. For when the planned Android app lands (**not implemented yet**), the fleet policy is:

- Debug builds use the app's own fixed debug key.
- Any release signing key must live **only in CI secrets** and must never be committed to the repository.

### Contributing

- Keep catalog entries accurate (`check_cmd` / packages / scripts).
- Prefer additive tools that fit authorized research; do not add excluded DoS/critical-infrastructure attack tooling.
- Test both SSH mode and local mode when changing `server.py` job streaming.
- Commits must carry a DCO sign-off (`git commit -s`).

### Roadmap

Planned directions (**not yet implemented or tested**) include multi-Pi fleet management (multi-device targeting, install profiles, inventory, drift detection, unattended provisioning, batch update/rollback) and a native Android app with built-in Pi Imager SD-card flashing that could flash and provision BakerPi onto a Pi over USB-OTG directly from the phone and then fully control the connected Pi from the phone, plus the Raspberry Pi Zero 2 W as an additional planned (untested) target alongside the current Pi Zero 1.3. See [ROADMAP.md](ROADMAP.md) for details.

## Third-party credits

- [scrcpy by Genymobile, Apache-2.0](https://github.com/Genymobile/scrcpy). Not bundled: BakerPi only detects it on `PATH` or installs it through your package manager on request.

## License

**No license has been chosen yet; there is no `LICENSE` file in this repository.** Until an SPDX license is added, default copyright remains with the author, so don't treat the project as redistributable open source, and clarify terms before accepting external contributions.

## Credits

Built for the [BakerPi fork of P4wnP1 A.L.O.A.](https://github.com/Victorious93/P4wnP1_aloa), adapted for the Raspberry Pi Zero 1.3. The installer also works with any Raspberry Pi OS system reachable over SSH or USB RNDIS. Upstream trademarks and product names remain their owners'.

- Fleet monorepo: <https://github.com/Victorious93/victorious-fleet>
- Fleet site: <https://victorious-framework.pages.dev>

## Security checks

`.github/workflows/security-scan.yml` scans for committed secrets (gitleaks, full git history) and known-vulnerable dependencies (osv-scanner, plus direct Gradle dependencies) on every pull request, on pushes to `main` and weekly. It is report-only: findings show as warnings and in the run summary, with secret values redacted, and never block a merge.
