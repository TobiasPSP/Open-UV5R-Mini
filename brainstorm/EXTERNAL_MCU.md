# External MCU: turn the Mini into an RF peripheral

## Principle

Avoid substantial app development on the JieLi AC695N when experiments can run on a familiar, well-supported MCU/PC. Keep the radio firmware as a **thin, deterministic RF/control HAL** while the host owns experiment protocol, packet handling, GNSS logging and optional speech compression.

```text
Windows PC / PowerShell     or     nRF52840 / ESP32-S3 / ESP32-P4
  experiment orchestration; framing; codec; logs; mode selection
                         |
             BLE NUS / K1 serial / future SPI
                         |
              JieLi MCU firmware HAL
     frequency, RX/TX, RF safety, FSK FIFOs, events
                         |
                   BK4819 / RF
```

## Interfaces to verify

| Link | What existing docs support | Limits / next tests |
| --- | --- | --- |
| K1 serial programming cable | Cable remote-control and programming/update functionality | Actual coexistence of generic host packet data + radio functions; framing, flow control, baud stability |
| BLE Nordic UART Service | Upstream `docs/BLUETOOTH.md`: serial/remote/app installation with a Windows PC | Measured throughput/latency/connection survival; SDK dependencies |
| Internal UART/SPI | Conceptual hardware modification | Free pins, voltage levels, clocks, safe wiring |
| Analog audio / discriminator | Potential software modem path | Raw signal bandwidth and tx injection; electrical characteristics |

A UART at 115,200 baud with 8N1 framing gives **up to 11,520 user bytes/s before application overhead**. Do not assume the project's specific serial interface currently offers that baud rate or an unrestricted byte stream. Compressed Codec2 at 3.2 kbit/s is about 400 bytes/s before framing; raw PCM at 8 kHz × 16 bit is 16,000 bytes/s, beyond UART 115200.

## Proposed minimal packet API (concept, not implemented)

```text
HELLO / GET_CAPABILITIES / GET_STATUS
SET_FREQUENCY / SET_TX_POWER / CONFIGURE_MODE
START_RX / STOP_RX
SEND_PACKET(id, payload) -> TX_DONE(id, time, error)
RX_PACKET(id, rssi, timestamp, crc, payload)
RSSI_SAMPLE / GET_COUNTERS / RESET_COUNTERS
POWER_STATE / GET_TEMPERATURE / GET_BATTERY
```

Use versioned commands, length-delimited framing and CRC on the host link. No unbounded queue growth; radio-side watch-dog fails safe to TX off. Host commands should be validated against legal limits and radio safety constraints.

**Important:** whether hardware-modem byte FIFOs, RSSI and frequency controls are exported by the user-app API, or require firmware-core changes, is **unverified**. First inspect [app_api.h](../docs/app_api.h), [RADIO.md](../docs/RADIO.md) and current source.

## Host variants

- **PC first:** easiest for modem exploration, logging and reproducible test scripts; software in PowerShell/Python; no battery restrictions.
- **nRF52840:** strong for low-power telemetry, BLE, GNSS coordination and potentially optimized Codec2 (requires actual benchmark).
- **ESP32-S3:** more speech processing headroom at the expense of typical active/standby consumption.
- **ESP32-P4:** promising for heavier DSP, but not a proven real-time neural codec solution.

## Versioned milestones

1. Verify command/control over stock/existing replacement firmware without RF emissions.
2. Read frequency/RSSI/telemetry and record event timestamps.
3. Perform deterministic, short, conducted FSK TX/RX packets between two units.
4. Publish framing and firmware-host test fixtures.
5. Migrate host implementation to Zephyr/nRF52840, preserving byte-for-byte protocol compatibility.
6. Explore low-level audio/raw baseband only if justified by a modem benchmark.

Keep contributions modular and upstream-compatible where possible.
