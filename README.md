# Pico W Roomba Rally

<img src="docs/photos/build.webp" alt="Build: Pico W and level shifter in a box on the Roomba, with a camera and a Dreamcast controller" width="720">

MicroPython firmware that makes a Raspberry Pi Pico W a Wi-Fi bridge to the Open Interface (OI) of an iRobot Roomba 651, so the Roomba is driven from the network: lights, tunes, hold-to-move driving, sleep and docking, with battery and sensor telemetry.

Write-up: [Consoles Playing Consoles, Part 5: Driving a Roomba with a Dreamcast Controller](https://consolesplayingconsoles.substack.com/p/consoles-playing-consoles-part-5).

## Videos

- [Driving an iRobot Roomba as an RC vehicle around my kitchen](https://www.youtube.com/watch?v=9p87VGcE8AI)
- [Remote Control Roomba honks at its replacement](https://www.youtube.com/shorts/q_0iYJSvaYk)

## Hardware

| Component                    | Function                                                          |
|------------------------------|-------------------------------------------------------------------|
| Raspberry Pi Pico W          | Controller. Powered over USB                                      |
| Level shifter, 3.3 V / 5 V   | Three channels: TX to the Roomba, RX from the Roomba, BRC         |
| iRobot Roomba 651            | Robot. 7-pin mini-DIN serial port under the top cover             |
| LED + resistor on GP15       | Optional. Mirrors the headlights state on the Pico side           |

## Wiring

Roomba mini-DIN pins as numbered in the iRobot OI specification.

| Roomba pin | Signal                           | Wired to                          |
|------------|----------------------------------|-----------------------------------|
| 3          | RXD, the Roomba's serial input   | GP0 (UART0 TX), through the shifter |
| 4          | TXD, the Roomba's serial output  | GP1 (UART0 RX), through the shifter |
| 5          | BRC, baud rate change / wake     | GP2, through the shifter          |
| 6, 7       | GND                              | Shifter HV-side GND and Pico GND  |
| 1, 2       | Vpwr, unregulated battery        | Not connected                     |

## Installation

1. Flash MicroPython for the Pico W (`RPI_PICO_W` UF2 from [micropython.org](https://micropython.org/download/RPI_PICO_W/), v1.28.0 tested): hold BOOTSEL, plug in, copy the UF2 to the drive.
2. Fill the three placeholders in `scripts/main.py` and copy the result to the board as `main.py`:

```bash
sed "s|@@ROOMBA_SSID@@|MySSID|; s|@@ROOMBA_PASSWORD@@|MyPassword|; s|@@HOST_PORT@@|7724|" scripts/main.py > /tmp/main.py
mpremote cp /tmp/main.py :main.py
mpremote reset
```

The unfilled template does not boot: it stops at `int("@@HOST_PORT@@")`.

`/health` reports `FIRMWARE_VERSION`. Bump it before a flash to confirm the new file is the one running.

### Configuration

| Placeholder                            | Description                                                 |
|----------------------------------------|-------------------------------------------------------------|
| `@@ROOMBA_SSID@@`, `@@ROOMBA_PASSWORD@@` | Wi-Fi network the Pico joins                              |
| `@@HOST_PORT@@`                        | HTTP port. The command stream listens on `HOST_PORT + 1`    |

## Usage

Power the Pico, turn on the Roomba. At boot the firmware pulses BRC, opens the OI at 19200 baud, starts a session in Full mode and joins Wi-Fi.

### HTTP API (`HOST_PORT`)

OpenAPI 3 specification: [`openapi.yaml`](openapi.yaml).

| Route           | Description                                                                                              |
|-----------------|----------------------------------------------------------------------------------------------------------|
| `GET /health`   | `{"ok": true, "version": ...}`                                                                           |
| `GET /status`   | Session, sleep, lights and safety state, battery %, OI battery group, OI mode, bump, wheel-drop and cliff sensors. Counts as activity |
| `POST /command` | `{"action": "<verb>"}`, one verb from the table below                                                    |

### Command stream (`HOST_PORT + 1`)

One persistent TCP connection, newline-separated verbs. Used for driving: one HTTP request per event is too slow on the single-threaded server. A new connection replaces the old one; a closed connection stops the Roomba.

| Verb                                                    | Action                                                                          |
|---------------------------------------------------------|---------------------------------------------------------------------------------|
| `drive-forward`, `drive-back`                           | Hold 150 mm/s straight                                                          |
| `turn-left`, `turn-right`                               | Turn in place                                                                   |
| `forward-left`, `forward-right`, `back-left`, `back-right` | Arc, 500 mm radius                                                           |
| `drive-stop`                                            | Velocity 0                                                                      |
| `ping`                                                  | Keepalive while a drive verb is held                                            |
| `lights`                                                | Toggle the Roomba's LEDs and GP15                                               |
| `horn`, `robot`, `error`                                | Tunes                                                                           |
| `safety`                                                | Toggle Full (lights on) and Safe (lights off, cliff and wheel-drop stop) mode   |
| `session`                                               | Game over (tune, drive verbs ignored) or restart                                |
| `dock`                                                  | Seek Dock                                                                       |
| `sleep`, `wake`                                         | OI Power, and wake through BRC                                                  |

Timers:

- Deadman: a held drive verb stops after 2.5 s without a drive verb or `ping`.
- Auto-sleep: no `/status` poll and no command for 10 minutes puts the Roomba to sleep. The next poll or command wakes it.

### Tests and probes

Run from Thonny. Every probe drives UART0 on GP0/GP1 and BRC on GP2 like the firmware.

| Script                    | Description                                                                                          |
|---------------------------|------------------------------------------------------------------------------------------------------|
| `scripts/template.py`     | First test. BRC pulse, 19200 baud, Full mode, LEDs and a four-note tune in one write                 |
| `scripts/roomba_rally.py` | First version. Pico W access point with a web page of buttons                              |
| `scripts/baud_probe.py`   | Tries 115200 and 19200, with and without a BRC pulse. Reads sensor packet 3 and beeps at each        |
| `scripts/mode_probe.py`   | Reads the OI mode (packet 35) after Start, Safe and Full, and actuates in each                       |
| `scripts/state_probe.py`  | Reads mode, charging state, charging sources and bumps, then re-reads the mode after an LED command  |
| `scripts/act_probe.py`    | Power ring green, then red, then a tune, with mode readback                                          |
| `scripts/led_map.py`      | Holds each LED state for 5 s, silent                                                                 |
| `scripts/wake_test.py`    | The same LED command without and with a BRC pulse                                                    |
| `scripts/reset.py`        | OI Stop: returns the Roomba to its own buttons                                                       |

## Protocol

iRobot Roomba Open Interface, checked on the 651.

| Field     | Value                                                                                                                               |
|-----------|-------------------------------------------------------------------------------------------------------------------------------------|
| Line      | 8N1. 115200 by default; three low pulses on BRC within the boot window drop it to 19200. The rate has been seen to stay at either one until a battery pull, so the firmware opens at 19200 and falls back to 115200 on a write failure |
| Session   | Start (128) once, then Safe (131) or Full (132). Start again mid-session drops to Passive, where LED, song and drive commands are ignored |
| Modes     | Full: no safeties. Safe: cliff and wheel-drop stop the robot and revert to Passive. Every command leads with the current mode byte, so a revert heals on the next one. Safe does not drive with the wheels dropped |
| Drive     | 137: velocity s16 mm/s, radius s16 mm. Radius `0x8000` straight, `0x0001` in place counter-clockwise, `0xFFFF` in place clockwise   |
| LEDs      | 139: LED bits, power ring colour (0 green to 255 red), intensity                                                                   |
| Songs     | 140 defines a song (slot, count, note/duration pairs in 1/64 s), 141 plays it                                                       |
| Battery   | 142 group 3, 10 bytes: charging state, voltage u16 mV, current s16 mA, temperature s8 °C, charge u16 mAh, capacity u16 mAh. Battery % is charge over a fixed 2696 mAh, because the reported capacity shrinks as the pack wears |
| Sensors   | 149 query list 7, 35, 9, 10, 11, 12: bumps and wheel drops, OI mode, four cliff sensors                                             |
| Sleep     | 133 (Power). Wake: BRC low for at least 500 ms                                                                                      |
| Dock      | 143 (Seek Dock)                                                                                                                     |

## Troubleshooting

| Symptom                                                         | Cause and fix                                                                                     |
|-----------------------------------------------------------------|---------------------------------------------------------------------------------------------------|
| Serial reads and mode changes work, but nothing actuates        | The OI is stuck. Remove and reinsert the Roomba's battery; no serial command clears it            |
| No reply at all                                                 | A flat battery drops the OI without an error. Charge it before debugging the wiring or baud rate  |
