# ADR-020: Outside-opinion mechanisms that cannot show an effect are retired, not left armed

**Status:** Active · **Date:** 2026-10-16 · **Internal refs:** #3141, #3121, #2923, #2212 · **Supersedes:** [ADR-013](013-solution-validation-loop-external-adversary.md), [ADR-015](015-advisory-injection-second-model-in-the-loop.md)

## Context

Over about seven months, three different mechanisms were built to put an outside model's opinion in front of the agent:

- **A multi-stage critic command** (March). Its first stage, a third-party model, stopped working in early April. The command was repointed at another seat afterwards and was rarely used.
- **The solution validation loop** ([ADR-013](013-solution-validation-loop-external-adversary.md), June). A deep-research model from another vendor attacks a proposal before the operator sees it. **Its log has 2 rows, both from 2026-06-18.** It never ran again.
- **The per-turn advisor** ([ADR-015](015-advisory-injection-second-model-in-the-loop.md), May). A Stop hook scored each turn, and above a threshold a second model's advisory was injected into the next turn. **We re-counted its audit log for this record: 706 rows, the first on 2026-08-11 and the last on 2026-08-25.** Those include 250 injected advisories and 7 advisor errors, from six session ids. An earlier count recorded 708 rows, one of them in October. Our recount finds none after August. Either way, it was dormant from late August.

All three still had live rules in the agent's instruction file, plus hooks or a skill. A September scan found the advisor **armed in 0 of 129 session-state directories**. One lane had an automatic arming step added on 2026-08-19, yet the advisor logged nothing after 08-25. We did not investigate why. Meanwhile [ADR-018](018-tiered-adversarial-review-with-budget-caps.md)'s tiered, budget-capped adversarial review had taken over the work these mechanisms were meant to do.

A dormant mechanism with live rules is not free. Each rule is context every session reads. Each one is also an instruction a session may follow, or be told to follow, into a dead end.

Before ruling, we asked the one question ADR-015 said should have been answered up front: **did the advisor change anything?**

## The measurement

On 2026-10-16 a blind judge labelled 1,233 of the operator's typed August prompts. Each was marked *correcting or confused by the assistant* or *not*. The judge worked from shuffled batches and was not told which group a prompt came from.

- **Advisor-on sessions:** 92 of 302 prompts were corrections (**30.5%**).
- **Same-window sessions without it:** 60 of 287 (**20.9%**).
- **Rest of August:** 131 of 589 (**22.2%**).
- A simple keyword classifier agreed with the judge on 958 of the 1,233 labels.

The prompt-level difference is large (z = 2.65), but it rests on **four working sessions**. Those four were the hardest research sessions of the month, and the operator tended to switch the advisor on during bad stretches. So topic and selection both confound the gap.

The honest reading is: **no evidence of benefit, and no basis to claim harm.**

The better test was impossible. Comparing turns where the advisor fired against turns where it stayed quiet needs the advisory texts, and those were never kept. The August transcripts had also been purged, and only 20 quiet turns were left in the log.

## Decision

All three mechanisms are **retired**:

- Their sections in the agent's instruction file are replaced by one short "retired, and why" note. That note carries the measurement above, so the reason travels with the retirement.
- The advisor hooks are unwired, and the session-start step that armed the advisor automatically for one lane is removed.
- Plan and decision critiques go through the [ADR-018](018-tiered-adversarial-review-with-budget-caps.md) tiers. Questions about whether something is current go up the web-research ladder.
- The files stay in place, because the scoped publisher ([ADR-019](019-publication-from-a-shared-checkout-goes-through-a-scoped-publisher.md)) cannot delete a path.
- **Bringing one back means re-adding its rule and its wiring in the same change.** Under this ADR, it also means the revival has to log enough to measure its own effect.

## Alternatives considered

- **Leave them armed as opt-in tools.** Rejected. An opt-in nobody opts into still costs rule text in every session, and a stale instruction is a trap.
- **Fix the advisor and re-measure it in place.** Rejected for now. No advisory text was ever retained, so there is no baseline to compare against. A revival would first have to build the feedback loop ADR-015 named in its own "what we'd do differently" section.
- **Delete the files outright.** Deferred. The publication tool does not delete paths, and how to remove files under it is a separate decision for the operator.
- **Keep the validation loop alone, since it was never measured as harmful.** Rejected. Two runs in four months is not a mechanism, and the tiered review covers the same decision class with logging and budget caps.

## Consequences

- **Fewer live rules.** That was the one change three separate reviews of this area had all asked for.
- **Drift detection lost its cheap, continuous outside glance.** Drift across sessions is now caught after the fact, by the daily cross-session review, not during the turn. If the advisor really was helping in ways the correction rate cannot show, we gave that up without seeing it.
- **The retirement rests on weak evidence, and the record says so.** That keeps a revival possible. It also means this ADR should not be cited as proof that advisory injection is harmful.
- **The revival bar is now explicit:** retained advisory text plus an outcome measure, from the first day.

## What we'd do differently

- **Log the intervention, not just the fact that it fired.** We kept 706 rows of "fired / injected / quiet", and not one advisory text. The fire log let us count it, but it could never let us evaluate it.
- **Treat a dormant control like a dead one.** The advisor went silent in late August, and its rules stayed live for seven more weeks. A mechanism with zero fires over several weeks should surface by itself, the way [PM-054](../postmortems/054-nothing-checked-whether-the-controls-were-still-alive.md) argues for guards.
