---
name: typography
description: Use when choosing fonts or setting size, line height, measure, alignment, links, letter-spacing, or fluid type. Use when text is hard to read, awkwardly aligned, using one-off font sizes, or a bare font-family.
---

# Typography

**Trigger:** Load when setting type, pairing sizes on one line, or fixing text that is hard to scan.

## Apply this skill

Follow the user's requirements and the project's existing design system first. Use these defaults where the project leaves a choice open. Treat a departure as a finding only when you can show a usability, accessibility, or consistency problem.

## Principles

- **Keep type sizes consistent.** Most interfaces collect too many font sizes. A linear ramp from 10px to 24px creates inconsistency and slow decisions. App UI and data tables use the project's type scale. The fixed scale below is a starting point when none exists. A modular scale is too coarse there, and em sizes leave the scale when nested. Marketing pages, articles, and their headings use the fluid scale instead. See Fluid typography.
- **Choose units by what drives the size.** Each unit ties a size to a different source. Use the project's units, and change one when it ties a size to the wrong source, such as px type that ignores the user's default font size or viewport type inside a reusable component.
  - rem follows the user's default font size. Use it for type and spacing scales.
  - px stays fixed. Use it for hairlines, borders, and shadow offsets.
  - em follows the local font size. Use it for letter-spacing and for an icon beside text. Do not use it for font size, because nested em sizes compound.
  - `cqi` follows the inline size of the nearest container. Use it for fluid type in components that the design system lays out with container queries, so the same card sizes itself in a sidebar and in the main column.
  - vw follows the window. Use it for page-level fluid type, such as a hero that tracks the screen.
- **Choose type for its job.** For product UI, a neutral sans is the safe default. A system stack is enough when personality comes from elsewhere. If you pick a custom family, prefer one with many weights and a tall x-height made for small sizes. Condensed display faces belong in short headlines, not in body or labels. Popular, well-hinted families beat novelty. A serif can carry a formal personality. See [design-mode](../design-mode/SKILL.md).
- **Constrain reading measure.** Paragraphs should be about 45–75 characters per line. Wider than that is a last resort. A width of 20–35em, or about 65ch, lands in range. If the section also holds images, keep the paragraph at that measure anyway. Do not stretch the words to match the figure.
- **Align mixed sizes by baseline.** When two sizes share a row, align their baselines, not their vertical centers. Center alignment of mixed sizes looks fine until the sizes sit close together, then the baselines fight.
- **Match leading to the text.** Line-height is not a single 1.5 everywhere. It exists so the eye can find the next line. Narrow columns can sit near 1.5. Very wide columns may need closer to 2. Larger type needs less relative leading. Small text needs more. Headlines can sit at 1–1.15.
- **Make links recognizable.** Color every link only when the link is inside running text and must be distinguishable. In a nav, list, or menu where almost everything is a link, brand-colored underlines are noise. Use weight or a darker ink, or show the underline only on hover for minor links.
- **Align for the reading task.** Align for reading. For left-to-right languages, left-align almost everything. Center is for headlines and blocks of two or three lines. If one centered block runs long, shorten the copy. Right-align numbers so digits and decimals line up. Justified text needs hyphenation, and it is optional even then. Left alignment is a fine default.
- **Use monospace for machine text.** Monospace marks literal machine text: code, commands, file paths, and IDs a user might copy. Dropdown and menu options, labels, and numbers in tables use the body font. A monospace label meant to look technical is decoration.
- **Respect the typeface.** Leave the type designer's tracking alone. System fonts and fonts with optical sizes already change tracking with size, so extra letter-spacing on small text counts that change twice. Change tracking in three cases only. Wide-tracking families used as headlines can be tightened slightly. All-caps text, where every letter is the same height, needs a little extra tracking to stay legible. Text on frosted glass can take a small positive bump and one step more weight, because the blurred background lowers its contrast. Do not take a headline face, add tracking, and use it at 12px. Avoid all-caps labels by default. See [ui-copy](../ui-copy/SKILL.md).

## Defaults

Suggested type scale when the project has none. Write each step in rem (`px / 16`).

`12, 14, 16, 18, 20, 24, 30, 36, 48, 60, 72`

| Size | Line-height | Tracking |
| --- | --- | --- |
| 12–14 | 1.5–1.6 | 0, or `0.04em`–`0.08em` if uppercase |
| 16–18 | 1.5 | 0 |
| 20–24 | 1.3–1.4 | 0 |
| 30–36 | 1.15–1.25 | 0 to `-0.01em` |
| 48–72 | 1.0–1.1 | `-0.02em` if the face looks loose |

