# Changelog

All notable changes to Terminal. This file is the engineering record; the
[README](README.md) is the user-facing description.

## 2.3.1

h1 to h3 were indented 26px in Live Preview and source mode. 2.3.0 kept the
fold arrow inside the heading's clip box with a -26px start margin and 26px
of start padding, but Obsidian sets `.cm-content > * { margin: 0 !important }`,
so in the editor the margin was dropped and only the padding applied. The
clip box is now `overflow-clip-margin: content-box 26px` with 26px of end
padding: nothing moves on the start side, the arrow stays visible, and the
rule still ends at the column edge. Checked in headless Chrome against
Obsidian 1.15.1's own `app.css`; heading and body text start at the same x in
both views.

## 2.3.0

Fixes:

- **Callout colours.** The `--callout-*` type variables held HSL triplets
  (`220, 100%, 74%`). Obsidian consumes them as `color: var(--callout-color)`
  and `color-mix(in oklch, var(--callout-color) ...)`, so they were invalid
  and every callout rendered as the same grey box with a neutral title. They
  are full colours from the ANSI set now. `minAppVersion` is 1.13.0, the
  release whose docs describe the full-colour form.
- **Ruled headings in reading view** used `display: flex`, which made every
  link, code span and bold run in a heading its own flex item: spaces
  collapsed and a gap appeared around each. Reading view now uses the same
  inline-block rule as the editor.
- **Heading fold arrows.** `overflow-x: clip` on ruled heading lines also
  clipped the fold arrow in the left gutter. The heading box is widened 26px
  to the left (negative margin, matching padding), so the arrow is inside it.
- **Line-number gutter removed.** It counted `.cm-line` elements, but
  CodeMirror only renders lines near the viewport, so the numbers restarted
  while scrolling. Use Obsidian's own Editor > Show line number.
- **Sidebar step.** Note and sidebar grounds were 1.04:1 apart on every dark
  palette (the 2.1.0 entry's "1.13 to 1.17" held only for the raised
  surface). Now 1.09 to 1.11, with raised at 1.13 to 1.16 over the note.
- **Muted and faint tiers lifted** on green, amber and cyan dark: muted is
  8.0 to 8.4:1 on the note (was about 7.2), faint 4.5 to 4.7 (was about 3.95).
  These carry nav items, tabs and the status bar at 12 to 13px.
- **h4 was weaker than bold body text.** h4 is bright white; h5 and h6 are
  small uppercase labels in the muted and faint tiers.
- **Tabs stayed rounded at radius 0.** `--tab-curve` and `--tab-radius-active`
  are not tied to `--radius-*`.
- **Scanlines** covered Canvas, graph, PDF and image views. Notes only now,
  and off on mobile.

Changes:

- **Heading ladder** is 1.5 / 1.25 / 1.1 / 1 / 0.85 / 0.85em instead of
  Obsidian's 10% steps. The h1 rule is drawn in the accent.
- **Notched callouts.** A frame in the type colour with the title on the top
  rule, the same construction as the sidebar pane frames.
- **Window-list tabs** *(toggle, on)*: numbered `1:name`, and the active tab
  of the focused pane group is reverse video.
- **Focus.** The active-line band and the blinking title underscore appear
  only in the focused pane; an unfocused editor shows a hollow block cursor;
  notes in unfocused pane groups dim *(toggle, on)*.
- **ASCII checkboxes** *(toggle, on)*: the status character (`x / - > < ! ? *`)
  is drawn inside the box in ANSI colours. The box keeps its size, so list
  alignment is unchanged.
- **Folders** are brighter and heavier than files; tree guides are visible.
- **Inline code** is bright neutral without a border, so the accent is left
  for headings, links and the cursor.
- `--file-line-width` is `80ch`.

## 2.2.1

Scanlines default to `0.06` instead of `0.045`. On the 2.1 slate grounds the
same opacity showed less than it did on near-black, and the raster read as
barely there. At `0.06` each line is 1.15:1 against the ground on green
(was 1.11:1), and body text on a line row stays at 11.1:1.

The Style Settings description said even the maximum costs under 1 point of
contrast. It doesn't: on the current dark palettes the default costs about
1.4 points and the `0.14` maximum about 3.6 to 4.3. Body text still clears
7:1 at the maximum, which is what the description now says.

## 2.2.0

- **Ruled headings in the editor.** The h1/h2/h3 rules were scoped to
  `.markdown-rendered`, so they only appeared in reading view, never in
  Live Preview or source mode. A CodeMirror line can't be a flex container
  without breaking wrapping inside spans, so the editor rule is an
  inline-block `100vw` wide with a `-100vw` end margin. It advances the line
  by its `0.65em` start margin only, never wraps, and `overflow-x: clip`
  trims it at the column edge.
- **Highlight contrast.** `==highlight==` text was 5.3:1 on every dark
  palette (accent text on a 32% accent tint), against a 7:1 floor. The tint
  is now 20%: 7.3 to 10.1:1 dark. Light mode was 4.2 to 4.5:1 for the same
  reason; it now draws highlighted text in `--term-fg` (8.7 to 9.4:1) via a
  new `--term-highlight-fg`.
- **Amber, cyan and paper-white dark** get the 2.1.0 green treatment. Amber
  is on warm charcoal with warm-neutral body text (`#ddd3c3`, 11.7:1), cyan
  is on a ~216° blue slate with cool-neutral body text (`#c8d5db`, 11.4:1),
  and both get bright-white bold and h1-only bloom. Paper-white keeps its
  text and only flips the grounds so the sidebars sit darker than the note.
  Every tier clears 7 / 4.5 / 3 on bg, bg-alt and bg-raised.
