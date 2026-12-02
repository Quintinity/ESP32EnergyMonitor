# Test log: XIAO ESP32-C3 + rbAmp UI1 + SCT013 5A/1V

Bench tests by Minjae, 12–13 Nov 2026 (NZDT). The firmware is in
[prototype/xiao-rbamp/](../prototype/xiao-rbamp/).

## Summary

| Function | Result | Evidence |
| --- | --- | --- |
| ESP32-C3 ↔ rbAmp I2C link | ✅ Working after a wiring fix on 13 Nov | 101/101 pull-up and ACK samples; module info read back |
| Current (clamp) | ✅ Working, 6× scale error fixed 20 Nov | 0.0706 A on a ≤40 W lamp (reference meter ~0.08 A) |
| Frequency | ✅ 50 Hz | Correct for NZ mains |
| Voltage | ❌ Not tested | 0.0 V: the L/N mains terminal was not connected |
| Power, power factor, energy | ❌ Not tested | Calculated from voltage, so all read ~0 |
| Accuracy against a reference meter | ⚠️ Partly | Within the reference meter's own resolution; ±1.8 % by spec (see Calibration) |
| Web page over Wi-Fi | ✅ Working | Live event stream at 5 s intervals on a 2.4 GHz network |

**What this shows:** the module talks to the ESP, the clamp measures current, and the web page shows live readings.
**What it does not show yet:** voltage, power and energy (these need the L/N mains connection), and whether the current reading is accurate.

## Module info (boot log, 13 Nov)

| Field | Value |
| --- | --- |
| I2C address | 0x50 (found by bus scan) |
| Firmware | 0x04 (v1.3) |
| Register map | 8-bit |
| Topology | Single phase, 1 current channel, voltage: yes |
| Sensor class | SCT_013 (0x01) |
| Capabilities | 0x079E |
| Bidirectional | No |

## Readings (13 Nov, ~14:45–15:40 NZDT)

Test load: an appliance on an AC line splitter, with the clamp on the L conductor. L/N terminal not connected.

| Sensor | First run (15 s updates, ~50 s) | Second run, appliance on (35 s) |
| --- | --- | --- |
| Current | 0.444–0.451 A | 0.479–0.496 A |
| Voltage | 0.0 V | 0.0 V |
| Power | ~0 W | 0.0 W |
| Power factor | 0.000 | 0.000 |
| Frequency | 50 Hz | 50 Hz |
| Energy | 0.003 Wh | 0.007 Wh |

