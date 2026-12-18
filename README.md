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
> - **Layer 3 measured a slow heating leak** of ~0.02-0.07 bar/day (~0.1-0.3 L/day) from a nightly pressure reading corrected to a fixed water temperature, now compared on a 1.2 bar basis (a sagging system under-reads its leak).
> - **Layer 5 located it to one side:** shutting the underfloor manifold for two nights stopped the loss, so **the leak is on the underfloor side**. The Hall loop roughly doubles it when open, but an 8-hour heat dose showed it isn't heat-driven; a manifold transducer is commissioned for a sealed test.
> - **Layer 4 caught two cylinder faults:** a weeping expansion relief valve from flat vessels (fixed 11 Nov, confirmed by the same sensors), then a **faulty expansion relief valve** on the right cylinder lifting at ~3.6 bar against its 6 bar rating (12 events 22 Nov-5 Dec; plumber).
>
> **Where it stands (18 Dec 2026):** layers 1-4 live with alerts plus the silent-sensor watch (A050); layer 5: the leak is on the underfloor side, only when it runs, and follows underfloor **hot-flow hours**, with no single zone standing out; **manifold vents ruled out** (16 Dec); a service drain and a radiator bleed voided two nights; **loops in halves, A-B-B-A, from 19 Dec**; each night is reported with weather and heating hours first. Layer 4: the right relief valve has wept 13 times, easing; replacement booked.

