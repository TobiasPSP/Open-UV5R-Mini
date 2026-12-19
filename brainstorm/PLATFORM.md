# UV-5R Mini platform and firmware

## Hardware

Our identified sample: `Radio 100 / 5RMINI NRF / HW 1.7 / stock FW 0.27`. Other units need individual inventory checks. An RF frontend variant may differ between units; do not assume the chip identity from the menu platform name. The open firmware identifies BK4819 and documents FD6818B variants; confirm actual silicon/register detection on each radio.

- Main application MCU: JieLi AC695N family, nonstandard pi32v2 toolchain.
- RF: BK4819-compatible VHF/UHF transceiver with frequency synthesis, conventional FM paths and FSK-related functionality.
- Existing device assets: PA, filtered RF frontend, antenna, microphone, amplifier, screen, battery, keypad and Bluetooth.
- Stock TX bands commonly advertised: **136–174 MHz and 400–480 MHz**; do not extrapolate RF performance or authorized operation across the entire range. Amateur 2 m (144–146 MHz) and 70 cm (430–440 MHz) are relevant experiments subject to applicable rules.
- Wider BK4819 tuning claims are **not** equivalent to a validated, filtered, calibrated full-radio TX range.

## Open-UV5R-Mini development

- Replacement **C firmware** with own toolchain, Make/build.bat, emulator and host tests. It is not a routine Arduino/PlatformIO platform for the JieLi processor.
- VS Code, PowerShell, existing Makefile and pi32v2 LLVM toolchain are the most straightforward workflow. A custom PlatformIO platform is theoretically possible but adds maintenance without improving target compiler availability.
- `docs/MAKE-APPS.md` describes standalone user apps and an application API; radio installation has been tried with upstream apps, whereas independent user-built apps have historically required further testing.
- `docs/BLUETOOTH.md` documents BLE serial (Nordic UART Service), remote control, app install and supported conditions.
- Core radio control is described in `docs/RADIO.md`; external API availability must be checked before promising direct modem control to user apps.
- Upstream `docs/ROADMAP.md`, `testing.md` and issues should be read at the **specific pinned commit** when assessing maturity. Earlier reports of partial hardware tests or flash issues are snapshots, not permanent judgments.
- Firmware should be treated as **experimental**, not as a dependable replacement for the stock radio today.

## Valuable reusable features from an ESP32-Walkie-Talkie prototype

Reference: https://github.com/lspoplove/ESP32-Walkie-Talkie
- Positive: PTT state machine, half-duplex audio capture/playback, packet sequence numbering, jitter/buffering concepts, channel UI, volume control, online-device indicators.
- Not transferable without redesign: ESP-NOW PHY (2.4 GHz); its 10 channels are *logical* on a shared Wi-Fi RF channel; uncompressed 8 kHz 16-bit PCM = 128 kbit/s; FreeRTOS peripheral implementation.
- Retain the **control-flow ideas**, not the RF transport or high-bandwidth PCM packet format.

## Risks and questions

1. Confirm exact variants of every owned radio, RF component identity, antenna and calibration differences.
2. Check which functions are available in app API vs firmware core, and on actual hardware.
3. Establish reliable external control, modem RX interrupts, unmodified buffer exchange and frequency switch timings.
4. Revisit upstream development after a period of maturation before investing in patches.

See [RECOVERY.md](RECOVERY.md), [EVIDENCE.md](EVIDENCE.md) and [TODO.MD](TODO.MD).
