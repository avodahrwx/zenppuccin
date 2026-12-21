# Zen 1.24.2b → 1.27.1b: theme audit

Date: 2026-12-21. Zenppuccin 1.1.0 was released 2026-11-17, against Zen 1.24.2b (2026-11-12).
Installed Zen is now 1.27.1b (2026-12-19). Source: `~/src/zen-desktop`, `git diff 1.24.2b 1.27.1b`.

## How to read this

- **Reach:** Sine loads the theme as a user sheet into every `chrome://` window, so new chrome
  windows (Settings) already get our `--ctp-*` tokens. They just don't use them yet.
- **Override strength:** our `!important` custom properties come from the user origin, so they
  beat Zen's author-level `!important`. Zen 1.27 adds `--tab-background-color-selected: … !important`
  in `zen-workspaces.css`, and ours still wins.
- **Checked mechanically:** no `#id` or `.class` the theme targets has been removed from Zen's
  source. Six custom properties we set aren't read by Zen's source (`--attention-dot-color`,
  `--panel-color`, `--tab-selected-textcolor`, `--toolbar-bgcolor`, `--zen-appcontent-border`,
  `--zen-in-content-dialog-background`). None were read in 1.24.2b either, so this isn't a
  regression. A few may be Firefox toolkit variables; check before deleting any.

## Findings, by priority

### P1: new surfaces with no theme

**1. Settings window** (`chrome://browser/content/zen-components/windows/zen-settings-window.xhtml`,
`#zen-settings-window`, `src/zen/settings/zen-settings-window.css`, 1,172 lines)

Settings moved out of `about:preferences` into a separate Mica window. `about:preferences` is still
there for Firefox's own panes and for Sine, so our userContent rules for it still apply.

- Its own token set on `:root`, with hardcoded neutral grays: `--zen-settings-background`
  (in zen-tokens.css: `light-dark(#f3f3f4, #1e1e1e)`), `-sidebar-background`,
  `-sidebar-translucent-background`, `-main-mica-background` (86% of the background),
  `-sticky-background`, `-card-background`, `-win-card-*`, `-win-tile-*`, `-hover-background`,
  `-button-background(-hover)`, `-separator-color`, `-sidebar-border-color`, `-text-color`,
  `-muted-color`, `-subtitle-color`, `-success-color`, `-warning-color`, `-heart-color`,
  `-dialog-backdrop`, and the shortcut key art (`-art-key-face/-edge/-color`, blue).
- **System accent:** it uses `AccentColor`/`AccentColorText` directly for the primary button
  (lines 328, 533), the focus outline (901), the drop indicators (43–44), the primary hover (67)
  and the selected tile (104). A system color can't be redefined, so each of those *properties*
  needs its own override.
- `color-scheme: light dark` follows the OS, not the flavor. Set it to `var(--ctp-scheme)`.
- Mica: with `-moz-windows-mica`, `:root` is transparent and the main pane uses
  `--zen-settings-main-mica-background`. That is the hook for a separate translucency setting
  (see Plan).
- It also uses the shared `--zen-dialog-border-color` (new) and Firefox form tokens
  (`--focus-outline`, checkboxes and menulists), which tokens.css already covers in part.

**2. Little Zen** (`:root[zen-little-window]`, `src/zen/little-window/zen-little-window.css`, 476 lines)

This is a normal browser window with the sidebar hidden, so the frame, URL bar and panels already
follow the theme. What's new and untinted:

- `--zen-little-window-container-background` (`light-dark(#fff, rgba(255,255,255,.12))`).
- The "Open in space" pill: `--zen-little-window-open-background` (dark is `#050627`, navy),
  `-open-color`, `-open-muted-color`, `-open-space-color` (`#924400` / `#ffead1`),
  `-open-shortcut-color`, `-open-shortcut-background` (`#171834`).
- The primary button is `background: var(--zen-primary-color); color: white`. The accent is
  already ours, but white text fails on light accents. Use `--ctp-on-accent`.
- A `--zen-colors-tertiary` + `--zen-box-shadow-glow` element and a conic-gradient intro
  animation. Check them visually.
- A rule near line 471 sets `body, #zen-main-app-wrapper, #zen-browser-background,
  #urlbar > .urlbar-background` backgrounds in one mode. Check it against our frame and glass.
- Our translucency resets (`:-moz-window-inactive`, compact mode) are keyed to `:root` and still
  apply. Little Zen needs its own glass factor (see Plan).

### P2: regressions on surfaces we already theme

**3. URL bar: selected result row.** In 1.24.2b, `--zen-selected-bg` came from
`--zen-accent-button-background` (our accent). In 1.27 it's a white mix of
`var(--zen-theme-shaded-dark, AccentColor)`. That's the *space's* Zen-generated color, set inline
by ZenGradientGenerator, or the Windows accent when there isn't one. On top of that, every
descendant is set to `color: white !important`. We only override the title, URL and action
colors, so the row now tints from the space or OS color, and the separator and other children
are white. Fix: set `background-color` on `.urlbarView-row[selected]`, and set `color` and `fill`
on its descendants.

**4. URL bar: the open view's background moved.** It's now `--zen-urlbar-background-base` set on
`#urlbar[breakout-extend] .urlbar-background` itself. Ours is on `#urlbar .urlbar-background`
with user `!important`, so we still win. Nothing to change, but check that the acrylic path
(`--zen-urlbar-background-transparent`, `.94`/`.85` alpha) still uses our float glass. New tokens
to tint: `--zen-urlbar-floating-outline-color`, `--zen-urlbar-view-url-color` (ours already
covers `.urlbarView-url`), and `--zen-urlbar-pill-color` (from `--zen-primary-color`, fine).

