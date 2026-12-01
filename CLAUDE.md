# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A WebUSB UF2 flasher for RP2040/RP2350 devices in BOOTSEL mode, built for SidecarTridge products. Everything is plain HTML/CSS/JS with no build step, no dependencies, no package manager, and no automated tests. It is published by GitHub Pages from the `main` branch root at https://webflash.sidecartridge.com, with Cloudflare proxying in front. The `CNAME` file sets the custom domain; do not remove it.

- `index.html` — the production page. A 4-step wizard: detect the board, choose the firmware from the catalog, grant USB access and flash, done.
- `version.txt` — the installer version (`vX.Y.Z`), the name of its release branch and tag. `CHANGELOG.md` — what each version changed.
- `picotoolweb.html` — a developer page for sending raw PicoBoot commands (exclusive, exit XIP, get info, read, etc.) to a BOOTSEL device. **Not in use**: nothing links to it and it is not kept in step with the installer (its copied `PicoTool` predates the installer's batched, status-checked protocol). Keep it as a protocol reference (for example its GET_COMMAND_STATUS handling); do not review or fix it with the installer.
- `devices.json` — the firmware catalog, and the only copy the page reads. `DEVICES_JSON_URL` is the relative path `devices.json`, fetched from the same origin with a cache-busting `_ts` query param. The old S3 copy (`s3.eu-west-3.amazonaws.com/tosemulator.sidecartridge.com/devices.json`) was deleted on 2026-10-21; do not recreate it.
- `tools/check-devices.py` — validates `devices.json` (parses, required fields, unique ids, `device_type`, valid `datetime`, every `uf2_url` answers). Run it before every PR that touches the catalog: `python3 tools/check-devices.py` (add `--offline` to skip the URL checks).

**Naming in the catalog.** Hardware is "board revision N" ("board revision 3", "board revisions 1 and 2"), software is "firmware vX.Y.Z"; never a bare "v3" that could mean either. The Amiga product is the "Kickstart Multi ROM". Catalog `id`s keep their old spelling (`tosemulator-family-rev3`, `tos-emulator-v4-upgrade`, ...): they are identifiers, not text.

**Releasing firmware.** Only the `.uf2` binaries go to S3 (`tosemulator.sidecartridge.com`). The catalog changes here, by PR. Upload the binary first, then merge the PR that points to it, so the page never offers a file that does not exist yet.

**A bot also writes the catalog.** The release workflow of `sidecartridge/rp2-atarist-rpikb-booster` (`.github/workflows/release.yml`, job `webflash`) runs on every `v*` tag: its `webflash_devices.py` adds the keyboard emulator release and debug firmware at the top of `keyboardemulator-croissant-family` and `keyboardemulator-souffle-family`, then runs `python3 tools/check-devices.py devices.json` here and opens a PR from branch `ikbd-booster-<version>`. For each board and kind it copies the first entry whose `id` starts with `keyboardemulator-<board>-release` or `-debug` and replaces `id`, `version`, `datetime` and `uf2_url`; it skips a family that already lists the `version`. It rewrites the whole file as `json.dumps(data, indent=2, ensure_ascii=False)` plus a newline, which is the file's exact form today, so its PRs touch only the new entries. Keep it that way: renaming those two family ids, breaking the `keyboardemulator-<board>-<release|debug>-...` id pattern, listing an older entry before the newest, formatting `devices.json` any other way (every bot PR would reformat the file), or changing `check-devices.py`'s arguments or exit codes means changing `webflash_devices.py` there too.

`AGENTS.md` also holds project conventions (single file, plain JS, inline CSS, ASCII text, picotool-style ROM protocol). Keep it in sync with changes here.

## Running and testing

There is no build. Open the HTML file in a Chromium-based browser (Chrome, Edge, Brave). WebUSB is not available on Firefox/Safari, and the page hides the flashing UI and shows manual-install instructions there (`enforceBrowserSupport`, `manualOnly`).

Serve it over HTTP: the page fetches `devices.json` with a relative URL, which Chromium blocks on `file://`, so opening the file directly shows the page but no catalog.

```
python3 -m http.server 8000
```

There is no committed test suite and nothing to lint. Changes are checked in headless Chrome against a mocked `navigator.usb` that follows the bootrom sources (kept with the local planning notes), and once per release on physical RP2040 and RP2350 boards in BOOTSEL mode: the process log shows load, erase, write, (verify), reboot.

## Architecture of the installer

All logic lives in one `<script>` block at the bottom of `index.html`.

**Wizard state.** Module-level `let` variables (`uf2`, `firmwareMeta`, `detectedMcu`, `grantedUsbDevice`, `bootselDetected`, `awaitingPostFlashConfirm`, ...) drive the UI. `setStepState`/`setStepHeader` (status in `.step-header .step-status`) move between steps and `updateFlashEnabled` recomputes button enablement from that state. Rules the code keeps:
- A loaded image belongs to the selection it was loaded for: any family or firmware change calls `dropLoadedImage` (back to step 2). `renderFamilies` keeps the selected family when it re-renders for the same chip.
- `navigator.usb` `connect`/`disconnect` keep the state live. Unplugging the board in use with a firmware loaded keeps the firmware and the MCU for the next board; without a firmware (or mid-flash) it resets to step 1. Unplugging a board the page is not using changes nothing. A board of the same MCU plugged in while a firmware is loaded is ready at step 3; connect events only report permitted devices, so it needs no Grant. A board of the other chip is refused while a firmware is loaded (`HELP.wrongBoard`), on connect, on Grant and by "next board".
- After a flash: "Flash this firmware on the next board" (`nextBoard`) keeps the firmware and takes a permitted board of the same MCU that is already plugged in; "Choose a different firmware" (`chooseDifferentFirmware`, also a link in step 3) drops the image and goes to step 2 for the connected board or step 1 without one, without reloading. Chrome keeps WebUSB grants per USB serial: every RP2040 bootrom reports the same serial (the next board is already permitted), every RP2350 a per-chip one (each new board needs Grant once).
- `awaitingPostFlashConfirm` is set before the reboot command, so the expected disconnect does not reset the wizard.

**Busy locks.** `detectingMcu`, `loadingFirmware`, and `flashingActive` mark a running process. `updateFlashEnabled` disables every control that must not run twice while they are set (Flash also while loading or detecting, Grant while detecting), handlers early-return on them, and the `connect` listener ignores devices while busy. `setSelectionLocked` disables family, firmware and Load during a flash or drive copy, and both snapshot the image and firmware they start with. Shortcuts press the same controls, so they obey the locks. A `beforeunload` prompt guards a running flash. Any new long-running action needs a flag here.

**Helper box.** `setHelp(HELP.<key>)` sets the `#helper` text above the progress bar. Every state transition (detect, download, grant, flash, copy, unplug, done, each failure) calls it, so new states or error paths should add a `HELP` entry. `helpForFlashError` picks Windows-specific advice when the error mentions `claimInterface`.

**MCU detection and catalog filtering.** Device identity comes from USB PID (`PICOBOOT_PID_RP2040` = 0x0003, `PICOBOOT_PID_RP2350` = 0x000F, vendor 0x2E8A). `isBootselCandidate` accepts only those PIDs (a board running its application also has vendor 0x2E8A), and the chooser filters list only them. `renderFamilies`/`renderFirmwares` only show catalog entries whose `device_type` matches `detectedMcu`. The flash handler re-checks that the connected device, detected MCU, and selected firmware all agree before touching flash. A failed catalog download clears `deviceCatalogPromise` and is retried by `applyDetectedMcu` on the next detection. Firmware downloads go through `fetchWithIdleTimeout` (aborted after 30 s without data).

**Catalog format.** `devices.json` is `{ families: [ { id, name, description, image, firmwares: [ { id, name, description, device_type: "RP2040"|"RP2350", datetime, version, uf2_url, post_install_html } ] } ] }`. `post_install_html` is rendered after a successful flash through `sanitizeAllowedHtml`, which allows only a/b/br/em/i/li/ol/p/strong/u/ul and http(s) hrefs. Add new firmware by appending an entry with a unique `id` and the correct `device_type`.

**UF2 handling.** `parseUF2(buf, onProgress, mcu)` runs every check that can reject an image at Load, before anything is erased: magic numbers; per family every block number present; only the families in `UF2_FAMILIES[mcu]` (a file with other families keeps the matching ones); every flash block 256-byte aligned inside `FLASH_BASE`..`FLASH_END`; picotool's RP2350-E10 block (absolute family, block 0 of 2, 0xEF payload) skipped. Each block is kept as its full 256-byte payload (the bootrom programs whole pages; its drive copy does the same). It yields `{ blocks, ranges }` where `ranges` are the 4 KB-aligned erase ranges. It runs synchronously (a 32 MB image takes about 150 ms): no `setTimeout` yields, which hidden tabs throttle to about one per second.

**Flash sequence** (the `flashBtn` handler): open device, `findIface` (prefers the second listed interface if it is vendor-class 0xFF with bulk in/out, else scans all), then `PicoTool`: `reset` (control transfer 0x41), `exclusiveAccess(1)` (a failure is logged, then `reset` and continue), `exitXip`, optional erase of `splitEraseRanges` (up to `ERASE_CHUNK` = 64 KB per command, timeout 5 s + 0.5 s per sector), `write` of `buildSegments` (contiguous blocks joined into up to `XFER_CHUNK` = 32 KB per command, 10 s timeout), `checkStatus` after the last write, optional verify via `read` of the same segments, then `rebootToApp`, then step 4 (`showFlashSuccess(meta)`, or `HELP.doneNoReboot` when the reboot failed). Few large commands matter: a hidden or covered window lowers the renderer's priority, so each USB round trip costs more, and the old one-command-per-page protocol crawled there. picotool sends even larger batches. RP2350 uses `CMD_REBOOT2` (0x0A); RP2040 uses `CMD_REBOOT` with `pc=0, sp=SRAM_END`. Only WebUSB's own disconnect errors (NetworkError, NotFoundError, AbortError, "disconnected") count as a successful reboot (`isExpectedDisconnectError`). `claimInterface` has a 3 s timeout and a failed `reset` is logged and skipped rather than aborting. The device is closed in `finally` whenever it was opened.

**Drive-copy fallback** (`flashViaDrive`, Windows only). WebUSB on Windows needs the vendor interface bound to WinUSB with a DeviceInterfaceGUID, which the RP2040 bootrom never sets up (and an RP2350 can lose through a stale driver). So on Windows, when `showDirectoryPicker` exists, step 3 also offers copying the raw `uf2Bytes` to the BOOTSEL mass-storage drive the user picks, in 64 KB chunks via the File System Access API. `checkBootselDrive` requires `INFO_UF2.TXT` ("UF2 Bootloader ...") and a Board-ID that fits the chip (RPI-RP2 on RP2040, fixed in its ROM; anything else on RP2350, whose Board-ID is OTP white-label text). The bootrom reboots as soon as the last block lands, so an error on `close()` or on the final chunk counts as success. Both paths end in `showFlashSuccess`.

**Cookie banner and analytics.** The block before `</head>` is the same as `../magic-c-builder/src/consent.html`: orestbida/cookieconsent v2.9.2 (MIT) inlined verbatim, and the sidecartridge.com GA4 property `G-6VT9RXTJ2N` as a `type="text/plain" data-cookiecategory="analytics"` script, so it runs only after consent and only loads gtag on `*.sidecartridge.com`. On sidecartridge.com hosts `cookie_domain` is `sidecartridge.com`, so the `cc_cookie` choice is shared with the main site. `<body class="c_darkmode">` gives the banner its dark theme; a small script toggles that class with `prefers-color-scheme` so the banner matches the page. The "Cookies" link (`data-cc="c-settings"`) at the bottom of `#app` reopens the settings.

**PicoBoot framing** (`PicoTool.runCmd`): 32-byte command packet — magic 0x431fd10b, incrementing token, cmd id, cmd size, 16-bit reserved, 32-bit transfer length, then command args. Commands with bit 7 set (e.g. read 0x84) are device-to-host and are followed by a zero-length OUT ack; others are followed by a 64-byte IN status read. Every USB transfer is wrapped in `withTimeout` so a stalled device never hangs the page. WebUSB reports a stall as a result, not an error: `expectOk` checks every transfer's status, names the bootrom error from GET_COMMAND_STATUS (control 0x42, 16 bytes, as picotool reads it) and throws; directions that stalled are recorded and `reset` clears their host-side halt (`clearHalt`) before sending 0x41, as picotool's `picoboot_reset` does. From the bootrom sources: RP2350 halts both endpoints on any failed command; RP2040 halts only the stream endpoint on a failed write or read (seen as a stall on the next command, hence `checkStatus` after the last write) and acknowledges a failed erase as OK (undetectable; the UF2 checks are the guard).

**Progress bar phases.** `setProgressMode` toggles CSS classes `progress-load` (blue), `progress-erase` (red), `progress-write` (green), `progress-verify` (violet); each phase starts the bar at 0 and ends it at 100. The bar is drawn as a strip of flash blocks (repeating gradients on the `<progress>` element). Keep these color semantics when adding phases.

**Look.** One `<style>` block of tokens on `:root` (ink `#0d042b` on cream `#fdfcf9`, surfaces, borders, phase colors), redefined under `prefers-color-scheme: dark` with the SidecarTridge dark palette. DM Sans and Fira Mono are inlined as base64 `@font-face` data (OFL) so the page stays one file with no new third-party requests. The flash console (`.console`: helper text, file name, bar, log) stays ink in both themes. `body.manual-only` (no WebUSB) hides the progress and log. A viewport meta tag makes phones lay the page out at their width.

**Keyboard.** One `keydown` handler. Enter runs `stepMainControl(activeStepEl())` (in the family list it moves to the firmware list, in the firmware list it presses Load); single keys press the control that shows them (`data-key` on buttons, drawn by CSS `::after` so `updateFlashLabel` can rewrite the Flash label; `<kbd>` elsewhere); `?` opens the `#keyHelp` dialog. Ignored with Ctrl/Cmd/Alt, on key repeat (a repeated Enter is also cancelled so a focused button cannot run twice), while `#keyHelp` or the cookie settings (`show--settings`) is open, for keys inside the cookie UI, and for letters while a list has the focus. `press` only clicks a shown, enabled control. A keydown counts as the user gesture `requestDevice` and `showDirectoryPicker` need. `setStepState` focuses the opened step's main control; Load, Grant, a ready next board, "next board" and "Choose a different firmware" (firmware list) move the focus too. Any new action needs a key, a hint and a line in `#keyHelp` and the README.

**Process log.** `log()` appends a text node per line, keeps the last `LOG_MAX_LINES` (3,000) and scrolls once per animation frame; rewriting the whole log and reading `scrollHeight` per line cost seconds per flash in long sessions.

## Planning backlog (`docs/`)

`docs/epics/` holds the local planning notes, the same procedure as the sibling repositories (`../gemdrive-game-patches`, `../rp2-atarist-rpikb`, `../sidecartridge-microfirmwares-store`): `ITERATIONS.md` is the plan and its order; `EPIC-NN-<slug>/epic.md` and `STORY-NN-<slug>.md` hold the work (tasks are the checkboxes); `DECISIONS.md` holds the `D-NN` decisions and `C-NN` constraints; `STATUS.md` is generated by `./docs/epics/cockpit.sh`, run after editing any epic or story. The rules are in `docs/epics/README.md`: one epic at a time, each ending in a checkpoint where Diego reviews the diff and the evidence gathered without hardware (devices are tested once, at the release gate); a task is checked only when it was observed; nothing is committed until Diego says so. **The whole `docs/` tree is git-ignored** and lives only on this Mac. GitHub Pages publishes the repository root, so a committed `docs/` would be public.

- **Never name an epic, story, iteration, task, decision or constraint in anything that is committed**: code comments, documentation, `devices.json`, commit messages, PR titles and descriptions. `EPIC-03 STORY-01` or `D-17` tells a reader of this repository nothing and cannot be looked up. Write what the change does and why. Epic branch names (`epic/NN-<slug>`, see the release workflow) are the one exception; other branches are named for what they do (`catalog-board-revision-4`).
- **Never reference a path under `docs/`** from anything that ships.
- Traceability runs the other way: once work lands, record the commit hash and PR number in the story's notes.
- Before every PR, `git grep -nIiE "EPIC-|STORY-|docs/epics|\b[CD]-[0-9]{2}\b" -- ':!CLAUDE.md' ':!AGENTS.md' ':!.gitignore'` comes back empty.

## Release workflow

These rules apply to every new version of the installer (the same procedure as `../rp2-atarist-rpikb-booster` and `../rp2-atarist-rpikb`):

- **A version starts with a release branch.** Create `release/vX.Y.Z` from `main`, where `vX.Y.Z` is exactly what `version.txt` will contain for that release.
- **One branch per epic, cut from the release branch**, named `epic/NN-<slug>`. All work for the epic is committed there, including the `version.txt` bump in the first epic of a release.
- **An epic's pull request targets `release/vX.Y.Z`, never `main`.** Merging to `main` deploys the live site, so untested installer code must not reach it. An epic is merged after Diego has approved its diff and the evidence gathered without hardware; the hardware checks for the whole version run once, at the release gate, on the release branch.
- **Catalog-only changes are the exception.** New firmware entries in `devices.json` (including the keyboard emulator release bot's `ikbd-booster-<version>` PRs) keep going to `main` by their own PR, because they must go live with the firmware. The release branch takes them in by merging `main` before the release gate.
- **`main` receives the release branch once**, when the whole version is verified at the release gate. Only then is the tag pushed (`git tag vX.Y.Z && git push origin vX.Y.Z`).
- Pull requests are merged with merge commits. Commit only after Diego has approved the working-tree diff; push, tag, open and merge pull requests only when he asks.

---

## Working style

These behavioral guidelines bias toward caution over speed. For trivial tasks, use judgment.

### 1. Think before coding

Before implementing:
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

### 2. Simplicity first

Minimum code that solves the problem. Nothing speculative.
- No features beyond what was asked.
- No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.

Ask: "Would a senior engineer say this is overcomplicated?" If yes, simplify.

### 3. Surgical changes

Touch only what you must. Clean up only your own mess.
- Don't "improve" adjacent code, comments, or formatting.
- Don't refactor things that aren't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it — don't delete it.
- When your changes orphan an import/variable/function, remove it. Don't remove pre-existing dead code unless asked.

The test: every changed line should trace directly to the user's request.

### 4. Goal-driven execution

Define success criteria. Loop until verified.
- "Add validation" → "Write tests for invalid inputs, then make them pass"
- "Fix the bug" → "Write a test that reproduces it, then make it pass"
- "Refactor X" → "Ensure tests pass before and after"

For multi-step tasks, state a brief plan with a verification check per step.

### 5. No AI attribution

Never add AI-tool attribution to commits, PR descriptions, code comments,
docs, or any other artifact. This means **no**:
- "Generated with Claude Code", "Co-authored by Claude", "Made with ChatGPT",
  or any similar phrasing.
- `Co-Authored-By: Claude …`, `Co-Authored-By: ChatGPT …`, or any other
  AI co-author trailer.
- "AI-assisted", "written with the help of an LLM", etc., as comments or
  changelog entries.

Write the message as the human author. Do not mention AI tools used to
produce the work.

<!-- imported-from: codex:project:instructions -->
## Conventions (from AGENTS.md)

- Keep everything in a single HTML file when possible; plain JavaScript, no build step, inline CSS is fine.
- Favor ASCII text in edits.
- Use the Pico ROM vendor protocol (picotool-style) as the flashing path. The mass-storage drive copy exists only as the Windows driver-free fallback above; do not make it the default or extend it to other platforms without asking.
- Keep timeouts on every USB transfer. The erase step stays optional and user-controlled.
