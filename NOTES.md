# Cochlear ASHA / BLE Audio Research Notes

## Goal
Get more control over audio I/O with a Cochlear Nucleus cochlear implant processor
from both macOS and Linux.

## Hardware
- Processor: Cochlear Nucleus (model TBD)
- Primary machine: macOS (Apple Silicon MacBook)
- Secondary: Linux (TBD)

## Key Protocol Info

### ASHA (Audio Streaming for Hearing Aids)
- Google's open BLE protocol for streaming audio to hearing aids/CIs
- Works over BlueZ (Linux Bluetooth stack) — NOT natively supported on macOS
- Uses L2CAP CoC (Credit-Based Flow Control) socket for audio transport
- Audio format: G.722, 160 bytes per 20ms frame (64kbps, 16kHz)
- Each packet: 1 byte sequence counter + 160 bytes G.722 = 161 bytes
- BLE connection interval must be 20ms (set in bluetoothd config)

### GATT Characteristics (ASHA Service UUID: 0000fdf0-*)
| Characteristic       | UUID (prefix)                        | Purpose                        |
|----------------------|--------------------------------------|--------------------------------|
| ReadOnlyProperties   | 6333651e-c481-4a3e-9169-7c902aad37bb | Device caps, side, HiSyncId    |
| AudioControlPoint    | f0d4de7e-4a88-476c-9d9f-1937b0996cc0 | Write START/STOP commands      |
| AudioStatus          | 38663f1a-e711-4cac-b641-326b56404837 | Status notifications from device |
| Volume               | 00e4ca9e-ab14-41e4-8823-f9e70c7e91df | Signed int8, -128 to 0 dB      |
| LE_PSM_Out           | 2d410339-82b6-42aa-b34e-e2e01df8cc1a | L2CAP PSM for audio channel    |

### MFi (Made for iPhone/Mac) — Apple's Protocol
- Cochlear Nucleus 7, 8, Kanso 2 support "Made for iPhone" (MFi)
- Apple's proprietary hearing aid BLE protocol — different from ASHA
- Works natively on macOS via System Settings > Accessibility > Hearing > Hearing Devices
- Controlled at OS level, limited programmatic access

## Relevant Projects

### asha-poc (C) — asymptotic-io
- Repo: https://github.com/asymptotic-io/asha-poc
- Language: C
- Build: Meson + Ninja
- What it does: CLI tool, takes BT device address, connects via BlueZ D-Bus,
  opens L2CAP CoC socket, streams hardcoded G.722 audio every 20ms
- Deps: pthread, dbus-1, bluez
- Usage: ./asha-support <device_addr_with_underscores>
- Status: Proof of concept, no real audio routing, streams a hardcoded test file

### asha-pipewire-sink (C++) — asymptotic-io
- Repo: https://github.com/asymptotic-io/asha-pipewire-sink (possibly private/removed)
- What it does: PipeWire virtual audio sink — routes any system audio to the implant
- Status: Possibly not public; may need to build from asha-poc + PipeWire integration

### BlueZ test/simple-asha (Python)
- Ships with BlueZ: test/simple-asha
- Usage: simple-asha <bt-addr> <audio-file> [volume 0-127]
- Pipeline: filesrc -> decodebin -> audioconvert -> audioresample ->
  audiobuffersplit (20ms) -> avenc_g722 -> appsink -> L2CAP write
- Deps: python3-dbus, python3-gi, GStreamer + avenc_g722

## macOS Path

### Option 1: MFi via CoreBluetooth / AVFoundation
- Cochlear Nucleus processors support MFi on Apple platforms
- macOS exposes paired MFi hearing devices as audio output devices
- Could potentially be scripted/controlled via CoreAudio APIs
- No open-source tooling found yet for programmatic MFi audio control

### Option 2: ASHA on Linux VM on Mac
- Run Ubuntu/Debian in UTM or Parallels
- Use asha-poc or BlueZ simple-asha to stream from Linux
- Requires passing BT adapter through to VM

### Option 3: Investigate CoreBluetooth ASHA on macOS
- macOS CoreBluetooth can scan for and connect to BLE GATT devices
- Could implement ASHA protocol directly in Swift/ObjC on macOS
- Would need L2CAP CoC socket support (available in iOS/macOS CoreBluetooth)
- This is the most promising path for native macOS support

