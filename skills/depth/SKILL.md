---
name: depth
description: Use when adding shadows, borders that should feel raised or inset, or overlap between layers. Use when elevation is random, shadows are decorative only, or a flat UI feels paper-thin.
---

# Depth

**Trigger:** Load when something should feel raised, pressed, inset, or layered above another region.

## Apply this skill

Follow the user's requirements and the project's existing design system first. Use these defaults where the project leaves a choice open. Treat a departure as a finding only when you can show a usability, accessibility, or consistency problem.

## Principles

- **Keep lighting consistent.** Light comes from above. A raised edge that faces the light is lighter. An edge that faces away is darker, and the surface below the object loses a little light. People look slightly down at a screen, so a raised control shows a hint of its top lip and hides the bottom lip. An inset well shows the opposite: a lighter bottom lip, and a small shadow just inside the top where the rim blocks the light. On a neutral surface, a translucent white edge is fine. On a saturated fill, pick an opaque lighter step by hand, because translucent white dulls the hue underneath.
- **Use restrained depth cues.** Keep it short of photoreal. A couple of pixels of shadow and a subtle edge are enough. Real outlet and window-frame shadows are sharp and close, not a huge blur on a button.
- **Tie elevation to layering.** Shadow distance is elevation, not decoration. A tight, small shadow sits just off the page. A broader, softer shadow feels closer to the viewer and pulls focus. Use the small step for buttons, a middle step for menus and popovers, and the largest for modal dialogs. Define about five shadows and reuse them. On press or drag, move the element up or down that scale: a dragged row jumps forward, a pressed button drops to a smaller shadow or none.
- **Change elevation without repainting.** An animated `box-shadow` repaints the element on every frame. For hover, put the higher shadow on a pseudo-element and fade its opacity in over 150ms or less. On press, swap the shadow with no transition and add `transform: scale(0.97)`. Apply hover styles only inside `@media (hover: hover) and (pointer: fine)`, so a tap does not leave a card raised. Do not scale cards on hover.
- **Keep one modal layer.** Never open a modal from inside a modal. The second layer hides the first one's context and makes escape ambiguous. Replace the step in place, move the task to a page or a drawer, or confirm inline.
- **Separate contact and cast shadows.** A convincing shadow is often two shadows. The larger, softer, more offset one is the cast shadow from a direct light. The tighter, darker one is the contact shadow where ambient light cannot reach. As elevation increases, the contact shadow fades. At the highest step it can disappear.
- **Express depth without blur.** Flat UIs can still have depth. Lighter than the background reads as raised. Darker reads as inset. A solid shadow with offset and zero blur lifts a card without a soft glow.
- **Use overlap to show layers.** Overlap makes layers obvious. Let a card cross a section boundary, or let a control hang past its parent. When images overlap, give each a gap in the page color, like a thick border or padding that matches the background, so the photos do not collide.
- **Reserve translucency for floating chrome.** Frosted glass, a translucent fill with `backdrop-filter: blur()`, suits chrome that floats over scrolling content, such as a sticky header, a bottom bar, or a sheet. Structural regions such as sidebars stay opaque on a ramp step. Under `prefers-reduced-transparency: reduce`, make the glass opaque and drop the blur.
- **Show depth on dark surfaces.** A dark shadow almost disappears on a dark canvas. In a dark theme, raise an element with a lighter surface step, and keep the shadow only to separate edges.

## Defaults

Five elevations. The first shadow in each pair is the contact shadow. It fades as the element rises. The second is the cast shadow. Light is a soft top edge, not a white wash. Shadow ink is `--color-gray-900`. The lit edge is `--color-gray-50`. Alpha is written on the OKLCH value.

