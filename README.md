![Animated Blood TUI demo with border styles, progress bars, a spinner and a live chart](blood-tui-demo.gif)

# Blood Widget Gallery

A small, interactive terminal widget gallery written in Blood (`0.0.28`) using the bundled `tui` and `terminal` packages. Designed to read cleanly at `80×24` and expand its procedural Effects Lab across columns and rows on larger terminals (`104×30`, `120×40+`).

## What It Demonstrates

- **Animated spinners:** `tui.kit.spinner_glyph` (Braille and ASCII) alongside custom Orbit, 14-frame bounce Wave, and animated pulse/heartbeat scanner widgets.
- **Eight semantic themes:** `Crimson Forge` (default), `Emerald Lab`, `Amber Signal`, `Cobalt Night`, `Ivory Studio`, `Aurora Ice` (polar teal, glacial cyan, cool mint), `Neon Dusk` (aubergine, electric orchid, hot pink, peach), and `Blood Red` (charcoal/oxblood vampire theme with scarlet highlights, sparse candle-yellow accents, bat emblem, and ECG heartbeat track) across Truecolor, 256-color, 16-color, and Monochrome terminals.
- **Live progress widgets:** Dual sub-cell `v.progress` meters (Build Pipeline + Signal Buffer) responding to Play/Pause, Tempo, and Reset.
- **Procedural Effects Lab (lower-right):** Three seeded, coherent animated effects — **Glyph Rain** (falling trails), **Starfield** (radiating parallax stars), and **Embers & Bursts** (rising sparks + periodic radial fireworks) — synced to Play/Pause and Tempo, varied per launch, and stable across redraws. Cycles via `e` at `80×24`, shows 2 simultaneous panes at medium widths, and displays all 3 live panes together on large terminals (`120×40+`).
- **Keyboard dropdown (`Palette`):** Anchored focus-trapping `v.overlay` dropping below its trigger within the left 38 columns (`↑`/`↓`, `Enter`, `Esc`, hover/click; `d` + `↑` + `Enter` jumps straight to `Blood Red`). Bottom hints show only active menu keys while open.
- **Distinct selector (`Border Frame`):** Horizontal segmented radio selector (`●Round ○Double ○Thick ○Single`) navigated with `←`/`→` (`h`/`l`), `Enter`, `b`, or click, updating every card and overlay border live.
- **Shard Run mini-game (`g` or ribbon badge):** Original full-screen 360° space arena shooter with absolute-direction WASD/Arrow steering (`W/↑` north, `A/←` west, `S/↓` south, `D/→` east), curved momentum flight with fading engine trails, smooth 32-heading shortest-arc nose rotation, edge wraparound, continuous straight forward auto-fire including through turns, converging asteroids, tumbling debris, and alien ships preceded by ~1s pulsing arrival portals, an exact 10s Space Nuke (`NUKE READY`) shockwave, forgiving 4-shield cooldowns, Blood Flight vampire bat-ship styling, and live mid-flight theme switching across all 8 palettes.
- **Signal Hunter radio telescope (`f` or ribbon badge):** Purely local, silent full-screen radio observatory console with a live scrolling spectrum waterfall (frequency scale, highlighted passband, drifting interference, vivid beacon carriers), continuous Braille sub-pixel oscilloscope over a faint graticule, aspect-correct circular rotating azimuth radar with fading sweep and pulsing linked returns, gradual message descrambling decoder, timestamped rolling intercept log, and 8 theme-specific observatories & handcrafted fictional transmissions (including Arctic research in `Aurora Ice`, neon city surveillance in `Neon Dusk`, and paranormal signals in `Blood Red`).
- **3D Graphics Lab (`3` or ribbon badge):** Full-screen interactive 3D showcase built purely in Blood with perspective projection, depth handling, aspect correction, half-block pixel shading, and high-resolution Braille wireframes across 6 scenes: **Mountains** (animated multicolored procedural alpine heightfield with lit/shadowed facets, snowy ridges, glints, and atmospheric horizon), **Cube**, **Sphere**, **Torus**, **Wave Surface**, and **Globe** (spinning Earth with illuminated continents, twilight terminator, and night-side lights). Supports all 8 themes + Monochrome and scales to fill large terminals.
- **Live System Monitor (`m` or ribbon badge):** Read-only local Linux `/proc` system monitor refreshing ~1s only while active, featuring aggregate & per-core CPU bars/history (with `c` core-page cycling for 24+ cores and simultaneous 24-core view at `120×40+`), `MemAvailable`-based memory & swap meters (including no-swap detection), deduplicated whole-disk read/write and filtered network RX/TX rate sparklines, and a scrollable, sortable live process table (`CPU`, `RAM`, `PID`, `NAME`) using short `comm` names only.
- **Terminal Paint Studio (`a` or ribbon badge):** Full-screen interactive canvas supporting smooth mouse click/drag freehand drawing (with interpolation across skipped cells and right-click erasing), fine keyboard drawing, both **Unicode cell** (`█ ▓ ▒ ░ ● ✦ ◆ ╬`) and real **2×4 Braille sub-cell** dot modes, 8 theme-aware ink swatches, fine/broad brush sizes, **Line / Rectangle / Ellipse** shapes with live non-destructive drag preview, flood fill, bounded gesture-level **Undo / Redo** (up to 48 gestures; new edits clear redo), persistent artwork across `Esc` and terminal resizing, and collision-safe printable **ASCII export**.

