# Blood Widget Gallery

A small, interactive terminal widget gallery written in Blood (`0.0.28`) using the bundled `tui` and `terminal` packages. Designed to read cleanly at `80×24` and expand its procedural Effects Lab across columns and rows on larger terminals (`104×30`, `120×40+`).

## What It Demonstrates

- **Animated spinners:** `tui.kit.spinner_glyph` (Braille and ASCII) alongside custom Orbit, 14-frame bounce Wave, and animated pulse/heartbeat scanner widgets.
- **Eight semantic themes:** `Crimson Forge` (default), `Emerald Lab`, `Amber Signal`, `Cobalt Night`, `Ivory Studio`, `Aurora Ice` (polar teal, glacial cyan, cool mint), `Neon Dusk` (aubergine, electric orchid, hot pink, peach), and `Blood Red` (charcoal/oxblood vampire theme with scarlet highlights, sparse candle-yellow accents, bat emblem, and ECG heartbeat track) across Truecolor, 256-color, 16-color, and Monochrome terminals.
- **Live progress widgets:** Dual sub-cell `v.progress` meters (Build Pipeline + Signal Buffer) responding to Play/Pause, Tempo, and Reset.
- **Procedural Effects Lab (lower-right):** Three seeded, coherent animated effects — **Glyph Rain** (falling trails), **Starfield** (radiating parallax stars), and **Embers & Bursts** (rising sparks + periodic radial fireworks) — synced to Play/Pause and Tempo, varied per launch, and stable across redraws. Cycles via `e` at `80×24`, shows 2 simultaneous panes at medium widths, and displays all 3 live panes together on large terminals (`120×40+`).
- **Keyboard dropdown (`Palette`):** Anchored focus-trapping `v.overlay` dropping below its trigger within the left 38 columns (`↑`/`↓`, `Enter`, `Esc`, hover/click; `d` + `↑` + `Enter` jumps straight to `Blood Red`). Bottom hints show only active menu keys while open.
- **Distinct selector (`Border Frame`):** Horizontal segmented radio selector (`●Round ○Double ○Thick ○Single`) navigated with `←`/`→` (`h`/`l`), `Enter`, `b`, or click, updating every card and overlay border live.
- **Shard Run mini-game (`g` or ribbon badge):** Original full-screen side-scrolling asteroid mining flight with automatic aim-assisted plasma fire, WASD/Arrow steering, textured asteroids and crystal reef spires, forgiving 4-shield cooldowns, shaded ringed planet backdrop (or Blood Moon + bat-winged ship in `Blood Red`), and live mid-flight theme switching across all 8 palettes.

## Requirements

- Local Blood `0.0.28` toolchain (`blood` on `PATH`)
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
| `s` | Cycle animation tempo (`0.5x`, `1.0x`, `2.0x`) |
| `r` | Reset primary progress meter to `0%` |
| `q` / `Ctrl+C` | Quit cleanly and restore terminal |

### Shard Run Objective, Scoring & Controls

Reach `100%` Reef Clearance (`Reef` in the HUD) to clear the meteor reef while keeping at least one of your 4 shields intact (each hit absorbs one shield and grants a `1.8s` invulnerability shimmer). Your mining ship auto-fires rapid plasma bolts with a gentle aim cone (`±2.25` rows); steering to line up targets directly ahead triggers center-line streak bonuses (shown as gold `★+<total>` popups with the bonus included) and clears the reef faster.

- **Small Asteroid (1 HP):** `+100` pts
- **Crystal Spire (2 HP):** `+180` pts
- **Large Asteroid (3 HP):** `+250` pts
- **Aligned Direct Hit Bonus:** `+50` to `+200` extra pts (builds streak up to `×4`)

| Key | Action |
|---|---|
| `WASD` / `↑↓←→` | Steer mining ship (auto-fire stays active automatically) |
| `p` | Pause / resume flight |
| `t` | Cycle through all 8 gallery themes mid-flight |
| `r` | Retry / restart flight |
| `Esc` | Return to gallery (preserving gallery settings) |
| `q` / `Ctrl+C` | Quit cleanly and restore terminal |

Mouse clicks and hover are supported on buttons, dropdown items, border options, and the effects header.

## Verification

```sh
blood check
blood test
blood build blood_tui_demo.main -o ./blood-tui-demo
```

Headless tests in [gallery_tests.blood](gallery_tests.blood) drive the gallery via `tui.TestApp` at `80×24` (Truecolor & Monochrome), `104×30`, and `120×40`, asserting zero `lint_layout`, `audit_frame`, and `audit_focus` issues across all 8 themes, footer labels, dropdown navigation/cancel/confirm, border selection, spinners/progress, procedural effects (determinism, seeding, pause, motion, cycling, and resize), mouse clicks, and clean quit.
