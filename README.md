# Sovereign Open Modules

FoxThrone Labs' first-party modules, open source and free for anyone to use.

These are the same modules that ship inside the [Sovereign](https://github.com/biohazard12) app. The app itself is closed source — the modules are not. A module is just scripts; publishing them gives away nothing about the app, and we'd rather you could read exactly what runs on your phone at boot.

## The modules

### Battery Guardian (`battery-guardian/`)
Applies your doze and background-process limits at every boot.

- Reads its config from `/data/media/0/Sovereign/battery_guardian.conf` (written by the Sovereign app; sensible defaults until then)
- Android 17 note: doze timings are applied through the `device_config` store (`device_idle` namespace), because `dumpsys deviceidle set-inactive-timeout` no longer exists
- Root boot scripts can't see `/sdcard` — the config lives under `/data/media/0`, the same place

### Sovereign Core (`sovereign-core/`)
The flagship module the Sovereign daemon plugs into. Stage 0:

- `post-fs-data.sh` — counts boot attempts so Rescue Guard can spot a boot that never completes; flags degraded mode after 3 failed boots
- `service.sh` — confirms boot completed and resets the counter, bootstraps a per-install auth token (generated on-device, never shipped), and launches `sovereignd` if the binary is present — otherwise it logs monitor-only mode and says so honestly

The `sovereignd` binary ships in a later stage.

## Installing

Three ways, your pick:

1. **In the Sovereign app** — both modules are listed in the Module Store and install through Sovereign's own module engine.
2. **The Sovereign way** — `sovereign-install.sh` (in `battery-guardian/`) extracts a module zip straight into `/data/adb/modules`, no module-manager UI needed:
   `su -c sh sovereign-install.sh <module.zip>`
3. **Any Magisk-format manager** — the folders follow the standard module layout (`module.prop` + boot scripts); zip a folder's contents and flash it the usual way.

Reboot after installing to activate.

## License

MIT — see [LICENSE](LICENSE). Use them, fork them, ship them in your own project. Credit is appreciated, not required beyond the license.

## Honesty note

Sovereign is built openly with AI help — the founder directs, the AI codes, and we say so on the label. These modules are part of that: what you see here is exactly what runs.