These 13 Nov readings were taken **before** the scale fix and are about 6× too high.
See [Calibration](#calibration-20-nov) below.

## Debug history: I2C link not working (12–13 Nov)

From 12 Nov to midday on 13 Nov, the ESP could not reliably talk to the rbAmp.

| Symptom | Seen |
| --- | --- |
| `Probe failed at 0x50 — no response`, bus scan `Found no devices` | Most boots |
| Module answered once (FW 0x04, caps 0x079E), but no live data (`RT block not ready`, `LATCH write failed`) | 12 Nov, once |
| `I2C bus is still busy` and phantom scan hits that changed every boot (0x17, 0x25, 0x27, 0x28, 0x61, 0x70, 0x72) | 13 Nov, after extra 4.7 kΩ pull-ups were added |
| `diag/monitor.yaml`: `pullups_ok=0 ack_ok=0` on every 10 s window ([log](evidence/2026-11-13-diag-monitor-no-pullups.log)) | 13 Nov, 10:02–14:30 |

### What was tested

| Test | Result |
| --- | --- |
| Continuity (multimeter) on Vin, GND, SDA, SCL | Pass |
| rbAmp supply | 5.12 V, steady |
| YAML against the official rbAmp example | Matches. `ct_model` disabled because the module refuses the write. |
| Spare rbAmp | Same fault |
| Spare XIAO | Same fault |
| Expansion board vs. breadboard | Same fault |
| All 110 GPIO pin pairs, bit-banged scan | Only D4=SDA / D5=SCL ever answered |
| Bus at 10 kHz instead of 50 kHz | No reliable improvement |
| External 4.7 kΩ pull-ups to 3V3 on D4/D5 | Not detected at the XIAO pins (0 of ~300 checks) |
| Wrong Wi-Fi password in `secrets.yaml` | Found and fixed |

### Resolution

On 13 Nov at ~14:37 the wiring was redone. Right after that, `diag/monitor.yaml` showed pull-ups present and
an ACK at 0x50 on **101 of 101** samples, and the meter firmware read the module info. The no-pull-up
pattern before that (no pull-up at all on D4/D5, even with the rbAmp's built-in 4.7 kΩ pair) fits an
rbAmp that wasn't powered or didn't share ground with the XIAO, or a lost connection between the XIAO
pins and the bus wires. Exactly which connection was wrong was not recorded.

Lessons:
- A single rbAmp does **not** need external pull-ups. The module has 4.7 kΩ on-board.
- A multimeter reading of 3.3 V on SDA/SCL proves nothing while ESPHome is running, because ESPHome turns on
  the ESP's internal pull-ups. Use `diag/monitor.yaml`, which pulls the pins *down*: only a real
  external pull-up then reads high.

## Wi-Fi and web page

- The C3 found no networks until the **FPC antenna** was fitted. Then it joined the 2.4 GHz network.
- The laptop couldn't reach the board at first. The cause was the laptop's Tailscale exit node routing LAN
  traffic through the tunnel, not router client isolation. Fixed with
  `tailscale set --exit-node-allow-lan-access=true`.
- Final setup: a dedicated 2.4 GHz IoT network. The web page (`http://rbamp-meter.local`) streams live
  readings every 5 s, with a pulsing "live" dot on the charts (`live-chart.js`).

## Calibration (20 Nov)

### The problem

A lamp (fitting rated max. 40 W, E27, 220–240 V) read **0.44 A**. A plug-in reference meter read **~0.08 A**,
and a ≤40 W lamp can draw at most ~0.17 A, so the reading was about 6× too high.

### Cause

This is the same issue as [rbamp-esphome#1](https://github.com/rb-amp/rbamp-esphome/issues/1).
Every rbAmp SCT module is factory-calibrated with the SCT-013-030 (30 A/1 V) clamp. The component's
rating-switch correction (v1.9.0+) only runs once the module stores the new model, and this production
module refuses the `ct_model:` write (`CT model write requires the device's factory-provisioning mode`).
So it kept reading on the 30 A scale while a 5 A/1 V clamp was fitted: 30 ÷ 5 = 6×.

Register read-back on the module (temporary verification build):

| Register | Value | Meaning |
| --- | --- | --- |
| 0x04 MODE | 0 | Production mode, which is why the CT-model write is refused |
| 0x25 SENSOR_CLASS | 1 | SCT-013 |
| 0x51 CT_MODEL ch0 | 3 | SCT-013-030, the calibration model |
| 0xF4 I0_GAIN | 0.63004 | Factory-trimmed gain, k = 0.9923, inside the component's ±5 % sanity band |

### Fix

`rbamp-meter.yaml` multiplies current, power and energy by `ct_scale`. This is the exact factor the
component's own rating switch computes (`rbamp_sct_rating.h`): preset(model) ÷ preset(-030).

| Clamp | `ct_scale` |
| --- | --- |
| SCT-013-005 (5 A/1 V), **fitted** | 0.1058 / 0.6349 = **0.16664** |
| SCT-013-050 (50 A/1 V) | 1.0582 / 0.6349 = 1.66672 |
| SCT-013-030 (30 A/1 V) | 1 (no filter) |

The factory trim k is kept, because the module's output is only rescaled. Voltage, power factor and
frequency are unaffected.

### Result

27 readings over ~2.5 min on the same lamp:

| | Value |
| --- | --- |
| Mean | **0.0706 A** |
| Single-reading spread (1 SD) | ±0.68 % |
| 95 % CI of the mean | ±0.26 % |
| Reference plug-in meter | ~0.08 A (2 decimals, so ±1 digit = ±12 % at this level) |

### Accuracy

The manufacturer's BASIC accuracy table (rbamp.com, UI1 + SCT-013-005, resistive load, 50 Hz) gives:
- module class **±1 %** from 35 mA;
- sensor unit tolerance **≤0.8 %**;
- so **±1.8 % worst case** at this load.

Limits of this claim:
- The figure is specified for resistive loads. If the lamp is LED, its current is non-sinusoidal and no
  published margin applies.
- No reference better than ±1.8 % was available, so the margin is taken from the spec. It was not
  measured independently.
- The 5 A clamp reads correctly only up to about 5 A (it clips at ~6 A), so kettles are out of range.
  A 50 A clamp cannot resolve a lamp-sized load (its readable floor is 0.25 A).

## Hotspot dashboard (2 Dec)

The firmware now runs its own hotspot instead of joining the office network.

| Check | Result |
| --- | --- |
| Hotspot visible from a laptop | `Energy-Monitor`, WPA2, signal 100, channel 1 |
| rbAmp at boot | FW 0x04, setup OK ([boot log](evidence/2026-12-02-hotspot-boot.log)) |
| Dashboard on a phone, first build | Loaded half-way and stalled: the UI JS comes from `oi.esphome.io`, which a hotspot without internet cannot reach |
| Dashboard on a phone, with `web_server: local: true` | ✅ Works |
| Battery-pack power | ✅ Works (user report) |
| Lamp live wire | ✅ Reads |

### Open observations (not yet investigated on the bench)

- **No load, ~0.244 A wandering** (user report). The most likely cause is the clamp's plug being out of
  the jack, which leaves the input floating. With the clamp plugged in and nothing through it, the
  meter read 0.000 A on 20 Nov. The second suspect is the Wi-Fi radio, now at full power (the 8.5 dB
  limit was removed for hotspot range). Not yet confirmed.
- **A wire said to carry ~3 A read wrongly or not at all** (user report). The causes to rule out are:
  - a DC wire (the SCT-013 is AC-only);
  - a whole cord with L and N together, which cancel out;
  - jaws not fully closed;
  - the load not actually drawing 3 A at that moment.

  The cause was not identified.

## Still to do

1. Connect L/N to the rbAmp through a fused (≤0.1 A) lead, in an enclosure. This is mains work, so a qualified person must do it.
2. Verify voltage, power and energy against a plug-in reference meter on a resistive load (kettle or heater).
3. Confirm the current scale on a resistive 1–4 A load (e.g. a heater on low) against a reference better than ±2 %.
4. Move the bus back to 50 kHz and confirm it stays stable.
5. Add photos of the setup.
6. Resolve the two open observations above (no-load noise, 3 A wire).
