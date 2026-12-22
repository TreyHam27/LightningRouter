# LightningRouter

Tethers a Mac to an iPhone's mobile data over USB by relaying WireGuard (UDP) through the phone. Three independent Cargo crates with separate lockfiles (`frame/`, the root crate linked into the iPhone app, and `relay/` on the Mac) plus an Xcode project. Serverless mode is specified in `docs/specs/serverless-spec.md`.

## Commands

```sh
make test       # every crate's tests, on the host, no device needed
make targets    # once: add the five rustup targets
make            # build LightningRouterRS.xcframework
cd relay && cargo run --release
```

Compile-check the Swift without signing (keep `SYMROOT`/`OBJROOT` outside the repo, because `build/` is the Makefile's staging directory):

```sh
xcodebuild -project LightningRouter.xcodeproj -target LightningRouter -sdk iphonesimulator SYMROOT=<tmp> OBJROOT=<tmp> CODE_SIGNING_ALLOWED=NO build
```

## Gotchas

- Xcode has no script phase for the Rust code: run `make` after every change to `src/` or `frame/`, or it links the old xcframework. An FFI signature change also needs its call site in `LightningRouter/Tunnel.swift`.
- Signing overrides go in the gitignored `LightningRouter/Signing.xcconfig`; `Build.xcconfig` holds upstream's IDs.
- The repo is not rustfmt-clean, so don't run `cargo fmt` over untouched files. Clippy is warning-free in all three crates.
- The root crate's tests are unit tests inside `src/lib.rs`: use plain `#[test]` around `proxy_stop`, which blocks on the runtime.
- `FrameReader::next` and `FrameWriter::send` are not cancel-safe. Keep each in its own loop; a `select!` branch that reads or writes a frame directly desynchronises the stream.
- At most 32 usbmuxd connects run at once (`USBMUXD_CONNECTS`); a larger burst overflows macOS usbmuxd's accept queue. Devices are listed on every attempt because a replugged one gets a new ID.
- `LR_DEVICE_ADDR=host:port` bypasses usbmuxd for flow mode only.
- `BackgroundService` tracks `isRunning` itself because the audio strategy's own flag is false for a moment after `start()`.
- `relay/src/system/setup.rs` and `stub.rs` must stay free of `crate::` items: `examples/system_spike.rs` includes them by `#[path]`.
- `system/stack.rs` needs a multi-thread runtime, while `main.rs` is `current_thread`. ipstack 1.0.1 loses a reply sent after the client's FIN, never wakes a parked shutdown (`Closing` re-polls every 20 ms), and calls `block_in_place` when a TCP stream drops.
