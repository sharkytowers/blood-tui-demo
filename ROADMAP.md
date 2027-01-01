# Blood Widget Gallery Roadmap

Interactive Blood TUI demos planned for this showcase (inspired by Batatui's interactive surface, drawing, color, and data examples, implemented purely in Blood using the bundled `tui` and `terminal` packages).

## Completed

- **3D Graphics Lab (`3`):** Full-screen interactive 3D showcase featuring an animated multicolored procedural mountain landscape, rotating wireframe cube, sphere, and torus views, an animated mathematical wave surface, and a spinning globe with illuminated continents and terminator across all 8 gallery themes.
- **Live System Monitor (`m`):** Read-only local Linux `/proc` system monitor with per-core CPU bars and history, `MemAvailable`-based memory and swap meters, deduplicated whole-disk and filtered network rate charts, and a scrollable, sortable live process table across all 8 themes.
- **Terminal Paint Studio (`a`):** Full-screen interactive art studio with interpolated mouse drag and fine keyboard drawing, Unicode cell and real `2×4` Braille sub-cell canvases, 8 theme-aware ink swatches, line/rectangle/ellipse shape previews, flood fill, bounded gesture Undo/Redo, persistent artwork across resize/`Esc`, and collision-safe printable ASCII export.

## Future Milestones

1. **Interactive Theme Designer:** Live RGB controls, previews, border styling, saving/loading, and Blood source export.
2. **Charts and Data Visualization:** Interactive plots, heat maps, and filterable tables (accounting for radar and oscilloscope instruments already covered by Signal Hunter).
3. **Screen Transitions and Effects:** Melting, plasma, fire, interactive water ripples, dissolving text, and CRT effects.
4. **Widget Inspector:** Live parameter editing, rendered widget previews, and corresponding Blood source output.
