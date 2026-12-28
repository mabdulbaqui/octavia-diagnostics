# Launch X-431 PRO GT: cables and manual

Identified from the owner's photos on 2026-12-28. **Read** = label legible in the photo. **Likely** = judged from shape. **Unknown** = needs another photo.

## Short version
The Octavia has a standard 16-pin socket. It needs only the **VCI dongle**, plus the straight 16-pin (OBD II) extension cable if the dongle does not fit. Every brand adapter below is for other, older cars.

> **Voltage warning:** the cigarette-lighter cable and the battery-clamp cable carry the car's 12 V. The tablet charges from 5 V. **Never plug either one into the tablet**, even if the plug fits.

## Cables
Detailed research, sources and safety notes: `research/2026-12-28_cables.md`. Where they differ, that file is newer.

| What it looks like | What it is | Confidence | Use on the Octavia? |
|---|---|---|---|
| Label `SG-14` | SsangYong 14-pin adapter | Read | No |
| Label `NN 14+16` | Nissan 14-pin + 16-pin adapter | Read | No |
| Label `DU-4` | Daihatsu 4-pin adapter (kit lists include a "Daihatsu-4"; none mention "DU-4") | Likely | No |
| Label `UNIVERSAL-...`, with thin loose leads | Universal jumper adapter, for connecting single pins by hand | Partly read | **No.** A wrong pin can cause damage |
| Short cable, one black and one white flat plug | Older VW/Audi 2x2-pin adapter (black = power, white = data) | Confirmed by shape | No. For VW-group cars without a 16-pin socket |
| Large round plug with threaded ring | BMW 20-pin or Mercedes 38-pin adapter | Likely, brand unclear | No |
| Yellow 4 mm banana plug | Most likely the third lead of the UNIVERSAL adapter | Likely | No |
| Red/blue/black wires to a small white plug | Brand adapter | Unknown | No |
| Thick cable: screw-in D-plug, 16-pin plug, round power socket | OBD I main adapter: joins a brand adapter to the dongle | Likely | No |
| Cigarette-lighter plug to round plug | 12 V power for the OBD I main adapter | Likely | No |
| Red and black cable with clamps and in-line fuse | 12 V battery power for the OBD I main adapter | Likely | No |
| Small glass tubes | Spare fuses for the power cables | Likely | - |
| USB cable with grey/white wide connector | Possibly a USB-to-serial or USB-to-disk adapter; not in the Launch package list | Unknown | Needs a photo of the wide end |

## How the brand adapters are used (other cars only)
Car's old socket -> brand adapter -> OBD I main adapter (tighten the screws) -> VCI dongle. If that socket has no power, feed the main adapter from the lighter **or** battery cable. Source: sibling PRO Series manual, seen through search excerpts.

## Manual
- Exact model: [X-431 PRO GT User Manual](https://www.manualslib.com/manual/1822845/Launch-X-431-Pro-Gt.html), V1.00.000, revised 2019-08-15. Open it in a normal browser; the site blocks automated reading, but the full manual was copied from the tablet and is saved as `manuals/product_manual_en.pdf`.
- Sibling: [X-431 PRO Series User Manual](https://www.manualslib.com/manual/1990402/Launch-X-431-Pro-Series.html). Menus may differ.
- Quick start guide: saved as `manuals/quickstart_en.pdf`. No photo of the printed copy is needed.

What is known from the PRO GT manual:
- Health Report (Quick Test), System Scan and System Selection are listed in the contents.
- The **Report** button saves the current data as text; saved reports are under User Info -> My Report.
- Charging is through the DC-IN port with the supplied cable ([p.15](https://www.manualslib.com/manual/1822845/Launch-X-431-Pro-Gt.html?page=15)).

## Collecting data (from the product manual, page numbers as printed)
- **Screenshot:** the picture icon in the bottom bar captures any screen. Files go to the Screenshots folder (section 3.4).
- **Freeze frame:** module > Read Fault Code > Freeze Frame. Emission-related faults only (p.30).
- **Identification:** module > Version Information (p.29).
- **Report** button: saves the current screen's data as text, under User Info > My Report (p.30, 36).
- **Live data:** Read Data Stream > tick items > OK > **Record** (p.31-36). Combine shows up to 4 items on one graph.
- **Recordings** are `.x431` files under My Report > Recorded Data. The manual only describes playing them back on the tablet, so take screenshots of the playback (Graph, Combine or Value) to share them (p.59-60).
- Set the tablet clock correctly first: recordings are named by start time (p.36).
- The dongle needs 9-18 V (quick start guide), so it may drop out during cranking.
