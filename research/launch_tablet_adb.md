# Launch X-431 PRO GT tablet: ADB access and automation feasibility

Research done 2026-12-28. Tool-call budget limited. fccid.io / fcc.report exhibit PDFs (external and internal photos) could NOT be opened from this environment (the host was blocked by the network proxy), so the physical port question rests on the manual and spec sheets, not on the FCC photos.

## Q1. Does the PRO GT have a USB data port? What Android version?

### Takeaway
Nothing I found shows a USB data port. The official manual mentions only a "DC-IN port" and the "included charging cable" and never mentions USB. Third-party spec tables list Android 7.0. This model is the odd one out in Launch's PRO line, which otherwise ships ordinary Android tablets with micro-USB or USB-C.

### Cited Findings
- FCC ID XUJPROGT belongs to Launch Tech Co., Ltd. (Shenzhen), product "X-431 PRO GT". It was granted 2019-09-29, Part 15C, 2402-2480 MHz (Bluetooth). The filing includes External Photos (two PDFs, about 5.1 MB each), Internal Photos, Users Manual, Label and Test Setup exhibits. — [fccid.io XUJPROGT](https://fccid.io/XUJPROGT)
- Manual charging steps: "Insert one end of the included charging cable into the power adaptor. Connect the other end into the DC-IN port of the tablet." The page never mentions USB. — [ManualsLib PRO GT manual p.15](https://www.manualslib.com/manual/1822845/Launch-X-431-Pro-Gt.html?page=15)
- Manual tech specs: OS "Android", 2GB RAM, 32GB storage, 8-inch 1280x800 screen, Wi-Fi 802.11b/g/n, BT 4.0. No ports are listed. — [ManualsLib p.9](https://www.manualslib.com/manual/1822845/Launch-X-431-Pro-Gt.html?page=9)
- The manual's tablet diagram (Fig. 2-1) labels only "Slot for VCI dongle" and the "VCI dongle". The dongle is stored in a push-to-eject slot inside the tablet. — [ManualsLib p.11](https://www.manualslib.com/manual/1822845/Launch-X-431-Pro-Gt.html?page=11)
- Spec table: X-431 PRO GT runs "Android 7.0", 1.5GHz quad-core, 2GB/32GB, 6100mAh battery, 300x170x42 mm, no camera, VCI DBScar IV over Bluetooth. — [cardiagstore blog comparison](https://cardiagstore.blogspot.com/2021/08/launch-x-431-diagnostic-tablet-series.html); the same figures (without a clear Android mapping) are in the [Launch PRO series comparison chart PDF](https://www.autosupply.co.za/wp-content/uploads/2021/06/X-431-PRO-Series-Comparison-Chart.pdf)

### Inferences
- The PRO GT is a rugged one-piece housing (300x170x42 mm, much bulkier than an 8-inch tablet). The user's "bulky case" is the device body itself, not a removable cover. With a barrel-jack DC-IN and no documented USB, there is probably no external USB data path. Turning on "USB debugging" in Developer Options does nothing without a USB data connection.
- Android 7.0 (API 24) is older than Android 11, so the built-in "Wireless debugging" (pairing-code ADB over Wi-Fi) is NOT available. It first appeared in Android 11.
- The board may still have an internal micro-USB connector or USB test pads used in the factory. Only the FCC internal photos or a teardown would show that.

### Gaps
- I could not view the FCC external or internal photos (host blocked). The user can open https://fccid.io/XUJPROGT in a browser and check the External Photos for any micro-USB or USB-C opening, possibly under a rubber flap, and the Internal Photos for a USB connector or pads.
- I found no teardown of the PRO GT.
- Android 7.0 comes from a third-party blog table. Launch's own manual says only "Android". The user can confirm under Settings > About tablet.

## Q2. Does Launch lock ADB / wireless ADB? Can ADB run over Wi-Fi without USB?

### Takeaway
I found no forum reports, positive or negative, of anyone using adb or scrcpy on a PRO GT. On Android 7 without root, ADB over Wi-Fi first needs one USB session (`adb tcpip 5555`). With no USB port, the only no-USB paths are root, a vendor firmware that already listens on TCP 5555, or opening the case to reach an internal USB connector.

### Cited Findings
- scrcpy docs: for TCP/IP, "Plug the device into a USB port on your computer", run `adb tcpip 5555`, then unplug. If adb TCP/IP mode is disabled on the device, connect over USB. If the device already listens on TCP/IP you can run `scrcpy --tcpip=IP:5555` with no USB. — [scrcpy connection.md](https://raw.githubusercontent.com/Genymobile/scrcpy/master/doc/connection.md)
- "Since Android 11, a wireless debugging option allows you to bypass having to physically connect your device to your computer." — [scrcpy connection.md](https://raw.githubusercontent.com/Genymobile/scrcpy/master/doc/connection.md)
- Searches across forums (mhhauto, general Android forums) turned up nothing specific on ADB for X-431 PRO GT. One mhhauto thread looked relevant in search but failed to load. — [mhhauto thread (unreachable)](https://mhhauto.com/printthread.php?tid=562850)

### Inferences
- A practical test the user can run in under a minute: with the tablet on the same Wi-Fi as the laptop, run `adb connect <tablet-ip>:5555` on the laptop. Some vendor/industrial Android builds leave `service.adb.tcp.port` set. It will very likely fail with "connection refused", but it costs nothing to try.
- Without root, an Android 7 app cannot turn on adbd TCP mode by itself. "ADB WiFi" apps from the Play store need root on Android versions before 11.
- Rooting or flashing a Launch tablet risks bricking it and breaking the Launch diagnostic software licence or serial binding. Not recommended for a working family tool.

### Gaps
- No confirmation whether Launch firmware disables adbd or ships it in user builds on the PRO GT.
- No confirmation whether the internal board exposes USB.

## Q3. Where are reports and recorded data stored, and how can they get to a PC?

### Takeaway
The Launch app saves diagnostic reports and "Recorded Data" (data-stream recordings) under its own Reports / Data section and has built-in share options. Those share options (email, LAN, ES sender) are the realistic way to get data to the laptop for Claude to analyse without ADB. I could not confirm the exact filesystem path or file formats from a primary source.

### Cited Findings
- In Launch X-431 tablet manuals, the reports area holds vehicle inspection reports. Under "Recorded Data", running parameters or waveforms recorded while reading the data stream "are saved as diagnostic records and appear under this tab". Playback offers Graph, Combine, Value and Frame Playback views. — [ManualsLib Launch X-431 manual p.78 (sibling model)](https://www.manualslib.com/manual/2452863/Launch-X-431.html?page=78)

### Inferences
- Launch tablets are widely said to keep data in a `cnlaunch` folder on internal storage (for example `/sdcard/cnlaunch/...`). I could NOT verify this from a fetchable source, so treat it as unconfirmed. If ADB ever becomes available, `adb shell ls /sdcard/cnlaunch` would settle it.
- Practical no-ADB path for Claude: in the Launch app, open a report and use Share. Email it to an address the laptop can read, or use "Send by LAN" / ES-style file sending to a share on the laptop. Then Claude reads the PDF or text on the laptop. Alternatively, install a Wi-Fi file-server app (an FTP server or ES File Explorer's LAN feature) on the tablet and let Claude fetch files over FTP or SMB from Windows. Neither needs ADB or root, as long as Launch allows installing third-party apps. Some Launch firmwares restrict app installs, which is unconfirmed for the PRO GT.
- The PDF / report formats would need to be checked on the actual device.

### Gaps
- Exact folder path, file extensions (.x431 / .pdf / .txt / .dat) and whether recorded data is in a proprietary binary format: not confirmed.
- What "Send by LAN" / "ES Sender" need on the PC side: not found.

## Q4. Android-MCP, scrcpy, droidrun: requirements and fit for an old Android 7 tablet

### Takeaway
All of these tools depend on a working ADB connection, either USB or TCP. Android 7 is supported by scrcpy (min Android 5.0) and mostly by Android-MCP. So the tools are not the blocker. The missing USB/ADB transport is.

### Cited Findings
- Android-MCP (CursorTouch) "needs only adb". Nothing is installed on the device, and the screen is read with `uiautomator dump`. It requires Python 3.13 and runs with `uvx --python 3.13 android-mcp` in any MCP client config. It supports USB and Wi-Fi ADB (`--device host:port`). No overall minimum Android version is stated. Drag needs Android 8+, and fast field clearing needs Android 12 (with a fallback on older devices). Tools: ListDevices, ConnectDevice, Snapshot, Click, LongClick, Swipe, Drag, ClickBySelector, Type, Press, Notification, Wait, WaitForElement. — [GitHub CursorTouch/Android-MCP](https://github.com/CursorTouch/Android-MCP)
- scrcpy: minimum API 21 (Android 5.0), no root, no app on the device, works over USB or TCP/IP. Audio needs Android 11+. — [scrcpy README](https://raw.githubusercontent.com/Genymobile/scrcpy/master/README.md)

### Inferences
- If ADB ever works (internal USB, or adb TCP already on), Android-MCP plus Claude Desktop or Claude Code on Windows could drive the Launch app: tap menus, read DTC screens through the UI hierarchy dump, and trigger report saves. The Launch app may draw some screens (graphs) as custom views that uiautomator cannot read, in which case screenshots would be needed.
- droidrun: not researched within budget. It is also ADB-based (it uses a helper portal app on the device), so the same transport blocker applies.

### Gaps
- droidrun's minimum Android version was not verified.

## Q5. "Launch Remote Diagnosis (Device-To-PC)" feature

### Takeaway
It is a Launch-cloud remote-support feature. A technician logged into Launch's web client can view and control the tablet's diagnosis remotely. It is not a local data or ADB interface, and it needs an official Launch technician account. It does not help an AI agent.

### Cited Findings
- Section 5.3.5: "the remote diagnosis can be done between different Launch's diagnostic tools that come loaded with the module", and the "user also can ask for remote control from PC client technician". Steps start from the "Web Remote" tab. — [ManualsLib p.52](https://www.manualslib.com/manual/1822845/Launch-X-431-Pro-Gt.html?page=52)
- Steps: turn ON "Allow device to be connected to the WEB client remote diagnostic device", give the partner the PC client website http://remote.x431.com/cn/, and the partner logs in with "his own official technician account and password". The tablet must be connected to the vehicle first. — [ManualsLib p.53](https://www.manualslib.com/manual/1822845/Launch-X-431-Pro-Gt.html?page=53)

### Inferences
- In theory a browser-automation agent (Claude in Chrome) could drive the remote.x431.com web client. But it needs a technician account that an ordinary owner usually does not have. It is cloud-dependent (its 2026 availability is unverified), and it streams the tablet UI rather than giving raw data. It is not a practical integration.

### Gaps
- Whether remote.x431.com still works in 2026, and whether non-dealer accounts can log in: not verified.

## Overall bottom line for the report writer
1. Live control of the PRO GT by Claude through ADB is most likely NOT possible as shipped: no USB data port is documented, it runs Android 7 (no Wireless debugging), and there is no known way to start ADB over Wi-Fi without USB or root.
2. Cheap checks first: (a) look at the FCC external photos and the device for any hidden micro-USB; (b) try `adb connect <ip>:5555`; (c) confirm the Android version in Settings.
3. Realistic use of the tablet with Claude: run the diagnosis on the tablet, then export reports or recorded data (Share > email / LAN / file-server app), and Claude analyses the files on the laptop.
4. For true Claude-controlled live OBD reading, a separate cheap ELM327-class adapter (USB or Bluetooth) talking directly to the laptop is the more workable path. That is covered by other researchers. Note that the DBScar IV VCI uses Launch's proprietary protocol, which I did not verify as usable outside the Launch app.
