---
name: finishing-touches
description: Use when a layout already works and needs polish at rest, or when empty states, borders, bullets, form controls, or section backgrounds still look like browser defaults. Use before calling a screen finished. For press, hover, and transition states, use emil-design-eng.
---

# Finishing touches

**Trigger:** Load when structure, type, and color are already in place and the screen still feels plain, boxed-in, or unfinished. Also load for empty states.

## Apply this skill

Follow the user's requirements and the project's existing design system first. Use these defaults where the project leaves a choice open. Treat a departure as a finding only when you can show a usability, accessibility, or consistency problem.

## Principles

- **Polish existing elements.** Polish what is already on the screen before adding new chrome. Bullets can become icons when each icon names its item's meaning. Otherwise keep plain bullets or none. A quotation can be a large mark in the accent hue. Links can carry a thick underline that overlaps the descenders. Checkboxes and radios can use the product color for the selected state instead of the browser's.
- **Use accents to mark state.** A short bar of color earns its place when it marks the current item: the active nav item, the selected tab, the current step. Do not add a colored left border to cards, alerts, or callouts as decoration. It is one of the most recognizable marks of a generated screen. Let the alert's words, icon, and tint carry it. A thin bar across the top of the layout can carry brand color. One consistent accent beats a new decoration on every panel.
- **Separate regions quietly.** Backgrounds can do more than stay white. Shift a section or a panel to another ramp step so regions separate. Leave gradients, glows, and pulsing dots out of product UI. A marketing background can use a subtle gradient of two hues no more than about 30° apart. Repeating patterns and simple geometric shapes work if their contrast stays low enough that text is untouched. A pattern can run along one edge instead of covering the whole page.
- **Design the next action.** The empty state is the first run, not an edge case. Show one only when the user can add the missing data or the feature is worth nudging them toward. Otherwise hide the section. Design it with the feature: an optional simple mark, a sentence about what the user gets from the feature, and one primary action. Distinguish first use from a filtered result with no matches. Hide controls that cannot help on first use. Keep active filters and a clear-filter action when they explain or resolve an empty result.
- **Use the least necessary separation.** Reach for a border last. A shadow, two neighboring background colors, or a larger gap often separates regions with less noise. If a border and a background change are both present, try deleting the border. Never nest a bordered box inside another bordered box. Shadows that replace borders work best when the element is not the same color as the page behind it.
- **Adapt familiar components.** Components are not stuck in their textbook shape. A menu can be more than a single column of links: groups, a second column, short descriptions, icons. A table can merge related fields into one cell and include a thumbnail when that helps scanning. A clickable row is clickable across its full width, with a cue such as a chevron that shows before hover. Inner scrolling lists hide or restyle the default OS scrollbar. A set of radios that is the point of the screen can be selectable cards. Break the familiar pattern when it makes the choice clearer, not just to be novel.

## Defaults

- State accent thickness: 3px or 4px, in the primary 500 step.
- Active nav: 3px bar on the start or bottom edge, not a second filled button style. Cards and alerts get no side accent. See [hierarchy](../hierarchy/SKILL.md).
- Section bands alternate `--canvas` and `--color-gray-100`.
- Gradient stops stay within 30° of hue and use neighboring lightness steps.
- Pattern or shape on a background: contrast against the background under about 1.2:1 so it cannot be mistaken for content.
- First use: explain what is missing and offer an available next action. An illustration is optional. Filtered results retain filters and a way to clear them.
- Border substitute order: more space, then a background shift, then an elevation-1 shadow, then a 1px border in `--color-gray-200`.

## Checklist

- [ ] Visible lists, quotes, and selection controls are styled for this product where the user will notice the browser default.
- [ ] Accent bars mark the current item or carry brand across the top. Cards, alerts, and callouts have no colored side border.
- [ ] Product UI has no gradients, glows, or pulsing dots.
- [ ] Background changes and decoration help grouping without competing with content. Plain backgrounds are valid.
- [ ] Sections that do not apply are hidden. A shown empty state says what the user gets and offers an available next action. Active filters remain available when there are no matches.
- [ ] Boxes are not outlined by default, and no border sits inside another. Separation is space, background, or shadow first.
- [ ] Clickable rows are clickable across the row and show a cue before hover. Inner scroll areas do not show raw OS scrollbars.
- [ ] Menus, tables, and choice controls that carry the task are not the generic widget if a richer layout would be clearer.

## Output

In your final response, name the principles from this skill that changed a material choice and state the choice each changed. Use `skill / Principle name` with a short explanation. Cite only skills you read, and omit principles that did not affect the work. Leave the list out when another loaded skill limits what the reply may contain.

## Example

Before: a boxed list and a blank first run.

```html
<section style="border: 1px solid #ccc; padding: 12px">
  <p>No projects yet.</p>
  <div>
    <button disabled>Filter</button>
    <button disabled>Export</button>
  </div>
</section>
```

After: no outer border, no decorative accent, a tinted empty state that says what the user gets, and one action.

```html
<section style="background: var(--color-gray-50); border-radius: 12px; padding: 32px; max-width: 32rem">
  <h2 style="font-size: 20px; margin: 0 0 4px">No projects yet</h2>
  <p style="margin: 0 0 16px; color: var(--color-gray-600)">Create one to invite your team and track work.</p>
  <button style="background: var(--color-gray-900); color: white; border: 0; border-radius: 6px; padding: 8px 12px">
    Create a project
  </button>
</section>
```
