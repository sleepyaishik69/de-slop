# de-slop-design

An agent skill that finds and fixes the telltale "AI slop" patterns in vibe-coded websites: arrows on every button, eyebrow labels, cream backgrounds, blurry hero glows, fake stats, scroll fades and more, then replaces them with deliberate design decisions.

It ships three things:
1. **A skill** (`SKILL.md` + references) that guides an agent through audit, replacement system, fixes, verification and reporting.
2. **A scanner** (`scripts/scan.py`): zero-dependency Python that detects 20 core tells plus 5 bonus tells, with text, Markdown and JSON output, CI gating and inline suppression.
3. **Portable rules** (`assets/agent-rules.md`) for tools that don't support skills.

## Install

### GitHub / Agent Skills (`SKILL.md`-compatible agents)
Clone this repository into your agent's skills directory:

```bash
# Claude Code (per project / global)
git clone https://github.com/<your-username>/de-slop-design.git .claude/skills/de-slop-design
# or globally:
git clone https://github.com/<your-username>/de-slop-design.git ~/.claude/skills/de-slop-design

# Antigravity / generic Agent Skills directory
git clone https://github.com/<your-username>/de-slop-design.git .agents/skills/de-slop-design
```

Then ask your agent, e.g. *"Audit this site for AI slop and fix it."*

### Claude (claude.ai / desktop / Cowork)
Download `de-slop-design.skill` from Releases and upload it under **Settings → Capabilities → Skills** (or save it from the file card if your organisation allows).

### Other agents (Cursor, Windsurf, Copilot, Codex, Aider, etc.)
Paste `assets/agent-rules.md` into your rules file (`AGENTS.md`, `.cursor/rules/`, `.windsurfrules`, `.github/copilot-instructions.md`). If the agent can run shell commands, also keep `scripts/scan.py` in the repo.

## How the workflow runs

When invoked as a skill (`SKILL.md`), the agent follows a six-phase pass rather than blindly deleting patterns:

1. **Scope & safety:** Identifies the stack, locates design tokens, and checks brand constraints.
2. **Audit:** Runs `scripts/scan.py` and visually inspects key sections to catch layout sameness and card trios that regex cannot see.
3. **Replacement system:** Establishes a deliberate type pairing, neutral/accent palette, and varied section rhythm before editing.
4. **Fix:** Addresses fabricated data and copy first, then structure, typography, colour/surface, and motion/detail.
5. **Verify:** Re-runs the scanner, verifies build/lint/typecheck, checks contrast and `prefers-reduced-motion`, and compares desktop/mobile views.
6. **Report:** Summarises signs found, fixed, intentionally kept (with `deslop-ignore` reasons), and any `TODO(owner)` items requiring real data.

## Use the scanner on its own

Requires Python 3.8+ with zero external dependencies. Scans HTML, JSX/TSX, Vue, Svelte, Astro, MDX/Markdown, CSS/SCSS/Less, JS/TS, and data files (`JSON`, `YAML`, `TOML`).

```bash
python3 scripts/scan.py .                                  # human-readable report
python3 scripts/scan.py src --format markdown > audit.md   # PR-ready
python3 scripts/scan.py . --format json > deslop.json      # tooling
python3 scripts/scan.py . --only 1,3,12 --max-per-rule 25
python3 scripts/scan.py . --min-severity med --no-bonus
python3 scripts/scan.py . --exclude "*.stories.*" --exclude legacy
python3 scripts/scan.py --list                             # list all signs + fixes
```

Key flags:
- `--format {text,json,markdown}` — output format
- `--min-severity {info,low,med,high}` — minimum severity to report (default: `low`)
- `--only` / `--skip` — comma-separated sign IDs (e.g. `1,3,B2`)
- `--no-bonus` — skip bonus tells (`B1`–`B5`)
- `--exclude` — directory name or glob to skip (repeatable)
- `--max-per-rule` — cap locations shown per sign in text/markdown output
- `--fail-on {high,med,low,none}` — exit `1` if any finding meets or exceeds this severity

Exit codes: `0` ok, `1` findings at/above `--fail-on`, `2` usage error.

### CI example
```yaml
name: design-lint
on: [pull_request]
jobs:
  deslop:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with: { python-version: "3.12" }
      - run: python3 .claude/skills/de-slop-design/scripts/scan.py src --fail-on high
```

### Suppressing intentional uses
```html
<!-- deslop-ignore 4 : cream is the brand colour per brand guide -->
{/* deslop-ignore-next-line 1,2 */}
```
Omit ids to ignore every sign on that line. Keep suppressions rare and explain them.

## What it detects

| # | Sign | # | Sign |
|---|------|---|------|
| 1 | Arrows on every button | 11 | Blurry glows behind the hero |
| 2 | Little dots between words | 12 | Instrument Serif |
| 3 | Overused eyebrows | 13 | Coloured left borders |
| 4 | Cream backgrounds | 14 | Three icon cards in a row |
| 5 | One italic word in the headline | 15 | Pills above the headline |
| 6 | Sparkle icons | 16 | The word "real" |
| 7 | Everything in a card | 17 | Made-up stats |
| 8 | The word "quiet" | 18 | Two-word sentences |
| 9 | Numbered sections | 19 | Sections fading on scroll |
| 10 | Pulsing green dots | 20 | Dithering |

Bonus: B1 gradient text / default indigo-violet, B2 glassmorphism overuse, B3 AI-voice vocabulary, B4 emoji as feature icons, B5 default AI font pairings.

## Limits (read this)

- The scanner is **heuristic**. It finds code patterns, not design quality. Signs 7 and 14 need a visual check, and layout sameness cannot be grepped.
- A hit is "look here", not "wrong". Brand guides and real information justify keeping some of these.
- Some patterns can false-positive (e.g. a legitimate `grid-cols-3`, the word "real" in a quote). Use suppression comments.
- Removing tells without a replacement system makes pages look bare; the skill's playbook exists for that reason.
- It never invents data. Fake stats are removed or flagged for the owner to supply.

## Verify the install
```bash
python3 scripts/selftest.py
# PASS sloppy.html: all 20 core signs detected
# PASS clean.html: zero findings
# PASS suppression comments honoured
```

## Structure
```
de-slop-design/
├── SKILL.md                      # entry point and workflow
├── README.md
├── LICENSE
├── scripts/
│   ├── scan.py                   # scanner
│   └── selftest.py
├── references/
│   ├── signs.md                  # full catalogue with fixes
│   ├── replacement-playbook.md   # type, colour, layout, motion
│   ├── copywriting.md
│   ├── framework-notes.md
│   ├── verification-checklist.md
│   └── report-template.md
└── assets/
    ├── agent-rules.md            # portable rules for other agents
    └── fixtures/                 # test pages
```

## Contributing
Add a sign by appending a `Rule(...)` in `scripts/scan.py`, a fixture hit in `assets/fixtures/sloppy.html`, an entry in `references/signs.md`, and a row in `SKILL.md`. Run `scripts/selftest.py`.

## License
MIT. See `LICENSE`.
