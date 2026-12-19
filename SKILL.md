---
name: de-slop-design
description: Audit and fix "AI slop" design tells in vibe-coded websites and UIs: arrows on every button, eyebrows, cream backgrounds, glows, fake stats, scroll fades and more. Use when reviewing, polishing or rescuing AI-generated front-ends.
---

# De-Slop Design

Vibe-coded sites share a recognisable look because models reach for the same defaults every time. This skill finds those defaults, reports them, and replaces them with deliberate design decisions, without breaking the site or inventing facts.

## When to use

Use when the user:
- asks to "fix", "polish", "clean up" or "de-AI" a site that looks generated or templated
- shares a screenshot or repo and says it "feels like AI slop", generic, or samey
- wants a design review or a pre-launch quality pass on AI-assisted front-end code
- wants a CI check or rules file that stops these patterns coming back

Do not use for: building a brand-new design from scratch (use a design skill, then run this as a final pass), backend work, or pure copy edits with no UI.

## Principles

1. **Defaulted vs chosen.** A tell is slop only when it was a default, not a decision. One arrow on a primary CTA that leaves the site is fine; arrows on every button is a tic. Judge each hit by intent.
2. **Replace, don't just delete.** Every removal needs a replacement decision (spacing, hierarchy, real copy), or the page just looks broken and bare.
3. **Never invent facts.** Stats, logos, testimonials, customer counts and uptime figures must come from the owner. If missing, remove the block or leave a visible `TODO`, and tell the user.
4. **Respect the brand.** An existing design system, brand guide or explicit user taste overrides this list.
5. **Don't swap one slop for another.** Replacing Instrument Serif with Playfair, or a glow with a gradient mesh, is not a fix. See `references/replacement-playbook.md`.
6. **Small, reviewable diffs.** Group changes by sign or component. Preserve behaviour, routes and accessibility.

## Quick start

```bash
# 1. audit (zero dependencies, Python 3.8+)
python3 <skill-dir>/scripts/scan.py <project-dir> --exclude node_modules

# 2. paste-ready report
python3 <skill-dir>/scripts/scan.py <project-dir> --format markdown

# 3. after fixing: gate on high-severity regressions
python3 <skill-dir>/scripts/scan.py <project-dir> --fail-on high
```

`<skill-dir>` is the folder containing this SKILL.md. If Python is unavailable, run the ripgrep patterns in `references/signs.md` by hand.

## Workflow

### Phase 0: Scope and safety
- Identify the stack (plain HTML/CSS, React/Next, Vue/Nuxt, Svelte, Astro; Tailwind, shadcn/ui, CSS modules) and where markup, tokens, fonts and copy live. See `references/framework-notes.md`.
- Find or note the absence of design tokens (Tailwind config, CSS variables, theme file).
- Work on a branch or a copy. Never silently edit user originals. If git is available, check the tree is clean first.
- Ask the user (once, briefly, only if unknown): brand constraints, what is off-limits, whether real stats/testimonials exist, audit-only or fix. If they are not available, take the defaults in "Decision rules" and state them.

### Phase 1: Audit
1. Run `scripts/scan.py` on the source directory.
2. **Read the page yourself**: hero, one feature section, one social-proof section, footer, and a mobile width if you can render it. Grep cannot see card trios, repetitive section rhythm, hierarchy or fake social proof. Signs 7 and 14 always need this check.
3. Classify every hit: **slop** (fix), **intentional** (keep; add a `deslop-ignore` comment with a reason), or **false positive** (ignore).
4. Write the audit using `references/report-template.md`. For large sites, show the user the audit before big rewrites; for small ones, proceed and summarise.

### Phase 2: Decide the replacement system
Before editing, settle the minimum design system the fixes will lean on. Do this once, up front.
- **Type:** one display face and one text face, chosen for the brand, with a defined scale.
- **Colour:** one neutral ramp, one accent, semantic colours only if needed, as tokens.
- **Layout rhythm:** at least three distinct section structures planned for the page.
- **Voice:** plain, specific, first-hand. Collect real facts from the user or the codebase.

If the project already has tokens, use them. Otherwise create a small token file. Details and recipes: `references/replacement-playbook.md`.

### Phase 3: Fix
Work in this order; earlier steps change what later ones need.
1. **Truth first:** signs 17 (made-up stats), 10 (fake live status), 8/16/18 and bonus B3 (copy). Run the copy through `references/copywriting.md`.
2. **Structure:** 14 (icon-card trio), 7 (everything in a card), 9 (numbered sections), 3 (eyebrows), 15 (pills above headline).
3. **Typography:** 12 (Instrument Serif), 5 (one italic word), B5.
4. **Colour and surface:** 4 (cream), 13 (left borders), 11 (glows), B1, B2.
5. **Detail and motion:** 1 (arrows), 2 (dot separators), 6 (sparkles), 19 (scroll fades), 20 (dithering), B4.

