# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

MicroPython firmware for the Pimoroni Enviro range (Indoor, Grow, Weather, Urban) — battery-powered Pico W boards that wake on an RTC alarm, take a sensor reading, optionally upload it, and go back to sleep. There is no build step, no test suite, and no linter: the `.py` files are copied verbatim onto the device's filesystem.

Code runs on MicroPython on an RP2040, not CPython. It cannot be run or imported on a dev machine — most modules import `machine`, `pimoroni_i2c`, and board-specific C modules (`breakout_bme68x`, `pcf85063a`, …) that only exist in the Pimoroni MicroPython build. Verification means flashing to hardware.

## Commands

```bash
pip3 install mpremote        # one-time
./install-on-device-fs       # copy main.py, enviro/, phew/ to the attached board
```

`install-on-device-fs` fails if another program holds the serial port (Thonny). The `phew` submodule must be checked out first (`git submodule update --init`) — on a fresh clone it is empty and the copy steps for it report `failed!` while the rest of the install appears to succeed.

CI (`.github/workflows/release-zip.yml`) only packages: it builds a `.zip` of the source tree and, via `dir2uf2` + `uf2-manifest.txt`, a filesystem `.uf2` and a combined firmware+filesystem `.uf2`. The MicroPython version is pinned in the workflow's `FIRMWARE_NAME`/`FIRMWARE_URL` env vars.

**When adding files or directories, update both `uf2-manifest.txt` and `install-on-device-fs`** — neither globs the tree; both list paths explicitly, and a file missing from them simply won't reach the device.

## Architecture

### Execution model: one reading per boot

`main.py` is the whole application lifecycle, top to bottom, and it always ends in `enviro.sleep()` (or `halt()`). There is no main loop. `sleep()` sets an RTC alarm, then drops `HOLD_VSYS_EN_PIN` to cut its own power; the next alarm re-runs `main.py` from scratch. On USB power the board can't actually power down, so `sleep()` busy-waits for the alarm flag and then `machine.reset()`s to emulate the same cycle. Anything that must persist across readings has to be a file on the flash filesystem.

`documentation/developer-guide.md` has a mermaid flowchart of this boot sequence.

### `enviro/__init__.py` — module-level side effects at import

Importing `enviro` *does things*, in order: holds VSYS_EN high (must be first, or the board dies mid-boot), scans I2C to detect the board model, sets up the activity LED, checks whether provisioning is needed, syncs the RP2040 RTC from the PCF85063A. If provisioning is needed it imports `enviro.provisioning`, **which never returns** — it starts an access point and web server and takes over the process. Adding imports or work near the top of this file is riskier than it looks.

### Board detection and dispatch

`model` is inferred at import from the I2C device scan (address 56 → indoor, 35 + pump3 pin state → grow/weather, else urban). `get_board()` maps it to `enviro/boards/<model>.py`. Each board module exposes `get_sensor_readings(seconds_since_last, is_usb_power)` and optionally `startup(reason)` and `check_trigger()` — duck-typed via `hasattr`, not a base class. Boards import `i2c` and `config` from `enviro`.

### Destinations

`enviro/destinations/<name>.py`, selected by `config.destination` and imported dynamically by name in `upload_readings()`. Each exposes `log_destination()` and `upload_reading(reading)` returning one of the `UPLOAD_*` constants from `enviro/constants.py`. The status is meaningful control flow, not just logging: `UPLOAD_RATE_LIMITED` and `UPLOAD_LOST_SYNC` write `reattempt_upload.txt` and re-sleep for a minute; `UPLOAD_LOST_SYNC` also deletes `sync_time.txt` to force an NTP resync next boot; `UPLOAD_SKIP_FILE` leaves the cache file and continues; `UPLOAD_FAILED` aborts the whole run.

### Data flow and on-device files

With a destination configured, each reading is written as a JSON file to `uploads/`; once `cached_upload_count() >= config.upload_frequency`, wifi comes up and files are uploaded and deleted one by one. With no destination, readings append to `readings/YYYY-MM-DD.csv`. Uploading only when the cache fills is a power decision — wifi is the dominant battery cost.

Device-side state files: `config.py` (generated, gitignored), `uploads/`, `readings/`, `last_time.txt`, `sync_time.txt`, `reattempt_upload.txt`, `log.txt`.

### Config

`enviro/config_template.py` is copied to `config.py` on first provisioning; provisioning rewrites values in place, preserving the file's comments and line order. Firmware upgrades leave old `config.py` files missing newer keys, so **new config settings must also be added to `add_missing_config_settings()` in `enviro/config_defaults.py`** with a default — the rest of the code accesses `config.x` directly and will raise `AttributeError` otherwise.

### Provisioning

`enviro/provisioning.py` runs a phew web server + catch-all DNS as a captive portal, serving the step templates in `enviro/html/`. Entered when the button is held ~3s at boot, or `config.py` is missing/corrupt/`provisioned = False`.

### phew

`phew/` is a git submodule of a separate upstream repo (pimoroni/phew) — the HTTP server, catch-all DNS, templating, NTP, and logging used by provisioning. Treat it as a vendored dependency: fix things in enviro rather than editing under `phew/`, since changes there aren't part of this repo's history. Note the doubled path — `phew/__init__.py` is a thin re-export shim and the real modules are in `phew/phew/`; both levels are copied to the device.

## Conventions

- Two-space indent throughout.
- Logging is phew's `logging`; the prefix convention is meaningful in the log file — `>` for a top-level step, `  -` for a sub-step, `!` for errors. `log.txt` self-truncates at ~11KB down to ~8KB, so don't rely on it for long-run history.
- `phew.remote_mount` guards code that can't work under `mpremote` with a mounted host filesystem (`os.statvfs`, `machine.reset()`).
- `ENVIRO_VERSION` in `enviro/constants.py` is the firmware version.
