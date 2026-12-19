# Power and cost

## Goal

Cheap and useful, but range and voice quality come before minimizing every euro. Reuse 5–10 existing UV-5R Minis. For a custom audio path, target ~€2–5 for audio module **excluding MCU and RF**.

## Platform comparison — estimates, not measured on our hardware

| Platform | Strengths | Main unknowns |
| --- | --- | --- |
| Stock/custom UV-5R Mini | Existing multiwatt-class PA, enclosure, battery, microphone, speaker, antenna | Actual RX/TX power, wake behavior, RF calibration, modem throughput |
| nRF52840 + SX1262 | Powerful sleep options, external low-current RX, FSK and LoRa | Real-world module cost, antenna, voice benchmark, RF legal constraints |
| nRF52840 + CC1101 | Inexpensive FSK modules | RX consumption and sensitivity at speech-compatible bitrate |
| ESP32-S3 + RF | More codec/DSP headroom | Energy budget/standby unless aggressively optimized |
| STM32WL / other integrated RF | High integration | Toolchain, board cost and modem capabilities |

Indicative IC-level receiver currents often discussed: CC1101 ~15–18 mA; SX1262 ~4.6–5 mA. These depend on configurations and board overhead and cannot be substituted for measured complete-system battery current. Existing radio RX standby has not been characterized.

## Useful power states

1. **Off/storage:** lowest safe power, controlled power domains; preserve settings.
2. **Listening:** continuous receiver for immediate response vs scheduled wake-on-radio for energy savings.
3. **TX/data:** track PA output power, actual TX active duration and modem overhead.
4. **RX/data:** track RF, host processing, display and logging.
5. **RX/voice:** include amplifier/speaker load.
6. **Host disconnected:** radio returns to safe receive or standby, never stuck keying TX.

Duty-cycled receive requires suitable preambles, synchronized polling or known listen windows. It trades latency and transmitter airtime for lower standby current. Measure total energy at radio battery, not just MCU current.

## Price candidates discussed

- Commodity ES8311 + NS4150B audio breakout: low-single-digit euros advertised, **not a hardware speech vocoder**.
- SX1262 module: roughly €3–6 typical low-cost estimate; verify final unit cost and chip authenticity.
- CC1101 module: roughly €1–3 estimate.
- Specialist AMBE/CMX vocoder ICs: tens/hundreds of euros and excluded from €2–5 audio-subsystem budget.
- The existing Baofeng inventory has no acquisition cost for initial tests, but modifying it has recovery/development costs.

## Bench plan

- Record full device current at known supply voltage and radio battery state with PPK2 or suitable logging/current measurement equipment; verify instrument current limit and voltage compatibility before connecting.
- Report idle/listening vs TX current separately; include RF power and output-path efficiency.
- In a fixed conducted setup, compare joules per *attempted* byte, joules per *delivered* byte and receive availability.
- Repeat comparable tests with both Baofeng and custom Semtech devices.
