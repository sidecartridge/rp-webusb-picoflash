# Changelog

## v1.0.0 - unreleased

The first versioned release of the installer.

### Flashing
- Erase in commands of up to 64 KB and write and read in commands of up to 32 KB instead of one command per 4 KB sector and per 256-byte page: about 1% of the USB round trips. Flashing keeps its speed with the window in the background or behind another app.
- The firmware file is no longer parsed with timer yields, which a hidden tab slowed to about one per second.
- Every USB transfer's status is checked: a command the bootrom rejects stops the flash with the bootrom's reason instead of ending in a false success. A rejected command's endpoint halt is cleared before the next reset, as picotool does.
- Every UF2 block is programmed as its full 256-byte payload, as the bootrom's own drive copy does.
- Before anything is erased, the file must have every block of each family, a family the detected chip accepts, and every block aligned inside the flash. picotool's RP2350-E10 block is skipped.
- Step 4 comes after the reboot command; a board that did not restart is reported as such.
- A firmware download that receives no data for 30 s is aborted; a failed catalog download is retried on the next board detection.

### Wizard
- Changing the family or firmware drops a loaded image; the selection is locked while a flash runs, and the flash uses the image it started with.
- Flash this firmware on the next board, or choose a different firmware, without reloading the page. Unplugging a flashed board keeps the firmware for the next one; a board of the other chip is refused with the reason.
- Only BOOTSEL boards (USB PIDs 0x0003 and 0x000F) are detected or offered by the device chooser.
- The Windows drive copy only writes to a BOOTSEL drive (`INFO_UF2.TXT`) of the detected chip.
- The browser asks before leaving the page during a flash; a warning shows when Erase and Verify are both off.
- The process log keeps its last 3,000 lines and no longer slows long sessions down.

### Look and keyboard
- The SidecarTridge brand: DM Sans and Fira Mono (inlined), ink on cream, and a dark theme that follows the system. A numbered step track and one flash console whose progress bar fills flash blocks in the phase color.
- Works on a phone (viewport tag); the cookie banner follows the color scheme.
- Keyboard shortcuts: Enter runs the current step, focus follows the wizard, single keys for every action, `?` lists them.
