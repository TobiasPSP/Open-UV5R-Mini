# Flashing, backups, brick risk and recovery

**Do not flash an experimental radio before having a tested and archived full backup.** Keep one or more untouched reference devices.

## Why this matters

The normal K1 programming-cable update path relies on firmware-provided update logic. An application that fails early may no longer expose update mode. The JieLi factory ROM recovery route is a separate path but currently entails opening and wiring the radio. Interrupted transfer does not imply a permanent brick, but successful reflash is not guaranteed.

Upstream documentation: [DUMP](../docs/DUMP.md), [UPDATE-MODE](../docs/UPDATE-MODE.md), [TESTING](../docs/TESTING.md), [BUILDING](../docs/BUILDING.md).

## Upstream documented rescue method

The [DUMP guide](../docs/DUMP.md) describes test pads **G/M/P** for USB D-/D+ and ground, and an ESP32 + resistors driving the boot entry sequence; it uses `jl-uboot-tool` to dump flash. It reports a full read and restore tested on an NRF V0.27 unit. Do not equate that with guaranteed compatibility on every HW 1.7 board.

- Internal flash: **1 MiB**, contains application and per-radio factory information.
- External SPI flash: documented as **2 MiB**, contains settings and calibration (and app-related storage).
- Backup **both** twice and compare cryptographic hashes; store originals off-device, with device identification and a backup manifest.
- Strictly identify the correct Windows physical disk for factory ROM-mode tools; selecting a different disk is dangerous.
- The USB-C socket used for charging should not be assumed to provide normal firmware flashing. The everyday route is a K1 two-pin programming cable; ROM rescue is a separate internal USB wiring procedure.
- Preserve RF calibration. Public firmware downloads cannot substitute for your own unit's factory data.

## Suggested allocation of at least five radios

Two untouched stock references; one first development unit; one prospective peer for digital tests; one untouched reserve. If more units exist, record board batches individually.

## Failure classification and response

| Symptom | First action | Escalation |
| --- | --- | --- |
| Serial update stalls before flash modification | Preserve serial log, power-cycle according to project guide, attempt documented retry | Do not blindly retry different variant packages |
| Boot fails but firmware update mode still starts | Reflash known compatible image / stock with preserved data | Validate baseline radio behavior |
| Update mode inaccessible | Stop, preserve evidence and use documented ROM recovery | Restore **same unit's** validated dumps |
| Radio boots with degraded RF behavior | Inspect factory calibration and compare to baseline | Restore own calibration if confirmed damaged |
| Repeated errors / unknown variant | Halt experiments | Open upstream issue with precise logs and variant |

## Go/no-go gate before first firmware experiment

- [ ] Model, stock firmware, HW revision and RF variant documented.
- [ ] Recoverable test radio chosen.
- [ ] Full dumps of internal and external flash obtained twice; hashes identical.
- [ ] Verified backup files stored in two places, clearly associated with one radio.
- [ ] Recovery tools and their safe command syntax understood.
- [ ] No on-air tests of nonvalidated transmitter code.
- [ ] Baseline stock RF and battery behavior logged.

Recovery is an **experimental procedure with real physical risk** (wiring, soldering, bad image selection). Follow upstream's current guide rather than treating this summary as a wiring manual.
