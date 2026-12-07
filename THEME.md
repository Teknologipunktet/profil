# Brand theme

## The shared layer

The visual identity shared by Teknologipunktet's software. One face, one
signal, twin light/dark worlds, and a physical depth model. Product design
documents may add a denser layout or a different north star, but they do not
invent a second accent, typeface, or palette.

## Colour

### Base

| Token | Value | Use |
| --- | --- | --- |
| `white` | `#ffffff` | Primary ink in dark mode and text on filled accent. |

### Accent — Fjord Blue

| Token | Value | Use |
| --- | --- | --- |
| `blue-100` | `oklch(93.2% 0.032 255.585)` | Product-variant wash (OMS chat and booking surfaces); in dark mode the semantic role becomes a 20% accent mix, not this near-white value. |
| `blue-400` | `oklch(70.7% 0.165 254.624)` | Dark-mode link and icon ink; focus ring. |
| `blue-500` | `oklch(62.3% 0.214 259.815)` | The only brand colour: primary buttons, accent bars, header chips, map pin. |
| `blue-600` | `oklch(54.6% 0.245 262.881)` | Hover and active fill for primary actions. |
| `blue-700` | `oklch(48.8% 0.243 264.376)` | Light-mode link and icon ink; text-safe accent. |

### Light neutrals — Weathered Stone

| Token | Value | Use |
| --- | --- | --- |
| `stone-100` | `oklch(97% 0.001 106.424)` | Raised card and panel surface, the "paper". |
| `stone-200` | `oklch(92.3% 0.003 48.717)` | Page canvas and recessed fill (insets, form fields). |
| `stone-300` | `oklch(86.9% 0.005 56.366)` | Hairline borders and dividers. |
| `stone-400` | `oklch(70.9% 0.01 56.259)` | Map landmass fill; stronger field border in dense tools. |
| `stone-500` | `oklch(55.3% 0.013 58.071)` | Map landmass stroke. |
| `stone-600` | `oklch(44.4% 0.011 73.639)` | Secondary text, captions, placeholders, and the muted `.no` in the wordmark. |
| `stone-700` | `oklch(37.4% 0.01 67.558)` | Map location dots. |
| `stone-800` | `oklch(26.8% 0.007 34.298)` | Primary ink: headings, labels, and body. Never pure black. |

### Dark neutrals — Nordic Dusk

| Token | Value | Use |
| --- | --- | --- |
| `gray-200` | `oklch(92.8% 0.006 264.531)` | Map place labels. |
| `gray-300` | `oklch(87.2% 0.01 258.338)` | Secondary text, footer, icons, and muted copy. |
| `gray-400` | `oklch(70.7% 0.022 261.325)` | Dark-mode secondary text, placeholders, neutral status, and map landmass stroke. |
| `gray-500` | `oklch(55.1% 0.027 264.364)` | Map landmass fill; not for text, because it fails 4.5:1 on Night Ground. |
| `gray-600` | `oklch(44.6% 0.03 256.802)` | Borders in dense tools and hover fills. |
| `gray-700` | `oklch(37.3% 0.034 259.733)` | Dark-mode inset tiles, form fields, borders, and dividers. |
| `gray-800` | `oklch(27.8% 0.033 256.848)` | Dark-mode card and panel surface. |
| `gray-900` | `oklch(21% 0.034 264.665)` | Default dark-mode page canvas. |
| `gray-950` | `oklch(13% 0.028 261.692)` | Dense-tool page ground (OMS). |

### Semantic and status colours

| Token | Value | Use |
| --- | --- | --- |
| `success.soft` (`green-400`) | `oklch(79.2% 0.209 151.711)` | Success in dark mode and progress bars. |
| `success.base` (`green-500`) | `oklch(72.3% 0.219 149.579)` | Success confirmation. |
| `success.deep` (`green-600`) | `oklch(62.7% 0.194 149.214)` | Success deep accent: confirmation icon and text on the public site; OMS action buttons use the 700 step. |
| `danger.soft` (`red-300`) | `oklch(80.8% 0.114 19.571)` | Danger text in dark mode. |
| `danger.base` (`red-500`) | `oklch(63.7% 0.237 25.331)` | Danger and error state. |
| `danger.deep` (`red-600`) | `oklch(57.7% 0.245 27.325)` | Unread badges; OMS destructive buttons use the 700 step. |
| `warning` (`yellow-400`) | `oklch(85.2% 0.199 91.936)` | Lifecycle "sent" and "pending" states. |
| `finalized` (`purple-400`) | `oklch(71.4% 0.203 305.504)` | Lifecycle "finalized" state. |
| `neutral` (`gray-400`) | `oklch(70.7% 0.022 261.325)` | Rejected or unknown status. |

These colours belong to feedback and lifecycle state, never to decoration or
neutral controls. Status is always encoded twice: by hue and by the literal
status word.

### Named rules

- **The One Signal Rule.** Fjord Blue appears only where the user should act
  or focus. Product-specific status exceptions must be documented as variants.
- **The Twin Worlds Rule.** Every surface exists in both light and dark. A
  missing dark counterpart is a bug.
- **The Status Is Not Accent Rule.** Green, red, amber, purple, and neutral
  status colours never style a neutral button or panel.

## Typography

Family: Roboto Mono, variable weight 100–700, loaded from
`assets/fonts/Roboto_Mono/`. Stack: `"Roboto Mono", monospace`.

