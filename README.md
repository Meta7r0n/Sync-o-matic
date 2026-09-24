# Boombox Battle — Sync or Sink

A static, single-page DJ rhythm battle prototype. The playable build is `index.html` plus four character cutouts in `assets/`. Serve the repository root with any static server; GitHub Pages project paths work because asset links start with `./assets/`.

## Play

Choose one of four DJs, a boombox, an FX cartridge, a performance channel, one of four tracks, and a CPU level. Use **D F J K** or the four touch pads to hit notes; use **Space** or **DROP** when the meter is full. Device Sync on the setup screen saves a per-device timing adjustment.

The chosen bass, synth, or turntable channel follows the chart: a correct hit opens it and a confirmed miss cuts it until the next hit. Drums and harmony continue underneath. CPU scoring and chart patterns are deterministic per track.

## Files and maintenance

- `index.html` contains the bundled React application and CSS. The original unbundled project source is not present in this repository; changes to gameplay code currently require editing the bundle carefully and checking its syntax. Recovering the source project and build configuration is the next useful maintenance step before adding major features.
- `assets/*-clean.webp` are transparent character cutouts. The older cutouts had visual banding in their alpha layers; these filenames also avoid stale browser image caches.
- The game requires a user interaction before Web Audio starts. The browser's audio output clock drives visuals and hit judgment; Device Sync adjusts the offset for the current device.

## Quick checks after an edit

1. Open the root page on desktop and a narrow phone screen; confirm all four character portraits load without rectangular artifacts.
2. Start each track with each channel at least once; confirm a missed note cuts only the selected channel and a valid hit restores it.
3. At a narrow width, confirm all four pads and note lanes align and the purple lane is visible.
4. Try a rematch and return to title, then reload to check the saved Device Sync value.
