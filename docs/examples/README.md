# Example readings and manual watering records

> **Synthetic example data:** All values in this folder are fabricated for firmware and logger testing. They are not measured hardware output.

This folder gives the firmware and logger one shared dataset to test against, matching the timeline in [Try the sample readings](../wiki/Try-the-sample-readings.md).

## Files

- [`readings.csv`](readings.csv): Sensor readings with `timestamp_utc`, `plant_id`, `sensor_id`, `raw_value`, and `unit`. Records stay in raw units (`raw_count`); do not infer or store moisture percentages here.
- [`watering-events.csv`](watering-events.csv): Manual watering events kept separate from sensor readings, with `timestamp_utc`, `plant_id`, and `volume_ml` (blank when unknown).

## Field rules

| File | Field | Rule |
| --- | --- | --- |
| `readings.csv` | `timestamp_utc` | ISO 8601 UTC timestamp (`YYYY-MM-DDTHH:MM:SSZ`). |
| `readings.csv` | `plant_id` | Plant or pot identifier (for example, `pot-01`). |
| `readings.csv` | `sensor_id` | Probe identifier (for example, `probe-01`). |
| `readings.csv` | `raw_value` | Raw sensor number, or blank when missing. Never inferred as `%`. |
| `readings.csv` | `unit` | Explicit raw unit (for example, `raw_count`). |
| `watering-events.csv` | `timestamp_utc` | ISO 8601 UTC timestamp of the manual watering event. |
| `watering-events.csv` | `plant_id` | Plant or pot identifier. |
| `watering-events.csv` | `volume_ml` | Water volume in milliliters, or blank if unknown (never `0` for unknown). |

## Edge cases and expected outcomes

| Case | Example in files | Expected outcome |
| --- | --- | --- |
| **Valid zero** | `readings.csv` row at `2026-06-01T09:25:00Z` (`raw_value=0`) | Keep the `0` reading as a valid value; do not coerce it to missing. Verify whether the probe supports `0`. |
| **Missing value** | `readings.csv` row at `2026-06-01T09:20:00Z` (`raw_value` is blank) | Preserve the gap explicitly as missing/null; do not interpolate or replace with `0`. |
| **Malformed timestamp** | `readings.csv` row with `timestamp_utc=not-a-timestamp` | Reject or quarantine the record with a clear parse error; do not guess the timestamp or silently drop it. |
| **Duplicate reading** | Two `readings.csv` rows at `2026-06-01T09:10:00Z` for `pot-01` and `probe-01` (`1780` vs `1795`) | Flag the repeated `(timestamp_utc, plant_id, sensor_id)` key for review; do not silently overwrite or average conflicting values. |
| **Unknown watering volume** | `watering-events.csv` row at `2026-06-01T09:05:00Z` (`volume_ml` is blank) | Record the watering event with an unknown/null volume; do not store `0`. |
