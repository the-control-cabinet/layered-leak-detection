# Changelog

## [0.7.0] - 2026-12-18 (batch 41)
- §3: vent caps ruled out (numbers and direct checks), two void nights (service drain, radiator bleed), a validated stand-in for pump hours, the halves test set up A-B-B-A. §4: the right relief valve to 16 Dec (13 events, easing, replacement booked); corrected: the 11 Nov visit replaced the vessels, not the relief valves. Status line.

## [0.6.0] - 2026-12-15 (batch 40)
- §3: vent-cap night 2 and the decision rule (a mild night expects about the scatter); status line.

## [0.5.0] - 2026-12-14 (batch 39)
- §3: loss vs underfloor hot-flow hours (7 nights), expected loss from pump hours, zone fingerprint (no single loop), dry exposed parts, a method error caught and corrected, vent-cap night 1, elimination order. Status line.

## [0.4.0] - 2026-12-13 (batch 38)
- §3: two sealed-manifold runs (isolating valve passes, method retired); cold-day test with the valves open (leak needs the underfloor running, suspects re-ranked); leak vs heating hours; vent-cap test running.
- Status line (13 Dec); About text updated.

## [0.3.8] - 2026-12-10 (batch 36, photos)
- Screenshot: Zigbee2MQTT last seen for the three leak sensors (README §4a).

## [0.3.7] - 2026-12-10 (batch 35)
- New `config/leak_sensor_watch.yaml` v3 (last seen from MQTT, 25 h silence alarm A050); README §4a addendum and a lesson on alarming on "unknown"; layer 5 Hall verdict.

## [0.3.6] - 2026-12-09 (batch 34, repo review)
- Review fixes: short version (leak range and 1.2 bar basis, Hall share not heat-driven, transducer), right cylinder fault restated as an expansion relief valve lifting at ~3.6 bar, where-it-stands 9 Dec (mains night minimum clean), roadmap wording.

## [0.3.5] - 2026-12-09 (batch 32)
- Hall dose result (didn't scale), 1.2 bar pressure basis, mains night minimum clean; roadmap line.

## [0.3.4] - 2026-12-07 (batch 30)
- Hall on/off blocks: first Hall-on reading 0.053 bar/day; quiet-spell regression (~7× per UFH hour with the Hall calling, not yet firm); Hall dose 7 Dec; roadmap line.

## [0.3.3] - 2026-12-06 (batch 29)
- **`leak_alerts.yaml` v5:** 20 s wet debounce, a new event needs 30 min dry, extra runs dropped silently (a damp cord sent ~40 critical alerts in 33 s). Utility sensor events matched to the washer's fill pulses and sink use; closed out.
- **Hall loop test verdict "part"** (0.018-0.028 bar/day shut vs 0.035-0.044); an actuator override is not isolation; next: on/off blocks, sealed manifold test, plumber tests. Lessons and roadmap.

## [0.3.2] - 2026-12-04 (batch 28)
- **`leak_alerts.yaml` v4:** a change from unknown/unavailable is ignored only within 3 min of the sensor going unknown (two sensors had been unknown since a restart, so v3 would have missed a real leak on them). §4a: the second gap, the open utility sensor question, the cold mains probe as a new layer 2 input; lesson on bounding exceptions.

## [0.3.1] - 2026-12-03 (batch 24)
- **Layer 1 gap found and closed:** the three point sensors had no automation (one wet unnoticed since 29 Nov). New §4a and `config/leak_alerts.yaml`: critical first alert, silent reminders, dry-again, battery low, and a restart check that tells new from already-known wet sensors. Status line, layer table and lessons updated.

## [0.3.0] - 2026-12-02 (batch 23)
- **Rebuilt around the live leak hunt:** all five layers in use. Layer 3 nightly temperature-corrected tracker and backfill; layer 5 underfloor isolation verdict (leak on the underfloor side) and the Hall loop test; layer 4's second catch (right relief valve passing seat, 8 events).
- Alarm priorities aligned with the alarm register (P1, P2, P4; alarm IDs); lessons added (pump-start dips, what isolation clears, PE-X contraction, correlation limits); roadmap ticked; the November updates folded into section 4.
- Leak layers CSV statuses updated.

## [0.2.1] - 2026-11-11 (evening)
- Layer 4: fix confirmed (new vessels, 3.8 bar peak, no wet events), tundish water test and the holder drainage lesson, a false 5 bar traced to a loose divider leg.

## [0.2.0] - 2026-11-11
- Layer 4 live: tundish sensors commissioned (wet + running), first in-service detection (weeping relief valve), commissioning lessons, inlet pressure gauges as an early warning; layer status updated.

## [0.1.0] - 2026-10-27
- Five-layer strategy, alarm priorities, slow-leak case, example alerts, roadmap (automatic shut-off).
