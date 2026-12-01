# rp-webusb-picoflash

A WebUSB firmware installer for SidecarTridge products built on RP2040 and RP2350 microcontrollers in BOOTSEL mode. Version: see `version.txt`; changes: `CHANGELOG.md`.

This project runs fully in the browser (Chromium-based only) and flashes through the ROM vendor protocol (picotool-style). On Windows it also offers copying the UF2 to the BOOTSEL drive as a fallback when WebUSB cannot claim the device.

## Features

- Detects the connected MCU (RP2040 or RP2350) and shows only the firmware built for it.
- Firmware catalog (`devices.json`), downloaded in the browser (no helper app).
- Checks each firmware file before anything is erased: every block present, built for the detected chip, aligned and inside the flash.
- Optional erase before write (on by default) and optional verify after write; a warning when both are off.
- Keeps its speed with the window in the background: erase, write and verify use few, large USB commands.
- Reports a command the board rejects instead of finishing with a false success.
- Flashes a batch of boards with the same firmware without reloading it, and offers a different firmware without reloading the page.
- Works from the keyboard alone.
- Progress feedback with color phases: load (blue), erase (red), write (green), verify (violet).
- Light and dark themes (follows the system), usable on a phone for the manual-install path.
- Shows manual-install instructions on browsers without WebUSB.
- Plain JavaScript in one HTML file (no build step).

## Requirements

- A Chromium-based browser: Chrome, Edge, or Brave.
- A RP2040 or RP2350 device in BOOTSEL mode.
- WebUSB enabled (default on desktop Chromium).

The installer is hosted at https://webflash.sidecartridge.com (GitHub Pages behind Cloudflare).

## Usage

1. Open https://webflash.sidecartridge.com in a Chromium-based browser.
2. **Detect the board**: put the device into BOOTSEL mode, plug it in, and click **Detect MCU**.
3. **Choose the firmware**: pick the family and the firmware, then click **Load firmware**.
4. **Flash**: click **Grant USB access**, select the device in the browser dialog, then click **Flash**. Keep the board plugged in until step 4. On Windows, **Copy to BOOTSEL drive** is the alternative if flashing over WebUSB fails; pick the drive named RPI-RP2 or RP2350.
5. **Done**: follow the notes for the firmware, then choose:
   - **Flash this firmware on the next board**: the firmware stays loaded; plug in the next board in BOOTSEL mode and click Flash. A new RP2350 board needs **Grant USB access** once (its USB serial number is unique per chip); RP2040 boards do not.
   - **Choose a different firmware**: back to the firmware choice for the connected board, without reloading the page.

A board of the other chip is refused while a firmware is loaded, with a message saying why.

## Keyboard shortcuts

**Enter** runs the current step: Detect MCU, Load firmware, Grant USB access or Flash, then Flash this firmware on the next board. In the family list Enter moves to the firmware list, and in the firmware list it loads. Focus moves to the next step by itself, so Enter alone can carry a whole flash.

| Key | Action |
| --- | --- |
| D | Detect MCU |
| S | Go to the family and firmware lists (type or use the arrow keys to pick) |
| L | Load firmware |
| G | Grant USB access |
| F | Flash |
| E, V | Erase before write, Verify after write: on or off |
| N | Flash this firmware on the next board |
| C | Choose a different firmware |
| B | Copy to BOOTSEL drive (Windows) |
| O | Show or hide the process output |
| ? | List the shortcuts (Esc closes it) |

Shortcuts do nothing while a step is running, while a list has the focus (letters pick an entry there), with Ctrl, Cmd or Alt held, or while the cookie settings are open.

## Notes

- BOOTSEL mode is required for ROM flashing.
- If the board does not restart by itself at the end, the page says so: unplug and replug it.
- The browser asks before leaving the page while a flash runs.

## Development

There is no build and no dependencies. Serve the folder over HTTP, because the page loads `devices.json` with a relative URL that Chromium blocks on `file://`:

```
python3 -m http.server 8000
```

Then open http://localhost:8000 in a Chromium-based browser.

- `index.html` - the installer.
- `devices.json` - the firmware catalog. Check it before opening a PR: `python3 tools/check-devices.py` (add `--offline` to skip the download checks).
- `version.txt`, `CHANGELOG.md` - the installer version and its changes.
- `picotoolweb.html` - a developer page for sending raw PicoBoot commands to a BOOTSEL device. It is not linked from the installer and not maintained with it; it stays as a protocol reference.

New installer versions are built on a `release/vX.Y.Z` branch and reach `main` (and the live site) once, after checks on real boards; see CLAUDE.md, Release workflow.

## License

See `LICENSE`.
