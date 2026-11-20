# Wire Protocol

The app is the **master** and starts every transaction; the MCU is the **slave**. All serial traffic is owned by the Rust backend (`src-tauri/src/lib.rs` and `src-tauri/src/protocol.rs`).

## Packet paths

| Direction | Producer | Timing | Payload (`rs` driver) |
| --- | --- | --- | --- |
| TX | Master clock | every 300 ms | `77 23` status read |
| TX | Send command | one shot | `71 …` write (command snapshot) |
| TX | Calibrate | one shot | `71 …` write (calibration flag) |
| TX | Packet Lab | manual or scheduled | template-expanded payload |
| RX | Serial reader | after every read | `77 … 23` data frame or `71 23` write ACK |
| RX | Packet Lab Inject | manual | synthetic chunk + telemetry |

## RS driver (default)

```text
master -> slave  read:  77 23
master -> slave  write: 71 <8 x uint16> <txFooter>
slave -> master  ack:   71 23
slave -> master  data:  77 <9 x uint16> 23
```

The write body is:

```text
amp · freq · biasPoint · ditherOn · calibrationRequest · rst0 · rst1 · rst2
```

The data body is:

```text
biasVoltage · inputPower · outputPower · temperature · calibrationDone
· rsv0 · rsv1 · rsv2 · rsv3
```

The 300 ms tick sends only the status read; the MCU's data frame feeds the monitor cards. **Send command** and **Calibrate** share the write layout, distinguished by the `calibrationRequest` flag. The MCU acknowledges writes with `71 23`; ACKs are consumed without producing telemetry. `encode_rs_status_read` and `encode_rs_slave` build the outbound frames, and `decode_rs_master` consumes both response shapes.

## Protocol configuration

Framing and scaling are set under `[protocol]` in `widgets.toml`:

| Key | Meaning |
| --- | --- |
| `driver` | `rs` (master-driven binary, default) or `legacy` |
| `tickMs` | Master clock period, 10–60000 ms (default 300) |
| `periodicSend` | Send the status read on every tick |
| `rxSync` | Header for status reads and received telemetry (`0x77`) |
| `txHeader` | Header for write frames and their ACK (`0x71`) |
| `rxFooter` | Footer for status reads, telemetry and ACKs (`0x23`) |
| `txFooter` | Footer for transmitted write frames |
| `endianness` | `little` or `big` for the uint16 fields |
| `crc` | `none`, `crc16_modbus`, `crc16_ibm`, `crc16_ccitt_false` |
| `ditherAmpScale`, `ditherFreqScale`, `telemetryScale` | UI value ↔ wire value scaling |

These values are editable in editor builds and frozen in a configuration-locked customer build. See [[Customer Builds]].

## Legacy driver

With `driver = "legacy"`, the master sends text (ASCII) frames in editable builds using the text wire format:

```text
QUERY seq=41\n
STATE seq=42 bias=1 bp=QUAD+ amp=0.500 freq=1000.0 mode=0 gain=1.000 offset=0.000\n
CAL seq=43\n
```

`QUERY` is the periodic poll, `STATE` the on-demand command snapshot and `CAL` the calibration command. Binary mode emits compact placeholder frames. `seq` is a wrapping `u32` counter owned by the backend.

## Inbound telemetry

In the legacy text path, the reader buffers lines and parses telemetry records:

```text
TLM seq=12 theta0=12.3 temp=24.5 vbias=3.3 pin=1.2 pout=0.8 ibias=0.4 vsupply=12.1 phase=1.5 lock=1\n
```

Accepted keys are listed in [[Widget Layout]]. Unknown keys are ignored. Partial lines are buffered up to 8 KiB, then dropped.

Packet Lab schedules are template-expanded and written independently of the master tick; they are never merged or re-framed with master traffic. See [[Packet Lab]].
