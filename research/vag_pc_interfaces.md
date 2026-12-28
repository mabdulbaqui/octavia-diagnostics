# PC-based VAG diagnostic interfaces for a 2010 Skoda Octavia Mk2 FL (1Z): options and agent-readability

Context: car uses CAN diagnostics through the gateway, VW TP2.0 + KWP2000 for most modules (some UDS). Goal: an AI agent (Claude Code / Desktop on a Windows laptop) reads full-system (all-module) diagnostics. Research done 2026-12-28. Several primary pages (ediabaslib "Deep_OBD_for_VAG.md" on GitHub, an mhhauto DBScar thread) could not be fetched because of fetch-service rate limits or errors. Those gaps are listed below.

## 1. Clone VCDS HEX-V2 cables: reliability, failure modes, outputs, scriptability, genuine pricing

### Takeaway
VCDS gives the most agent-friendly *output* of any manufacturer-level option. Auto-Scan writes plain-text files to `VCDS\Logs` and keeps an automatic copy in `C:\Ross-Tech\VCDS\Scans`. Measuring blocks can be logged to CSV. VCDS has no official command-line interface, but a third-party GUI-scripting tool (VCDScripter) exists, and an agent can simply read the files. Clone cables work but are fragile. Sellers say they brick if the software updates or goes online. Cracked loaders carry malware and data-security risk. A genuine HEX-V2 costs about GBP 225 for the 3-VIN version, and UK resellers point non-UK buyers to Ross-Tech's distributor list. No Egypt distributor was confirmed.

