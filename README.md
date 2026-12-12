# Resol VBus → Home Assistant with ESPHome

Read your **Resol / DeltaSol solar thermal controller** or **fresh water station** into Home Assistant using an ESP32 and ESPHome. You can also read rebadged versions sold by Viessmann, Sonnenkraft, Oventrop, Ferroli, Roth, Joule, TechniQ Energy, Oranier, De Dietrich (Diemasol), SOLEX, SOLTEX and other brands.

This repository has ready-to-use ESPHome configs, wiring diagrams and notes collected from real installs.

> **Read-only.** These configs only *listen* to the VBus. Nothing is ever written to your controller, and its settings and operation are untouched.

---

## Contents

- [Which controllers work?](#which-controllers-work)
- [Wiring](#wiring)
- [Quick start](#quick-start)
- [Custom configs (unsupported models)](#custom-configs-unsupported-models)
- [Configs in this repo](#configs-in-this-repo)
- [Hardware](#hardware)
- [Troubleshooting](#troubleshooting)
- [Credits & licence](#credits--licence)

---

## Which controllers work?

Any controller with a **VBus** output can be read. Oventrop calls the same bus **"S-Bus"**.

ESPHome has native support for some models: you pick the model and get named sensors. Everything else uses `model: custom`, where you tell ESPHome which bytes to read.

Not sure what you have? **Look under the controller's terminal cover.** The inner label usually names the real Resol model, even on rebadged units.

| Controller (as badged) | Resol model | ESPHome `model:` | VBus address | Config |
|---|---|---|---|---|
| Resol DeltaSol **CS Plus** | CS Plus | `deltasol_cs_plus` | 0x2211 | [deltasol_cs_plus.yaml](configs/deltasol_cs_plus.yaml) ✅ confirmed |
| **Sonnenkraft SKSC2 / SKSC2 HE** | CS Plus | `deltasol_cs_plus` | 0x2211 | [deltasol_cs_plus.yaml](configs/deltasol_cs_plus.yaml) |
| Immergas solar controller | CS Plus | `deltasol_cs_plus` | 0x2211 | [deltasol_cs_plus.yaml](configs/deltasol_cs_plus.yaml) |
| **TechniQ Energy CS Plus** | CS Plus (confirmed from terminal layout) | `deltasol_cs_plus` | 0x2211 | [deltasol_cs_plus.yaml](configs/deltasol_cs_plus.yaml) |
| Resol DeltaSol **BS Plus** | BS Plus | `deltasol_bs_plus` | 0x4221 | native: see ESPHome docs |
| Resol DeltaSol **BS 2009** | BS 2009 | `deltasol_bs_2009` | 0x427B | native: see ESPHome docs |
| **Ferroli Delta Unit cool** | DeltaSol BS | `deltasol_bs_plus` or `deltasol_bs_2009` | 0x4221 / 0x427B | native: see ESPHome docs |
| **Dux H3214** | BS 2009 | `deltasol_bs_2009` | 0x427B | native: see ESPHome docs |
| **Heatsun DeltaSol BS/4 V2** | BS/4 V2 | `deltasol_bs_2009` | 0x427B | [deltasol_bs4v2_bs2009.yaml](configs/deltasol_bs4v2_bs2009.yaml) ✅ confirmed |
| Resol DeltaSol **BS/2**, COSMO BS/2 | BS/2 | `deltasol_bs2` | 0x4278 | native: see ESPHome docs |
| Resol DeltaSol **C**, **CS2**, **CS4** | C / CS2 / CS4 | `deltasol_c`, `deltasol_cs2`, `deltasol_cs4` | — | native: see ESPHome docs |
| Resol DeltaSol **BS/2 HE**, Joule | BS/2 HE | `custom` | 0x4720 | [deltasol_bs2he_custom.yaml](configs/deltasol_bs2he_custom.yaml) ✅ tested |
| Resol DeltaSol **M**, **Roth B/W Komfort** | M | `custom` | 0x7311 | [deltasol_m_custom.yaml](configs/deltasol_m_custom.yaml) ✅ user config (by a SolBus customer) |
| **Oventrop Regtronic RQ-B** (Regumaq X-30 / XZ-30 / X-45 fresh water stations) | RESOL-made, "S-Bus" | `custom` | from VERBOSE log | [custom_template.yaml](configs/custom_template.yaml) |
| Resol DeltaSol **Fresh**, **FriWa** fresh water stations | — | `custom` | from VERBOSE log | [custom_template.yaml](configs/custom_template.yaml) |
| Resol DeltaSol **SLL** | SLL | `custom` | 0x2271 | [deltasol_sll_custom.yaml](configs/deltasol_sll_custom.yaml) ✅ user config (by ipkryss) |
| Resol **DeltaTherm HC mini** (1st gen, fw v1.01) | HC mini | `custom` | 0x1059 + 0x1140 | [deltatherm_hc_mini_custom.yaml](configs/deltatherm_hc_mini_custom.yaml) ✅ user config (by ipkryss) |
| Resol **DeltaTherm FK**, **Oranier AquaControl III** (water-bearing wood stoves) | DeltaTherm FK | `custom` | 0x5611 | [custom_template.yaml](configs/custom_template.yaml) |
| **Conergy DT5** | RESOL-made | `custom` | 0x3271 | [custom_template.yaml](configs/custom_template.yaml) |
| **Sonnenkraft SKSC3 / SKSC3+ / SKSC3 HE**, **SKSR 1/2/3**, **STRG BX PLUS** | Resol-made | `custom`, unless the VERBOSE log shows a native address | from VERBOSE log | [custom_template.yaml](configs/custom_template.yaml) |
| Resol DeltaSol **Pool** / **Minipool** (pool heating) | — | `custom` | from VERBOSE log | [custom_template.yaml](configs/custom_template.yaml) |
| Resol **DeltaTherm DH** (district heating stations), **DeltaTherm HIU / HIU mini** (heat interface units), **DeltaTherm HC / HT** | — | `custom` | from VERBOSE log | [custom_template.yaml](configs/custom_template.yaml) |
| Resol DeltaSol **BS/4** (older versions), **A / AX**, **AL E HE**, **B**, **E**, **ES**, **SL**, **SLT**, **MX** / **MX Plus**, **BX** / **BX Plus** | — | `custom`, unless the VERBOSE log shows a native address (e.g. 0x427B → `deltasol_bs_2009`) | from VERBOSE log | [custom_template.yaml](configs/custom_template.yaml) |
| Viessmann **Vitosolic 100 / 200** | Resol-made | usually `custom` | from VERBOSE log | [custom_template.yaml](configs/custom_template.yaml) |
| Apricus / Thermann (Australia) | usually BS/4 or SLL | BS/4 V2: try `deltasol_bs_2009`; otherwise `custom` | from VERBOSE log | [custom_template.yaml](configs/custom_template.yaml) |
| Caleffi, Kingspan, Firebird, De Dietrich (Diemasol), COSMO Multi, Citrin Solar, Wagner, Kioto, SOLEX, SOLTEX | various Resol | depends on model | — | check the label under the cover |

**Not VBus, won't work:**
- Technische Alternative (DL-Bus)
- Solvis SolvisControl SC2 (no VBus)
- Viessmann Vitodens boilers (Optolink)
- newer PAW FC3.10 fresh water controllers (Modbus)

---

## Wiring

**Only two wires go to the controller:** its VBus terminals (often numbered 9 and 10) or Oventrop's S-Bus + GND. Polarity doesn't matter.

> ⚠️ **Never connect the ESP32's GND to the controller's ground.** The ESPHome docs warn this can damage the controller's VBus output.
> ⚠️ **Switch the controller off before opening its terminal cover.** The mains terminals are in the same compartment.

### VBus board + ESP32 (WROOM-32)

| Board | ESP32 |
|---|---|
| J5 VCC | 3V3 |
| J5 DATA | GPIO16 (D16) |
| J5 GND | GND |
| U8 (2-pin) | → controller VBus, either way round |

![VBus board wiring](images/SolBus_VBus_wiring.png)

### All-in-one board (ESP32-C3, VBus on board)

Controller VBus goes to the 2-way screw terminal, and the board is powered from USB-C. Nothing else to connect.

![Ahaon V2 wiring](images/SolBus_Ahaon_V2_wiring.png)

### Oventrop Regtronic RQ-B

![Oventrop RQ-B to Ahaon V2](images/SolBus_Ahaon_V2_Oventrop_wiring.png)

The same with the VBus board and a standard ESP32:

![Oventrop RQ-B to VBus board and ESP32](images/SolBus_Oventrop_RQ-B_ESP32_wiring.png)

**Using an ESP32-S3?** Any free GPIO works for RX. Avoid these:
- GPIO0, 3, 45, 46 (strapping pins)
- GPIO19/20 (USB)
- GPIO26–37 (flash/PSRAM)
- any pins used by an Ethernet chip

---

## Quick start

1. **Flash ESPHome.** Open [web.esphome.io](https://web.esphome.io) in Chrome or Edge, plug in the ESP32, then click **Connect → Prepare for first use** and enter your Wi-Fi. Or use the ESPHome Builder add-on in Home Assistant.
2. **Adopt the device** in the ESPHome dashboard.
3. **Edit its config.** Copy the `uart:`, `vbus:`, `sensor:` (and `binary_sensor:`) blocks from the matching file in [`configs/`](configs/) onto the end of the config ESPHome generated. Keep ESPHome's own `api:` encryption key and `wifi:` block.
4. **Install.** The first time it goes over USB; after that it updates over Wi-Fi.
5. **Add to Home Assistant.** It's usually discovered automatically under Settings → Devices & services → ESPHome.

Readings appear once a VBus packet arrives. Most controllers send one every second or so.

**Prefer MQTT** (Node-RED, openHAB…)? Replace `api:` with an ESPHome `mqtt:` block pointing at your broker. Each sensor is then published as its own topic.

---

## Custom configs (unsupported models)

1. Flash [`custom_template.yaml`](configs/custom_template.yaml) with `logger: level: VERBOSE`.
2. Watch the log. The VBus component prints each packet with its **source address**, for example `0x10 <- 0x7311`. That address is your controller's.
3. Look the address up in the **resol-vbus packet list**: <https://danielwippermann.github.io/resol-vbus/vbus-packets.html>. It lists the byte offset, size and scale for every value.
4. Write one lambda per value. `x[n]` is payload byte `n`:

```yaml
# signed 16-bit temperature, little-endian, 0.1 °C
lambda: return (int16_t)(x[4] | (x[5] << 8)) / 10.0;
# 8-bit pump speed, %
lambda: return x[16];
# 16-bit counter (e.g. operating hours)
lambda: return x[28] | (x[29] << 8);
```

5. Compare the readings with the controller's display. When they match, **set the logger back to `DEBUG`**, because VERBOSE floods the log.

Got a new controller working? Please open an issue or pull request with your config so others can use it.

---

## Configs in this repo

| File | For | Status |
|---|---|---|
| [`deltasol_bs2he_custom.yaml`](configs/deltasol_bs2he_custom.yaml) | BS/2 HE, Joule | custom, ✅ **tested** |
| [`deltasol_cs_plus.yaml`](configs/deltasol_cs_plus.yaml) | CS Plus, Sonnenkraft SKSC2 / SKSC2 HE, Immergas | native, ✅ confirmed working by a user |
| [`deltasol_bs4v2_bs2009.yaml`](configs/deltasol_bs4v2_bs2009.yaml) | Heatsun / RESOL DeltaSol BS/4 V2 (uses the native BS 2009 decoder) | native, ✅ confirmed by a user: S1/S2 and pump speed verified; operating hours not yet independently verified. Adds an S1–S2 temperature difference and a pump-running sensor |
| [`deltasol_sll_custom.yaml`](configs/deltasol_sll_custom.yaml) | Resol DeltaSol SLL (source 0x2271): S1–S4 and R1 pump speed | custom, ✅ S1–S3 and R1 verified; S4 not verified (no sensor fitted). Contributed by [ipkryss](https://github.com/ipkryss) |
| [`deltatherm_hc_mini_custom.yaml`](configs/deltatherm_hc_mini_custom.yaml) | Resol DeltaTherm HC mini heating controller (1st gen, fw v1.01): S1 flow, S2 outdoor, S3, R1–R3 states, flow setpoint and operating mode (Day / Night / Holiday / Summer) | custom, ✅ S1–S3, R2–R3, flow setpoint and Day/Night/Holiday modes verified; Summer mode from logs; R1 not verified (no pump on that relay). Contributed by [ipkryss](https://github.com/ipkryss) |
| [`ahaon_v2_deltasol_bs2he.yaml`](configs/ahaon_v2_deltasol_bs2he.yaml) | All-in-one ESP32-C3 board (V2) on a BS/2 HE | ✅ **tested** |
| [`deltasol_m_custom.yaml`](configs/deltasol_m_custom.yaml) | Resol DeltaSol M / Roth B/W Komfort (source 0x7311): S1, S2, S3, S5, with the byte layout for S1–S12, irradiance and relays 1–12 in the comments | custom, ✅ S1, S2, S3, S5 verified (Wemos D1 mini). Contributed by a SolBus customer |
| [`custom_template.yaml`](configs/custom_template.yaml) | Anything else (Oventrop RQ-B, DeltaSol Fresh, BS/4…) | template: fill in your controller's values |
| [`secrets.yaml.example`](configs/secrets.yaml.example) | Wi-Fi secrets template | — |

Only configs confirmed working on real hardware are included here. For other native models (BS Plus, BS 2009, BS/2, C, CS2, CS4), the [ESPHome VBus docs](https://esphome.io/components/vbus/) list the sensor names. Got a new controller working? Please share your config and it'll be added.

---

## Hardware

The interface is a small receive-only VBus-to-UART level shifter:
- a 1N4148 diode bridge, so polarity doesn't matter
- an LM339 comparator
- a 3.3 V output with pull-up

It draws about 1 mA. The output is **not inverted**, so use a plain `rx_pin:` with no `inverted:` option. It is not galvanically isolated, which is why the ground warning above matters.

| Board | ESPHome UART setting |
|---|---|
| VBus board / kit + ESP32 WROOM-32 | `rx_pin: GPIO16`, not inverted |
| All-in-one ESP32-C3 board, **V2** | `rx_pin: GPIO3`, not inverted |
| All-in-one ESP32-C3 board, **V1** | `rx_pin: {number: GPIO3, inverted: true}` |

**Ready-made boards.** Assembled and tested VBus boards, board + ESP32 kits and the all-in-one ESP32-C3 board ("SolBus Ahaon") are available from the SolBus store, shipped from Ireland (no customs fees for EU buyers):
- Tindie: <https://www.tindie.com/stores/solbus/>
- Lectronz: <https://lectronz.com/stores/solbus>

---

## Troubleshooting

| Symptom | Check |
|---|---|
| No readings, log silent | Are the VBus wires on the right terminals? Is DATA on the GPIO in `rx_pin`? Is the ESP32 powered? |
| Log shows garbage / no valid packets | Check the `inverted` setting for your board (see the Hardware table). |
| Packets seen, but no sensors update | Wrong `model:` or `source:`. Check the address in the VERBOSE log. |
| Values wrong or wildly off | Wrong byte offsets in a custom lambda. Check the packet list for your exact model. |
| Heat quantity stays 0 | Heat metering is off in the controller menu. |
| Flow rate missing | No VFD flow sensor fitted. |

---

## Credits & licence

- The VBus interface board is based on the open-source **FatBeard** VBus design: [FatBeard/vbus-arduino-library (pcb)](https://github.com/FatBeard/vbus-arduino-library/tree/master/pcb)
- ESPHome VBus component: <https://esphome.io/components/vbus/>
- VBus packet definitions: [resol-vbus](https://github.com/danielwippermann/resol-vbus) by Daniel Wippermann

RESOL, DeltaSol and VBus are trademarks of RESOL – Elektronische Regelungen GmbH. Oventrop, Regtronic and Regumaq are trademarks of Oventrop GmbH & Co. KG. Other brand names are used only to describe compatibility. This project is not affiliated with or endorsed by any of these companies.

Configs and documentation in this repository are released under the [MIT licence](LICENSE).