**5. Raised buttons:** `--zen-raised-button-background(-hover)` (new, neutral grays) and a
white→gray gradient in `zen-buttons.css:130`. Used in Integrations and elsewhere. Map them to
surface0 and surface1.

**6. Mica popups:** with `-moz-windows-mica-popups`, nonnative panels and menus now paint
`--zen-panel-translucent-background` (`rgb(16 16 16 / 65%)`) with `!important` on
`::part(content)`. If mica popups are on, our `--panel-background` is bypassed. Set the token
from `--ctp-base` and a glass factor.

**7. Hover fill:** `--zen-toolbar-element-bg-hover` got stronger. We already set it, so nothing
to change.

### P3: new features, smaller surfaces

**8. Integrations panel** (Gmail, Calendar, GitHub, Figma, Notion; `zen-integrations.css`, 634
lines). Uses `--arrowpanel-background` (ours) and `--zen-primary-color`-derived event and "now"
colors (fine). Hardcoded: `--zen-integrations-pill-background` (`rgba(255,255,255,.75)` dark),
`--zen-integrations-pill-color`, and the shadows. Low effort.

**9. Browser toolbar** (per-page toolbar; developer mode; portrait capture). Normal mode uses
`--zen-browser-content-background` and `--zen-browser-toolbar-text-color`. **We don't set
`--zen-browser-content-background`.** It's Zen's `light-dark(#fff, #202020)`, also used by
`zen-browser-container.css` for the content canvas, so this toolbar would be off-palette. Set it
to `--ctp-base` (that also simplifies our canvas rule). Developer mode is a deliberate dark stripe
(`#1c1c1e` mixed with the primary color, amber dashed outline `--zen-developer-tab-outline-color`).
Map it to crust and peach or yellow. Capture swatches: leave alone, they're user colors.

**10. Split groups in the tab list** (`zen-split-group.inc.css`, +277). Uses the same
selected-tab and Essentials variables we already set. Check whether the accent bar should show on
a split group's active member (Zen gives split tabs their own outline,
`--zen-active-split-outline-color`, from the primary color, which is fine).

**11. Welcome screen** (`zen-welcome.css`). New `--zen-welcome-*` grays (sidebar, content,
surface, tile, border, secondary text). Only seen once, so lowest priority.

**12. Boosts:** mode button colors changed (`#fff`, `-warm`). Cosmetic.

## Status

Done in 6b4fa95: items 1–7 (Settings, Little Zen, per-window translucency, the URL bar row,
raised buttons, Mica popups, content background and the per-page toolbar), plus a gap between
the "Switch to tab" label and the search mode pill.
Done after: split groups (the focused pane's tab is surface1 and keeps the accent bar),
Integrations count pill, and the welcome screen (palette grays, accent ink).
Skipped: Boosts mode buttons. They're a color picker, so their colors are the content.
Still open: live checks (Plan step 6), and the six unread variables listed above.

## Plan

1. **Settings window block** in userChrome.css, scoped to `#zen-settings-window`:
   - Map every `--zen-settings-*` color token to the palette: background base, sidebar mantle,
     sticky base, cards and tiles surface0, hover surface0/1, buttons surface0/1, separators
     surface0, text text, muted overlay1, subtitle subtext0, success green, warning yellow, heart
     red, key art accent, backdrop crust at 50–60%.
   - Override each `AccentColor` property: primary button `background: var(--ctp-accent);
     color: var(--ctp-on-accent)`, focus `outline-color: var(--ctp-accent)`, drop shadows,
     primary hover, selected tile tint.
   - `color-scheme: var(--ctp-scheme)`.
2. **Little Zen block** scoped to `:root[zen-little-window]`: container, open pill, shortcut
   chip, `on-accent` button text. Check the intro animation and the line-471 mode visually.
3. **Separate translucency settings** (requested). New dropdowns under Background:
   - `zenppuccin.settings-translucency` and `zenppuccin.little-window-translucency`.
   - Options: **Same as browser** (default), Off, Subtle, Medium, Strong.
   - Little Zen: inside the existing platform `@media` block, set `--ctp-glass*` on
     `:root[zen-little-window]` per level. It's a browser window, so every glass rule follows.
     The inactive and compact resets need to stay above it.
   - Settings: give the window its own factor, `--ctp-glass-settings`. Main pane is
     `color-mix(base × factor)`; sidebar is mantle × a lower factor, like the browser sidebar.
     Keep the inactive-window reset. "Same as browser" reads `zenppuccin.translucency`.
   - Same gating as now: only where Mica, macOS or Linux transparency is available and reduced
     transparency is off.
4. **P2 fixes:** the selected URL row (3); raised buttons (5); `--zen-panel-translucent-background` (6);
   `--zen-browser-content-background` (9).
5. **P3 polish:** integrations pills, developer toolbar, welcome screen.
6. **Verify live** (needs a Zen restart after each round): Settings in every pane, on all four
   flavors, with each translucency level, focused and unfocused. Little Zen opened from an
   external link, including the urlbar-only mode. URL bar results in a space with a custom color.
   Mica popups on and off.
7. README: document the two new options. Bump the version, then release.
