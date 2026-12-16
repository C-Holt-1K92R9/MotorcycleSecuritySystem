# 🏍️ Motorcycle Smart Security System

An Arduino Uno–based anti-theft system for motorcycles featuring a **dual-stage motion alarm** (ADXL345 accelerometer), **GPS-tagged EEPROM tamper logging**, **PIN-free button-sequence disarm**, **auto-arm**, and a **3-strike lockout with ignition kill-switch**.

> **Status:** Phase 1 — Dual-stage motion alarm, lockout, ride mode, GPS logging, and EEPROM event ring buffer are implemented and working. RTC timestamps, GSM alerts, and deep sleep are planned.

---

## 📑 Table of Contents

- [Features](#-features)
- [Hardware Requirements](#-hardware-requirements)
- [Pin Mapping](#-pin-mapping)
- [Wiring Diagram](#-wiring-diagram)
- [State Machine](#-state-machine)
- [Button Sequences](#-button-sequences)
- [How It Works](#-how-it-works)
- [Installation & Setup](#-installation--setup)
- [Serial Monitor Reference](#-serial-monitor-reference)
- [EEPROM Event Log](#-eeprom-event-log)
- [LED Feedback Protocol](#-led-feedback-protocol)
- [Configuration & Tuning](#-configuration--tuning)
- [Troubleshooting](#-troubleshooting)
- [Known Limitations & Roadmap](#-known-limitations--roadmap)
- [License](#-license)

---

## ✨ Features

| # | Feature | Description |
|---|---------|-------------|
| 1 | **Dual-Stage Motion Alarm** | Light taps trigger a 3-second buzzer warning; sustained/heavy motion escalates to a 5-second alternating siren + pulsed vibration motor. |
| 2 | **Auto-Arm** | Automatically arms 30 seconds after entering `DISARMED`. |
| 3 | **3-Strike Lockout** | 3 alarm triggers within a 5-minute window activate lockout: siren chirps and the ignition kill-switch relay opens. |
| 4 | **Secret Sequence Unlock** | In lockout, pressing **1 → 2 → 3** (within 5 s) disarms and resets the trigger counter. |
| 5 | **Ride Mode** | Inserting the key (D3 pulled LOW) disables motion detection so the bike can be ridden without false alarms. Lockout protection stays active. |
| 6 | **Ignition Kill-Switch** | Normally-closed relay on `A0`. `LOW` = circuit closed (ignition allowed), `HIGH` = circuit open (ignition cut). |
| 7 | **Tamper Logging (EEPROM)** | Each alarm incident is stored as an event in a 1,020-byte ring buffer (~78 events) with duration and GPS coordinates. |
| 8 | **GPS Tagging** | NEO-6M (or similar) parsed via `TinyGPS++`. If a fix is available when an alarm ends, lat/lon are stored with the event. |
| 9 | **LED Event Counter** | On unlock, the red LED blinks the **tens digit** and the green LED blinks the **ones digit** of the stored event count (10 blinks = `0`). |
| 10 | **Admin Button Sequences** | Arm, disarm, test alarm, dump logs, clear logs, and log-presence check — all via 3-button sequences. |
| 11 | **Engine Simulation** | When Ride Mode is active, a simulated engine timer runs and reports elapsed time every 10 s over serial. |

---

## 🧰 Hardware Requirements

| Component | Notes |
|-----------|-------|
| **Arduino Uno** (ATmega328P) | 1024 B EEPROM, 2 KB SRAM |
| **ADXL345** accelerometer | I2C, address `0x53` (ALT pin floating or GND) |
| **NEO-6M GPS module** | 9600 baud, TX → `A1`, RX → `A2` |
| **Active buzzer** | 5 V, PWM-capable pin `D9` |
| **Vibration motor + driver** | MOSFET/transistor driver on `D10` (PWM) |
| **5 V relay module (NC contact)** | Kill-switch on `A0` |
| **3 × push buttons** | `D4`, `D5`, `D6`, wired to GND with `INPUT_PULLUP` |
| **Key switch / ignition sense** | `D3`, `INPUT_PULLUP`; LOW = key inserted |
| **Red, Green, Blue LEDs** | `D11`, `D12`, `D13` with ~220 Ω resistors |
| **12 V → 5 V buck converter** | For motorcycle power (recommended) |

---

## 📌 Pin Mapping

| Pin | Function | Direction | Notes |
|-----|----------|-----------|-------|
| `A4` | I2C SDA | I/O | ADXL345 (and future RTC) |
| `A5` | I2C SCL | I/O | ADXL345 (and future RTC) |
| `D9` | Buzzer | Output (PWM) | `tone()` driven |
| `D10` | Vibration motor | Output (PWM) | `analogWrite()` 0–255 |
| `D4` | Button 1 | Input (pull-up) | Admin / secret sequence |
| `D5` | Button 2 | Input (pull-up) | Admin / secret sequence |
| `D6` | Button 3 | Input (pull-up) | Admin / secret sequence |
| `D3` | Ride key input | Input (pull-up) | LOW = key inserted → Ride Mode |
| `A0` | Kill-switch relay | Output | NC relay: HIGH = cut, LOW = closed |
| `A1` | GPS TX → Arduino RX | SoftwareSerial RX | 9600 baud |
| `A2` | GPS RX ← Arduino TX | SoftwareSerial TX | 9600 baud |
| `D11` | Red LED | Output | Tens digit / status |
| `D12` | Green LED | Output | Ones digit / log presence |
| `D13` | Blue LED | Output | Reserved status indicator |

> ⚠️ `D0`/`D1` are left free for USB serial debugging.

---

## 🔌 Wiring Diagram

```
                 ┌──────────────────────────┐
                 │       Arduino Uno        │
                 │                          │
   ADXL345 ──SDA─┤ A4                    D9 ├── Buzzer (+)
   (0x53)   ──SCL─┤ A5                   D10 ├── Motor driver
                 │                          │
   GPS TX ────────┤ A1 (SoftSerial RX)     D4 ├── Button 1 ── GND
   GPS RX ────────┤ A2 (SoftSerial TX)     D5 ├── Button 2 ── GND
                 │                         D6 ├── Button 3 ── GND
   Relay IN ──────┤ A0                     D3 ├── Key switch ── GND
                 │                          │
                 │                        D11 ├── Red LED ── 220Ω ── GND
                 │                        D12 ├── Green LED ── 220Ω ── GND
                 │                        D13 ├── Blue LED ── 220Ω ── GND
                 └──────────────────────────┘
```

**Relay wiring:** use the **NC (normally closed)** contact in series with the ignition circuit. When the relay is de-energized (`A0 = LOW`), the circuit is closed and the engine can run. Lockout sets `A0 = HIGH`, opening the circuit.

---

## 🔄 State Machine

```
                 ┌──────────────┐
   boot ────────▶│    ARMED     │◀──────── 2+2+2
                 └──────┬───────┘
        motion > 250 mg │
                 ┌──────▼───────┐   motion > 450 mg
                 │   WARNING    │──────────────┐
                 │  (3 s beep)  │              │
                 └──────┬───────┘              │
                3 s ────┘  reset               │
                        │                      │
                 ┌──────▼───────┐◀─────────────┘
                 │    ALARM     │
                 │ (5 s siren)  │
                 └──────┬───────┘
                5 s ────┘  reset
                        │
         3 triggers / 5 min
                 ┌──────▼───────┐
                 │   LOCKOUT    │── 1→2→3 ──▶ DISARMED
                 │ relay CUT    │
                 └──────────────┘
                        │
                 ┌──────▼───────┐
                 │   DISARMED   │── 30 s idle ──▶ ARMED
                 └──────────────┘
```

> `WARNING` and `ALARM` are tracked via the `inStage1` / `inStage2` flags rather than `currentState`; the state enum is reserved for high-level modes (`DISARMED`, `ARMED`, `LOCKOUT`).

---

## 🔢 Button Sequences

All sequences must be completed within **5 seconds** (timeout resets the buffer).

### Admin Sequences (outside lockout)

| Sequence | Action |
|----------|--------|
| **1 + 1 + 1** | Disarm system (`DISARMED`) |
| **2 + 2 + 2** | Arm system (`ARMED`) |
| **3 + 3 + 3** | Run alarm test (Stage 1 → Stage 2) |
| **2 + 2 + 3** | Dump all tamper logs to serial |
| **1 + 3 + 3** | Clear all tamper logs |
| **1 + 2 + 2** | Blink green LED if logs exist |

### Secret Sequence (lockout only)

| Sequence | Action |
|----------|--------|
| **1 → 2 → 3** | Exit lockout, reset trigger counter, close relay, dump logs, start LED count display |

> ❌ Any wrong sequence in lockout produces a 500 Hz warning beep and resets the sequence buffer.

---

## ⚙️ How It Works

### 1. Motion Detection
The ADXL345 is configured for **±16 g full-resolution** (4 mg/LSB). Every loop iteration the firmware computes:

```
magnitude = sqrt(x² + y² + z²)
dynamicAccel = magnitude − baselineMagnitude   (baseline ≈ 1000 mg = 1 g)
```

- `dynamicAccel > 250 mg` → Stage 1 candidate
- `dynamicAccel > 450 mg` → Stage 2 candidate
- Motion events are debounced by **200 ms**.

### 2. Dual-Stage Alarm
- **Stage 1 (`WARNING`)**: continuous 1 kHz tone for **3 s**, motor off.
- **Stage 2 (`ALARM`)**: 1 s cycle — 500 ms @ 2 kHz, 500 ms @ 1 kHz — plus vibration pulses (250 ms on / 250 ms off) for **5 s**.
- During Stage 1, the accelerometer is re-checked every **2 s**; if `dynamicAccel > 450 mg`, it escalates immediately to Stage 2.
- Both stages run to completion once triggered (not cut short by motion stopping).

### 3. Tamper Event Logging
A tamper event starts when the first alarm stage begins and is finalized when the stage ends. The logged duration is clamped to **1–255 seconds**. Timestamp is **seconds since boot** (placeholder until an RTC is added).

### 4. Auto-Arm
When the system is `DISARMED` and not in lockout, a 30-second timer starts. When it expires, the system arms. Any state change away from `DISARMED` cancels the timer.

### 5. Lockout
Trigger count is incremented on every new alarm. If **3 triggers occur within 5 minutes**, lockout engages:
- `inLockout = true`
- Ride Mode is forcibly disabled
- Relay set `HIGH` (ignition circuit opened)
- 3 × 200 ms chirps
- Sensors are ignored until the secret sequence is entered

If 5 minutes pass without a trigger, the counter resets to 0.

### 6. Ride Mode
`D3` is polled every loop. `LOW` = key inserted:
- Motion detection is skipped (`checkMotionSensor()` returns immediately)
- Engine simulation starts and reports elapsed time every 10 s
- Lockout logic remains active
- Two 1500 Hz confirmation beeps on entry; one 1000 Hz beep on exit

### 7. GPS
`SoftwareSerial` on `A1`/`A2` at 9600 baud feeds `TinyGPS++`. The firmware prints a diagnostic every 5 s:
- No NMEA bytes → wiring/baud/power warning
- NMEA OK but no fix → satellite count
- Fix OK → lat/lon

When an alarm ends with a valid fix, the last known lat/lon (scaled to `degrees × 100000`) is stored in the event. Otherwise `0,0` is stored with a diagnostic message.

---

## 🚀 Installation & Setup

### 1. Arduino IDE
- Install **Arduino IDE 1.8.x or 2.x**.
- Select **Board:** `Arduino Uno`, **Port:** your COM/tty device.

### 2. Install Libraries
Via **Sketch → Include Library → Manage Libraries**:

| Library | Author | Purpose |
|---------|--------|---------|
| **TinyGPSPlus** | Mikal Hart | NMEA parsing |
| **Wire** | Built-in | I2C (ADXL345) |
| **EEPROM** | Built-in | Tamper log storage |
| **SoftwareSerial** | Built-in | GPS serial |

### 3. Upload
1. Create a folder named `motorcycle_security` and place the `.ino` file inside.
2. Open it in Arduino IDE and click **Upload**.
3. Open the **Serial Monitor** at **9600 baud** to observe boot and status messages.

### 4. First Boot
Expected serial output:

```
=== Motorcycle Security System BOOTING ===
Feature 1: Dual-Stage Motion Alarm

[GPS] Serial initialized @9600
✓ ADXL345 initialized successfully
System is ARMED and monitoring...
```

If you see `✗ ADXL345 initialization FAILED`, check I2C wiring and that the ADXL345 `ALT` pin is not tied to 3.3 V (which changes the address to `0x1D`).

---

## 🖥️ Serial Monitor Reference

Status lines print every **5 seconds**:

```
[Status] State: ARMED | Lockout: NO | Triggers: 0/3 | Ride Mode: OFF | Relay: CLOSED
[Status] State: LOCKOUT | Lockout: YES | Triggers: 3/3 | Ride Mode: OFF | Relay: CUT
[Status] State: DISARMED | Lockout: NO | Triggers: 0/3 | Ride Mode: OFF | Relay: CLOSED | Auto-arm in: 24s
```

Other notable messages:

| Prefix | Meaning |
|--------|---------|
| `[MOTION]` | Dynamic acceleration exceeded Stage 1 threshold |
| `[Trigger]` | Alarm trigger counted toward lockout |
| `[Stage 1 Check]` | Escalation re-check during Stage 1 |
| `→ Stage 1:` / `→ Stage 2:` | Stage entered |
| `✓ Stage 1 complete` / `✓ Stage 2 complete` | Stage finished, event finalized |
| `[EEPROM]` | Event written/read/cleared |
| `[Sequence]` | Secret sequence progress |
| `[Admin Sequence]` | Admin sequence progress |
| `[LED]` | Blink protocol progress |
| `[GPS]` | GPS diagnostics |
| `[Auto-Arm]` | Auto-arm timer events |
| `[Lockout]` | Lockout window / mode events |
| `[Engine Sim]` | Ride mode engine timer |
| `====== LOCKOUT MODE ACTIVATED! ======` | Lockout banner |

---

## 💾 EEPROM Event Log

### Layout

| Address | Size | Content |
|---------|------|---------|
| `0–1` | 2 B | `uint16_t writeOffset` — next write position in the ring buffer |
| `2–3` | 2 B | `uint16_t totalEvents` — cumulative event counter |
| `4–1023` | 1020 B | Ring buffer of `TamperEvent` records |

### `TamperEvent` Struct (13 bytes on AVR)

```c
struct TamperEvent {
  uint32_t timestamp;   // Seconds since boot (RTC placeholder)
  uint8_t  duration;    // Alarm duration in seconds (1–255)
  int32_t  latitudeE5;  // Latitude  × 100000
  int32_t  longitudeE5; // Longitude × 100000
};
```

- **Max events:** `1020 / 13 = 78` (ring buffer wraps; oldest overwritten)
- `validateEepromLayout()` runs at boot and resets metadata if the offset is misaligned or the counter is implausible.

### Reading Logs
- **Admin sequence `2 + 2 + 3`** → dumps all events to serial:

```
[EEPROM] Event #1 | Time=127 | Duration=3s | Lat=23.81065 | Lon=90.41252
```

- **Admin sequence `1 + 2 + 2`** → blinks green LED 3× if any logs exist.
- **Secret sequence `1 → 2 → 3`** → dumps logs and then runs the LED count display.

### Clearing Logs
- **Admin sequence `1 + 3 + 3`** → resets `writeOffset` and `totalEvents` to 0.

---

## 💡 LED Feedback Protocol

On successful lockout exit (or via any call to `startLedBlinkSequence()`), the firmware displays the **total stored event count**:

| LED | Pin | Meaning |
|-----|-----|---------|
| 🔴 Red | `D11` | **Tens digit** — blinks N times |
| 🟢 Green | `D12` | **Ones digit** — blinks N times |
| 🔵 Blue | `D13` | Reserved |

- Each blink is **200 ms on / 200 ms off**.
- A **1.5 s pause** separates the tens and ones phases.
- **`0` is encoded as 10 blinks** (since 0 blinks would be invisible).
- Sequence auto-aborts after **20 seconds** as a safety timeout.

**Example:** 24 stored events → Red blinks 2×, pause, Green blinks 4×.

---

## 🛠️ Configuration & Tuning

All tunables are `#define`d at the top of the sketch:

```c
// Motion thresholds (mg)
#define STAGE1_THRESHOLD       250   // Light tap
#define STAGE2_THRESHOLD       450   // Sustained / heavy motion
#define MOTION_DEBOUNCE        200   // ms

// Alarm timing (ms)
#define STAGE1_DURATION        3000
#define STAGE2_DURATION        5000
#define STAGE1_CHECK_INTERVAL  2000

// Auto-arm & lockout
#define AUTO_ARM_DELAY         30000  // 30 s
#define LOCKOUT_TRIGGER_COUNT  3
#define LOCKOUT_WINDOW         300000 // 5 min
#define SECRET_SEQUENCE_TIMEOUT 5000  // 5 s

// Ride mode
#define ENGINE_SIMULATION_DURATION 300000 // 5 min (documented, not enforced)
```

### Tuning Tips
- **Too many false alarms on a windy street?** Raise `STAGE1_THRESHOLD` to 350–400 mg.
- **Want a faster escalation?** Lower `STAGE1_CHECK_INTERVAL` to 1000 ms.
- **Want a longer warning?** Increase `STAGE1_DURATION` to 5000 ms.
- **Different secret code?** Edit `checkSecretSequence()` — the `correctSequence[]` array and the `BUTTON*_CODE` order.
- **Different baseline?** `baselineMagnitude` is set to 1000 mg (1 g at rest). If the sensor is mounted at an angle where gravity is split across axes, the vector magnitude still reads ≈ 1000 mg, so no change is normally needed.

---

## 🧪 Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| `✗ ADXL345 initialization FAILED` | I2C wiring, wrong address, or ALT pin tied high | Check `A4`/`A5`, confirm address `0x53`, ensure `ALT` is GND/floating |
| `[GPS] No NMEA data yet` | GPS not powered, TX/RX swapped, or baud mismatch | Swap `A1`/`A2`, confirm 9600 baud, wait 30–60 s for cold start |
| `[GPS] Data OK, waiting for fix` | Cold start / indoor location | Move outdoors; check antenna; allow 1–5 min |
| Alarms never trigger | Wrong `baselineMagnitude` or loose sensor | Print `dynamicAccel` values in `checkMotionSensor()`; verify sensor is firmly mounted |
| Constant false alarms | Threshold too low or sensor vibration from wind | Raise `STAGE1_THRESHOLD` |
| Relay never clicks | Wrong pin or NC/NO mismatch | Verify `A0` drives the relay module; use the **NC** contact in series with ignition |
| Lockout can't be exited | Wrong sequence or >5 s between presses | Press **1 → 2 → 3** with <5 s total |
| LED count doesn't match logs | Ring buffer wrapped past 78 events | `getTotalStoredEvents()` caps at `MAX_EVENTS`; count is capped, not cumulative |
| `[EEPROM] Reset due to event format change` | First boot after struct/layout change | Expected once; log cleared automatically |
| Upload fails / board resets on alarm | Buzzer/motor drawing too much current from USB | Power the buzzer and motor from a separate 5 V rail with a common ground |

---

## 🚧 Known Limitations & Roadmap

### Current Limitations
- **No RTC** — event timestamps are **seconds since boot**, not wall-clock time.
- **Blocking delays** — `testAlarm()` and `checkButtons()` use `delay()`, which briefly pauses motion polling.
- **GPS fix is only sampled at alarm-end** — coordinates reflect the last fix before `finalizeTamperEvent()`, not the exact trigger moment.
- **Blue LED unused** — defined and initialized but not driven by any logic.
- **No GSM/notification** — the system is local-only (buzzer, motor, LED, serial).
- **No deep sleep** — the Uno draws full power continuously; a buck converter + sleep mode is recommended for long-term motorcycle installation.
- **Ring buffer overwrites oldest events** after 78 entries.

### Roadmap
- [ ] **DS3231 RTC** integration for wall-clock timestamps
- [ ] **SIM800L GSM** module for SMS/call alerts on lockout
- [ ] **Deep sleep** + wake-on-interrupt (ADXL345 INT pin)
- [ ] **Blue LED** as a live "armed" heartbeat
- [ ] **Non-blocking** rewrite of `testAlarm()` and `checkButtons()`
- [ ] **Configurable PIN** stored in EEPROM instead of fixed `1→2→3`
- [ ] **Battery-backed** GPS fix caching for faster first-fix
- [ ] **Android app** over Bluetooth for log retrieval

---

## 📄 License

This project is provided as-is for personal and educational use. Add a license of your choice (e.g., MIT) before publishing publicly:

```
MIT License — Copyright (c) 2024 <your name>
```

---

## 🙏 Acknowledgements

- [TinyGPS++](http://arduiniana.org/libraries/tinygpsplus/) by Mikal Hart
- ADXL345 datasheet (Analog Devices)
- Arduino EEPROM library documentation

---

*Built as a Phase 1 prototype — contributions, issues, and pull requests welcome.*
