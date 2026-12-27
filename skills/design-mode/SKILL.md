---
name: design-mode
description: Use when starting a screen, feature, or visual redesign, before picking chrome, colors, or decoration. Sets feature-first scope, grayscale structure, restraint, personality, and constrained tokens, then tells you which topic skill to load.
---

# Design mode

**Trigger:** Load this before building a new view or restyling one, and stay here until the feature, fidelity, and personality are decided.

## Apply this skill

Follow the user's requirements and the project's existing design system first. Use these defaults where the project leaves a choice open. Treat a departure as a finding only when you can show a usability, accessibility, or consistency problem.

## Principles

- **Feature before shell.** Design the next feature, not the application shell. Navigation, page width, and logo placement fall out of real screens. A share-file task needs a recipient, a note, an expiry, and a send action long before it needs a sidebar.
- **Structure before decoration.** Stay low-fidelity until the structure works. Ignore typefaces, shadows, and icons at the start. If the tool keeps pulling you into detail, sketch with a fat marker or block boxes in grayscale. Color comes after spacing, size, and contrast already explain the screen. Decide the interaction model and the motion budget with the structure, not after it. Keyboard actions and anything people do 100 or more times a day get no animation. Curves and durations are decoration, so they wait.
- **Ship the useful slice.** Treat mockups as disposable. Ship a working slice instead of specifying every edge case up front. Design the smallest useful version, build it, then design the next feature. Drop anything you are not ready to implement. A notes field without attachments is shippable; a paperclip that implies attachments you will not build blocks the whole feature.
- **Earn every element.** Each element on the screen must help the user act. Cut counts, timestamps, KPI tiles, and share bars the user cannot act on. Hide a section that does not apply instead of showing it empty. Show a summary first and cap long lists behind "Show more". Keep the page plain but not bland: one strong visual anchor, the rest quiet. Before you show a screen, critique it and delete more. When you remove UI, remove the code, data, and styles that only existed to feed it.
- **Leave out generated-looking decoration.** Some decoration marks a screen as machine-made before anyone reads it. By default leave out glows, gradients on controls and cards, pulsing dots, sparkle icons, emoji used as icons, a colored left border used as an accent, borders nested inside borders, and badges on the default case. Each of these replaces a decision about hierarchy with ornament. Promotional and upsell surfaces may use color and repeat a call to action.
- **Compare structures before a redesign.** For a large redesign, draft about three structurally different options, not three color variants of one layout. Use `prototype` or a design tool if one is available. When the user is available to choose, wait for that choice before building.
- **Choose a coherent personality.** Pick a personality on purpose and keep it. The concrete levers are type genre, color temperature, corner radius, and voice. A serious tool can use a neutral or serif face, near-zero radius, and plain language. A playful tool can use a rounded face, large radius, and casual labels. Use the project's radius roles consistently. Different roles can use different radii, such as a pill badge and a rectangular panel. Look at products your users already trust, and do not clone a direct competitor. When you name a family, paste the matching `font-family` from [typography](../typography/SKILL.md) after it.
- **Constrain repeated decisions.** Decide from a short list. Predefine type size, weight, line height, color, space, size, radius, border width, shadow, opacity, duration, and easing. When choosing, try the scale step you guess and its two neighbors. Two of the three are usually wrong. Add a new system the second time you hesitate over the same kind of value. Prefer an existing token and an existing component. When you change a shared pattern, apply the change to every sibling page that uses it. Add a value when the content, optical alignment, or a documented product requirement earns the exception.

## Defaults

When the project has no established direction, use one of these starting points:

| Personality | Type | Radius | Hue feel | Voice | Motion |
| --- | --- | --- | --- | --- | --- |
| Plain product | System UI | 6px | Familiar blue or teal | Direct, no jokes | Strong ease-out, 150–250ms |
| Formal | Transitional for titles, System UI for UI | 0 | Ink, stone, a restrained gold or green | Complete sentences | Same timing, no bounce |
| Playful | Rounded Sans | 16px | A clear non-corporate hue | Short, friendly | Spring with 0.15–0.25 bounce |

Shared constraints until a topic skill replaces them:

- Spacing and size steps stay at least ~25% apart. Start from 16.
- Two weights only for UI text: 400–500 for body, 600–700 for emphasis. No weight under 400 below 20px.
- A small set of radius roles, reused consistently.
- Grayscale first: near-black, mid gray, light gray on an off-white canvas.
- Motion: `--ease-out: cubic-bezier(0.23, 1, 0.32, 1)` for elements that enter or exit, and `--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1)` for movement on screen. Never `ease-in` on UI. Durations: 100–160ms for press feedback, 125–200ms for tooltips, 150–250ms for menus, and up to 500ms for modals and drawers. Keep other UI motion under 300ms. These values come from Emil Kowalski's skills.

## Checklist

