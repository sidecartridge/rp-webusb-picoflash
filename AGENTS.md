# AGENTS.md

## Project scope
This project is the `rp-webusb-picoflash` utility page. It provides a WebUSB UF2 flasher for RP2040 and RP2350 BOOTSEL ROM in a single `index.html`, with a firmware catalog in `devices.json`.

## Coding style
- Prefer minimal dependencies; keep everything in a single HTML file when possible.
- Use plain JavaScript (no build step).
- Keep UI simple; inline CSS is acceptable.
- Favor ASCII text in edits.

## WebUSB flasher notes
- Use the Pico ROM vendor protocol (picotool-style), not raw UF2 to MSC bulk endpoints.
- Exception: on Windows only, step 3 also offers copying the UF2 to the BOOTSEL drive (`flashViaDrive`), because WebUSB there needs a WinUSB driver the RP2040 bootrom never sets up. Keep it as a fallback; do not make it the default or extend it to other platforms without asking.
- Required flow: request device, open, claim vendor interface, reset, exclusive access, exit XIP, erase, write, reboot.
- Progress feedback is expected for: load (blue), erase (red), write (green).
- Keep timeouts on USB transfers to prevent hangs.
- The erase step should be optional (user-controlled).

## Firmware catalog
- `devices.json` is the only catalog copy; the page fetches it from the same origin. Do not recreate the old S3 copy.
- Run `python3 tools/check-devices.py` before every PR that touches the catalog (`--offline` skips the URL checks).
- Hardware is "board revision N", software is "firmware vX.Y.Z"; never a bare "v3". The Amiga product is the "Kickstart Multi ROM". Catalog `id`s keep their old spelling.
- Releasing: upload the `.uf2` to S3 first, then merge the catalog PR that points to it.

## Files of interest
- `index.html` - the installer.
- `devices.json` - the firmware catalog.
- `tools/check-devices.py` - catalog validator.
- `picotoolweb.html` - developer tool for raw PicoBoot commands; copies (does not import) the installer's USB code.
- `CNAME` - custom domain for GitHub Pages; do not remove.

## Testing
- Serve over HTTP (`python3 -m http.server 8000`); `file://` cannot load `devices.json`.
- Manual test only: use Chromium, BOOTSEL mode device, verify load/erase/write/reboot logs.
