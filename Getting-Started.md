# Getting Started

## Prerequisites

- **Bun** (frontend package manager and scripts)
- **Rust** stable toolchain (the Tauri backend)
- Tauri 2 platform prerequisites for your OS: WebView2 on Windows, WebKit2GTK and the listed system libraries on Linux, Xcode / command-line tools on macOS.

## Install and run

```sh
bun install
bun run tauri dev
```

The dev build uses the Vite dev server on `http://localhost:1420`. A production build is required for customer-build export:

```sh
bun run tauri build
```

Installers are written under `src-tauri/target/release/bundle/`.

## First launch

On first launch the app copies the bundled [`widgets.toml`](https://github.com/ImanAski/biased/blob/master/src-tauri/widgets.toml) into its config directory:

| OS | Path |
| --- | --- |
| Windows | `%APPDATA%\com.iman.tauri-biased\widgets.toml` |
| macOS | `~/Library/Application Support/com.iman.tauri-biased/widgets.toml` |
| Linux | `~/.config/com.iman.tauri-biased/widgets.toml` |

Upgrades do **not** overwrite an existing file. In **Settings → Layout** you can **Reload** the active file, **Open file…** another TOML, **Use app default**, or **Save a copy…**. Parse and validation errors are shown in the UI and the last good layout stays active until the file is fixed.

## Connect to the MCU

1. Open **Settings** and choose the serial port, baud rate and link defaults.
2. Connect the port. The Rust master tick starts a transaction every 300 ms: a `77 23` status read, answered by a telemetry frame that feeds the monitor cards.
3. Adjust controls on the overview page. They update the pending command snapshot; click **Send command** to transmit it, or **Calibrate** to send the calibration flag.

## Try it without hardware

In an editor build, open **Packet Lab → Inject** to feed a synthetic telemetry line through the same inbound path as real serial data:

```text
TLM seq=1 theta0=12.3 temp=24.5 vbias=3.3 pin=1.2 pout=0.8 ibias=0.4 vsupply=12.1 phase=1.5 lock=1\n
```

This drives the Packet Lab stream and the monitor cards without a connected MCU. See [[Packet Lab]] for the script and template syntax.

## Development checks

```sh
bun run build          # TypeScript typecheck + Vite production build
cd src-tauri && cargo test
```

## Where the code lives

| Path | Purpose |
| --- | --- |
| `src/pages/main.vue` | Overview page with TOML-driven monitor cards and controls |
| `src/pages/packets.vue` | Packet Lab (editor builds only) |
| `src/pages/settings.vue` | Layout files, serial/link defaults, customer export |
| `src/lib/widgets.ts` | TOML config types, loading and control binding |
| `src/lib/packets.ts` | RX buffer, packet script parser, scheduler state |
| `src-tauri/src/lib.rs` | Serial manager, master tick, reader, commands and events |
| `src-tauri/src/protocol.rs` | Wire encoding/decoding and telemetry parsing |
| `src-tauri/src/config.rs` | TOML schema and validation |
| `src-tauri/src/locking.rs` | Embedded config for locked customer builds |
| `src-tauri/src/template.rs` | Packet placeholder expansion |

See also [[Widget Layout]], [[Wire Protocol]] and [[Customer Builds]].
