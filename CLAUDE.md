# mario-clock-rs

`no_std` ESP32-S3 clock with Mario animations on a 64×64 HUB75 panel (Embassy, esp-hal, esp-hub75), with a PCF8563 RTC. `. ~/export-esp.sh && cargo run --release`. QEMU instructions are in the README.

- **Core split**: core 0 runs WiFi, NTP and app logic. Core 1 runs the HUB75 DMA task (high priority) and rendering (lower priority) on separate interrupt-priority executors. Two framebuffers are ping-ponged between them through Embassy `Signal`s.
- Time comes from the RTC. WiFi stays connected (auto-reconnect), and NTP re-syncs once a day to bound drift.
- **Stack budget**: tasks have fixed stacks (display task: 8 KB). Anything bigger than a few hundred bytes (sprite buffers, framebuffers) is built in place in static storage (`StaticCell`), never returned by value.
- `esp-radio` is pinned exactly (`=1.0.0-rc.0`): its pre-1.0 API changes between betas, so bump it deliberately.
- `src/engine/` is the reusable tile/object engine. `src/mario/` is the clock face and its assets.
- No `unwrap()` outside initialization: propagate errors or log them.
