# TODO — prioritized research backlog

**Scope:** UV-5R Mini NRF HW1.7 V0.27, experimental data/voice modem and GNSS bicycle coverage. **Do not edit other files or firmware as part of this backlog.** No encryption development currently planned.

Legend: `P0` prerequisite / safety; `P1` foundational research; `P2` prototype; `P3` extension. Items are intentionally not marked complete unless tested on our hardware.

## P0 — Before any flash or transmission experiment

- [ ] **Inventory all radios.** Record Radio ID, FW version, HW revision, startup platform, RF chip identity where accessible, known differences and reference radio assignment.
- [ ] **Read current upstream safety/roadmap/issue status** and pin upstream commit before development. Revisit around **2027-01-17**; record new release notes, field success/failure, app API maturity.
- [ ] **Select one sacrificial development radio**, retain at least two unchanged references.
- [ ] **Establish factory ROM recovery** following upstream `docs/DUMP.md`; acquire correct safe test leads and isolate battery/USB power correctly.
- [ ] **Dump both internal and external flash twice per test radio**, compare SHA-256, store copies off device, record per-unit manifest. Never interchange calibration data between units.
- [ ] **Verify controlled reflash/restore path** before replacing stock firmware. Do not deliberately damage calibration or boot path.
- [ ] **Prepare conducted RF test bench:** suitable TX dummy load, rated attenuators, SDR/tinySA RF protection, calibrated known attenuation and RF safety.
- [ ] **Confirm applicable German amateur band constraints** (frequency, bandwidth, identification, remote/automatic operation and interference prevention) before field data transmissions.

## P1 — Read-only research and foundational benchmarking

- [ ] **Inspect actual BK4819/FD6818B modem registers and current firmware code** for FSK modulation, deviation, RX bandwidth, data rate, sync, FIFO sizes and CRC events. Record exact code links/commit.
- [ ] **Verify chip variant** per radio using safe read-only method.
- [ ] **Audit user-app API** for `set frequency`, RX/TX scheduling, modem FIFO access, RSSI, CRC, status/interrupt; distinguish app-callable APIs from private firmware core.
- [ ] **Check the K1 UART and BLE NUS interfaces**, their actual rates, event framing, host-accessible commands and interference with radio update mode.
- [ ] **Characterize stock menu 'Encryption/FHSS'**: spectral OFF/ON comparison in an attenuated conducted setup; capture frequency and time. Publish result for exact hardware/firmware.
- [ ] **Record stock baseline**: frequency accuracy, conducted TX power, harmonics, RX sensitivity (if instruments permit), current in OFF/RX/TX and Bluetooth/standby state.
- [ ] **Benchmark Codec2 3200/1600/700C/450 on nRF52840** using actual cycle counters, memory measurements and WAV quality before choosing voice mode.
- [ ] **Investigate JieLi compute and raw audio path** only after documenting nRF results.

## P2 — Small functional prototypes

- [ ] **Design protocol v0 for external host.** Versioned framed commands, packet metadata, CRC, timeout, TX watchdog and error reporting.
- [ ] **PC-based external control:** reproduce tune/receive/status over K1 or BLE without added firmware patches if possible.
- [ ] **FSK loopback between two radios** on conducted/coupled RF setup with test packets, packet counter, known bit sequence and CRC statistics.
- [ ] **Determine maximum sustainable *verified* modem bitrate.** Test 450/1200 first; only add higher modes after datasheet and register evidence. Record occupied bandwidth/deviation and PER vs input level.
- [ ] **Measure frequency-switch time and transient TX behavior** separately from synthesizer spec; decide whether hopping is feasible and useful.
- [ ] **Port host interface from PC to nRF52840** with power state management; compare BLE vs wired latency, reliability and consumption.
- [ ] **Prototype base GNSS 1PPS and mobile GNSS 1PPS logger** with UTC slot assignment and unique sequence IDs.
- [ ] **Test missing-packet logging** with deliberately omitted transmissions, CRC-corrupted or attenuated signals, and loss of clock synchronization.
- [ ] **Implement configurable balanced bitrate test sequence**, including reversed/randomized mode order and consistent per-packet position timestamps.
- [ ] **Define machine-readable manifest and raw CSV schema**, produce route GeoJSON and first synthetic validation plots.

## P3 — Field and advanced experiments

- [ ] **Conduct short legal bicycle-route trial** with baseline mode, safe power, known fixed antenna and base GNSS.
- [ ] **Map packet delivery ratio and failures**, including TX_NOT_SENT and NOT_LISTENING categories, by spatial bin and mode.
- [ ] **Compare data rate versus reliability**, with adequate repetitions and confidence intervals. Separate RF modem physical rate from useful application throughput.
- [ ] **Compare 2 m vs 70 cm** with documented antennas, height, environment, equivalent power and geography.
- [ ] **Overlay elevation, buildings and vegetation** (DEM/DSM/OSM); investigate terrain obstruction and Fresnel clearance rather than attributing every loss to range.
- [ ] **Measure energy per delivered bit** and power states for Baofeng; benchmark CC1101, SX1262 and future LoRa chip on equivalent routes.
- [ ] **Prototype store-and-forward compressed voice**, if radio bitrate cannot sustain real-time Codec2.
- [ ] **Investigate external baseband path / 4FSK / M17** with measurements of TX filtering, deviation and spectral purity before on-air operation.
- [ ] **Investigate duty-cycled receive** and connection establishment tradeoffs only after baseline continuous listening is characterized.
- [ ] **Publish reproducible methods and test data**, without claiming advertised range or undocumented modem capability as measured facts.

## Definition of done for the first useful milestone

A complete, recoverable stock baseline and two controlled radios can exchange a sequence of FSK packets; for each test the repository contains settings, transmit and receive logs, packet delivery/CRC results and current/energy measurements. A missing packet is identified from a scheduled slot **without inventing RSSI**. No field trials are required to complete this milestone.

## Critical unknowns (do not assume away)

1. Does firmware expose low-level RF data events reliably through apps or only the core?
2. Which FSK symbol rates can the **actual production radio** transmit/receive with acceptable BER?
3. Is the old firmware's 'Encryption/FHSS' a real hopping mode on this variant?
4. Is a host link robust enough for real-time streaming with predictable latency?
5. Does any clean high-speed raw baseband TX path exist?
6. What is the actual standby/listen power budget?
7. Can a 64-MHz nRF52840 continuously encode/decode every desired Codec2 mode with sufficient headroom?

These unknowns are the motivations for experiments, not blockers to documentation.
