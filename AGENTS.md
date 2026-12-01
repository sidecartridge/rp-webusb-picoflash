# AGENTS.md

## Project scope
This project is the `rp-webusb-picoflash` utility page. It provides a WebUSB UF2 flasher for RP2040 and RP2350 BOOTSEL ROM in a single `index.html`, with a firmware catalog in `devices.json`. The version is in `version.txt`, its changes in `CHANGELOG.md`.

## Coding style
- Prefer minimal dependencies; keep everything in a single HTML file when possible.
- Use plain JavaScript (no build step).
- Keep UI simple; inline CSS is acceptable.
- Favor ASCII text in edits.

## WebUSB flasher notes
- Use the Pico ROM vendor protocol (picotool-style), not raw UF2 to MSC bulk endpoints.
- Exception: on Windows only, step 3 also offers copying the UF2 to the BOOTSEL drive (`flashViaDrive`), because WebUSB there needs a WinUSB driver the RP2040 bootrom never sets up. Keep it as a fallback; do not make it the default or extend it to other platforms without asking.
- Required flow: request device, open, claim vendor interface, reset, exclusive access, exit XIP, erase, write, (verify), reboot.
- Batch the protocol: erase up to 64 KB and write/read up to 32 KB per command. One command per page made flashing crawl in a hidden or covered window (each USB round trip costs more there).
- Check every transfer's status (WebUSB returns a stall, it does not throw), name the bootrom error from GET_COMMAND_STATUS, and clear a stalled endpoint's host-side halt before the next reset, as picotool does.
- Reject a bad image at Load, before erasing: every block per family, a family the MCU accepts, aligned blocks inside the flash.
- No `setTimeout(0)` yields in long loops: hidden tabs throttle chained timers.
- Progress feedback is expected for: load (blue), erase (red), write (green), verify (violet).
- Keep timeouts on USB transfers to prevent hangs.
- The erase step should be optional (user-controlled).

## UI notes
- Styles are tokens on `:root` with a dark set under `prefers-color-scheme`; brand fonts are inlined; one ink flash console.
- After a flash: "Flash this firmware on the next board" and "Choose a different firmware" (no page reload). A board of the other chip is refused while a firmware is loaded.
- Every action has a single-key shortcut shown on its control and listed in the `?` dialog and the README; Enter runs the current step. New actions need the same.

## Firmware catalog
- `devices.json` is the only catalog copy; the page fetches it from the same origin. Do not recreate the old S3 copy.
- Run `python3 tools/check-devices.py` before every PR that touches the catalog (`--offline` skips the URL checks).
- Hardware is "board revision N", software is "firmware vX.Y.Z"; never a bare "v3". The Amiga product is the "Kickstart Multi ROM". Catalog `id`s keep their old spelling.
- Releasing: upload the `.uf2` to S3 first, then merge the catalog PR that points to it.
- The release workflow of `rp2-atarist-rpikb-booster` also writes the catalog: on each `v*` tag its `webflash_devices.py` adds the keyboard emulator firmware to `keyboardemulator-croissant-family` and `keyboardemulator-souffle-family`, runs `tools/check-devices.py devices.json` and opens a PR here. It copies the first entry whose id starts with `keyboardemulator-<board>-release`/`-debug` and rewrites the file as `json.dumps(indent=2, ensure_ascii=False)` plus a newline (the file's exact form today). Do not rename those families, break that id pattern, list an older entry before the newest, format `devices.json` another way, or change the checker's arguments or exit codes without updating that script.

## Planning backlog
- `docs/epics/` (iterations, epics, stories, decisions, `cockpit.sh`) is git-ignored and local only; GitHub Pages would publish it otherwise. Rules are in `docs/epics/README.md`.
- Never name an epic, story, iteration, decision (`D-NN`) or constraint (`C-NN`), or a `docs/` path, in anything committed: code, docs, `devices.json`, commit messages, PRs. Epic branch names (`epic/NN-<slug>`) are the one exception. Check before a PR: `git grep -nIiE "EPIC-|STORY-|docs/epics|\b[CD]-[0-9]{2}\b" -- ':!CLAUDE.md' ':!AGENTS.md' ':!.gitignore'` comes back empty.

## Release workflow
- A version starts with `release/vX.Y.Z` cut from `main` (`vX.Y.Z` = `version.txt`); each epic gets `epic/NN-<slug>` cut from it, and the `version.txt` bump is the first epic's first change.
- Epic PRs target `release/vX.Y.Z`, never `main` (merging to `main` deploys the live site). Catalog-only `devices.json` PRs, including the release bot's, still go to `main`; the release branch merges `main` before the release gate.
- `main` receives the release branch once, after the release gate's hardware checks; then the `vX.Y.Z` tag is pushed. Merge commits for PRs; commit, push, tag and merge only when Diego asks.

## Files of interest
- `index.html` - the installer.
- `devices.json` - the firmware catalog.
- `tools/check-devices.py` - catalog validator.
- `version.txt`, `CHANGELOG.md` - installer version and changes.
- `picotoolweb.html` - developer page for raw PicoBoot commands. Not in use and not kept in step with the installer; a protocol reference only.
- `CNAME` - custom domain for GitHub Pages; do not remove.

## Testing
- Serve over HTTP (`python3 -m http.server 8000`); `file://` cannot load `devices.json`.
- No committed test suite. Changes are checked in headless Chrome against a mocked `navigator.usb` that follows the bootrom sources, and once per release on real RP2040 and RP2350 boards (load/erase/write/verify/reboot in the log).