- Body size: 16. Secondary UI: 14. Captions: 12.
- Weights: 400 or 500, plus 600 or 700. See [hierarchy](../hierarchy/SKILL.md).
- Measure: `max-width: 65ch`.
- Form inputs: at least 16px on touch screens. iOS Safari zooms the page into any input below 16px and does not zoom back out. Use `@media (pointer: coarse)` to raise smaller desktop input text.
- Numbers in tables: `text-align: right` and `font-variant-numeric: tabular-nums`.
- Choose families that supply the weights and language coverage the product needs. A system stack is a suitable default.

## Font stacks

Keep the project's font stack when it provides appropriate fallbacks. For a new stack, put the webfont first if needed and finish with suitable fallbacks and a generic family. The lists below are starting points, not required exact strings. The lists are from [Modern Font Stacks](https://modernfontstacks.com), [CC0 1.0](https://github.com/system-fonts/modern-font-stacks/blob/main/LICENSE).

Match the face's class, not a similar name. A neutral product UI uses System UI. A grotesque like Helvetica or Inter uses Neo-Grotesque. A calligraphic sans uses Humanist. A geometric sans uses Geometric Humanist. Optima-like faces use Classical Humanist. A rounded face uses Rounded Sans. A condensed gothic uses Industrial. A Renaissance serif uses Old Style. A newspaper serif uses Transitional. A high-contrast Didot or Bodoni uses Didone. A slab uses Slab Serif. Clarendon, Bookman, or Georgia uses Antique. UI code uses Monospace Code. A typewriter mono uses Monospace Slab Serif. A script uses Handwritten.

| Stack | `font-family` |
| --- | --- |
| System UI | `system-ui, sans-serif` |
| Transitional | `Charter, 'Bitstream Charter', 'Sitka Text', Cambria, serif` |
| Old Style | `'Iowan Old Style', 'Palatino Linotype', 'URW Palladio L', P052, serif` |
| Humanist | `Seravek, 'Gill Sans Nova', Ubuntu, Calibri, 'DejaVu Sans', source-sans-pro, sans-serif` |
| Geometric Humanist | `Avenir, Montserrat, Corbel, 'URW Gothic', source-sans-pro, sans-serif` |
| Classical Humanist | `Optima, Candara, 'Noto Sans', source-sans-pro, sans-serif` |
| Neo-Grotesque | `Inter, Roboto, 'Helvetica Neue', 'Arial Nova', 'Nimbus Sans', Arial, sans-serif` |
| Monospace Slab Serif | `'Nimbus Mono PS', 'Courier New', monospace` |
| Monospace Code | `ui-monospace, 'Cascadia Code', 'Source Code Pro', Menlo, Consolas, 'DejaVu Sans Mono', monospace` |
| Industrial | `Bahnschrift, 'DIN Alternate', 'Franklin Gothic Medium', 'Nimbus Sans Narrow', sans-serif-condensed, sans-serif` |
| Rounded Sans | `ui-rounded, 'Hiragino Maru Gothic ProN', Quicksand, Comfortaa, Manjari, 'Arial Rounded MT', 'Arial Rounded MT Bold', Calibri, source-sans-pro, sans-serif` |
| Slab Serif | `Rockwell, 'Rockwell Nova', 'Roboto Slab', 'DejaVu Serif', 'Sitka Small', serif` |
| Antique | `Superclarendon, 'Bookman Old Style', 'URW Bookman', 'URW Bookman L', 'Georgia Pro', Georgia, serif` |
| Didone | `Didot, 'Bodoni MT', 'Noto Serif Display', 'URW Palladio L', P052, Sylfaen, serif` |
| Handwritten | `'Segoe Print', 'Bradley Hand', Chilanka, TSCu_Comic, casual, cursive` |

## Fluid typography

Use fluid type where size should grow with the layout. That means marketing pages, articles, and headings. Do not use it for dense app UI or data tables. Those keep the fixed scale.

