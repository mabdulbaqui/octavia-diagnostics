# Handoff: start here in a new session

Read this, then `car-profile.md` and `diagnostics-log.md`, and continue the hard-starting diagnosis.

## Draft warning (2026-12-28)
The owner says these notes are a small early draft: incomplete, and some of it is not correct. Until re-checked:
- **From the Launch report:** VIN, model year, odometer, fault codes and the list of modules that answered.
- **From the notes, to confirm with the owner:** symptoms, past repairs, market name, tools.
- **Guesses, do not rely on them:** engine type, automatic gearbox, the cause of every fault.

## Where things stand (2026-12-28)
- **Latest scan, 14:54:** only 00470 (gateway) remains. The other codes from 13:04 are gone, probably cleared; the owner has not confirmed this. Not proof of a repair.
- Live data at idle (14:09): coolant 99 °C, believable when hot. A cold reading is still needed.
- Main lead (code seen at 13:04, absent at 14:54): P0116 (coolant temperature signal implausible). It fits the hard starting but is **not proven**. No parts should be bought yet.
- Safety item (code seen at 13:04, absent at 14:54): P1429 (brake vacuum pump circuit). Result of the brake pedal check: not reported yet.

- Laptop session findings, including how to transfer files by Bluetooth and notes on 00470: `research/2026-12-28_laptop-session.md`.

- Launch manual read; exact taps for the next readings are in `tools.md`, "Collecting data".
- Arabic report for the technician: `reports/2026-12-28_technician-report-ar.pdf`.

## Waiting for the owner
1. Brake pedal check result (steps in `diagnostics-log.md`).
2. Were the codes cleared on 2026-12-28? If P0116 or P1429 returns, save its freeze frame before anything is cleared.
3. Version Information for modules 01 and 02 (engine code, ECU part number, gearbox).
4. Cold-start recording of module 01: coolant temp, intake air temp, RPM, battery voltage, plus outside temperature.
5. Answers: hard to start cold, hot or both? Is the radio original or aftermarket?
6. Module 19: is 00470 sporadic? Read Data Stream entries for comfort / door / single wire.
7. The other 9 reports on the tablet (13 listed, 4 received). Also Intelligent Diagnosis > Maintenance record, and Diagnostic History.
8. Corrections to the draft notes.
9. Dash fuse 31 (vacuum pump, 20 A): check it against the fuse card. Details in `research/2026-12-28_car-research.md`.
10. Data sticker photo (engine and gearbox codes), and the Takata airbag check on Škoda's site.
11. Low priority: five close-ups to finish the cable list, see `research/2026-12-28_cables.md`.

## How reports arrive
- **Link:** `https://usglfile.dbscar.com/...pdf`, downloaded with curl into `reports/`. The cloud environment already allows this site.
- **Bluetooth (works):** pair the tablet, run `fsquirt.exe` on the laptop, choose Receive files, then send.
- **Gmail:** the connector is linked to the owner's Claude account. Search only for car report emails (subject `Octavia report`, or containing `dbscar.com`). Read only: do not send, label or delete mail.
- File names: `reports/YYYY-MM-DD_<type>.pdf`, with a `.txt` extracted by `pdftotext -layout`.

## Keeping cloud and laptop in step
- Start of a session: `git pull`. End of a session: update the log and this file, commit, `git push`.
- Work in one place at a time.
- Keep the GitHub repository **private**: the files contain the VIN.