| Role | Size | Line height | Weight | Use |
| --- | --- | --- | --- | --- |
| Caption | `0.75rem` | `1.333` | 400 | Small print and map labels. |
| Label | `0.875rem` | `1.25rem` | 400–600 | Form labels, footer text, metadata. |
| Body | `1rem` | `1.5` | 400 | Prose, card descriptions, tile copy. |
| Lead | `1.125rem` | `1.625` | 400 | Page introductions. |
| Title | `1.125rem` | `1.75rem` | 600 | Card and panel headings. |
| Headline | `1.5rem` | `2rem` | 700 | Section headings. |
| Display | `1.875rem` | `2.25rem` | 700 | Page opener. |

OMS uses a denser body at `0.875rem`, uppercase `0.75rem` labels with `0.05em`
tracking, and a `1.5rem`/`2` value step. That density is a product variant,
not a second type system.

**The One Face Rule.** There is exactly one typeface. Emphasis is weight,
size, and case only.

## Shape

| Role | Radius | Use |
| --- | --- | --- |
| Small | `0.375rem` | Small labels, avatars, compact chips. |
| Control | `0.5rem` | Buttons, inputs, textareas, selects. |
| Inset | `0.75rem` | Inner tiles, search fields, booking cards. |
| Panel | `1rem` | Cards, forms, order panels. |
| Shell | `1.5rem` | App frame and its inner frame. |
| Pill | `9999px` | Pills, status chips, circles, the role switch. |

Outer surfaces are rounder than what they contain. Borders are 1px.

## Space

A 4px rhythm. Steps: `0.25rem`, `0.5rem`, `0.75rem`, `1rem`, `1.25rem`,
`1.5rem`, `2rem`, `2.5rem`, `3rem`. Dense tools use the smaller end;
marketing surfaces use the larger end.

## Depth

Two valid product models, never mixed on one surface:

- **Raised paper / recessed field** (public site): readable cards lift on a
  soft shadow; typeable fields sink with an inset shadow. A 1px border always
  accompanies the lift.
- **Flat by default** (OMS): panels are separated by tonal fills and 1px rules;
  shadows appear only for floating panels and moving knobs.

No decorative shadows. No second depth language.

## Core components

These are the shared recipes. Where the two products differ, the variant table
below is authoritative.

- **Primary button:** solid Fjord Blue with white text, control radius, 150ms
  colour transition. The public site rests at `blue-500` and deepens to
  `blue-600`; OMS rests at `blue-600` and lightens to `blue-500`.
- **Secondary button:** stone ground with ink text; hover steps one shade
  darker. Never a second accent.
- **Input:** the public site uses a recessed, borderless field with an inset
  shadow; OMS uses an inset fill with a 1px `stone-400`/`gray-500` border. Both
  use a 2px Fjord Blue focus ring: `blue-400` on the site, `blue-500` in OMS.
- **Card:** panel radius, 1px border. Light mode raises it or keeps it flat
  according to the product's depth model.
- **Chip:** pill or small radius, tinted accent or status. A status chip always
  includes the literal status word.
- **Link:** `blue-700` in light mode, `blue-400` in dark mode. The site adds a
  hover underline; OMS uses a hover colour shift without an underline.
- **Focus:** a 2px Fjord Blue ring, never colour alone.

## Rules

### Do

- Keep exactly one accent: Fjord Blue for action, selection, links, focus, and
  the active state.
- Keep every surface in both light and dark.
- Keep one typeface and build hierarchy from size, weight, and case.
- Keep status colours for status and encode status twice.
- Keep 1px boundaries and the radius ladder.
- Keep keyboard focus visible.

### Don't

- Don't introduce a second accent, gradient, glassmorphism, or decorative
  illustration.
- Don't introduce a second typeface.
- Don't add decorative shadows or mix the two depth models on one surface.
- Don't mix `stone` and `gray` neutrals within one theme.
- Don't use a status hue for a neutral button, link, or panel fill.
- Don't rely on colour alone to carry meaning.

## Product variants

- **teknologipunktet.no** — marketing surface. Single raised page card, large
  radii, generous spacing, warm stone light world, `gray-900` dark page.
- **OMS** — dense internal ledger. Flat panels, 1px rules, 14px body,
  uppercase micro-labels, `gray-950` dark page, extra lifecycle status colours.

| Behavior | teknologipunktet.no | OMS |
| --- | --- | --- |
| Primary button, rest → hover | `blue-500` → `blue-600` | `blue-600` → `blue-500` |
| Input border | none; inset shadow only | 1px `stone-400` / `gray-500` |
| Input focus ring | `blue-400` | `blue-500` |
| Link emphasis | hover underline | hover colour shift, no underline |
| Dark panel / inset | `gray-800` / `gray-700` | `gray-900` / `gray-800` |
| Active-state accents | 1px borders and pill controls | 2px tab underline and calendar edge |
| Success / danger actions | accent colours, no filled action pills | `green-700` / `red-700` fills with tinted text |

**Known OMS exception:** the `completed` order and `booked` job statuses reuse
the `blue-400`/`blue-100`/`blue-800` family, so blue is not exclusively an
action colour there. OMS's own design document records this as a known gap;
it is not a pattern for new products.

The shared layer is the palette, typeface, accent discipline, twin-world rule,
radius ladder, and focus treatment. Layout, density, and depth model may differ
by product and must be documented in that product's own design document.
