# UI & Design System

> **Core Philosophy (Edward Tufte):** Design exists to help humans see, compare, and understand information faster and more deeply.<b>
> Maximize the data/ink ratio — strip away decorative clutter ("chartjunk") so data, hierarchy, and comparisons speak directly.

- **Design Language:** Crisp controls, flat and raised split by layer.
- **Colors:** Warm ink and one yellow (`--ink-50` to `--ink-900`; `#ffcc00` marks the single primary action on a screen).
- **Materials:** A layer has one material, and its controls take it.
- **Shapes & Spacing:** Concentric corners, a `4px` grid, and `1px` hairlines.
- **Motions:** Answer fast, play once, rest on the result.

## Execution Notes
- **Layers:** pages, sidebars, toolbars, and content cards stay flat;<b>
  only floating layers (popovers, menus, dialogs, toasts) and interactive controls are raised with a `1px` edge and tight shadow.
- **Controls & Data:** Default controls are `40px` tall (`48px` for large/hero primary actions, `32px` in dense tables).<b>
  Right-align currency, dates, and IDs with `tabular-nums`.
- **Icons:** Use Lucide icons (`16px`, `1.5` stroke), spaced `6px` from labels.
- **Timing:** Inputs respond within `100ms` (`0.97` press scale); popups enter in `160–240ms` and exit ~40% faster. No loops except spinners/skeletons.

## Initial Bootstrap (One-Time Only)
- **Starter Shell:** *Only when scaffolding a new frontend where no layout shell exists yet*,<b>
  base the initial header, footer, logo and typography on `docs/design/template/`.<b>
  Of course update the title, header brand and footer text with the projects name
  (if in doubt ask.)
  Once in place, treat the live codebase as the source of truth.