```css
:root {
  --edge-light: oklch(98.5% 0.002 247.839 / 0.35);
  --elev-1:
    0 1px 1px oklch(21% 0.034 264.665 / 0.08),
    0 1px 2px oklch(21% 0.034 264.665 / 0.06);
  --elev-2:
    0 1px 2px oklch(21% 0.034 264.665 / 0.08),
    0 6px 12px oklch(21% 0.034 264.665 / 0.08);
  --elev-3:
    0 1px 3px oklch(21% 0.034 264.665 / 0.06),
    0 12px 24px oklch(21% 0.034 264.665 / 0.10);
  --elev-4:
    0 2px 4px oklch(21% 0.034 264.665 / 0.05),
    0 24px 40px oklch(21% 0.034 264.665 / 0.14);
  --elev-5: 0 32px 64px oklch(21% 0.034 264.665 / 0.18);
}
.raised {
  box-shadow: var(--elev-1), inset 0 1px 0 var(--edge-light);
}
.inset {
  box-shadow:
    inset 0 1px 2px oklch(21% 0.034 264.665 / 0.12),
    inset 0 -1px 0 oklch(98.5% 0.002 247.839 / 0.65);
}
.flat-lift { box-shadow: 0 4px 0 oklch(21% 0.034 264.665 / 0.12); }
```

| Level | Use |
| --- | --- |
| 1 | Buttons, low cards |
| 2 | Dragged rows, hover cards |
| 3 | Dropdowns, popovers |
| 4 | Drawers |
| 5 | Modal dialogs |

Pressed buttons use no shadow, or drop from 2 to 1.

Hover elevation without a repaint:

```css
.card { position: relative; box-shadow: var(--elev-1); }
.card::after {
  content: "";
  position: absolute;
  inset: 0;
  border-radius: inherit;
  box-shadow: var(--elev-2);
  opacity: 0;
  transition: opacity 150ms cubic-bezier(0.23, 1, 0.32, 1);
  pointer-events: none;
}
@media (hover: hover) and (pointer: fine) {
  .card:hover::after { opacity: 1; }
}
```

## Checklist

- [ ] Raised surfaces are lighter on the top edge and shadow only below, not a glow on all sides.
- [ ] Inset fields and wells are darker along the top inner edge and lighter along the bottom.
- [ ] Shadows follow the project's elevation roles. When adopting the reference system, choose among its five tokens by the layer's role.
- [ ] Low elevations include a tighter contact shadow. The top elevation does not rely on one.
- [ ] Interaction moves elevation: drag forward, press down.
- [ ] Hover and press change elevation without animating `box-shadow`. Hover styles sit behind `(hover: hover) and (pointer: fine)`.
- [ ] If the design is flat, depth still comes from a lighter or darker fill, or a hard offset shadow.
- [ ] Overlapping images have a page-colored gap between them.
- [ ] Frosted glass appears only on chrome over scrolling content, with an opaque fallback for reduced transparency.
- [ ] In a dark theme, raised surfaces are a lighter step than the surface below them.
- [ ] No modal opens another modal.

## Output

In your final response, name the principles from this skill that changed a material choice and state the choice each changed. Use `skill / Principle name` with a short explanation. Cite only skills you read, and omit principles that did not affect the work. Leave the list out when another loaded skill limits what the reply may contain.

## Example

Before: a blur in every direction and a white sheen.

```css
.menu { box-shadow: 0 0 24px rgb(0 0 0 / 0.35); }
.btn { box-shadow: inset 0 0 0 1px rgb(255 255 255 / 0.5); }
```

After: a menu at elevation 3, and a button that shows a top lip plus a short downward shadow. On press, the shadow swaps at once and only the scale animates.

```css
.menu { box-shadow: var(--elev-3); }
.btn {
  box-shadow: var(--elev-1), inset 0 1px 0 var(--edge-light);
  transition: transform 160ms cubic-bezier(0.23, 1, 0.32, 1);
}
.btn:active {
  box-shadow: inset 0 1px 2px oklch(21% 0.034 264.665 / 0.2);
  transform: scale(0.97);
}
```