Apply this to the diff or the screenshot before any polish.

- [ ] The scope serves the requested task. New application chrome has a concrete purpose in that task.
- [ ] Controls that imply unbuilt behavior are gone.
- [ ] Every element helps the user act. Data the user cannot act on and sections that do not apply are gone.
- [ ] No glows, control gradients, pulsing dots, sparkle or emoji icons, accent left borders, nested borders, or badges on the default case.
- [ ] A large redesign compared structurally different options before one was built.
- [ ] With color removed, size, weight, and space still show what matters.
- [ ] The motion budget is set. Keyboard actions and anything used 100 or more times a day do not animate.
- [ ] Type, radius roles, and tone fit the established product or a named direction for a new product.
- [ ] Repeated sizes, colors, and shadows use project tokens. Any additions have a concrete purpose.
- [ ] The next skill below is loaded only for a decision this change actually makes.

## Load a topic skill

| You are deciding | Load |
| --- | --- |
| What should stand out, labels, actions | [hierarchy](../hierarchy/SKILL.md) |
| Headings, labels, buttons, help text, numbers | [ui-copy](../ui-copy/SKILL.md) |
| Space, width, columns, grouping | [layout-spacing](../layout-spacing/SKILL.md) |
| Font, measure, line height, alignment | [typography](../typography/SKILL.md) |
| Palette, shades, contrast, status | [color](../color/SKILL.md) |
| Shadows, inset, overlap | [depth](../depth/SKILL.md) |
| Photos, icons, avatars, uploads | [images](../images/SKILL.md) |
| Empty states, borders, accents, defaults | [finishing-touches](../finishing-touches/SKILL.md) |
| Whether the screen is ready | [ui-review](../ui-review/SKILL.md) |
| Motion, gestures, or press and hover states | The skills named in Flow below |

For a pass over a whole screen, load [ui-review](../ui-review/SKILL.md) and let it run the other checklists. Do not load every topic skill "just in case" on a one-line copy change.

## Flow

Work through these steps in order. A skill name in code font comes from Emil Kowalski's skills at [emilkowalski/skills](https://github.com/emilkowalski/skills). Skip any that are not installed.

1. Decide. Stay in this skill for scope, personality, and tokens. Load `ui-research` when you do not know how good products solve the problem. Load `prototype` when two directions are both plausible and words cannot settle them.
2. Build. Load `pick-ui-library` when the task needs a dependency. Set structure with [hierarchy](../hierarchy/SKILL.md), [ui-copy](../ui-copy/SKILL.md), [layout-spacing](../layout-spacing/SKILL.md), and [typography](../typography/SKILL.md). Then set surfaces with [color](../color/SKILL.md), [depth](../depth/SKILL.md), and [images](../images/SKILL.md). Add motion with `animate`, `choreograph` for several moving parts, or `gestures` for drag and swipe.
3. Polish. Load [finishing-touches](../finishing-touches/SKILL.md) for how the screen looks at rest. Load `emil-design-eng` for press, hover, and transition states.
4. Verify. Load [ui-review](../ui-review/SKILL.md). It sends motion and runtime checks to the skills that cover them.
5. Learn. At the end of the session, run `learn-taste` to turn the user's corrections into rules in DESIGN.md. Those rules are part of the project's design system, so they override this suite's defaults.

## Output

In your final response, name the principles from this skill that changed a material choice and state the choice each changed. Use `skill / Principle name` with a short explanation. Cite only skills you read, and omit principles that did not affect the work. Leave the list out when another loaded skill limits what the reply may contain.

## Example

A team is adding "schedule a workshop." The first mock is a full app: sidebar, top search, settings gear, and a calendar with drag-and-drop, waitlists, and file attachments. None of that is in this milestone.

After, the only UI is the feature, in grayscale, plain personality, 6px radius:

```html
<form style="max-width: 28rem; display: grid; gap: 1.5rem; font-family: system-ui, sans-serif; color: #1c2430">
  <header>
    <h1 style="font-size: 1.25rem; font-weight: 600; margin: 0">Schedule a workshop</h1>
    <p style="margin: 0.25rem 0 0; color: #5c6b7a">People get a calendar invite when you publish.</p>
  </header>
  <label>Title <input name="title" /></label>
  <label>When <input type="datetime-local" name="when" /></label>
  <label>Seats <input type="number" name="seats" min="1" /></label>
  <button type="submit" style="justify-self: start; background: #2a3340; color: white; border: 0; border-radius: 6px; padding: 0.5rem 0.75rem">
    Publish workshop
  </button>
</form>
```

Load [hierarchy](../hierarchy/SKILL.md) if the submit action is competing with secondary links, [layout-spacing](../layout-spacing/SKILL.md) before tuning the gaps, and [color](../color/SKILL.md) only after the grayscale version reads clearly. Waitlist and attachments stay out until a later cycle.
