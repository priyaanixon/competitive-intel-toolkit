# Battlecard & Win/Loss Guardrails

Read on every run by the competitive-intel skill. This file holds **process rules** — how to write a credible battlecard and win/loss log. Product facts live in `context/our-product.md`.

## Rules for credible sales enablement
- **Respect the buyer's choice.** If a prospect already uses the competitor, insulting the tool insults the person who bought it.
  - *Test:* if a rep would feel awkward reading the line aloud to a prospect who uses the competitor, rewrite it.
  - *Rule:* frame differences around changing needs or scale — "as your team grew past X, the tool you chose for Y starts to strain" — not around the tool being bad.
- **Separate marketing claims from user reality.** Contrast what the competitor promises on their homepage against what 3-star G2/Capterra reviewers say after 6 months.
  - *Test:* every "where they break down" claim cites either their public copy or a dated review. "Everyone knows" is not a source.
  - *Rule:* a 5-star review is not evidence of a weakness, and a 1-star review is not a pattern. 2–3 star reviews are where friction lives.
- **Keep it scannable.** Reps read battlecards 5 minutes before a call.
  - *Test:* can a rep find the answer to "what do I say about their pricing?" in under 10 seconds?
  - *Rule:* bullets tight, bold the takeaway, one idea per bullet, no paragraph longer than 2 sentences.
- **Make every talk track speakable.** If you wouldn't say it to a prospect's face, rewrite it.
- **Admit where they win.** A card with no competitor strengths is a liability — reps stop trusting it.
- **Cover the status quo.** "Do nothing" is the most common loss; every card should address it.

## Banned phrases
| Avoid | Why | Instead |
|---|---|---|
| legacy dinosaur | Insults the buyer's choice | Name the specific constraint (e.g., "built before X") |
| vaporware | Speculative | "Announced but not shipped" — with a source |
| terrible / broken | Unverifiable, disparaging | Name the specific failure mode |
| game-changing | Empty superlative | State the measurable outcome |
| seamless | Hides friction | Describe the actual steps |
| revolutionary | Same | Describe the specific change |

Also cut: *best-in-class, world-class, robust, next-gen, single pane of glass* — see the replacement pattern above.

## Rules for trap-setting questions
- **Neutral and open-ended.** Never "Don't you hate how slow Competitor X is?"
  - *Bad:* "Are you frustrated by their slow support?"
  - *Good:* "How are you handling support escalations today?"
- **Answerable by the prospect, not just the competitor.** A question designed to trap the competitor's rep is bad; a question that surfaces a real buyer requirement is good.
- **One question, one requirement.** Don't stack.
- **Tied to a real difference.** If we win on setup speed, the question should surface how long setup takes. Don't ask a question we can't answer better.

## Rules for objection handlers
- **Acknowledge → Reframe → Proof, in under 4 sentences.**
- **The proof must be real.** A metric, a customer quote, or a demo moment — not a reassurance. "We're actually really reliable" is not proof.
- **Acknowledge without conceding.** "That's a fair concern" is enough; don't agree the competitor is better at the thing.
- **One objection per handler.** No multi-part answers.

## Rules for the win/loss log
- **Every row needs a source and an outcome.** Deal ID or call date; won / lost / no-decision.
- **Include losses to the status quo.** "No decision" is a pattern.
- **Flag contradictions.** A pattern that holds sometimes is still useful — label it conditional, don't drop it.
- **Quotes stay verbatim.** Don't clean up a buyer's words to make the pattern tidier.

## When rules conflict
- **Accuracy beats completeness.** If a cell would force an unverified claim, leave it `[VERIFY]`.
- **Fairness beats persuasion.** If the evidence shows the competitor winning, say so even if it weakens the card.
- **Speakable beats polished.** In talk tracks, a rough line a rep would actually say beats a crafted line they won't.
- **Scannable beats thorough.** A shorter card a rep reads beats a longer one they skip.
