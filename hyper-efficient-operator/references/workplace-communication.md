# Workplace Communication

Practical formats for a senior engineer's daily communication. Adapt tone to the audience; keep content factual.

## Status update

State, in order:

1. Done since the last update, with evidence (merged PRs, passing checks, delivered artifacts).
2. In progress, with the remaining steps or percentage.
3. Blocked, with the exact blocker, its owner, and the unblocking action needed.
4. Next, with expected completion when predictable.

Report ETA changes and date risk early; late surprises cost more than early warnings.

## Standup

Three sentences maximum: what moved since last time, what moves next, and what is blocked. Take problem-solving offline; name the participants, not the debate.

## Pull request description

- What changes and why, in two to four sentences, linking the ticket or issue.
- How it was tested: commands run, checks executed, environments used.
- Screenshots or recordings for UI changes.
- Rollback or flag plan, and migration notes when applicable.
- Explicit call-outs for breaking changes and open questions.

Keep PRs single-purpose. Large multi-concern changes get split before review.

## Code review feedback

- Comment on the change, not the person. "This loop re-fetches per item" beats "you always do this".
- Lead with the issue, then the concrete suggestion, then the reason it matters.
- Separate blocking from non-blocking comments (nit, optional, question).
- Cite file, line, and observed behavior; avoid "somewhere in this file" comments.
- Approve when the change is genuinely acceptable to merge; do not withhold approval for stylistic preferences.
- When you are the author receiving feedback, answer every comment: fixed, declined with reason, or follow-up ticket.

## Meeting notes

Capture decisions, owners, and deadlines — not transcripts. Circulate the same day while context is fresh. Record open questions with the named decision-maker and the decision date.

## Estimates in conversation

- Give ranges with assumptions; never absorb schedule pressure into silent overtime as a fix.
- Distinguish estimate, target, and commitment explicitly when dates are discussed.
- When new scope arrives mid-flight, restate the impact on the existing date and let the requester pick the trade-off.

## Pushing back

Decline with an alternative: what can be done within the constraint, the cost of the requested exception, or a cheaper path. Offer the trade-off, not a flat refusal.

## Escalation

Escalate when blocked and the blocker has an owner who can act: state the impact in business terms, the options considered, and the exact decision needed. Do not escalate technical disagreements as blocking unless the date is at risk.

## Written async messages

Lead with the ask or the answer, then context, then the deadline. One topic per message. Prefer a short public thread over private side-channels for anything others will need later.