Per sign, follow the fix recipe in `references/signs.md`. Clean up leftovers: unused icon imports, orphaned `@keyframes`, empty wrappers, unused font links and config, dead CSS.

### Phase 4: Verify
Complete `references/verification-checklist.md`. At minimum:
- Re-run the scan; every remaining hit must be marked intentional with a reason.
- Build, typecheck and lint pass.
- If a browser tool is available, screenshot desktop (1440) and mobile (390) before and after, and compare. Check for gaps, lost hierarchy and broken alignment.
- No content depends on JS or scroll to become visible; text contrast meets WCAG AA; `prefers-reduced-motion` is honoured.

### Phase 5: Report
Finish with the change summary from `references/report-template.md`: signs found, fixed, kept (with reason); files changed; open `TODO`s the owner must supply; one suggested next step. Keep it short.

## The 20 signs at a glance

| # | Sign | One-line fix |
|---|------|--------------|
| 1 | Arrows on every button | Max one arrow, only where direction means something |
| 2 | Little dots between words | Use spacing or real dividers |
| 3 | Overused eyebrows | Remove; keep at most one that carries information |
| 4 | Cream backgrounds | Brand-derived neutral, true white or true dark |
| 5 | One italic word in the headline | One style per headline |
| 6 | Sparkle icons | Remove, or use an icon that depicts the feature |
| 7 | Everything in a card | Cards only for discrete objects |
| 8 | The word "quiet" | Rewrite with a concrete claim |
| 9 | Numbered sections | Only when order matters |
| 10 | Pulsing green dots | Only if wired to real status |
| 11 | Blurry glows behind the hero | Flat colour, real image or purposeful graphic |
| 12 | Instrument Serif | Choose a pairing deliberately |
| 13 | Coloured left borders | Tint, icon or typographic emphasis |
| 14 | Three icon cards in a row | Screenshot + captions, varied list, or one featured item |
| 15 | Pills above the headline | Delete |
| 16 | The word "real" | Say the specific benefit |
| 17 | Made-up stats | Real data or remove; never invent |
| 18 | Two-word sentences | One concrete sentence |
| 19 | Sections fading on scroll | Remove; content visible by default |
| 20 | Dithering | Remove, or use real imagery |

Bonus tells (also scanned): **B1** gradient text and default indigo-violet, **B2** glassmorphism overuse, **B3** AI-voice vocabulary, **B4** emoji as feature icons, **B5** default AI font pairings. Full detail, detection, exceptions and before/after code for all 25: `references/signs.md`.

## Decision rules

- **Severity:** *high* = hurts trust or credibility (fake stats, fake status, Instrument Serif/glow combos that define the look); *med* = clearly generic; *low* = only slop when repeated; *info* = worth a glance.
- **Repetition matters.** Signs 1, 2, 3, 7, 9 are about overuse. One instance may be fine; the pattern across the page is the problem.
- **Keep when:** it matches an explicit brand guide, carries real information, or the user says to keep it. Mark with `deslop-ignore <id>` plus a short reason comment.
- **When unsure,** keep it and say why, rather than over-purging. A page stripped of everything is also a failure.
- **Audit-only requests:** produce the report and stop; do not edit.
- **Strict/CI mode:** add `scan.py --fail-on high` to the pipeline; see `README.md`.

## Failure modes to avoid

- Deleting a tell and leaving an unbalanced, empty-looking section.
- Fixing the grep hits but ignoring layout sameness (centered stack of identical sections).
- "Fixing" fake stats by inventing different fake stats.
- Replacing the cream background with a pure-white page that has no hierarchy.
- Leaving dead imports, keyframes or font links behind.
- Touching routes, data fetching, forms or auth while doing a visual pass.

## Files

- `scripts/scan.py`: heuristic scanner (text/markdown/json, CI gating, suppression comments)
- `scripts/selftest.py`: verifies the scanner against `assets/fixtures/`
- `references/signs.md`: full catalogue: why it reads as slop, detection, exceptions, fixes, code
- `references/replacement-playbook.md`: type, colour, layout, motion and imagery replacements
- `references/copywriting.md`: rewrite rules and before/after copy
- `references/framework-notes.md`: Tailwind, shadcn/ui, Next.js, Vue, Svelte, Astro, plain CSS specifics
- `references/verification-checklist.md`: QA steps and commands
- `references/report-template.md`: audit and change-summary templates
- `assets/agent-rules.md`: condensed rules to paste into AGENTS.md, Cursor, Windsurf, Copilot, Codex
- `assets/fixtures/`: sample sloppy and clean pages used by the self-test
