---
name: layout-spacing
description: Use when setting widths, columns, padding, or gaps, or when a layout feels cramped, stretched, or ambiguously grouped. Applies a spacing scale and keeps each region only as wide as its content needs.
---

# Layout and spacing

**Trigger:** Load when placing elements, choosing widths, or fixing a layout that feels either cramped or stretched across the viewport.

## Apply this skill

Follow the user's requirements and the project's existing design system first. Use these defaults where the project leaves a choice open. Treat a departure as a finding only when you can show a usability, accessibility, or consistency problem.

## Principles

- **Choose density deliberately.** Start with too much space, then remove it. Adding the smallest margin that "doesn't look broken" leaves the UI at the edge of cramped. Extra room that feels slightly generous on one component usually looks right in the full screen. Dense layouts are allowed when a lot of data must stay on one screen. Make that a choice, not the default.
- **Use a meaningful scale.** Use a scale whose steps are far enough apart to matter. A 4px grid still makes you pick between 120 and 124. Small sizes need closer steps because a few pixels are a large percentage. Large sizes need bigger jumps because 20px on a 500px card is noise. Keep adjacent steps at least about 25% apart. Build the scale from a 16px base instead of inventing values per component.
- **Let content set the width.** You do not have to fill the window. If a form only needs about 600px, give it 600px. Full-bleed navigation does not force full-bleed content. When a narrow block looks lonely on a wide page, add a second column of supporting content instead of stretching the form. If a large canvas makes you over-spread a small UI, design at about 400px first, then relax only the parts that were compromises.
- **Match sizing to the region.** A column grid is a tool, not a rule. Percentage columns are right when regions should grow together. They are wrong when a region has a natural size. A sidebar at 25% becomes too wide on a large monitor and too narrow on a small one. Give the sidebar a content-appropriate width, and let the main region flex. Collapse or reposition it when the viewport cannot fit both. Give cards and dialogs a max-width and let them shrink only once the viewport is smaller than that max. Do not jump them between column counts in a way that makes the medium layout wider than the large one.
- **Scale elements independently.** Do not lock every measurement to one ratio. A headline that is 2.5 times the body size on a desktop is often too big once the body drops to 14px. Large elements should shrink faster than small ones. Inside a component, padding should not be a fixed em of the font size. Small controls want tighter padding. Large controls want more generous padding, chosen from the scale on their own.
- **Place controls by what they change.** Put each control next to the thing it changes. A sort control sits on its column, a filter sits above its list, and a field's action sits on the field. A toolbar at the top of the page that changes one card far below makes the user hunt for the effect.
- **Fit the task on the first screen.** Each view has one dominant element, and the main content sits above the fold on a 14-inch laptop, about 1440 by 900 CSS px. Use the project's shared page container if it has one. Inside it, let tables and rows use the available width before you wrap or truncate them. Then check a narrow width.
- **Align and size siblings exactly.** Pick one alignment per section. Align items to the pixel, and give sibling controls in a row the same height. Put padding on the parent, not on each child, so the edges line up without per-item fixes.
- **Hold the layout still.** Reserve space for loading, hover, and selected states so nothing moves when they change. Do not change font weight on selection, because the text gets wider. Use one skeleton that matches the final layout. Do not chain skeletons, and do not flash an empty state before data arrives.
- **Space explains grouping.** Space explains grouping when there is no box. The gap around a group must be clearly larger than the gap inside it. Equal space between a label and its field, and between that field and the next label, makes the pairs ambiguous. The same trap shows up above headings, between list items that wrap, and between horizontal clusters.

## Defaults

Suggested spacing and sizing scale, in px, when the project has none. Write each step in rem (`px / 16`) so spacing grows with the user's font-size setting. [Typography](../typography/SKILL.md) covers when another unit fits better. Content widths, percentages, hairlines, and optical corrections can require other values:

`4, 8, 12, 16, 24, 32, 48, 64, 96, 128, 192, 256, 384, 512, 640, 768`

| Job | Step |
| --- | --- |
| Icon in a compact control | 16 or 24 |
| Tight padding inside a small button | 8 by 12 |
| Label to its control | 4 or 8 |
| Between stacked groups | 24 or 32 |
| Section break | 48 or 64 |
| Reading measure | 65ch, from [typography](../typography/SKILL.md) |
| Form or narrow card | max-width 384 or 512 |
| Sidebar | fixed 256, main region flexes |
| Starting canvas | about 400px wide, then expand |

Group gap should be about twice the inner gap. If the inner gap is 8, the next group starts at 16 only when that is unmistakably larger, otherwise 24.

## Checklist

- [ ] Repeated spacing uses project tokens. A value outside the suggested scale is not a defect by itself.
- [ ] Density fits the task, including intentionally compact data screens.
- [ ] Nothing is stretched to the viewport just because the viewport is wide.
- [ ] Sidebars and other fixed-content regions use a fixed width. Percentage widths are reserved for regions that should actually flex.
- [ ] Cards and dialogs use max-width and shrink only below that cap.
- [ ] Headings and padding are not a constant em multiple of body size across breakpoints.
- [ ] Space inside a group is visibly smaller than space around it, in both axes.
- [ ] Each control sits next to the thing it changes.
- [ ] The dominant element and the main content are visible at about 1440 by 900 without scrolling. Rows use the available width before truncating.
- [ ] Each section has one alignment. Sibling controls share a height. Padding lives on the parent.
- [ ] Loading, hover, and selection do not move content. One skeleton matches the final layout, and no empty state flashes while loading.
- [ ] A screenshot still shows which label belongs to which control with the borders removed.

## Output

In your final response, name the principles from this skill that changed a material choice and state the choice each changed. Use `skill / Principle name` with a short explanation. Cite only skills you read, and omit principles that did not affect the work. Leave the list out when another loaded skill limits what the reply may contain.

## Example

Before: one cramped column, ambiguous gaps, and a form stretched to the page.

```css
.page { padding: 10px; }
.field { margin-bottom: 10px; }
.field label { display: block; margin-bottom: 10px; }
.field input { width: 100%; }
```

After: scale steps, a cap on the form, and a larger gap between groups than inside them.

```css
.page { padding: 2rem; }
form { max-width: 24rem; display: grid; gap: 1.5rem; }
.field { display: grid; gap: 0.5rem; }
.field input { width: 100%; }
```

```html
<form>
  <div class="field"><label for="room">Room</label><input id="room" /></div>
  <div class="field"><label for="when">When</label><input id="when" type="datetime-local" /></div>
</form>
```
