# Handoff: start here in a new session

Read this, then `car-profile.md` and `diagnostics-log.md`, and continue the hard-starting diagnosis.

## Where things stand (2026-12-28)
- The first Launch Health Report is saved in `reports/` and analysed. Nothing has been cleared or changed on the car.
- Main lead: P0116 (coolant temperature signal implausible). It fits the hard starting but is **not proven**. No parts should be bought yet.
- Safety item: P1429 (brake vacuum pump circuit). Result of the brake pedal check: not reported yet.

## Waiting for the owner
1. Brake pedal check result (steps in `diagnostics-log.md`).
2. Freeze frame for P0116 and P1429, before any code is cleared.
3. Version Information for modules 01 and 02 (engine code, ECU part number, gearbox).
4. Cold-start recording of module 01: coolant temp, intake air temp, RPM, battery voltage, plus outside temperature.
5. Answers: hard to start cold, hot or both? Is the radio original or aftermarket?

6. Photos: printed quick start guide (both sides), and the wide end of the grey/white USB connector. See `tools.md`.

## How reports arrive
- **Link:** `https://usglfile.dbscar.com/...pdf`, downloaded with curl into `reports/`. The cloud environment already allows this site.
- **Gmail:** the connector is linked to the owner's Claude account. Search only for car report emails (subject `Octavia report`, or containing `dbscar.com`). Read only: do not send, label or delete mail.
- File names: `reports/YYYY-MM-DD_<type>.pdf`, with a `.txt` extracted by `pdftotext -layout`.

## Keeping cloud and laptop in step
- Start of a session: `git pull`. End of a session: update the log and this file, commit, `git push`.
- Work in one place at a time.
- Keep the GitHub repository **private**: the files contain the VIN.
