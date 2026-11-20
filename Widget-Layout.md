# Widget Layout

The overview page is driven by a single TOML file. **Monitors** are read-only cards fed by inbound telemetry; **controls** edit fields of the device state that is transmitted on demand. The file defines presentation and limits — it never changes the wire protocol (that lives in the `[protocol]` table; see [[Wire Protocol]]).

Full reference with copy-paste examples: [docs/widgets.md](https://github.com/ImanAski/biased/blob/master/docs/widgets.md).

## Minimal layout

```toml
title = "Bench setup"

[[monitors]]
id = "temp"
source = "temp"
label = "Temperature"
unit = "°C"
variant = "gauge"
range = { min = 0, max = 100 }
threshold = { low = 5, high = 75 }

[[controls]]
id = "dither_amp"
label = "Dither amplitude"
kind = "range"
target = "ditherAmp"
unit = "V"
range = { min = 0, max = 10, step = 0.01 }
presets = [0, 0.5, 1, 5]
sendOnChange = true
```

Keys are **camelCase** (`biasVoltage`, `ditherAmp`, `inputPower`) and enum values are **snake_case** (`sparkline`, `segmented`). Unknown keys are rejected. Monitor and control ids share one namespace and each target may be controlled only once.

## Monitors

| Key | Default | Notes |
| --- | --- | --- |
| `id` | required | Unique among monitors and controls |
| `source` | `id` | Telemetry field, see the sources table |
| `label` | `id` | Card title |
| `variant` | `bar` | `bar`, `gauge`, `sparkline`, `led`, `tile`, `meter` |
| `unit` | `""` | Display suffix |
| `digits` | `1` | Decimal places, 0–8 |
| `scale` | `1.0` | Display multiplier for inbound telemetry; finite and non-zero |
| `description` | `""` | Caption under the value |
| `history` | `60` | Samples kept by `sparkline`, 8–600 |
| `segments` | `20` | Cells drawn by `meter`, 5–40 |
| `range` | none | `{ min = …, max = … }`, finite `min < max` |
| `threshold` | none | `{ low = …, high = … }`, both optional, finite, `low < high` |

| `source` | Telemetry keys | Unit | Meaning |
| --- | --- | --- | --- |
| `theta0` | `theta0`, `theta` | ° | Measured Θ₀ angle |
| `temp` | `temp`, `temperature` | °C | Board temperature |
| `biasVoltage` | `vbias`, `bias` | V | Bias voltage |
| `inputPower` | `pin`, `input` | W | Input power |
| `outputPower` | `pout`, `output` | W | Output power |
| `biasCurrent` | `ibias`, `current` | A | Current through the bias stage |
| `supplyVoltage` | `vsupply`, `supply` | V | Supply rail |
| `phaseError` | `phase`, `perr` | ° | Residual phase error |
| `lockStatus` | `lock`, `locked` | 0/1 | Loop lock flag |

| `variant` | Rendering |
| --- | --- |
| `bar` | Value, horizontal fill bar and threshold ticks |
| `gauge` | 270° radial gauge with threshold ticks |
| `sparkline` | Rolling trend chart of the last `history` samples |
| `led` | ON/OFF lamp; ON when the value is ≥ 0.5 |
| `tile` | Compact numeric readout |
| `meter` | Segmented level meter with `segments` cells |

`scale` multiplies the inbound telemetry value before anything else, so `digits`, `range` and `threshold` are interpreted in the scaled display units. For example, a source already in volts with `scale = 1000` displays millivolts; use `range = { min = 0, max = 5000 }` to match. Scaling is presentation only — wire decoding, packet templates and other widgets reading the same source are unchanged. Keep `scale = 1.0` for an `led` monitor unless you intend to move its 0.5 ON/OFF threshold.

`range` supplies the scale for `bar`, `gauge` and `meter`, and a fixed Y axis for `sparkline`. Thresholds are strict: below `low` is `LOW`, above `high` is `HIGH`, exactly on a limit is nominal. Alerts turn the card amber; they never change transmitted data.

## Controls

| Key | Default | Notes |
| --- | --- | --- |
| `id` | required | Unique among monitors and controls |
| `label` | `id` | Widget title |
| `kind` | required | `toggle`, `segmented`, `select`, `range`, `stepper`, `knob` |
| `target` | required | Device state field |
| `unit` | `""` | Display suffix |
| `description` | `""` | Caption under the title |
| `options` | `[]` | `select` only; at least one option |
| `range` | none | Required for `range`, `stepper`, `knob`: `{ min, max, step }` |
| `presets` | `[]` | Optional quick-set buttons, at most 8 |
| `sendOnChange` | `false` | Send the command snapshot whenever this control changes |

| `target` | Type | Suitable kinds |
| --- | --- | --- |
| `biasEnabled` | boolean | `toggle`, `segmented` |
| `biasPoint` | `QUAD+`, `QUAD-`, `MAX`, `NULL` | `select` |
| `ditherAmp` | number | `range`, `stepper`, `knob` |
| `ditherFreq` | number (Hz) | `range`, `stepper`, `knob` |
| `mode` | integer 0–255 | `select`, `range`, `stepper`, `knob` |
| `gain` | number | `range`, `stepper`, `knob` |
| `offset` | number | `range`, `stepper`, `knob` |

| `kind` | UI |
| --- | --- |
| `toggle` | Header switch |
| `segmented` | Two large OFF / ON buttons |
| `select` | Grid of option buttons |
| `range` | Slider plus numeric input |
| `stepper` | − / + buttons plus numeric input |
| `knob` | Rotary knob (drag, arrow keys, Home/End) plus presets |

`biasPoint` options are restricted to `QUAD+`, `QUAD-`, `MAX`, `NULL`; `mode` options must be integer strings from 0 to 255. Numeric ranges need finite `min < max` and `step > 0`; presets must lie inside the range.

Controls update the in-memory command snapshot only. Click **Send command** to transmit it as a write frame; see [[Wire Protocol]]. With `sendOnChange = true`, a control sends the **full** snapshot automatically whenever its value changes — the pending edits are flushed first, rapid slider/knob edits are coalesced into one frame, and no-op changes send nothing. Default `false`.

## Validation and troubleshooting

Every problem is reported and the layout is applied only when the list is empty:

- ids must be non-empty and unique across monitors **and** controls;
- a control target can be used only once;
- kind/target combinations must match the tables above;
- unknown keys at any level are rejected;
- `digits` 0–8, `history` 8–600, `segments` 5–40.
- `scale` must be a finite, non-zero number (default `1.0`).

Common issues:

- **"Unknown field"** — check spelling and camelCase.
- **"Target … is already controlled"** — remove the duplicate widget.
- **My edit does nothing** — you are editing the wrong file; use the path shown in Settings and press **Reload**.
- **Monitor shows `—`** — no telemetry yet; connect the MCU or inject a `TLM` line in Packet Lab.
- **Bar/gauge/meter has no fill** — add a `range`.
- **Control changes do not reach the MCU** — expected; click **Send command**.
