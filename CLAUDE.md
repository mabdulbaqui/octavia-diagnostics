# Car diagnostics project: 2010 Škoda Octavia

You are helping me diagnose and fully document my car using the diagnostic tools connected to this laptop. Goal: collect **every detail** about this car (all modules, part numbers, coding, faults, live data) and fix the hard-starting problem.

## The car
- **Model:** Škoda Octavia Mk2 facelift (chassis 1Z, VW-group PQ35 platform). Sold in Egypt; the facelift was marketed there as "Škoda Fantasia".
- **Year:** 2010
- **VIN:** TMBDA11ZXA2097134
- **Odometer:** 219,760 km (as of 2026-12-28)
- **Location:** Cairo, Egypt (hot climate)
- **Engine / gearbox:** unknown yet. Read the engine code, ECU part number and gearbox type from module 01 / 02 identification.
- **Diagnostics:** CAN via gateway (module 19). Older VAG protocols: VW TP 2.0 + KWP2000 (some modules may be UDS).

## Main problem
- **Hard starting:** the engine takes a long time to start and needs several key turns.
- **Already replaced:** battery, fuel pump.

## Scan results (Launch Health Report, 2026-12-28 13:04)
- **01 Engine Electronics (2 faults):**
  - **P0116:** Engine coolant temperature sensor, range/performance. **Prime suspect for hard starting.**
  - **P1429:** text cut off on screen ("Brake V…"). Read the full description.
- **08 Climate Control:** U111300 (function limited due to faults received from other modules).
- **19 Data Bus / Gateway (OBD):** 00470, 01305, 01304 (Radio), network/communication faults.
- **42 Driver's Door:** 01706 (mirror related).
- **52 Passenger Door:** fault present (not read yet).
- The communication faults are probably left over from the battery replacement or low voltage. Clear them and rescan to see which ones come back.

## Diagnosis plan for hard starting
1. **Cold engine first** (car left overnight). Read live data before starting: coolant temperature vs intake air temperature vs outside temperature. They should be close. A big gap or an implausible value (-40 °C, 80+ °C when cold) means the coolant sensor or its wiring is bad.
2. **Record while cranking:** RPM, coolant temperature, IAT, fuel rail/low-pressure fuel pressure (if available), battery voltage during crank.
3. **Prime test:** ignition ON 3 s → OFF → ON 3 s → start. If it starts much faster, the fuel system is losing pressure overnight (injector leak, check valve, regulator).
4. **If RPM reads 0 while cranking**, suspect the crankshaft position sensor.
5. **Check the thermostat** too: an engine that runs too cool can also set P0116.
6. Look up P1429 for this engine and explain it.

## Tools I own
- **Launch X-431 PRO GT** (wife's tablet, 2019): Android (reportedly 7.0), 8-inch, Bluetooth **DBScar IV** VCI, charges via 5V 2A barrel jack. USB debugging is enabled, but no USB data port has been found. Software: VW V28.45, app V6.00.016. It supports full-system diagnosis, live data recording, freeze frame, actuation tests and coding.
  - Reports: User Info → My Report → Health Reports. Recordings: My Report → Recorded Data.
  - Share menu has: Mailbox, PrinterShare, Send by LAN, Save to ES, ES Sender, Outlook.
- **Case with many OBD-I adapters** (not needed; the car is OBD-II).
- **Considering buying:** clone VCDS HEX-V2 cable (2,400 EGP locally).

## Getting data from the Launch tablet (main workflow)
- The tablet uploads each report to Launch's cloud and gives a PDF link like `https://usglfile.dbscar.com/ait_report/...pdf`. When I paste a link, download it into `reports/` (curl) and extract the text (e.g. `pdftotext -layout`, install poppler if missing). In a cloud VM, curl to `usglfile.dbscar.com` may be blocked by the network allowlist: if so, read the link with the WebFetch tool instead and save the extracted text to `reports/`, and tell me to allow that domain in Settings > Capabilities. Then analyse it and update `car-profile.md` and `diagnostics-log.md`.
- First report: `https://usglfile.dbscar.com/ait_report/20261228/ac/c7/ac5618a9e9d9359311e0bb829a0aa4c7.pdf` (2026-12-28 Health Report). Full fault list:
  - 01 Engine: P0116 coolant temp sensor 1, range/performance, implausible signal; P1429 brake vacuum pump activation, open circuit or short to ground (safety: brake assist).
  - 08 Climate: U111300 function limitation due to received fault (passive/sporadic).
  - 19 Gateway: 00470 comfort databus single-wire open circuit; 01305 infotainment databus no signal; 01304 radio no signal.
  - 42 Driver door: 01706 mirror adjustment switch implausible. 52 Passenger door: 00944 heated outside mirror electrical fault.
  - OK: 02 transmission, 03 ABS, 15 airbag, 16 steering column, 17 instrument cluster, 25 immobilizer, 44 power steering.
- When a report or screenshot is missing something, tell me exactly which tablet screen to open and what to save next.

## How to connect (in order of preference)
1. **Launch tablet reports (works today):** the PRO GT reportedly runs Android 7.0 and has no USB data port, so ADB control is unlikely. I'll export reports from the tablet (Share → Outlook/Mailbox) and save them in `./reports/` in this folder. Read and analyse them there.
2. **Direct live data (recommended purchase):** a USB ELM327 adapter (Vgate vLinker FS USB, or a Classic Bluetooth Vgate iCar2 from Jumia, about 1,215 EGP) + an OBD MCP server such as `petrpatek/obd2-mcp-server` or `janspoerer/mcp_obd_ii`. Engine only (standard OBD-II), which is enough for P0116 and the hard start: coolant temp (PID 0x05), IAT (0x0F), RPM (0x0C), fuel trims (0x06/0x07), MAF/MAP, freeze frame (Mode 02), pending codes (Mode 07). **Never call any clear_dtc tool** without asking me.
3. **Full-system later:** VCDS cable (read Auto-Scan .txt logs from the VCDS Logs folder).
4. **Worth one try:** with the tablet and laptop on the same Wi-Fi, run `adb connect <tablet-ip>:5555`. If it connects, use Android-MCP (`claude mcp add android-mcp -- uvx --python 3.13 android-mcp`) to drive the Launch app.

## Rules (important)
- **Read-only by default.** Never clear fault codes, run actuation tests, change coding/adaptations or flash anything without asking me first and explaining the risk.
- Before any coding change, save the original coding of that module.
- Keep battery voltage healthy during long sessions (engine running or a charger connected).
- Don't drive the car while a session is running.

## What I want from you
1. Get a full **Auto-Scan of every module**: part numbers, software versions, coding, fault codes with freeze-frame data.
2. Build `car-profile.md`: a complete record of this car (engine code, gearbox, every module and its identification, current coding, fault history with dates).
3. Diagnose the hard-starting problem using live data, and tell me which part to replace and why.
4. Keep a dated log in `diagnostics-log.md` of every scan, finding and repair.
5. Explain things simply. I'm a sysadmin, not a mechanic.

## Session routine
- At the start, run `git pull` (if a remote is set) and read `HANDOFF.md`, `car-profile.md` and `diagnostics-log.md`.
- At the end, update those files, commit and push.
- Gmail is for reading car report emails only: search subject `Octavia report` or `dbscar.com`; never send, label or delete mail.
