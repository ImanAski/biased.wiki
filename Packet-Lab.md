# Packet Lab

The Packet Lab is an **editor-only** page. It is hidden and unreachable in a configuration-locked customer build (see [[Customer Builds]]). It has two halves: an inbound stream inspector and an outbound packet script with a scheduler.

## Inbound stream

Every chunk received from the serial port is mirrored with a timestamp, inter-packet delta, length and hex/ASCII preview. You can filter by hex, ASCII, sequence or time, pause capture, and follow the tail. Clicking a chunk opens a full 16-byte hex dump plus a read-only structure panel:

| Row | Meaning |
| --- | --- |
| `kind` | `empty`, `text` (≥ 85 % printable), `binary` (≤ 30 %) or `mixed` |
| `framing` | Trailing line ending: `LF`, `CRLF`, `CR` or `none` |
| `printable` | Share of printable ASCII or tab/CR/LF bytes |
| `lines` | Complete text lines, or 0 for binary chunks |
| `command` | First token, typically `QUERY`, `STATE`, `CAL` or `TLM` |
| `fields` | Every `key=value` token, such as `temp=24.5` |

Injected chunks are marked `SIM`.

## Packet script

One packet per line, sent in top-to-bottom order:

```text
# Comments start with # or //.
Ping => PING\n
TLM sample => TLM seq=1 theta0=12.3 temp=24.5 vbias=3.3 pin=1.2 pout=0.8\n
Cal => [hex] 01 02 A0 FF
Note => [raw] C:\logs\raw.txt
Live => STATE seq={seq} bp={biasPoint} temp={temp:.2|0.0}\n
```

A label before `=>` is optional; without one the packet is labelled `packet N`. Encodings:

- **`text`** (default) — UTF-8 with escapes `\n`, `\r`, `\t`, `\0`, `\\`, `\xNN`. Unknown escapes are preserved literally.
- **`hex`** — whitespace, commas, underscores, colons, dashes and `0x` prefixes are ignored, e.g. `01 02 A0 FF` or `0x01,0x02,0xA0,0xFF`.
- **`raw`** — UTF-8 text with no escape processing; backslashes are literal. Useful for paths and Windows command lines.

Invalid lines are reported with their line number and are never sent. A decoded payload must be non-empty and at most 8 KiB. The interval must be 10–60000 ms (default 300 ms) and the optional send limit is 0 (continuous) to 10,000,000.

The script is stored in `localStorage` under `bias-controller.packet-lab`; older JSON packet arrays are migrated on first load.

## Templates

After expansion, payloads can embed live state and telemetry with `{name}` placeholders. Expansion happens on **every** send, including each frame of a schedule.

| Form | Meaning |
| --- | --- |
| `{name}` | Default formatting |
| `{name:.2}` | Float with two decimals (0–12) |
| `{name:04}` | Integer zero-padded to four characters (0–32) |
| `{name\|fallback}` | Text used when no telemetry sample exists yet |
| `{{`, `}}` | Literal braces |

Available names:

- **Counters:** `seq`, `sent`, `index`, `now`/`time`, `label`
- **State:** `biasEnabled`/`bias`, `biasPoint`/`bp`, `ditherAmp`/`amp`, `ditherFreq`/`freq`, `mode`, `gain`, `offset`
- **Telemetry:** `theta0`/`theta`, `temp`/`temperature`, `biasVoltage`/`vbias`, `inputPower`/`pin`, `outputPower`/`pout`, `biasCurrent`/`ibias`/`current`, `supplyVoltage`/`vsupply`/`supply`, `phaseError`/`phase`/`perr`, `lockStatus`/`lock`

Names can be qualified as `{state.biasPoint}` or `{telemetry.temp}`. Unqualified names resolve state first, then telemetry. Booleans render as `1`/`0`. Unknown names stop the schedule with an error; templated hex is validated after expansion.

## Scheduling and injection

The schedule lives in the Rust backend, so timing continues while you navigate to another page. A running schedule keeps its packet definitions but re-expands templates on every send; stop and start to change them. Connect a serial port before starting a schedule. **Inject** feeds a parsed packet through the inbound path without hardware, which is useful for driving the monitor cards during UI testing.

Backend commands: `send_packet`, `start_packet_sender`, `stop_packet_sender`, `get_packet_sender`, `inject_rx`.
Events: `serial://rx`, `serial://packet`, `serial://sender`, `serial://status`, `telemetry://state`.

Full details: [docs/packets.md](https://github.com/ImanAski/biased/blob/master/docs/packets.md).
