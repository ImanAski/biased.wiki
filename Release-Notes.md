# Release Notes

Installers for every release are attached on the [GitHub releases page](https://github.com/ImanAski/biased/releases).

## v0.6.2

- Added `sendOnChange` to `[[controls]]` in `widgets.toml`: when `true`, changing that control transmits the full command snapshot immediately, using the same path as **Send command** (default `false`). Pending edits are flushed before sending, rapid slider/knob edits are coalesced into one frame, and no-op changes send nothing.

## v0.6.1

- Added a per-monitor `scale` field in `widgets.toml`: a finite, non-zero multiplier applied to inbound telemetry for display (default `1.0`). It affects only that widget's value, digits, range and threshold; wire decoding, packet templates and other widgets reading the same source are unchanged.

## v0.6.0

- Switched the default `rs` driver to master-driven binary transactions: a 2-byte status read (`77 23`) on every tick, `71`-header write frames for **Send command** and **Calibrate**, a `71 23` write ACK, and `77 … 23` telemetry data frames.
- Made framing bytes, endianness, CRC and telemetry scaling configurable under `[protocol]` in `widgets.toml`, with `rxFooter` added to the schema and defaults aligned to the MCU wire behavior.
- Updated `README.md`, `docs/packets.md` and the bundled `widgets.toml`; synchronized the in-app version strings to v0.6.0.
- Ignored local presentation notes in the repository.

## v0.5.0

- RSProtocol-aligned binary protocol and configurable wire settings.

## v0.4.0

- Query/command master flow, editor wire format and updates.

## v0.3.0

- Widget variants, Packet Lab fixes and widget documentation.

## v0.2.0

- Configuration-locked customer builds.

## v0.1.0

- Initial Tauri application with TOML-driven widgets and serial telemetry.

See [[Wire Protocol]] for the current framing and [[Customer Builds]] for the locked-export workflow.
