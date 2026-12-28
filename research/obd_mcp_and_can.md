# OBD/CAN MCP servers and raw-CAN hardware routes for connecting Claude to a 2010 Skoda Octavia Mk2

## 1. Existing OBD / CAN / VAG MCP servers: maturity, tools, hardware, safety

### Takeaway
At least nine OBD/CAN MCP servers exist. All are small hobby projects (0-20 stars, v0.x). The ELM327-based ones (petrpatek, janspoerer, joelcanepa, mkarapiperakis) do generic OBD-II only: DTCs, live PIDs, freeze frame. None of them is VAG-specific or speaks VW TP2.0/KWP2000. UDS-capable servers exist (Peykan, daveeedev/obd2-mcp, obdlink-cx-mcp), but UDS is not what the 2010 Octavia engine ECU speaks on VAG diagnostics. For this car the most practical choice is petrpatek/obd2-mcp-server or janspoerer/mcp_obd_ii with a USB vLinker FS. mkarapiperakis/obd-mcp is the most featureful newer option: it adds logging and Windows COM/TCP support.

### Cited Findings
**petrpatek/obd2-mcp-server**
- Describes itself as an "MCP server that connects Claude AI to your car's OBD-II diagnostic port". Python 3.10+, MIT license, 17 stars, 3 forks, 5 commits. — [GitHub](https://github.com/petrpatek/obd2-mcp-server)
- Tools: `read_dtc`, `clear_dtc`, `get_live_data`, `get_vehicle_info`, `list_modules`, `get_freeze_frame`, `explain_dtc`. — [GitHub](https://github.com/petrpatek/obd2-mcp-server)
- Works with any ELM327-compatible adapter and was tested with a Vgate vLinker FD (Bluetooth) on macOS. It connects over Bluetooth or USB and has a `--mock` mode for use without a car. `clear_dtc` asks for safety confirmation. No raw-command tool is mentioned. — [GitHub](https://github.com/petrpatek/obd2-mcp-server)
- The author wrote it up as "DIY AI car diagnostics with a $15 Bluetooth adapter and Python". — [DEV Community](https://dev.to/petr_patek_12/diy-ai-car-diagnostics-with-a-15-bluetooth-adapter-and-python-3fhk)

**janspoerer/mcp_obd_ii**
- Tools: `obd_connect`, `obd_disconnect`, `obd_status`, `obd_query_pid`, `obd_query_multiple`, `obd_list_supported`, `obd_engine_data`, `obd_fuel_system`, `obd_get_dtcs`, `obd_clear_dtcs` (marked destructive), `obd_get_pending_dtcs`, `obd_get_freeze_frame`, `obd_get_readiness`. — [GitHub](https://github.com/janspoerer/mcp_obd_ii)
- The README recommends the USB **Vgate vLinker FS** and says USB is more stable than Bluetooth. It supports serial, USB and Bluetooth. Python 3.10+, 2 stars, 14 commits, no license shown, no raw-command tool. — [GitHub](https://github.com/janspoerer/mcp_obd_ii); blog post (Oct 2025): [janspoerer.github.io](https://janspoerer.github.io/post/2025/10/18/mcp-obd-ii.html)

**ayhammouda/obd-mcp-server**
- Describes itself as "safety-first, read-only". It has no raw request tool and no way to clear faults. Tools: `obd_list_vehicles`, `obd_get_vehicle_status`, `obd_read_standard_pids`, `obd_read_dtcs`, `obd_read_ecu_snapshot`, `obd_open_issue`, `obd_get_issue_timeline`. — [GitHub](https://github.com/ayhammouda/obd-mcp-server)
- It is simulator-first. The ELM327 path goes through the `py-obdii` library, is in beta, and is "unvalidated against real hardware". Python 3.11+, 1 star, 19 commits, Apache-2.0/MIT. — [GitHub](https://github.com/ayhammouda/obd-mcp-server)

**mkarapiperakis/obd-mcp** (Node/npm; v0.1.0, MIT, dated Dec 15 2026)
- 16 tools: `list_adapters`, `connect`, `disconnect`, `get_status`, `list_sensors`, `read_live_data`, `read_all_sensors`, `read_fault_codes`, `read_readiness`, `clear_fault_codes` (needs `confirm: true`), `read_vehicle_info`, `start_logging`, `stop_logging`, `set_vehicle`, `save_report`, `analyse_log`. — [LobeHub](https://lobehub.com/mcp/mkarapiperakis-obd-mcp)
- Connection: USB and Bluetooth Classic adapters appear as serial ports (e.g. `COM5`). WiFi ELM327 connects over TCP (`tcp://192.168.0.10:35000`). BLE-only adapters are not supported. Has a simulator, and default baud is 38400. Described as read-only by design apart from clearing codes. Raw commands are only available through a separate dev script (`npm run try:transport`). — [LobeHub](https://lobehub.com/mcp/mkarapiperakis-obd-mcp)

**joelcanepa/OBD2-mcp**
- 6 tools: `get_connection_status`, `list_supported_sensors`, `read_sensor`, `read_dtc`, `clear_dtc` (needs confirm), `get_vehicle_info`. Built on python-obd and needs a Classic Bluetooth SPP ELM327 (BLE-only adapters often fail with python-obd). The COM port is set in `config.json`. Glama rates maintenance as "Slowing". — [Glama](https://glama.ai/mcp/servers/feaira47g3)

**eusef/obdlink-cx-mcp**
- Works only with the OBDLink CX over BLE, because the transport is written for that device's GATT service. Tested only on macOS with a 2017 Audi Q7. Windows is untested and Claude Desktop's Bluetooth permission is unverified. — [LobeHub](https://lobehub.com/mcp/eusef-obdlink-cx-mcp)
- Safety design is tiered. By default only OBD services 01, 02, 03, 06, 07, 09 and 0A are allowed. UDS 0x22 reads (one physically addressed ECU at a time), clearing codes and allowlisted raw commands each need their own environment variable. There is no write, coding or security-access service in any mode. — [LobeHub](https://lobehub.com/mcp/eusef-obdlink-cx-mcp)

**daveeedev/obd2-mcp** (GPL-3.0)
- Adapters: J2534 PassThru on Windows (any 32-bit J2534 driver; tested with a MongoosePro JLR) and SocketCAN on Linux. Features include ECU discovery (`discover_ecus`), UDS DID scanning (0xF180-0xF1FF), and whitelisted actuator/routine tests (0x2F/0x31) with confirmation and watchdog. — [mcpservers.org](https://mcpservers.org/servers/daveeedev/obd2-mcp)
- Read-only by default. Coding, flashing and security unlocks are permanently blocked, and clearing faults is off by default. — [mcpservers.org](https://mcpservers.org/servers/daveeedev/obd2-mcp)

**Peykan** (PyPI `peykan` 0.3.2, Dec 2 2026, MIT)
- 22 tools covering CAN frame read/decode, OBD-II, UDS (0x22, 0x19, 0x14 via `can-isotp` and `udsoncan`), J1939 and DBC. Interfaces: virtual bus, SocketCAN, PCAN, Kvaser, Vector, slcan (i.e. CANable), and ELM327 over BT, USB or WiFi. — [PyPI](https://pypi.org/project/peykan/)
- On hardware, transmit is off by default. `PEYKAN_ALLOW_TRANSMIT=true` allows read-only requests, and write services need a separate flag. Also offers an arbitration-ID allowlist and an audit log. The project calls itself "Educational/prototyping use only". — [PyPI](https://pypi.org/project/peykan/)

**harrisonfaulkner/canbus-mcp**
- 21 tools for capturing CAN traffic, analysing it, decoding signals and importing/exporting DBC files, plus `read_obd2_pids`. Built for the PEAK PCAN-USB on macOS and Windows. It cannot send arbitrary frames; the only thing it transmits is OBD2 PID queries. — [Glama](https://glama.ai/mcp/servers/harrisonfaulkner/canbus-mcp)

**Other listings found, not evaluated in detail:** obd-vault-com and IndAutomation on mcpservers.org, obdmind on LobeHub, vw_connect_mcp (VW Connect cloud API, not OBD), and an MCP-CAN listing on TypingMind. — [mcpservers.org](https://mcpservers.org/servers/obd-vault-com), [LobeHub obdmind](https://lobehub.com/mcp/obdmind-obdmind), [Glama vw_connect_mcp](https://glama.ai/mcp/servers/Smengerl/vw_connect_mcp), [TypingMind](https://www.typingmind.com/mcp/mcp-can)
- A related non-MCP project: PyVCDS on GitHub. — [GitHub](https://github.com/MartijnD92/PyVCDS)

### Inferences
- None of these servers implements VW TP2.0 or KWP2000. The VAG "measuring blocks" on a 2010 engine ECU (KWP over TP2.0) therefore cannot be reached through any of them. Generic OBD-II Mode 01/03/07 works.
- Recommended stack for this user: Windows laptop, USB vLinker FS, and petrpatek or janspoerer (both Python/python-obd) in Claude Code or Claude Desktop. mkarapiperakis is the alternative if Node is preferred or logging is wanted. To be conservative, treat any `clear_*` tool as off-limits and ask Claude not to call it, or use ayhammouda's read-only design (though its real-hardware path is unvalidated).
- An MCP server takes little code. If VAG-specific data is needed later, a custom MCP tool that wraps raw ELM327 AT commands is feasible. See section 2.

### Gaps
- Last-commit dates were not visible on any GitHub page fetched (the date column was blank). Exact recency is unknown beyond the registry dates given.
- No GitHub repo was found under the exact name "canbus-mcp" other than harrisonfaulkner's.
- The Claude connector directory was not searched directly.

## 2. python-obd: adapters, modes, custom commands

### Takeaway
python-obd targets standard ELM327 adapters and auto-connects over USB or RF serial ports. It supports custom `OBDCommand`s with arbitrary command bytes and a custom CAN header. Mode 22 / manufacturer requests can therefore be sent over ISO-TP (11-bit CAN) when forced. VW TP2.0 is a different transport and is not supported.

### Cited Findings
- "Designed to work with standard ELM327 OBD-II adapters". `obd.OBD()` auto-connects to a USB or RF port. The library is below v1.0. Install with `pip install obd`. — [python-OBD docs](https://python-obd.readthedocs.io/en/latest/)
- A custom `OBDCommand` takes name, description, command bytes, expected byte count, decoder, and optional ECU, fast and header arguments. `header` replaces the default 7E0 header. Custom commands are treated as unsupported unless you call `query(cmd, force=True)` or add them to `supported_commands`. Only the engine ECU can be distinguished for ECU filtering. Do not use `fast` with unusual commands. — [python-OBD Custom Commands](https://python-obd.readthedocs.io/en/latest/Custom%20Commands/)
- BLE-only adapters often cannot be used directly with python-obd; Classic Bluetooth SPP works. — [Glama joelcanepa](https://glama.ai/mcp/servers/feaira47g3)

### Inferences
- Mode 01 (live data), 03 (stored DTCs) and 07 (pending DTCs) are the core of python-obd's built-in command set (background knowledge; command tables are on a separate docs page that was not fetched). The MCP servers above expose exactly these (e.g. janspoerer's `obd_get_dtcs` and `obd_get_pending_dtcs`).
- A 2010 VAG engine ECU (Bosch/Siemens/Continental, KWP2000-era) generally answers VAG data only over TP2.0, not UDS 0x22 on 7E0. Mode 22 via python-obd is therefore unlikely to return useful data on this car. (Background knowledge, unverified for this specific ECU.)

### Gaps
- No source fetched confirms which PIDs this Octavia's engine ECU reports as supported. Run `obd_list_supported` on the car to find out.

## 3. Recommended adapters and availability in Egypt

### Takeaway
On Windows, the most reliable option is a USB ELM327-compatible adapter such as the Vgate vLinker FS USB, which janspoerer's README recommends. It appears on Ubuy Egypt as an import. Jumia Egypt lists only Bluetooth/WiFi ELM327 units, including Vgate iCar2 at EGP 1,215 and generic clones at about EGP 910. OBDLink adapters were not found on Egyptian marketplaces.

### Cited Findings
- janspoerer recommends the USB Vgate vLinker FS and prefers USB over Bluetooth for stability. — [GitHub](https://github.com/janspoerer/mcp_obd_ii)
- petrpatek tested with the Vgate vLinker FD over Bluetooth. — [GitHub](https://github.com/petrpatek/obd2-mcp-server)
- Ubuy Egypt has listings for the "Vgate vLinker FS OBD2 diagnostic USB interface for Windows", vLinker FS Bluetooth, vLinker FD (BT 3.0/4.0) and vLinker FD+ (BLE). The price page could not be fetched (site error). — [Ubuy EG vLinker FS USB](https://www.ubuy.com.eg/en/product/8FLA4XQ94-vgate-vlinker-fs-obd2-diagnostic-usb-interface-obd-adapter-for-windows), [Ubuy EG vLinker FD](https://www.ubuy.com.eg/en/product/IJTHG9EHI-vgate-vlinker-fd-bluetooth3-0-obd2-scanner-diagnostic-tool-for-android-windows-support-medium-speed-canms-can)
- Ubuy Egypt also lists a USB "ELM327 FORScan" adapter and a CH340-driver USB ELM327 cable. — [Ubuy EG](https://www.ubuy.com.eg/en/product/8LF343Q9I-elm327-forscan-obd2-usb-adapter-professional-obd2-engine-fault-code-reader), [Ubuy EG](https://www.ubuy.com.eg/en/product/FSUM0GD5I-elm-obd-327-usb-obd2-cable-interface-scanner)
- Jumia Egypt OBD2 listing (fetched Dec 2026): Vgate iCar2 ELM327 Bluetooth EGP 1,215; generic ELM327 Bluetooth EGP 910; generic ELM327 WiFi EGP 1,050; Vgate iCar Pro 2S BT 5.2 EGP 3,989; Veepeak OBDCheck BLE EGP 4,045; Veepeak BLE+ EGP 5,699. No vLinker or ELM327 USB was listed. — [Jumia EG](https://www.jumia.com.eg/mlp-obd2-scanner/)
- In the UAE the vLinker FS USB is sold at Carrefour UAE and Desertcart, which could be a regional import route. — [Carrefour UAE](https://www.carrefouruae.com/mafuae/en/maintenance-accessories/vgate-vlinker-fs-obd2-usb-adapter-for-for-scan-hs-ms-can-auto-switch-/p/1881649100432), [Desertcart AE](https://www.desertcart.ae/products/358104334-vgate-vlinker-fs-obd2-usb-adapter-for-for-scan-hs.md)
- Caution on cheap adapters: on a 2010 Octavia Mk2, a Vgate VS450 read generic OBD codes but would not connect to the engine module in VAG mode. It did connect to other modules such as the airbag. — [Briskoda forum](https://www.briskoda.net/forums/topic/447740-cheapo-diagnostics-wont-talk-to-octavia-mk2-2010/)

### Inferences
- Classic Bluetooth adapters such as the Vgate iCar2, available on Jumia, appear as a COM port on Windows after pairing. They work with the python-obd based servers and with mkarapiperakis. BLE-only units (Veepeak OBDCheck BLE, vLinker FD+ BLE, OBDLink CX) generally do not work with these servers on Windows. Avoid them for this purpose.
- A generic ~EGP 900 ELM327 clone usually works for Mode 01/03 but is less reliable. A branded Vgate adapter is the safer cheap choice.

### Gaps
- EGP prices for the vLinker FS USB, OBDLink SX/EX/MX+ and Vgate MC+ on Amazon.eg, Noon and Dubizzle were not retrieved. Amazon.eg and Noon were not searched successfully.

## 4. Raw CAN hardware (CANable, panda, Macchina M2, PCAN-USB) and TP2.0 through the Octavia gateway

### Takeaway
CANable (slcan firmware) works with python-can on Windows as a serial device. Peykan supports both slcan and PCAN, and canbus-mcp supports PCAN. On a PQ35 Octavia, however, the OBD port is behind gateway J533, which bridges the drive, comfort and infotainment buses. Raw CAN at the port therefore gives you diagnostic request/response traffic, not the drive-bus broadcast. For this user's goal, raw CAN brings little over a good ELM327 unless someone writes a TP2.0/KWP stack.

### Cited Findings
- CANable ships with slcan firmware, which appears as a serial port and works on Windows. It can be reflashed with candlelight, which is native on Linux and a generic USB device on Windows. python-can works on Windows, Linux and Mac. Sold by Openlight Labs; no price is shown on canable.io. — [canable.io](https://canable.io/index.html)
- CANable 2.0 is an open-source USB-to-CAN adapter with SocketCAN and slcan support. — [Electronics-Lab](https://www.electronics-lab.com/news/canable-2-0-is-an-open-source-usb-to-can-adapter-with-socketcan-and-slcan-support/)
- Cheap "CANable SLCAN" Type-C clones that work with python-can are sold on Walmart and Newegg. — [Walmart](https://www.walmart.com/ip/TYPE-C-USB-to-CAN-Module-CANable-SLCAN-Debugger-CAN-Bus-Transceiver-Adapter-Support-Python-CAN-Communication-Software/13957614602)
- canbus-mcp is built for the PEAK PCAN-USB, using PEAK's driver on Windows. — [Glama](https://glama.ai/mcp/servers/harrisonfaulkner/canbus-mcp)
- On the Octavia Mk2, gateway J533 links the drive, comfort and infotainment CAN buses, for example passing engine ECU data to the instrument cluster. — [workshop-manuals.com](https://workshop-manuals.com/skoda/octavia-mk2/vehicle_electrics/electrical_system/instruments_gci/data_bus_diagnostic_interface_gateway_j533/general_description/)
- comma.ai documents a "VW J533 (Gateway) cable" that taps the bus at the gateway rather than the OBD port. This indicates that the full bus traffic is behind the gateway. — [openpilot wiki](https://github.com/commaai/openpilot/wiki/VW-J533-%28Gateway%29-Cable)
- Ross-Tech has an Octavia (1Z) wiki page and a CAN-Gateway page; VCDS reaches all modules through the OBD port via the gateway. — [Ross-Tech wiki Octavia 1Z](https://wiki.ross-tech.com/wiki/index.php/Skoda_Octavia_(1Z)), [Ross-Tech CAN gateway](https://wiki.ross-tech.com/wiki/index.php/Skoda_Octavia_(1U)_CAN-Gateway)

### Inferences
- TP2.0 diagnostics do pass through the gateway via the OBD port, since that is how VCDS and the Launch tablet work. With a CANable plus python-can, someone could implement TP2.0 channel setup (0x200 to 0x201+addr) and KWP2000 measuring blocks. No ready MCP server does this. Peykan uses ISO-TP and UDS, not TP2.0. (Background knowledge, not verified from a fetched source.)
- Wiring needed: an OBD-16 pin to DB9/screw-terminal pigtail, with CAN-H on pin 6 and CAN-L on pin 14. This is standard ISO 15765-4 pinout, from background knowledge.
- comma panda, Macchina M2 and PCAN-USB cost much more (roughly USD 100-300+) and are hard to get in Egypt. They are not justified for diagnosing hard starting.

### Gaps
- No verified prices or Egyptian availability were found for CANable, panda, Macchina M2 or PCAN-USB. No open-source Python TP2.0 library was verified in this research.

## 5. Engine data that matter for hard starting with P0116, and how readable they are via standard OBD

### Takeaway
Everything critical for a P0116 / hard-start diagnosis is in standard Mode 01 PIDs, which every ELM327-based MCP server above can read. That covers coolant temp (0x05), intake air temp (0x0F), RPM (0x0C), short/long fuel trims (0x06/0x07), MAF (0x10) or MAP (0x0B), engine load (0x04), timing advance (0x0E) and run time since start (0x1F). Freeze frame for P0116 (Mode 02) and pending codes (Mode 07) are also available.

### Cited Findings
- The MCP servers expose live data, freeze frame, pending DTCs and readiness: janspoerer has `obd_engine_data`, `obd_fuel_system`, `obd_get_freeze_frame`, `obd_get_pending_dtcs` and `obd_get_readiness`. — [GitHub](https://github.com/janspoerer/mcp_obd_ii)
- mkarapiperakis adds `start_logging` and `analyse_log`, which suit recording a cold start. — [LobeHub](https://lobehub.com/mcp/mkarapiperakis-obd-mcp)

### Inferences
- P0116 is "Engine Coolant Temperature Circuit Range/Performance" (standard SAE definition, background knowledge). A faulty ECT (G62) reading falsely warm makes the ECU under-fuel a cold start, which fits "needs several key turns". The key test is a cold-soak check. After the car has sat overnight, PID 0x05 coolant should roughly match PID 0x0F IAT and the ambient temperature. A reading of, say, 80°C on a cold engine, or one that jumps erratically, points to the sensor or its wiring. Then log coolant temp, RPM, STFT/LTFT and run time during cranking and warm-up. Coolant should rise smoothly to about 90°C; a slow rise suggests the thermostat (also P0116/P0128 territory).
- The P0116 freeze frame (Mode 02) shows the conditions when the code was set and is worth reading before anything is cleared.
- Fuel rail pressure (PID 0x23 or 0x22 depending on engine) may or may not be supported on this engine. Check with `list_supported`. VAG measuring blocks (e.g. MVB 001 coolant temp) duplicate the generic PIDs and are not essential.

### Gaps
- The exact engine code (e.g. 1.6 MPI BSE/BGU, 1.4 TSI CAXA, 1.8 TSI) is unknown, so the supported PIDs and the ECT sensor part number could not be confirmed. Ask the user or read the VIN via Mode 09.
- No fetched source was retrieved specifically for P0116 diagnostics on this car. The P0116 reasoning above is background knowledge.