**Portfolio position:** Automation level · leak detection and alarm strategy. Related: [Heating plant monitoring](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome) (layers 3-5 in detail) · [Mains water metering](https://github.com/the-control-cabinet/mains-water-metering-modbus-rtu) (layer 2) · [Alarm and trend strategy](https://github.com/the-control-cabinet/alarm-and-trend-strategy) · [FDD rules](https://github.com/the-control-cabinet/fdd-rules-heating-plant)

---

## 1. The layers

| Layer | What it detects | How | Speed | Status |
|---|---|---|---|---|
| **1. Point sensors** | Water on the floor (appliances, sinks, plant areas) | Zigbee water-leak sensors at wet locations (utility room, control room, fridge freezer) | Seconds | ✅ Live (P1) since 3 Dec: critical alert + silent reminders, restart check ([config](config/leak_alerts.yaml)) |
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

**Hall loop test (3-6 Dec): "part".** With the Hall held shut by its actuator the loss fell to **0.018-0.028 bar/day** (from 0.035-0.044), about 60 % less per hour of underfloor running. An actuator override only closes the return end, so the Hall share is a leak that needs **heat or flow**; an older ~0.02 bar/day leak **at rest** remains somewhere in the manifold or loops. Next: Hall on/off blocks (6-10 Dec) logged as a daily long-term statistic, a **sealed manifold test** with a transducer on the return-bar drain cock (no expansion vessel in that volume, so a leak shows in hours), and a plumber's loop pressure test hot and cold ([heating doc 04](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/04-pressure-and-leak-diagnosis.md#addendum-5-6-dec-2026-hall-test-verdict-part-what-an-override-really-tests-and-the-next-design)).

**Hall on/off blocks (from 6 Dec): first reading.** Reopening the Hall took the loss to **0.053 bar/day** on a mild, partial day. A regression over every cool, quiet spell puts ~7× more loss on underfloor hours with the Hall calling than without (0.0068 vs 0.0010 bar/h, not yet statistically firm), so a **Hall dose** (22 °C all day, 7 Dec) is adding Hall hours before block 2 (Hall shut, 8-9 Dec). Lesson: when the suspect is heat-related, turning up its dose is faster than waiting for more ordinary days ([heating doc 04](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/04-pressure-and-leak-diagnosis.md#addendum-6-7-dec-2026-block-1-the-first-hall-on-reading-a-quiet-spell-regression-and-a-hall-dose)).

**The dose didn't scale (8-9 Dec).** After 8 hours of Hall heat the loss came in *lower* (0.035), and the regression's Hall term fell to zero: the leak isn't driven by Hall heat. Compared on a **1.2 bar basis** (the expansion vessel's cushion stiffens with pressure, so bar lost per litre ∝ pressure², and a sagging system under-reads its leak), Hall-open days still lose about twice Hall-shut days. Mains water at night: 0.000 every night (layer 2 clean). Next: the sealed manifold test with the new transducer, run cold and steady ([heating doc 04](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/04-pressure-and-leak-diagnosis.md#addendum-8-9-dec-2026-the-dose-that-didnt-scale-pressure-normalised-loss-a-top-up-that-cant-be-backed-out-and-the-transducer-commissioned)). Lessons: normalise a pressure-decay leak rate to a reference pressure; a dose test that refutes the hypothesis is still a result.

**Two sealed-manifold runs (11-12 Dec): an isolating valve passes.** With both main manifold valves shut, the manifold pressure followed the boiler side down (as it cooled) and back up (when the boiler fired) with no temperature change, closing on the open-valve level with a ~45 min time constant. A main manifold isolating valve passes even fully shut, so this method can't isolate the manifold or measure a small at-rest leak behind it; it's retired, and loops will be isolated at their own flow-meter collars and actuators.

**Cold day with the valves open (12-13 Dec): the leak needs the underfloor running.** Downstairs in Heating Off for 29 h, manifold and loops connected and at full pressure: loss **0.000 raw, 0.009 corrected** for the colder loops, against ~0.05 expected for that day's ~10 h of radiator and hot-water firing at 3.9 °C mean outside. With the 30 Nov isolation that's two single-day tests in opposite valve states with one answer. A static leak (screed pinhole, loose joint) would leak around the clock at ~1.3 bar, so the suspects are now the parts that change state when the underfloor runs, ranked: **air vents** (vent 2 crust), actuator valve inserts, mixing valve spindle and pump unions, the underfloor zone valve spindle, joints that open hot; a screed loop pipe is less likely.

**Every nightly figure now comes with its heating hours and weather.** Loss ≈ 0.006 + 0.0048 bar per burner hour (4 clean nights, weak); the 0.081 night after 10.3 burner hours on the coldest day sat inside the scatter.

**What the loss follows (7 nights, 14 Dec).** Underfloor valve open *and* pump running (hot flow) r **+0.81**, pump hours +0.76, burner hours +0.34, radiators −0.15; the cold-day night lost 0.001. The expected loss is now **0.003 + 0.0072 bar per underfloor pump hour**, live as a residual on the leak card. No single zone stands out (demand-weighted, Hall weakest at +0.47), and kitchen roll under the pump unions, mixing spindle, actuator pins and zone valve spindle stayed dry overnight: the common path (pump group, manifold body, zone valve, primary run) leads over any one loop.

**A method error caught (14 Dec).** One script scaled each absolute pressure to the 1.2 bar basis instead of the difference, flattening every night to ~0; corrected, every night matches the live sensor within 0.006, and the cold-day verdict stands. Lesson: test a transform on a known non-zero case ([plant doc 04](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/04-pressure-and-leak-diagnosis.md)).

**Vent caps (13-16 Dec): ruled out.** Three capped nights (0.113 with the caps open for the first 6.5 h, −0.003, 0.030) sit on the same line as open mild nights (0.047, 0.013 at the same pump hours); on reopening neither vent hissed or gave water, and kitchen roll stayed dry through 163 min of pumping. A weep under ~0.02 bar/night would still hide in the scatter.

**Two nights lost, on purpose (16-17 Dec).** The annual service drained the boiler (the reading with it empty gave the sensor's zero offset, ~+0.03 bar), and a full radiator bleed the next day cost ~0.19 bar; both nights are void, and the system was topped up before the next test. Lesson: plant work inside a measurement night voids it, so schedule work on nights that are already lost.

**A stand-in for a missing input.** When the board counting underfloor pump hours was offline, eight days of data showed the relay hours + 1.8 h track the real figure within ~0.55 h (±0.004 bar); the controller's own demand signals over-read by 1-9 h and were rejected.

**Next: loops in halves, A-B-B-A** (A = Dining + Family, B = Kitchen + Lounge + Hall; one half held shut per night by a permanent setback override, switched at the same time each evening). The order cancels the slow pressure fall over the test, and comparing A nights with B nights cancels any shift in the overall rate after the service. The loft run comes in only if the halves say "upstream".

## 4. Layer 4 in service

- **Commissioned 5 Nov** on both unvented cylinders: pulsed plates (150 ms every 5 s) through 2N7000 MOSFETs, with two sensitivities: **wet** (2.2 MΩ pull-down, droplets) and **running** (the ESP32's internal pull-down, a flow).
- **First catch:** the expansion relief valves weeping on reheats, the classic sign of vessels that have lost their pre-charge. Both vessels were replaced on 11 Nov (the relief valves were kept); the inlet pressures then showed a clear "knee" at the pre-charge and a 3.8 bar peak, with no wet events. The layer detected the fault, then confirmed the fix.
- **Second catch (from 22 Nov):** the right cylinder's expansion relief valve started passing at ~3.7-4.0 bar with the cylinder idle. Eight events were mapped against reheats and inlet pressure; water hammer (tested with temporary 20 ms peak-pressure sensors) and condensation were ruled out. Diagnosis: a passing seat; the cartridge is on the plumber's list ([heating plant doc 05](https://github.com/the-control-cabinet/heating-plant-monitoring-esphome/blob/main/docs/05-dhw-cylinders-expansion-and-tundish.md)). **To 16 Dec: 13 events**, daily at first, easing since early December (longest dry spell ~7.4 days); each event is a drop or a few that leave the plates wet for 20-32 min, at 0.75-4.0 bar against a 6 bar setting. The expansion relief valve is the likelier of the two valves sharing that tundish; the plumber will replace it, and the T&P relief valve is next if the drips continue.
- **Commissioning lessons:** at 2 MΩ every surface matters (a damaged MOSFET, then flux residue, gave false gate voltages); a sensor holder must **drain**, or one drip looks like a long discharge; a loose divider leg made one cylinder read 5 bar, caught because its pin voltage was exactly 1.5× its neighbour's.

## 4a. Layer 1: the gap an audit found (3 Dec 2026)

While adding phone alerts, a check of every automation, script and package found that **none of the three point sensors was referenced anywhere**. The alarm register listed "point sensor wet" (A001) as live, and it wasn't. The utility-room sensor had been reporting **wet since 00:40 on 29 Nov**, 4½ days with no alert. The data at that moment showed no mains flow and no underfloor heating, so it looks like a one-off wetting that soaked the sensing cord rather than a running leak (physical check pending).

**Now built** ([`config/leak_alerts.yaml`](config/leak_alerts.yaml), one package):

| Event | Alert |
|---|---|
| A sensor changes to wet | **Critical** iOS alert (sounds through silent/Do Not Disturb), then up to 5 **silent** reminders 5 min apart: the cord can stay wet for hours |
| Dry again for 2 min | Normal message, with when it went wet |
| Battery low | Normal message |
| After a restart | Compared with a stored list of sensors known to be wet: **new** wet = critical "water detected during restart"; **already known** = quiet "still wet (already known)" |

**Design points:**
- After a restart, sensors come back from `unknown`, which isn't a real change, so the live alert ignores it and the restart check decides instead. Without this, every restart would raise a fresh critical alert for a sensor already known to be wet; and a sensor already wet at startup would never alert at all (exactly how the 29 Nov wetting went unnoticed).
- A "not reporting for 25 h" check was drafted and **dropped**: these sensors may only send data when something changes, so silence isn't proof of failure. It returns once the real report interval is measured.
- Tested with Developer Tools "set state" (no wetting needed): critical, reminders, dry-again and battery alerts all arrived.

**v4 (4 Dec): a second gap, in the fix itself.** The next day two of the three sensors (control room, fridge freezer) were still `unknown`, from the 3 Dec 13:09 restart: they report only when something changes, so after a restart they can stay `unknown` for days. v3 ignored *any* change from `unknown`, so a real leak on either would have been silent. v4 ignores a change from `unknown`/`unavailable` only in the first 3 minutes after the sensor went unknown (the restart window, which the restart check covers); after that it alerts like any other change. Applies to the wet alert, battery low and the known-wet record.

**Utility sensor, closed out (4 Dec).** The damp cord made the sensor flick wet/dry ~40 times in 33 s and **every flick sent a critical alert**. **v5:** the sensor must stay wet for 20 s, a new wet event needs 30 min dry first, and runs beyond 5 are dropped silently (`max_exceeded: silent`). The wet events lined up to the second with the washing machine's conditioner fill pulses (20:44:58-20:45:31, with water-hammer spikes to 3.5-3.6 bar on the mains sensor) and with water emptied into the utility sink; the sensor stayed dry overnight, so no static weep. The sensor sits under the washer's inlet hose and drain and below the sink; the sink waste and the washer hoses get kitchen-roll tests next.

**Layer 2 gets a new input:** the cold mains probe on the incoming main ([mains-water-metering-modbus-rtu doc 08 §9](https://github.com/the-control-cabinet/mains-water-metering-modbus-rtu/blob/main/docs/08-cold-water-temperature-and-cross-check.md)). At rest the pipe should warm towards the room; if it stays cold for hours, water is moving below the flow meter's cut-off (cistern fill valve, a weeping relief valve, a filling-loop top-up). Learning the at-rest curve first.

**Watch for silent sensors (10 Dec): `config/leak_sensor_watch.yaml` v3.** After a restart two sensors showed `unknown` for two days. Zigbee2MQTT proved them alive (check-ins every few hours, battery 100 %): the Sonoff SNZB-05P only sends `water_leak` when it changes, so the unknown was a gap in Home Assistant's state, not a dead sensor, and they would still alert. Two attempts failed before the right signal was found: an unknown leak value isn't "silent" (v1), and Home Assistant doesn't record an MQTT value that hasn't changed, so repeat check-ins were invisible (v2). **v3** takes last seen straight from the MQTT topic with trigger-based template sensors (every check-in counts, value restored across restarts) and pushes when a sensor hasn't been heard for 25 h (alarm A050). Layer 5: the Hall blocks ended 10 Dec with the Hall loop **not singled out**; the manifold gauge is live for a sealed test.

![Zigbee2MQTT devices page: the three leak sensors last seen 7 h, 1 h and 2 min ago](docs/images/z2m-leak-sensors-last-seen-2026-12-10.png)
*10 Dec: Zigbee2MQTT showed all three sensors alive while Home Assistant showed two as `unknown`.*

## 5. Lessons

- **Know what "unknown" means before alarming on it.** A sensor that reports only on change looks unknown after every restart while alive; alarm on silence (last seen), not on the value.

- **Test the exception paths too.** The fix for false alerts after a restart ("ignore changes from unknown") silently disabled sensors that stay unknown for days. Bound every exception in time.
- **An alarm is only live if something listens to it.** Audit sensors against automations, not just the register: a sensor nobody subscribes to is decoration.
- **Point sensors catch only what reaches them.** Flow and pressure analytics catch what you can't see.
- **Compare like with like.** Heating pressure moves ~0.0027 bar per °C at night, so the decay is measured at a fixed water temperature; daytime corrections are unreliable (radiators and screed cool differently).
- **A pump start can fake a leak:** it dips the boiler pressure ~0.1 bar for ~14 min, so the cold minimum only counts while the boiler is off.
- **Isolation clears only what was live during the test.** Anything cold and still while isolated is not cleared, however long the test.
- **Plastic pipe hides contraction:** reopening a cold PE-X section showed only a ~0.004 bar dip, because the pipe shrinks about as much as the water. The reopening step is no evidence either way.
- **A safety-valve discharge is a symptom.** A tundish drip points to an expansion or overpressure problem upstream.
- **An alarm needs debounce and a new-event rule.** A flickering contact is one event, not forty critical alerts.
- **An actuator override is not isolation:** a loop held shut by its actuator stays at system pressure, so it only tests for leaks that need heat or flow.
- **Correlation can't split circuits that run together:** underfloor and radiator hours moved together (r 0.92-0.94), so only physical isolation could locate the leak.

## 6. Roadmap

- [x] Layer 3: calibrated transducer, nightly temperature-corrected tracker, backfill.
- [x] Layer 4: tundish sensors and inlet pressures with alerts.
- [x] Layer 5: first isolation (underfloor vs radiators).
- [x] Layer 5: Hall loop test (3-6 Dec): part, then the on/off blocks (6-10 Dec): Hall **not singled out** (a Hall-shut night lost as much as a Hall-on one; the early "share" rested on too few nights).
- [ ] Layer 5: sealed manifold test (gauge live 10 Dec); tissue checks; plumber loop pressure tests hot and cold, and repairs.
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
