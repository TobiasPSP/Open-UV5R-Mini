# RF modem: FSK, frequency agility and possible extensions

## Working premise

Use UV-5R Mini as an inexpensive, high-power VHF/UHF RF platform. An FSK **packet** modem is a lower-risk first project than live digital voice. The built-in modem is not equivalent to a fully general software-defined radio.

## Known / hypothetical rates

- Upstream exploratory firmware discussions include **450 and 1,200 baud** modem configurations; verify on the specific firmware and actual hardware whether these are implemented and usable.
- **2,400, 4,800 and 9,600 bps** are **research targets**, not established UV-5R Mini data modes.
- Rate, symbol rate, raw bit rate, useful payload throughput, occupied bandwidth and coding rate must be reported separately.
- At low data rates, preamble, framing, CRC, pauses and packet retries often dominate airtime.
- Use standard transparent framed packets with sequence number, TX timestamp/slot, mode ID, optional GNSS snapshot, payload and CRC. Authentication or encryption **not required** for current HAM research.

## Parameter sweep

| Variable | Measurement |
| --- | --- |
| FSK symbol rate | Decode success / throughput / airtime |
| Frequency deviation | Occupied spectrum, receiver tolerance |
| RX filter bandwidth | Sensitivity, adjacent-channel rejection |
| Preamble and sync | Detection reliability and false positives |
| Packet size | Packet loss, latency and reassembly |
| Coding/FEC | Net payload vs error probability |
| TX power | Path loss, energy per delivered bit |
| RF frequency | 2 m vs 70 cm propagation, spectral quality |
| Frequency tuning | Synthesizer settling and actual entire-radio transient |
| Modem chip variant | BK4819 vs FD6818B differences |

## Frequency hopping / stock 'Encryption' option

The stock **Encryption** menu is also labeled **FHSS** in some PC software or CHIRP contexts. **No confirmed measurement for our exact NRF V0.27/HW1.7 radio demonstrates actual hopping.** Other Baofeng models have reports of unrelated frequency offsets or selective signaling; these cannot establish the Mini's behavior.

A fast synthesizer does not prove a fast *complete RF/PA/modem hop*. Measure RX reconfiguration, PA settling, emissions, sync and packet lock in a conducted test setup. Frequency hopping, if feasible, can improve robustness against interference/fading, but is not a free increase in receiver sensitivity or link budget.

Instrumentation: tinySA max-hold can reveal occupied frequencies but a swept analyzer can miss short hops. A wide-enough SDR I/Q capture with suitable FFT windows can recover time-frequency behavior *within its instantaneous bandwidth*. If hops extend outside it, use appropriate multi-band/swept or repeated captures.

## Beyond hardware FSK

Potential experiments, **not demonstrated TX support on the Mini**:
- Audio-frequency shift keying through conventional analog FM paths.
- More flexible FSK, GMSK, multitone waveforms with external audio/baseband generation.
- Direct discriminator/baseband access for 4FSK/C4FM-type signals, requiring correct TX injection and RX tap points.
- Existing standards for comparison: APRS/AX.25 packet, M17 (Codec2 + 4FSK), NXDN, P25, etc. Their existence does **not** mean the radio can generate their specified clean RF signals.

For experimental analog/baseband modes, check AC coupling, pre-emphasis/de-emphasis, limiter, filters and deviation, especially transmitter spectral purity. A receive-only documented modification does not establish a safe/transmittable baseband path.

## RF comparisons

| Platform | Benefits | Tradeoffs |
| --- | --- | --- |
| UV-5R Mini | Existing several-watt-class radio, complete PA/filters, battery, antenna | Limited documented modem choices; uncertain receiver power/tuning and custom-mode quality |
| CC1101 | Very cheap programmable FSK | Modest TX power and comparatively high RX current |
| SX1262 | FSK + LoRa, sensitivity, lower continuous RX current | Separate PA/antenna/battery hardware |
| LR20xx | Newer Semtech alternatives worth tracking | Price and software/module maturity to verify |

The legally usable frequency/power/duty and modulation arrangement must be evaluated for the particular experiment. German Class A license does not remove band, identification or interference obligations.
