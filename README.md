# FiltroTUI

Cross-platform terminal UI (Rust, ratatui) for the KZD-3A particle counter / filter test rig.
Runs on macOS, Linux and Windows.

Version: 0.9.0

## Features
- RS232/RS485 link to the KZD-3A (8N1, 1200-115200 baud, default 9600): commands WZ, WT, WH, WD, WG, WP, WF, WO, WL and the RB data frame.
- Program Settings: run mode, 16 channel sizes, flush and local analysis parameters, with range checks and warnings.
- Overview: sampler pump control, detection start / suspend / print, measurement history, averaging of marked measurements.
- Charts: separation efficiency vs particle size (with cut-off lines), particle distribution (cumulative / per interval / mass).
- Extended view: raw counts, counts recalculated to the reference volume, beta, efficiency, mass concentrations, cut-off table.
- Care Center: port selection, connection, RS485 log, raw command line.
- Settings, port, baud and chart options are saved automatically.

## Installation

### Option 1: download a release (no Rust needed)
1. Open the **Releases** page of the repository and download the archive for your system
   (pick the file whose name matches your OS and CPU: Windows x86_64, Linux x86_64 / aarch64, macOS Intel / Apple Silicon).
2. Unpack it. The archive contains one executable: `filtrotui` (`filtrotui.exe` on Windows).
3. Make it available as a command (see "Run it with `filtrotui`" below) or start it directly.

### Option 2: build from source
Requires the Rust toolchain (rustup, cargo).

    git clone <repository-url>
    cd FiltroTUI
    cargo build --release        # binary: target/release/filtrotui (.exe on Windows)
    cargo install --path .       # optional: installs into ~/.cargo/bin (Windows: %USERPROFILE%\.cargo\bin)

After `cargo install` the command `filtrotui` works if `~/.cargo/bin` is in PATH (rustup adds it automatically).

### Run it with `filtrotui`
Put the executable in a directory that is listed in PATH.

**macOS**

    sudo mkdir -p /usr/local/bin
    sudo cp filtrotui /usr/local/bin/
    sudo chmod +x /usr/local/bin/filtrotui
    xattr -d com.apple.quarantine /usr/local/bin/filtrotui   # only if Gatekeeper blocks the downloaded file

(On Apple Silicon you may use `/opt/homebrew/bin` or `~/.local/bin` instead.) Then run `filtrotui` in Terminal.
To start by double click: rename a copy to `FiltroTUI.command` (the file must stay executable, `chmod +x`);
Finder opens it in Terminal. On the first start use right click -> Open.

**Linux**

    mkdir -p ~/.local/bin
    install -m 755 filtrotui ~/.local/bin/filtrotui          # or: sudo install -m 755 filtrotui /usr/local/bin/
    sudo usermod -aG dialout $USER                            # serial port access; log out and in again

`~/.local/bin` must be in PATH (add `export PATH="$HOME/.local/bin:$PATH"` to `~/.bashrc` or `~/.zshrc`).
For a launcher icon create `~/.local/share/applications/filtrotui.desktop`:

    [Desktop Entry]
    Type=Application
    Name=FiltroTUI
    Exec=filtrotui
    Terminal=true
    Categories=Utility;

`Terminal=true` is required: the program is a text UI and needs a terminal window.

**Windows**
1. Create a folder, for example `C:\Tools\filtrotui`, and copy `filtrotui.exe` there.
2. Add the folder to PATH: Win+R -> `sysdm.cpl` -> Advanced -> Environment Variables -> user variable `Path` -> Edit -> New -> `C:\Tools\filtrotui`.
   Or in PowerShell: `[Environment]::SetEnvironmentVariable("Path", $env:Path + ";C:\Tools\filtrotui", "User")`.
3. Open a new terminal (Windows Terminal, PowerShell or cmd) and run `filtrotui`.
4. Double click on `filtrotui.exe` also works: Windows opens a console window for it. If SmartScreen warns about an
   unknown publisher, choose "More info" -> "Run anyway". For best rendering use Windows Terminal.

### Requirements
- USB-RS485 / RS232 adapter connected to the KZD-3A.
- Terminal with UTF-8 support, 120x40 or larger recommended.
- Linux: the user must be in the `dialout` (or `uucp`) group to open /dev/ttyUSB*.
- Port names: macOS `/dev/cu.usbserial-*`, Linux `/dev/ttyUSB0`, Windows `COM3`.
- Close any other program (e.g. the old LabVIEW application) that holds the port.

## Run
    filtrotui                    # installed command
    cargo run --release          # from the source tree

## Global keys
- Tab / Shift+Tab - switch window, q / Ctrl+C - quit

## Mouse
Mouse capture is on. (To select and copy text from the terminal hold Shift, or Option in macOS Terminal / iTerm2.)
- Tabs and Program Settings pages: left click.
- Overview: left click on a history row selects it, a second click opens the extended view, right click marks /
  unmarks it; wheel moves the history cursor; click on the pump lines, [s] [g] [p] and the channel-sync line runs
  the same command as the key; click on the title of the efficiency chart (l) or the distribution chart (m), or on
  the Y axis of the bars (y) toggles that chart option; any click closes the extended view, the wheel scrolls it.
