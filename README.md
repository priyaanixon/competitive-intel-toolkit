
# Competitive Intel Toolkit (Claude)

Turn competitor website copy, G2/Capterra review dumps, and win/loss call notes into a scannable 1-page sales battlecard and win/loss pattern summary.

## What you get
- **1-page sales battlecard** — their pitch, where they win, where they break down (with sources), how we win, three trap-setting questions, objection handlers, and the status-quo play.
- **Win/loss pattern summary** — a source-per-row evidence table with confidence ratings, contradictions flagged, and status-quo losses tracked separately.
- **Evidence tagging** — every competitive claim carries a source, `[VERIFY]`, or `[INFERRED — verify]`. Unsourced claims don't make it into the card.
- **A readiness check** — trap-question rewrites, objection-handler format checks, evidence counts, and two AE tips, saved as `00-readiness-check.md`.
- **Honest trade-off framing** — "Where They Win" is mandatory, and a card with no competitor strengths is treated as a failure, not a success.

## What this showcases (Product Marketing)
- **Honest trade-off framing:** Acknowledges where competitors legitimately win so sales reps build credibility instead of sounding defensive.
- **Buyer-backed weaknesses:** Grounds competitor blind spots in real review complaints and loss notes rather than trash talk — 2–3 star reviews are treated as the primary evidence, not 5-star or 1-star extremes.
- **Actionable sales enablement:** Equips reps with trap-setting discovery questions and concise talk tracks they can use live on calls.
- **Evidence discipline:** Preserves hedges, requires a source per claim, and flags contradictions in the win/loss data instead of smoothing them over.

## Requirements
- Claude.ai (web/desktop) with Projects, **or** Claude Code / Cowork.
- No API keys or dependencies.
- A filled-in `context/our-product.md` and `context/battlecard-rules.md` (templates included).

## Easiest setup (no coding, ~2 minutes)

1. In Claude, go to **Projects** -> **New project** -> name it `Competitive Intel Toolkit`.
2. Open `.claude/skills/competitive-intel/SKILL.md`, click **Copy raw file**, and paste it into **Project instructions** (skip the `---` front matter block at the top).
3. Upload these files to **Project knowledge**:
   - `context/our-product.md`
   - `context/battlecard-rules.md`
   - Both files inside `.claude/skills/competitive-intel/templates/`
4. Start a chat in that project and paste competitor copy, review snippets, or win/loss notes (or test with `inputs/example-competitor-intel.md`).

On a free plan? Paste `SKILL.md`, both `context/` files, and both templates into a normal chat along with your intel — the skill reads all of them.

## Claude Code / Cowork setup

1. Clone this repo:
   ```bash
   git clone https://github.com/[your-org]/competitive-intel-toolkit.git
   cd competitive-intel-toolkit
