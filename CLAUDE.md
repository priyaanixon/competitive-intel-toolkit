# Global Repository Instructions

These rules apply to every skill in this repo. When a skill's `SKILL.md` conflicts with this file, the skill wins for format — these rules win for accuracy and honesty.

## Accuracy
- **No trash talk or speculation.** Never invent competitor flaws, pricing, outages, roadmap items, or customer churn. Base weaknesses strictly on provided reviews, public copy, call notes, or win/loss data.
- **Mark the unverified.** Any claim about a competitor that isn't traceable to a source is tagged `[VERIFY]` — with the specific thing to check, e.g., `[VERIFY: pricing page]`.
- **Distinguish fact from inference.** "Their docs don't mention SSO" is a fact. "They don't support SSO" is an inference — tag it.
- **Cite the source for every competitive claim.** Review site + date, public page URL, call note, or win/loss record. No source, no claim.
- **Preserve hedges.** "Customers report slow support" stays that — don't upgrade to "support is bad" or add a number that wasn't there.

## Fairness
- **Admit where they win.** Every battlecard must include a candid "Where They Win" section so reps know when to disqualify or pivot. A battlecard with no competitor strengths is a sales liability.
- **No disparagement.** Name real weaknesses; never mock, editorialize, or attribute motive.
- **Include the "do nothing" competitor.** The status quo is the most common loss — battlecards must address it alongside named rivals.
- **Flag when we lose.** If the sources show the competitor winning a segment or deal type, say so. Don't bury it.

## Talk tracks
- **Keep them speakable.** Objection handlers and landmine questions must sound like a real AE on a Zoom call, not brochure copy.
  - *Test:* read it aloud — if you wouldn't say it to a prospect's face, rewrite it.
- **One idea per talk track.** A rep can't deliver three points under pressure; make each one land.
- **Landmine questions must be answerable.** A question designed to trap the competitor's rep is bad; a question that surfaces a real buyer requirement is good.
- **No scripted jargon.** If a rep has to memorize a phrase to sound smart, cut it.

## Format
- **Match templates.** Keep the exact headings and tables from `.claude/skills/competitive-intel/templates/`. Do not add, rename, reorder, or drop columns.
- **Templates are the contract.** If a section feels wrong, flag it in the output rather than changing it unilaterally.
- **Preserve structure unless asked.** Don't merge sections or "improve" the template's shape mid-task.

## Output mode
- **Claude web / Projects:** reply in chat.
- **Claude Code / Cowork:** save files under `outputs/YYYY-MM-DD-[competitor-slug]/`.
- **Always include the audit/checklist** when the skill defines one — saved as a numbered file in Code/Cowork, or a final section in chat.

## When rules conflict
- **Accuracy beats completeness.** If a template cell would force an unverified claim, leave it `[VERIFY]` rather than filling it.
- **Fairness beats persuasion.** If the evidence shows the competitor winning, say so even if it weakens the battlecard.
- **Speakable beats polished.** In talk tracks, a rough line a rep would actually say beats a crafted line they won't.
- **Verbatim beats tidy.** When quoting a customer or a competitor's public copy, preserve the exact wording.
