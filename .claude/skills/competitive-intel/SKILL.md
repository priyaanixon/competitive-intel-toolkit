---
name: competitive-intel
description: Turn competitor website copy, G2/Capterra reviews, and win/loss call notes into a 1-page sales battlecard and win/loss summary.
---

# Competitive Intel Toolkit

## Step 1: Load context and sort raw intel
1. Read `context/our-product.md` and `context/battlecard-rules.md` if available. If either is missing, proceed but flag it in the readiness check.
2. Read the user's input (competitor homepage/pricing copy, G2/Capterra reviews, or win/loss notes).
   - **Ask up to 2 short questions first if:** the competitor name is missing, or our own product context is missing.
   - **Do not ask** if the input is sufficient — make a reasonable call and note it.
3. Separate the evidence into five buckets and record the source for each:
   - **Competitor positioning claims** — what they say about themselves. Source: their site, pricing page, or docs. *(Fact: they say it. Not fact: it's true.)*
   - **Verified buyer praise** — what reviewers or prospects actually like. Source: review site + date, or call note. Require a quote.
   - **Recurring friction** — setup time, hidden costs, missing workflows, support gaps. Require at least two independent mentions before calling it "recurring."
   - **Deal triggers** — why buyers switched away or chose them. Source: win/loss note.
   - **The status quo** — what buyers do if they choose neither us nor them. Include it; it's the most common loss.

4. **Tag every claim with its evidence status:**
   - **Sourced:** review site + date, public URL, or call note. State it.
   - **`[VERIFY: what to check]`** — unverified but worth checking (e.g., `[VERIFY: pricing page]`).
   - **`[INFERRED — verify]`** — reasoned from the input but not stated in it.
   - **`[NO SOURCE]`** — an assertion with nothing behind it. Do not include these in the battlecard.

## Step 2: Build the 2 deliverables
Follow the matching template for each section. Apply `context/battlecard-rules.md` and the repo's global rules — especially *no trash talk*, *admit where they win*, and *speakable talk tracks*.

1. **1-page sales battlecard** (`templates/battlecard.md`):
   - Quick snapshot, **where they win**, where they break down, how we win, 3 trap-setting discovery questions, top objection handlers.
   - **"Where they win" is mandatory and must be candid.** A battlecard with no competitor strengths is a liability — reps stop trusting the card.
   - **Every "where they break down" claim needs a source or a `[VERIFY]` tag.** No invented flaws, pricing, or outages.
   - **Objection handlers follow Acknowledge → Reframe → Proof** in under 4 sentences. Proof must be a real metric or quote, not a reassurance.

2. **Win/loss pattern log** (`templates/win-loss-patterns.md`):
   - An evidence table linking specific review quotes or call notes to deal outcomes.
   - **Every row needs a source** (deal ID, call date, review URL) and an outcome (won / lost / no-decision).
   - **Include losses to the status quo**, not just losses to the competitor. "No decision" is a pattern worth tracking.
   - **Flag contradictions.** If one deal was won on price and another lost on price, say so — a pattern that only holds sometimes is still useful, but it must be labeled as conditional.

## Step 3: Output
- **In Claude web / Projects:** Return both deliverables in one structured reply with clear headings.
- **In Claude Code / Cowork:** Save inside `outputs/YYYY-MM-DD-[competitor-slug]/`:
  - `01-battlecard.md`
  - `02-win-loss-patterns.md`
  - `00-readiness-check.md` (the Step 4 check, written to file)

## Step 4: Sales readiness check
Before finishing, verify and record:
- **Trap questions:** every question is neutral and open-ended. Quote any that aren't and rewrite them. *(Bad: "Don't you hate how slow Competitor X is?" Good: "How are you handling [workflow] today?")*
- **Objection handler format:** each follows Acknowledge → Reframe → Proof in under 4 sentences. Count and flag any that don't.
- **"Where they win" present and candid:** list the competitor strengths you named. If this section is empty or vague, the card isn't ready.
- **Evidence status:** count `[VERIFY]`, `[INFERRED — verify]`, and sourced claims. List every unsourced claim that made it into the card — there should be none.
- **Status quo covered:** does the card address "do nothing" as an alternative? If not, flag it.
- **The 2 AE tips:**
  1. **Ideal moment in the deal cycle** to use this card — and why that moment.
  2. **One red flag** that means the prospect is a bad fit for us — specific enough to act on.

## Rules
- **No trash talk or speculation.** Never invent competitor flaws, pricing, outages, or roadmap items. Mark unverified claims `[VERIFY]`.
- **Admit where they win.** Every battlecard must include a candid "Where They Win" section so reps know when to disqualify or pivot.
- **Keep talk tracks speakable.** If you wouldn't say it to a prospect's face, rewrite it.
- **Fairness beats persuasion.** If the evidence shows the competitor winning, say so even if it weakens the card.
- **Flag, don't fill.** When a cell is uncertain, mark it `[VERIFY]` or `[INFERRED — verify]` rather than writing something plausible.