## Open Questions
- [ ] Which Nucleus processor model? (7, 8, Kanso 2, etc.)
- [x] Does it support ASHA? YES — Cochlear Nucleus is on Google's ASHA compatible list
- [x] Desired use case: MORE CONTROL / HACKABILITY over audio (custom EQ, routing, DSP)
      Currently works via MFi on iPhone but want to go beyond Apple's locked stack
- [ ] Is there a Linux machine available, or VM only?

## Architecture Plan

### Phase 1 — Linux (fastest path to raw access)
- Use BlueZ simple-asha or asha-poc to establish L2CAP audio channel
- Stream custom G.722 audio, verify connection works
- Then layer in PipeWire sink for real-time system audio routing

### Phase 2 — macOS native via CoreBluetooth ASHA
- CoreBluetooth supports L2CAP CoC since macOS 10.13 (CBL2CAPChannel)
- Implement ASHA GATT discovery + L2CAP audio stream in Swift
- Route CoreAudio output through custom G.722 encoder into the L2CAP channel
- No VM needed, fully native, fully hackable

### Phase 3 — DSP / Custom Processing
- Linux: PipeWire filter chains (EQ, compression, spatial audio)
- macOS: CoreAudio AudioUnit graph or custom AVAudioEngine pipeline
- Goal: real-time signal processing before audio hits the implant

## NUC Setup (192.168.1.141, user: spore, Debian 13 trixie)

### Status: READY — waiting to pair Nucleus processor

- Kernel 6.12, BlueZ 5.82 with ASHA compiled in (confirmed via strings)
- bluetoothd config updated: Experimental=true, MinConnectionInterval=16, MaxConnectionInterval=16
- Config backed up to /etc/bluetooth/main.conf.bak
- bluetoothd restarted with new config
- simple-asha + bluezutils.py downloaded to /tmp/
- GStreamer + avenc_g722 + audiobuffersplit: all present
- python3-dbus, python3-gi, python3-gst-1.0: all installed

### Next Steps on NUC
1. Put Nucleus processor in pairing mode
2. Run scan + pair via bluetoothctl
3. Note the BT device address (XX:XX:XX:XX:XX:XX)
4. Confirm ASHA GATT service is discovered (fdf0 UUID)
5. Run: python3 /tmp/simple-asha <addr> <audio-file>

### Key Commands
- Scan: bluetoothctl scan on
- Pair: bluetoothctl pair <addr>
- Trust: bluetoothctl trust <addr>
- Connect: bluetoothctl connect <addr>
- Check ASHA: bluetoothctl info <addr>  (look for UUID 0000fdf0)

## Nucleus 8 Pairing Mode Instructions

### How to Enter Pairing Mode
NO button sequence needed. Pairing mode is triggered by power cycling:

  Step 1: Open the battery door fully (powers OFF)
  Step 2: Close the battery door (powers ON)
  Step 3: Processor is now discoverable for ~3 minutes

If 3-minute window expires: open/close battery door again, OR use the
Nucleus Smart App > Settings > Connectivity > Pair New Device

### LED Reference (Official Cochlear Docs)
  Solid green             = working normally
  Slow flash green        = muted
  Fast flash green        = connected via Bluetooth
  Solid amber/orange      = processor issue
  Slow flash amber/orange = serious issue, contact clinic
  Fast flash amber/orange = coil cable not connected properly
  Alternating green+amber = startup sequence

NOTE: Amber/orange is never a normal/pairing state. Must be green before pairing.

### iPhone (MFi)
  Settings > Accessibility > Hearing Devices
  Select processor, tap Pair (twice if bilateral)

### Android / Linux (ASHA)
  Requires Android 10+ for phones
  For Linux: just open/close battery door, then scan with bluetoothctl
  The processor appears as a standard BLE device in discoverable mode

### Key Notes
- MFi and ASHA use the same power-cycle to enter pairing mode
- ASHA pairing goes through standard BT settings, not Accessibility
- Bilateral setup: two processors share an 8-byte HiSyncId
- Source: Cochlear Nucleus 8 IFU (doc D1775671)

## Session Log
- 2026-05-09: Initial research. Mapped out ASHA protocol, identified relevant projects.
  Confirmed asha-pipewire-sink may be private. BlueZ test/simple-asha is most
  accessible starting point for Linux. macOS native path likely via CoreBluetooth ASHA.
- 2026-05-09: NUC (192.168.1.141) fully configured for ASHA. BlueZ 5.82 with ASHA
  compiled in. bluetoothd tuned for 20ms BLE interval. All deps installed.
  Waiting to pair Nucleus processor.
