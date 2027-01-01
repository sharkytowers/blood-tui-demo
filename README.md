# Blood Widget Gallery

A small, interactive terminal widget gallery written in Blood (`0.0.28`) using the bundled `tui` and `terminal` packages. Designed to fit cleanly in an `80×24` terminal while scaling to larger viewports.

## What It Demonstrates

- **Animated spinners:** `tui.kit.spinner_glyph` (Braille and ASCII) alongside custom Orbit, Wave, and animated pulse scanner widgets.
- **Deliberate decorative details:** Six semantic themes (including Dark, Light, and a nocturnal **Blood Red** vampire theme with oxblood shadows, scarlet highlights, sparse candle-yellow accents, a bat emblem, and a pulsing heartbeat track), layered surfaces (`sunken`, `base`, `raised`, `overlay`, `selected`), selectable card borders (`Rounded`, `Double`, `Thick`, `Single`), a `LeftThick` accent callout panel, badges, dividers, and rich text spans.
- **Live progress widgets:** Dual sub-cell `v.progress` meters (Build Pipeline with live stage label + harmonic Signal Buffer) that respond to Pause/Play, Tempo, and Reset.
- **Keyboard dropdown (`Palette`):** Anchored focus-trapping `v.overlay` menu dropping directly below its trigger (within the left column so live widgets remain visible), supporting move (`↑`/`↓`, `j`/`k`, `Home`/`End`), live candidate preview, confirm (`Enter`/`Space`/click), and cancel (`Esc`/`Backspace`/backdrop click). While open, the bottom hints strip shows only active menu keys.
- **Distinct selector (`Border Frame`):** Horizontal segmented radio selector (`●Round ○Double ○Thick ○Single`) navigated with `←`/`→` (`h`/`l`), `Enter`, or click, visibly updating every card and popup border live.
- **Discoverable focus & clean exit:** Focused controls highlight their card border and display contextual instructions in the bottom Focus bar. Pressing `q` or `Ctrl+C` exits cleanly and restores terminal state.

## Requirements

- Local Blood `0.0.28` toolchain (`blood` on `PATH`)
- Interactive terminal (`80×24` minimum recommended)

## Run

```sh
blood run
```

Or build a standalone binary and run it directly:

```sh
blood build blood_tui_demo.main -o ./blood-tui-demo
./blood-tui-demo
```

## Controls

| Key | Action |
|---|---|
| `Tab` / `Shift+Tab` | Move focus across controls |
| `Enter` / `Space` | Activate focused control (open dropdown, cycle selector, press button, or confirm menu choice) |
| `↑` / `↓` (or `j` / `k`) | Move highlighted option while Palette dropdown is open |
| `Esc` | Cancel Palette dropdown without changing the active palette |
| `←` / `→` (or `h` / `l`) | Change selection on the focused Border or Tempo selector |
| `d` | Open Palette dropdown from anywhere |
| `b` | Cycle Border selector |
| `p` | Pause / resume animated spinners and live progress meters |
| `s` | Cycle animation tempo (`0.5x`, `1.0x`, `2.0x`) |
| `r` | Reset Build Pipeline progress meter to `0%` |
| `q` / `Ctrl+C` | Quit cleanly and restore terminal |

Mouse clicks and hover are also supported in terminals with SGR mouse reporting.

## Verification

```sh
blood check
blood test
blood build blood_tui_demo.main -o ./blood-tui-demo
```

Headless tests in [gallery_tests.blood](gallery_tests.blood) drive the app via `tui.TestApp` at `80×24` (Truecolor and Monochrome) and `104×30`, asserting zero `lint_layout`, `audit_frame`, and `audit_focus` issues across palettes, dropdown open/move/cancel/confirm, segmented border selection, spinner/progress animation, pause/tempo/reset, and clean quit.
