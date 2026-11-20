# Bias Controller

**Version 0.6.2** · [Repository](https://github.com/ImanAski/biased) · [Download installers](https://github.com/ImanAski/biased/releases)

Bias Controller is a desktop master application for the MCU-04 bias stage, built with **Tauri 2, Vue 3, TypeScript and Rust**. It owns the serial clock, starts every transaction with the MCU, renders live telemetry on configurable monitor cards, and exposes controls that are written on demand.

## Features

- **Master-driven serial link** — a two-byte status read goes out every 300 ms and the MCU answers with a telemetry frame. Writes happen only when you click **Send command** or **Calibrate**.
- **Binary wire protocol (`rs` by default)** — compact write and telemetry frames with configurable framing bytes, endianness, CRC and scaling.
- **TOML-driven UI** — monitor cards and controls are declared in `widgets.toml`; changing the layout needs no recompilation.
- **Packet Lab (editor builds)** — inspect inbound bytes, schedule raw outbound packets with live templates, and inject synthetic telemetry without hardware.
- **Configuration-locked customer builds** — export a standalone executable with the active configuration embedded and the engineering tools disabled.

## Quick start

```sh
bun install
bun run tauri dev
```

Production build: `bun run tauri build`. See [[Getting Started]] for prerequisites, config paths and connecting a serial port.

## Wiki contents

| Page | What it covers |
| --- | --- |
| [[Getting Started]] | Install, run, build, first launch, serial connection |
| [[Widget Layout]] | `widgets.toml` reference: monitors, controls, validation |
| [[Wire Protocol]] | RS and legacy framing, telemetry fields, protocol config |
| [[Packet Lab]] | Script syntax, encodings, templates, injection |
| [[Customer Builds]] | Locked export workflow and platform notes |
| [[Release Notes]] | Version history and changes |

## Documentation in the repository

- [README](https://github.com/ImanAski/biased/blob/master/README.md)
- [Widget layout reference](https://github.com/ImanAski/biased/blob/master/docs/widgets.md)
- [Packet Lab and wire packets](https://github.com/ImanAski/biased/blob/master/docs/packets.md)
