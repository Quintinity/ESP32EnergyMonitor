# XIAO ESP32-C3 + rbAmp UI1 firmware (as tested)

ESPHome firmware for the Quintinity prototype (bench tests 12 Nov – 2 Dec 2026).
See [docs/xiao-rbamp-prototype.md](../../docs/xiao-rbamp-prototype.md) for the hardware
and wiring, and [docs/xiao-rbamp-test-log.md](../../docs/xiao-rbamp-test-log.md) for the
test results.

| File | Purpose |
| --- | --- |
| `rbamp-meter.yaml` | **Current firmware.** Runs its own WPA2 hotspot `Energy-Monitor`, with the dashboard at `http://energymonitor.local` / `http://192.168.4.1`. Includes the 5 A clamp scale fix. |
| `rbamp-meter-office-wifi.yaml` | Same meter, but joins an existing Wi-Fi network instead (the setup used until 2 Dec). |
| `live-chart.js` | Adds a pulsing "live" dot to the web page charts (loaded via `js_include`). |
| `EXAMPLE_secrets.yaml` | Template for `secrets.yaml` (hotspot password, Wi-Fi, API key, OTA password). |
| `diag/` | Diagnostic firmware written while debugging the I2C link (see below). |
| `extras/` | Early configs: `rbamp-devkit.yaml` (ESP32 DevKit, GPIO21/22; predates the scale fix) and `pin-finder.yaml` (finds which XIAO pins the I2C wires are on). |

## Using the hotspot dashboard

1. Power the board from any 5 V USB source (laptop or battery pack).
2. Join the Wi-Fi network **Energy-Monitor** with the `hotspot_password`. Phones will warn "no internet": stay connected.
3. Open **http://energymonitor.local**. On Android, if `.local` names don't resolve, use **http://192.168.4.1**.

Notes:
- `web_server: local: true` builds the dashboard UI into the firmware. Without it the page loads its
  JS from `oi.esphome.io` and stalls half-way on a hotspot that has no internet.
- `captive_portal` is removed: on an always-on hotspot it would let anyone who joins change the
  Wi-Fi settings, and it would hide the dashboard behind a setup page.
- About 3–4 viewers can be connected at once.
- Keep the clamp plugged into the rbAmp. An empty jack leaves the input floating and shows a
  wandering, non-zero current.
- The SCT-013 clamp measures **AC only**, and must go around **one** conductor (L). DC wires, and
  whole cords where L and N cancel out, read about 0 A.

## Build and flash

```bash
cp EXAMPLE_secrets.yaml secrets.yaml   # then edit it
esphome run rbamp-meter.yaml --device /dev/ttyACM0
```

ESPHome 2026.10.2, ESP-IDF framework. The rbAmp component is pulled from
`github://rb-amp/rbamp-esphome` (unpinned; tested against commit `5fd6ad6` of `main`).

## Settings that differ from the rbAmp docs

- **`frequency: 10kHz`** instead of the recommended 50 kHz. This was lowered while
  debugging and was never moved back to 50 kHz after the wiring fix.
- **`ct_model:` is commented out.** This production module refused the CT-model write
  (the component says this needs factory mode), so it stays on its factory SCT-013-030 scale.
  **`ct_scale`** multiplies current, power and energy to correct this: `0.16664` for the
  5 A/1 V clamp, `1.66672` for 50 A/1 V. See
  [rbamp-esphome#1](https://github.com/rb-amp/rbamp-esphome/issues/1) and the Calibration
  section of the test log.
- **Self-heal `interval:`** reboots the ESP if the rbAmp did not answer at boot, because
  the component only probes once in `setup()`.
- **`api: reboot_timeout: 0s`**, because there is no Home Assistant. Without it, the ESP reboots every 15 min.
- **`wifi: power_save_mode: none`**, because modem sleep made the C3 miss ARP and become unreachable.

## Diagnostic firmware (`diag/`)

These configs don't use the rbAmp component. They probe the I2C pins directly.

| File | What it does |
| --- | --- |
| `monitor.yaml` | Every 100 ms: checks for pull-ups on D4/D5 (pins set to pull-down) and bit-bangs an address-0x50 ACK test. Logs `STATS` every 10 s. Healthy = `pullups_ok=100 ack_ok=100`. |
| `diag.yaml` | Pin survey plus bit-banged scans on D4/D5, with and without internal pull-ups, and swapped. |
| `float.yaml` | Leaves D4/D5 floating and logs their levels, to measure the rbAmp pull-up rail with a multimeter. |
| `idfscan.yaml` | Plain ESPHome/ESP-IDF I2C scan plus a 0x50 probe, with no rbAmp component. |
| `diag.h` | Shared helpers (`pin_survey`, `bb_scan`, `all_pairs`, `monitor_tick`, ...). |
