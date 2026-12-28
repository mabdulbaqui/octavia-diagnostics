# octavia-diagnostics

Diagnosis and full record of a 2010 Škoda Octavia (1Z). Keep this repository **private**: the files contain the VIN.

| File | What it is |
|---|---|
| `HANDOFF.md` | Current state and next steps. **Start here.** |
| `car-profile.md` | Modules, identification, fault history, repairs |
| `diagnostics-log.md` | Dated log of scans, findings and tests |
| `tools.md` | Launch tablet cables and manual links |
| `reports/` | Original scan reports and their extracted text |
| `manuals/` | Launch X-431 PRO GT manuals copied from the tablet |
| `research/` | Notes on tools and ways to connect |
| `CLAUDE.md` | Instructions Claude reads automatically |

## Continue on the laptop
```
git clone https://github.com/mabdulbaqui/octavia-diagnostics
cd octavia-diagnostics
claude
```
Then say: "Read HANDOFF.md and continue."

Run `git pull` before starting and `git push` when finished. `pdftotext` (from poppler) is needed to extract report text.
