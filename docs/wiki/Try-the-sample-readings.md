# Try the sample readings

Use these synthetic notes to interpret a log. No hardware or software is required. This is a worked example, not a measured result or a final file format.

## Read the timeline

A grower manually watered `pot-01` at **09:05 UTC**. The amount is unknown. The probe reports raw counts, not percentages.

| Time (UTC) | Plant | Sensor | Raw count | Observation |
| --- | --- | --- | ---: | --- |
| 2026-06-01 09:00 | pot-01 | probe-01 | 2410 | Before watering |
| 2026-06-01 09:10 | pot-01 | probe-01 | 1780 | Surface damp |
| 2026-06-01 09:20 | pot-01 | probe-01 | | Sample missing |
| 2026-06-01 09:30 | pot-01 | probe-01 | 1810 | Probe still in place |

Compare the first two readings. The count fell by **630** after watering. That tells you the direction of change in this example. It does not prove that every probe reads lower in wetter soil.

## Check your interpretation

- Expect three measured values, one missing sample and one separate watering event. An unknown volume is not zero.
- Keep the gap at 09:20 visible. A recorded zero is a different case: keep the value and check whether the sensor supports it.
- If the 09:10 record arrives twice, flag the repeated plant, sensor and time. Do not quietly average conflicting values.

For machine-readable CSV fixtures covering valid zero, missing value, malformed timestamp, and duplicate records, see [the shared example files](../examples/README.md).

[Help define the example format](https://github.com/AlexanderStephenThompson/smart-garden/issues/2) | [Field guide](Home.md)
