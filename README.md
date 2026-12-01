# rp-webusb-picoflash

A WebUSB firmware installer for SidecarTridge products built on RP2040 and RP2350 microcontrollers in BOOTSEL mode.

This project runs fully in the browser (Chromium-based only) and flashes through the ROM vendor protocol (picotool-style). On Windows it also offers copying the UF2 to the BOOTSEL drive as a fallback when WebUSB cannot claim the device.

## Features

- Detects the connected MCU (RP2040 or RP2350) and shows only the firmware built for it.
- Firmware catalog (`devices.json`), downloaded in the browser (no helper app).
- Optional erase before write (on by default) and optional verify after write.
- Progress feedback with color phases: load (blue), erase (red), write (green).
- Shows manual-install instructions on browsers without WebUSB.
- Simple UI and plain JavaScript (no build step).

## Requirements

- A Chromium-based browser: Chrome, Edge, or Brave.
- A RP2040 or RP2350 device in BOOTSEL mode.
- WebUSB enabled (default on desktop Chromium).

The installer is hosted at https://webflash.sidecartridge.com (GitHub Pages behind Cloudflare).

## Usage

1. Open https://webflash.sidecartridge.com in a Chromium-based browser.
2. Put the device into BOOTSEL mode, plug it in, and click **Detect MCU** (step 1).
3. Pick the product and firmware, then click **Load firmware** (step 2).
4. Click **Grant USB access**, select the device in the WebUSB dialog, then click **Flash** (step 3). On Windows, **Copy to BOOTSEL drive** is the alternative if flashing over WebUSB fails.
5. Follow the post-install notes shown when flashing finishes (step 4).

## Notes

- BOOTSEL mode is required for ROM flashing.
- If reboot fails at the end, unplug/replug the device.

## Development

There is no build and no dependencies. Serve the folder over HTTP, because the page loads `devices.json` with a relative URL that Chromium blocks on `file://`:

```
python3 -m http.server 8000
```

Then open http://localhost:8000 in a Chromium-based browser.

- `index.html` - the installer.
- `devices.json` - the firmware catalog. Check it before opening a PR: `python3 tools/check-devices.py` (add `--offline` to skip the download checks).
- `picotoolweb.html` - a developer page for sending raw PicoBoot commands to a BOOTSEL device.

## License

See `LICENSE`.