See [ROADMAP.md](ROADMAP.md) for upcoming planned milestones.

## Requirements

- Local [Blood](https://github.com/anomalyco/blood) `0.0.28` toolchain (`blood` on `PATH`)
- Interactive terminal (`80×24` minimum; `120×40+` shows all 3 procedural effects simultaneously)

## Run

```sh
blood run
```

Or build and run the standalone binary directly:

```sh
blood build blood_tui_demo.main -o ./blood-tui-demo
./blood-tui-demo
```

## Controls

| Key | Action |
|---|---|
| `Tab` / `Shift+Tab` | Move focus across controls |
| `Enter` / `Space` | Activate focused control or confirm dropdown choice |
| `↑` / `↓` (or `j` / `k`) | Move highlight while Palette dropdown is open |
| `Esc` | Cancel Palette dropdown without changing palette |
| `←` / `→` (or `h` / `l`) | Change selection on focused Border or Tempo selector |
| `d` | Open Palette dropdown (`d` + `↑` + `Enter` picks Blood Red) |
| `b` | Cycle Border selector |
| `p` | Play / pause spinners, progress meters, and procedural effects |
| `e` | Cycle / rotate Effects Lab spotlight |
| `g` | Launch **Shard Run** full-screen flight (or click the ribbon badge) |
| `f` | Launch **Signal Hunter** full-screen radio telescope (or click the ribbon badge) |
| `3` | Launch **3D Graphics Lab** full-screen 3D showcase (or click the ribbon badge) |
| `m` | Launch **Live System Monitor** full-screen `/proc` monitor (or click the ribbon badge) |
| `a` | Launch **Terminal Paint Studio** full-screen art canvas (or click the ribbon badge) |
| `s` | Cycle animation tempo (`0.5x`, `1.0x`, `2.0x`) |
| `r` | Reset primary progress meter to `0%` |
| `q` / `Ctrl+C` | Quit cleanly and restore terminal |

### Shard Run Objective, Scoring & Controls

Reach `100%` Arena Clearance (`Reef` in the HUD) while keeping at least one of your 4 shields intact (each hit absorbs one shield and grants a `1.8s` invulnerability shimmer). You start near center in a wraparound 360° arena and steer with absolute screen directions (`W`/`↑` north, `A`/`←` west, `S`/`↓` south, `D`/`→` east): tapping or holding a direction accelerates with fluid momentum (preserving lateral velocity around curves for smooth circling arcs like `W → D → S → A` and gentle coasting to rest) while the ship's nose smoothly rotates via the shortest arc across 32 headings and continuously auto-fires fast plasma bolts straight ahead, including through turns. Every asteroid, debris cluster, and alien ship first telegraphs with a pulsing warning portal at its arrival point for ~1s (harmless while warning) before materializing and converging from varied directions.

A visible **Nuke** charge meter starts empty and fills to `NUKE READY` at exactly 10 seconds of active play (freezing on pause, undersize, or end). Pressing `Space` when ready triggers a themed expanding shockwave that destroys all live obstacles (including multi-hit rocks and alien ships), cancels all pending arrival portals, resets the meter to empty, and grants brief breathing room. Pressing `Space` early does nothing.

- **Small Asteroid (1 HP):** `+100` pts
- **Tumbling Debris (1 HP):** `+130` pts
- **Alien Ship (2 HP, pursues player):** `+220` pts
- **Large Asteroid (3 HP):** `+250` pts

| Key | Action |
|---|---|
| `W` / `↑`, `A` / `←`, `S` / `↓`, `D` / `→` | Fly north / west / south / east with curved momentum & smooth 360° circling (auto-fire always ON) |
| `Space` | Detonate Space Nuke when `NUKE READY` (clears all threats & pending portals) |
| `p` | Pause / resume flight |
| `t` | Cycle through all 8 gallery themes mid-flight |
| `r` | Retry / restart flight |
| `Esc` | Return to gallery (preserving gallery settings) |
| `q` / `Ctrl+C` | Quit cleanly and restore terminal |

### Signal Hunter Controls & Reception

Scan `140.00–148.00 MHz` to locate and decode all 5 fictional radio beacons per hunt (purely simulated locally and silent). You start just `0.30 MHz` left of the first beacon so a bright peak is immediately visible on the waterfall and radar. Narrowing bandwidth (`↓`) rejects adjacent static/RFI and sharpens the Braille oscilloscope; holding a clean carrier gradually descrambles the station's themed transmission and logs each lock once.

| Key | Action |
|---|---|
| `←` / `→` (or `A` / `D`) | Tune receiver frequency (`±0.10 MHz`) |
| `↑` / `↓` (or `W` / `S`) | Widen / narrow receiver bandwidth (`±0.20` to `±1.20 MHz`) |
| `Space` | Seek next undiscovered peak (or cycle logged stations once all 5 found) |
| `p` | Play / pause waterfall, oscilloscope, radar sweep, and lock progress |
| `t` | Cycle through all 8 themed observatories & transmissions live |
| `r` | Start a fresh seeded hunt (`0/5`) |
| `Esc` | Return to gallery (preserving gallery settings) |
| `q` / `Ctrl+C` | Quit cleanly and restore terminal |

### 3D Graphics Lab Controls & Scenes

Explore 6 real-time 3D scenes (**1** Mountains, **2** Cube, **3** Sphere, **4** Torus, **5** Wave Surface, **6** Globe) with interactive camera yaw, pitch, and bounded zoom. Pausing (`p`) freezes scene animation while still letting you orbit, tilt, zoom, and switch scenes.

| Key | Action |
|---|---|
| `1`–`6` | Jump directly to a scene (`Mountains`, `Cube`, `Sphere`, `Torus`, `Wave Surface`, `Globe`) |
| `[` / `]` (or `N` / `n` / `Tab`) | Previous / next scene |
| `←` / `→` (or `A` / `D`) | Orbit camera yaw (`0°–359°`) |
| `↑` / `↓` (or `W` / `S`) | Tilt camera pitch (`-75°` to `+75°`) |
| `+` / `-` (or `=` / `_`) | Zoom in / out (`0.5x–2.2x`) |
| `p` | Play / pause scene animation (camera & scene switching remain active) |
| `t` | Cycle through all 8 gallery themes live |
| `r` | Reset current scene camera & animation |
| `Esc` | Return to gallery (preserving gallery settings) |
| `q` / `Ctrl+C` | Quit cleanly and restore terminal |

### Live System Monitor Controls, Sources & Caveats

Reads local Linux host telemetry directly via read-only `/proc` files at a ~1s cadence only while in Monitor mode (zero elevated privileges, no external commands or shell pipelines, no process control, and no synthetic live values when unavailable):

- **CPU (`/proc/stat`):** Aggregate history sparkline and per-core utilization computed from `busy/total` tick deltas (excluding double-counted guest fields). On `80×24` terminals with many cores, press `c` to page across all cores (`12/page`); at `120×40+`, up to 24 cores display simultaneously.
- **Memory & Swap (`/proc/meminfo`):** Memory usage uses `MemTotal - MemAvailable` (falling back to `Free+Buffers+Cached` if `MemAvailable` is absent). Swap handles `SwapTotal = 0` cleanly (`No swap configured`).
- **Disk I/O (`/proc/diskstats` + `/sys/block`):** Aggregates whole physical block devices only (e.g. `sda`, excluding partitions like `sda1`–`sda3` and virtual `loop`/`ram`/`dm` devices to avoid double-counting) at 512 bytes/sector over exact elapsed time.
- **Network I/O (`/proc/net/dev`):** Always excludes loopback (`lo`) and excludes virtual container bridges/veths (`veth*`, `br-*`, `docker*`, etc.) when host NICs exist (falling back to all non-`lo` interfaces otherwise); active scope is shown in the I/O panel.
- **Processes (`/proc/<pid>/stat`):** Displays PID, sanitized short `comm` name only (never reads `cmdline` or environment), state, Irix-mode CPU% (with `starttime` PID-reuse guard), and resident memory (`RSS`). Rate fields display `--` / `warming` on the first sample until the first 1s delta completes. Standard Linux `CLK_TCK = 100 Hz` and `4096 B` (`4 KiB`) page size are assumed for `/proc/<pid>/stat` tick and RSS conversions.

| Key | Action |
|---|---|
| `↑` / `↓` (or `j` / `k`), `PgUp` / `PgDn`, `Home` / `End` | Scroll process table selection |
| `s` (or `1`–`4`) | Cycle or select sort column (`1` CPU, `2` RAM, `3` PID, `4` NAME) |
| `o` | Toggle ascending / descending sort order |
| `c` | Page through per-core CPU bars (on narrow terminals or >24 cores) |
| `p` | Freeze / resume 1s sampling (scrolling, sorting, and theme cycling remain active) |
| `t` | Cycle through all 8 gallery themes live |
| `Esc` | Return to gallery (preserving gallery settings) |
| `q` / `Ctrl+C` | Quit cleanly and restore terminal |

### Terminal Paint Studio Controls, Export & Limitations

Draw with mouse click/drag (left-drag draws with the active tool; right-drag erases) or keyboard cursor controls. Artwork persists in memory across `Esc`/re-entry and terminal resizing (bounded up to `240×240` cells; shrinking never discards off-screen art).

- **Modes (`b`):** **Unicode** paints colored Unicode cell glyphs (`█ ▓ ▒ ░ ● ✦ ◆ ╬`); **Braille** rasterizes real `2×4` sub-cell dot bitmasks (`U+2800..U+28FF`) for smooth high-resolution freehand curves, diagonal lines, rectangles, and ellipses (arrow keys step by individual Braille dots for fine detail).
- **Undo / Redo (`u`/`Ctrl+Z`, `y`/`Ctrl+Y`):** Applies to one complete gesture (an entire drag stroke, committed shape, fill, or clear), bounded to 48 gestures; any new edit invalidates the redo branch.
- **ASCII Export (`x` or click Export):** Writes only the artwork as printable ASCII (`0x20–0x7E` + LF newlines, zero ANSI escapes, UI borders, grid dots, or cursor) mapping both Unicode brushes and Braille dot masks meaningfully. Uses atomic exclusive creation (`blood-paint-001.txt` .. `blood-paint-999.txt` in the current working directory) and never overwrites existing files.

| Key | Action |
|---|---|
| Left click / drag | Freehand brush/eraser stroke, flood fill, or live shape preview (commit on release) |
| Right click / drag | Quick freehand eraser |
| `←` / `→` / `↑` / `↓` | Move cursor (by cell in Unicode mode, by individual `2×4` dot in Braille mode) |
| `Space` | Stamp point, fill, or set shape anchor / commit shape |
| `Enter` | Toggle continuous pen-down keyboard drawing (lifts and commits gesture on second press) |
| `1`–`6` (or `d`/`e`/`l`/`r`/`o`/`f`) | Select tool: `1` Brush, `2` Eraser, `3` Line, `4` Rect, `5` Ellipse, `6` Fill |
| `b` | Toggle **Unicode** / **Braille 2×4** mode |
| `c` / `C` | Cycle forward / backward through 8 theme-aware ink swatches (or click swatches) |
| `g` | Cycle Unicode brush glyph (`█ ▓ ▒ ░ ● ✦ ◆ ╬`) |
| `[` / `]` | Toggle `1×` Fine / `2×` Broad brush size |
| `u` / `Ctrl+Z`, `y` / `Ctrl+Y` | Undo / redo whole gesture (bounded 48-step stack) |
| `x` | Export artwork to collision-safe printable ASCII file (`blood-paint-NNN.txt`) |
| `k` | Clear canvas (undoable) |
| `Backspace` | Cancel active keyboard shape preview |
| `t` | Cycle through all 8 gallery themes live |
| `Esc` | Return to gallery (preserving artwork & gallery settings) |
| `q` / `Ctrl+C` | Quit cleanly and restore terminal |

Mouse clicks and hover are supported on buttons, dropdown items, border options, effects header, and ribbon launchers.

## Verification

```sh
blood check
blood test
blood build blood_tui_demo.main -o ./blood-tui-demo
```

The 24-test headless suite in [gallery_tests.blood](gallery_tests.blood) drives the application via `tui.TestApp` across `80×24` (Truecolor & Monochrome), `104×30`, `120×40`, and undersized resize notices, asserting zero `lint_layout`, `audit_frame`, and `audit_focus` issues and clean quit across every demo: **Widget Gallery & Effects Lab** (all 8 themes, footer labels, dropdown navigation/cancel/confirm, border selection, spinners/progress, procedural effects, mouse clicks, and resize), **Shard Run**, **Signal Hunter**, **3D Graphics Lab**, **Live System Monitor**, and **Terminal Paint Studio** (Unicode & 2×4 Braille drawing, shapes, flood fill, gesture undo/redo, and collision-safe ASCII export).

[![Written in Blood](written-in-blood.svg)](https://github.com/anomalyco/blood)
