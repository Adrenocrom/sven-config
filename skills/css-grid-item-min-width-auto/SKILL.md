---
name: css_grid_item_min_width_auto
description: 'CSS overflow gotcha: grid/flex items default to min-width:auto (min-content floor), so a long select option or unbroken string forces the item wider than its container and spills past overflow:visible boxes like dialogs; fix with min-width:0 on the grid item plus overflow-wrap:anywhere for text.'
tags:
- css
- grid
- flexbox
- overflow
- min-width
- dialog
- select
created_at: '2026-11-10T13:47:10.589968219+01:00'
---

# Grid/flex children refuse to shrink: `min-width: auto` overflow

## The mechanism

Grid **and** flex items default to `min-width: auto` (flex) / an automatic minimum
size (grid), which resolves to their **min-content size** — the widest content
they could contain. An item therefore never shrinks below its content, even when
the container is narrower. If the container has `overflow: visible` (default for
`<dialog>`, cards, etc.), the content **spills past the container's border**
instead of being clipped or wrapped.

The flexbox sibling of the well-known `min-height: 0` gotcha (see
`css_app_shell_layout`): same automatic-minimum rule, horizontal axis.

## Classic triggers

- **`<select>` with long `<option>`s** — a select's min-content width is its
  *longest option*, typically a long absolute path in a workdir/project
  dropdown. This is the sneakiest one: the closed select looks small, but its
  intrinsic width is huge.
- Long unbroken strings (URLs, paths, hashes) in headings/labels.
- `white-space: nowrap` children inside a flex row.

## The fix

```css
/* let grid items shrink below their content */
form > * { min-width: 0; }

/* let text break instead of forcing width */
h2 { overflow-wrap: anywhere; }
```

- `min-width: 0` on the **grid item** (the row), not just somewhere in the
  chain — the automatic minimum applies per grid item.
- An explicit `min-width: 130px` on the *flex children inside* the row does
  **not** help: it is a floor, not a cap — it cannot lower the item's
  min-content contribution, so the row's min-content stays at the select's
  longest-option width.
- A select that shrinks just clips its closed label — the open dropdown still
  shows full option text, so nothing is lost.
- For flex containers the equivalent is `min-width: 0` on the flex item (or
  `overflow: hidden` on it, which also zeroes the automatic minimum).

## Real example (orga-rs dashboard, task #15)

`src/dashboard.html`: the add/edit task `<dialog>` is `width: min(560px, …)` and
its `<form>` is `display: grid`. The `.row` holding the workdir `<select>` had
`min-width: auto`, so the row was forced to the width of the longest configured
workdir path (95 chars ≈ 720px) inside a 518px content box → ~190px spilled
past the dialog's right edge. `form > * { min-width: 0 }` fixed it; the row now
wraps (`flex-wrap: wrap`) and the select clips its label. Also added
`overflow-wrap: anywhere` to the stream dialog's `h2` (it carries the agent
name) — same family of bug for text.

## Checklist when a box overflows horizontally

1. Find the overflowing child; ask "what is its min-content width?"
2. For a select: the longest `<option>`. For text: the longest unbreakable run.
3. Put `min-width: 0` on the grid/flex item that must shrink.
4. Put `overflow-wrap: anywhere` on text that must break.
5. Contained scroll areas (`overflow-x/y: auto`) hide this bug — check
   `overflow: visible` boxes (dialogs!) separately.
