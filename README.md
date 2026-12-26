<div align="center">

<h1>Design handoff</h1>

**Turns a finished mockup or HTML prototype into a dev-ready design handoff spec - a token map, a full component-state inventory, and accessibility notes an engineer can build from without pinging you.**

[![CI](https://img.shields.io/github/actions/workflow/status/humbleteam/design-handoff/validate.yml?branch=main&style=for-the-badge&logo=github&label=CI)](https://github.com/humbleteam/design-handoff/actions/workflows/validate.yml)
[![GitHub stars](https://img.shields.io/github/stars/humbleteam/design-handoff?style=for-the-badge&logo=github&color=181717)](https://github.com/humbleteam/design-handoff/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/humbleteam/design-handoff?style=for-the-badge&color=339933)](https://github.com/humbleteam/design-handoff/commits/main)
[![License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-skill-D97757?style=for-the-badge&logo=anthropic&logoColor=white)](https://github.com/humbleteam/design-handoff/blob/main/SKILL.md)

</div>

Design handoff is a Claude Code skill that reads a mockup, screenshot, or HTML prototype and writes a markdown spec: dimensions, layout measurements, a token map, component states, accessibility annotations, and open questions. The output is one file per screen. The rule that makes it useful: anything not visible in the source becomes an open question, never a guess.

## Table of contents

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Usage](#usage)
- [Example output](#example-output)
- [How it works](#how-it-works)
- [How is this different from just asking the model?](#how-is-this-different-from-just-asking-the-model)
- [FAQ](#faq)
- [Related skills](#related-skills)
- [Who maintains this](#who-maintains-this)

## What it does

- Writes one markdown handoff spec per screen from a mockup image, screenshot, or HTML file.
- Maps every color, font, spacing value, radius, and shadow to an existing design token, or flags it `NEW-TOKEN`.
- Enumerates the eight canonical component states - default, hover, focus, active, disabled, loading, empty, error - flagging whatever the source doesn't show.
- Writes accessibility annotations: landmark roles, accessible names, a focus order, and WCAG 2.2 contrast ratios.
- Lists every asset to export, with a recommended format and size - and raises an open question where the source cannot settle the density ladder or whether an element is an asset at all.
- Closes every spec with a numbered, blocking/non-blocking open-questions list.

## Quick start

**Personal (all projects):**

```bash
git clone https://github.com/humbleteam/design-handoff ~/.claude/skills/design-handoff
```

**Project only (this repo):**

```bash
git clone https://github.com/humbleteam/design-handoff .claude/skills/design-handoff
```

**Other agents (Cursor, Codex, or any LLM agent):** the skill is plain markdown in the [Agent Skills](https://github.com/humbleteam/design-handoff/blob/main/SKILL.md) format. Paste `SKILL.md` into the agent's system prompt or custom-instructions field.

Restart Claude Code, then run `/skills` (or check `~/.claude/skills/` or `.claude/skills/` directly) to confirm `design-handoff` is listed.

## Usage

- "Here's a screenshot of our checkout screen - write a handoff spec for it." Claude walks the layout region by region and produces a token map and state table for the pay button and promo-code field.
- "This is `pricing.html` and our `tokens.css` - write the handoff spec against our real tokens." Claude maps each value to an existing CSS custom property and flags unmatched values as `NEW-TOKEN`.
- "This mockup only shows the toggle's default state - document what we know and flag the rest." Claude fills in the default row, marking hover/focus/active/disabled as open questions.

## Example output

Excerpt from a spec for a fictional pricing card, default state only, no token set supplied:

```markdown
# Handoff spec: Northwind - pricing card (desktop)

**Source:** pricing-card.png (1 screenshot, default state only)
**Date:** 2026-07-12
**Status:** Draft - 7 open questions, 2 blocking

## 1. Screen summary
- Dimensions: 360 x 480 px (desktop, single card)
- Purpose: Displays one pricing tier with a primary CTA.

## 3. Token map
| Property | Observed value | Mapped token | Status |
|---|---|---|---|
| Card background | #FFFFFF | - | NEW-TOKEN: `surface` (proposed, no token set supplied) |
| CTA label color | #FFFFFF | - | NEW-TOKEN: `text-on-primary` (proposed) - the same value as `surface` on this screen, in a different role; whether the system ties the two is open question #7 |
| Body text color | #1F2937 | - | NEW-TOKEN: `text-primary` (proposed) |
| CTA fill | #2563EB | - | NEW-TOKEN: `primary` (proposed, no token set supplied) |
| Card corner radius | 12px | - | NEW-TOKEN: `radius-lg` (proposed) |

## 4. Component inventory
Source shows default state only - table below is mostly open questions by design.

### CTA button ("Choose plan")
| State | Visible in source? | Spec |
|---|---|---|
| Default | yes | fill `primary`, label #FFFFFF 15px/600, 12px vertical padding |
| Hover | no | OPEN QUESTION #1 |
| Focus | no | OPEN QUESTION #2 |
| Active | no | OPEN QUESTION #3 |
| Disabled | no | OPEN QUESTION #4 |
| Loading | no | OPEN QUESTION #5 |
| Empty | no | not applicable - a button with a fixed label holds no content that can be empty |
| Error | no | OPEN QUESTION #6 |

## 6. Accessibility annotations
- Landmark roles: the card is a `region` with an accessible name from the tier heading.
- Accessible names: CTA button - "Choose plan".
- Focus order: 1) tier heading (not focusable, read order only) 2) CTA button. One list: the
  source is one breakpoint.
- Contrast pairs checked:
  - #1F2937 on #FFFFFF = 14.68:1 - passes (WCAG 2.2 SC 1.4.3, needs 4.5:1 for normal text)
  - #FFFFFF on #2563EB = 5.17:1 - passes (WCAG 2.2 SC 1.4.3, needs 4.5:1 for normal text)
  - Disabled CTA: no pairing to check. The state is not in the source - section 4 has it as
    OPEN QUESTION #4 - so there is no fill and no label color to compute, and marking it exempt
    would assume the control is inoperable, which the one image never said.

## 8. Open questions
1. [BLOCKING] CTA hover fill not shown in source. A hovered button exists whether or not it is styled, so there is nothing to leave unbuilt, and no standard this spec cites sets a hover color - deriving one from `primary` is the guess the spine bans. No default statable.
2. [NON-BLOCKING] CTA focus ring not shown. Default: a 2px `primary` outline, offset 2px. Section 6 cites WCAG 2.2 SC 2.4.7, which requires a visible indicator, so the floor is the standard's and only the exact treatment is open; confirm before ship.
3. [BLOCKING] CTA active fill not shown. Same shape as #1 - a pressed button exists regardless, and a fill or a transform is a value the single default-state image never carried. No default statable.
4. [NON-BLOCKING] Whether a plan can be unselectable at all - an already-current plan, a sold-out tier - is a flow fact one card image cannot show. Default: no disabled affordance is built until the flow fact lands.
5. [NON-BLOCKING] No loading state shown - confirm whether choosing a plan blocks on a request. Default: no loading affordance is built. If it does block, this returns as a blocking question, because a spinner then needs a spec nobody has given.
6. [NON-BLOCKING] No error state shown - confirm whether a failed selection surfaces on this button or elsewhere on the screen. Default: no in-button error affordance is built.
7. [NON-BLOCKING] No token set was supplied. Default: the five proposed names above, which are stated in section 3 and confirmed against nothing - `surface` and `text-on-primary` among them, which hold the same hex in two roles and are proposed as two tokens because nothing in the source says the system ties them. Answering it either way leaves section 6 alone: the two contrast rows above are `#1F2937` on `#FFFFFF` and `#FFFFFF` on `#2563EB`, two different pairs read off the screen, so one token for the two roles would rename a column in section 3 and merge neither row.
```

Section 6 is where the token map stops being the source. Its four color rows hold three
distinct colors, which cross into six ordered foreground/background combinations; the screen
shows two. The two came off the evidence instead - the body text sits on the card surface,
which sections 1 and 2 establish, and the CTA's label sits on its fill, which is the one
section 4 row the source actually filled in. So `text-primary` on `primary` never gets a
ratio, because no text on this screen is dark grey on blue. The two `#FFFFFF` rows are the
clearest case for why a row cannot stand in for a pairing: `surface` and `text-on-primary`
carry one value in two roles, and the screen crosses each with a different partner - the
surface backs the dark body text, the label sits on the blue fill - so a row names a side and
never a pair, even with one row per role. The disabled row is the other half of the same
rule - a state nobody photographed has no pairing, and an exemption claimed for it would be a
guess about whether the control can be clicked.

The two blocking questions are the two that could not state a default, and the five non-blocking ones each write theirs out. That is the whole test - "When is an open question blocking?" in the [FAQ](#faq) states it, and section 8 of `SKILL.md` is the rule. Note that #1 and #3 land on the same tag: both are an unshown fill on a state that exists whatever the build does, and a spec that blocked on hover while waving the active state through would be sorting by which row it reached first. The Empty row is the other half of the test: a fixed-label button holds no content that can be absent, so the artifact answers that row and it never becomes a question at all.

### When the disabled state arrives

Same card, second source: `pricing-card-current.html`, the tier the user is already on. Its
button is `<button class="cta" disabled>Current plan</button>`, the stylesheet sets the fill
to `#E5E7EB` and the label to `#9CA3AF`, and under the button sits a 14px helper line, "You
are on this plan", in `#6B7280` on the card surface. Excerpt of the rows that change:

```markdown
## 4. Component inventory
### CTA button ("Choose plan" / "Current plan")
| State | Visible in source? | Spec |
|---|---|---|
| Disabled | yes (pricing-card-current.html) | fill #E5E7EB, label #9CA3AF "Current plan", `disabled` attribute set |

## 6. Accessibility annotations
- Contrast pairs checked:
  - #1F2937 on #FFFFFF = 14.68:1 - passes (WCAG 2.2 SC 1.4.3, needs 4.5:1 for normal text)
  - #FFFFFF on #2563EB = 5.17:1 - passes (WCAG 2.2 SC 1.4.3, needs 4.5:1 for normal text)
  - Disabled CTA label #9CA3AF on #E5E7EB = 2.05:1 - exempt - inactive component (SC 1.4.3 Incidental, SC 1.4.11)
  - Helper line #6B7280 on #FFFFFF = 4.83:1 - passes (WCAG 2.2 SC 1.4.3, needs 4.5:1 for normal text)
```

The disabled row keeps its ratio and drops the verdict. 2.05:1 would fail as ordinary text,
and a spec that reported it as a failure would get the label darkened until it passed, which
erases the one signal that the button cannot be pressed. The exemption rests on the `disabled`
attribute, not on the grey: the same colors on a button that still submits would be active,
checked like any other row, and a screenshot alone that never says which is an open question
rather than an exemption. The helper line is the boundary on the other side. It sits beside
the inactive control but is not part of it, so it is ordinary text and gets a pass or fail
like the body copy. The same source also answers open question #4 - an already-current plan
is unselectable - so that question closes, and section 3 gains `NEW-TOKEN` rows for the three
new colors, each in its own role.

## How it works

- **The no-invention rule is the spine.** A value or state not visible in the source becomes a numbered open question.
- **One spec per screen.** Same-layout images with only a state changed count as one screen; different screens get separate files.
- **Layout is walked in reading order**, with spacing marked `(estimated)` when estimated from proportions, not measured.
- **Token matching uses a tolerance.** A value within a few pixels, or a close color match, counts as that token; anything else is `NEW-TOKEN`.
- **Component states are checked against a fixed list of eight**: default, hover, focus, active, disabled, loading, empty, error.
- **Accessibility annotations cite WCAG 2.2 success criteria** by number (SC 1.4.3 text contrast, SC 1.4.11 non-text UI components), including where a criterion exempts a pairing: a disabled control's own text and fill are an inactive component under both, so the row is written and marked exempt rather than failed.
- **Conflicting evidence is flagged, not resolved.** Two screenshots with different padding for one region produce a documented conflict, not an average - as long as both claim the same theme and breakpoint. The same region at two declared breakpoints, or in light and dark, is a variant carried as two columns in the token map, not a disagreement to resolve.
- **Every open question is tagged blocking or non-blocking**, so a reviewer can tell if the spec is ready to build. The tag is readable off the line rather than judged: a non-blocking question writes out the default implementation proceeds on, and a default is only statable from a standard the spec already cites or from not building the thing at all. Where neither is available the tag is blocking, which keeps the blocking count a number a reviewer can check instead of a mood.
- **The assets list is held to the same standard as the rest.** A raster asset's `@1x/@2x/@3x` ladder follows from the target platforms, and a mockup does not name them; a divider or chevron may be an exported file or pure CSS. Both become numbered open questions rather than confident spec lines.

## How is this different from just asking the model?

A bare prompt like "write a dev spec for this screen" produces clean prose that fills gaps: a plausible hover color, a disabled state nobody showed you. It skips contrast ratios, focus order, and asset sizes, because nothing asks for them by name. This skill pins a fixed section order, forces a match-or-flag decision for every token, and turns every unseen state into a counted, tagged question. The output is a file a developer can check off, not a paragraph to re-verify against the mockup.

## FAQ

**What should a design handoff include?**
Exact dimensions, layout measurements, a token map, all component states, behavior notes, accessibility annotations, an asset export list, and open questions - eight sections.

**How do I write a design spec for developers?**
Separate what's visible - measurements, colors, states - from what you're assuming, and keep assumptions in a numbered open-questions section, not spec lines.

**How do I document component states?**
Check every interactive element against a fixed list: default, hover, focus, active, disabled, loading, empty, error. Most mockups show only two or three. Each of the rest gets `not applicable` with a reason you can read off the artifact - a button with a fixed label holds no content that can be empty - or a numbered open question. A reason that needs a fact the source never showed is an invention, not a dismissal.

**What is a design handoff checklist?**
Dimensions, layout measurements, token mapping, all eight component states, accessibility roles and contrast, an asset list, and open questions. `references/handoff-template.md` in this repo is that checklist.

**Can Claude generate a design handoff spec from a screenshot?**
Yes - paste the screenshot with a prompt like "write a handoff spec for this screen". Dimensions get marked `(estimated)` when the screenshot lacks exact pixel data.

**Can one handoff spec cover mobile and desktop?**
Yes. Breakpoints of the same screen stay in one file: section 2 gets a subsection per breakpoint, and the token map splits its observed-value column into one column per breakpoint while keeping one row and one token name per property. A padding that steps from 16px to 32px is a variant of one screen, not conflicting evidence - the same handling a light and dark pair of the same screen gets. The component-state table splits the same way: one row per state, with what the source showed carried per breakpoint, so a state shown at one width is never recorded as observed at the other. Accessibility annotations split on that axis too: where the two widths read in a different order, section 6 carries one numbered focus order per breakpoint, while contrast stays one check per theme because a width change does not change color.

**When is an open question blocking?**
When no default can be stated. The tag is read off the question's own line rather than judged: `NON-BLOCKING` means the line writes out the default implementation proceeds on, and a default is only statable from one of two places - a standard the spec already cites, or not building the thing at all. An unshown focus ring has the first (WCAG 2.2 SC 2.4.7 requires a visible indicator, so the floor is the standard's and only the treatment is open). An unshown disabled, loading, empty or error state has the second (nothing gets built until someone says whether the state exists in the flow). An unshown hover or active fill has neither: the state exists whatever the build does, so there is nothing to leave out, and the color would have to be derived from another color, which is the guess the spine bans. That one is `BLOCKING`. The list covers all seven non-default states section 4 enumerates, which is what keeps the blocking count countable: a state the test never placed would arrive with no statable default and take `BLOCKING` by default, reading as one more blocker than the screen earns. A `NON-BLOCKING` question with no default written out is tagged by feel, and the blocking count in the status line is then a number nobody can check.

**What's the difference between a design handoff spec and a style guide?**
A style guide documents a design system's tokens in general. A handoff spec documents one screen against that system: which tokens it uses, what's unresolved.

**How many states should I document for a button?**
Eight, every time - default, hover, focus, active, disabled, loading, empty, error. The count is fixed; what varies is how each row is answered. A state visible in the source gets a spec line, a state the artifact itself rules out gets `not applicable` with a one-clause reason, and everything else becomes a numbered open question. There is no fourth answer, and "this button probably has no loading state" is not one of the three: whether choosing a plan blocks on a request is a flow fact, and a static mockup does not carry it. A whole component can be skipped - a static badge with no interactive affordance gets no table at all - but a row inside a table never is, because a row nobody answered reads exactly like a state nobody needs.

**What if two screenshots of the same screen show different spacing?**
The spec says so; it does not average them or pick one. When two sources claim the same theme and the same breakpoint and disagree on a padding or a gap, section 2 flags it as a conflict and names both values, so the designer settles it. When the two sources sit under different declared conditions - 375 and 1440, or light and dark - the difference is not a conflict. It is a variant, and it goes into the per-condition columns of the token map as one row carrying both values.

**What happens to redlines and notes drawn on the mockup?**
They are read, not drawn into the spec. Redline measurements, spec callouts, numbered pins and sticky notes are not part of the design, so their colors, type and strokes never enter the token map or the component inventory, and layout is measured around them. What they say is source, though. A redline that reads `24` between two regions is a stated value, so section 2 writes the gap as `24px (annotated)` instead of an estimate, and a note that reads "fades in, 200ms" or "validates on blur" is behavior evidence for section 5. If the redline says 24 and the pixels measure 20, that is a conflict: the spec names both values and picks neither, because either the mockup or the note may be out of date. A note also covers only what it names. A callout giving one button's hover color fills that button's hover row, not every button's, and a note with no breakpoint on a spec covering mobile and desktop becomes an open question for the breakpoint it does not mention.

**Do I need to give it our design tokens?**
No, but the token map reads differently without them. With a token set - a CSS file of custom properties, a JSON token file, or a plain description of the palette and scales - each observed value is matched to the nearest existing token within a small tolerance, and a value with no match becomes `NEW-TOKEN`, named in your system's own convention when one is visible. Without a token set, every row is `NEW-TOKEN (proposed)`: the spec drafts a full set from the screen and says plainly that none of it is confirmed against a real system. Either way the map keeps one row per role, so a card surface and a button label that both read `#FFFFFF` are two rows with two names, and with no token set to settle it, whether they should be one token is an open question rather than a merge.

## Related skills

Part of a 10-skill open-source kit for design teams by Humbleteam.

- [design-review](https://github.com/humbleteam/design-review) - structured UX critique with a 0-4 score, Before/After/Why fixes, and a citation for every claim.
- [ascii-wireframes](https://github.com/humbleteam/ascii-wireframes) - three distinct layout hypotheses as ASCII wireframes before any hi-fi work.
- [html-mockup](https://github.com/humbleteam/html-mockup) - census-first HTML mockups that match a reference screenshot: exact palette, item counts, component states.
- [extract-design-tokens](https://github.com/humbleteam/extract-design-tokens) - pull palette, type, spacing, radii, and shadows from a URL or screenshot into CSS variables and JSON.
- [audit-design-tokens](https://github.com/humbleteam/audit-design-tokens) - find token drift in a codebase: raw hex values, off-scale spacing, near-duplicate colors.
- [design-qa](https://github.com/humbleteam/design-qa) - a pre-ship design QA gate: states, contrast, touch targets, breakpoints, keyboard paths.
- [accessibility-audit](https://github.com/humbleteam/accessibility-audit) - WCAG 2.2-grounded accessibility review with success-criterion citations and severity levels.
- [ux-writing](https://github.com/humbleteam/ux-writing) - interface copy that reads human: plain-verb microcopy rules and an AI-tell strip pass.
- [design-brief](https://github.com/humbleteam/design-brief) - extract a 5-bullet design brief from messy project inputs, with a gap report for what is missing.

## Who maintains this

[Humbleteam](https://humbleteam.com/) is a digital product design and AI-engineering studio: founded in 2017, working from Prague and Dubai, with 80+ digital awards to the name, including 14 Awwwards wins, a Webby, and a Red Dot. We design digital products for startups and enterprises in fintech, healthtech, sports, and AI, and we build AI infrastructure for design teams - agents, workflows, and skills like this one.

This skill is distilled from the internal playbooks we run on client work: the same checklists behind the case studies at [humbleteam.com/work](https://humbleteam.com/work), for clients like Tinder and Acronis.

- The full 10-skill kit: [Related skills](#related-skills) above, or all repos at [github.com/humbleteam](https://github.com/humbleteam)
- What we do with AI for design teams: [humbleteam.com/ai](https://humbleteam.com/ai)
- Design and AI writing: [humbleteam.com/blog](https://humbleteam.com/blog)
- LinkedIn: [linkedin.com/company/humbleteam](https://www.linkedin.com/company/humbleteam/)
- Talk to us: [hi@humbleteam.com](mailto:hi@humbleteam.com)

Issues and PRs welcome.

MIT - see [LICENSE](LICENSE).
