# Evidence, sources and open claims

## Vocabulary

- **Verified locally:** reproduced on our own hardware with logged conditions.
- **Upstream documented:** explicitly described in code/docs by the Open-UV5R-Mini project; may be tested only on a particular device.
- **Third-party reported:** source reports result, but we have not reproduced it.
- **Calculated/estimated:** derived under named assumptions; not a measured result.
- **Hypothesis/unverified:** proposed capability or interpretation, pending tests.

**At creation, none of the RF or Codec2 performance claims in this folder have been verified on our radios.**

## Primary source documents (within this fork)

| Topic | Source |
| --- | --- |
| Development maturity | [ROADMAP](../docs/ROADMAP.md), [testing](../testing.md) |
| Full backup | [DUMP](../docs/DUMP.md) |
| Update mode | [UPDATE-MODE](../docs/UPDATE-MODE.md), [TESTING](../docs/TESTING.md) |
| User apps | [MAKE-APPS](../docs/MAKE-APPS.md), [app_api](../docs/app_api.h) |
| Bluetooth and NUS | [BLUETOOTH](../docs/BLUETOOTH.md) |
| RF controller | [RADIO](../docs/RADIO.md), [RE-NOTES](../docs/RE-NOTES.md) |
| Build tooling | [BUILDING](../docs/BUILDING.md), [AGENTS](../AGENTS.md) |

## External resources

- M17 Codec2 optimization: https://github.com/M17-Project/Codec2-mod
- Codec2 all modes for embedded use: https://github.com/meshtastic/codec2
- Codec2 original: https://github.com/drowe67/codec2
- M17 digital voice: https://m17project.org/
- Example ESP32 walkie-talkie: https://github.com/lspoplove/ESP32-Walkie-Talkie
- CHIRP issue re stock Encryption/FHSS naming: https://chirpmyradio.com/issues/12091
- BK4819-related firmware reference: https://github.com/egzumer/uv-k5-firmware-custom
- Semtech SX126x technical resources: https://www.semtech.com/products/wireless-rf/lora-connect/sx1262
- TI CC1101 datasheet: https://www.ti.com/lit/ds/symlink/cc1101.pdf

## Claims needing independent validation

| Claim | Current status | What would establish it? |
| --- | --- | --- |
| Radio variant HW1.7/NRF/V0.27 is an appropriate open-firmware target | Upstream describes NRF V0.27 tests; locally identified | Exact hardware boot and rescue trial after backup |
| Built-in FSK modem supports high sustained throughput | Hypothesis above documented experimental rates | Register study + conducted bit-error/packet-loss test |
| Stock 'Encryption/FHSS' changes RF carrier frequency | **Unverified** on UV-5R Mini | SDR/tinySA conducted capture with mode OFF/ON |
| Synthesizer tuning speed translates to very fast hopping | Hypothesis | Full radio switching/transient measurements |
| nRF52840 runs optimized Codec2 real time | Inferred from Cortex-M4F work; not locally measured | On-hardware cycle benchmark for each mode |
| JieLi AC695N can run Codec2 | Unverified | Target build + cycle/RAM profiling |
| BLE NUS can sustain packet/audio experiments | Upstream documents PC functionality | Host tests with loss, latency, throughput and power |
| App API exposes raw TX/RX modem FIFOs | Unverified | Header/code audit and tests |
| Baofeng supports clean 4FSK/M17 TX | Unverified | Baseband injection and conducted spectrum/deviation test |
| Field packet-loss map is representative of link quality | Proposed | Repeat runs, unbiased scheduled slots, geospatial statistics |

Previous conversational notes contained quick conclusions and estimates. This notebook deliberately keeps those as **research leads**, not certified facts.