- Program Settings: left click selects a row, a click on the selected row = Enter (type a number / cycle),
  right click = Space (toggle channel / cycle / +1); wheel moves the selection; horizontal scroll (trackpad) = Left / Right.
- Care Center: click a port to select it, click it again to connect; wheel moves the selection.

## Overview
- u / d  upstream / downstream sampler pump on/off (WO / WL); state is shown as confirmed by the instrument (unknown until then)
- s start detection (WD), g suspend (WG), p print (WP), c sync channel count with the instrument
- History: Up/Down (j/k), PageUp/PageDown, Home/End move the cursor; Space marks / unmarks a measurement,
  a marks all, n clears marks; Enter opens the extended view of the selected (or averaged) measurement
- With marked measurements the charts and the extended view show the AVERAGE counts of the marked
  measurements (counts are averaged first, beta / efficiency are calculated from the averages, as ISO 16889 requires)
- Efficiency chart: intermediate labels on the particle-size axis; l - log / linear size axis
- Particle distribution: grouped bar chart with a Y axis (cyan = upstream, yellow = downstream, group label =
  channel size). m - mode: cumulative counts / counts per interval / mass (spherical particles);
  y - log / linear bar height
- Vertical cut-off lines (Program Settings -> Analysis) on the efficiency chart, coloured group labels on the bars
- Panels "Flow rate", "Differential pressure" and "Circulation pump" are placeholders (see Roadmap).

## Volumes and units
The counter reports raw counts for the sample that passed the sensor (sample volume, default 20 ml).
Raw counts are kept and shown as "raw" in the history and in the extended view. Everything else
(counts per interval, cumulative counts on the charts, cut-off counts, masses) is recalculated to the reference
volume (default 100 ml): N_ref = N_raw * V_ref / V_sample. Beta and efficiency are ratios and do not depend on the
volume. Mass concentrations are in mg/mL. Both volumes are set in Program Settings -> Analysis
(sample volume 0 = calculated from sampler flow x counting time).
Sampler flow: Q = 10 + 5 * F ml/min (F0..F5); the speed is set on the instrument, it cannot be set over RS232.

## Mass distribution (spherical approximation)
Counts are cumulative (particles >= channel size). Particles in the interval [d_i, d_i+1) = N_i - N_i+1,
each with the diameter sqrt(d_i * d_i+1) and mass rho * pi/6 * d^3. The last channel is an open-ended tail and is
counted with its lower bound (minimum estimate). Mass concentration = mass of the particles / reference volume,
in mg/mL. Particles smaller than the first channel are not counted. Density: Program Settings -> Analysis.

## Care Center (connection + log)
- Up/Down port, Left/Right baud (default 9600 8N1), Enter connect, d disconnect, F5 refresh
- / raw ASCII command (CR appended), x clear log

## Program Settings
- [ ] page (Run / Channel / Flush / Analysis), Up/Down select, Left/Right change, Enter type/cycle,
  Space toggle channel, r defaults
- w sends the page: Run -> WZ + WH, Channels -> WT, Flush -> WF (press w twice to confirm)
- a - toggle automatic channel-count sync, c - sync now
- Flush: WF uses the cleaning time / direction / sensor stored ON THE INSTRUMENT. Never flush while the samplers
  are connected to the test system.
- WT always sends all 16 sizes; the protocol cannot read or set which channels are enabled on the instrument,
  sync only matches the count.

## Saved settings
Everything in Program Settings, selected port, baud rate, chart options and auto-sync are saved
automatically and restored at start-up:
- macOS: ~/Library/Application Support/filtrotui/settings.conf
- Linux: ~/.config/filtrotui/settings.conf
- Windows: %APPDATA%\filtrotui\settings.conf

## RB data frame (observed on a real KZD-3A)
"RB" + N upstream counts + N downstream counts + "WE", every count is 7 digits,
N = number of channels selected on the instrument; counts are cumulative (particles >= channel size).

## Project layout
- src/main.rs - terminal setup and event loop
- src/app.rs - application state, keyboard / mouse handling
- src/link.rs - serial worker thread (CR-terminated frames)
- src/protocol.rs - KZD-3A commands and RB parser
- src/settings.rs - settings model, ranges, warnings
- src/analysis.rs - efficiency, interval counts, mass, interpolation
- src/persist.rs - settings.conf
- src/ui/ - Overview, Program Settings, Care Center, extended view

## Roadmap (not implemented yet)
- Circulation pump control over Modbus RTU: on/off, numeric frequency setpoint, frequency read-back.
  Test rig bus (from the legacy LabVIEW program): 9600 baud, 8 data bits, no parity, 2 stop bits, 1000 ms timeout,
  2 retries, 500 ms polling. Slave IDs: VFD large 10, VFD small 11, analog input module 8, digital input module 64.
  The VFD register map still has to be confirmed (bus sniffer or VFD manual).
- Flow rate (Darkont) and pressure sensors upstream / downstream of the filter (differential pressure); the legacy program
  appears to read pressures via the analog input module and flow via a pulse counter - to be confirmed.
- Export of measured characteristics (flow-pressure drop curves, separation efficiency) to txt files for plotting.
- Feed pump, flow meter and other module control.