### Cited Findings
- A teardown of a Chinese "HEX-V2/HEX-VII" clone found an STM32F429VET6 MCU running a uC/OS-III RTOS, with tasks for a K-Line controller and a UDS controller. The firmware string reads "Ross-Tech HEX-V2" v001.00.03, and the chip has no read protection (RDP level 0). — [Hackster: Inside the HEX-VII VCDS clone](https://www.hackster.io/PsySc0rpi0n/inside-the-hex-vii-vcds-clone-a-full-stm32f429-memory-dump-287b7f)
- The same author says the seller warned against changing the software, enabling internet access, or running antivirus, and said a firmware update could brick the cable. The author dumped the flash as a backup for reflashing. — [Hackster](https://www.hackster.io/PsySc0rpi0n/inside-the-hex-vii-vcds-clone-a-full-stm32f429-memory-dump-287b7f)
- A German Ross-Tech distributor warns that with counterfeits, damage or serious malfunction of the vehicle or its control units "cannot be excluded". It also says counterfeit software can harm the PC and endanger personal or business data, and that buyers infringe trademark and copyright law. Only originals receive updates. (This is a vendor source with an interest in the outcome.) — [vcdspro.de: Careful, counterfeit](https://vcdspro.de/en-products/careful-counterfeit/)
- Cracked VCDS packages are distributed with third-party "loaders", for example "VCDS v22.10.0 with Kolimer V9.2 Loader". — [Scribd install doc](https://www.scribd.com/document/657767253/vcds-install)
- Auto-Scan reads part numbers, component numbers, soft coding, WSC and fault codes from every controller. "Auto Detect (CAN Only)" scans only the installed modules. **Save** writes the output to a file in `VCDS\Logs`, and VCDS also keeps a copy in `C:\Ross-Tech\VCDS\Scans` even if you don't save. Copy and Print are also available. — [Ross-Tech Auto-Scan tour](https://register.ross-tech.com/vcds/tour/autoscan.php)
- Clear All DTCs needs a HEX interface. Experimental coding needs a HEX-NET or HEX-V2. — [Ross-Tech Auto-Scan tour](https://register.ross-tech.com/vcds/tour/autoscan.php)
- The Ross-Tech Auto-Scan page mentions no command-line or scripting option. — [Ross-Tech Auto-Scan tour](https://register.ross-tech.com/vcds/tour/autoscan.php)
- **VCDScripter** is a hobby tool by a private developer, not Ross-Tech, that drives VCDS with `.vsf` scripts. Example commands: `StartVCDS()`, `OpenUnit("10")`, `CheckForUnits`, `CreateAutoscan`, `ClearAllDTCs`, `ChangeCoding`, `ChangeAdpChannel`, `LoginToUnit`. It can also create adaptation maps as CSV. Errors are not rolled back. It supports only HEX-V2 and HEX-NET, and only cars where VCDS detects the installed units. Scripts can be compiled to .exe. — [VCDScripter manual (vcds.de PDF)](https://www.vcds.de/wp-content/uploads/2024/08/VCDScripter_DE_1.2.pdf)
- VCDS can graph and log measuring blocks, and logging is documented in Ross-Tech's measuring-block pages. — [Ross-Tech advanced measuring blocks](https://www.ross-tech.com/vag-com/tour/adv-meas-blocks.html) (fetched only as a search result. That logs are CSV in the Logs folder is common knowledge and was not verified in this session.)
- Genuine HEX-V2 at a UK reseller: 3-VIN kit GBP 225, 10-VIN GBP 299, Unlimited GBP 499, all including VAT. It ships to UK addresses only and refers other countries to Ross-Tech's distributor list. — [MI-UK](https://www.mi-uk.com/ross-tech-vcds-hex-v2-usb-3vin-1-p.asp)
- Other genuine sellers include gendan.co.uk (UK) and dieselschrauber.org (DE). — [gendan](https://www.gendan.co.uk/product_VCV2U.html), [dieselschrauber](https://shop.dieselschrauber.org/en/vcds-c-23.php)

### Inferences
- The best agent workflow with VCDS needs no automation. A human, or a scripted VCDScripter `CreateAutoscan`, runs Auto-Scan, and the agent reads the newest `.txt` in `C:\Ross-Tech\VCDS\Scans` or `Logs` plus any `LOG-*.CSV` files. Claude Code can parse these directly. Driving the VCDS GUI is possible through VCDScripter or Windows UI automation (pywinauto), but that is brittle.
- Whether VCDScripter works on a clone with cracked VCDS is unknown. It only claims HEX-V2/HEX-NET support.
- A clone at 2,400–3,400 EGP is the cheapest full-system route for a 2010 1Z. Run it on a dedicated, offline, non-work Windows install or VM because of the loader malware risk. The user's daily work laptop holds work and banking data, so isolation matters. Never accept a VCDS update on a clone.
- A genuine 3-VIN HEX-V2 at about GBP 225 (roughly 14,000–15,000 EGP at late-2026 rates; the conversion is approximate and was not verified) is roughly 4–6 times the clone price. Importing to Egypt adds shipping and customs on top.

### Gaps
- No Ross-Tech authorized distributor in Egypt or the wider MENA region was confirmed. The distributor list page was not fetched.
- Clone failure rates were not quantified, and no independent malware analysis of specific cracked loaders was found. The Hackster author did no malware analysis.
- The exact measuring-block CSV filename and format were not confirmed from a primary source in this session.
- Current US/Ross-Tech store pricing was not fetched.

## 2. Launch DBScar IV VCI (X-431 PRO GT Bluetooth dongle): ELM327-compatible or usable from a PC?

### Takeaway
No evidence was found that the DBScar is ELM327-compatible, or that any open-source or third-party PC software drives it. It is a proprietary VCI tied to Launch's apps and account. Treat it as unusable for direct agent access. At most an agent could read reports exported from the Launch tablet, such as PDF or images.

### Cited Findings
- Public DBScar documentation consists of Launch user manuals and FCC filings describing use with Launch apps. None of the search results showed an ELM327 mode or a PC SDK. — [ManualsLib DBScar manual](https://www.manualslib.com/manual/1458031/Launch-Dbscar.html); [FCC filing XUJDBSCARI](https://fcc.report/FCC-ID/XUJDBSCARI/1846367.pdf)
- Searches for "DBScar ELM327 compatible PC reverse engineering" and "DBScar VCI third party app" returned only manuals and FCC documents, plus unrelated ELM327 documents. An mhhauto thread found by search could not be fetched. — [mhhauto thread (not fetched)](https://mhhauto.com/printthread.php?tid=504087)

### Inferences
- The DBScar talks a Launch-proprietary protocol, and it is usually activated per serial number against the Launch cloud. An agent cannot read it directly. The practical uses are (a) cross-checking the agent's results, and (b) exporting Launch diagnostic reports as PDF to the laptop for the agent to read.

### Gaps
- No reverse-engineering project for the DBScar IV protocol was found. The mhhauto content is unknown.
- It was not confirmed whether the X-431 PRO GT can export reports as files and in which format.

## 3. Open-source VAG stacks: which work on a 2010 Octavia and with which hardware

### Takeaway
The only mature open-source *all-module* VAG stack usable on Windows is uholeschak's EdiabasLib / Deep OBD VAG mode. The project marks it "experimental". It needs a Deep OBD adapter, meaning an ELM327 with replacement firmware on a genuine PIC18F25K80 (flashed with a PICkit 3/4) or a prebuilt Deep OBD adapter. VAG Blocks (Windows/Linux, plain ELM327, CSV logging) reads measuring blocks over TP2.0 but is beta. PyVCDS implements TP2.0 + KWP2000 but needs a socketCAN adapter (candleLight/gs_usb) and Linux, and does not support ELM327 or HEX-CAN. kw1281test / kwp1281 tools are for K-line KWP1281, so they are mostly irrelevant to a 2010 CAN car except K-line legacy modules.

### Cited Findings
- EdiabasLib adapter page: VAG mode is supported only on **Deep OBD** adapters (Bluetooth/WiFi with replacement ELM327 firmware) and is marked "still experimental". Recommended ELM327 versions are 1.4b, 1.5 and origin 2.1 on PIC18F25K80 without an MCP2515. Fake PIC18F25K80 v1.5 "will not work". ARM-based clones are often not fully compatible. — [EdiabasLib supported adapter types](https://uholeschak.github.io/ediabaslib/docs/AdapterTypes.html)
- Flashing the replacement firmware needs an ELM327 with a PIC18F25K80, a PICkit 3 or 4, and MPLAB X (or PICkit 3 Programming App v3.10). The adapter is powered at 12 V from OBD2, and the file to flash is `CanAdaapterElm.X.production.unified.hex` from the `hc04` folder. After pairing over Bluetooth (PIN 1234), the adapter appears as a COM port on a PC. — [Replace ELM327 HC04 firmware](https://uholeschak.github.io/ediabaslib/docs/Replace_ELM327_HC04_Firmware.html); see also [Replacement firmware for ELM327](https://www.github.com/uholeschak/ediabaslib/blob/master/docs/Replacement_firmware_for_ELM327.md)
- PyVCDS is an "open-source and cross-platform alternative to VCDS". It implements VWTP 2.0 and KWP2000, measurement blocks, ECU enumeration, VIN and serials, and DTC reading (incomplete). It needs a socketCAN adapter and was tested with CANdleLight (STM32F072, candleLight_fw) on Linux. HEX-CAN and ELM327 are not supported. On Windows it might work in a Linux VM with USB passthrough (untested). It uses plaintext labels only, never Ross-Tech CLB. It is experimental. — [PyVCDS GitHub](https://github.com/MartijnD92/PyVCDS)
- VAG Blocks (jazdw) is beta software that reads VAG measuring blocks with an inexpensive ELM327 (USB and BT tested). It runs on Windows and Linux, plots, and logs to CSV, and uses VCDS-style plaintext label files. The author calls the protocol unstable because ELM327's limited raw-CAN mode makes VW TP2.0 hard. It reaches up to 12 samples/s. — [VAG Blocks release post](https://groups.google.com/g/jazdw-software/c/lPIfszEU5ak)
- Related VAG open-source tools listed in OpenJ2534: gmenounos/kw1281test (KWP1281 K-line), jazdw/vag-blocks, pd0wm/pq-flasher (PQ35 platform; the Octavia 1Z is PQ35), and SpeckMobil (experimental VW/Audi diagnostics for ELM327). — [OpenJ2534 resource list](https://GitHub.com/jakka351/OpenJ2534)
- mnaberez/vwradio kwp1281_tool and domnulvlad/KLineKWP1281Lib are KWP1281 K-line tools. — [vwradio kwp1281_tool](https://github.com/mnaberez/vwradio/blob/main/kwp1281_tool/README.md); [KLineKWP1281Lib](https://www.github.com/domnulvlad/KLineKWP1281Lib)
- Car Scanner (see section 4) can define custom sensors with the decode scheme "VW TP2.0 Group Item" (unit, group, item 1–4). This shows that some ELM327 apps do VW TP2.0. — [carscanner.info TP2.0 groups](https://carscanner.info/category/%d0%b1%d0%b5%d0%b7-%d1%80%d1%83%d0%b1%d1%80%d0%b8%d0%ba%d0%b8)

### Inferences
- For a 2010 Octavia 1Z, which is TP2.0/KWP2000 over CAN via the gateway, these are the realistic open-source paths:
  1. **Deep OBD adapter + EdiabasLib/Deep OBD VAG mode.** Covers all modules on a PIC18F25K80 ELM327 with replacement firmware. Deep OBD is primarily an Android app; EdiabasLib also has .NET/Windows tooling, but VAG-mode support on the PC tools was not confirmed.
  2. **python-can + gs_usb/candleLight adapter + a TP2.0/KWP2000 implementation** (PyVCDS, or custom code an agent writes). This gives the agent the most direct, scriptable control. On Windows, python-can supports gs_usb devices natively through libusb, so a Linux VM may not be needed (not verified in this session).
  3. **Plain ELM327 + VAG Blocks.** Measuring blocks only, beta, unstable.
- python-udsoncan only helps for the few UDS modules. Most 2010 1Z modules use KWP2000 over TP2.0, which udsoncan/isotp does not handle without a custom TP2.0 transport.
- The kw1281 tools apply only to K-line modules, which are uncommon on a 2010 CAN car.

### Gaps
- The "Deep_OBD_for_VAG.md" doc (protocols, the claimed ~4/2012 vehicle cutoff, PC usage) could not be fetched because of rate limits. The "cars up to about 4/2012, KWP2000/KWP1281/TP2.0" claim in the brief remains **unverified** here.
- Whether EdiabasLib's Windows tools (e.g. EdiabasTest) support VAG mode is unconfirmed.
- No maintained, standalone "VW TP2.0 python" library beyond PyVCDS was confirmed. The GitHub "tp20" topic was seen in search but not examined.
- Pricing and availability in Egypt of genuine PIC18F25K80 ELM327s and candleLight adapters were not researched.

## 4. OBDeleven and Car Scanner (VAG mode): could an agent read their data or exports?

### Takeaway
Both are mobile-first, and neither offers a PC API. OBDeleven 3 under the FREE plan does full-system VAG diagnostics and live data on iOS/Android, but no desktop or export details were confirmed. Car Scanner supports VW TP2.0 group sensors on an ELM327 and has a data-recording feature. Both would at best give an agent exported files passed through the phone, not live control.

### Cited Findings
- OBDeleven 3 is the current hardware; the OBDeleven 2 (NextGen) is being phased out. Prices: device under $100, ULTIMATE pack under $300. Plans: FREE (advanced diagnostics, live data, battery status, history logs, vehicle ID), PRO (manual coding, output tests, etc.), and ULTIMATE (unlimited One-Click Apps). It connects over Bluetooth to iOS 16.6+ or Android 8.0+. The source does not mention PC support, data export or an API. — [OBDAdvisor OBDeleven review 2026](https://obdadvisor.com/best-obdeleven-scanners-review/)
- Car Scanner lets users create sensors with "VW TP2.0 Group Item" decoding (e.g. DSG DQ200 fluid temp: unit 02, group 11, item 1). The site links to "Choosing OBDII adapter" and "Data recording" articles, but their text was not retrieved. The app targets iOS and Android. — [carscanner.info](https://carscanner.info/category/%d0%b1%d0%b5%d0%b7-%d1%80%d1%83%d0%b1%d1%80%d0%b8%d0%ba%d0%b8)

### Inferences
- If the user already has an Android phone, Car Scanner + a good ELM327 (or OBDLink) can record measuring blocks, and the agent can analyse exported CSVs afterwards. It is not a live agent-control path.
- OBDeleven's cloud and vehicle-history logs are not known to be exportable as structured files, so they are a weak fit for agent analysis.

### Gaps
- Car Scanner's export formats (CSV?), its Windows availability (a Windows version has existed historically, but this is unverified), and its VAG fault-code coverage across all modules were not confirmed.
- OBDeleven's scan-report export options (PDF/share) and any developer API were not confirmed.

## 5. J2534 passthru options with open-source software

### Takeaway
J2534 lets Python on Windows talk raw CAN/ISO15765 through a vendor DLL. Open-source Python J2534 wrappers exist (python-j2534, python_j2534), and Tactrix OpenPort 2.0 is the best-known affordable device with open driver work. There is no turnkey open-source J2534 VAG full-system scanner. TP2.0 would need custom code, for example in python-can or via a J2534 raw-CAN channel.

### Cited Findings
- The OpenJ2534 list includes python-uds, python-j2534 (joeFischetti), python_j2534 (NPYK), J2534-Sharp, J2534-Rust, and an open Tactrix OpenPort 2.0 Linux/Windows driver. Devices mentioned: Tactrix OpenPort 2.0, Drewtech Mongoose Pro, Allscanner VXdiag VCX. OBDLink is not mentioned. — [OpenJ2534](https://GitHub.com/jakka351/OpenJ2534)
- Commercial multi-protocol J2534 guides (e.g. Scanmatik) document J2534/RP1210/D-PDU use. — [Scanmatik J2534 guide PDF](https://scanmatik.ru/downloads/SM_J2534_RP1210_DPDU_Guide_EN.pdf) (not fetched)

### Inferences
- OBDLink EX is, to my understanding, an STN-based USB adapter aimed at FORScan, not a general J2534 device. This was not verified in this session; treat it as a gap. A Launch SmartLink is a commercial-truck VCI, so it is unlikely to be a cheap fit.
- For agent control, a cheap **candleLight/gs_usb CAN adapter + python-can** (section 3) is simpler and more transparent than J2534 for a TP2.0 car. J2534 (Tactrix) is more useful if the user later wants ODIS-style or flashing tools.

### Gaps
- Tactrix OpenPort 2.0 availability and price in Egypt were not checked. Genuine versus clone status was not checked either.
- Whether any open-source tool implements VW TP2.0 over J2534 was not confirmed.
- OBDLink EX's J2534 capability was not verified.
