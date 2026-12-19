# Digital speech — Codec2, audio and realistic prerequisites

## Objective

Combine long-distance communication, intelligible/good voice quality and cheap hardware. Audio hardware target roughly **€2–5 beyond MCU and RF**; specialty AMBE/CMX vocoders are outside that budget. Prioritize a software codec on already-available silicon; a dedicated co-processor remains possible if needed.

## Audio interface options

- `ES8311 + NS4150B`: I²C-configured ADC/DAC + analog Class-D speaker amplifier; I²S PCM audio interface. **ES8311 does not perform low-bitrate speech compression.**
- Separate I²S microphone and MAX98357A amplifier are a valid alternate.
- The Baofeng already has an analog microphone/speaker path; determine whether the JieLi firmware can deliver compressed frames or appropriate raw audio to/from an external host.
- A generic baseband path may bypass voice-specific filtering. If not, modulation quality may be unacceptable.

## Codec comparison

| Codec/mode | Typical voice bitrate | Main question |
| --- | ---: | --- |
| Codec2 3200 | 3,200 bps | Quality and CPU baseline |
| Codec2 1600 | 1,600 bps | Range/quality tradeoff |
| Codec2 700C | 700 bps | Minimum intelligible range mode; codebook/performance cost |
| Codec2 450 | 450 bps | Very low bitrate, potential intelligibility limits |
| Opus | ~6–12 kbps for reasonable narrowband speech | Higher quality, demands faster radio |
| LPCNet / FARGAN / neural codecs | Research-dependent | Compute/memory feasibility not established |
| AMBE/CMX hardware vocoders | proprietary, often 2.4 kbps class | Price and lock-in conflict with goals |

## Nordic compute feasibility

The nRF52840 is a Cortex-M4F at 64 MHz, 256 KiB RAM and 1 MiB flash. Optimized Codec2 3200 on Cortex-M4F is **promising in principle**. Past analysis of M17 Codec2-mod STM32F411 100 MHz timing suggested roughly 6–11 ms for a 20 ms Codec2-3200 frame when scaled to 64 MHz; this is **a clock-scaled estimate, not a measured Nordic result**.

Resources:
- https://github.com/M17-Project/Codec2-mod
- https://github.com/meshtastic/codec2
- https://github.com/drowe67/codec2
- https://freedv.org/

The Meshtastic Codec2 library advertises support for nRF52840, but this is **not proof** that all modes meet a deadline with Zephyr, I²S, encryption, power management and radio driver active. Benchmark individual encoders and decoders on actual boards.

## Live voice vs store-and-forward

- Live half-duplex Codec2: bitrate + packet overhead + FEC + framing must fit the RF link continuously. Firmware buffers and latency constraints matter.
- Recorded voice message: much slower RF link possible; send voice as compressed file with retransmissions/FEC, then play after completion. Useful fallback for extreme range.
- For real-time speech over the current 450/1200-baud UV-5R Mini modem experiments, overhead makes most speech modes **not demonstrated or infeasible without higher modem rates or alternative modulation**.

## Codec benchmark gate

- [ ] Frame-by-frame encoder/decoder execution time on actual nRF52840 (DWT cycles); average, p99 and max.
- [ ] CPU headroom with I²S + SPI + interrupt load.
- [ ] Peak RAM and stack use; no dynamic allocation/leaks during continuous codec loop.
- [ ] Record and compare decoded WAV quality for speech/noise/silence.
- [ ] Measure active energy using PPK2.
- [ ] Repeat for Codec2 1600/700C/450 where relevant.
- [ ] Investigate voice capability on JieLi AC695N separately, not by analogy to Cortex-M4 results.

No voice codec has yet been implemented or measured on our specific radios in this research.
