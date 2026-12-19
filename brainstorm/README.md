# UV-5R Mini — research and experiment notebook

> **Status:** brainstorming, not validated firmware or RF measurements. Created 2026-12-20 for the fork. **All documentation in this folder is independent from upstream and does not change stock/custom firmware.**

## Goals (in priority order)
1. Useful long-distance communications (preferably well beyond 1 km under suitable conditions).
2. Good, intelligible voice quality; digital data is also valuable independently.
3. Low hardware cost, leveraging several already-owned UV-5R Minis.
4. Understand energy consumption and preserve portable battery life.
5. Favor an external MCU programmed with familiar tools over repeated development for the proprietary JieLi core.
6. Build a reusable GNSS-referenced radio propagation benchmark on cycling routes.

## Reading map

| File | Question addressed |
| --- | --- |
| [PLATFORM.md](PLATFORM.md) | Which radio variant, hardware, software ecosystem and limitations? |
| [RECOVERY.md](RECOVERY.md) | How can we experiment without losing the stock radio? |
| [RF_MODEM.md](RF_MODEM.md) | Which RF, FSK, bandwidth, frequency agility and possible non-FSK paths? |
| [EXTERNAL_MCU.md](EXTERNAL_MCU.md) | How to expose the radio as a packet/RF peripheral? |
| [VOICE.md](VOICE.md) | Codec2, narrowband digital voice, hardware vs software coding? |
| [RANGE_TESTING.md](RANGE_TESTING.md) | How to benchmark rate, packet delivery, RSSI and terrain by bicycle? |
| [POWER_AND_COST.md](POWER_AND_COST.md) | Battery power and cost comparisons with custom radios? |
| [EVIDENCE.md](EVIDENCE.md) | Sources, status vocabulary, claims that need validation? |
| **[TODO.MD](TODO.MD)** | Prioritized actionable investigations and acceptance criteria. |

## Baseline inventory and constraints

- Existing radio: **Radio 100; hardware 1.7; stock firmware 0.27; startup ID `5RMINI NRF`**. There are roughly **5–10 units** available, not all independently identified.
- User is a German Class A amateur radio licensee; respect permitted bands, spectral limits, station identification, automatic transmissions, band plans and other operating requirements. Encryption was mentioned as a theoretical capability; **it is not a present implementation requirement**.
- Other available development platforms: nRF52840 (including TENSTAR nice!nano-compatible boards), ESP32-S3/P4 and SDR/test instruments. A separate Semtech sub-GHz path remains a valid comparison platform.
- No changes to the main firmware until recovery and baseline measurements are established.

## Strategy

**Phase 0 — wait for project maturity.** A firmware revisit is scheduled around mid-January 2027. Continue research without flashing.
**Phase 1 — establish reproducible backups and a stock baseline.**
**Phase 2 — implement/test a minimal host-driven FSK packet interface, first from a PC, then from an MCU.**
**Phase 3 — build synchronized GNSS packet coverage logging.**
**Phase 4 — test voice bitrates, audio/baseband access, alternative modulations and power optimizations as measured capability permits.**

## Evidence discipline

Do not turn concepts into specifications. Mark observations as **confirmed by upstream docs**, **reported**, **proposed**, or **not yet measured**. Record hardware variant, firmware commit, frequency, modulation settings, power, packet length and test conditions with every field result.

This is a **research notebook**, not an upstream claim of supported functionality.
