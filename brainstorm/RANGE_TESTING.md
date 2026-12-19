# GNSS-referenced mobile RF benchmark (bicycle)

## Aim

Build a fixed **base station** and a mobile station with GNSS on a bicycle. Transmit deterministic numbered packets in scheduled time slots and map **successful AND missing** transmissions to position, terrain and modem settings. Our goal is not only 'maximum range' but **usable payload bitrate vs location, packet delivery ratio and energy per delivered bit**.

## System

```text
BASE: radio + known antenna/height + accurate UTC/GNSS/1PPS
      RX log: slot, packet ID, CRC, RSSI, SNR if exposed, frequency, mode, noise
      optional scheduled reply in separate timeslot

MOBILE: radio + GNSS/1PPS + host MCU logger + optional SD
        GNSS position, speed, altitude, fix quality
        TX log: planned vs actual TX, power/mode, airtime and host error
        data merged later using UTC/slot and unique packet IDs
```

## Unsuccessful reception is first-class data

Receiver creates a record for **every expected slot**, even if no valid packet is seen. Categories:
- **VALID**: CRC-correct packet; record reported RSSI and metadata.
- **CRC_FAIL**: packet detected but unusable; record error and available signal measurements.
- **NO_DETECT**: no decodable preamble/sync or data.
- **TX_NOT_SENT**: inferred from independent mobile log; must not count as propagation failure.
- **NOT_LISTENING / CLOCK_INVALID**: radio busy, wrong mode, or lost synchronization; exclude from link statistics, keep in raw log.

No reception is **not** proof of a particular RSSI; do not invent RSSI for loss points. Base cannot know mobile GNSS position from a lost packet; *after the ride*, correlate with the independent mobile GNSS log. Link symmetry requires independent uplink/downlink measurements.

## Synchronization and schedule

- GNSS 1PPS to hardware timers at both stations makes schedules independent of radio reception.
- Base + mobile need a common slot index derived from UTC. Define timebase, leap-second handling, startup alignment and loss-of-PPS behavior.
- NMEA timestamp arrival alone lacks deterministic timing; 1PPS preferred.
- TX within slots with a settling/guard interval and enough spacing to avoid collisions. Log actual TX start/end times where instrumentable.
- At 20 km/h, bicycle travels **5.56 m/s**. One packet's geotag corresponds to its actual transmit time, ideally midpoint, not only the start of a multi-mode burst.
- For a 32-byte on-air packet (256 bits), nominal airtime is ~569 ms at 450 bps, 213 ms at 1200, 107 ms at 2400, 53 ms at 4800, 27 ms at 9600. These assume **all 256 transmitted bits** and ignore extra preamble, ramp-up, inter-frame gaps, FEC and symbol overhead. Current UV-5R Mini support above 1200 bps is **unverified**.

## Fair comparison across bitrates

**Do not infer packet delivery ratio from one packet per bitrate.** Test each mode repeatedly and vary ordering to minimize temporal/spatial bias:
- A-B-C-D → D-C-B-A order across successive bursts, or randomized balanced Latin-square scheduling.
- Keep transmit power, antenna, frequency, payload, CRC policy, receiver path and base antenna height fixed. If mode requires differing RF bandwidth/deviation/FEC, treat the configuration as a **mode**, not solely a 'bitrate' effect.
- Store individual packet positions/times; later bin geographically (e.g. 10–50 m segments) with counts and confidence intervals.
- At ~430 MHz, half-wavelength is ~0.35 m; at 144 MHz ~1.04 m. A 5 m moving burst is **not** the same RF point due to fast fading and moving geometry.
- Fixed-size payloads yield different airtime; include separate experiments for **equal information**, **equal airtime**, or **equal energy**, and state which comparison is performed.
- Characterize receiver thresholds in conducted tests before attributing field dropouts to propagation.

## Packet schema (draft only)

```text
version | experiment_id | slot_id | sequence | mode_id
tx_power_id | frequency_id | payload_length | payload_pattern
CRC/receiver validation
```

The GNSS coordinate may be logged locally rather than transmitted; a minimal on-air packet avoids overhead. Packet pattern should be known and allow BER estimates when raw bits are recoverable. Record raw packets when possible.

## Analysis products

1. Map of all expected slots colored by valid/failed outcome.
2. Highest reliable **useful bitrate** along route with observation count/confidence.
3. Packet delivery ratio vs distance, frequency, antenna and mode.
4. RSSI distribution *conditional on reception* and CRC/fail/undetected rates.
5. Terrain profile, elevation, obstruction / Fresnel clearance, optional OSM building/vegetation overlays.
6. Energy per successful delivered bit: entire transmitter and receiver energy, including idle/listening and retries where measured.
7. Repeatable comparison with alternate radios (CC1101, SX1262, LR20xx) using a **radio driver interface** and unchanged logger.

## Data layout proposal

```text
measurements/YYYY-MM-DD_experiment-id/
  manifest.json         # radio/firmware, antenna, height, freq, units, clock
  mobile_tx.csv
  mobile_gnss.csv
  base_rx.csv
  base_clock.csv
  notes.md
  derived/route.geojson
  derived/per_mode_summary.csv
```

Keep raw results immutable. A route map must not be used to infer specific signal strengths at a failed slot.
