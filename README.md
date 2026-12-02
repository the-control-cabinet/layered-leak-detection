# Layered Leak Detection: From Point Sensors to Flow Analytics and Pressure Decay

**A whole-house water and heating leak-detection strategy built in layers, the way a BMS combines point detection, flow monitoring and pressure analysis. Each layer catches a different kind of leak: a sudden flood, a dripping tap or passing valve, a slow weep in a sealed heating system, or a safety-valve discharge from an unvented cylinder. All five layers are now in use, and this repo is the home page of a live leak hunt.**

[![YouTube](https://img.shields.io/badge/YouTube-The%20Control%20Cabinet-red?logo=youtube)](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)
[![Portfolio](https://img.shields.io/badge/Portfolio-the--control--cabinet-24292f?logo=github)](https://github.com/the-control-cabinet)
![Domain](https://img.shields.io/badge/BMS-leak%20detection-blue)
![Status](https://img.shields.io/badge/Status-Live%20%E2%80%A2%20all%205%20layers%20in%20use-brightgreen)

> **The short version:** no single sensor catches every leak, so five layers work together:
> 1. **Point sensors** where water appears
> 2. **Mains flow analytics** for leaks you can't see
> 3. **Sealed-system pressure decay** for heating weeps
> 4. **Safety-device discharge** at the cylinder tundishes
> 5. **Circuit isolation** to locate a leak
>
> **What the layers have found (Nov-Dec 2026):**
> - **Layer 3 measured a slow heating leak** of ~0.05-0.07 bar/day (~0.15-0.3 L/day) from a nightly pressure reading corrected to a fixed water temperature. It showed the rate doubling from 18 Nov and following heating hours.
> - **Layer 5 located it to one side:** shutting the underfloor manifold for two nights stopped the loss, so **the leak is on the underfloor side**. A single-loop test (Hall) runs from 3 Dec.
> - **Layer 4 caught two cylinder faults:** a weeping expansion relief valve from flat vessels (fixed 11 Nov, confirmed by the same sensors), then a **passing relief valve seat** on the right cylinder (8 events from 22 Nov; plumber).
>
> **Where it stands (2 Dec 2026):** layers 1-4 live with alerts (P1-P4, from the [alarm register](https://github.com/the-control-cabinet/alarm-and-trend-strategy)); layer 5 in use; automatic mains shut-off still planned.

**Portfolio position:** Automation level · leak detection and alarm strategy. Related: [Heating plant monitoring](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome) (layers 3-5 in detail) · [Mains water metering](https://github.com/the-control-cabinet/mains-water-metering-modbus-rtu) (layer 2) · [Alarm and trend strategy](https://github.com/the-control-cabinet/alarm-and-trend-strategy) · [FDD rules](https://github.com/the-control-cabinet/fdd-rules-heating-plant)

---

## 1. The layers

| Layer | What it detects | How | Speed | Status |
|---|---|---|---|---|
| **1. Point sensors** | Water on the floor (appliances, sinks, plant areas) | Zigbee water-leak sensors at wet locations | Seconds | ✅ Live (P1) |
| **2. Mains flow analytics** | Hidden leaks, dripping taps, passing toilet valves, a burst pipe | Clamp-on ultrasonic meter: **steady low flow for 10 min** alert, per-draw tracking, overnight usage | Minutes to hours | ✅ Live (P2) |
| **3. Sealed-system pressure decay** | Slow weeps in the heating primary circuit | Boiler pressure transducer: a **nightly reading corrected to a 26 °C return** → bar/day; daily cold minimum; low-pressure alarm | Days | ✅ Live: nightly tracker, leak rate in the daily digest (P2 low pressure, P4 trend) |
| **4. Safety-device discharge** | Unvented cylinder relief discharge (expansion or overpressure) | **Tundish drip sensors** (pulsed plates) + cylinder inlet pressure | Seconds | ✅ Live (P1 discharge, P2 inlet pressure); 8 events mapped on the right cylinder |
| **5. Circuit isolation** | *Where* the heating leak is | Shut one circuit for whole nights and compare the layer 3 reading | Days per step | ✅ In use: underfloor isolated 30 Nov-2 Dec (verdict: underfloor side); Hall loop from 3 Dec |

```mermaid
flowchart TB
    L1["1 · Point sensors<br/>(water on floor)"] --> A["Alarm handling<br/>(P1-P4, notify, digest)"]
    L2["2 · Flow analytics<br/>(steady low flow, overnight use)"] --> A
    L3["3 · Pressure decay<br/>(nightly bar/day at 26 °C)"] --> A
    L4["4 · Tundish discharge<br/>+ cylinder inlet pressure"] --> A
    L5["5 · Circuit isolation<br/>(locate)"] -.uses.-> L3
    A --> R["Response: notify → investigate →<br/>(planned) automatic mains shut-off"]
```

## 2. Alarm priorities

Taken from the [alarm register](https://github.com/the-control-cabinet/alarm-and-trend-strategy/blob/main/data/alarm-register.csv):

| Priority | Condition | Response |
|---|---|---|
| **P1 (immediate)** | Point sensor wet (A001) · tundish drip or discharge (A003) | Phone alert now (critical routing still to do); (planned) close the mains valve on a burst |
| **P2 (same day)** | Steady low flow for 10 min (A004) · boiler pressure < 0.8 or > 2.5 bar (A002) · cylinder inlet > 4.5 bar or < 2.0 bar (A020) | Phone alert; investigate |
| **P4 (trend)** | Cold minimum pressure falling day on day (A034) · overnight inlet floor drifting (A035) | Daily digest / weekly review |

The low-pressure alarm ignores a disconnected sensor (pin < 0.2 V) and says so separately, so a wiring fault doesn't look like an empty system.

## 3. The live case: a slow heating leak

**Layer 3, measuring it.** Heating pressure moves with water temperature, so the reading is taken once a night when the return passes 26 °C (or at 03:45, corrected to 26 °C at 0.0027 bar/°C). A backfill from long-term statistics showed the loss doubling from 18 Nov (~0.025-0.03 → 0.055-0.07 bar/day) and tracking heating hours, not pressure. Two top-ups gave ~2.3 L per bar, so the leak is ~0.15-0.3 L/day: small enough to evaporate off warm pipe, so look for crust, not drips.

**Ruled out with evidence:** the boiler's vessel diaphragm; the boiler pressure relief valve (45 h dry tissue at the discharge); the MagnaClean filter; cylinder coils and the filling loop (both would raise the pressure, not lower it); visible joints in a full leak round.

**Layer 5, locating it.** The underfloor manifold's flow and return valves were shut from 30 Nov to 2 Dec with the downstairs zones held at 12 °C:

| Reading | bar at 26 °C |
|---|---|
| Baseline, 30 Nov | 1.139 |
| 1 Dec | 1.115-1.119 |
| 2 Dec | 1.117 (−0.002 to +0.002 over the first full isolated day) |

A radiator-side leak would have shown ~0.025-0.035 that day. **The loss stopped, so the leak is on the underfloor side.** The test only clears what was hot and flowing: the boiler, shared primary, radiators and cylinder coils. Still open: the underfloor zone valve (body and spindle), the underfloor primary pipes, the pump group, the manifold and the loops. Whatever it is needs heat or flow, since the isolated section stayed pressurised.

**Next:** the Hall loop (strongest statistical link, r = 0.87) is closed at its flow meter and held cold from 3 Dec, and read over two nights against an all-in control night. Tissue checks run on the warm underfloor side meanwhile. Full detail: [heating plant doc 04](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/04-pressure-and-leak-diagnosis.md).

## 4. Layer 4 in service

- **Commissioned 5 Nov** on both unvented cylinders: pulsed plates (150 ms every 5 s) through 2N7000 MOSFETs, with two sensitivities: **wet** (2.2 MΩ pull-down, droplets) and **running** (the ESP32's internal pull-down, a flow).
- **First catch:** the expansion relief valves weeping on reheats, the classic sign of vessels that have lost their pre-charge. Both vessels and relief valves were replaced on 11 Nov; the inlet pressures then showed a clear "knee" at the pre-charge and a 3.8 bar peak, with no wet events. The layer detected the fault, then confirmed the fix.
- **Second catch (from 22 Nov):** the right cylinder's expansion relief valve started passing at ~3.7-4.0 bar with the cylinder idle. Eight events were mapped against reheats and inlet pressure; water hammer (tested with temporary 20 ms peak-pressure sensors) and condensation were ruled out. Diagnosis: a passing seat; the cartridge is on the plumber's list ([heating plant doc 05](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/05-dhw-cylinders-expansion-and-tundish.md)).
- **Commissioning lessons:** at 2 MΩ every surface matters (a damaged MOSFET, then flux residue, gave false gate voltages); a sensor holder must **drain**, or one drip looks like a long discharge; a loose divider leg made one cylinder read 5 bar, caught because its pin voltage was exactly 1.5× its neighbour's.

## 5. Lessons

- **Point sensors catch only what reaches them.** Flow and pressure analytics catch what you can't see.
- **Compare like with like.** Heating pressure moves ~0.0027 bar per °C at night, so the decay is measured at a fixed water temperature; daytime corrections are unreliable (radiators and screed cool differently).
- **A pump start can fake a leak:** it dips the boiler pressure ~0.1 bar for ~14 min, so the cold minimum only counts while the boiler is off.
- **Isolation clears only what was live during the test.** Anything cold and still while isolated is not cleared, however long the test.
- **Plastic pipe hides contraction:** reopening a cold PE-X section showed only a ~0.004 bar dip, because the pipe shrinks about as much as the water. The reopening step is no evidence either way.
- **A safety-valve discharge is a symptom.** A tundish drip points to an expansion or overpressure problem upstream.
- **Correlation can't split circuits that run together:** underfloor and radiator hours moved together (r 0.92-0.94), so only physical isolation could locate the leak.

## 6. Roadmap

- [x] Layer 3: calibrated transducer, nightly temperature-corrected tracker, backfill.
- [x] Layer 4: tundish sensors and inlet pressures with alerts.
- [x] Layer 5: first isolation (underfloor vs radiators).
- [ ] Layer 5: Hall loop test (3-4 Dec), then the rest of the underfloor side; plumber pressure-tests and repairs.
- [ ] Critical routing for the P1 alarms (alarm register).
- [ ] **Automatic mains shut-off valve** (motorised), triggered by P1 burst/flood conditions, with a manual override.
- [ ] A unified leak dashboard (the heating repo's leak and gas card is the start).

## 7. Skills demonstrated

| Skill | Evidence |
|---|---|
| Layered detection design | Five complementary layers, each matched to a leak type |
| Alarm prioritisation | P1-P4 from a maintained alarm register, with sensor-fault suppression |
| Analytics | Steady-flow detection; temperature-corrected pressure decay; backfill from long-term statistics |
| Diagnosis method | Physical circuit isolation read against a measured baseline; knowing what a test does and doesn't clear |

📺 [The Control Cabinet on YouTube](https://www.youtube.com/channel/UC5Cupmz7vlfcodpCX7k8iuQ)

*Built and documented by James · part of [The Control Cabinet BMS portfolio](https://github.com/the-control-cabinet). MIT Licence.*
