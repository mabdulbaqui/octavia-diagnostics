# Laptop session findings, 2026-12-28

Labels: **Confirmed** = read in the owner's manual or seen on the laptop. **Weak** = search summary or forum, not verified.

## Connecting to the tablet
- **Confirmed:** the manual lists one socket on the tablet, the round DC-IN charging port. The supplied cable is "USB to DC", for power. Windows never recognised the tablet over USB. (An unknown USB device was present on the laptop; it was never shown to be the tablet.)
- **Confirmed:** Bluetooth file transfer from the tablet (`X-431 PRO GT`) to the laptop works. Pair first. On the laptop run `fsquirt.exe`, choose Receive files, and leave it waiting before sending.
- **Not tested:** ADB over Wi-Fi (needs the tablet's IP address), and "View on PC" in ES File Explorer (from general knowledge, not in the manual).
- No MCP on the laptop can talk to the car. The Chrome extension was not connected.

## Useful tablet menus (product manual)
| Need | Menu |
|---|---|
| Past records for this VIN on Launch's server | Intelligent Diagnosis > Maintenance record |
| Earlier scans on this tablet | Diagnostic History (do not tap Delete) |
| Readings saved as text | **Report** button inside Read Data Stream or Read Fault Code |
| Recordings | **Record** button; saves `.x431`, which may not be readable elsewhere |
| Freeze frame | Read Fault Code > Freeze Frame |
| Part numbers and software | each module > Version Information |
| Files / screenshots | Other Modules > ES File Explorer / Album |

Stay out of: Clear Fault Code, Actuation Test, Reset menu (immobiliser, throttle, injector coding).
The car plug needs 9-18 V, so it may drop out while cranking if the battery voltage falls low (inference).

## Code 00470: comfort databus in single wire
- Same fault as in the first report, not a new one. The owner has seen it again on the tablet; sporadic or permanent not reported yet.
- **Ross-Tech:** wiring/connectors between modules, or a faulty module on the bus. Check measuring blocks, then wiring. https://wiki.ross-tech.com/wiki/index.php/00470 and https://wiki.ross-tech.com/wiki/index.php/01336
- **Weak:** an Octavia Mk2 owner had it with both front doors and the gateway involved. https://www.briskoda.net/forums/topic/273750-00470-combination-databus-in-single-wire/ (page blocked, summary only)
- **Weak:** replacing the original radio can leave radio codes such as 01304. https://www.briskoda.net/forums/topic/485832-avoiding-fault-codes-after-removing-oe-radio-for-chinese-head-unit/ (page blocked, summary only)
- First suspect, not proven: the wiring between body and front doors, because modules 42 and 52 also have faults.
- No source found linking it to hard starting. The exact gateway measuring block numbers were not found.
- Next: module 19 > Read Data Stream, look for comfort / door / single wire. Check carpets and door sleeves for damp.

## Manuals received (`manuals/`)
Useful: `product_manual_en`, `quickstart_en`, `FAQ_en`. Not relevant to this car: the four ADAS files; `COVER_EN` and `INTRODUCTION_EN` (Australian Ford); `ATTENTION_EN` is a generic note.

## Background research
Engine options, P0116, P1429, history sources and connection options: `2026-12-28_car-research.md`.
