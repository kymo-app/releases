# Kymo download page: design rules

`index.html` is the whole page: one file, inline CSS and JS, published from `main` by GitHub Pages. This repo is public. Copy is Spanish and must match what the app really does today: never announce what isn't shipped.

These rules hold for every change, small or large. If a request doesn't fit them, say so and propose how to fit it before breaking one.

## Two looks, two structures, one markup

The page follows the viewer's system theme (`prefers-color-scheme`). There is no toggle.

- **Light: Viñeta.** Paper, ink stroke (2.5px), flat offset shadow, speech bubbles, caption boxes, halftone inside scenes. It is the app's light look.
- **Dark: Centro de mando.** Noche, the app's default look: a green light falling from the top of the page, surfaces by height (night `#06080b`, panel `#0d1015`, card `#161b23`), 1px light edges instead of strokes, glow instead of shadow, monospace uppercase HUD labels, and the «Cómo funciona» strip drawn as a flow line.

Dark is **not** Viñeta repainted. Never bring ink strokes, flat shadows or bubble tails into dark, and never bring glow or HUD labels into light.

How the CSS does it, and how to keep it that way:
- Component rules read **tokens only**. Never write a literal color, shadow, border or label font in a component rule.
- Each look is a token set: light on `:root`, dark in the `@media (prefers-color-scheme: dark)` block right after it. A new token gets a value in **both** sets.
- The one dark block at the end of the `<style>` is for structure that tokens can't express (the flow line). Keep it small.
- One HTML for both looks. Never duplicate markup per theme.

## Layout: a comic-page bento

The page reads top to bottom in this order: nav, hero, Cómo funciona, Funciones, Y además, Planes, Seguridad + Integraciones, final download, footer.

- **Hero:** title, lead and the download pair sit on the page itself, without a panel. Next to them sit three product panels: Hoy (large), Objetivos and Alertas.
- **Funciones is one bento** (`.bento`), with panels sized by weight. On desktop: Planear 4×2 and Celular 2×2, then Objetivos and Alertas at 3 each, then Seguimiento, El sistema and Productos internos at 2 each. A new feature is a **new tile in this grid**, never a new full-width section and never a text-and-scene zigzag. Re-balance the spans so no row has a hole.
- **Tile anatomy, always the same:** `.fhead` (feature name plus its plan tiers), `h3`, one or two sentences (`.say`), a scene, then `<details>` «Qué incluye» with the full list and its `.plan-note`. Only the lead tile (Planear) opens its details by default, so it fills its two rows.
- **Hierarchy:** only first-level panels (`.panel`) and the download buttons carry the look's full edge and shadow. Pieces inside a scene (rows, nodes, chips, tools) get an edge and no shadow. «Y además» tiles are second level: edge, no shadow.
- **Gutters come from `--gutter`:** 18px in light (comic gutters), 10px in dark (control-room screens).
- **Nav:** four links (Funciones, Celular, Planes, Seguridad) plus Descargar. Don't add more; link to a tile's `id` instead.
- It must work at 390px wide with no horizontal scroll. Grids stack to one column.

## Color budget

No new brand hues. Everything comes from the app's two looks.

| | Light (Viñeta) | Dark (Centro de mando) |
|---|---|---|
| Ground, ~55% | paper `#e7eaee`, flat, no halftone | night `#06080b` with the green light from above |
| Panels, ~25% | white | `#0d1015` → `#161b23` |
| Structure and text, ~12% | ink `#111418` / `#0d1014` | edges `rgba(255,255,255,.07–.12)`, text `#e9edf2` |
| Green, ~5% | fill `#10a374`, text `#0a7352` | `#34d399`, glowing |
| Highlight, ~2.5% | mint `#cdeedd` | a panel lit from its corner |
| Red, ~0.5% | `#d93a2b` | `#ff6b5e` |

- **Green is only for what you do or what moves:** the download, an accept button, progress bars, percentages, links. Never a decorative background.
- **One highlight per block:** the Pro plan, the objective panel, the final download. Not two in the same block.
- **States keep their own colors,** separate from the accent: amber for what's due, rose and red for what's urgent or failing, mint for objectives, gray for neutral. Red is only for failures and overload.
- **Team is the inverted block:** ink in light, light in dark. Seguridad is ink in light and a green-lit panel in dark.
- **Contrast floors:** text 4.5:1, UI edges 3:1. Text on the green fill is always ink (`#0d1014` gives 5.9:1), never white (white gives 3.2:1). Check new pairs before merging.

## Type

- Headings: Archivo (Google Fonts), condensed (`font-stretch: 80%`), weights 800–850, `text-wrap: balance`. Running text: the system sans, the same as the app.
- Monospace and uppercase are only for dark HUD labels (via the label tokens). Light has no uppercase labels.
- No eyebrow label above section titles. Caption boxes (`.cap`) appear only where they carry information: a step number or a plan name.
- Numbers appear only on real sequences: the four steps of Cómo funciona and the three install steps.

## Motion

Only these three: the flow line in dark Cómo funciona, a failure's pulse, and the buttons' hover. No scroll reveals, no entrance animations. `prefers-reduced-motion` turns everything off.

## The download script contract

The script at the end reorders and rewrites the download links. Keep these hooks when editing markup:
- `.dl-pair` with `data-pair`, containing `.dl-win` and `.dl-mac` (`.btn.primary`), and the `.btn.off` state.
- `#meta` (the version line), `#win-note`, `#mac-note`, `.dl-intel`, `.dl-android`.
- Links that contain `/releases/releases`, which the script points at the page's own organization.

## Before merging

Look at the page in light and in dark, at desktop width and at 390px. Check that nothing scrolls sideways, that both looks keep their own structure, and that every new color pair meets the contrast floors.
