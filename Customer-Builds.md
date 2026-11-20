# Customer Builds

A configuration-locked customer build is a standalone executable with the active `widgets.toml` embedded in a trailer. It gives a customer fixed layout and protocol settings without a separate source build.

## Exporting

1. Produce a **production** app first: `bun run tauri build`, then launch that build. Export is disabled in debug builds because they depend on the Vite dev server.
2. Make sure the active layout is the one you want to ship; it is validated before export, so a broken file cannot be shipped.
3. Open **Settings → Customer build** and press **Export customer build…**, then choose the destination file.

## What changes in a customer build

- The embedded layout is the only configuration; any `widgets.toml` on the customer's machine is ignored.
- **Reload**, **Open file…**, **Use app default** and **Save a copy…** are unavailable, and the app refuses to load another layout even if the command is called directly.
- The [[Packet Lab]] page and its packet commands (`send_packet`, `start_packet_sender`, `stop_packet_sender`, `get_packet_sender`, `inject_rx`) are unavailable.
- The side bar and Settings show **configuration locked**.
- Protocol settings from `[protocol]` are frozen into the build; see [[Wire Protocol]].

The export is a copy of the same executable with the layout appended, so the Packet Lab code still exists in the binary but is unreachable. If a build must physically omit that code, produce a separate binary from a source tree with the Packet Lab removed rather than using the export command.

## Platform notes

- The copy targets the **current operating system**, so build and export on each platform you intend to distribute.
- On Linux, either a plain binary or an AppImage can be used as the source.
- On macOS the export is the app's executable; place it in a `.app` bundle and sign that bundle before distribution.
- If releases are code-signed, re-sign the exported copy as well.

Release installers for each supported platform are attached to the [GitHub releases](https://github.com/ImanAski/biased/releases).
