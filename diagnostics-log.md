# Diagnostics log

## 2026-12-28: first review
**Source:** `reports/2026-12-28_health-report.pdf`, downloaded and checked: the fault list matches CLAUDE.md. The report has no live data, freeze frames, part numbers or coding. Nothing was cleared or changed on the car.

### What the engine faults mean
- **P0116** is a *plausibility* fault: the coolant temperature signal is electrically valid but does not match what the engine computer expects. Think of a monitoring agent that is online but reporting wrong numbers. Possible causes: the sensor, its connector or wiring, a thermostat stuck open, or low coolant / trapped air.
- **Link to hard starting:** the engine computer uses this temperature to decide how much fuel to inject at start. If a cold engine is reported as warm, it gets too little fuel. This fits the symptom but is **not proven** yet.
- **P1429** is the control circuit of the electric pump that helps supply vacuum for brake assist. Possible causes: wiring or connector, fuse/relay, the pump, or its control. A leaking vacuum hose there could also upset starting, so inspect the hose at the same time (hypothesis).

### Fault status
Only the climate fault is marked "Passive/Sporadic". Neither engine fault is, so treat both as possibly present now rather than leftovers from the battery change. A rescan will confirm.

### Communication faults
- **01304 / 01305 (radio, infotainment bus):** the gateway expects a radio and hears nothing. Expected if the original radio was replaced with an aftermarket one; otherwise check the radio's fuse and connector.
- **00470 (comfort bus, single wire):** one of the two data wires has a break, or did at some point. Both doors also have mirror faults, so the cable bundles at the door hinges are worth a look (hypothesis).
- None of these explains the hard starting.

### Conclusion so far
Do not buy parts yet. The cold-start temperature comparison decides between the sensor side and the fuel-pressure side.

### Next tests
1. **Brake assist check, parked, before driving.** Engine off, press the pedal 5 times, hold it down, start the engine. The pedal should sink slightly. If it stays hard, do not drive; have the brakes checked.
2. **Coolant level**, engine fully cold only.
3. **Before clearing anything:** save the freeze frame of P0116 and P1429.
4. **After a night parked, ignition ON, engine OFF:** note coolant temp, intake air temp and outside temp.
   - All within about 5 °C: the sensor is believable when cold. Look at the thermostat (warm-up) and fuel pressure.
   - Coolant clearly different: sensor, connector or wiring.
5. **Record the start:** RPM, coolant temp, intake air temp, battery voltage.
   - RPM stays 0 while the engine is turning: suspect the crankshaft sensor.
   - Voltage below about 9.6 V: starter, cables or battery.
6. **On a different cold morning, prime test:** ignition ON 3 s, OFF, ON 3 s, start. A much faster start points to fuel pressure leaking away overnight.
7. **Record the warm-up:** coolant should climb steadily to about 85-100 °C and stay there. Stuck well below that suggests the thermostat.

### Open questions
- Is the radio original or aftermarket?
- Is it hard to start cold, hot, or both?
- Engine code and ECU part number.

## 2026-12-28: laptop session
- Bluetooth transfer from the tablet to the laptop works; 10 manuals received.
- Owner saw 00470 again in the tablet. It was already in the first report. Cause not found yet; details in `research/2026-12-28_laptop-session.md`.
- No new scan report, freeze frame or live data yet. Brake pedal check still not reported. Claude cleared and changed nothing on the car; see the next entry about codes that disappeared.

## 2026-12-28: second scan (14:54) and live data (14:09)
**Source:** `reports/2026-12-28_1409_live-data-idle-1.pdf`, `reports/2026-12-28_1410_live-data-idle-2.pdf`, `reports/2026-12-28_1454_health-report.pdf`.

- **Only 00470 remains.** P0116, P1429, U111300, 01304, 01305, 01706 and 00944 are no longer listed.
- Probably cleared between 13:04 and 14:54, **not confirmed by the owner**. If cleared, the earlier freeze frames are probably lost, and the engine codes may need driving or a cold start to return.
- 00470 still being listed suggests a fault that is present now.
- **Coolant 99 °C at idle** is believable for a hot engine, so a thermostat stuck open is less likely. It does not clear the sensor: the cold reading is what matters for starting.
- Intake air 64.5 °C is high but possible at idle in a hot engine bay. Charging voltage 13.43 V is slightly low; watch it.
- An OK result does not prove the brake vacuum pump works. Brake pedal check still not reported.

**Next:** do not clear codes. Before the first start tomorrow, ignition on, engine off: Report of the same live data page, plus outside temperature. Then time the start and run a new Health Report.

## 2026-12-28: manuals read (cloud session)
- Read the product manual's sections on faults, live data and reports, plus the FAQ and quick start guide. Steps added to `tools.md`.
- They are tool instructions only: no Octavia repair data, and no new evidence about the hard starting.

## 2026-12-28: new reports checked (cloud session)
- Compared all three new PDFs with the 13:04 report: the same 12 modules answered at 13:04 and 14:54, and only 00470 is left.
- 01304 and 01305 did not come back. That fits old, stored codes better than a radio that is permanently silent (inference, a later scan will confirm).
- The tablet lists 13 reports; 4 are in the repo. The other 9 have not been seen: they may be older history or Version Information.

## 2026-12-28: cable research (cloud session)
- Researched every cable in the Launch case from the owner's photos. The Octavia needs only the VCI dongle, optionally with the OBD II extension cable. Details: `research/2026-12-28_cables.md`.
- No effect on the hard-starting diagnosis.

## 2026-12-28 data: technician report in Arabic (cloud session, written later)
- Made `reports/2026-12-28_technician-report-ar.html` and `.pdf`: all 8 codes, what to check, hard-start test steps and blank fields for workshop readings.
- Online copy (private to the owner): https://claude.ai/artifact/PeDz3G8v6GsNLwwkDD71Te
- No new scan data. Nothing was changed on the car.

## 2027-01-02: cable and community research (cloud session)
- See `research/2027-01-02_cables-egypt.md`. No new car data; nothing changed on the car.