- **Reverse-video active file.** The open file in the explorer is a solid
  `--term-fg-bright` bar with `--term-bg` text, as ranger and lazygit mark
  the selected row (11.8 to 18.6:1). It is set through Obsidian's nav
  variables as well as directly, because Obsidian's hover rule outranks a
  plain selector but reads those variables.

## 2.1.0

Green dark read as a wall of green on black. Measured, that was two separate
problems.

Every text tier was saturated green: body `#9ce8ac` at 62% saturation, with
fg-bright only 1.12x its luminance. Nearly every lit pixel carried the
phosphor hue, so headings, links and bold had nothing to stand out against.
And the three grounds sat 1.03 to 1.09:1 apart, below what the eye separates,
so note, sidebar and code block merged into one black field.

Changes, green dark only:

1. Body text is a green-cast neutral, `#c9d6cf` (14% saturation, 12.5:1).
   Muted `#8ea69b` (7.2:1) and faint `#62786f` (3.95:1) follow it. Saturated
   green, `#62f5a0`, is now reserved for headings, links, cursor and the
   active item. The file tree goes neutral as a side effect.
2. The ground is a cool slate at about 197° instead of near-black, and the
   sidebars now sit darker than the note (`#0a0e10` vs `#0e1315`), with
   raised surfaces at `#162024`. Adjacent surfaces are 1.13 to 1.17:1 apart.
3. Bold is "bright white", `#e8f2ec` (16.3:1), as ANSI terminals render it,
   via a new `--term-fg-bold` variable.
4. Bloom is limited to h1 and the inline title. h2, h3, links and bold use a
   new `--term-glow-minor`, which green dark sets to `transparent`.

Both new variables default to the old behaviour, so amber, cyan, paper-white
and all light palettes render exactly as before. Every tier was checked
against bg, bg-alt and bg-raised and clears the 7 / 4.5 / 3 floors.

## 2.0.2

The caret after the note title was `\2588` FULL BLOCK at `0.78em` of the title,
so on the green palette it was ~19px of `#5cff9e` (plus the `terminal-glow`
bloom, which reaches a pseudo-element because `text-shadow` inherits) switching
between opacity 1 and 0 every 1.1s. Too much lit area next to the text to be
flashing.

It is an underscore now. Same `--term-fg-bright`, same bloom, same hard
`steps(1)` 1.1s switch, a fraction of the ink. The `0.78em` override went with
the block: the title face is monospace, so at 1em the underscore is exactly one
cell wide, where a terminal would put the cursor.

## 2.0.1

File names in the file explorer sat about 2ch right of the folder names beside
them, so a run of files under a folder read as that folder's children. Cause:
the leaf bullet was inline content on `.nav-file-title-content`, and the two
characters it added were laid out in the row. Obsidian's own collapse arrow is
`position: absolute` in the gutter and costs the row nothing, which is why
folders and files line up in vanilla.

The bullet is now hung off the row itself in that same gutter: a
`var(--size-4-4)` box at `calc(-1 * var(--size-4-5))`, with a matching positive
end margin so the three margins net to zero. File names land on their sibling
folders' names exactly, and the bullets land in the arrow column. Row height
and baselines are untouched.

## 2.0.0

The v1 CRT overlay was `position: fixed; inset: 0` at `z-index: 9999`, so it
covered the whole application rather than the note. Measured on the muted text
tier that every sidebar item uses, it cost 2.5x of text luminance and dropped
contrast from 5.94:1 to 3.02:1. The vignette made it worse in one specific
place: with default `farthest-corner` sizing its darkest band falls on the
horizontal extremes, and a right sidebar is a narrow full-height strip sitting
exactly there, so the top and bottom of the outline and backlink lists were the
worst-lit pixels on screen at 2.67:1.

Fixed, in order of how much each recovered:

1. The overlay is scoped to the note pane. It can no longer reach the sidebars,
   and because it now lives inside a workspace leaf it can no longer cover
   modals either.
2. The raster is additive white instead of black bars. Dark bars crush
   foreground and background together but the foreground loses far more
   absolute luminance; light lines lift both.
3. The vignette is confined to the note pane and defaults to `0.12`.
4. The whole ramp moved up off near-black, and the gaps between tiers widened.
5. `--term-fg-faint` no longer shares a value with `--term-border-hi`.
6. A high-contrast toggle.

Also fixed:

- Selecting any phosphor but green used to break light mode entirely, because
  `body.terminal-amber` (0-2-1) outranked a bare `.theme-light` (0-1-0). All
  palettes are now mode-scoped.
- Light mode was missing headings, tags, tables, checkboxes and the entire
  chrome section, all of which were scoped to `.theme-dark`. The mapping layer
  now sits at `body` scope.
- Six hard-coded `rgba(127, 227, 140, …)` values kept hovers, blockquotes,
  table stripes and the active line green under every phosphor. They are
  derived from the palette now.
- Obsidian's base ramp was collapsed (`--color-base-20`/`-25` and `-30`/`-35`
  shared values), removing separation that built-in components rely on.
- Syntax highlighting put functions, variables, class names and operators on
  the dimmest readable tier while numbers got the brightest. Identifiers read
  at body weight now.
- No `prefers-reduced-motion` guard on an indefinitely blinking caret, which is
  a WCAG 2.2.2 problem. The flicker also animated `opacity` on
  `.app-container`, promoting the entire window to a composited layer.
- `--tag-color` and `--tag-background` were set and then contradicted three
  lines later.

Removed: the `#` / `##` heading prompts, which every theme in this genre has.
Ruled headings replace them.

## 1.0.0

Initial release. Green phosphor on near-black, monospace throughout, full-window
CRT scanlines and vignette, blocking cursor, `#` heading prompts, four phosphor
colours, Style Settings support.
