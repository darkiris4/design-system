# Design

A dense, calm interface for tools that are watched and operated. The structure
follows network consoles such as UniFi; the type, spacing discipline and
restraint follow Apple. No logos, icons or fonts from either are used.

Values live in `tokens/tokens.css`. Components use the tokens, never raw values.

## Principles

1. Show each fact once.
2. Colour and format mean one thing everywhere.
3. Follow conventions people already know.
4. Chrome recedes; content and video lead.
5. Names are shown, internal identifiers are not.

## Theme

Dark by default. Light is fully supported and every component is checked in both.

## Colour

| Token | Meaning |
|---|---|
| `--accent`, `--accent-solid` | clickable or selected, nothing else |
| `--ok`, `--warn`, `--fault` | health, always with a word or shape |
| `--idle`, `--text-muted` | off, idle or secondary |
| `--series-1` to `--series-4` | data series, assigned in order |

All applications share one accent.

One exception: an active recording is marked in the fault colour with the word
"Recording", as is customary.

## Type

Inter for the interface, JetBrains Mono for addresses, identifiers and logs.
Both are bundled, so nothing is fetched at run time. Figures that update use
tabular digits. Weights are 400 and 600.

## Density

Compact with a mouse (13 px text, 28 px rows). Touch devices get 15 px text and
44 px targets through the same tokens. Headings, stat figures and empty states
keep larger type and more space.

## Shape and depth

Cards are 12 px, controls 8 px. Hairlines separate. Only floating surfaces
(menus, dialogs, tooltips) cast a shadow.

## Layout

- **Top bar** across the full width. Left: a selector for the console's scope
  (site, host or node) with a status dot. Centre: the product mark. Right:
  one display menu (theme: dark, light, system; time format: auto, 12, 24;
  time zone: system, Zulu; language) and the account menu.
- **Icon rail** on the left. A label appears on hover and on keyboard focus.
  Touch devices get a menu button that opens a labelled list.
- **Filter column** beside long lists: collapsible checkbox sections, flat,
  split by hairlines, with a clear action.
- **Search** sits on a card together with what it searches, so its scope is
  visible. A search box never floats on its own.
- **Detail panel** from the right, keeping the list in view. A switcher of
  three icons at the top moves between parts of the selected object, usually
  overview, statistics and settings. Labels appear on hover. Destructive
  actions sit in settings.
- **Header** with the page title and its actions, one primary action at most.

## Components

- **Tables:** hairline rows, no boxes. Columns size to their content and scroll
  sideways before they truncate. Numbers align right. Idle rows stay readable.
- **Status:** shape and word. Filled dot for healthy, triangle for warning,
  square for fault, ring for idle.
- **Links:** names underline on hover only.
- **Buttons:** solid accent for the primary action, quiet fill for the rest,
  fault-coloured text for destructive actions.
- **Video:** 16:9, never cropped or stretched. Other sources are letterboxed.
- **Charts:** smooth 2 px lines over a fill that fades toward the baseline.
  Smoothing never overshoots the samples. One axis, a legend for two or more
  series, values on hover.
