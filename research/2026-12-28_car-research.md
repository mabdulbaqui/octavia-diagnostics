# Car research, 2026-12-28

Condensed from a research agent's report on public sources. Only the items marked **re-checked** were opened a second time. Engine and gearbox are **not confirmed**.
WM = workshop-manuals.com, a third-party copy of factory manuals.

## Sites that received the VIN (owner approved)
- Škoda general recall checker, https://recall.skoda-auto.com/004/en-com : "No relevant recall campaigns have been launched."
- NHTSA vPIC (US government decoder): no engine or gearbox information.
- **Not checked:** Škoda's separate Takata airbag checker, https://recallactions.skoda-auto.com/004/en-com (reCAPTCHA, the owner must do it). The result above does not cover Takata.

## Engine and gearbox: likely 1.6 MPI 75 kW + 6-speed 09G automatic, not confirmed
- Clues: fifth VIN character "A" in an unofficial table (https://www.drive2.ru/l/604650307368011710/), module 02 answered the scan, and the electric brake vacuum pump V192 is used with petrol + automatic + EU4 (https://www.vag-technique.fr/ext_files/ssp/vw/SSP_257_Electric_vacuum_pump_for_brake_servo_unit_Design_and_Function.pdf).
- P1429 alone does not identify the engine: WM diagrams also show the pump on the 1.4 TSI and 1.8 TSI.
- Facelift petrol range: 1.4 MPI CGGA, 1.2 TSI CBZB, 1.4 TSI CAXA, 1.6 MPI BSE/BSF/CMXA, 1.8 TSI CDAA, RS CCZA (https://www.automoli.com/au/vehicles/skoda/octavia/octavia-ii-facelift-2009-3094/).
- **To settle it:** the data sticker (likely boot floor, rear left, with a copy in the service book). On the 1.6 MPI the engine code is also on the timing belt guard sticker.

## P1429, brake vacuum pump (safety)
- **Re-checked:** Ross-Tech says check the fuses, then the wiring, then control module J542. https://wiki.ross-tech.com/wiki/index.php/17837/P1429
- **Re-checked:** a 2010 Octavia fuse list gives dash fuse 31, 20 A, vacuum pump. It also lists the pump at F21 in one version of the engine-bay box. https://www.autogenius.info/skoda-octavia-2010-fuse-box-diagram
- The May 2009 BSE wiring diagram (WM) also shows fuse SC31, 20 A. Confirm against the car's own fuse card.
- Same rating only. If a new fuse blows, stop: the pump or wiring may be shorted.
- A pump fault may switch off the A/C compressor (VW document above), which may explain U111300 (likely, not proven).

## P0116, coolant temperature
- Ross-Tech: wiring/connections or sensor G62. https://wiki.ross-tech.com/wiki/index.php/16500/P0116/000278 A stuck thermostat or low coolant is also possible.
- Link to hard starting: likely, unproven.

## Other hard-start causes, if it is the 1.6 MPI
- **Fuel pressure leaking away:** about 4 bar, at least 3 bar after 10 minutes (WM). The regulator is separate from the pump, so a new pump does not rule it out. A garage can test it with a gauge.
- **Crankshaft sensor G28:** 730-1000 ohm (WM). RPM staying at 0 while cranking is the clue.

## What the Launch can and cannot record
- Yes: identification, faults, freeze frame (emission faults only), live data. Coding and adaptation values: likely, not in this manual. Mileage per module and key count: unknown.
- No: immobiliser PIN, key secrets, the ECU program. A saved record is not a clone. A real memory backup needs other tools and can disable the car. Not advised.

## History sources
- Current importer: Kayan, hotline 19112 (https://www.masrawy.com/autos/autos_news/details/2026/8/10/3030848). Before about 2017: ARTOC Auto, so early records may not have moved. Fee and release policy unknown.
- Škoda customer care: +420 236 090 002, infoline@skoda-auto.cz
- No official Egyptian online repair history by VIN was found. Independent-garage work cannot be recovered without invoices.
- On the car: battery and part date codes, oil and timing-belt stickers, tyre DOT codes.

## Connection
- Best route: owner taps, tablet saves, Bluetooth sends, Claude reads.
- Worth one test: casting the tablet screen to Windows 11 "Wireless Display" (view only; tablet support unknown).
- remote.x431.com needs a Launch technician account and gives full control of the tool. Not recommended for AI use.
- ADB over Wi-Fi normally needs a USB connection first before Android 11. No legitimate PC software was found for the VCI dongle.