Never size text with viewport or container units alone, such as `font-size: 5vw`. Browser zoom does not grow that text, which fails [WCAG resize text](https://www.w3.org/WAI/WCAG22/Understanding/resize-text). Keep a rem part in the fluid size and rem limits at both ends, as the reference file does.

The steps live in [references/fluid-type.css](references/fluid-type.css). Load that file, then set the parent and the family.

```css
.prose {
  container-type: inline-size;
}
.prose h1 {
  font-family: Charter, 'Bitstream Charter', 'Sitka Text', Cambria, serif;
  font-size: var(--text-4xl);
}
```

- The named ratios are how much contrast you want between steps. Minor second is nearly flat. Golden ratio is loud. Set `--text-ratio` on `:root` or `.prose` to the ratio this page needs. The dependent steps are declared in both scopes so a local ratio override also recalculates the scale. The file starts at minor third. Pick a starting point from the table below.
- `--text-base` moves from `--text-min` to `--text-max` as the width moves from `--screen-min` to `--screen-max`.
- Each larger step multiplies the previous step by `--text-ratio`. `sm` and `xs` divide by it.
- The file uses `100cqi`, the inline size of the nearest container, so the parent needs `container-type: inline-size`. Keep it when the design system sizes components by their container. Then `--screen-min` and `--screen-max` are container widths. For page-level type, replace `100cqi` with `100vw`.
- `--text-min`, `--screen-min`, and `--screen-max` are unitless px, the numbers a type-scale tool asks for. The file divides the text sizes by 16 to get rem. The floor, the ceiling, and the starting size then grow with the user's default font size as well as with zoom. Check the page at 200% zoom and with a 20px default font size.

Starting points from the themes in [type-scale](https://github.com/dennytrumpet/type-scale). Headings take their line-height from the size table in Defaults.

| Page | Ratio | `--text-min` | Screen range | Body line-height |
| --- | --- | --- | --- | --- |
| Technical documentation | Major second, 1.125 | 15 | 768–1920 | 1.5 |
| Professional product copy | Minor third, 1.2 | 16 | 640–1440 | 1.6 |
| Friendly consumer onboarding | Major third, 1.25 | 17 | 480–1280 | 1.65 |
| Long-form reading | Perfect fourth, 1.333 | 18 | 480–1200 | 1.7 |
| Luxury editorial | Augmented fourth, 1.414 | 16 | 768–1600 | 1.6 |
| Bold marketing | Golden ratio, 1.618 | 15 | 640–1920 | 1.5 |

## Checklist

- [ ] App UI sizes follow the project's scale. Relative sizing does not create accidental nested changes. Fluid headings use deliberate limits.
- [ ] Paragraphs are capped around 45–75 characters even when the section is wider.
- [ ] Line-height drops as size rises, and rises if the line is very long.
- [ ] Mixed sizes in one row align on the baseline.
- [ ] Links in chrome are not all brand-colored. In-prose links still look clickable.
- [ ] Centered text is three lines or fewer. Long copy is left-aligned.
- [ ] Numeric columns are right-aligned with tabular figures.
- [ ] Uppercase is rare. Where the project uses it, it has extra tracking. Body copy does not.
- [ ] Monospace appears only on code, commands, paths, and IDs. Menus and options use the body font.
- [ ] Small text remains readable. Use regular or heavier weights when thin strokes lose clarity.
- [ ] The face is readable at 14–16px, or it is only used for short large titles.
- [ ] Font sizes are in rem, not em. Inputs are at least 16px on touch screens.
- [ ] Custom fonts have suitable fallbacks, a generic family, and the language coverage the product needs.
- [ ] Dense app UI and tables keep stable, readable sizes. Marketing pages, articles, and headings may use fluid sizing.
- [ ] Fluid type uses `100cqi` with `container-type: inline-size` on the parent for components, or `100vw` for page-level type.
- [ ] Each unit ties its size to the right source: rem for scales, px for hairlines, em for local tracking, `cqi` or vw for fluid sizes.
- [ ] Fluid text keeps rem limits and a rem part in its fluid size, never viewport or container units alone. Check the page at 200% zoom and with a 20px default font size.

## Output

In your final response, name the principles from this skill that changed a material choice and state the choice each changed. Use `skill / Principle name` with a short explanation. Cite only skills you read, and omit principles that did not affect the work. Leave the list out when another loaded skill limits what the reply may contain.

## Example

Before: a nested em size, centered paragraph, and a centered price next to a title.

```css
.card h2 { font-size: 2.4em; text-align: center; letter-spacing: 0; }
.card p { font-size: 0.9em; line-height: 1.5; text-align: center; width: 100%; }
.price { font-size: 14px; vertical-align: middle; }
```

After: scale steps, a reading measure, baseline alignment, tighter display leading.

```css
.card {
  font-family: system-ui, sans-serif;
}
.card h2 {
  font-size: 1.875rem;
  line-height: 1.15;
  letter-spacing: -0.01em;
  font-weight: 600;
}
.card p {
  font-size: 1rem;
  line-height: 1.5;
  max-width: 65ch;
  text-align: left;
}
.title-row { display: flex; align-items: baseline; justify-content: space-between; gap: 1rem; }
.price { font-size: 0.875rem; font-variant-numeric: tabular-nums; color: var(--color-gray-600); }
```
