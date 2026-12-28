# Car profile: Škoda Octavia Mk2 facelift (1Z), 2010

Status words: **Confirmed** = read from the car or given by the owner. **Likely** = inferred, still to be checked. **Unknown** = not read yet.

## Identity
| Item | Value | Status |
|---|---|---|
| VIN | TMBDA11ZXA2097134 | Confirmed (report) |
| VIN breakdown | TMB = Škoda, Czech Republic; positions 7-8 "1Z" = Octavia II; position 10 "A" = model year 2010 | Confirmed |
| Market name | Octavia "Fantasia" (Egypt, facelift 2009-2013) | Confirmed |
| Odometer | 219,760 km on 2026-12-28 | Confirmed (report) |
| Engine code | Probably a 1.6 MPI 102 hp petrol, because that is the 2010 Fantasia commonly listed in Egypt | **Likely, not read** |
| Gearbox | Module 02 answered the scan, which suggests an automatic. Type and code not read | **Likely, not read** |
| ECU part number / software | - | Unknown |

## Modules
The Result column is the 13:04 scan. At 14:54 every module was OK except 19 Gateway (00470).

Source: `reports/2026-12-28_health-report.pdf` (Launch, 13:04:43, vehicle software V28.45, app V6.00.016). It contains no part numbers, software versions, coding or freeze frames, so those columns need a separate reading.

| Addr | Module | Result | Part no. | Software | Coding |
|---|---|---|---|---|---|
| 01 | Engine | 2 faults | ? | ? | ? |
| 02 | Transmission | OK | ? | ? | ? |
| 03 | ABS | OK | ? | ? | ? |
| 08 | Climate | 1 fault | ? | ? | ? |
| 15 | Airbag | OK | ? | ? | ? |
| 16 | Steering column | OK | ? | ? | ? |
| 17 | Instrument cluster | OK | ? | ? | ? |
| 19 | Gateway | 3 faults | ? | ? | ? |
| 25 | Immobilizer | OK | ? | ? | ? |
| 42 | Driver's door | 1 fault | ? | ? | ? |
| 44 | Power steering | OK | ? | ? | ? |
| 52 | Passenger door | 1 fault | ? | ? | ? |

## Live data, engine idling, 2026-12-28 14:09
| Reading | Value |
|---|---|
| Engine speed (G28) | 736 rpm |
| Battery voltage (terminal 30) | 13.43 V |
| Coolant temperature (G62) | 99 °C |
| Intake air temperature (G42) | 64.5 °C |
| Engine load | 20.8 %, then 19.6 % |
| Altitude correction | -3.12 % |

Two captures about 33 s apart. In the PDFs the values sit one row lower from "Vehicle Speed" onwards, because the vehicle speed and load status rows wrap; the table above is realigned.

## Fault history
| Date | Module | Code | Meaning | State |
|---|---|---|---|---|
| 2026-12-28 | 01 | P0116 | Coolant temp sensor 1, range/performance, implausible signal | Seen 13:04, not marked sporadic; absent 14:54 |
| 2026-12-28 | 01 | P1429 | Brake vacuum pump activation, open circuit or short to ground | Seen 13:04, not marked sporadic, **safety**; absent 14:54 |
| 2026-12-28 | 08 | U111300 | Function limited because of a fault received from another module | Seen 13:04, passive/sporadic; absent 14:54 |
| 2026-12-28 | 19 | 00470 | Comfort databus, single-wire / open circuit | **Still present** at 14:54 |
| 2026-12-28 | 19 | 01305 | Infotainment databus, no signal | Seen 13:04; absent 14:54 |
| 2026-12-28 | 19 | 01304 | Radio, no signal | Seen 13:04; absent 14:54 |
| 2026-12-28 | 42 | 01706 | Mirror adjustment switch, implausible | Seen 13:04; absent 14:54 |
| 2026-12-28 | 52 | 00944 | Heated outside mirror, front passenger side, electrical fault | Seen 13:04; absent 14:54 |

"Absent" does not mean repaired. The codes may have been cleared between the two scans; the owner has not confirmed this.

## Repairs
| Date | Work | Effect on hard starting |
|---|---|---|
| before 2026-12-28 | Battery replaced | Not fixed |
| before 2026-12-28 | Fuel pump replaced | Not fixed |
