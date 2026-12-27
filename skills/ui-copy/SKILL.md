---
name: ui-copy
description: Use when writing or reviewing the words in an interface, including headings, labels, help text, buttons, empty states, and numbers shown as proof. Use when a screen over-explains, repeats itself, leaks internal names, or reads like marketing.
---

# UI copy

**Trigger:** Load when adding or changing visible text, or when a screen feels wordy, cute, or generic.

## Apply this skill

Follow the user's requirements and the project's existing design system first. Use these defaults where the project leaves a choice open. Treat a departure as a finding only when you can show a usability, accessibility, or consistency problem.

## Principles

- **Write only what the user needs to act.** Delete any sentence the user does not need in order to decide or act. A screen that explains every field teaches people to skip the text. Move a useful but secondary explanation into a disclosure or a tooltip. Keep anything the user must know to succeed visible.
- **Name things the way users do.** Use the words customers already use, and keep one term per concept on every surface. If settings says "workspace", the header does not say "org" and the API error does not say "tenant". Keep table names, enum values, and internal service names out of the UI unless that term is part of the product.
- **State each fact once.** Show a fact in one place per page. A count in the heading, the tab, and a badge is three places to keep in sync and two chances to disagree.
- **Give each input one label.** A field needs one visible label. Add text under it only for an error or for a requirement the user cannot guess, such as a format. A sublabel that restates the label is noise.
- **Write literally.** Say what the thing is or does. No slogans, puns, cute headings, or "X, not Y" contrasts. "Billing" beats "Money matters". "Invoices are sent on the 1st" beats "Never chase a payment again".
- **Name the action on the button.** A button says what happens when it is pressed: "Create project", "Send invite", "Delete 3 files". "Submit", "OK", and "Continue" make people read the page around the button to know what they agreed to.
- **Show real numbers or none.** Do not invent metrics, counts, or speed claims such as "6,545+ happy teams" or "7× faster". Show real data or the actual product. A placeholder number reads as fact to everyone who sees the screen.
- **Let layout do the formatting.** Text tricks stand in for structure. Avoid eyebrow labels above headings, zero-padded numbering ("01", "02"), and all-caps labels. Do not join words with separator characters such as `·` or `|`. Do not decorate headings or lists with glyphs such as `¶`, `§`, or `→`. When two facts sit together, use a line break, a phrase, or a layout that groups them.

## Defaults

| Element | Default |
| --- | --- |
| Page heading | The noun or the task: "Invoices", "Invite people" |
| Button | Verb + object, sentence case |
| Destructive confirm | Repeat the object and count: "Delete 3 files" |
| Help text | None, unless it is an error or an unguessable requirement |
| Empty state | What the user gets, then one action. See [finishing-touches](../finishing-touches/SKILL.md) |
| Secondary explanation | Tooltip or disclosure next to the thing it explains |
| Two facts on one line | A phrase ("Producer in Studio B") or two lines, not a separator |

Promotional and upsell surfaces are the exception to "once" and "literal". They may repeat a call to action, but their numbers must still be real.

## Checklist

- [ ] Every sentence on the screen helps the user decide or act. Removing any one would lose something.
- [ ] One concept has one name across the screen and its neighbors. No internal identifiers or jargon unless they are product terms.
- [ ] No fact appears twice on the page.
- [ ] Each input has one label. Help text exists only for errors and unguessable requirements.
- [ ] Headings are literal. No slogans, puns, or "X, not Y".
- [ ] Every button names its action.
- [ ] Every number is real or comes from the product's data.
- [ ] No eyebrow labels, zero-padded numbering, all-caps labels, separator characters between words, or decorative glyphs.

## Output

In your final response, name the principles from this skill that changed a material choice and state the choice each changed. Use `skill / Principle name` with a short explanation. Cite only skills you read, and omit principles that did not affect the work.

## Example

Before: an eyebrow, a slogan, a restated sublabel, a duplicated count, and a generic button.

```html
<p class="eyebrow">01 · TEAM</p>
<h1>Collaboration, not chaos</h1>
<p>Invite teammates to your org so they can collaborate with you in this workspace.</p>
<label>Email <small>The email address of the person you want to invite</small> <input type="email" /></label>
<p>12 members · 3 pending</p>
<button>Submit</button>
```

After: a literal heading, one label, one action that says what it does.

```html
<h1>Invite people</h1>
<label>Email <input type="email" /></label>
<button>Send invite</button>
```

The member count stays where the member list is. Load [hierarchy](../hierarchy/SKILL.md) if the remaining text still competes with the action.
